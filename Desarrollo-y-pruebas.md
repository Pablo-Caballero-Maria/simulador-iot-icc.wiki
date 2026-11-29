## Entorno

Requisitos: **Node.js 24** y, para los tests de extremo a extremo, el Chromium de Playwright
(`npx playwright install chromium`) u otro navegador con `PW_CHANNEL` o `PW_EXECUTABLE_PATH`.

```bash
git clone https://github.com/Pablo-Caballero-Maria/simulador-iot-icc.git
cd simulador-iot-icc
npm install
npm run dev          # http://localhost:3000
```

| Orden | Qué hace |
| --- | --- |
| `npm run dev` | servidor de desarrollo |
| `npm run build` · `npm start` | compilación y servidor de producción |
| `npm test` | tests unitarios y de integración (Vitest) |
| `npm run test:coverage` | los mismos, con cobertura de `src/sim`, `src/lib`, `src/hooks` y `src/sw` (`coverage/`) |
| `npm run test:e2e` | tests de extremo a extremo con Playwright (antes, `npm run build`) |
| `npm run check` | lint, tipos, formato y tests |
| `npm run train:classifier` | reentrena y cuantiza la red del wearable |
| `npm run results` | ejecuta los escenarios con varias semillas y guarda las cifras de la memoria |

## Tests

| Suite | Tests | Qué cubre |
| --- | ---: | --- |
| `src/sim/core` | 10 | planificador de eventos, generador aleatorio, estadística |
| `src/sim/wearable` | 21 | detector de QRS (sensibilidad y VPP ≥ 99 %), exactitud de la red, formatos binarios, reglas, energía (ecuaciones 1, 2 y 4 de la memoria) |
| `src/sim/protocols` | 28 | vectores de la RFC 8949, tamaños MQTT y TLS, SenML, FHIR |
| `src/sim/station` | 11 | dispensador y firma, índice de congestión, enlaces |
| `src/sim/simulation.test.ts` · `src/sim/experiments.test.ts` | 19 | integración de todos los escenarios; la semana normal de «Compruébalo en tu navegador» |
| `src/sim/host.test.ts` | 5 | la simulación del Web Worker: fotos en datos planos, presupuesto de cálculo, mensajes nuevos, acciones del usuario y lo mismo a través de Comlink |
| `src/components/__tests__` | 12 | componentes con Testing Library, la consola conectada al motor (un `MessageChannel` hace de worker), el panel lateral, el botón del tema, el esqueleto de la escena 3D, la calculadora (deslizador, valor exacto y fuera de rango) y la semana simulada con un worker falso que habla Comlink |
| `src/lib`, `src/sw` | 29 | el tema, la luz del día de la escena, los supuestos económicos (zod), el worker de la semana normal y su caché (TanStack Query), las cabeceras de seguridad, qué guarda el *service worker* y que sirva los scripts de los workers con su URL |
| **Total** | **135** | más los 18 tests de extremo a extremo de Playwright |

## Tests de extremo a extremo

**18 tests de Playwright** en [`e2e/`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/tree/main/e2e)
contra el build de producción (`next start`), en Chromium con WebGL por software (SwiftShader) para que la escena 3D
se dibuje sin GPU. Cualquier error en la consola del navegador, y cualquier violación del CSP, hace fallar el test.

| Fichero | Qué recorre |
| --- | --- |
| `inicio.spec.ts` | el recorrido guiado, que la escena 3D se dibuje, la barra superior con los diez escenarios y el icono de la web |
| `escenarios.spec.ts` | **taquicardia ventricular** (la red la detecta y la alerta llega a la consola), **fibrilación auricular** (la red la clasifica y se avisa a enfermería) y **órdenes falsas** (rechazadas por firma y por repetidas) |
| `paneles.spec.ts` | datos y clasificador, mensajes con bytes reales, parámetros; un panel cada vez |
| `paginas.spec.ts` | «Cómo funciona», con la semana normal repetida en el navegador, y el estudio económico, que recalcula al cambiar un supuesto y explica un valor fuera de rango |
| `seguridad.spec.ts` | las cabeceras de seguridad en páginas y ficheros, y que el CSP bloquee un script de otro sitio |
| `offline.spec.ts` | abrir sin conexión páginas no visitadas y el simulador; el tema oscuro, que se recuerda al recargar |

## Sin conexión, tema y carga

- Un *service worker* de [Serwist](https://serwist.pages.dev) (`src/sw/`, servido en `/serwist/sw.js`) precachea el
  build (three.js y la red neuronal incluidas) y descarga las tres páginas al instalarse: tras la primera visita el
  simulador, que corre entero en el navegador, funciona sin conexión. Con `cacheComponents`, su ruta se prerenderiza
  con `"use cache"` (Serwist marca la suya como estática con `dynamic`, que ahí no existe).
- **Tema** claro (el de siempre, predeterminado) u oscuro, con el botón de la barra superior. El oscuro refleja en
  `@layer theme` la paleta de Tailwind que usa la interfaz (50 ↔ 950…), así que los componentes no necesitan variantes
  `dark:`; el cielo de la escena 3D y el papel del ECG cambian con él (`src/lib/theme.ts`, `src/hooks/useTheme.ts`).
- **Solo Tailwind**: `src/app/globals.css` guarda únicamente su configuración (tema, animaciones, variante `dark:` y
  paleta oscura); todo el estilo son clases en cada elemento, lo de la página en `<html>` y `<body>`, y las
  combinaciones repetidas (la barra de desplazamiento fina, el `<summary>` sin triángulo) en
  `src/components/ui/classes.ts`.
- **Esqueletos**: la silueta de la escena 3D mientras se descarga three.js, y las páginas de texto al navegar.

## Telemetría

En producción, Vercel Web Analytics (visitas, sin cookies) y Speed Insights (Core Web Vitals de visitas reales) se
incluyen solo en el build que hace Vercel (`VERCEL=1`, ver
[`VercelTelemetry.tsx`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/src/components/ui/VercelTelemetry.tsx)),
así que ni el desarrollo local ni la CI cargan sus scripts.

## Integración continua

```mermaid
flowchart LR
    P(["push / PR"]) --> Q["Lint, tipos y formato"]
    P --> T["Tests y cobertura"]
    P --> B["Build y Playwright"]
    P --> C["CodeQL"]
    Q & T & B --> I["Insignia de cobertura<br/>rama badges"]
```

- [`ci.yml`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/.github/workflows/ci.yml): cada ejecución deja un **resumen de la cobertura** en la página de la
  ejecución y el informe completo como artefacto; en `main`, publica la insignia del README en la rama `badges`
  (que Vercel no despliega).
- [`codeql.yml`](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/.github/workflows/codeql.yml): análisis de seguridad del TypeScript y de los *workflows*, en cada
  *push*, *pull request* y cada lunes.
- [Dependabot](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/.github/dependabot.yml): actualizaciones semanales de npm y de las Actions, y alertas y
  correcciones de seguridad.
- Escaneo de secretos con protección al hacer *push*.

## Versiones

El proyecto usa [versionado semántico](https://semver.org/lang/es/) y anota los cambios en
[CHANGELOG.md](https://github.com/Pablo-Caballero-Maria/simulador-iot-icc/blob/main/CHANGELOG.md). Para publicar una versión:

1. mueve lo de *Sin publicar* a una sección nueva con la versión y la fecha, y actualiza los enlaces del final;
2. sube la versión en `package.json` y `CITATION.cff`;
3. etiqueta y publica: `git tag -a vX.Y.Z -m "vX.Y.Z" && git push --tags`, y crea la *release* en GitHub con las
   notas del registro de cambios.

## Despliegue

Vercel construye y publica cada *push* a `main` en [simulador-iot-icc.vercel.app](https://simulador-iot-icc.vercel.app);
el resto de ramas reciben una vista previa.

## Librerías de la interfaz y seguridad

| Pieza | Para qué |
| --- | --- |
| Comlink | los dos Web Workers: la simulación en vivo (`src/lib/simulation.worker.ts`, con `src/sim/host.ts`) y la semana normal (`src/lib/normal-week.worker.ts`); la página llama a sus funciones y recibe promesas |
| zustand | el estado de la interfaz y el bucle que pide al worker que avance en cada fotograma (`src/lib/sim-store.ts`) |
| TanStack Query | la semana normal simulada en un Web Worker, guardada por semilla (`src/lib/reproduce.ts`) |
| React Hook Form + Zod | los supuestos de la calculadora económica (`src/lib/economics-form.ts`); Zod también valida la petición y el resultado del worker de la semana normal y va sin `eval` (`src/lib/zod.ts`) |
| Motion | los pasos del recorrido, el cambio de herramienta y las filas nuevas; nada si se pide reducir el movimiento |

Las **cabeceras de seguridad** (`src/lib/security-headers.ts`, aplicadas en `next.config.ts`): Content Security Policy
(solo la propia web; `blob:` para el worker que monta troika para el texto 3D), HSTS, `nosniff`, sin incrustar,
`Referrer-Policy`, `Cross-Origin-Opener-Policy` y `Permissions-Policy`. En Vercel, el Firewall registra las sondas de
escáneres y el tráfico de bots.

## La escena 3D

Low-poly y ligera: `src/components/scene/Props.tsx` reúne los elementos reutilizables (árboles, farolas, bancos,
coches, casas, vallas, ventanas…) y dibuja con instancias los que se repiten; `Neighborhood.tsx` coloca el barrio,
`House.tsx` la casa y el jardín e `Infrastructure.tsx` la torre, la nube, el hospital y la ambulancia. Los muebles y el
decorado quedan fuera de los recorridos del paciente y de la ambulancia. Las farolas se encienden al anochecer con la
hora simulada (`src/lib/daylight.ts`).
