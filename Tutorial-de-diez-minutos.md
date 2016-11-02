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

## Probar con la consola de desarrollador.

La opción `--devconsole` habilita la consola de `websocketd` que permite interactuar manualmente con los WebSocket endpoints.

Visite la URL `http://localhost:8080/` para poder ver la terminal. Debe presionar el "checkbox" para conectar.

Tenga en cuenta que no se puede utilizar --devconsole y --staticdir de manera simultanea. la consola de desarrollador está destinada a proporcionar una interfaz de usuario temporal hasta que haya construido la definitiva.

[[console-count.png]]

## Crear una página que conecte con el servidor WebSocket.

Para probar el el endpoint se usará el siguiente código Javascript para conectar con websocketd.

```javascript
var ws = new WebSocket('ws://localhost:8080/');
ws.onopen    = function() { ... do something on connect ... };
ws.onclose   = function() { ... do something on disconnect ... };
ws.onmessage = function(event) { ... do something with event.data ... };
```

Aquí hay un ejemplo con todos los pasos anteriores juntos:
* Abrir una conexión WebSocket.
* Muestra el recuento actual desde el servidor.
* Indica el estado de la conexión cambiando el color de fondo.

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

Guarde esto en la carpeta donde tiene el script count.sh y donde se ejecutará el comando websocketd (que también servirá el archivo html estático.

Visite esta URL:

    http://localhost:8080/count.html

Es posible que no funcione si se abre directamente desde el disco utilizando una URL `file://` debido al origen nulo (política de seguridad de sitios cruzados de WebSockets). (La URL en la imagen es incorrecta :)

[[example-count.png]]

Para un ejemplo mostrando dos vías de comunicación usando c++, eche un vistazo a: [[CPP Input Output Example]]