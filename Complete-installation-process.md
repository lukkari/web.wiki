## Contents

1. [Install](#install)
  1. [Node.js](#nodejs)
  2. [MongoDB](#mongodb)
2. [Copy project](#copy-project)
3. [Build project](#build-project)
4. [Setup environments](#setup-environments)
5. [Run application](#run-application)

## Install

### Node.js

This can be done by navigating to their official web-page. Where you can find platform specific instructions.

http://nodejs.org/

**Note:** application require Node.js to be v0.10.x

### MongoDB

Mongo Database is open-source document database. All installation instructions could be on their official web-page.

http://www.mongodb.org/



## Copy project

To copy files to your local machine you can clone GitHub repo

```
git clone https://github.com/zaynetro/lukkari.git
```

Or you can download latest release from the releases tab on GitHub: https://github.com/zaynetro/lukkari/releases

## Build project

Go to your project folder `cd lukkari`

With the installation of Node.js [NPM](//npmjs.org) (Node Packet Manager) is also installed. To make Lukkari work you need to build it first.

Run `npm install` command from the terminal. All required packages will be installed.

That's not all. To complete building you need to install **gulp** (if not installed). This can be done using npm as well.

Run `npm install -g gulp` (if you want to install gulp globally)

Using gulp you need to run these commands:

1. `gulp jade`
2. `gulp templates`
3. `gulp scripts` (for development only)
4. `gulp min-js` (for production only)
5. `gulp min-css` (for production only)

Complete list of gulp commands and descriptions could be found here: [Gulp tasks](//github.com/zaynetro/lukkari/wiki/Gulp-tasks)


## Setup environments

Application require a couple of environment variables:

* **MONGODB_URI** url to your mongodb connection
* **PORT** port on which server will be run (default is 3000)
* **NODE_ENV** specify **production**, if not in development use


## Run application

When you completed all the steps, you can safely run your app by typing:

```
node app.js
```