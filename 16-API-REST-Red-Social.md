- [Diseño de la base de datos](#diseño-de-la-base-de-datos)
- [Creación Proyecto en Node](#creación-proyecto-en-node)
	- [Ejecutamos los siguientes comandos](#ejecutamos-los-siguientes-comandos)
- [Entidad Usuario](#entidad-usuario)
	- [Creacion de Usuarios](#creacion-de-usuarios)
	- [Otras funcionalidades](#otras-funcionalidades)
	- [Uso del Middleware de autentificación](#uso-del-middleware-de-autentificación)
	- [Datos Perfil de usuario](#datos-perfil-de-usuario)
	- [Listado de usuarios](#listado-de-usuarios)
	- [Edición de usuarios](#edición-de-usuarios)
- [Endpoints para ver y subir Ficheros](#endpoints-para-ver-y-subir-ficheros)
	- [Subir ficheros](#subir-ficheros)
	- [Endpoint para ver ficheros](#endpoint-para-ver-ficheros)
- [Controlador de Follows](#controlador-de-follows)
	- [Creación del Modelo Follow](#creación-del-modelo-follow)
	- [Acciones](#acciones)
		- [Guardar follow (Acción de seguir)](#guardar-follow-acción-de-seguir)
			- [Ejemplo](#ejemplo)
		- [Borrar follow](#borrar-follow)
		- [Listado de usuarios que sigue un usuario](#listado-de-usuarios-que-sigue-un-usuario)
			- [Sacamos los datos de nuestros followers y los usuarios que seguimos (user_following)](#sacamos-los-datos-de-nuestros-followers-y-los-usuarios-que-seguimos-user_following)
		- [Otras funcionalidad](#otras-funcionalidad)
			- [Ver si seguimos un usuario y si dicho usuario nos sigue](#ver-si-seguimos-un-usuario-y-si-dicho-usuario-nos-sigue)
			- [Info de seguidores en el listado de usuarios](#info-de-seguidores-en-el-listado-de-usuarios)


# Diseño de la base de datos

Hemos creado el siguiente diagrama de Entidades usando [ASCIIFlow](https://asciiflow.com/#/)

```
                      +--------------+
                      | FOLLOW       |
+---------<-----------+ -user        |
+---------<-----------+ -followed    |          ENTIDADES OPCIONALES
|                     | -created_at  |            - NOTIFICACIONES           
|                     +--------------+            - MENSAJES PRIVADOS
|                                                 - COMENTARIOS
v
|
|         +---------------+      +--------------+
|         |   USERS       |      | PUBLICATION  |
|         |               |      |              |
+-------->|  -id          <---+  | -_id         |
          |  -name        |   |  | -text        |
          |  -password    |   |  | -created_at  |
          |  -role        |   +--+ -user        |
          |  -image       |      |              |
          |  -created_at  |      |              |
          +---------------+      +--------------+
```

# Creación Proyecto en Node

## Ejecutamos los siguientes comandos

```
npm init
npm install express #Dependencias de comunicaciones para la API
npm install mongoose #Trabajar con la db facilmente
npm install mongoose-pagination
npm install multer #Poder subir ficheros
npm install moment #Trabajar con fechas
npm install validator #Validar datos
npm install bcrypt-nodejs #Cifrar strings para contraseñas
npm install jwt-simple #Trabajar con JWT
npm install cors #Accesos cruzados entre dominios
npm install nodemon --dev#Trabajar en dev
npm install nodemon --save-dev #Trabajar en dev
```

y agregamos nuestro comando start al package.json

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/ba01b03d1af29017d3ff677a9cbcb540b717b6b8)

 - Agregamos [script se arranque](https://github.com/pierregermain/MyReact/commit/d87474f7958c85dca61757109688dbcf6b3d41c8).
 - Probamos ruta tipo [hello world](https://github.com/pierregermain/MyReact/commit/0bb414dc8e5f3af401f74f181e9dcc44a0607bcb).
 - Creamos [controladores y rutas](https://github.com/pierregermain/MyReact/commit/21df48455f373ef482e197f30e75107fc0f88d90) de prueba para el proyecto.

# Entidad Usuario

A nivel de base de datos se guardará la entidad una vez que hagamos el registro desde la propia API (usando en principio postman)

 - [Creación de la entidad](https://github.com/pierregermain/MyReact/commit/ab4ec4b81e6415482714bcce375d3bb5cf7f97e2)
 - [Validacion de datos](https://github.com/pierregermain/MyReact/commit/fae0f913938ffc9efc16c3dafd10999f34b6b490) al registrar usuario.

## Creacion de Usuarios

![image](https://user-images.githubusercontent.com/6091588/225290896-1e35c8ef-be2c-4e04-bfa5-60467c62b7e0.png)

Creamos algunos usuarios

_id | created_at | email | image | name | nick | password | role | surname
-- | -- | -- | -- | -- | -- | -- | -- | --
6411a63a8585efd043e5342e | 2023-03-15T11:04:26.691Z | p13@example.com | default.png | pierre | p13 | $2b$10$7qwfTirgBdDkLvBuZA62AuAljQD5uEzxJCy31eQN2H0Gzu8iKin3W | role_user | germain
6411a69e8585efd043e53431 | 2023-03-15T11:06:06.470Z | arnold@example.com | default.png | arnold | arnold | $2b$10$i4rikQ467riXAtNNAPPgWuPIzKviFe.v3WRCpRWhTYLObQAYr1DMy | role_user | schwarzenegger
6411a6af8585efd043e53434 | 2023-03-15T11:06:23.719Z | neo@example.com | default.png | neo | neo | $2b$10$ga9YB5P5DmAeNbzt81Ftk.ICut9KKwZ9E7cunu/b.tlRZqZVVk31K | role_user | martix
6411a6cc8585efd043e53437 | 2023-03-15T11:06:52.336Z | trinity@example.com | default.png | trinity | trinity | $2b$10$7O2Tu1W6OSdz10t4Q1iqAOMFT745gUnDeqFXfeVsBbNrhwDDq6cL. | role_user | matrix


## Otras funcionalidades

 - [Crear simple login](https://github.com/pierregermain/MyReact/commit/464ceecea0b98b166290c69d04d574d1928c6a91) sin verificación de contraseña
 - [Quitar contraseña](https://github.com/pierregermain/MyReact/commit/c48b4c4ccc3eb523a10c4d50f017d4679a221fec) del response con select
 - [Verificación de contraseña](https://github.com/pierregermain/MyReact/commit/65cf64bf2acf7336dd5b1851361ddc1bcf72ee3b) y devolver datos sueltos en el response
 - Crear [token jwt](https://github.com/pierregermain/MyReact/commit/e531a94c23deb0382be1363e24f83b4f2ef321d2) de authentificación.
 - [Uso de Middleware](https://github.com/pierregermain/MyReact/commit/252de54045c07dbe5c8b1af3cbb394a7f70fec46) para la authentificación usando la ruta de prueba con sus respectivos [fixes](https://github.com/pierregermain/MyReact/commit/309d06602e228de9b25a5e5c4fa524a6dcef1ac2).

## Uso del Middleware de autentificación

Primero hacemos login, obtenemos el token:

![image](https://user-images.githubusercontent.com/6091588/222565935-8d30f5c8-c525-4367-b540-3fec42bf41a2.png)

Luego usamos la ruta de prueba y le mandamos el token:

![image](https://user-images.githubusercontent.com/6091588/222565766-3ed703d4-be36-467a-a5ea-89a6026c8ea0.png)

 - [Devolvemos los datos del usuario](https://github.com/pierregermain/MyReact/commit/80e50070d0c9f803c568479ed856b7e073216547) desde el middleware

 - [Fix fecha de expiración](https://github.com/pierregermain/MyReact/commit/65e33030efd27da73223551296d4ab885002d3ad).

## Datos Perfil de usuario

[Commit relacionado
](https://github.com/pierregermain/MyReact/commit/a61fef9ec9e91f8d08608d94a4e13f87c58b54a7)

Notese que pasamos el token de autorización al hacer la llamada

![image](https://user-images.githubusercontent.com/6091588/222625003-839b5564-ea5c-4e36-bd99-6516c1656f37.png)

## Listado de usuarios

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/85572a5848c21ebfc3984549253e2aec7ca731ce)

## Edición de usuarios

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/89a50b4434d5d613c080f43fda414388b2fd453d)

 - Quitar [callback](https://github.com/pierregermain/MyReact/commit/19e6e77812b658f248ce001d21996802e77ad1d4) usando await e async

# Endpoints para ver y subir Ficheros

## Subir ficheros

A la hora de subir ficheros usamos multer, para subir fichero añadimos en postman el fichero tal cómo se puede ver en el siguiente pantallazo. El fichero quedaría subido en /uploads/avatars

[Commit relacionado
](https://github.com/pierregermain/MyReact/commit/22051bb9e8971f9c2d11b17459c8efef795245b0)

![image](https://user-images.githubusercontent.com/6091588/223405736-29e2d3bd-37f2-4da1-8ac9-195a2174fc36.png)

- [validación](https://github.com/pierregermain/MyReact/commit/dded9df3922a888129b3696c794a348a36f07f5d) de imágen.

## Endpoint para ver ficheros

![image](https://user-images.githubusercontent.com/6091588/223468823-abad8ae6-8938-451d-91f4-688e87fd65c7.png)

[Commit relacionado
](https://github.com/pierregermain/MyReact/commit/116964274ca0da18849de1e267ad227596f0f8a0)

- Pequeño [fix](https://github.com/pierregermain/MyReact/commit/52fd6602b5935f726c621822b04f220112a0cc31) a la hora de buscar el usuario actual.

# Controlador de Follows

Recordemos el modelo de datos de Follows:

```
                      +--------------+
                      | FOLLOW       | 
                      | _id          |
+---------<-----------+  user        |
+---------<-----------+  followed    |          
                      |  created_at  |            -          
                      +--------------+
```

En la tabla Follow, el campo *user* es el ID del usuario que sigue al usuario *followed*.



## Creación del Modelo Follow

Commits relacionados para crear el route sin realizar acciones:
 - Creción del [modelo](https://github.com/pierregermain/MyReact/commit/6fea957d145c5af08b306b21a41fe490a1c5976f).
 - Creación del método [save](https://github.com/pierregermain/MyReact/commit/3db2e81f4b68585830dfa3b72126a2f5953afa38) que por ahora no hace nada.
 - [fix](https://github.com/pierregermain/MyReact/commit/6ff04db3582f18195f48b1626c55262e64f1a353) del modelo de datos.
 - devolver datos en el [save](https://github.com/pierregermain/MyReact/commit/ef6d542a973e13c7ffacccf16e923241b06f9fd5)

## Acciones

### Guardar follow (Acción de seguir)

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/d53534358bee2eaf199f879b6467e10a04aeef6c)

Info que se manda:

![image](https://user-images.githubusercontent.com/6091588/225289288-20c68cac-0c7d-4979-99ca-5b513c4e7c46.png)

![image](https://user-images.githubusercontent.com/6091588/225288740-83c0e07c-0ae5-4242-9929-de6d46587f33.png)


Mandamos nuestro token de Authentication. Este lo recibimos mediante las siguientes líneas

```
  const identity = req.user;
```

#### Ejemplo

Estamos conectados con nuestro usuario p13 (su ID termina en 42e) y queremos seguir al usuario victor (su ID termina en ad1b).

Nuestro token de conexión lo mandamos así:

![image](https://user-images.githubusercontent.com/6091588/225301183-aa063069-742b-4c28-99de-c03d04243fab.png)

y el usuario que queremos seguir lo mandamos en el campo followed

![image](https://user-images.githubusercontent.com/6091588/225301319-6740d93b-60a1-4c89-bfaf-b6d971cb1763.png)

La info que nos devuelve el servicio es la siguiente

![image](https://user-images.githubusercontent.com/6091588/225301834-de4ecf78-4327-45bf-bf7e-6437e7b61fec.png)

La info que se guarda en DB es la siguiente

![image](https://user-images.githubusercontent.com/6091588/225302032-6dd8b511-17c6-42b9-a532-8337c9b9e6ae.png)




### Borrar follow

![image](https://user-images.githubusercontent.com/6091588/224690972-59ec03cb-2ba2-490a-a28a-4c1e542ba902.png)

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/2c4aec0e053a2e80ea2c0cb6c3cd5488f452223b)

### Listado de usuarios que sigue un usuario

[Controlador](https://github.com/pierregermain/MyReact/blob/3f5cce80b2a3e6cb8319bd50067c125444258586/api-rest-red-social/controller/followController.js#L95)

[Route](https://github.com/pierregermain/MyReact/blob/3f5cce80b2a3e6cb8319bd50067c125444258586/api-rest-red-social/routes/followRouter.js#L10)

[Añadimos pagination](https://github.com/pierregermain/MyReact/commit/b478f919070008c0dfcc9e3b70b96116accb0c63)

Ejemplo: Sacar la pagina dos del listado

![image](https://user-images.githubusercontent.com/6091588/225332024-713bbdf7-387f-4ec7-83d4-0ba539d8aeb0.png)

#### Sacamos los datos de nuestros followers y los usuarios que seguimos (user_following)

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/6b6ae663fa6aaf6ebd143eaa919276401e5d33fc)


![image](https://user-images.githubusercontent.com/6091588/225376956-b7bcec27-f42e-45c5-b231-ed1be6efff8c.png)

### Otras funcionalidad

#### Ver si seguimos un usuario y si dicho usuario nos sigue

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/66bf429bc43184b8e0c098dbafd30e897cef144a)

![image](https://user-images.githubusercontent.com/6091588/225436296-54504b7b-39b6-4785-8117-f68b84d86a35.png)

#### Info de seguidores en el listado de usuarios

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/9a706476a6fadf89611ecbd4d101ee5875e7be48)

#### Mis seguidores

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/fe98944691abe6930489f664eb5332ee41469e2f)




# Entidad Publicaciones

## Save
[Creación de la ruta](https://github.com/pierregermain/MyReact/commit/ad3f2cc864b9d091fb89fbf0b8fff2d802cf0291) y su [funcionalidad](https://github.com/pierregermain/MyReact/commit/23f0d8604c0aa63bdf34c4ef4ed1f406117886a5)

![image](https://user-images.githubusercontent.com/6091588/225906106-e1080d4e-53df-4fb5-873a-d0bdccbf8275.png)

![image](https://user-images.githubusercontent.com/6091588/225906241-712cb1c1-b445-431e-bf4b-0c97179d41b1.png)

## Detail

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/c4400803d63347731d06431062e7567de5906759)

![image](https://user-images.githubusercontent.com/6091588/225978136-7fa17f93-f3ac-4ac5-817d-604f9077fc7a.png)

## Borrar

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/a984df7c24546ef6fc1a7eb51b82f290b92de98f)

![image](https://user-images.githubusercontent.com/6091588/226042590-e24d4535-6bc0-40ae-ac43-b228b6810980.png)

## Listar

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/4aa441174c834f3f6260734c6922351cae0a50fc)
[Añadimos page al route](https://github.com/pierregermain/MyReact/commit/28fe46e0982f9d2d6534a5cbd6f431e5fa0682bd)

![image](https://user-images.githubusercontent.com/6091588/226624658-d741172f-780a-4e96-8ee1-1b15ad01e880.png)

## Añadir imagen

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/92abae0c89bf8acc2b6ae7fbec7aff26ed34e1d2)

Postman

![image](https://user-images.githubusercontent.com/6091588/227920430-00c4c43c-1273-4507-a392-f8d70b9f91c3.png)
![image](https://user-images.githubusercontent.com/6091588/227920496-d19505e5-f33e-4585-93c9-0bd8990d7271.png)
![image](https://user-images.githubusercontent.com/6091588/227920536-c5013731-5249-4e74-a72d-3c55b3323a33.png)

Sistema de ficheros
![image](https://user-images.githubusercontent.com/6091588/227920670-fb3fc89b-ef20-406d-a042-a32299837e6e.png)

Mongo DB

![image](https://user-images.githubusercontent.com/6091588/227920813-0807089b-2c93-43eb-bd5a-86c7ce5a93f7.png)


## Devolver imagen

Ejemplo:

![image](https://user-images.githubusercontent.com/6091588/229468963-36e88177-ad07-4f5d-aa69-f6b4b0ffb6ba.png)


[Commit relacionado](https://github.com/pierregermain/MyReact/commit/fa91aa114402c964f8c2287b3cc322ff2f440192)


## Listar todas las publicaciones (Feed de publicaciones)




