# CdU Saludar al Usuario

## Precondiciones:

## Poscondiciones:


## Escenario principal
1. Se dispara el evento WELCOME
2. El agente dice: _Hola soy tu agente conversacional..._
3. El agente dice: _Para interactuar conmigo puedes..._ 


# CdU Identificar Usuario

## Precondiciones:

## Poscondiciones:
* Se crea el contexto useridentified

## Escenario principal
1. El usuario dice: Mi DNI es 111
2. El sistema comprueba que el usuario está registrado en el sistema de salud
3. El sistema comprueba que el usuario está autorizado para hacer uso del bot
4. El sistema dice _Hola Usuario, ¿cómo estás?_


## Escenario alternativo: usuario no existe 
2a. El usuario no está registrado en el sistema de salud
3. El sistema dice: _Lo siento, pero no estás registrado en la base de datos de usuarios del servicio andaluz de salud_


