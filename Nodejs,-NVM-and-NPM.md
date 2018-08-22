**Node Js:**
* allow JavaScript on Server (JS runtime on Chrome)
* Non-blocking and faster
* free to use and extension ".js"

**NVM(Node Version Manager):**

Why needed?
* allow switch between different versions of Node and define default one and keep track of node
* possible to check that your app can work with other nodejs version. you can test, fix bug this way. You can check other developers work and try to fix errors
* save time for developers
* easy to work with many clients

**NPM(Node Package Manager):**

Important links:
* [NVM ](https://github.com/creationix/nvm)
* [NVM for windows](https://github.com/coreybutler/nvm-windows)
* [NodeJS](https://nodejs.org/en/)
* [some source to read](https://www.keycdn.com/blog/node-version-manager/)

**Outline of the tute:**
* Modules

**Modules**

Some packed code/functions of JS. You can say reusable Js library. You can include them in your code and use them. If you know react or Java then its like import/export components.

To use module : `require(); //a function includes module for you`

Lets create a helloModule.js file and play with build in module 'http' and then create your own module and test it:

```
// include a build in variable
var httpModule = require('http');
var portNumber = 3000;

// create a server with httpModule
httpModule.createServer(function (request, response) {
    response.writeHead(200, {'Content-Type': 'text/html'});
    response.end('Hello Node JS. How are You?');
    console.log('My First Node js file running on port:' + portNumber);
}).listen(portNumber);
```