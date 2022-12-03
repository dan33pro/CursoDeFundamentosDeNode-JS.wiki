## Scraping

Web scraping es una técnica utilizada mediante programas de software para extraer información de sitios web. Usualmente, estos programas simulan la navegación de un humano en la World Wide Web ya sea utilizando el protocolo HTTP manualmente, o incrustando un navegador en una aplicación.

### Como usar en Node

1. Para esto primero iniciamos con `npm`.
```npm
npm i -y
```

2. Luego agregamos la dependencia de `puppeteer`.
```npm
npm i puppeteer
```

3. Ya con esto en el archivo de JavaScript donde necesitemos hacer **Scrapping** importamos la dependencia.
```js
const puppeteer = require('puppeteer');
```

### Métodos de puppeteer

1. `puppeteer.launch()`: Este retorna una promesa con respuesta `puppeteer.Browser`, básicamente nos abre un navegador, si le pasamos como parámetro el siguiente objeto la ventana será visible `{ headless: false }`, la usamos así:
```js
const browser = await puppeteer.launch({ headless: false });
```

2. `newPage()`: Este método también retorna una promesa con respuesta `puppeteer.Page`, crea una nueva pestaña, la usamos junto con nuestro navegador:
```js
const page = await browser.newPage();
```

3. `goto()`: Este también retorna una promesa con respuesta `puppeteer.HTTPResponse | null`, y redirige una pestaña a un sitio, recibe por parámetro una url, y se usa junto a una page:
```js
await page.goto('https://es.wikipedia.org/wiki/Node.js');
```

4. `evaluate()`: La promesa nos devuelve un String, en esencia nos permite ejecutar scripts dentro de la consola del navegador, por lo que con el podemos obtener la información que necesitemos del sitio:
 ```js
var titulo1 = await page.evaluate(() => {
    const h1 = document.querySelector('h1');
    console.log(h1.innerHTML);

    return h1.innerHTML;
});
```

5. `close()`: Este método cierra la ventana del navegador:
```js
browser.close();
```

### WSL

> Tener esto en cuenta si tienes un error como: `error  while loading shared libraries: libatk-1.0.so.0: cannot open shared object file: No such file or directory`

Para trabajar con WSL puede llegar a ser necesario instalar unas dependencias en tu distribución de Ubuntu, para esto puedes correr:
```apt
sudo apt-get install -y libgbm-dev
```

Si con esto no basta
```apt
sudo apt-get install -yq --no-install-recommends libasound2 libatk1.0-0 libc6 libcairo2 libcups2 libdbus-1-3 libexpat1 libfontconfig1 libgcc1 libgconf-2-4 libgdk-pixbuf2.0-0 libglib2.0-0 libgtk-3-0 libnspr4 libpango-1.0-0 libpangocairo-1.0-0 libstdc++6 libx11-6 libx11-xcb1 libxcb1 libxcursor1 libxdamage1 libxext6 libxfixes3 libxi6 libxrandr2 libxrender1 libxss1 libxtst6 libnss3
```

Actualmente ya podemos lanzar ventanas en WSL, por lo que ya no es necesario las flag que desactivan la gpu ni otras soluciones engorrosas que se usaban antes.

### Immediately invoked function expression

Las funciones auto ejecutables son funciones que se tratan como expresión para ejecutarse:
```js
(() => {
   console.log('Hola');
})();
```

> Para tratarla como expresión la encerramos en paréntesis, y ahora abrimos y cerramos paréntesis como si se tratara de una función.

Este tipo de función puede resultar util para hacer **Scrapping** con Node, ya que podemos hacerla asíncrona con `async` la arrow function, y como los métodos que explicamos anteriormente retornan promesas resulta fácil esperar sus respuestas.

## Automatización de procesos

### Que es gulp.js? 

Es una herramienta de construcción en JavaScript construida sobre flujos de nodos. Estos flujos facilitan la conexión de operaciones de archivos a través de canalizaciones. Gulp lee el sistema de archivos y canaliza los datos disponibles de un complemento de un solo propósito a otro a través del .pipe()operador, haciendo una tarea a la vez. Los archivos originales no se ven afectados hasta que se procesan todos los complementos. Se puede configurar para modificar los archivos originales o para crear nuevos. Esto otorga la capacidad de realizar tareas complejas mediante la vinculación de sus numerosos complementos. Los usuarios también pueden escribir sus propios complementos para definir sus propias tareas.

### Uso básico

1. En donde tenemos el proyecto corremos `npm init -y` si es necesario, sino omitir.
2. Agregamos las siguientes dependencias.

```npm
npm i gulp gulp-server-livereload
```

3. Creamos nuestro archivo de gestión de tareas `gulpfile.js`, en nuestro caso vamos a agregar dentro de el:

```js
const gulp = require('gulp');
const server = require('gulp-server-livereload');

gulp.task('build', (cb) => {
    console.log('Contruyendo el sitio');
    setTimeout(cb, 1000);
});

gulp.task('serve', (cb) => {
    gulp.src('www')
        .pipe(server({
            livereload: true,
            open: true,
        }));
});

gulp.task('default', gulp.series('build', 'serve'));
```

> Dos tareas individuales y una por defecto que hace las dos juntas.

4. Agregamos los scripts necesarios en nuestro `package.json`:
```json
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "gulp build",
    "serve": "gulp serve",
    "start": "gulp"
  }
```

5. Creamos una carpeta `www` a nivel de la raíz con un `index.html` dentro, con esto ya podemos lanzar nuestra construcción hipotética del sitio, y lanzamos un servidor local para visualizar.

> livereload: true || No es compatible con WSL actualmente.

## Electron

Es un framework de código abierto creado por Cheng Zhao, y ahora desarrollado por GitHub. Permite el desarrollo de aplicaciones gráficas de escritorio usando componentes del lado del cliente y del servidor originalmente desarrolladas para aplicaciones web: Node.js del lado del servidor y Chromium como interfaz.

### Como usar

1. En nuestro proyecto corremos `npm init -y` de ser necesario.
2. Agregamos la dependencia de electron con:
```npm
npm i electron
```
3. Creamos un sitio web, para este ejemplo nuestro `index.html` tendrá:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test Electron</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            width: 100vw;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .welcome {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 600px;
            height: 300px;
            border-radius: 6px;
            border: 1px solid orange;
            box-shadow: 6px 6xp 6px black;
        }
    </style>
</head>
<body>
    <div class="welcome">
        <h1>Soy una aplicación de escritorio</h1>
    </div>
</body>
</html>
```
4. Creamos nuestro `index.js` con la siguiente importación:
```js
const { app, BrowserWindow } = require('electron');
```

5. Agregamos nuestra función de construcción de la ventana:
```js
let mainWindow;

function createWindow() {
    mainWindow = new BrowserWindow({
        width:800,
        height:600,
    });

    mainWindow.loadFile('index.html');
}
```
6. Para saber cuándo la podemos ejecutar, tendremos que escuchar el siguiente evento:
```js
app.on('ready', createWindow);
```
7. Agregamos el srcipt a nuestro `package.json`:
```json
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "electron ."
  }
```
> El `.` es la ruta tener en cuenta dependiendo del proyecto