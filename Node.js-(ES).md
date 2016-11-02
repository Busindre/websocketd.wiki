websocketd funciona con saltos de linea. La función `String.trim()` le ayudará a trabajar con ello, pero no olvide indicar un salto de linea al final de los mensajes que se quieran enviar.

* [process.stdin](http://nodejs.org/api/process.html#process_process_stdin)
* [process.stdout](http://nodejs.org/api/process.html#process_process_stdout)

**script.js**

```js
// Start listening
process.stdin.resume()
process.stdin.setEncoding('utf8')

// Receive data from WebSocket - STDIN
process.stdin.on( 'data', function( data ) {

  // Send data to WebSocket client - STDOUT
  process.stdout.write( JSON.stringify({ text: data.trim() }) +'\n' )

})
```

```sh
websocketd nodejs script.js
```