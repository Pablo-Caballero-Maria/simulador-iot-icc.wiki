## Entorno

Requisitos: **Node.js ≥ 22** (la CI usa 24) y, para la prueba de humo, Chrome o Chromium.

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
| `npm run test:coverage` | los mismos, con cobertura de `src/sim` y `src/lib` (`coverage/`) |
| `npm run test:e2e` | prueba de humo en Chrome sin interfaz (antes, `npm run build`; `CHROME_PATH` si Chrome no está en la ruta habitual) |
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
| `src/sim/simulation.test.ts` | 18 | integración de todos los escenarios |
| `src/components/__tests__` | 7 | componentes con Testing Library, la consola conectada al motor y el panel lateral |
| **Total** | **95** | más la prueba de humo en Chrome (`scripts/smoke.mjs`) |

## Integración continua

```mermaid
flowchart LR
    P(["push / PR"]) --> Q["Lint, tipos y formato"]
    P --> T["Tests y cobertura"]
    P --> B["Build y prueba de humo"]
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
