# Resultados

| Escenario | p95 | Promedio | Máx. | req/s | http_req_failed | register_failed | SLO |
|---|---|---|---|---|---|---|---|
| Baseline (sin pausa) | 1,50 ms | 0,44 ms | 64,2 ms | 33.919 | 0 % | 0 % | Cumple |
| Carga (SLEEP 100) | 0,73 ms | 0,21 ms | 101,3 ms | 1.703 | 0 % | 0 % | Cumple |
| Estrés (SLEEP 100) | 0,56 ms | 0,14 ms | 70,9 ms | 4.374 | 0 % | 0,22 % | Cumple |
| Negocio voters | 0,86 ms | 0,30 ms | 57,1 ms | 198,5 | 0 % | 0 % | Cumple |

## Cliente vs. servidor (misma corrida de 2 min)
| | p95 |
|---|---|
| k6 (cliente) | 1,28 ms |
| Actuator (servidor) | 0,36 ms |

Hilos JVM (`jvm.threads.live`): 108 durante carga (pico observado), 33 en reposo.

## Comparación con baseline
Load, stress y voters tienen un p95 menor que el baseline (0,56 a 0,86 ms frente a 1,50 ms). No es una mejora: el baseline se ejecutó sin pausas y los demás con `SLEEP_MS=100`, así que las cargas no son comparables entre sí.

Evidencias: `perf/results/summary-*.json` en el repositorio.