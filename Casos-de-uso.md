
![casos de uso](https://github.com/ruizrube/acsa-chatbot/blob/main/wiki/usecases.png)

# Gestión de usuarios

## CdU Identificar Usuario

### Precondiciones:

### Postcondiciones:
* Se activa el contexto user-identified
* Se activa el contexto user-activated
* Se activa el contexto user-consent

### Activación:
* El usuario dice: _Quiero iniciar sesión_
* El usuario dice: _Mi DNI es 111_
* Al validar alguna de las precondiciones de los casos de uso 

### Escenario principal
1. El agente recopila el DNI del usuario
2. El sistema comprueba que el usuario está registrado en el sistema de salud
3. El agente dice _Hola, ¿cómo puedo ayudarte?_

### Escenario alternativo: faltan datos 
1. El agente dice: _Necesito que me indiques tu DNI_
2. El usuario dice: _Mi DNI es 111_
3. El caso de uso continua en paso 2

### Escenario alternativo: usuario no existe 
2. El sistema comprueba que el usuario no está registrado en la base de datos
3. El agente dice: _Lo siento, pero no estás registrado en la base de datos de usuarios del servicio andaluz de salud_
4. Se cancela el caso de uso


***

## CdU Activar usuario

### Precondiciones:
* El contexto user-identified está activo

### Postcondiciones:
* Se activa el contexto user-activated

### Activación:
* El usuario dice: _Quiero activar mi usuario_
* Al validar alguna de las precondiciones de los casos de uso 

### Escenario principal
1. El agente dice: _Ahora voy a proceder a activar su usuario. Espere unos instantes... Ya está activado_
 
***

## CdU Aceptar condiciones de uso

### Precondiciones:
* El contexto user-identified está activo

### Postcondiciones:
* Se activa el contexto user-consent

### Activación:
* El usuario dice: _Quiero leer las condiciones de uso_
* Al validar alguna de las precondiciones de los casos de uso 


### Escenario principal
1. El agente dice: _Ahora voy a proceder a leerte las condiciones de uso.....bla bla. ¿Estás conforme?_ 
2. El usuario dice: _Sí_ 
3. El agente dice: _Muy bien. Desde este momento puede hacer gestiones de citas médicas_
 
### Escenario alternativo: usuario rechaza
2. El usuario dice: _no_
3. El agente dice: _Lo siento, pero es necesario que aceptes las condiciones de uso para poder gestionar citas._
4. Se cancela el caso de uso

***


## CdU Revocar condiciones de uso

### Precondiciones:
* El contexto user-identified está activo
* El contexto user-activated está activo
* El contexto user-consented está activo

### Postcondiciones:
* Se elimina el contexto user-consent

### Activación:
* El usuario dice: _Quiero revocar las condiciones de uso_

### Escenario principal
1. El agente dice: _Si revoca su consentimiento no podrá gestionar sus citas médicas. ¿Estás seguro?_ 
2. El usuario dice: _Sí_ 
3. El agente dice: _De acuerdo. He tenido en cuenta su solicitud. Para poder gestionar sus citas médicas conmigo en el futuro, tendrás que pedirme que le lea de nuevo las condiciones de uso_
 
### Escenario alternativo: usuario rechaza
2. El usuario dice: _No_
3. El agente dice: _De acuerdo._
4. Se cancela el caso de uso

***
***

# Gestión de cita
## CdU Solicitar cita
### Precondiciones:
* El contexto user-identified está activo
* El contexto user-activated está activo
* El contexto user-consent está activo

### Postcondiciones:
* Se planifica una nueva cita del usuario con su médico

### Activación:
* El usuario dice: _Quiero pedir una cita con mi médico_

### Escenario principal
1. El sistema comprueba que el usuario no tiene una cita asignada
2. El agente dice: _¿Cómo desea la cita, presencial o telefónica?_
3. El usuario dice: _En el centro de salud_
4. El agente dice: _Podría ofrecerte cita para el lunes 1, martes 2, miércoles 3 u otra fecha, ¿cuál prefieres?_
5. El usuario dice: _Quiero para el día 1_
6. El agente dice: _Tengo citas disponible para el lunes 1 a las 08:00, 08:10, 08:20, más tarde u otra fecha, ¿cuál prefieres?_
7. El usuario dice: _A las 08:00_
8. El agente dice: _Le voy a confirmar cita para el lunes 1 a las 08:00 en su centro de salud Loreto Puntales. ¿La confirmo?_
9. El usuario dice: _Sí_
10. El agente dice: _De acuerdo, la cita ha sido registrada correctamente._ 

### Escenario alternativo: el usuario ya tiene una cita previa
1. El sistema comprueba que el usuario ya tenía una cita asignada
2. Se llama al caso de uso [Modificar Cita](#cdu-modificar-cita) (paso 2)

### Escenario alternativo: no quedan más fechas que ofrecer al usuario
4. El agente dice: _no hay mas fechas disponibles_
5. Se cancela el caso de uso

### Escenario alternativo: el usuario rechaza las fechas propuestas
5. El usuario dice: _Quiero otra fecha_
6. Vuelve al paso 2 del escenario principal

### Escenario alternativo: el usuario rechaza las horas propuestas
7. El usuario dice: _Quiero otra hora_
8. Vuelve al paso 4 del escenario principal

### Escenario alternativo: el usuario no confirma su selección de fecha/hora
9. El usuario dice: _no_
10. Se cancela el caso de uso

***

## CdU Modificar cita

### Precondiciones:
* El contexto user-identified está activo
* El contexto user-activated está activo
* El contexto user-consent está activo

### Postcondiciones:
* Se modifica una nueva cita del usuario con su médico

### Activación:
* El usuario dice: _Quiero cambiar mi cita con mi médico_
* El usuario dice: _Quiero mover la cita con el médico al lunes_

### Escenario principal
1. El sistema comprueba que el usuario tiene una cita asignada
2. El agente dice: _¿Cómo desea la cita, presencial o telefónica?_
3. El usuario dice: _En el centro de salud_
4. El agente dice: _Atención: vamos a modificar la cita que usted ya tiene concertada. Su cita es el lunes 1 a las 8 horas y 15 minutos, en el centro de salud. Podría ofrecerte cita para el lunes 1, martes 2, miércoles 3 u otra fecha, ¿cuál prefieres?_
5. El usuario dice: _Quiero para el día 1_
6. El agente dice: _Tengo citas disponible para el lunes 1 a las 08:00, 08:10, 08:20, más tarde u otra fecha, ¿cuál prefieres?_
7. El usuario dice: _A las 08:00_
8. El agente dice: _Atención: recuerde que ya tenía una cita concertada. Su cita es el lunes 1 a las 8 horas y 15 minutos, en el centro de salud. Si continua, se anulará dicha cita. Le voy a gestionar una nueva cita para el lunes 1 a las 08:00 en su centro de salud Loreto Puntales. ¿La confirmo?_
9. El usuario dice: _Sí_
10. El agente dice: _De acuerdo, la cita ha sido registrada correctamente._ 
11. Se llama al caso de uso para anular la cita anterior [Anular Cita](#cdu-anular-cita) (paso 4)
12. El agente dice: _Hemos anulado la cita que usted tenía previamente_

### Escenario alternativo: el usuario no tiene cita
1. El sistema comprueba que el usuario no tiene ninguna cita asignada
2. El agente dice: _No tiene ninguna cita y por tanto no hay nada que modificar_
3. Se cancela el caso de uso

***

## CdU Anular cita

### Precondiciones:
* El contexto user-identified está activo
* El contexto user-activated está activo
* El contexto user-consent está activo

### Postcondiciones:
* Se anula la cita del usuario

### Activación:
* El usuario dice: _Quiero anular mi cita con el médico_

### Escenario principal
1. El sistema comprueba que el usuario tiene una cita asignada
2. El agente dice: _Su próxima cita es el 30 de diciembre a las 12 horas y 34 minutos, mediante llamada telefónica. ¿Desea cancelar la cita?_
3. El usuario dice: _sí_
4. El agente dice: _La cita ha sido cancelada_
 
### Escenario alternativo: el usuario no tiene cita
2. El agente dice: _No tiene ninguna cita registrada en el sistema._
3. Se cancela el caso de uso

### Escenario alternativo: el usuario no confirma la anulación
3. El usuario dice: _no_
4. Se cancela el caso de uso

***

## CdU Consultar próxima cita

### Precondiciones:
* El contexto user-identified está activo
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
* El contexto user-identified está activo
* El contexto user-activated está activo
* El contexto user-consent está activo

### Postcondiciones:

### Activación:
* El usuario dice: _¿Donde está mi centro de salud?_

### Escenario principal
1. El agente dice: _Su centro de salud, Loreto Puntales, se encuentra en la calle Hidroavión Numancia, 0, 11011 Cádiz. Su teléfono de contacto es el 956956956_

