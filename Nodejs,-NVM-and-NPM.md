**Node Js:**
* allow JavaScript on Server (JS runtime on Chrome)
* Non-blocking and faster
* free to use and extension ".js"
* Event-driven

**NVM(Node Version Manager):**

Why needed?
* allow switch between different versions of Node and define default one and keep track of node
* possible to check that your app can work with other nodejs version. you can test, fix bug this way. You can check other developers work and try to fix errors
* save time for developers
* easy to work with many clients

**NPM(Node Package Manager):**
* package manager or modules set of JS library
* easy to download and save `npm install --save packageName`
* save all npm package in **node_modules**

Important links:
* [NVM ](https://github.com/creationix/nvm)
* [NVM for windows](https://github.com/coreybutler/nvm-windows)
* [NodeJS](https://nodejs.org/en/)
* [some source to read](https://www.keycdn.com/blog/node-version-manager/)

**Outline of the tute:**
* Modules
* 

**Modules**

Some packed code/functions of JS. You can say reusable Js library. You can include them in your code and use them. If you know react or Java then its like import/export components.

To use module : `require(); //a function includes module for you`

Lets create a helloModule.js file and play with build in module 'http' and then create your own module and test it:

```
// include a build in module
var httpModule = require('http');
var portNumber = 3000;

// create a server with httpModule
httpModule.createServer(function (request, response) {
    response.writeHead(200, {'Content-Type': 'text/html'});
    response.end('Hello Node JS. How are You?');
    console.log('My First Node js file running on port:' + portNumber);
}).listen(portNumber);
```

From above code you may have some questions on mind. 
* how do I know about Http module or where to find other modules?
* createServer(), writeHead(), listen() where and how to know about them?

Answer is very simple go to nodejs Api page [Nodejs API resources](https://nodejs.org/api/http.html#http_http) or search in your browser how and what you could do. Most of the time other people tried or did something that will help you. Please read others problem and always compare with yours. Do something, test it and do it much cleaner way so other can read it.

Read more: [http anatomy](https://nodejs.org/en/docs/guides/anatomy-of-an-http-transaction/)

So, lets explain little-bit the above code. I want to create a Server so my nodejs code could run. I choose HTTP server. First I need to include it using **require()** and then **save it by httpModule name**. You can give any name you like. then use this to create server. I need a port from where I can listen. 

` httpModule.createServer() method turns your computer into an HTTP server`

```
// createServer creates a server for you
const server = httpModule.createServer((request, response) => {
  // header, body will be here
});
```
**Check the myModule/index.js code now. And create more module yourself like me**









