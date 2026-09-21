# Tipos de pruebas ejecutadas

| Tipo | Forma | Duración | Para qué | Ejecutada |
|---|---|---|---|---|
| Baseline | 20 VUs constantes | 5 min | Referencia para comparar | Sí |
| Carga (load) | 0→200 VUs, meseta 10 min | 14 min | Demanda esperada | Sí |
| Estrés (stress) | 200→600 VUs | 10 min | Buscar el límite | Sí |
| Negocio (voters) | 20 VUs, valida resultado esperado | 5 min | Verificar respuestas correctas bajo carga | Sí |
| Spike | 50→300→50 VUs | 4 min | Recuperación tras pico | No |
| Soak | 100 VUs | 2 h | Fugas de memoria | No |