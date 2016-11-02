The websocketd works with line-breaks. `String.trim()` will fix that for you, but don't forget to end with a line-break when sending data.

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