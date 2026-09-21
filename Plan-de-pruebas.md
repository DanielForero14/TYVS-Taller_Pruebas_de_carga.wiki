# Plan de pruebas

- **Alcance:** `POST /register`.
- **Body:** `{"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true}`. Respuesta esperada: `200 OK` con cuerpo `VALID`.
- **SLO:** p95 < 300 ms, p99 < 800 ms, error < 1 %.
- **Datos:** `perf/data/persons.csv` y `perf/data/voters.csv` (512 filas con columna `expected`). Ids únicos por VU e iteración.
- **Ambiente:** portátil local, Java 22, servicio y k6 en la misma máquina.
- **Riesgos:** k6 y servicio compiten por CPU; H2 conserva ids entre corridas (`DUPLICATED`); sin pausas el equipo satura.