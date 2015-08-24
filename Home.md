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
