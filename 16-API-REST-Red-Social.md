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

A nivel de base de datos se guardará la entidad una vez que hagamos el registro desde la propia API (usando en principi postman)

 - [Creación de la entidad](https://github.com/pierregermain/MyReact/commit/ab4ec4b81e6415482714bcce375d3bb5cf7f97e2)
 - [Validacion de datos](https://github.com/pierregermain/MyReact/commit/fae0f913938ffc9efc16c3dafd10999f34b6b490) al registrar usuario.