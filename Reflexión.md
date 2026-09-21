# Reflexión final

**¿Qué métrica fue más sensible y por qué?**
`register_failed`. Detectó los `DUPLICATED` (0,22 % en stress, 65 % en CI) aunque el HTTP siempre fue 200. El p95 apenas cambió entre escenarios.

**¿Cuál fue el principal cuello de botella y cómo lo mitigaste?**
El propio equipo: sin pausas, k6 y el servicio saturaban la CPU y aparecieron `connection refused`. Se mitigó con `SLEEP_MS=100`. En el código, el candidato es la conexión nueva por operación (PERF-03), que no se midió.

**¿Qué cambiarías del diseño para mejorar el rendimiento?**
Usar un pool de conexiones (HikariCP), generar ids únicos entre corridas y separar el inyector del servicio.