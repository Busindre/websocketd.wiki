Instalar Go
----------
Usted puede utilizar apt, homebrew, etc o instale directamente desde el código fuente. Siga las instrucciones en http://golang.org/doc/install.

Compilar Websocketd
-------------------

Asegúrese de configurar la variable `$GOPATH`, como por ejemplo: `$HOME/gocode`:

```bash
$ mkdir -p $GOPATH/src/github.com/joewalnes
$ cd $GOPATH/src/github.com/joewalnes
$ git clone https://github.com/joewalnes/websocketd
$ cd websocketd
```

Compilar:

```bash
$ make
```

Ejecutar:

```bash
$ ./websocketd
```