# Taller de Pruebas de Carga y Rendimiento

**Sistema bajo prueba:** servicio `registraduria` (Spring Boot 2.7 + H2 en memoria), endpoint `POST /register`.

**Objetivos de rendimiento (SLO):**
- p95 ≤ 300 ms
- p99 ≤ 800 ms
- Tasa de error < 1 %
- Throughput de referencia ≥ 100 req/s

**Herramienta:** k6 v2.2.0. **Equipo:** portátil Windows 11, k6 y servicio en la misma máquina.

**Páginas:** Tipos de pruebas · Modelos de carga · Plan de pruebas · Ejecución · Resultados · Conclusiones · Mejoras · Reflexión
