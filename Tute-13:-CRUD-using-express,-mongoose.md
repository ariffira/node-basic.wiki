# We will use CRUD concepts in our express js app using mongoDB

**Requirements: **
* Understand mongoose basic
* Model, Schema, collection, document etc.
* JS object, how to create new object for the model and how to create new mongoose collection

**Basic Skeleton of the apps using express generator**  [Generator link](https://expressjs.com/en/starter/generator.html)

`npm install express-generator -g` //globally install express generator for you

**Step 01: create your app using handlebarjs view engine**

`express --view=hbs crudMEN`

then `npm install` and gitignore file add

**Step 02: Update package.json**

```
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "server": "nodemon app.js"
  },
........
  "devDependencies": {
    "nodemon": "*"
  }
```

then `npm install`

add this line to your app.js  `app.listen(5000);`

Now browse `http://localhost:5000/`

**Step 03: Open routes/index.js file and route as below:**

`res.render('index', { title: 'Home Page' });`

add below code in index.hbs file

```
<h1>{{title}}</h1>
<p>My CRUD MEN APP</p>
<form>
    Give User Name: <input type="text" name="username">
    <button type="submit">Add User</button>
</form>

<p id="userList"></p>
```

We will first add user by this input and see the from terminal and later we will see it using ajax call.

Now connect mongoDB like below to app.js 

`npm install mongoose`

```
// add mongoose package
const mongoose = require('mongoose');
// connect mongoose using localhost
mongoose.connect('mongodb://localhost/crudmen');
```

**C- Create and save data to DB**

add route in index.js

```
// add userName
router.post('/addUser', (req, res)=> {
  res.send('success');
});
```

change index.hbs form action and method.

add body-parser to app.js

```
// body parser for form
const bodyParser = require("body-parser");
// using body parser middleware
app.use(bodyParser.urlencoded({ extended: true }));
```

update the addUser route:

```
    // create a new user object as like your user schema
    let newUser = new User({
        username: req.body.username,
        createdAt: Date.now()
    });
    // create new user and save data to DB
    newUser.save(err => {
        if(err) throw err;
        console.log('A new User Saved to Database!');
        res.redirect('/');
    });
```

Now we need Model and Schema for the User.

**Create user model as models/user.js  and add below code**

```
// add mongoose package
const mongoose = require('mongoose');
// add mongoose Schema object
const Schema = mongoose.Schema;

//create a new Schema for user
const userSchema = new Schema({
    username: String,
    createdAt: Date
});

// make new user Schema as a model for use
// model(function name for model, schema data)
const User = mongoose.model('User', userSchema);

// make it usable to the application
module.exports = User;

//shortcut of above 2 line
// const User = module.exports = mongoose.model('User', userSchema);
```

add this model in your index.js routes file

`const User = require('../models/user');`

Now add user and check ur DB

**R- Read**

```


