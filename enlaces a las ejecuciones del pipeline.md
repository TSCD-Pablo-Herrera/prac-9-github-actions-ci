# Enlaces a las ejecuciones del pipeline

Las ejecuciones están en el repositorio de trabajo: https://github.com/D4rk-h/tscd-p9-pathfinder/actions

## Ejecución correcta

- Ejecución: https://github.com/D4rk-h/tscd-p9-pathfinder/actions/runs/41468290267
- Commit `0e0020e`, push en `master`, 2 de noviembre de 2026.
- Jobs en verde: `archetype`, `build (ubuntu-22.04)`, `build (ubuntu-24.04)` y `coverage-check`.
- Resultado: `Coverage meets the threshold: 100.00%`
- Artefactos: `coverage-report` y `jar`. Caducan el 31 de enero de 2027; el primero está copiado en `reporte de cobertura/`.

## Ejecución fallida y su corrección

- Fallida: https://github.com/D4rk-h/tscd-p9-pathfinder/actions/runs/41465495517 (commit `d78bed9`)
- Error en `build`: `Rule violated for bundle pathfinder: instructions covered ratio is 0.33, but expected minimum is 0.80`
- Causa: `FileGraphLoader` no tenía ningún test.
- Corrección: se añadieron `FileGraphLoaderTest` y `GraphContainerEdgeCasesTest` (commit `fea82ed`).
- Corregida: https://github.com/D4rk-h/tscd-p9-pathfinder/actions/runs/41466678024, con 9 tests y `All coverage checks have been met.`

En la ejecución corregida, `coverage-check` pasaba con el porcentaje vacío, porque el comando del cookbook busca `<line-rate>` y JaCoCo no lo genera. Quedó resuelto en la ejecución correcta de arriba.

## Otras ejecuciones fallidas

| Ejecución | Commit | Causa | Corrección |
|---|---|---|---|
| [41467100795](https://github.com/D4rk-h/tscd-p9-pathfinder/actions/runs/41467100795) | `9523f9f` | YAML inválido: dos puntos y espacio en un `run` de una línea | Bloque `run: \|` |
| [41467332873](https://github.com/D4rk-h/tscd-p9-pathfinder/actions/runs/41467332873) | `d557bd3` | JaCoCo 0.8.10 no admite clases de Java 23 | Se hizo explícito el mensaje del test para diagnosticarlo |
| [41467751007](https://github.com/D4rk-h/tscd-p9-pathfinder/actions/runs/41467751007) | `3426fb4` | La misma, ya visible en el log | Matriz de sistemas operativos con JDK 21 |

## Pull request (tarea R3)

- Ejecución: https://github.com/D4rk-h/tscd-p9-pathfinder/actions/runs/41470759796
- `Guardar JAR` queda omitido, `Aviso en pull request` se ejecuta y solo se publica `coverage-report`.
