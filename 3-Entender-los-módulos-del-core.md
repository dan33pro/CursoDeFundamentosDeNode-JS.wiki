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
        console.log(error)
    }
}
```