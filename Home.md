# TinyLearn-1K: Aprendizaje en silicio con menos de 1,000 compuertas

## Idea central y restricciones
- **Enfoque:** Fabricar el mecanismo de aprendizaje (perceptrón binario de 4 entradas con decisión `0 = Normal` o `1 = Anomalía`), no un modelo fijo preentrenado.
- **Presupuesto de área:** Máximo **1,000 compuertas equivalentes (GE)**, con meta interna menor a **800 GE**.
- **Arquitectura:** Digital, síncrona y sintetizable, con un solo sumador/acumulador reutilizado secuencialmente, aritmética *signed* sin multiplicadores de propósito general, tasa de aprendizaje $\eta = 1$ y saturación en `+7` y `-8`.
- **Limitación conocida:** Clasificador lineal binario; no resuelve problemas no linealmente separables como **XOR** (se documenta como prueba de limitación).

## Equipo participante
- Yona Padilla Macias
- Uriel Alejandro Vargas Serrano
- Jose Luis Martinez Juarez

