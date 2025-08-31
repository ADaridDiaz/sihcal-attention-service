# Attention service
Este template es un ejemplo mínimo y base para inicializar cualquier proyecto backend API de

## Cómo ejecutarlo
Este proyecto ha sido inicializado con las siguientes dependencias:
1. JDK 17.0.2 `java --version`
2. Maven 3.8.5 `mvn --version`
3. Postgres 14.2 
4. Spring 2.6.5 (Ya viene con el proyecto)
5. Docker 20.10.12

#### Para arrancar
1. Se debe arrancar una instancia de postgres 14.2. Dentro del proyecto se encuentra un docker-compose-pg.yml file
el cual se puede ejecutar con el siguiente comando `docker-compose -f docker-compose-pg.yml up --build`, Alternativamente se puede descargar la versión ejecutable de Postgres.
   1. Se recomienda tener libre el puerdo 5432

2. Se recomienda usar IntelliJ IDEA como IDE para ejecutar el proyecto

### Características mínimas como ejemplo que se encuentran en este proyecto:
#### 1. Env dev config
   1. JDK 17.0.2
   2. Maven 3.8.5
   3. Postgres 14.2
   4. Banner
#### 2. Docker assets
   1. Dockerfile (openjdk:17-alpine) *
   2. docker compose files (current ) *
#### 3. Kuberntes
   1. secrets
   2. map env
   3. deployment
   4. service
#### 4. Open API conf  
   1. swagger *
   2. Exceptions
   3. Models *
   4. Controllers
       * GET
       * POST
       * PUT
       * PATCH
       * DELETE
       * OPTIONS
       * HEADERS
   5. Status code
       * 200
       * 300
       * 400
       * 500
#### 5. JPA
   1. Entities
   2. Models
   3. Mappers

#### 6. Registries
* Spring Cloud registry
* Api Gateway



