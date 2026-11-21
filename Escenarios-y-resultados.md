El simulador incluye diez escenarios guiados. Cada uno explica **qué observar** y se puede pausar, acelerar o
alterar en cualquier momento desde **Parámetros** y **Provocar**.

| Escenario | Qué demuestra |
| --- | --- |
| Un día normal | vectores horarios, pesaje a las 07:10, índice a las 08:00, toma basal a las 09:00, paseo fuera de alcance |
| Taquicardia ventricular | aviso local sin esperar a la red, desglose de retardos hasta la consola, ambulancia |
| Fibrilación auricular | alerta de clase 2 a los 32 s (cuatro ventanas), confirmada con la tira en la estación |
| Pausa de 6 segundos | la regla de pausa (≥ 4 s) salta aunque la red no la haya visto nunca |
| Descompensación congestiva | diez días en un minuto: índice, propuesta, firma y dispensación |
| Corte de la red móvil | tres horas sin datos con una taquicardia en medio: alarma local, SMS y envío diferido |
| Fuera de casa | FA lejos de la estación: LE Coded, desconexión, datos en la flash |
| Seguridad: órdenes falsas | firma inventada y orden repetida, rechazadas |
| Escenario base: todo a la nube | 6 064 bit/s en bruto: 70 MB al día y una alerta que depende de la red |
| Batería baja | avisos al 20 % y al 10 %, modo de solo alarmas al 5 % |

![Recorrido de una alerta crítica](https://raw.githubusercontent.com/Pablo-Caballero-Maria/simulador-iot-icc/main/memoria/figuras/fig2-alerta-critica.png)

## Resultados frente a los objetivos

Las cifras salen del script `npm run results`, que ejecuta los escenarios con varias semillas
([`resultados.json`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/data/resultados.json)):

| Requisito | Objetivo | Resultado | ¿Cumple? |
| --- | --- | --- | :---: |
| Aviso local (OE-4) | ≤ 5 s | 50 ms desde la confirmación; una pausa de 6 s avisa a los 4 s | ✅ |
| Alerta crítica a la consola, p95 (OE-4) | ≤ 30 s | 4,0 s con LTE-M y 16,6 s con NB-IoT (10 ejecuciones de cada) | ✅ |
| Datos por la red móvil (OE-5) | ≤ 100 KB/día | 53 KB/día en una semana normal; 86,2 KB en un día con tres tiras | ✅ |
| Autonomía del wearable (OE-5) | ≥ 14 días con el 80 % | 36,8 días (46,1 con la batería nueva); el escenario base, 11,5 | ✅ |
| Clasificador del wearable (OE-2) | sensibilidad ≥ 95 % en TV | 100 % en TV; acierta el 99,8 % de 75 600 ventanas de una semana | ✅ (datos sintéticos) |
| Antelación de la congestión (OE-3) | ≥ 5 días | 5,2 días antes del ingreso que se habría producido | ✅ (en el modelo) |
| Falsas alertas de congestión (OE-3) | ≤ 2 por paciente-año | ninguna en 180 días de paciente estable | ✅ (en el modelo) |
| Sin red móvil durante 3 h (RF-08) | alarmas locales y envío diferido | aviso local en 50 ms, SMS a los 36 s y envío al volver | ✅ |
| Seguridad del dispensador (OE-8) | ninguna dosis no firmada | rechaza la firma falsa y la orden repetida | ✅ |

## Procesar en el borde frente a enviarlo todo

| Magnitud | Base (en bruto) | Optimizado | Ahorro |
| --- | ---: | ---: | ---: |
| Wearable → estación | 65,5 MB/día | 47,7 KB/día | 99,93 % |
| Estación → nube, con transporte | 70,4 MB/día | 86,2 KB/día | 99,88 % (×817) |
| Corriente media del wearable | 0,491 mA | 0,153 mA | 68,9 % |
| Autonomía (85 % de 200 mAh) | 14,4 días | 46,3 días | ×3,2 |
| Alerta de TV en la consola (mediana) | 12,6 s | 2,8 s | — |

<details>
<summary><b>El estudio económico</b></summary>

La página **Economía** del simulador convierte el apartado 6.15 de la memoria en una calculadora. Con los datos
españoles de reingreso, el escenario base recupera la inversión en unos 78 meses; hacerlo en tres años exige dirigir el
sistema a pacientes de alto riesgo (al menos 0,40 hospitalizaciones por IC al año).

![Flujo de caja acumulado en los tres escenarios](https://raw.githubusercontent.com/Pablo-Caballero-Maria/simulador-iot-icc/main/memoria/figuras/fig4-flujo-de-caja.png)

</details>
