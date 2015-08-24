Welcome to the jstogether wiki!

# Setup

## OSX

### Install Homebrew

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Install mongodb

```
brew install mongodb
```

## Ubuntu

### Install system requirements

```
sudo apt-get update
sudo apt-get install -y build-essential ca-certificates git mongodb nodejs npm
sudo ln -s /usr/bin/nodejs /usr/bin/node
```

## Common

### Clone the repository

```
git clone --depth 1 git@github.com:jstogether/jstogether.git
```

### Start database server

```
mongod --dbpath db &
```

### Install project dependencies

```
npm install
```

### Build and run application

```
gulp
```

### Open the application in a browser

```
open http://127.0.0.1:1025
```

# Troubleshooting

## Mongo server have to be running before of the application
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