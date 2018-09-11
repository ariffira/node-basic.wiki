# What we will learn:

* Middleware and its use
* Create a Registration form and login-form
* handlebars js
* bodyparser module

## Middleware:
* is a function()
* take 3 parameters **request object, response object, next function**
  * request(req): a object of HTTP request argument
  * response(res): a object of HTTP response argument 
  * next: a function of Callback argument which end the req-res cycle and call next middleware when you write **next()**

> If you do not have any end of req-res cycle you must call next() to go to next middleware function or it will be hang and loading.......

have a look below:

![](https://expressjs.com/images/express-mw.png) 

