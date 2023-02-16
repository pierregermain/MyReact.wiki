# Introducción

 - Ahora vamos a hacer el Frontend del Blog
 - Vamos a usar [Vite](https://vitejs.dev/) para crear proyecto de React (en vez de `npx create-react-app`)
 - Con Vite se puede trabajar con varios framworks
 - Vite es muy rápido y se pueden crear muchos tipos de [proyectos](https://vitejs.dev/guide/#trying-vite-online).

## Creamos el proyecto con Vite

```
$ npm create vite@latest # Despues de pasar por el wizard
$ cd 15-blog
$ npm install
$ npm run dev

```

Esto nos crea los siguientes [ficheros](https://github.com/pierregermain/MyReact/commit/d2971f1949cc739629bb41a668d5c96a2eb05bc8).

Nos vamos a [localhost](http://localhost:5173/) 

![image](https://user-images.githubusercontent.com/6091588/217876191-374dc5ae-2359-4592-ba1e-dc15e96f72c9.png)

# Script para ejecutar el MERN Stack

[Script](https://github.com/pierregermain/MyReact/blob/main/master-react/15-blog/arrancar-proyecto.sh)

# Estructura y componentes

 - El layout será cómo en el proyecto [05-maquetación](https://github.com/pierregermain/MyReact/tree/main/master-react/05-maquetacion)
 - Creamos la [estructura básica](https://github.com/pierregermain/MyReact/commit/170df483f0cd2713a7ee6b34d24ffac1829a233e) de la web
 - Creamos las [rutas](https://github.com/pierregermain/MyReact/commit/3d425ee01be43ef1b20077df050b0f47494de6dd).
 - Añadimos [maquetación](https://github.com/pierregermain/MyReact/commit/d4384bc72b0aa5c9c3c1e2f229925d27e2c8e4a8).
 - Actualizamos [Nav](https://github.com/pierregermain/MyReact/commit/d57e7360f781796df80fcb962d1578610d1fc25b).
 - Actualizamos [maquetación](https://github.com/pierregermain/MyReact/commit/92e4d076c92066b2991202c6bc41d6fb3b3b343a) para Artículo

# Funcionalidad CRUD

## Las Rutas

Recordemos nuestras rutas de nuestro [api-rest](https://github.com/pierregermain/MyReact/wiki/14-Crear-API-REST-en-Node.js).

```
// Rutas GET (obtener datos)
router.get("/read/:last?", articleController.read);
router.get("/readone/:id?", articleController.readone);
router.get("/image/:file", articleController.image);
router.get("/search/:search", articleController.search);

// Rutas Delete (borrar datos)
router.delete("/delete/:id?", articleController.remove);

// Rutas PUT (editar datos)
router.put("/edit/:id?", articleController.edit);

// Rutas POST (crear datos)
router.post("/create", articleController.create);
router.post("/upload-image/:id", [uploads.single("file0")], articleController.uploadImage);
```

## READ Artículos

 - [Hardcodeamos los artículos](https://github.com/pierregermain/MyReact/commit/c8caed7ab3512d7e7b9dcf2e47d1a6621efe485c)

![image](https://user-images.githubusercontent.com/6091588/218506552-eef7fc5d-b284-487f-b6ec-cc34aae924e0.png)

 - Mostar [artículos harcodeados](https://github.com/pierregermain/MyReact/commit/8592fdd91c40f89ea34557dfd03d36b849fd9c34)
 - Mostar artículos por [petición Ajax](https://github.com/pierregermain/MyReact/commit/c4be2ef99920f82b210166ca4a9f5c8cec065863)
 - Metemos la petición en un [helper de petición de Ajax](https://github.com/pierregermain/MyReact/commit/eb40e9eb8e81fb38c64cde16ffc6fbf46cafb346).
 - Metemos la parte de listar artículos en un componente aparte. [Commit relacionado](https://github.com/pierregermain/MyReact/commit/6daaf7c2c2f0a907c87d29d253cb4ef02dfa5ad2)

## CREATE Artículos
 - Creamos el [formulario](https://github.com/pierregermain/MyReact/commit/7ac88ff5598952dde357b7b9a0fd988071e2eece) con sus estilos.
 - [Recogemos los datos](https://github.com/pierregermain/MyReact/commit/d481e9044d279a7eb357077b5d588132c32063d0) del formulario.
 - Realizamos la funcionalidad para [guardar los datos en db](https://github.com/pierregermain/MyReact/commit/28ec46c577d333e3352c2c75695852f472f6015f).

### Subir Imágen
 - Funcionalidad para [subir imágen](https://github.com/pierregermain/MyReact/commit/51c4f952edd300d0de854265c3a6eb7dfaf0e4d4).
 - Pequeñó fix para poder interpretar si se han subido o no imágenes poniendo un nuevo estado [status_img](https://github.com/pierregermain/MyReact/commit/48ebebbe78dc34f51f7775de0dbda2293bf7e172) en la API.
 - Visualizar imágen en el [fontend](https://github.com/pierregermain/MyReact/commit/7cf63e815eafcc7301554023f5f49ede3a6eebc2).

## DELETE

 - [Commit relacionado](https://github.com/pierregermain/MyReact/commit/80e075c5ec63623d3214cb534162749ff2878ca8)

## UPDATE (EDITAR)

 - Añadimos el [componente Editar](https://github.com/pierregermain/MyReact/commit/2c4f4d5b233ab72f0c4ec090e2261070652a4067) para poder cargar un artículo con sus campos correspondientes. Este componente esta basado en el componente Crear.
 - Añadimos a los campos el value por defecto y la [funcionalidad Ajax](https://github.com/pierregermain/MyReact/commit/2f5b5aa573c577c7165d6c1e0c0a76e903531588).
 - Realizamos un [fix](https://github.com/pierregermain/MyReact/commit/77ed5e13d0ebbac53cedcd04ae94f87e96bbebd3) para poder subir imágenes.
 - **OJO**: Tengase en cuenta que al editar un artículo, cómo la validación es la misma que al crear un artículo te va pedir que edites el título y la descripción.

# Funcionalidad Buscar
 - Añadimos la [ruta](https://github.com/pierregermain/MyReact/commit/d9edca1be15cf43bd539a05160f7b84b3bc36d99) y el page de búsqueda.
 - Usamos el hook [useNavigate](https://github.com/pierregermain/MyReact/commit/82e787666c50f3e5adbac863e6cd2e79264ffaee) para el Sidebar para que redireccione al componente buscar a la hora de buscar algo.
 - Añadimos la funcionalidad de [buscar](https://github.com/pierregermain/MyReact/commit/fa7729e798aa56532ea0d9a3d0c6a968c4d6cf67).
 - Realizamos un [fix](https://github.com/pierregermain/MyReact/commit/bf8606c1ce362d722f1d04532f3e62d7b9328b1a) en el componente para que funcione bien la búsqueda. También realizamos otro fix en nuestro [helper](https://github.com/pierregermain/MyReact/commit/bfbd55f513ce02cf36e817c6236e8aa649c388d1) de Ajax.

# Página Individual de un artículo

https://www.udemy.com/course/master-en-react-aprender-reactjs-hooks-mern-nodejs-jwt/learn/lecture/34111354#overview
