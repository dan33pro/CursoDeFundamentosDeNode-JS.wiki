## Globals

En Node tenemos el objeto **global** que contiene métodos y propiedades básicas que usamos en Node.

> **global** es un equivalente de **this** en el navegador

En node **this** es un alias de **global**

```js
this == global // True
```

Algunos métodos que se incluyen en el **global** son:

- **setTimeOut**: Se encarga de llamar a otra función después de un periodo de tiempo.
- **setInterval**: Llama a otra función cada intervalo de tiempo.
- **setImmediate**: Equivalente a setTimeOut pero con tiempo 0.
- **clearTimeOut**: Detiene un setTiemOut.
- **clearInterval**: Detiene un setInterval.


## File System

Para usar el módulo:
```js
const fs = require('fs').promises;
```

> también se puede sin el `.promises` pero para esta implementación lo haremos con él.

También creamos nuestras funciones utilitarias: 
- Leer archivo:
```js
async function readFile(ruta) {
    try {
        const data = await fs.readFile(ruta);
        return data.toString();
    } catch (error) {
        console.log(error);
    }
}
```

- Escribir archivo:
```js
async function writeFile(ruta, contenido) {
    try {
        await fs.writeFile(ruta, contenido);
    } catch (error) {
        console.log(error);
    }
}
```

- Borrar archivo:
```js
async function deleteFile(ruta) {
    try {
        fs.unlink(ruta);
    } catch (error) {
        console.log(error);
    }
}
```

## Console

Con console podemos imprimir todo tipo de información, estos son los principales console:

1. Información:
    - `console.log`
    - `console.info`
2. Alertas:
    - `console.error`
    - `console. Warn`
3. Utilidades:
    - `console.goup` y `console.groupEnd`
    - `console.table`
    - `console.count` y `console.countReset`

## Errores (try / catch)

Capturar los errores es fundamental para que nuestras apps funcionen correctamente, es así como protegemos la ejecución en el hilo principal. Por esto es importante aprender a controlarlos.

1. En síncrono:
```js
function falla(num) {
    return num + sum;
}

function sumar(num) {
    falla(num);
}

try {
    sumar();
} catch (error) {
    console.error('Algo fallo en sincrono: ' + error.message);
}
```

> Los errores retornan en la cadena de llamados

2. En asíncrono:
```js
function sumAsync(num) {
    setTimeout(() => {
        try {
            return num + sum;
        } catch (error) {
            console.error('Algo fallo en asincrono: ' + error.message);
        }
    }, 1000);
}

sumAsync(5);
```

## Procesos hijo

El módulo de procesos secundarios de Node.js (child_process) tiene dos funciones spawn y exec, mediante las cuales podemos iniciar un proceso secundario para ejecutar otros programas en el sistema.

La diferencia más significativa entre child_process.spawn y child_process.exec está en lo que spawn devuelve un stream y exec devuelve un buffer.

- Usa **spawn** cuando quieras que el proceso hijo devuelva datos binarios enormes a Node.
- Usa **exec** cuando quieras que el proceso hijo devuelva mensajes de estado simples.
- Usa **spawn** cuando quieras recibir datos desde que el proceso arranca.
- Usa **exec** cuando solo quieras recibir datos al final de la ejecución.

## Módulos nativos en C++


