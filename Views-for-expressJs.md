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
