# **Views**

Views are the files that we will see in front of web page. Its html contents or interface.

Lets use html file inside your app.get('/') routes like this:

```
app.get('/', (req, res) => {
    res.sendFile(__dirname + '/views/index.html');
}); 
```

**Here __dirname is the current directory where your file exists. Then create views folder and keep all your html file there.**

Try this html to check other routes of your app.js

```
  <h1> Welcome to my Home page </h1>
  <a href="#">HomePage</a>
  <a href="/contact">Contact</a>
  <a href="/gallery">Gallery</a>
  <a href="/myRoutes/dashboard">Dashboard</a>
```

> Now design all this html pages and make a nice looks site. You learned express routes and views now. ;) 

**To use CSS and other static assets do this:**

# Static Resources use in Express:

If you want to use static resources like image, css , js files and other library files you want to keep with your code then **`express.static`** is the best option.

Just one line of code in your web server code. In here we will add this one line in app.js file as:

`app.use(express.static(__dirname + '/public'));` //all css and assets will be in public folder

> Create a public folder please like node-basic/public

And now you can add css like this:

`<link rel="stylesheet" type="text/css" href="/main.css">` //it must be inside public folder


