Antes de que la red neuronal decida nada, el wearable tiene que encontrar cada latido en una señal ruidosa y resumir
cada ventana de 8 s en diez números. Esta página recorre esa cadena, de la síntesis del ECG a los rasgos.

## La señal

El parche lleva un front-end **MAX30001** (ECG y bioimpedancia en un chip) que muestrea **una derivación a 256 Hz y
16 bit** (±10 mV). En el simulador el ECG se sintetiza latido a latido ([`ecg.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/physiology/ecg.ts)):

| Componente | Cómo se modela |
| --- | --- |
| Ondas P, Q, R, S y T | suma de gaussianas por latido |
| Latidos ventriculares | QRS ancho y sin onda P |
| Fibrilación auricular | ondas *f* en lugar de P y RR irregulares |
| Respiración | deriva lenta de la línea base |
| Red eléctrica | interferencia de 50 Hz |
| Músculo | ruido que crece con la actividad del paciente |
| Movimiento | artefactos aleatorios cuando el paciente se mueve |
| Electrodo despegado | señal sin latidos (condición *lead-off*) |
| Conversor | cuantización a 16 bit |

Los **instantes de cada latido** los genera `BeatGenerator` ([`rhythm.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/physiology/rhythm.ts)) según
el ritmo del momento: variabilidad respiratoria en el sinusal, irregularidad en la FA, pausas compensadoras tras las
extrasístoles, ausencia de latidos en una pausa.

## El detector de QRS (Pan–Tompkins)

```mermaid
flowchart LR
    S["ECG crudo<br/>256 Hz"] --> A["Paso banda 0,5–40 Hz<br/>+ rechazo de 50 Hz"]
    A --> D1["Señal acondicionada<br/>(pantalla y anchura del QRS)"]
    S --> B["Paso banda 5–15 Hz"] --> C["Derivada"] --> Q["Cuadrado"] --> I["Integración<br/>ventana de 150 ms"]
    I --> U{"Umbrales<br/>adaptativos"}
    U -- "pico de señal" --> R["QRS detectado<br/>(con ~200 ms de retraso)"]
    U -- "pico de ruido" --> N["actualiza el umbral"]
    R --> W["Anchura del QRS<br/>medida en D1"]
```

La implementación ([`dsp.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/dsp.ts)) procesa la señal **en bloques de un segundo, muestra a
muestra**, como lo haría el firmware. Los tests exigen una **sensibilidad y un VPP de al menos el 99 %** con señal
limpia.

> [!NOTE]
> **Dos resoluciones.** Hasta 120 veces el tiempo real se sintetiza y procesa la señal completa. Por encima, la ruta
> latido a latido (`BeatFrontEnd`) usa un modelo estadístico del detector —probabilidad de detectar cada latido y de
> falsos QRS según la calidad de la señal, anchura medida sobre la plantilla— calibrado con la ruta de señal. Así diez
> días de descompensación caben en un minuto.

## Los diez rasgos de cada ventana

Cada 8 s, `WindowAnalyzer` agrupa los QRS detectados (incluido el último de la ventana anterior, para no perder el
primer intervalo RR) y calcula ([`features.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/features.ts)):

| # | Rasgo | Definición | Qué delata |
| :---: | --- | --- | --- |
| 1 | FC media | 60 / RR medio | taquicardia, bradicardia |
| 2 | RR mínimo | intervalo más corto | latidos prematuros, TV |
| 3 | RR máximo | intervalo más largo | pausas |
| 4 | SDNN | desviación típica de los RR | variabilidad global |
| 5 | RMSSD | raíz cuadrática media de las diferencias sucesivas | variabilidad latido a latido |
| 6 | Irregularidad | media de \|ΔRR\| / RR medio | el ritmo *irregularmente irregular* de la FA |
| 7 | pNN50 | fracción de \|ΔRR\| > 50 ms | FA |
| 8 | Anchura del QRS | mediana de las anchuras | QRS ancho de los latidos ventriculares |
| 9 | Prematuros | RR < 80 % de la mediana seguido de RR > 115 % (pausa compensadora) | extrasistolia |
| 10 | Calidad de señal | ruido fuera del QRS × plausibilidad de los RR | artefactos y electrodo despegado |

El **índice de calidad** combina la mediana del valor absoluto de la segunda diferencia fuera de los complejos QRS
(resalta el ruido de alta frecuencia y no las ondas lentas) con la proporción de intervalos RR plausibles
(0,27–2,2 s); con el electrodo despegado vale 0.

![Cinco ventanas de ECG con sus QRS y la salida de la red](https://raw.githubusercontent.com/Pablo-Caballero-Maria/simulador-iot-icc/main/docs/img/ecg-ventanas.webp)

Fíjate en la última fila: el artefacto de movimiento hace que el detector encuentre «latidos» falsos, pero el índice de
calidad cae a 0 y la red clasifica la ventana como **ruido** en lugar de como arritmia.

## Lo que se envía

Procesar en el borde permite enviar muy poco:

| Mensaje | Tamaño | Cuándo |
| --- | ---: | --- |
| Vector horario de rasgos (con CRC-16) | 64 B | cada hora |
| Alerta | 24 B | ante un evento |
| Tira de ECG (cabecera de 32 B + 7 680 muestras int16) | 15 392 B | con cada alerta, una al día programada y con el botón de síntomas |

Siguiente: [La red neuronal del wearable](La-red-neuronal-del-wearable).
