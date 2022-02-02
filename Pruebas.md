En esta sección se describen el conjunto de pruebas realizadas sobre el agente conversacional.

# Pruebas funcionales
Aquí se describe la batería de pruebas realizadas para comprobar la correcta ejecución de los casos de uso del sistema...

Aspectos a considerar:
* El agente debe ofrecer respuestas adecuadas en caso de error del servidor 
* El agente es capaz de mantener la consistencia en la interacción, incluso en caso de omisión de respuestas por parte del usuario
* El agente es capaz de mantener la consistencia en la interacción, incluso cuando el usuario ofrece respuestas inesperadas a las preguntas
* El agente es capaz de mantener la consistencia en la interacción, incluso cuando durante el transcurso de un caso de uso, el usuario invoca una intención diferente (otro caso de uso)

# Pruebas de Aceptación
## Caso de prueba 1: No aceptación de condiciones en solicitud de cita

1. Saluda al chatbot
2. Pide una cita médica
3. No aceptes el consentimiento para el tratamiento de tus datos
4. Despídete del chatbot

## Caso de prueba 2: Pedir ayuda

1. Saluda al chatbot
2. Pide ayuda al chatbot sobre cómo interactuar con él
3. Despídete del chatbot

## Caso de prueba 3: Elección primera fecha en solicitud de cita

1. Saluda al chatbot
2. Pide una cita médica
3. Acepta las condiciones (si no lo has hecho anteriormente)
4. La cita médica deberá ser presencial
5. Elige la primera fecha y hora de las ofrecidas por el agente
6. Despídete del chatbot

## Caso de prueba 4: Eliminar cita

1. Saluda al chatbot
2. Anula la cita médica solicitada anteriormente
3. Despídete del chatbot

## Caso de prueba 5: Elección otra fecha en solicitud de cita

1. Saluda al chatbot
2. Pide una cita médica
3. Acepta las condiciones (si no lo has hecho anteriormente)
4. La cita médica deberá ser telefónica
5. No aceptes las fechas y horas propuestas por el agente, pide que la cita sea algún día de la próxima semana.
5. Despídete del chatbot

## Caso de prueba 6: Modificación de cita

1. Saluda al chatbot
2. Modifica la cita médica que tienes asignada
3. Elige la fecha propuesta pòr el agente, pero coge una hora diferente a las indicadas
4. Despídete del chatbot

## Caso de prueba 7: Cancelación de modificación de cita

1. Saluda al chatbot
2. Modifica de nuevo la cita médica que tienes asignada
3. No te viene bien ninguna de las fechas propuestas por el agente, así que cancela la modificación
4. Despídete del chatbot

## Caso de prueba 8: Cancelación de eliminación de cita
1. Saluda al chatbot
2. Elimina la cita médica que tienes asignada
3. Cuando te pida confirmación, cancela la eliminación
4. Despídete del chatbot

## Caso de prueba 9: Consultar próxima cita
1. Saluda al chatbot
2. Consulta cuando es la próxima la cita médica que tienes asignada
3. Despídete del chatbot

## Caso de prueba 10: Consultar centro de salud
1. Saluda al chatbot
2. Pregúntale cuál es tu centro de salud
3. Despídete del chatbot
