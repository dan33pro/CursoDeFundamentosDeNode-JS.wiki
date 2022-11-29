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