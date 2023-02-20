Title: 16 API REST Red Social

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
 2006  npm init
 2012  npm install express #Dependencias de comunicaciones para la API
 2013  npm install mongoose #Trabajar con la db facilmente
 2014  npm install mongoose-pagination
 2015  npm install multer #Poder subir ficheros
 2016  npm install moment #Trabajar con fechas
 2017  npm install validator #Validar datos
 2018  npm install bcrypt-nodejs #Cifrar strings para contraseñas
 2020  npm install jwt-simple #Trabajar con JWT
 2021  npm install cors #Accesos cruzados entre dominios
 2022  npm install nodemon --dev#Trabajar en dev
 2023  npm install nodemon --save-dev #Trabajar en dev
```

y agregamos nuestro comando start al package.json

[Commit relacionado](https://github.com/pierregermain/MyReact/commit/ba01b03d1af29017d3ff677a9cbcb540b717b6b8)

 - Agregamos [script se arranque](https://github.com/pierregermain/MyReact/commit/d87474f7958c85dca61757109688dbcf6b3d41c8).
 - Probamos ruta tipo [hello world](https://github.com/pierregermain/MyReact/commit/0bb414dc8e5f3af401f74f181e9dcc44a0607bcb).
 - Creamos [controladores y rutas](https://github.com/pierregermain/MyReact/commit/21df48455f373ef482e197f30e75107fc0f88d90) de prueba para el proyecto.