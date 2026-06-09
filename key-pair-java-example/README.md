
# auth-java-example

Arquitectura con 2 microservicios Spring Boot (Java 25) y Gradle independientes:

- ms-auth: registro/login, emision de JWT y endpoint JWKS.
- bff: endpoint de health y endpoint de validacion de JWT.

## Stack

- Java 25
- Spring Boot 3.5.0
- Gradle
- PostgreSQL (dockerizado)
- Flyway (migraciones + seed)
- Docker Compose

## Estructura

- ms-auth: microservicio con DB propia (PostgreSQL)
- bff: microservicio sin DB
- docker-compose.yml: orquestacion de todo el sistema

Cada microservicio aplica organizacion por capas Controller, Service, Repository.
Los DTOs son record y usan Jakarta Validation.
La inyeccion de dependencias es por constructor (sin field injection).

## Generar claves RSA (si no existen)

Ejecutar en la raiz del proyecto:

openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private_key.pem
openssl rsa -pubout -in private_key.pem -out public_key.pem

## Levantar todo con Docker Compose

Desde la raiz:

docker compose up --build

Servicios:

- PostgreSQL: localhost:5432
- ms-auth: localhost:8081
- bff: localhost:8080

## Flyway y seed inicial

Las migraciones viven en:

- ms-auth/src/main/resources/db/migration/V1__create_users_table.sql
- ms-auth/src/main/resources/db/migration/V2__seed_initial_users.sql

Usuarios iniciales sembrados:

- admin@example.com
- user@example.com

Password inicial para ambos usuarios:

password

## Endpoints

### ms-auth

- POST /api/auth/register
- POST /api/auth/login
- GET /.well-known/jwks.json
- GET /actuator/health

### bff

- GET /api/health
- GET /api/validate (requiere Bearer token)
- GET /actuator/health

## Flujo JWT entre microservicios

1. ms-auth firma JWT con private key (RS256).
2. ms-auth publica la public key en formato JWKS en /.well-known/jwks.json.
3. bff valida JWT consultando ese JWKS.

## Prueba end-to-end

1) Login en ms-auth:

curl -s -X POST http://localhost:8081/api/auth/login \
	-H "Content-Type: application/json" \
	-d '{"email":"admin@example.com","password":"password"}'

2) Copiar accessToken de la respuesta.

3) Validar en bff:

curl -s http://localhost:8080/api/validate \
	-H "Authorization: Bearer TU_TOKEN_AQUI"

Si el token es valido, bff responde con valid=true y claims del JWT.



openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private_key.pem && openssl rsa -pubout -in private_key.pem -out public_key.pem && echo 'PRIVATE:' && cat private_key.pem && echo 'PUBLIC:' && cat public_key.pem