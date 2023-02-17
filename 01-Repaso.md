# React wiki!

Este wiki de React esta basado en este [curso](https://www.udemy.com/course/master-en-react-aprender-reactjs-hooks-mern-nodejs-jwt/) de udemy de victor robles.

# Html

* DOCTYPE definimos html
* etiqueta html
  * etiqueta head con etiquetas:
    * meta
    * title
  * etiqueta body con etiquetas
    * h1, h2, ...  
    * p, br, hr, ul con li, ol con li
    * `<img alt="texto" src="url-imagen">       `
    * `<a href="link"></a>  `
    * table con tr y td
    * form con label e input, select, input de type submit
    * Etiquetas para organizar el contenido: nav, section, aside, footer

# CSS

 - Podemos meter css's en etiqueta syle dentre del head
 - O definimos la etiqueta link con `<link rel="stylesheet" type = "text/css" href="./syles.css" />`
 
## Css mas usados
 - font-family
 - acceder a id's con #container
 - acceder a clases con .container
 - background
 - width, margin, border
 - margin, padding
 - Seleccionar todos con `*{}`
 - text-align: center
 - line-height 
 - color, border
 - float
 - list-style: none
 - `.clearfix {clear: both;}` // Para que los elementos debajo no hagan float
 - width con calc para quitar padding al width
 - .article:first-child

# Flexbox

[repaso-flexbox](https://github.com/pierregermain/MyReact/tree/main/repaso-flexbox)

# Css Grid

[repaso-css-grid](https://github.com/pierregermain/MyReact/tree/main/repaso-css-grid)


Truco: Superponer Grid desde el Inspector:

![Superponer Grid](https://github.com/pierregermain/MyReact/blob/main/repaso-css-grid/superponer-grid.png)

# Sass

 - Instalación de SASS: Verlo desde la page de sass

 - Ficheros:
   - styles.sass (sintaxis sin llaves)
   - styles.scss (sintaxis con llaves)

 - Compilar:

```
sass --watch styles.scss styles.css
```

## Variables

```
$color-red = red;
```
luego:  
```
color: $color-red;
```

## Anidación

```
.body {
  h1 {}
  p {}
}
```

## Incluid Ficheros de sass en otro fichero de sass

Al modulo sass lo llamo con underline

```
_anidacion.sass
```

luego uso el 

```
@use 'anidacion';
```

## Mixins (funciones)

```
@mixin mifuncion($fondo : white) {
  color: $fondo;
  border: 1px solid black
}
```
luego: 

```
.body {
  @include mifuncion($fondo: yellow);
}
```
con valor defecto: 
```
.body {
  @include mifuncion();
}
```

## Operadores

En Css solo podemos usar calc. Pero en Sass podemos hacer mas operaciones

```
width: 400px + 100px
```

# JS

## Repaso JS

https://github.com/pierregermain/MyReact/blob/main/repaso-js/index.html
https://github.com/pierregermain/MyReact/blob/main/repaso-js/main.js


## Clases y Herencia

https://github.com/pierregermain/MyReact/blob/main/repaso-js/index2.html
https://github.com/pierregermain/MyReact/blob/main/repaso-js/clases.js
















