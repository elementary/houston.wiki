Houston is a very big project. As such, it is very important to know how all the moving parts work. This section of the wiki contains everything from code style, variable spec, and unit test documentation.

Firstly, you should be familiar with [es6 javascript](https://github.com/lukehoban/es6features) as everything here is programmed using it.

### Directory layout

Currently houston is split into 3 different segments or processes. Each one can be ran independently, but is made to work as a team. a [Socket.io](http://socket.io/) wrapper (called atc) is used for communication between all of these processes.

#### Flightcheck

The first process you will see is called Flightcheck. This processes runs after you click the build button, but before the project is actually built. It determines if your code has any problems, and what to file as an issue in GitHub.

#### Houston

Houston is the brains of the operation. It runs the web server, handles all communication between each of the processes, and is the only one that connects to a database.

#### Strongback

Strongback is the builder. It will create a new docker container, clone the project, and built it to a usable deb package to be pushed to the repository.

### Code style

Some rule of thumbs for coding:

* Never use `var`. Use `const` if it is only declared once, or `let`.
* Use arrows when you can.
* Compress code to a single line when it makes sense.
* Use template strings
* Comment what is hard or confusing to understand
* If it's a function, it should return a promise

All code in is linted with [aStandard](https://github.com/btkostner/astandard), a esnext dedicated spin of [standard](https://github.com/feross/standard). This checks for consistent spacing and variable declaration among other things. It can be ran using `npm run lint` at any time. It is also included in our unit tests.

#### Comments

Comments should be sweet and simple. Don't be obvious with them.

All Javascript files in this repo include a comment header giving the path, a short description of what the file does, and any exports the file has, if any.

```javascript
/**
 * houston/controller/hook/aptly.js
 * Handles all nginx inputs for aptly download numbers
 *
 * @exports {Object} - Koa router
 */
```

Most functions also include a JSdoc style comment.

```javascript
/**
 * Mistake
 * Extension of Error class including http error code
 *
 * @param {Boolean} - Expose error message to end client
 * @param {Error} - Error to use as base
 * @param {Number} - Http error code
 * @param {String} - Error message
 */
```

Most routes include a similar comment with the route, and any parameters the route requires.

```javascript
/**
 * GET /hook/aptly/:key/download
 * Updates release download count from nginx request
 *
 * @param {String} file - file path on repository server
 * @param {String} status - status of the file download
 * @param {String} ip - ip of client downloading the file
 */
```

### Unit tests

Unit tests are an important feature to make sure houston is usable by everyone. They will be automatically ran on every PR and push. It is expected that every javascript file in this repo to have a corresponding testing file.

- You will need an empty database to successfully run these tests.
- All configuration for the tests can be found in the `tests/mocks/config.js` file.

### Houston

#### Controllers

Our web server uses [koa](http://koajs.com/) on the backend, so for any information not found here please look at the [koa documentation](http://koajs.com/).

If there is an error in the controller, it should be thrown with `throw new ctx.Mistake(500, 'mistakes were made')`. This will ensure that the appropriate response code is set, and who a message if applicable. For more information on how this class works see the [mistake class](https://github.com/elementary/houston/blob/master/src/lib/mistake.js).

If the page is a machine facing page like an api or hook, it should abide by [JSON Api](http://jsonapi.org/) spec. This provides a consistent, easy to use interface for other developers.