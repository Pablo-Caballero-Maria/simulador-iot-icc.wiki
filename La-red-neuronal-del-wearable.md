El wearable no envía el ECG a la nube: lo analiza él mismo cada 8 segundos con una red neuronal cuantizada a 8 bits
que cabe holgadamente en un microcontrolador. Esta página explica por qué es así, cómo se entrena y qué resultados da.

**En esta página:** [Por qué una red pequeña](#por-qué-una-red-pequeña) ·
[Arquitectura](#arquitectura) · [Datos](#datos) · [Entrenamiento](#entrenamiento) ·
[Cuantización INT8](#cuantización-int8) · [Resultados](#resultados) · [Límites](#límites) · [Código](#código)

## Por qué una red pequeña

Las redes profundas sobre el ECG en bruto clasifican el ritmo tan bien como un cardiólogo: una CNN de 34 capas
(Hannun et al., 2019) alcanzó un F1 de 0,837 en 12 clases con ECG de una derivación. Pero no cabe en el **nRF52840**
del parche (Cortex-M4F a 64 MHz, **256 KB de RAM**) con una batería de **200 mAh** que debe durar semanas.

La solución es repartir el trabajo: el procesado de señal clásico (filtros y detector de QRS) resume cada ventana en
**10 rasgos** con mucho significado fisiológico, y una red densa pequeña aprende a combinarlos.

| Opción | ¿Cabe en el MCU? | Coste por ventana | Interpretable |
| --- | :---: | --- | :---: |
| CNN profunda sobre la señal | ❌ | millones de MAC | ❌ |
| Solo reglas sobre los rasgos | ✅ | casi nulo | ✅, pero frágil con el ruido |
| **Rasgos + red densa INT8** (la elegida) | ✅ | **240 MAC** | ✅ los rasgos sí |

## Arquitectura

```mermaid
flowchart LR
    subgraph Entrada["Entrada · 10 rasgos (INT8)"]
        x1["FC media"]
        x2["RR mín · RR máx"]
        x3["SDNN · RMSSD"]
        x4["Irregularidad · pNN50"]
        x5["Anchura QRS"]
        x6["Prematuros"]
        x7["Calidad de señal"]
    end
    H["Densa 16<br/>ReLU<br/>(176 parámetros)"]
    O["Densa 5<br/>softmax<br/>(85 parámetros)"]
    Entrada --> H --> O
    O --> c1["Normal"]
    O --> c2["FA o flúter"]
    O --> c3["Taquiarritmia ventricular"]
    O --> c4["Extrasistolia frecuente"]
    O --> c5["Ruido"]
```

| Capa | Salida | Parámetros | MAC |
| --- | :---: | :---: | :---: |
| Entrada (10 rasgos, INT8) | 10 | — | — |
| Densa + ReLU | 16 | 176 | 160 |
| Densa + softmax | 5 | 85 | 80 |
| **Total** | | **261** | **240** |

Los pesos ocupan 261 B en int8 más los sesgos en int32: menos de medio kilobyte. Las **pausas** y las **bradicardias**
no son clases de la red: las detectan reglas independientes, para que funcionen aunque la red se equivoque.

## Datos

No hay pacientes: el conjunto de entrenamiento lo genera la propia simulación con la **misma cadena de procesado**
que usa el wearable ([`dataset.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/dataset.ts)).

- **1 500 episodios por clase** (el modelo publicado se entrenó con `EPISODES=1500`; el script usa 900 por
  defecto) con frecuencia cardíaca, actividad y calidad de señal al azar (por ejemplo, la TV entre
  125 y 230 lpm; el ruido, con actividad alta y electrodos ruidosos o despegados).
- Cada episodio da **3 ventanas** de 8 s (la primera, que calienta el detector, se descarta): **22 500 ventanas** de
  entrenamiento.
- **Dos resoluciones**: la mitad de los episodios pasa por la ruta de señal completa (síntesis a 256 Hz y
  Pan–Tompkins muestra a muestra) y la otra mitad por un modelo estadístico del detector latido a latido, de modo que
  la misma red sirve a cualquier velocidad de simulación.
- **Etiquetas por contenido**: en el ritmo con extrasístoles, una ventana sin ningún latido ventricular se etiqueta
  como normal.
- **Prueba**: 7 500 ventanas de 500 episodios por clase (un tercio de los de entrenamiento) generados con **otra
  semilla**.

## Entrenamiento

Escrito desde cero en TypeScript, sin bibliotecas de aprendizaje automático
([`train-classifier.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/scripts/train-classifier.ts)):

| Hiperparámetro | Valor |
| --- | --- |
| Inicialización | He (normal, `√(2 / fan_in)`) |
| Optimizador | Adam (β₁ = 0,9, β₂ = 0,999) |
| Pérdida | entropía cruzada + regularización L2 (1e-4) en los pesos |
| Épocas · lote | 80 · 64 |
| Tasa de aprendizaje | 0,004, reducida al 30 % en el último 30 % de las épocas |
| Normalización | media y desviación de cada rasgo en el entrenamiento |

```bash
EPISODES=1500 npm run train:classifier   # como el modelo publicado: 22 500 + 7 500 ventanas
npm run train:classifier                 # por defecto, 900 episodios por clase
EPISODES=300 npm run train:classifier    # más rápido, para probar
```

El script guarda el modelo cuantizado y sus métricas en
[`rhythm-model.json`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/rhythm-model.json), que es lo que carga el simulador.

## Cuantización INT8

Después de entrenar en coma flotante, el modelo se cuantiza **tras el entrenamiento** para ejecutarse como lo haría
TensorFlow Lite Micro:

1. **Entradas**: los rasgos normalizados se dividen por una escala calibrada con el **percentil 99,9** de sus valores
   absolutos y se redondean a int8.
2. **Pesos**: una escala **por neurona** (el máximo absoluto de su fila / 127).
3. **Sesgos**: int32, en la escala producto de la entrada y del peso.
4. **Capa oculta**: acumulador int32, ReLU y **recuantización** a int8 con una escala calibrada sobre las activaciones
   reales.
5. **Salida**: se descuantizan los logits y se aplica softmax para dar probabilidades.

```typescript
for (let j = 0; j < m.hidden; j++) {
  let acc = m.b1[j]; // sesgo int32
  const row = j * m.inputs;
  for (let i = 0; i < m.inputs; i++) acc += m.w1[row + i] * this.xq[i]; // int8 × int8
  const real = acc * m.inputScale * m.w1Scale[j];
  this.hq[j] = real > 0 ? clampInt8(Math.round(real / m.hiddenScale)) : 0; // ReLU y vuelta a int8
}
```

> [!TIP]
> Con 240 multiplicaciones por ventana la inferencia dura microsegundos. El gasto de energía del procesado
> (0,065 mA) lo dominan el filtrado y la detección de QRS, no la red.

## Resultados

![Ventanas de ECG con los QRS detectados y la salida de la red](https://raw.githubusercontent.com/Pablo-Caballero-Maria/simulador-iot-icc/main/docs/img/ecg-ventanas.webp)

Con las 7 500 ventanas de prueba, la red INT8 acierta el **99,49 %**, exactamente lo mismo que en coma flotante:
la cuantización no cuesta exactitud.

| Clase | Sensibilidad | VPP |
| --- | :---: | :---: |
| Normal | 99,3 % | 99,2 % |
| FA o flúter | 99,5 % | 99,5 % |
| Taquiarritmia ventricular | **100 %** | **100 %** |
| Extrasistolia frecuente | 98,7 % | 98,8 % |
| Ruido | 100 % | 99,9 % |

![Matriz de confusión](https://raw.githubusercontent.com/Pablo-Caballero-Maria/simulador-iot-icc/main/docs/img/matriz-confusion.webp)

Dentro de la simulación, durante una semana normal, la red clasifica bien el **99,8 % de 75 600 ventanas** sin
ninguna falsa alerta. El panel **Datos → Clasificador del wearable** del simulador muestra en directo su matriz de
confusión frente al ritmo real del paciente.

## Límites

> [!WARNING]
> La red solo ha visto señales del mismo modelo con el que se prueba: las cifras demuestran que la cadena funciona,
> no cómo se comportaría con pacientes.

Para un producto real, la memoria propone:

- entrenar con bases de **PhysioNet** y con registros del propio parche frente a Holter (la derivación torácica no
  coincide con la de las bases), con aumento de datos y pesos por clase;
- evaluar con **pacientes distintos** de los de entrenamiento siguiendo **AAMI EC57**, con objetivos de sensibilidad
  ≥ 95 % en TV sostenida y FV, y sensibilidad ≥ 90 % con VPP ≥ 80 % en FA ≥ 30 s;
- vigilar cada mes la tasa de alertas y el VPP, y llevar cualquier cambio de modelo por el control de cambios del MDR;
- una CNN sobre la señal completa solo si los datos reales la justifican.

## Código

| Fichero | Qué hace |
| --- | --- |
| [`classes.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/classes.ts) | las cinco clases y sus etiquetas |
| [`features.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/features.ts) | los diez rasgos y el índice de calidad |
| [`classifier.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/classifier.ts) | la inferencia entera |
| [`dataset.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/dataset.ts) | generación de ventanas etiquetadas |
| [`train-classifier.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/scripts/train-classifier.ts) | entrenamiento, cuantización y evaluación |
| [`rules.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/rules.ts) | las reglas de alerta alrededor de la red |
| [`wearable.test.ts`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/sim/wearable/wearable.test.ts) | tests del detector, la red, las reglas y la energía |
