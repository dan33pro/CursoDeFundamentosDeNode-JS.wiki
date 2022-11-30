## Benchmarking (console time y timeEnd)

Si necesitamos medir el rendimiento de cada uno de nuestros procesos, una forma muy sencilla de hacerlo es con `console`, para esto es tan sencillo como:
```js
let suma = 0;

console.time('Bucle');
for (let i = 0; i < 100000000; i++) {
    suma++;
}
console.timeEnd('Bucle');
```

Y en caso de que sea un proceso asíncrono podría ser:
```js
console.time('Asíncrono');
console.log('Empieza el proceso asíncrono');
asincrona()
    .then((response) => console.log(response))
    .finally(() => console.timeEnd('Asíncrono'));
```

Donde nuestra función retorna una promesa:
```js
function asincrona() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve('Termina el proceso asíncrono');
        }, 1000);
    });
}
```

## Debugger

NodeJs tiene un modo de debug integrado. Para hacer la inspección por consola que tiene Node integrada se puede ejecutar el siguiente comando.

```node
node --inspect path/myFile.js
```

En Chrome y Edge existe un inspector más avanzado que se activa escribiendo en la barra de búsqueda:
```
chrome://inspect
```
```
edge://inspect
```

## Error First Callbacks

Un patrón que se sigue siempre en cualquier lenguaje y programa de devs es Error First Callbacks, esto quiere decir que siempre que tengamos un callback el primer parámetro debería ser el error.

> Esto se usa por la convención de que todo puede fallar.

En un contexto síncrono suele usarse `throw err` para disparar el error y capturarlo con un `try catch`, pero en un contexto asíncrono esto no va a funcionar, de ahí la necesidad de esta convención:

### Ejemplo:

```js
function asíncrona(callback) {
    setTimeout(() => {
        try {
            let a = 5 + x;
            callback(null, a);
        } catch (error) {
            callback(error);
        }
    }, 1000);
}

asincrona((err, dato) => {
    if (err) {
        console.error('Tenemos un error');
        console.error(err);
        return false;
    }

    console.log('Todo está en orden, el dato es: ' + dato);
});
```

