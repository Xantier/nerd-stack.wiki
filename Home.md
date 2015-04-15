# NERD stack #

The NERD stack provides you with an application skeleton with [Node.js](https://nodejs.org/), [Express](http://expressjs.com/), [React](https://facebook.github.io/react/) and database connectivity. It provides user with an opportunity to start quickly developing both large and small scale [isomorphic javascript](http://nerds.airbnb.com/isomorphic-javascript-future-web-apps/) web applications using [Flux](https://facebook.github.io/flux/) architecture. The skeleton has in place implementations for:

- A server backend using Node.js and Express
- View layer rendered by Facebook's React framework 
- Establish database connectivity and perform standard CRUD operations
- Isomorphic application architecture sharing resources on server and client
- Unidirectional data flow using Flux architecture
- Gulp build tasks to run the server with automatic restarts and livereload
- Frontend resource bundling and sourcemaps
- Sourcecode linting to ensure code quality
- Test runner and test coverage reporting with Mocha and Istanbul

The purpose of this application skeleton is to empower developers to be able to start developing their Node.js + React easily but still maintaining enough wiggle room to not get constrained into heavy frameworks.

This repository contains all source code for the actual implementation of the skeleton. To start using this, please refer to the installer which let's you choose few options, including your database implementation. 

* [Installation](https://github.com/Xantier/nerd-stack/wiki/Installation)
* [Running](https://github.com/Xantier/nerd-stack/wiki/Running)

##Architecture##

* [Application control flow](https://github.com/Xantier/nerd-stack/wiki/Control-flow)
* [Data Loading](https://github.com/Xantier/nerd-stack/wiki/Isomorphic-data-loading)