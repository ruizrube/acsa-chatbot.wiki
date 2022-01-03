##   Instrucciones para instalación del agente conversacional
0. Requisitos necesarios
* Cuenta en Google Cloud

1. Crear un nuevo agente conversacional

2. Desde las settings del proyecto, importar el fichero ZIP proporcionado con el conjunto de intents



## Instrucciones para el entorno de desarrollo

0. Requisitos necesarios
* Java 11
* Maven 3
* Ngrok
* Mysql

1. Descargar el código fuente
`git clone https://github.com/ruizrube/acsa-chatbot.git`

2. Entrar en la carpeta del proyecto Java Maven
`cd botmanager`

4. Configurar datos de conexión a base de datos en fichero
`src/main/resources/application.properties`

5. Arrancar servidor
`mvn spring-boot:run`

6. Crear tunnel HTTPS
`ngrok http 8080`



## Instrucciones para despliegue del servidor mediante Docker
0. Requisitos necesarios
* Docker
* Maven
* Ngrok

1. Descargar el código fuente
`git clone https://github.com/ruizrube/acsa-chatbot.git`

2. Entrar en la carpeta del proyecto Java Maven
`cd botmanager`

3. Compilar y empaquetar
`mvn clean package -Pcontainer` 

4. Construir imagen de Docker
`docker image build -t botmanager .`

5. Arrancar servicios
`docker-compose up`

6. Crear tunnel HTTPS
`ngrok http 8080`
