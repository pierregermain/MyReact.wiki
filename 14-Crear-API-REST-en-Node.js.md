- [Instalación de Node.js](#instalación-de-nodejs)
	- [Ver versión instalada](#ver-versión-instalada)
	- [Instalar una versión de node](#instalar-una-versión-de-node)
- [Creación API RESTful con NodeJS](#creación-api-restful-con-nodejs)
	- [Software necesario](#software-necesario)
		- [Postman](#postman)
	- [Crear nuevo poyecto de Node](#crear-nuevo-poyecto-de-node)
	- [Instalación dependencias para hacer la API REST](#instalación-dependencias-para-hacer-la-api-rest)
	- [Crear el primer Hello World](#crear-el-primer-hello-world)
		- [Hello World ejecutando con nodemon](#hello-world-ejecutando-con-nodemon)
		- [Hello World ejecutando sin nodemon](#hello-world-ejecutando-sin-nodemon)
	- [Conexión a la DB desde Node.js](#conexión-a-la-db-desde-nodejs)
		- [Sobre max_user_watches](#sobre-max_user_watches)
	- [Creación del servidor de Node.js](#creación-del-servidor-de-nodejs)
		- [Creación ruta de prueba](#creación-ruta-de-prueba)
		- [Devolver objeto json](#devolver-objeto-json)
		- [Crear varias rutas](#crear-varias-rutas)
	- [Crear Modelos usando Mongoose](#crear-modelos-usando-mongoose)
	- [Creando una Ruta de prueba](#creando-una-ruta-de-prueba)
		- [Creando Varias Rutas de prueba](#creando-varias-rutas-de-prueba)
- [CRUD - Create / Read / Update / Delete](#crud---create--read--update--delete)
	- [Creacón de una ruta para crear Articulos](#creacón-de-una-ruta-para-crear-articulos)
	- [Crear artículos (create)](#crear-artículos-create)
	- [Leer artículos (read)](#leer-artículos-read)
	- [Borrar artículos (delete)](#borrar-artículos-delete)
	- [Editar artículos (edit)](#editar-artículos-edit)
- [Otras funciones de nuestra API](#otras-funciones-de-nuestra-api)
	- [Crear Helper para validación de datos](#crear-helper-para-validación-de-datos)
	- [Trabajo con imágenes](#trabajo-con-imágenes)
		- [Añadir fichero al Artículo](#añadir-fichero-al-artículo)
		- [Añadir Ruta para poder visualizar en el navegador una imágen subida](#añadir-ruta-para-poder-visualizar-en-el-navegador-una-imágen-subida)
	- [Buscador de Articulos](#buscador-de-articulos)



# Instalación de Node.js

En linux creo que lo mejor es usar nvm para instalar nodejs.

## Ver versión instalada

```
$ nvm list
       v18.13.0  
->     v18.14.0 
 
---

$ node --version
v18.14.0
```

## Instalar una versión de node

```
nvm install v18.14.0
```

# Creación API RESTful con NodeJS

## Software necesario

 - Tener *Mongodb* corriendo.
 - Usar *Postman* para hacer las pruebas. Instalarlo con apt.

### Postman

Probamos que funcione:

![image](https://user-images.githubusercontent.com/6091588/217241795-d85a3d0c-ce1a-4d7b-8883-37d0561dde1f.png)

![image](https://user-images.githubusercontent.com/6091588/217241890-4867f613-27db-42fc-bd69-9be95906dbde.png)

Metemos la url https://jsonplaceholder.typicode.com/todos/1 a ser probada

![image](https://user-images.githubusercontent.com/6091588/217242147-16e15d13-0f90-4b30-a5b4-76c421f50221.png)

## Crear nuevo poyecto de Node


https://www.udemy.com/course/master-en-react-aprender-reactjs-hooks-mern-nodejs-jwt/learn/lecture/33018604#questions

```
$ mkdir api-rest-node
$ cd api-rest-node
$ npm init
```

Al ejecutar estos comandos nos crea el [fichero package.json](https://github.com/pierregermain/MyReact/commit/02952f07909234bbc7e9ebd106e8e9e793315398).


## Instalación dependencias para hacer la API REST

```
$ npm install express --save
$ npm install mongoose --save
$ npm install multer --save
$ npm install validator --save
$ npm install cors --save
$ npm install nodemon --save-dev #solo local
```

[commit relacionado](https://github.com/pierregermain/MyReact/commit/036aa613ae606ed22458926e189b77e3f431e2a2)

## Crear el primer Hello World

[commit relacionado](https://github.com/pierregermain/MyReact/commit/a761c2f1fd3bd0ea2c07c19474c1e5ddae31a188)


Creamos un console.log en index.js

Para correrlo tenemos dos opciones

### Hello World ejecutando con nodemon

Creamos el script de start y luego ejecutamos 

```
$ npm run enable # Para poder usar nodemon en linux
$ npm run start # Ejecuta nodemon
```

### Hello World ejecutando sin nodemon

```
node index.js
```

## Conexión a la DB desde Node.js

 - Primero debemos tener el demonio mongod corriendo en segundo plano: `sudo systemctl start mongod`
 - Para hacer la conexión a la db usamos **mongoose**. 
 - Creamos un module llamado *connection* con su método *connection*.
 - Desde el *index.js* importamos el module y ejecutamos *connection*. 
 - Para ejecutarlo simplemente usamos desde la terminal `npm run start`.

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/b5765d4420c45d1eaaa701122c1dbee457246efa)

### Sobre max_user_watches

Nota: Si sale error con nodemon diciendo que no hay suficientes watches activados antes ejecutar `npm run max_user_watches`. Esto ejecuta `sudo sysctl fs.inotify.max_user_watches=582222 && sudo sysctl -p`. Mas info al respecto en este [link](https://code.visualstudio.com/docs/setup/linux#_visual-studio-code-is-unable-to-watch-for-file-changes-in-this-large-workspace-error-enospc)

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/c317ce9c067bb8ebccd01c4bd44fdd011548cb3b)

## Creación del servidor de Node.js

### Creación ruta de prueba

 - Usuamos la dependencia **express**.
 - Creamos servidor nodejs en la ruta http://localhost:3900/probando
 - [Commit relacionado](https://github.com/pierregermain/MyReact/commit/0260d0d5449cf7cc704f32b45f1133215c86a7d5)

### Devolver objeto json

 - [Commit relacionado](https://github.com/pierregermain/MyReact/commit/797a85a0f3f668354cc525f022ff93df9bc857cc)

Datos que devuelve curl:

```
curl localhost:3900/probando
{"curso":"Master en React","autor":"Victor"}
```

 - Podemos especificar que la devolución es un objeto json [asi](https://github.com/pierregermain/MyReact/commit/6c34d35f2c292205f5d62615a9ed4d4cbc3936cb).
 - Si queremos devolver un array de objetos json lo haríamos [asi](https://github.com/pierregermain/MyReact/commit/f3c32d0ebe8759316b07e8d6c16c028f71c392e0).

### Crear varias rutas

[Commit relacionado
](https://github.com/pierregermain/MyReact/commit/828955a90110ee55d67fecfe354849d8182802f5)

## Crear Modelos usando Mongoose
[Commit relacionado](https://github.com/pierregermain/MyReact/commit/a9717f395bf1cbc23b0a1a6b3b5d8459b909e52b)

## Creando una Ruta de prueba 

Creamos la siguiente Ruta de prueba: http://localhost:3900/api/ruta-de-prueba usando Ruta / Controlador.

Nos devuelve:

```
{
    "mensaje": "Hello World"
}
```


[Commit relacionado](https://github.com/pierregermain/MyReact/commit/6b7827911b0668e4c2edc9b4ca98e00acb3d6986)

### Creando Varias Rutas de prueba

[Limpiamos](https://github.com/pierregermain/MyReact/commit/e17b99a04d279fdf70883e4bb782dfdcddb28630) el index.js pasando la ruta de prueba hardcodeada al fichero de rutas y creando un nuevo método en el controlador en el siguiente [commit](https://github.com/pierregermain/MyReact/commit/4e5e7106942cd33b0a94bec5d0910af1402a4693).

Las rutas disponibles serán

localhost:3900/api/curso
localhost:3900/api/article

# CRUD - Create / Read / Update / Delete


## Creacón de una ruta para crear Articulos

ruta: http://localhost:3900/api/create

[commit relacionado](https://github.com/pierregermain/MyReact/commit/02cda3e494133e105b72e290d50da10b4d9daebf)

Ojo: Las rutas para crear datos son de tipo POST, no GET

En Postman:


![image](https://user-images.githubusercontent.com/6091588/217511927-935822a9-589e-4048-98be-9608d675bbd8.png)


## Crear artículos (create)

 - Para [validar](https://github.com/pierregermain/MyReact/commit/d265e5daf331d278068d310ca3fa1f68463ddf9a) datos usamos el paquete [*validator*](https://www.npmjs.com/package/validator)
 - Creamos la funcionalidad de crear artículos. [Commit relacionado](https://github.com/pierregermain/MyReact/commit/f3756e84635f55247cfdeb316ee381c92ac87c58)

## Leer artículos (read)

 - Creamos ruta `/api/read` para [listar](https://github.com/pierregermain/MyReact/commit/ea1c0eb75b8a03278894834c4381988317f0f21f) todos los artículos.
 - Podemos ordener los resultados ([asc](https://github.com/pierregermain/MyReact/commit/1d604661e9dc3a1d433088b20f8f536bdd7bb494) y [desc](https://github.com/pierregermain/MyReact/commit/1e9d8999d67fa700b7ab4a3d70fa2e2404d3ef5a)).
 - Podemos [concatenar](https://github.com/pierregermain/MyReact/commit/2fb3e4bc05abc60ccc51b889eaaa9f9347ff52f1) consultas, y asi [limitar](https://github.com/pierregermain/MyReact/commit/e81dc5cd1e901f3514d7fb9ed55f28dd7f0d84ec) la cantidad de datos devueltos.
 - Podemos recibir parámetros [opcionales](https://github.com/pierregermain/MyReact/commit/2c70835c0bd8436d2a7e499bfd3718e4915c136f) por la URL.
 - Podemos crear un nuevo endpoint para buscar artículos por [id](https://github.com/pierregermain/MyReact/commit/4c419e3f958f972351697c3c30ea64bcc0e0c08a).

## Borrar artículos (delete)
[Commit relacionado](https://github.com/pierregermain/MyReact/commit/0f1164026f184bbe1e4b544bb81246d6a131056d)


![image](https://user-images.githubusercontent.com/6091588/217663250-eb5c4e8d-8d35-4cef-9ecb-71677d9afefe.png)




## Editar artículos (edit)
[Commit relacionado](https://github.com/pierregermain/MyReact/commit/b40af1ed03c5d070fed175e2f45b37eb2ff75df1)


![image](https://user-images.githubusercontent.com/6091588/217662638-870ecda6-65d7-4d10-be3c-86327180cf44.png)

# Otras funciones de nuestra API

## Crear Helper para validación de datos

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/5769f172734563571019b4d791c8be447087c089)

## Trabajo con imágenes

 - Para trabajar con imágenes usamos la librería middleware [multer](https://www.npmjs.com/package/multer).
 - Primero creamos la [ruta sin multer](https://github.com/pierregermain/MyReact/commit/512e9d9911ffc637e7a55b8d9130f143bfe127ef).
 - Luego configuramos nuestro controlador y nuesta ruta para [usar multer](https://github.com/pierregermain/MyReact/commit/e6a5c1c117a58caf3ed50e932519472b5ed639de) y hacemos una prueba para ver si llega una imágen usando cómo key file0 de tipo file en postman:

![image](https://user-images.githubusercontent.com/6091588/217786842-f64d4e0f-333e-4384-ad81-63e9a98613b8.png)

y node nos devuelve lo siguiente

![image](https://user-images.githubusercontent.com/6091588/217787552-44fee20f-1dcb-4496-bac6-e2bd443501b5.png)

A su vez la imágen queda subida al siguiente directorio  

![image](https://user-images.githubusercontent.com/6091588/217787772-6983e4e6-c89b-4a63-84c8-7176c31a95bd.png)

 - Luego [validamos](https://github.com/pierregermain/MyReact/commit/11a432e93de7f8d4bde63937af3021c67e40f8a2) que el fichero subido sea correcto.

### Añadir fichero al Artículo

 - [Añadir](https://github.com/pierregermain/MyReact/commit/b9bb2efa727c6c6436aa475c11ab4988053cb040) imágen a Artículo.

Resultado:

![image](https://user-images.githubusercontent.com/6091588/217799254-38137bef-a2c5-4ebb-8ea7-b93f9c008e7c.png)

### Añadir Ruta para poder visualizar en el navegador una imágen subida

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/ad0d181ef0ce063b119c1bc4b29794e4be6e3287)


Resultado:

![image](https://user-images.githubusercontent.com/6091588/217802748-ee441c92-0b0f-42d1-8d51-6d3a59cd4d8d.png)


## Buscador de Articulos

[Commit relacionado
](https://github.com/pierregermain/MyReact/commit/dbc57f575b76a2415e4da0bce8f102df66332ddf)


Resultado:

![image](https://user-images.githubusercontent.com/6091588/217806619-9b4ced46-860b-463a-b654-e37a4a927bc7.png)








