# Static Resources use in Express:

If you want to use static resources like image, css , js files and other library files you want to keep with your code then **`express.static`** is the best option.

Just one line of code in your web server code. In here we will add this one line in app.js file as:

`app.use(express.static(__dirname + '/public'));` //all css and assets will be in public folder

> Create a public folder please like node-basic/public


