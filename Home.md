<p align="center">
  <img src="https://raw.githubusercontent.com/Pablo-Caballero-Maria/simulador-iot-icc/main/src/app/icon.svg" alt="" width="72">
</p>

<p align="center">
  <a href="https://simulador-iot-icc.vercel.app"><img src="https://img.shields.io/badge/abrir-el_simulador-e11d48?logo=vercel" alt="Abrir el simulador"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/actions/workflows/ci.yml"><img src="https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/releases"><img src="https://img.shields.io/github/v/release/Pablo-Caballero-Maria/simulador-iot-icc?label=versi%C3%B3n" alt="Versión"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/memoria/memoria.pdf"><img src="https://img.shields.io/badge/memoria-PDF-0e7490" alt="Memoria en PDF"></a>
</p>

Bienvenido a la wiki del **simulador IoT para pacientes con insuficiencia cardíaca**. El
[README](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc#readme) resume el proyecto; aquí se explica cómo
funciona por dentro, con el foco puesto en **cómo se analizan los datos biométricos**: la señal del ECG, la red
neuronal que clasifica el ritmo en el propio wearable y el índice de congestión que calcula la estación de casa.

> [!IMPORTANT]
> Todos los datos fisiológicos son **sintéticos** y el simulador **no es un producto sanitario**.

## De un latido a una decisión clínica

```mermaid
flowchart LR
    subgraph Wearable["Wearable · TinyML"]
        A["ECG 256 Hz"] --> B["Pan–Tompkins"] --> C["10 rasgos / 8 s"] --> D["Red INT8<br/>10 → 16 → 5"] --> E["Reglas"]
    end
    subgraph Estacion["Estación Fog"]
        F["Peso · impedancia<br/>respiración · actividad"] --> G["Índice de congestión"]
        E --> H["Confirmación<br/>con la tira de 30 s"]
    end
    subgraph Clinica["Plataforma y hospital"]
        I["Motor de alertas"] --> J["Consola: enfermería<br/>y cardiología"]
        J --> K["Orden de diurético<br/>firmada"]
    end
    E -- "clase 1" --> I
    H -- "clase 2" --> I
    G -- "índice > 50" --> I
    K --> L["Dispensador"]
```

## Páginas

| | Página | De qué trata |
| :---: | --- | --- |
| 🧠 | [La red neuronal del wearable](La-red-neuronal-del-wearable) | por qué una red pequeña, datos, entrenamiento, cuantización INT8 y resultados |
| 📈 | [Señal ECG y rasgos](Señal-ECG-y-rasgos) | síntesis del ECG, filtrado, detector de Pan–Tompkins y los diez rasgos |
| 💧 | [El índice de congestión](El-índice-de-congestión) | cómo se detecta la retención de líquido días antes del ingreso |
| 📡 | [Comunicaciones y protocolos](Comunicaciones-y-protocolos) | BLE, LTE-M/NB-IoT, MQTT 5, SenML-CBOR, FHIR y órdenes firmadas |
| 🎬 | [Escenarios y resultados](Escenarios-y-resultados) | los diez escenarios y los resultados frente a los objetivos de la memoria |
| 🛠️ | [Desarrollo y pruebas](Desarrollo-y-pruebas) | entorno local, tests, cobertura, CI y versiones |

## En cifras

| Métrica | Valor |
| --- | --- |
| Exactitud de la red en 7 500 ventanas de prueba | **99,49 %** (INT8 y coma flotante) |
| Sensibilidad en taquiarritmia ventricular | **100 %** |
| Parámetros de la red / operaciones por ventana | **261** / 240 MAC |
| Aviso local de una arritmia crítica | **50 ms** |
| Alerta crítica en la consola (LTE-M, p95) | **4,0 s** (objetivo ≤ 30 s) |
| Datos por la red móvil | **53–86 KB/día** frente a 70,4 MB del envío en bruto |
| Autonomía del wearable (batería envejecida) | **36,8 días** (objetivo ≥ 14) |
| Antelación de la alerta de congestión | **5,2 días** |

![El simulador en el escenario de fibrilación auricular](https://raw.githubusercontent.com/Pablo-Caballero-Maria/simulador-iot-icc/main/docs/img/simulador-clasificador.webp)

Más contexto: [resumen del proyecto en mi portfolio](https://pablo-portfolio-woad.vercel.app/projects/heart-failure-ai)
(en inglés) y la [arquitectura del motor](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/docs/ARQUITECTURA.md).
