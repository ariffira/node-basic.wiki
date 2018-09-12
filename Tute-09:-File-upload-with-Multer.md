# Multer:
* a middleware
* multipart/form data

install : `npm i --save multer`

add in app.js file

```
const multer = require('multer');
const upload = multer({
    dest: 'upload/',
});
```

add this routes

```
// file upload
app.post('/upload', upload.single('my-pic'), (req, res) => {
    res.redirect('/profile');
});

// profile route
app.get('/profile', (req, res)=> {
    res.render('profile')
});
```

then in html form do this

```
<form action="/upload" enctype="multipart/form-data" method="post">
    <input type="file" name="my-pic">
    <input type="submit" value="Add My Pic">
</form>
```
