Welcome to the jstogether wiki!

# Project setup

## OSX

### Install Homebrew

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Install mongodb

```
brew install mongodb
```

### Clone the repository

```
git@github.com:jstogether/jstogether.git
```

### Start mongodb server using the project database

```
mongod --dbpath db
```

### Install the rest of dependencies

```
npm install
```

### Build project and start a server

```
gulp
```

### Open the application in a browser

```
open http://127.0.0.1:1025
```

### Troubleshooting

#### Mongo server have to be running before of the application
```
Environment Variable NODE_ENV not set - using default config
Listening!  127.0.0.1:1025

/Users/one/dev/jstogether/jstogether/node_modules/mongoose/node_modules/mongodb/lib/server.js:228
        process.nextTick(function() { throw err; })
                                            ^
Error: connect ECONNREFUSED
    at exports._errnoException (util.js:746:11)
    at TCPConnectWrap.afterConnect [as oncomplete] (net.js:1010:19)
```