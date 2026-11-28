# Lab 1 · Decisión

## 1. Tabla de resultados

| Configuración | Aciertos | Inválidas | Tokens | Segundos | Costo estimado (USD) |
|---|---|---|---|---|---|
| cascada-armada | 20/20 | 0 | 19525 | 127.3 | 0.0 |
| nube-chico | 20/20 | 0 | 17516 | 101.8 | 0.0 |
| nube-grande | 20/20 | 0 | 5805 | 74.4 | 0.0 |


## 2. Gráfico

![Aciertos contra gasto](resultados/grafico.svg)

Las tres configuraciones empataron en calidad con 20/20 aciertos y 0 respuestas inválidas, pero `nube-grande` domina claramente a las otras dos en eficiencia: usó 5.805 tokens y 74,4 s frente a los 17.516 tokens (101,8 s) de `nube-chico` y los 19.525 tokens (127,3 s) de `cascada-armada`. Es decir, `nube-grande` logra la misma precisión con aproximadamente un tercio de los tokens y menor latencia, ubicándose más arriba y a la izquierda en el gráfico. Como los modelos gratuitos (`:free`) reportan costo 0.0 USD, en producción con tarifas reales convendría verificar si el precio por token de `nube-grande` sigue compensando su menor consumo de salida.

## 3. Casos importantes

Reclamo R17 (sospecha_fraude): confianza baja en las tres configuraciones; la cascada escaló y nube-grande siguió en baja. Acertó, pero es el único caso que la cascada no resuelve: categoría de alto riesgo → debe ir a revisión humana.

Reclamo R07 (reembolso_pendiente): nube-chico respondió bien pero con confianza baja (1810 tokens de salida, 17.91 s); la cascada escaló y quedó en 22.85 s, el reclamo más lento. El escalamiento no cambió la respuesta, solo sumó gasto.

Reclamo R20 (cobro_duplicado): nube-grande dio confianza baja y nube-chico alta, ambos correctos. La confianza autodeclarada no es consistente entre modelos, así que no sirve sola como señal de error.


## 4. Regla de ruteo de modelos

| Tarea | Modelo o configuración | Por qué se elige | Riesgo y privacidad | Cuándo escalar |
|---|---|---|---|---|
| Clasificar reclamos de rutina (consulta, error_tecnico, cobro_duplicado) | nube-grande directo | 20/20 aciertos con ~1/3 de los tokens y menos segundos que nube-chico o la cascada (sección 1). Falta comparar precio por token real: costo_usd vino en 0. | Ambos modelos son en la nube: el texto del reclamo sale de la organización. Quitar o enmascarar datos personales y de tarjeta antes de enviar. | Si responde con confianza baja (R17, R20) → revisión humana; no hay modelo mayor al cual subir. |
| Reclamos de reembolso_pendiente | nube-grande directo; nube-chico solo si su precio por token compensa ~5x más tokens de salida | nube-chico acertó pero marcó baja en R07 y R16 y generó salidas largas; la cascada sumó tiempo sin cambiar la respuesta. | Impacto económico para el cliente; registrar la categoría y la confianza para auditoría. | Confianza baja o monto alto → agente humano antes de procesar el reembolso. |
| Reclamos de sospecha_fraude | nube-grande + revisión humana obligatoria | Riesgo alto: R17 quedó en confianza baja en las tres configuraciones, aunque acertó. | Datos financieros sensibles; minimizar lo que se envía y conservar registro de quién decidió. | Siempre: ninguna acción automática sin validación humana. |
| Si se usa la cascada-armada (nube-chico → nube-grande) | Escalar solo con confianza baja de nube-chico | Escaló 6 de 20; en los 6 nube-chico ya había acertado, así que en esta muestra solo agregó tokens y tiempo. | Un reclamo escalado se envía dos veces a la nube (más exposición de datos). | Si nube-grande también da baja → humano. Revisar la regla con más datos y precios reales. |


## 5. Lo que el chequeo no verifica

En esta muestra de 20 reclamos no hubo ningún caso en que un modelo se equivocara con confianza alta (las tres configuraciones obtuvieron 20/20 aciertos y 0 respuestas inválidas). Sin embargo, el chequeo actual solo verifica que el JSON sea válido y que la confianza autodeclarada sea `"alta"`, sin comprobar si la categoría es realmente correcta. Esto es riesgoso porque la confianza autodeclarada no está calibrada ni es consistente entre modelos: en el reclamo ambiguo R20 (`cobro_duplicado`), `nube-chico` declaró confianza alta mientras `nube-grande` marcó confianza baja, y en los 6 casos donde la cascada escaló (R04, R07, R14, R16, R17 y R19) `nube-chico` ya había acertado.

Para mejorar el chequeo en producción se podrían combinar:
- **Reglas deterministas de riesgo:** forzar escalamiento a revisión humana ante categorías críticas (`sospecha_fraude`) o señales explícitas en el texto (montos altos, palabras clave de fraude o bloqueos de cuenta), sin depender de la confianza del modelo.
- **Evaluación externa y muestreo continuo:** medir los errores silenciosos (confianza alta con categoría incorrecta) sobre un conjunto más grande con etiquetas humanas o un modelo juez calibrado contra esas etiquetas.
- **Doble chequeo en casos ambiguos:** usar un segundo modelo independiente o pedir una justificación breve contrastada con definiciones de categoría cuando el reclamo mencione más de un síntoma.


