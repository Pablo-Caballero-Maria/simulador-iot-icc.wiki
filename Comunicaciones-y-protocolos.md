Cada mensaje que se ve viajar en la escena 3D lleva los **bytes reales** de su protocolo, y el panel **Mensajes** los
muestra uno a uno: cabeceras, CBOR decodificado y recursos FHIR.

![Arquitectura del sistema sobre los siete niveles del IoT World Forum](https://raw.githubusercontent.com/Pablo-Caballero-Maria/simulador-iot-icc/main/memoria/figuras/fig1-arquitectura.png)

## Los tramos

| Tramo | Tecnología | Modelo en el simulador |
| --- | --- | --- |
| Wearable → estación | **BLE 5** (LE 1M y LE Coded) | RSSI = potencia − 40 dB − 27·log₁₀(d) − tabiques × 5 dB − cuerpo + desvanecimiento AR(1); LE Coded por debajo de −85 dBm; desconexión tras 4 s sin sensibilidad |
| Estación → plataforma | **LTE-M** con respaldo **NB-IoT**, APN privado | caudal y retardo por clase de cobertura (LTE-M hasta −118 dBm, NB-IoT hasta −126 dBm); transmisión en serie con cola |
| Transporte | **MQTT 5**, QoS 1, sobre **TLS 1.3** | 22 B por registro TLS, 52 B por segmento TCP/IPv4, PUBACK, ACK, keepalive y una sesión TLS diaria con autenticación mutua |
| Datos | **SenML sobre CBOR** (RFC 8428 y 8949) | codificador propio, probado con los vectores de la RFC 8949 |
| Frontera clínica | **HL7 FHIR R4** con **LOINC** | `Observation` (FC 8867-4, respiración 9279-1, peso 29463-7), `MedicationRequest`, `MedicationAdministration` |

## Del wearable a la nube

```mermaid
flowchart LR
    W["Vector horario<br/>64 B + CRC-16"] -- BLE --> E["Estación"]
    E -- "comprueba el CRC" --> S["SenML-CBOR<br/>≈ 330 B"]
    S -- "MQTT 5 PUBLISH<br/>alias de tema · QoS 1" --> T["TLS 1.3 · TCP · IPv4"]
    T -- "LTE-M / NB-IoT" --> B["Broker"]
    B --> I["Ingesta idempotente<br/>(estación, secuencia)"]
    I --> F["Observaciones FHIR"]
```

Temas MQTT de cada estación (con su seudónimo): `tf/{estación}/obs/vector`, `obs/peso`, `obs/congestion`,
`evt/alerta`, `evt/tira`, `disp/evento` (QoS 1), `estado` (retenido, con última voluntad) y `cmd/#` para las
órdenes que bajan.

## Sin red

- Sin red móvil, la estación **guarda los mensajes** y, al volver, espera un tiempo aleatorio (0–600 s, para no
  saturar el broker tras un corte regional) y envía por prioridad: alertas, vectores y tiras.
- Si una alerta crítica no llega a la plataforma en **30 s** y hay cobertura de voz, sale un **SMS** sin datos
  identificables.
- El aviso al paciente nunca depende de la red: lo decide el wearable.

## Órdenes firmadas

![Emparejamiento seguro y provisión de claves](https://raw.githubusercontent.com/Pablo-Caballero-Maria/simulador-iot-icc/main/memoria/figuras/fig3-emparejamiento.png)

Las órdenes de diurético las firma el cardiólogo con **ECDSA P-256** (`@noble/curves`) y las verifica el
**microcontrolador de seguridad del dispensador**, que no comparte clave con la estación ni con la nube:

1. firma válida del cardiólogo;
2. número de secuencia nuevo (una orden repetida no da una segunda dosis);
3. dentro de su ventana de validez;
4. dentro de los límites locales (dosis diaria máxima e intervalo mínimo).

El escenario **Seguridad: órdenes falsas** simula un atacante con control de la plataforma: la orden con firma
inventada y la orden auténtica repetida se rechazan.

## Código

| Carpeta | Contenido |
| --- | --- |
| [`src/sim/network`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/network) | BLE, red móvil y coste del transporte |
| [`src/sim/protocols`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/protocols) | CBOR, SenML, MQTT 5 y FHIR |
| [`src/sim/station`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/station) | estación, índice de congestión, dispensador y báscula |
| [`src/sim/cloud`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/cloud) | plataforma (broker, alertas, protocolo) y firma de órdenes |
