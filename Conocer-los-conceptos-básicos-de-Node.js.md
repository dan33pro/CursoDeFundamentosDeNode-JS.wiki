## Node: orígenes y filosofía

### ¿Qué es NodeJS?

Un entorno de ejecución de JavaScript fuera del navegador. Se crea en 2009, orientado a servidores.

### ¿Fuera del Navegador?

- **Servidores**
- **Herramientas:** Transpiladores, scraping, automatización, etc.

### Características de NodeJS

#### Concurrencia

Monohilo, con entradas y salidas asíncronas. Un proceso por cada núcleo del procesador.

#### Motor V8

Entorno de ejecución de JS creado por Google, y libre desde 2008.

- Escrito en C++
- Convierte JS en código máquina en lugar de interpretarlo en tiempo real.

#### Módulos

- Todo lo que no sea sintaxis de programación son módulos.
- Muchos módulos vienen por defecto en el paquete de Node.
- Puedes crear tus propios módulos.

## EventLoop: asíncrona por diseño

### ¿Qué es el Event Loop?

Un proceso con un bucle que gestiona, de forma asíncrona, todos los eventos de tu aplicación.

![Event Loop](https://blogger.googleusercontent.com/img/a/AVvXsEjNem7VE1pbb_91N-YNytPbVogNJF9V-E_mYHl_u6VRT1s4-wTFJEu7Kd2ZCQvqqxxOaE2IuolcgbVEMNuYib0lQFCGiNdAbAttmxG2EN75TPCA99uZEAJeSvpwbXDvZLGlWmQDHw-XLXCnyUvnH3ix2_H_LFwOlzgAndFxo6HVPX2to4HuwLD4WFM5 "Event Loop")

La forma en que entran los procesos al Event Loop

![Event Queue y Event Loop](https://blogger.googleusercontent.com/img/a/AVvXsEjjeiGFw1rNuhwutdie4hBdcsJYj8RJJfBQEQ5l4_KT5d3HSDkQovcOwMSREihtjcBJuFS3F88i8oGCIF_PDu0SxtyH4eIirbMPceor7xVP_w92dLRo_r2eeEVKw6TULiWyT-oDbaAE2w-yTKVG8CIRAwqDVwNPdQnKS07oQ5OGinb6qXXuyGQHVAVU)

Entonces el Event Loop va a ir tomando procesos y los ira resolviendo, pero si alguno de estos procesos es largo y tarda en resolverse, entonces el Event Loop lo pasa al Thread Pool, para no bloquear el hilo principal.

![Thread Pool](https://blogger.googleusercontent.com/img/a/AVvXsEiYbbobpyKKb5VxMjE6m-DrnYsE3lU8yyLTi7Zo2bi8Z70dRa0MC0Xvbl5WUctQ9VXYUFTM_OyVs1iGeQNRU-GqdqfATMPVkZuLGhmoU-9EewH9ScpQgA1hRodZcBS1RNB5o2aOwEKpUtdO5IQ7owO32N0BBk4J0jYsMkvkcROYQ8hp9ok4Z8UWC2z5)

#### Thread Pool

Cada vez que el **Event Loop** pasa un proceso al **Thread Pool** este crea un nuevo hilo para que se pueda resolver ese proceso y que tarde lo que tenga que tardarse.

![Thread Pool y Treads](https://blogger.googleusercontent.com/img/a/AVvXsEgDckPUcZefPnzt2VM4pkhi8iuorOpH92JcZH9eLsP5sHHdmVC25Ql_xCRfn0z_UPZL6uNSSo8zdbqrF9EFzX7Cwn1T3K7pjgrsy-fUXhcHTE4jPPHunJHchk3UtXS9LmJaxrvebCM495Cljh38pkmn-h3a2MG_s744Na__V5RgTG0mueBmQ-Uh6ZvH)

> Una vez el proceso se termina el **Thread Pool** dispara un evento y el proceso regresa al **Enevt Loop** que lo devuelve al **Envet Queue** para solucionar el evento que estará necesitando el resultado de este proceso.

Este es el ciclo del manejo de los procesos.

## Monohilo: implicaciones en diseño y seguridad

Trabajar con monohilo tiene riesgos, uno de estos es que pueden generarse errores en tiempo de ejecución en nuestro hilo principal, y esto provoca que toda nuestra app se rompa deje de ejecutarse.

Por esto es importante tener un buen manejo de los errores, y estar siempre muy pendiente descuidar nuestro hilo principal.

### Forzando un error

En las siguientes líneas de código veremos esto al detalle:

```javascript
console.log('Primera instrucción');

let i = 0;
setInterval(() => {
    console.log(i);
    i++;

    if ( i === 5 ) {
        console.log('Forzamos error');
        var a = 3 + z;
    }
}, 1000);

console.log('Tercera instrucción');
```

Se ejecuta nuestra primera instrucción síncrona, la seguda se manda al **Thread Pool** como un proceso asíncrono que se ira corriendo cada segundo, y se ejecuta nuestra tercera instrucción síncrona.

Esto dará como resultado que se termine 1 y 3 instrucción, pero la segunda se ira repitiendo una y otra vez, sin embargo en algun punto de ese proceso pueden haber líneas que generen error, y si no se les da un buen manejo van a romper nuestro hilo principal.

Esto pasa porque en momento de compilación no se identifica estos problemas sino que lo hace en ejecución, como podemos ver en el código donde `z` no está definido.

## Variables de entorno

Cuando tenemos información protegida, que esta por fuera de nuestro código trabajamos con variables de entorno.

Así que lo que hacemos es inyectar información externa a nuestro proceso:

```javascript
let nombre = process.env.NOMBRE || 'NN';
let web = process.env.WEB || 'no tengo web';

console.log("Hola " + nombre);
console.log('Mi web es: ' + web);
```

Si corremos desde consola este archivo con `node nameFile.js` veremos esto:

```
Hola NN
Mi web es: no tengo web
```

Pero si lo corremos así `NOMBRE=Daniel WEB=DagoGres.com node nameFile.js` veremos esto:

```
Hola Daniel
Mi web es: DagoGres.com
```

## Herramientas para ser más felices: Nodemon y PM2

### Nodemon
Nodemon es una herramienta que nos permite ejecutar nuestros archivos de forma automatica tan pronto detecta cambios.

Para trabajar con el solo hay que instalar un dependecia:

```npm
sudo npm install -g nodemon
```

Ahora podemos correr nuestro código con esta herramienta en lugar de `node fileName.js` `nodemon fileName.js` esto para nuestro entorno de desarrollo.

### PM2

Es una herramienta mucho más robusta que Nodemon, pero esta orientada a producción, te permite una gran varaiedad de cosas entre estas levantar todo si llegase ha ocurrir un error, es una herramienta muy completa, toda la información en [PM2](https://pm2.keymetrics.io/)