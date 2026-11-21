La descompensación de la insuficiencia cardíaca no es instantánea: el líquido se acumula durante días antes del
ingreso. **El peso sube y la impedancia del tórax baja** antes de que el paciente note nada. La estación de casa
vigila esas señales y las resume cada mañana en un índice.

## Las cuatro señales

Cada día a las 08:00 la estación compara cuatro señales con la **línea basal del propio paciente**
([`congestion.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/station/congestion.ts)):

| Señal | Se compara | Cambio que vale 1 | Peso |
| --- | --- | :---: | :---: |
| ⚖️ Peso | media de los últimos 3 días frente a la de los 7 anteriores | **+1,5 kg** | 30 % |
| ⚡ Impedancia torácica nocturna, en decúbito | frente a la línea basal | **−6 %** | 35 % |
| 🫁 Respiración nocturna | frente a la línea basal | **+3 rpm** | 20 % |
| 🚶 Actividad del día anterior | frente a la línea basal | **−25 %** | 15 % |

```text
índice = min(100, round(100 · Σ peso_i · min(1,5, max(0, cambio_i / escala_i))))
```

Por encima de **50**, la estación genera una alerta de **clase 2** (revisión en ≤ 4 h de 8 a 22 h) y la plataforma
propone al cardiólogo hasta tres dosis adicionales de furosemida, que **solo se dispensan cuando él las firma**.

## Cómo se evitan las falsas alarmas

- **Cambio de parche**: los electrodos nuevos alteran la impedancia. Las noches de las 48 h siguientes no entran en la
  línea basal, y la de las primeras 24 h no se compara.
- **Pesaje de otra persona**: un pesaje solo cuenta si el wearable del paciente está a menos de unos 2 m de la báscula
  y se confirma en la pantalla de la estación. El escenario «Provocar → báscula usada por otra persona» lo prueba.
- **Saltos imposibles**: un aumento de más de 2 kg en un día sin cambio de impedancia hace repetir el pesaje.
- **Una sola señal no basta**: los pesos reparten la decisión entre cuatro medidas independientes.

## Del aviso a la dosis

```mermaid
sequenceDiagram
    autonumber
    participant B as Báscula y wearable
    participant E as Estación
    participant P as Plataforma
    participant C as Cardiólogo
    participant D as Dispensador (MCU)
    B->>E: peso diario, impedancia, respiración y actividad
    E->>E: índice de congestión = 58 (> 50)
    E->>P: alerta de clase 2 (SenML-CBOR por MQTT)
    P->>C: propuesta de diurético con la evidencia
    C->>P: firma la orden (ECDSA P-256), con caducidad
    P->>E: orden firmada
    E->>D: orden
    D->>D: verifica firma, secuencia, validez y límites
    D-->>E: libera la dosis y registra la toma
```

## Resultados en la simulación

| Resultado | Valor |
| --- | --- |
| Día del ingreso sin el sistema | 8,2 |
| Día de la alerta | 3 |
| **Antelación** | **5,2 días** (objetivo ≥ 5) |
| Retraso de la firma | 0,8 h |
| Dosis adicionales firmadas (media) | 2,2 |
| Índice máximo de congestión (escala 0–1,2 del modelo) | 0,36 |
| Ingresos con el sistema | **0** |
| Falsas alertas en 180 días de paciente estable | **0** (objetivo ≤ 2 por paciente-año) |

> [!WARNING]
> El modelo fisiológico es sintético: estos resultados demuestran que la lógica funciona, no la eficacia clínica.
> Las referencias reales (HeartLogic: 70 % de sensibilidad, 1,47 alertas no explicadas por paciente-año; LINK-HF:
> 76–88 % y 6,5 días de antelación) son las que debería igualar un piloto.

Prueba el escenario **Descompensación congestiva** en el [simulador](https://simulador-iot-icc.vercel.app): diez días
en un minuto, con la línea «sin sistema» para comparar.
