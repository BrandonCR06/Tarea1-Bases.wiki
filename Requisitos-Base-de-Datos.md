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

Una vez conectados, se crearan las tablas.

api=>
CREATE TABLE Empleados(
  IdEmpleado SERIAL PRIMARY KEY,
  IdOcupacion VARCHAR(30),
  Nombre VARCHAR(30),
  Apellido VARCHAR(30)
);

api=>
CREATE TABLE Ocupaciones(
  IdOcupacion SERIAL PRIMARY KEY,
  Puesto VARCHAR(30)
);





