# Routing


## Creación proyecto

 - Creación proyecto

https://github.com/pierregermain/MyReact/commit/c0a71bfd98e33cbcb07dc29faa6fa1e23a6def6d

 - Borrar ficheros no necesarios

https://github.com/pierregermain/MyReact/commit/8366e0da109e12b6ec610d0e6025486a643e9f96

## Instalación React Router

### Instalación React Router DOM

 - Info oficial en [reactrouter.com > Tutorial](https://reactrouter.com/en/main)

 - Comando a ser usado para instalar la última versión estable de la versión 6

```
npm install react-router-dom@6
```

 - Resultado: nos actualiza el package.json y lock y nos instala todo en la carpeta node_modules (no está en git al considerarse los binarios del aplicativo). Mas info en el siguiente [commit](https://github.com/pierregermain/MyReact/commit/b30e5c545c0d0131e4f8e30bd7547f50ff2fc9df)

### Configuración Router y Creación de Rutas

## Creación de Rutas

 - Páginas https://github.com/pierregermain/MyReact/commit/e9a77e91f94ce6600269bf0c8efb7b5043d097ab
 - Ruta /* https://github.com/pierregermain/MyReact/commit/4ed9d7a9dfc73e2a6c2e4174e967448dfc55645f

 - Creación del Layout básico : https://github.com/pierregermain/MyReact/commit/98d471575964980cba7c592a145b3dc02057a828

# Menú Principal

## Navegación clasica no instantánea

https://github.com/pierregermain/MyReact/commit/0614b130af1ffa316b08335091c0c6610f3d1c09

## Navegación tipo SPA

Cambio de anchors por NavLink's : https://github.com/pierregermain/MyReact/commits/main

## Poner enlace actual en negrita

 - Uso de NavLink https://github.com/pierregermain/MyReact/commit/0d11c0ce78ad0b1a0290bf08b1c848a6aad90b36

# Crear Página de Error 404

Uso de Link (Igual que NavLink pero para links que no sean de navegación): 

https://github.com/pierregermain/MyReact/commit/5fd96c63c966775612f754aa78054be4d0689c2c

# Parámetros en las URL's

https://github.com/pierregermain/MyReact/commit/152a1ffb4427c9c7cb867bcc8f050790f043dd0b

## Parámetros opcionales

 - La manera cutre de hacerlo: https://github.com/pierregermain/MyReact/commit/e635a612839d6571428a0dd1901b639827f2d121
 - Definir valores por defecto: https://github.com/pierregermain/MyReact/commit/df1e84c62efc98f5693ecb5e083b0d09a8fbbdd8
 - Definir valores por defecto desde la definición: https://github.com/pierregermain/MyReact/commit/70baed23810b67277e4edaa48e26ab50a30d4382
 - Definir mensajes por defecto en caso de no tener datos algún parámetro: https://github.com/pierregermain/MyReact/commit/c6ac05c5c101352159db3d3b9edfe0143f02756e

# Redirects con el routing hook

Ejemplo: Rediregir desde /ppg a /persona/pierre/germain https://github.com/pierregermain/MyReact/commit/23df84279ba7d312d6a1607bb4446549a1798ae3

# Hook useNavigate para redirects

https://github.com/pierregermain/MyReact/commit/50696ed27be73f6a1d0baf349f2494b2ab4d6a82

# Subrutas

https://www.udemy.com/course/master-en-react-aprender-reactjs-hooks-mern-nodejs-jwt/learn/lecture/31812702#overview

