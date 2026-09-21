# Ejecución

Servicio (dentro de `registraduria/`):
    mvn -DskipTests clean package
    java -jar target/registraduria-1.0-SNAPSHOT.jar

Pruebas (desde la raíz del repo):
    k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=baseline perf/scripts/register_person_k6.js
    k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=load --env SLEEP_MS=100 perf/scripts/register_person_k6.js
    k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=stress --env SLEEP_MS=100 perf/scripts/register_person_k6.js
    k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=baseline --env SLEEP_MS=100 perf/scripts/register_voter_k6.js

El servicio se reinició antes de cada escenario. **CI:** workflow `perf-tests` (`.github/workflows/perf.yml`): empaqueta, levanta el servicio, instala k6 y corre baseline y verificación de negocio con gates (exit code 99 si se cruza un umbral). Última ejecución: Success. Artefactos: `perf/results/summary-*.json`.