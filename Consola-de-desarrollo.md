Con la intención de ayudar en el desarrollo, depuración y realización de pruebas, websocketd incluye una consola de desarrollo, facilitando la interacción con los "Websocket endpoints" sin tener que escribir código Javascript.

Para habilitar la consola, agregue `--devconsole` a las opciones de la línea de comandos websocketd.

e.j.

    websocketd --port=1234 --dir=examples --devconsole

Para probar un endpoint, abra un navegador web y busque su URL, reemplazando el prefijo `ws://` por `http://`.

La consola le permite conectarse al punto final de WebSocket, enviar y recibir mensajes para poder depurar o simplemente hacer pruebas.

[[websocketd-devconsole.png]]