
Para el desarrollo de código se utilizó Visual Studio Code.

### Estructura

Creamos la carpeta donde guardaremos nuestra api. 
Una vez en la carpeta, se abre la terminal y se procedera crear el archivo package.json con:
- npm init -y

Creamos una carpeta llamada src que contendrá los códigos del proyecto para un mayor orden.
Dentro creamos un archivo index.js y dos carpetas una llamada routes y otra llamada controllers.

Instalaremos los módulos con express junto al driver de conexión con el siguiente comando
- npm i express pg


En index.js se escribe el código necesario para implementar el servidor con Express

![](https://i.imgur.com/FVoUOkL.png)

Para ejecutar el servidor escribimos en la terminal: node src/index.js


Dentro de la carpeta routas agregamos otro archivo llamado index.js

![](https://i.imgur.com/2rJiD8M.png)

Aquí se definirán todas las rutas.


Para facilidad del desarrollo se instala lo siguiente que permitira en cada guardado
la ejecucion automatica del comando "node src/index.js".

Abrimos la terminal
- npm i modemon -D

Una vez instalado escribimos en el archivo package.json en la seccion de scripts lo siguiente

![](https://i.imgur.com/BkhraOL.png)



Lo activaremos con
- npm run dev



En la carpeta controllers se agrega el archivo index.controllers.js donde declararemos todas las funciones de la base de datos, en el archivo index.js de routes se importará lo que esta en controllers.

Esto permitirá un mayor orden y estructura al proyecto.

En controller definidos el enlace a la base de datos junto a las configuraciones a Posgrest.

![](https://i.imgur.com/V9eE0Pp.png)

*Importante
Tener la misma configuración a la base de datos que se desea acceder.*

## Consultas CRUD
### Funcion getEmpleados

![](https://i.imgur.com/57hz742.png)


### Funcion getEmpleados por ID

![](https://i.imgur.com/D5A7Ulk.png)


### Funcion updateEmpleados

![](https://i.imgur.com/fFk9gaV.png)


### Funcion deleteEmpleados

![](https://i.imgur.com/PH6cyBc.png)

Luego en incluimos las funciones en un modulo para ser exportadas.

![](https://i.imgur.com/mV77wRJ.png)



En routes/index.js deberemos pasar las funciones que definidos anteriormente.

![](https://i.imgur.com/Dzfw1fO.png)

Ya estaria configurada la API, se puede corroborar con comandos curl o entorno gràficos como insomnia.















