# Conclusiones técnicas

- Los cuatro escenarios cumplen los SLO. Los tiempos son de submilisegundo porque el servicio y k6 corren en la misma máquina, sin red: sirven para ver la forma, no como capacidad real.
- El p95 del cliente (1,28 ms) es mayor que el del servidor (0,36 ms): la diferencia es red local, cliente y cola. El código de negocio no es el cuello de botella.
- Hallazgos (ver `defectos.md`): PERF-01 y PERF-04 son estado de prueba (`DUPLICATED` por ids repetidos); PERF-02, el equipo se saturaba sin pausas; PERF-03, `RegistryRepository` abre una conexión nueva por operación (sin pool).
- Trade-off: `SLEEP_MS=100` hace la carga más realista y estable, pero baja el throughput.