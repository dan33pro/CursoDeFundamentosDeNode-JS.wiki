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

## Módulos útiles

### bcrypt

Es una es una función de hashing de contraseñas diseñada por Niels Provos y David Mazières, basada en el cifrado Blowfish, con este módulo podemos cifrar contraseñas para no tenerlas directamente, así como ver si una cadena puede o no generar cierto hash.

```npm
npm install bcrypt
```

- `.hash`: Recibe una contraseña, un número de ciclos, y una arrow function, devuelve un hash.
- `.compare`: Recibe una contraseña, un hash, y una arrow function, devuelve un boolean.
- etc.

### moment

Es un paquete de JavaScript que facilita el análisis, validación, manipulación y visualización de la fecha y hora en JavaScript. Este permite mostrar fechas en un formato legible por humanos según su ubicación.

```npm
npm install moment
```

- `.moment()`: Crea una instancia de moment
- `.toString()`: Devuelve un string con la fecha y hora de acuerdo a una zona horaría.
- `.format()`: Nos permite obtener la fecha y hora con el formato que necesitemos.
- etc.

### sharp

Nos permite convertir imágenes grandes en formatos comunes a imágenes JPEG, PNG, WebP, GIF y AVIF más pequeñas y fáciles de usar de diferentes dimensiones.

```npm
npm install sharp
```

- `.resize()`: Recibe dimensiones para redimensionar una imagen.
- `.toFile()`: Recibe el nombre y extensión de salida de la imagen.
- `.grayscale()`: Pasa la imagen a una escala de grises.
- etc. 

> Estos módulos los podemos importar tanto con require como con import.

## Datos almacenados vs en memoria

**Datos en memoria**
- Es más rápido, debido a la distancia entre la CPU y la memoria RAM, se usa para leer y escribir información de manera rápida.
- La información se guarda de forma temporal.

**Datos almacenados**
- Permite almacenar mayor información, pero se gestiona de forma más lenta que la RAM, los tiempos de lectura y escritura son más lentos.
- Para poder almacenar información que parece que se va a gestionar rápido, pero a medida del tiempo se queda en memoria, se puede mandar al disco duro y liberar la memoria.

## Buffers

Un buffer es un espacio de memoria (en la memoria ram), en el que se almacenan datos de manera temporal.

Es la forma más cruda en la que se pueden almacenar los datos. (Se guardan en bytes y no se especifica el tipo de dato).

> En la consola, los datos se muestran en formato hexadecimal.

### Como usar los Buffers

1. Para crear un Buffer vacío solo reservando el espacio en memoria usamos `Buffer.alloc()`, que recibe el número de bytes a reservar.
2. Para grabar información en el Buffer usamos `Buffer.from()`, que recibe la información que deseamos almacenar en él, puede ser lo que necesitemos, datos primitivos u objetos.
3. Si es un Buffer con un string, `.toString()` te devuelve la cadena que esta alamacenada en ese Buffer.
4. Podemos modificar los bytes del Buffer uno a uno, como un array, ejemplo del abecedario:
```js
let abc = Buffer.alloc(26);
for (let i = 0; i< 26; i++) {
    abc[i] = i + 97;
}
```
> Se le asigna el ASCCI

## Streams

Se refiere al paso de datos entre 2 puntos. Existen varios tipos de stream:

- **Stream de lectura**: Es donde existe un origen y el stream se encarga de traer datos y podemos gestionarlos como deseemos.
- **Stream de escritura**: Es donde tengo datos y mediante el stream mando datos a un destino concreto.
- **Stream de doble sentido (lectura y escritura)**: Cumple la función de los dos anteriores.

Los streams los usamos para trabajar con grandes cantidades de información, puede ser un video ejemplo, donde no necesitamos toda la información al tiempo si no que la vamos necesitando por partes, en otras palabras, paquetes.

### Stream de lectura

1. Lo primero es importar el módulo **fs**(File System):
```js
const fs = require('fs');
```

2. Luego de esto, se debe obtener los datos del archivo en un buffer a medida que se van recibiendo paquetes, tiene que ser a través de `createReadStream` para que se realice por paquetes.
```js
let readStream = fs.createReadStream(__dirname + '/input.txt');
```

> Este sera nuestro Stream

3. Como trabajamos en este caso con un archivo de texto podemos usar `.setEncoding()`, para trabajar más fácil con la información en nuestro buffer sin tener que recurrir a `.toString()`.
```js
readStream.setEncoding('utf-8');
```

> El formato de codificación es UTF-8

4. Utilizando los métodos del stream, se debe escuchar el evento 'data' que permite saber cuándo llega nueva información.
```js
let data = "";
readStream.on('data', (chunk) => {
        data += chunk;
    });
```
> Este **chunk** son buffers decodificados, por lo que ya aplicamos el `setEncodding`

5. Para saber cuándo se termina de recibir la información, se hace lo siguiente.
```js
readStream.on('end', () => console.log(data));
```

### Stream de escritura

Mediante la salida estándar del sistema stdout se puede generar un buffer de escritura, pero no tiene estructura por sí mismo.

Esta función, por ejemplo, realiza esta operación:
```js
function escrituraDirecta(array = ['Hola', 'Que', 'Tal \n']) {
    array.forEach(item => process.stdout.write(item + " "));
}
escrituraDirecta("Como van mundo".split(" "));
```

### Transform(Stream Duplex)

Los flujos de transformación son flujos dúplex donde la salida está relacionada de alguna manera con la entrada, estos Streams realizan las dos tareas que hacen los dos anteriores, lectura y escritura, para usarlos es necesario;

1. Importar el módulo `stream`:
```js
const stream = require('stream');
```

De este módulo nos interesa la Clase **Transform** que usaremos para traer las funciones de nuestro **Stream Duplex**, y que modificaremos en nuestra propia clase para cambiar el comportamiento de escritura según lo necesitemos.

2. Creamos nuestra Clase que hereda de **Transform**:
```js
const Transform = stream.Transform;
class UpperCase extends Transform {
    constructor() {
        super();
        Transform.call(this);
    }
    _transform = (chunk, codif, cb) => {
        let chunkUpperCase = chunk.toString().toUpperCase();
        this.push(chunkUpperCase);
        cb();
    };
}
```

> Con la propiedad `_transform` cambiamos el comportamiento de escritura, en este caso cada **Buffer** que recibe lo decodificamos a String y lo ponemos en mayúscula.

3. Para usar esta clase a nuestro Stream de lectura le pasamos el comportamiento que necesitamos para el a través de `.pipe()`, método que recibe en primer lugar una instancia de nuestra clase extendida, en este caso `UpperCase`, y luego el Buffer de salida:
```js
function streamDobleDireccion(myStream = readStream) {
    let mayus = new UpperCase();

    myStream
        .pipe(mayus)
        .pipe(process.stdout);
}
```