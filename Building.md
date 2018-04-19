## Prerequisites
### SQLite3
The tracer API uses a sqlite3 database. Make sure these dependencies are installed
before running the program. For Windows, follow the instructions <a href="https://sqlite.org/download.html">here</a>.
For Linux and Mac, respectively, use the below commands:
```bash
# Linux
$ sudo apt-get install sqlite3 libsqlite3-dev
```

```bash
# Mac
$ brew install sqlite3
```

### Golang
The tracer API and proxy are written in Golang. Make sure Golang is installed
and the `$GOPATH` environment variable is properly <a href="https://golang.org/doc/install">set up.</a>
Also, make sure `$GOPATH/bin` is in your path so we can run some commands from the 
command line.

*Mac Users:* Due to a <a href="https://github.com/golang/go/issues/19734">bug</a> with CGo, make sure 
you have at least version 1.8.1 of Golang installed.

### NPM

You need to have NPM installed in order to build the React web UI. 
For Windows, follow the instructions <a href="https://nodejs.org/en/">here</a>.

~~~bash
# Linux
$ sudo apt-get install nodejs npm
~~~

~~~bash
# Mac
$ brew install node
~~~

## Building
### Download source
```bash
# Make these directories wherever your Golang sources live on your system.
$ mkdir -p $GOPATH/{src,bin}
# Download the source files into that directory.
$ git clone git@github.com:nccgroup/tracy.git $GOPATH/src/
```
### Build it
```
$ cd $GOPATH/src/tracy

# Test
$ make test

# Install the dependencies
$ make build-deps 
$ dep ensure -v 

# Build the assets
$ make view 

# Install
$ go install .
```