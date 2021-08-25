### Requisitos

## Instalación de PostgreSQL

Se ejecutaron los siguientes comandos en la terminal.
Para la instalacion:
- brew install postgresql
Para iniciar los servicios:
- brew services start postgresq

Se creará un nuevo rol para administrar la API.

- psql postgres
- CREATE ROLE me WITH LOGIN PASSWORD 'password';
- ALTER ROLE me CREATEDB;


## Creación de la base de datos
Una ves introducido estos comandos vamos a poder la base de datos para la API.
- \q
- psql -d postgres -U me
- CREATE DATABASE api;
- \c api

Una vez conectados, ejecutaremos el script de la base de datos que se implementó.
-> Ver archivo script en el repositorio.







