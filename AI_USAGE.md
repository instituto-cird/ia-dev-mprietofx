# AI_USAGE.md · Registro de uso de IA

> Este archivo documenta el **origen** del trabajo: qué hizo la IA, qué hizo la persona y cómo se verificó. Se completa en cada laboratorio. En las revisiones y en la defensa final se puede preguntar por cualquier entrada. El formato es un criterio del programa.

## Cuándo registrar

**Se registra cuando hubo una decisión, no cuando hubo un autocompletado.**

Se registra si:
- El pedido se reescribió tres veces o más hasta obtener el resultado
- La salida no funcionó al primer intento y hubo que depurarla
- Se aceptó un diseño que la persona no había pensado antes
- Se **rechazó** una sugerencia (por seguridad, rendimiento o corrección)
- La IA **inventó** algo (librería, función, dato) y se detectó
- Un agente modificó varios archivos o ejecutó comandos
- Se usó IA para diagnosticar un error

No hace falta registrar el autocompletado de un `import`, de un nombre de variable o de un bloque que la persona iba a escribir de todos modos.

> **Regla práctica:** si dentro de tres meses no se va a recordar por qué el código quedó así, se registra.

## Niveles de autonomía

Se usan los cinco niveles de Feng, McDonald y Zhang (2025), definidos por el rol de la persona frente al agente: **1 operador** (la persona planifica y ejecuta; la IA sugiere a pedido) · **2 colaborador** (trabajo compartido; la persona puede tomar el control) · **3 consultor** (el agente planifica y ejecuta; la persona orienta en momentos clave) · **4 aprobador** (el agente trabaja solo; la persona destraba bloqueos y aprueba acciones importantes) · **5 observador** (la persona solo revisa el registro o detiene al agente).

Fuente: Feng, K. J. K., McDonald, D. W. y Zhang, A. X. (2025). *Levels of Autonomy for AI Agents*. arXiv:2506.12469. Preprint sin revisión por pares.

---

## Entradas

### Entrada 000 · Lab 0 · Onboarding

| Campo | Detalle |
|---|---|
| Fecha | 2026-11-12 |
| Herramienta | Antigravity IDE|
| Nivel de autonomía | 1 operador |
| Para qué se usó | |
| Qué hizo la IA | |
| Qué hubo que corregir o rehacer | nada |
| Cómo se verificó | (prueba, verificar que en status figure REDME.md y AI_USAGE.md) |
| Qué decisión fue propia | todas |
| Commit o PR | |

<!-- Copiar el bloque de la entrada para cada nueva (001, 002…) -->

### Entrada 001 · Lab 1 · Comparación de modelos y decisión

| Campo | Detalle |
|---|---|
| Fecha | 2026-11-28 |
| Herramienta | Antigravity IDE |
| Nivel de autonomía | 2 colaborador |
| Para qué se usó | Diagnosticar errores de Git (`.env` en carpeta padre, rama sin commits en el PR) y completar las secciones 2 y 5 de `lab1/DECISION.md`. |
| Qué hizo la IA | Verificó el estado del repositorio y las pruebas de CI locales, explicó comandos de Git (`check-ignore`, `switch`, `pull`) y redactó las secciones 2 y 5 de `lab1/DECISION.md` a partir de los CSV medidos. |
| Qué hubo que corregir o rehacer | Revisar los números y confirmar que coincidieran con `resumen.md` y los tres CSV de `lab1/resultados/`. |
| Cómo se verificó | Ejecución de `ruff check .`, `pytest -q --cov=app --cov-fail-under=60` y lectura de `lab1/DECISION.md` y `git status`. |
| Qué decisión fue propia | Ejecución de las corridas, análisis de los reclamos clave (R07, R17, R20) y definición de la regla de ruteo. |
| Commit o PR | Rama `lab1/comparar-modelos` |

---

## Resumen por laboratorio

Al cerrar cada laboratorio se completa una fila. Al final del programa, cada participante tiene sus propios números de **autonomía** y **retrabajo**, dos métricas que aparecen en descripciones de puestos de equipos que trabajan con agentes (revisadas por el programa en 2026, uso interno).

| Lab | Entradas | Nivel más usado | Parte hecha por el agente (aprox. %) | Parte que hubo que rehacer (aprox. %) |
|---|---|---|---|---|
| Lab 0 | | | | |
| Lab 1 | 1 | 2 colaborador | 25 % | 0 % |
| Lab 2 | | | | |
| Lab 3 | | | | |
| Lab 4 | | | | |
