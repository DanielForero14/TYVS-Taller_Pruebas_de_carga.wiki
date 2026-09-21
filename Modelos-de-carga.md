# Modelos de carga

- **Cerrado (VUs):** se fija el número de usuarios simultáneos. Es el que usan baseline, load y stress. Si el sistema se degrada, los usuarios envían menos peticiones.
- **Abierto (RPS):** se fija cuántas peticiones llegan por segundo (escenario `arrival`). Es más parecido al tráfico real. No se ejecutó en este taller.

Se usaron rampas (ramp-up/ramp-down) en load y stress. Las pruebas load y stress usaron una pausa de usuario (`SLEEP_MS=100`); el baseline se ejecutó sin pausa.