# MongoDB

![image](https://user-images.githubusercontent.com/6091588/217228858-b530762b-747c-4c55-83c6-6228e9b4e148.png)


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

Ir a [mongodb.com](https://www.mongodb.com/) y buscar > Products > *Community Server* > MongoDB locally

Deberías instalar en el caso de linux siguiente estos pasos: https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/

## Ejecutar mongodb

Una vez instalado, comandos a ser usados:

```

sudo systemctl start mongod
sudo systemctl status mongod
sudo systemctl stop mongod
sudo systemctl restart mongod

```

## Usar mongodb con mongosh

Conectarse al Shello de mongo:

```
mongosh
```

Comandos interesantes dentro de mongosh

```
> help
> db.version()
> show dbs;
> use local;
> show collections;
```

## Creación de una db usando mongosh

```
> use videjuegos
```
### Insertar datos

Insertar datos en la collection ps4
```
db.ps4.insertOne({titulo:"The Last of US Part 2" ,genero:"Aventuras", anio:2020});
```

### Consultar collection

```
videjuegos> show collections;
ps4

---

videjuegos> db.ps4.find();
[
  {
    _id: ObjectId("63e2160c66c885530e1845c7"),
    titulo: 'The Last of US Part 2',
    genero: 'Aventuras',
    anio: 2020
  }
]

---

videjuegos> db.ps4.find({anio:2020});
[
  {
    _id: ObjectId("63e2160c66c885530e1845c7"),
    titulo: 'The Last of US Part 2',
    genero: 'Aventuras',
    anio: 2020
  }
]

```

### Borrar dato en una collection

```
videojuegos> db.ps4.deleteOne({anio:2020});
{ acknowledged: true, deletedCount: 1 }

---

videojuegos> db.ps4.deleteMany({anio:2020});
{ acknowledged: true, deletedCount: 3 }

```
# Uso de Mongodb GUI (Compass)

Ir a [mongodb.com](https://www.mongodb.com/) y buscar > Products > Tools > Compass 

## Uso de Compass

![image](https://user-images.githubusercontent.com/6091588/217226189-c7a0cf12-cf3b-491f-a20b-624dd33ea68d.png)


