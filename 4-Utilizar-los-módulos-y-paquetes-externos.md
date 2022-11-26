## Gestión de paquetes: NPM y package.json

Primero corremos 

```npm
npm init
```

ó

```npm
npm init -y
```

Luego ya podremos instalar las dependencias que necesitemos, con:

```npm
npm install namePackage
```

También puedes correr este comando de una vez, para más detalles consulta el curso de [NPM gestión de paquetes y dependencias](https://github.com/dan33pro/CusoDeNPM-JS).

## Construyendo módulos: Require e Import

Ya vimos como trabajar con módulos del core de Node y con módulos de NPM, pero y si queremos usar módulos que recién estamos creando, para esto tenemos dos formas.

### Forma tradicional

Esta es la primera forma que ha estado disponible durante mucho tiempo, supongamos que tenemos un file con nuestro módulo, **ejemplo** `my-module.js` con:

```js
let usuario = {
    name: '',
    last_name: '',
    edad: 0,
};

function saludar() {
    console.log('Hola Gente!!');
}

function registrar( nName = 'Daniel', nLast_name = 'Cespedes', nEdad = 19 ) {
    usuario.name = nName;
    usuario.last_name = nLast_name;
    usuario.edad = nEdad;

    console.log('Un gusto conocerte ' + usuario.name );
}

function despedirse() {
    console.log('Adios ' + usuario.name + ' :)');
}

module.exports = {
    saludar,
    despedirse,
    registrar,
    usuario,
};
```

Este es nuestro módulo que saluda, registra un usuario y se despide, para usarlo supongamos que tenemos otro file, ejemplo `index.js`, en este basta con:

```js
const myModule = require('./my-modulo');
```

```js
myModule.saludar();
myModule.registrar('Lucas', 'Miranda', 15);
myModule.despedirse();
```

### ES6 Modules

La nueva sintaxis que se implemento es así, supongamos que tenemos un archivo `my-module.mjs` con nuestro modulo, y otro `index.mjs` donde lo queremos usar.

> La extensión **.mjs** no es obligatoria pero sí que es una buena práctica.

En el primero tendremos nuestras funciones y atributos tal cual, pero la forma de exportar cambia:

```mjs
let usuario = {
    name: '',
    last_name: '',
    edad: 0,
};

function saludar() {
    console.log('Hola Gente!!');
}

function registrar( nName = 'Daniel', nLast_name = 'Cespedes', nEdad = 19 ) {
    usuario.name = nName;
    usuario.last_name = nLast_name;
    usuario.edad = nEdad;

    console.log('Un gusto conocerte ' + usuario.name );
}

function despedirse() {
    console.log('Adios ' + usuario.name + ' :)');
}

export default { saludar, registrar, despedirse, usuario };
```

Y en el archivo donde los queremos usar, cambia la forma de importar, en su lugar sería:

```mjs
import myModule  from "./my-modulo.mjs";
```

```mjs
myModule.saludar();
myModule.registrar();
console.log(myModule.usuario);
myModule.despedirse();
```