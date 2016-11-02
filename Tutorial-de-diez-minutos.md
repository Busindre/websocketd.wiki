Esta es una guía rápida para empezar con `websocketd`. Al final de ella usted habrá aprendido:
* Arrancar un servidor websocketd.
* Crear un script ("WebSocket endpoint") para el servidor que cuente hasta 10.
* Crear una página web que muestre dicha cuenta.

> Impaciente? lea el [tutorial en 10 minutos](Tutorial-en-10-minutos)!.

Este tutorial asume que usted está familiarizado de forma básica con HTML, JavaScript y el concepto de [WebSockets](http://www.html5rocks.com/en/tutorials/websockets/basics/).

Recuerde, `websocketd` permite crear programas en diferentes lenguajes de programación cuya entrada salida puede ser manejada desde entornos web. En este tutorial se utilizarán scripts en Bash para hacerlo más simple.

Antes de empezar esté seguro que ha [Descargado e instalado](Descargar-e-instalar) `websocketd`.

Empecemos!

## Entendiendo los conceptos básicos.

lo que se denomina como "WebSocket endpoint", es un programa que se expone a través de una URL de WebSocket (por ejemplo, `ws://someserver/my-program`). Cada vez que un navegador se conecta a esa URL, el servidor websocketd iniciará una nueva instancia. Cuando el navegador se desconecte, la instancia se detendrá.

Si hay 10 exploradores conectados al servidor, habrá 10 instancias independientes del programa en ejecución. `Websocketd` se encarga de escuchar las conexiones de WebSocket y de iniciar / detener los procesos del programa.

Si el proceso necesita enviar un mensaje al navegador, simplemente debe imprimir el contenido del mensaje a STDOUT, cada mensaje debe empezar en una linea nueva.

Como era de esperar, si el navegador envía un mensaje WebSocket, `websocketd` lo recibirá y lo redirecionará al STDIN del proceso. Como en el envío, se debe especificar cada mensaje en una linea nueva.

## Simple WebSocket endpoint.

Este simple script en Bash cuenta en segundos del 1 al 10 y finaliza.

__count.sh__:

```bash
#!/bin/bash
for COUNT in $(seq 1 10); do
  echo $COUNT
  sleep 1
done
```

> No te gusta la Bash? El directorio de [ejemplos](https://github.com/joewalnes/websocketd/tree/master/examples) contiene el mismo programa en [Python](https://raw.github.com/joewalnes/websocketd/master/examples/python/count.py), [Ruby](https://raw.github.com/joewalnes/websocketd/master/examples/ruby/count.rb), [Perl](https://raw.github.com/joewalnes/websocketd/master/examples/perl/count.pl) and [PHP](https://raw.github.com/joewalnes/websocketd/master/examples/php/count.php). Si usted utiliza Windows, también se puede utilizar [JScript](https://raw.github.com/joewalnes/websocketd/master/examples/windows-jscript/count.js) y
[VBScript](https://raw.github.com/joewalnes/websocketd/master/examples/windows-vbscript/count.vbs).

Antes de integrar el script dentro del servidor WebSocket, pruebe el script desde la linea de comandos. Lo bonito de `websocketd` es que el script en el servidor funciona igual de bien que desde la linea de comandos sin necesidad de realizar ninguna adaptación.

```bash
$ chmod +x count.sh
$ ./count.sh
1
2
3
4
5
6
7
8
9
10
```

## Arrancando el servidor WebSocket.

Ahora ya tiene su programa, es el momento de arrancar el servidor `websocketd`:

```bash
$ websocketd --port=8080 --staticdir=. ./count.sh
```

Los parámetros utilizados fueron:

    --port=8080    Puerto donde se atienden peticiones.
    --staticdir=.  Permite servir count.html como contenido estático.
    ./count.sh     Programa con el que establecer la comunicación.

Ahora tenemos generado el denominado "WebSocket end point", disponible desde la URL `ws://localhost:8080/`.

## Probar con la consola de desarrollador

The `--devconsole` flag enables a console built into `websocketd` to manually interact with the WebSocket endpoints.

Point your browser to `http://localhost:8080/`, and you'll see the console. Press the checkbox to connect.

Note you cannot use --devconsole and --staticdir at the same time. The dev console is meant to provide a temporary user interface until you've built your real one.

[[console-count.png]]

## Building a web-page that connects to the WebSocket

Finally, let's create a web-page that to test it.

In JavaScript, you can connect to a WebSocket like this:

```javascript
var ws = new WebSocket('ws://localhost:8080/');
ws.onopen    = function() { ... do something on connect ... };
ws.onclose   = function() { ... do something on disconnect ... };
ws.onmessage = function(event) { ... do something with event.data ... };
```

Here is an example that ties it all together:
*   Open a WebSocket connection
*   Display the current count from the server
*   Indicate connection status by changing the background color

__count.html__:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>websocketd count example</title>
    <style>
      #count {
        font: bold 150px arial;
        margin: auto;
        padding: 10px;
        text-align: center;
      }
    </style>
  </head>
  <body>
    
    <div id="count"></div>
    
    <script>
      var ws = new WebSocket('ws://localhost:8080/');
      ws.onopen = function() {
        document.body.style.backgroundColor = '#cfc';
      };
      ws.onclose = function() {
        document.body.style.backgroundColor = null;
      };
      ws.onmessage = function(event) {
        document.getElementById('count').textContent = event.data;
      };
    </script>
    
  </body>
</html>
```

Save this to the folder where have the count.sh script and where you will be running the websocketd command (which will also server up the static html file over http).

Open this page:

    http://localhost:8080/count.html

It may not work if you open it directly from disk using a `file://` URL because of a null origin (WebSockets cross site security policy). (NOTE the URL in the image is wrong:)

[[example-count.png]]

For an example showing two way communication using c++, take a look at: [[CPP Input Output Example]]