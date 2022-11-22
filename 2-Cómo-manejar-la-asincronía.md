## Callbacks

Cunado trabajamos con funciones asíncronas es importante que sepamos como funcionan para poder manejarlas de forma correcta.

1. Vamos a construir unas funciones asíncronas con callbacks, una para saludo y otra para despedida:
```js
function saludo(miNombre, miCallback) {
    setTimeout(() => {
        console.log('Hola, ' + miNombre);
        miCallback(miNombre);
    }, 1000);
}

function despedida(miNombre, otroCallback) {
    setTimeout(() => {
        console.log('Adios, ' + miNombre);
        otroCallback();
    }, 2000);
}
```

2. Ya las podemos usar, ejemplo:
```js
let nombre = 'Daniel';
console.log('Inciando proceso ...');
saludo(nombre, (nombre) => {
    despedida(nombre, () => {
        console.log('Terminando proceso ...');
    });
});
```

> No es la unica forma de construir funciones asíncronas, solo es la que usamos para ejemplificar nuestra explicación.

## Callback Hell: refactorizar o sufrir

El problema con los callbacks es que pueden generar un desorden en el código, para ejemplificar esto vamos a crear una función `hablar`:
```js
function hablar(callbackHablar) {
    setTimeout(() => {
        console.log('Bla bla bla...');
        callbackHablar();
    }, 1000);
}
```

1. La forma en que no deberíamos usar estas funciones es así:
```js
saludo(nombre, (nombre) => {
    hablar(() => {
        hablar(() => {
            hablar(() => {
                despedida(nombre, () => {
                    console.log('Terminando proceso ...');
                });
            });
        });
    });
});
```

> Aunque funciona se ve terriblemente desorganizado y más si necesitamos seguir agregando llamados.

2. En su lugar una buena idea sería crear un función intermedia:
```js
function conversacion(nombre, veces, callback) {
    if (veces > 0 ) {
        hablar(() => {
            conversacion(nombre, --veces, callback);
        });
    } else {
        despedida(nombre, callback);
    }
}
```

3. Que usaríamos así:
```js
let nombre = 'Dann';
console.log('Inciando proceso ...');
saludo(nombre, (nombre) => {
    conversacion(nombre, 3, () => {
        console.log('Proceso terminado...');
    });
});
```

## Promesas

Una forma más amigable para trabajar con código asíncrono son las promesas, así que en lugar de recibir un `callback` que va a correr al terminar, hacemos promesas, que pueden o no cumplirse.

1. Vamos a modificar nuestras 3 funciones para implementar promesas, quedarían así:
```js
function saludo(miNombre) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            console.log('Hola, ' + miNombre);
            resolve(miNombre);
        }, 1000);
    });
}

function hablar(miNombre) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            console.log('Bla bla bla...');
            resolve(miNombre);
        }, 1000);
    })
}

function despedida(miNombre) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            console.log('Adios, ' + miNombre);
            resolve(miNombre);
        }, 2000);
    });
}
```

2. Ahora solo tendríamos que usarlas así:
```js
let myName = "Santi";
console.log('Iniciando Proceso...');
saludo(myName)
    .then(hablar)
    .then(hablar)
    .then(hablar)
    .then(despedida)
    .catch((error) => console.log('Fallo : ' + error)) 
.finally(() => {
    console.log('Terminando Proceso');
})
```

Mucho más legible y sencillo de trabajar.

> Si alguna promesa en la cadena de `.then` devuelve un reject esto ira directamente al `.catch` evitando que el error se propague.

## Async/await

Esta es la nueva sintaxis para trabajar con procesos asincronos, ahora vamos a usar nuestras funciones `saludo`, `hablar` y `despedida` con esta sintaxis, para esto creamos una función:
```js
async function main() {
    let nombre = await saludo('Daniel');
    await hablar();
    await hablar();
    await hablar();
    await despedida(nombre);
    console.log('Terminamos');
}

console.log('Empezamos');
main();
```