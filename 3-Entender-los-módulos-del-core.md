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

1. Instala `node-gyp`. Hay que hacerlo de forma global. Para eso, ejecuta:

    ```npm i -g node-gyp@latest```

> Dependiendo del sistema de archivos, y los permisos, puede que tengas que usar sudo en linux y mac, o ejecutar como administrador en windows

2. Crea tu archivo fuente. Un ejemplo lo puedes encontrar en [la documentación de node](https://nodejs.org/api/addons.html#addons_hello_world)

   - hola.cc
  ```cc
     // hello.cc
  #include <node.h>

  namespace demo {

  using v8::FunctionCallbackInfo;
  using v8::Isolate;
  using v8::Local;
  using v8::Object;
  using v8::String;
  using v8::Value;

  void Method(const FunctionCallbackInfo<Value>& args) {
    Isolate* isolate = args.GetIsolate();
    args.GetReturnValue().Set(String::NewFromUtf8(
        isolate, "Hola Mundo").ToLocalChecked());
  }

  void Initialize(Local<Object> exports) {
    NODE_SET_METHOD(exports, "saludo", Method);
  }

  NODE_MODULE(NODE_GYP_MODULE_NAME, Initialize)

  }  // namespace demo
  ```

3. Crea un `binding.gyp` en la raiz del módulo.
```gyp
{
    "targets": [ 
        {
            "target_name": "addon",
            "sources": [ "hola.cc" ]
        }
    ]
}
```

> Si estas en WSL sigue esto [Ubuntu WSL](#ubuntu-wsl)

4. En la carpeta raiz del módulo, ejecuta:

    ```node-gyp configure```

5. Se habrá generado un directorio build.
6. En la carpeta raiz del módulo, ejecuta:

    ```node-gyp build```

7. El módulo se compilará. y podrás importarlo en javascript. Puedes revisar que exista el archivo `build/Release/addon.node` _(es un binario, así­ que no podrás abrirlo)_
8. Para usarlo, crea un archivo js. Para importarlo:

    ```const addon = require('./build/Release/addon');```

    y para usarlo:

    ```addon.saludo()```

    deberí­a imprimir `Hola Mundo`

### Ubuntu WSL

1. Instalar python3
```npm
sudo apt-get update
sudo apt-get install python3.10
```

2. GNU make
```npm
sudo apt-get install make
```

3. GCC Compilador
```npm
sudo apt install build-essential
```

> Ya puedes continuar con el 4 paso de [Módulos nativos en C++](#módulos-nativos-en-c)

## HTTP

Vamos a levantar un servidor con http, para esto, creamos un archivo `http.js`.
```js
const http = require('http');
http.createServer(router).listen(3000);

function router(request, response) {
    console.log('Nueva petición');
    console.log(request.url);
    response.writeHead(201, { 'Content-Type': 'text/plain'});

    switch (request.url) {
        case '/hola':
            response.write('Hola que tal');
            response.end();
            break;
        default:
            response.write('Error 404: Not found');
            response.end();
            break;
    }
}

console.log('Escuchando http en el puerto: 3000');
```

Este solo está escuchando y devuelve una cosa u otra dependiendo de la url.

## OS

Si necesitamos conocer información de bajo nivel este módulo es perfecto, entre las cosas que nos deja visualizar esta:

- `os.arch() `: Muestra la arquitectura de la máquina.
- `os.platform() `: Muestra el SO que corre la máquina.
- `os.cpus() `: Devuelve un array con la información de los nucleos de la máquina.
- `os.constants`: Errores de devuelve la máquina.
- `os.homedir() `: Muestra el path del home de la máquina.
- `os.tmpdir() `: Muestra el path de información temporal.
- `os.hostname() `: Devuelve el nombre de la máquina.
- `os.networkInterfaces() `: Entrega un array con la información de las interfaces de red.
- `os.freemem() `: Muestra la memoria ram disponible en bytes.
- `os.totalmem() `: Muestra la memoria ram total de la máquina en bytes.

Para usar el módulo basta con:
```js
const os = require('os');
```

## Process

El objecto process es una instancia de `EventEmitter`; podemos suscribirnos a él para escuchar eventos de Node.

- **UncaughtException**: Permite capturar cualquier error que no fue caputurado previamente. Esto evita que Node cierre todos los hijos al encontrar un error no manejado.
```js
process.on('uncaughtException', (err, origen) => {
    console.log('No se ha capturado un error:\n' + err );
});
```

- **exit**: Se ejecuta cuando Node detiene el Event Loop.
```js
process.on('exit', () => {
    console.log('El plroceso acabo');
    setTimeout(() => console.log(`Ya estoy desconectado del Event Loop, 
    F por este console.log :( 
    Ahora solo sincrono`), 0);
});
```

- **beforeExit**: Se ejecuta antes de que se desconecte del Event Loop.
```js
process.on('beforeExit', () => {
    console.log('El plroceso va ha terminar');
});
```

- **unhandleRejection**: Captura promesas rechazadas.

