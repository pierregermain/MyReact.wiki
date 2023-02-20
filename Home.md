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