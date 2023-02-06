# Hook useRef

El hook useRef hace básicamente referencia a un elemento del DOM, siempre tendrá y se actualizará con respecto al valor más nuevo de dicho elemento.


 - [Inicialización del proyecto 09-use-Ref](https://github.com/pierregermain/MyReact/commit/42dd93fcafbbde592afefc7fe0e7aa7c3f70fb31)
 - [Uso de useRef en un Formulario](https://github.com/pierregermain/MyReact/commit/4a7923f4bed0f56348f6d8ab7d27dbfcfe233b61)
 - [Acceso a variable en un timeout con useRef vs. sin useRef](https://github.com/pierregermain/MyReact/commit/84d646bd2c482b479489ca22eff0696c11a6033a)

# La función memo y el Hook useMemo

Memoriza el resultado impreso de un componente. Con este hook no se vuelve a llamar al componente al no ser que se haya modificado.
 
## Uso de la función React.memo

 - [Añadir ejemplo listado de empleados sin useMemo](https://github.com/pierregermain/MyReact/commit/088399cd3c75a08d7b8efe9bc3040cc7003207cc)
 - [Uso de useMemo en listado de empleados](https://github.com/pierregermain/MyReact/commit/aad806c5f6b742b30cae4ecd70c7ce2e7c19d798)

## Uso de la función React.memo con Ajax

El listado de empleados lo vamos a tomar desde https://reqres.in/api/users?page=2

Los commits interesantes de esta parte son:

 - [Primer ejemplo de useMemo simple](https://github.com/pierregermain/MyReact/commit/aad806c5f6b742b30cae4ecd70c7ce2e7c19d798)
 - [Uso de useMemo con call a Ajax](https://github.com/pierregermain/MyReact/commit/34a38c5abb3c45eb3d53ac9d95aeb48c732c18f9)

Nota: los console.log deberían ir metidos dentro de un useEffect para que no se ejecuten tantas veces.

## Uso del Hook useMemo en una TODO List

 - [TODO List, función add tarea](https://github.com/pierregermain/MyReact/commit/1040e0526cc75a1ddfc47ab2e1a924b53083ad0b)
 - [TODO List, función borrar tarea](https://github.com/pierregermain/MyReact/commit/70c37903d5f8ea67788478ef6200854687f87858)
 - Guardar tarea pesada en un hook useMemo:
    - [Creación de una tarea pesada](https://github.com/pierregermain/MyReact/commit/6a743bf30810958807922a52a18438f6a9deab5e)
    - [Uso de useMemo para una tarea pesada](https://github.com/pierregermain/MyReact/commit/8b90615773ece40de15d68e7960360ce739d5797)

Resultado final en este [commit](https://github.com/pierregermain/MyReact/commit/f9dd2900ddd28d120e385a5bed9393e9579c9504) donde uso Tabs para mostrar el componente Tareas y Gestion en cada tab

# Hook useCallback
 - [Ejemplo de mensaje que se muestra cada vez que se actualiza el componente](https://github.com/pierregermain/MyReact/commit/34ca24464ab3da3e95b3209a56ba639d7395164c)
 - Uso de useCallback para que una función sólo se ejecute cuando ha [cambiado una variable](https://github.com/pierregermain/MyReact/commit/ea1c716d57871b8aa733493e0c732c5cf3347da5) y luego metiendo el mismo mensaje en el [useEffect](https://github.com/pierregermain/MyReact/commit/0c010f82579cca7aeb7e1602bd5c3cbc9b747235)

# Hook useEffect vs useLayoutEffect

 - [Añadir console.log's en useEffect y useLayoutEffect](https://github.com/pierregermain/MyReact/commit/f0647ba8320d20784fbf471b45afed3299f93bf4). Primero se ejecuta el useLayoutEffect y después (cuando ya se ha renderizado el DOM) el useEffect. 
 - Añadir texto desde los hooks. El de [useEffect prevalece](https://github.com/pierregermain/MyReact/commit/f1fa26642b0ccfc2a81efbe3de36cf6c27296445).
 - [Mover caja con useEffect y useLayoutEffect](https://github.com/pierregermain/MyReact/commit/d82c54d528ae4ecc8f80ba04fa51f6551bc98730). Si ves que hay parpadeos, meterlo en el useLayoutEffect!

# Hook useReducer
 - Es un hook menos usado que el useState
 - [Estructura general de useReducer](https://github.com/pierregermain/MyReact/commit/5a35d01d66d79ccfb2058210dcaa1c5f7b553bf9)
 - [Uso de useReducer para añadir elementos al juegos localstorage](https://github.com/pierregermain/MyReact/commit/9e711e8e23f6d043ea54c0fd599e28e7efec5450)
 - Obtener [lista](https://github.com/pierregermain/MyReact/commit/6d00ff9ed36f1abbe9f7da6a344b0cbee37293c1) de juegos.
 - Añadir funcionalidad de [borrar](https://github.com/pierregermain/MyReact/commit/a36d2b32de37ee1363ea15e2d86d84f34b4b0d47) usando el useReducer.
 - Añadir funcionalidad de [editar](https://github.com/pierregermain/MyReact/commit/2038645256e2ef8ecf669e755a7395f7ced61c76) usando el useReducer.

# Hook useId

Sirve para crear un ID único para toda mi App.

 - Ejemplo de uso simpel con [useId](https://github.com/pierregermain/MyReact/commit/27cff1382c7fa6f0cbca5fbddeb31bf8261b37c1#diff-03983d11986883f86a8c2baa3163b500f5da5952cabb1da8aae5821a44466691)
