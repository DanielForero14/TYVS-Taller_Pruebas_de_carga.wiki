# Mejoras propuestas

1. Agregar un pool de conexiones (HikariCP) en `RegistryRepository` y repetir la medición (antes/después). Está pendiente: no se midió su efecto.
2. Generar ids únicos entre corridas (o reiniciar el servicio automáticamente) para eliminar los `DUPLICATED`.
3. Ejecutar k6 y el servicio en máquinas separadas.
4. Programar stress y soak de forma nocturna en CI.
5. Actualizar las acciones del workflow (avisos de versiones obsoletas).