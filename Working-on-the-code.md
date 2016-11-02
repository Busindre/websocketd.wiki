Install Go
----------

Use apt, homebrew etc or install directly from source. Follow the instructions at http://golang.org/doc/install.

Building Websocketd
-------------------

Make sure you have set your `$GOPATH` to somewhere, e.g: `$HOME/gocode`:

```bash
$ mkdir -p $GOPATH/src/github.com/joewalnes
$ cd $GOPATH/src/github.com/joewalnes
$ git clone https://github.com/joewalnes/websocketd
$ cd websocketd
```

Build:

```bash
$ make
```

Run:

```bash
$ ./websocketd
```