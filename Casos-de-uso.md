# Gestión de usuarios

## CdU Identificar Usuario

### Precondiciones:

### Postcondiciones:
* Se activa el contexto user-activated
* Se activa el contexto user-consent

### Activación:
* El usuario dice: _Quiero iniciar sesión_
* El usuario dice: _Mi DNI es 111_

### Escenario principal
1. El agente recopila el DNI del usuario
2. El sistema comprueba que el usuario está registrado en el sistema de salud
3. El sistema comprueba que el usuario se encuentra activo para hacer uso del bot
4. El agente dice _Hola Manuel, ¿cómo puedo ayudarte?_
5. El sistema comprueba que el usuario ha aceptado las condiciones de uso

### Escenario alternativo: faltan datos 
1. El agente dice: _Necesito que me indiques tu DNI_
2. El usuario dice: _Mi DNI es 111_
3. El caso de uso continua en paso 2

### Escenario alternativo: usuario no existe 
2. El sistema comprueba que el usuario no está registrado en la base de datos
3. El agente dice: _Lo siento, pero no estás registrado en la base de datos de usuarios del servicio andaluz de salud_
4. Se cancela el caso de uso

### Escenario alternativo: usuario no activado 
3. El sistema comprueba que el usuario está activado para hacer uso del bot
4. El sistema dice: _Para poder gestionar tus citas, debo asegurar que hablo con la persona correcta. ¿Quieres realizar ahora el proceso de activación?_
5. El usuario dice: _sí_
6. Se lanza caso de uso [Activar Usuario](#cdu-activar-usuario)

### Escenario alternativo: usuario no acepta las condiciones de uso 
5. El sistema comprueba que el usuario no ha aceptado las condiciones de uso
6. El agente dice: _Para poder gestionar tus citas, debes aceptar las condiciones de uso. ¿Quieres realizar ahora ese proceso?_
7. El usuario dice: _sí_
8. Se lanza el caso de uso [Aceptar condiciones de uso](#cdu-aceptar-condiciones-uso)

***

## CdU Activar usuario

### Precondiciones:

### Postcondiciones:
* Se activa el contexto user-activated

### Activación:
* El usuario dice: _Quiero recibir el mensaje_
* El CdU [Identificar Usuario](#cdu-identificar-usuario) lo ha iniciado

### Escenario principal
1. El sistema dice: _Ahora voy a proceder a enviarte un SMS con un código que deberás dictarme. ¿Estas preparado?_
2. El usuario dice: _Sí_ 
3. El sistema envía el SMS de confirmación al usuario
4. El agente dice: _Te he enviado un SMS. Dime, por favor, el código que has recibido_ 
5. El usuario dice: _abc_
6. El sistema valida que el código es correcto
7. El agente dice: _Muy bien. Su usuario ha sido activado_
 
### Escenario alternativo: código incorrecto
5. El usuario dice: _uvw_
6. El sistema comprueba que el código es incorrecto
7. El agente dice: _Lo siento, pero el código es incorrecto. Repítelo de nuevo_
Vuelta al paso 5
 
***

## CdU Aceptar condiciones de uso

### Precondiciones:
* El contexto user-activated está activo

### Postcondiciones:
* Se activa el contexto user-consent

### Activación:
* El usuario dice: _Quiero leer las condiciones de uso_
* El CdU [Identificar Usuario](#cdu-identificar-usuario) lo ha iniciado

### Escenario principal
1. El sistema dice: _Ahora voy a proceder a leerte las condiciones de uso.....bla bla. ¿Estás conforme?_ 
2. El usuario dice: _Sí_ 
3. El agente dice: _Muy bien. Desde este momento puede hacer gestiones de citas médicas_
 
### Escenario alternativo: usuario rechaza
2. El usuario dice: _no_
3. El agente dice: _Lo siento, pero es necesario que aceptes las condiciones de uso para poder gestionar citas._
4. Se cancela el caso de uso

***

***
# Gestión de cita
## CdU Solicitar cita
### Precondiciones:
* El contexto user-activated está activo
* El contexto user-consent está activo

### Postcondiciones:
* Se planifica una nueva cita del usuario con su médico

### Activación:
* El usuario dice: _Quiero pedir una cita con mi médico_

### Escenario principal
1. El sistema comprueba que el usuario no tiene una cita asignada
2. El agente dice: _Podría ofrecerte cita para el lunes 1 por la mañana, 2 por la mañana, 3 por la tarde u otra fecha, ¿cuál prefieres?_
3. El usuario dice: _Quiero para el día 1_
4. El agente dice: _Tengo citas disponible para el lunes 1 a las 08:00, 08:10, 08:20, más tarde u otra fecha_
5. El usuario dice: _A las 08:00_
6. El agente dice: _Le voy a confirmar cita para el lunes 1 a las 08:00 en su centro de salud Loreto Puntales. ¿La confirmo?_
7. El usuario dice: _Sí_
8. El sistema registra la cita en el sistema

### Escenario alternativo: el usuario ya tiene una cita previa
1. El sistema comprueba que el usuario ya tenía una cita asignada
2. Pregunta al usuario si desea modificar su cita anterior
3. El usuario indica que sí la quiere modificar
4. Vuelve al escenario principal (pasos 2-8)
5. Se llama al caso de uso para anular la cita anterior [Anular Cita](#cdu-anular-cita) (paso 4)
6. El agente dice: _Se ha eliminado su cita anterior_

### Escenario alternativo: el usuario rechaza las fechas propuestas
3. El usuario dice: _Quiero otra fecha_
4. Vuelve al paso 2 del escenario principal

### Escenario alternativo: el usuario rechaza las horas propuestas
3. El usuario dice: _Quiero otra hora_
4. Vuelve al paso 4 del escenario principal

### Escenario alternativo: el usuario no confirma su selección de fecha/hora
3. El usuario dice: _no_
4. Se cancela el caso de uso

***

## CdU Modificar cita

### Precondiciones:
* El contexto user-activated está activo
* El contexto user-consent está activo

### Postcondiciones:
* Se modifica una nueva cita del usuario con su médico

### Activación:
* El usuario dice: _Quiero cambiar mi cita con mi médico_
* El usuario dice: _Quiero mover la cita con el médico al lunes_

### Escenario principal
1. El sistema comprueba que el usuario tiene una cita asignada
2. Se llama al caso de uso [Solicitar Cita](#cdu-solicitar-cita) (pasos 2-8)
3. Se llama al caso de uso para anular la cita anterior [Anular Cita](#cdu-anular-cita) (paso 4)
4. El agente dice: _Hemos anulado la cita que usted tenía previamente_

### Escenario alternativo: el usuario no tiene cita
1. El sistema comprueba que el usuario no tiene ninguna cita asignada
2. El agente dice: _No tiene ninguna cita y por tanto no hay nada que modificar_
3. Se cancela el caso de uso

***

## CdU Anular cita

### Precondiciones:
* El contexto user-activated está activo
* El contexto user-consent está activo

### Postcondiciones:
* Se anula la cita del usuario

### Activación:
* El usuario dice: _Quiero anular mi cita con el médico_

### Escenario principal
1. El sistema comprueba que el usuario tiene una cita asignada
2. El agente dice: _¿Está seguro de anular su cita del día 3 de enero a las 12:00?_
3. El usuario dice: _sí_
4. El sistema elimina la cita del usuario
 
### Escenario alternativo: el usuario no tiene cita
2. El agente dice: _No tiene ninguna cita anterior y por tanto no hay nada que anular_
3. Se cancela el caso de uso

### Escenario alternativo: el usuario no confirma la anulación
3. El usuario dice: _no_
4. Se cancela el caso de uso

***

## CdU Consultar próxima cita

### Precondiciones:
* El contexto user-activated está activo
* El contexto user-consent está activo

### Postcondiciones:

### Activación:
* El usuario dice: _Cuando es mi cita con mi médico_

### Escenario principal
1. El sistema comprueba que el usuario tiene una cita asignada
2. El agente dice: _Su cita es el día 4 a las 14:30 en el centro de salud Loreto Puntales_ 
 
### Escenario alternativo: el usuario no tiene cita con el médico
1. El sistema comprueba que el usuario no tiene una cita asignada
2. El agente dice: _Lo siento pero no tiene ninguna cita asignada_
3. El agente dice: _¿Quiere solicitar una cita?_
4. En usuario dice: _Sí_
5. Se invoca al caso de uso [Solicitar Cita](#cdu-solicitar-cita) 

***

***

# Generalidades

## CdU Saludar al Usuario

### Precondiciones:

### Postcondiciones:

### Activación:
* Se dispara el evento WELCOME

### Escenario principal
1. El agente dice: _Hola soy tu agente conversacional..._
2. El agente dice: _Puedo ayudarte a pedir cita, cambiarla, etc...._ 

***

## CdU Despedirse del Usuario

### Precondiciones:

### Postcondiciones:

### Activación:
* El usuario dice: _Gracias, adiós_

### Escenario principal
1. El agente dice: _Que pase un buen día_
2. Se cierra la sesión con el bot 

***


## CdU Recibir Ayuda

### Precondiciones:

### Postcondiciones:

### Activación:
* El usuario dice: _¿Cómo puedo solicitar una cita?_
* El usuario dice: _ayuda_

### Escenario principal
1. El agente dice: _Para solicitar cita, solo tienes que decirme quiero una cita y luego yo te propondré algunas fechas y horas posibles_

***

## CdU Consultar centro de salud

### Precondiciones:
* El contexto user-activated está activo
* El contexto user-consent está activo

### Postcondiciones:

### Activación:
* El usuario dice: _¿Donde está mi centro de salud?_

### Escenario principal
1. El agente dice: _Su centro de salud, Loreto Puntales, se encuentra en la calle Hidroavión Numancia, 0, 11011 Cádiz. Su teléfono de contacto es el 956956956_

