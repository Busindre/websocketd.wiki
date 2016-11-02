¿Qué tal escala websocketd en cuanto a número de conexiones simultáneas?
--------------------------------------------------------------------------
No soy el desarrollador, pero usted estaría limitado por la RAM del servidor. Cada conexión abierta forzaría un proceso. Por lo tanto, si está escribiendo su servidor en, por ejemplo C, esto podría ser bastante pequeño. Si está usando Perl (como yo), o PHP, este podría ser de 5MB a 10MB.

¿Cuánta latencia introduce websocketd?
-------------------------------------------
La latencia debe ser absolutamente mínima, una vez que se establece la conexión. La conexión inicial puede tardar algunos milisegundos, porque websocketd tendrá que hacer un fork del proceso e iniciar su proceso de servidor.

¿Cómo puedo enviar mensajes de varias líneas?
-------------------------------------------
Puede utilizar códigos de escape. Puesto que lo más probable es que envíe desde Javascript, puede envolver su salida con `JSON.stringify("first line\nsecond line")` or `escape("first line\nsecond line")`.  In your application code, you'll need to `JSON.parse(msg)` or `unescape(msg)` respectively upon receiving a message.

How are my programs killed after a disconnect?
-------------------------------------------
I've tried catching HUP, TERM and INT, and none of them seem to be sent to my program when I disconnect teh websocket. But I have to do some clean-up before exiting, so what can I do?
- The answer was simpler than I thought: websocketd simply closes STDIN, so the while (<STDIN>) loop ends, and the program simply exits.

What happens when the browser has network issues, and a 'dirty' disconnect happens
-------------------------------------------
I connected to the websocket, and put my phone in airplane mode. The browser detects this immediately and shows an unclean disconnect, but my server program just lingers on. Implementing some last-time-I-received-data scheme would be trivial, but I am wondering if there's some inactivity timeout built-in?
- and the instant I submitted this last paragraph, I actually did get a timeout. After 17 minutes.