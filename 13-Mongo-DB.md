# Mongo DB

 - MongoDB es una db NoSQL

## DB's SQL vs. NoSQL

| SQL  | NoSQL  |
|---|---|
| Relacional  | No Relacional  |
| Tablas  | JS  |
|  Esquema | POO  |
|   | Sencillo  |
|   | Velocidad  |
|   | Esquema libre  |

## Ejemplo SQL

Tenemos:

| Tabla | Columna | Columna |
|---|---|---|
|Fila|Registro|Registro|
|Fila|Registro|Registro|
```
Select name, email
FROM users
```

## Ejemplo Mongo DB

|  | Campo | Campo |
|---|---|---|
|Documento|Datos del doc.|Datos del doc.|
|Documento|Datos del doc.|Datos del doc.|


Documento JSON:
```
{
  nombre: 'Pierre',
  email: 'example@example.com'
},
// Documento 2 (en SQL era una Fila)
{
  campo: datos del doc.,
  campo 2: datos del doc.
}
```

# Instalación de Mongo DB

Ir a [mongodb.com](https://www.mongodb.com/) y buscar *Community Server* > MongoDB locally

Deberías instalar en el caso de linux siguiente estos pasos: https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/

## Ejecutar mongodb

Una vez instalado, comandos a ser usados:

```

sudo systemctl start mongod
sudo systemctl status mongod
sudo systemctl stop mongod
sudo systemctl restart mongod

```

## Usar mongodb

Conectarse al Shello de mongo:

```
mongosh
```

Comandos interesantes dentro de mongosh

```
help
db.version()
show dbs;
use local;
show collections;
```

## Creación de una db




min 5
https://www.udemy.com/course/master-en-react-aprender-reactjs-hooks-mern-nodejs-jwt/learn/lecture/32997542#overview