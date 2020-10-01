`// import expressjs
const express = require('express');
//make an application from express() top-level function
const app = express();
const fs = require('fs');
const indexRouter = require('./routes/index')
const hbs = require('hbs');
const fetch = require('node-fetch');
const bodyParser = require('body-parser');
const mongoose = require('mongoose');//module
const Todo = require('./models/todoModel');
const User = require('./models/userModel');
const Picture = require('./models/pictureModel');
const url = require('url');
const path = require('path');
const DB = require('./config/DB');
const multer = require('multer');
// using storage from multer
// storage setting for file upload
const storage = multer.diskStorage({
   // destination function will tell us where to upload the file
   destination : function(req, file, callback) {
       // callback(err, path)
       callback(null, 'public/uploaded_pic');
   },
   // rename the uploaded file
   filename: function(req, file, callback) {
       // callback(err, nameOfTheFile)
       callback(null, Date.now() + '_arif_'+ file.originalname);
   }
});
const uploadPic = multer({
    storage: storage
});

// multer storage setting
// basic way
// const uploadPic = multer({
//     dest: 'public/uploaded_pic'
// });

// connect database
//mongoose.connect('link or path of your database')
mongoose.connect(DB.dataBase, { useUnifiedTopology: true, useNewUrlParser: true  })
.then(()=> {
    console.log('My MONGODB DB is connected......27017 Port')
})
.catch(err => console.log(err));

app.set('view engine', 'hbs');
app.use(express.static(__dirname+'/public'));
// use body parser
app.use(bodyParser.urlencoded({extended: true}));

// session module: time or period
const session = require('express-session');
// setup
app.use(session({
    secret:'My secret mission',
    cookie: {
        maxAge: 60000, // 60s
    }
}));


// test route for image upload using multer
let successMsg = null;
app.get('/imageUpload', (req, res)=> {
    let allPic = Picture.find(); // get all data
    allPic.exec((err, data)=> {
        if(err) throw err;
        res.render('uploadForm', {data, successMsg});
        successMsg = null;
    });
});

// image file upload check
function onlyImage(req, res, next) {
    // check the file extension: .jpg, .png, .jpeg, .gif etc
    // if file is not .jpg/.png than delete the file and ask user to upload right file type
    const fileExt = path.extname(req.file.originalname); 
    console.log(fileExt);
    if(fileExt =='.jpg'|| fileExt == '.png' || fileExt == '.jpeg' || fileExt == '.gif') {
        next();
    }
    else {
        fs.unlink(req.file.path, (err)=> console.log('file doesnot support'));
        successMsg = 'Wrong type! Please upload a .jpg/.png image only'
        res.redirect('/imageUpload');
    }
}

// upload a picture
app.post('/upload', uploadPic.single('profile_pic'), onlyImage, (req, res)=> {
    console.log(req.file);
    // save filename in DB
    let newPicture = new Picture(req.file); //save data
    newPicture.save(err=> {
        successMsg = 'File Uploaded successfully';
        res.redirect('/imageUpload');
    })
})

// Edit the existing picture
app.get('/edit/picture/:id', (req, res)=> {
    let id = req.params.id;
    console.log(id)
    Picture.findById(id, (err, data)=> {
        res.render('editPicture', {recentPic:data});
    })
})

// when update a pic only keep previous id
app.post('/picture/update/:id/:filename', uploadPic.single('profile_pic'),onlyImage, (req, res)=> {
     // get existing id
     let id = req.params.id;
     let path = 'public/uploaded_pic/' + req.params.filename;
     //find delete old picture from computer
     fs.unlinkSync(path); // wait for delete
     // update new picture from DB
     Picture.findByIdAndUpdate(id, req.file, (err)=>{
        successMsg = 'Updated...'
        res.redirect('/imageUpload');
     })
})

// Delete the picture
app.get('/delete/picture/:id', (req, res)=> {
    //res.json(req.params.id)
    let id = req.params.id;
    // delete the data from database and also from also folder
    Picture.findByIdAndDelete(id, (err, data)=> {
        console.log('data deleted', data)
        fs.unlink(data.path, ()=> {
            successMsg = 'One File has been deleted!'
            res.redirect('/imageUpload')
        })
    })
})


//Ajax test
app.get('/testDB', (req, res)=> {
    res.json({name: 'arif'})
})



app.get('/test/email', (req, res)=> {
    // store an email 
    let email1 = 'Peter@gmail.com';//normal variable
    req.session.email = 'arif@gmail.com';//session variable
    req.session.name = 'Md Ariful';
    res.redirect('/test/checkEmail');
})

app.get('/test/checkEmail', (req, res)=>{
    //res.json(email1); //invalid
    console.log(req.sessionID);
    console.log(req.session)
    let data = req.session;
    res.json({email: data.email, name: data.name, id: req.sessionID});
});

app.get('/test/remove', (req, res)=> {
    req.session.destroy();
    res.send('All your session data removed')
    // delete req.session.name;
    // req.session.name = 'Martin'
    // let data = req.session;
    // res.json({email: data.email, name: data.name, id: req.sessionID});
})

app.use('/', indexRouter);

app.get('/', (req, res)=> {
    if(req.session.visited) {
        req.session.visited++;
    }
    else {
        req.session.visited = 1;
    }
    res.render('index', {visited: req.session.visited})
});

// Routes
// Add todo data in database(mongodb)
app.get('/todo', (req, res)=> {
    //res.send('ok');
    res.render('todo');//display the todo form
});

// take the todo form data and save it
app.post('/addTask', (req, res)=> {
    // check form data
    console.log(req.body);
    // create a new object based on the Schema model
    let newTodo = new Todo({
        time: req.body.time, //key: value
        task: req.body.task,
        created: Date.now()
    });
    // save the new data
    newTodo.save(()=>{
       //res.send('Data is saved....')
       res.redirect('/list')
    });
});

// READ all documents from DB(database) for 1 collection
app.get('/list', (req, res)=> {
    // Read by find()
    // ModelName.find();
    // find(): can find all documents(data) from 1 collection(Model)
    Todo.find((err, data)=> {
        if(err) throw err;
        let msg = (req.query.msg) ? req.query.msg : '';
        //console.log(data); //array of objects
        res.render('todoList',{data, msg});
    });
});

// Read more detail of 1 documents from DB
app.get('/detail/:id', (req, res)=> {
    //check id
    let id = req.params.id;
    //res.json(id)
    // see details by findById()
    // Model.findById()
    //Todo.findById(id, callback)
    Todo.findById(id, (err, data)=>{
        if(err) throw err;
        //res.json(data); //test
        res.render('detail', {data});
    });

    // Try by using findOne()
})

// Update/edit form
app.get('/update/:id', (req, res)=> {
    let id = req.params.id;
    Todo.findById(id, (err, data)=>{
        if(err) throw err;
        res.render('update', {data});
    });
});

// update form data
app.post('/update', (req, res)=> {
    //console.log(req.body);
    // update data by using findByIdAndUpdate()
    let id = req.body.id;
    Todo.findByIdAndUpdate(id, req.body, ()=>{
        res.redirect('/list');
    });
});

// Delete data from DB 
app.get('/delete/:id', (req, res)=> {
    let id = req.params.id;
    Todo.findByIdAndDelete(id,()=>{
        let msg = 'One Task has been Deleted!'
        //res.redirect('/list');
        res.redirect(url.format({
            pathname: '/list',
            query: {msg}
        }));
    })
});



app.post('/takeloginData', (req, res)=> {
    console.log(req.body);
    let userData = req.body;
    //read json from my data folder
    let jsonData = fs.readFileSync(__dirname +'/public/data/user.json');
    // convert json to js
    let jsonObj = JSON.parse(jsonData);
    console.log(jsonObj);
    // add new data to json onject
    jsonObj.push(req.body); // [{id:1}, {id:2}]
    console.log(jsonObj);
    // now save new array into user.json by stringyfy
    fs.writeFileSync(__dirname +'/public/data/user.json', JSON.stringify(jsonObj));
    res.send('Data saved....');
});


// edit picture ajax call
app.get('/edit/picture', (req, res)=> {
    let id = req.query.id;
    console.log('id from ajax', req.query)
    Picture.findById(id, (err, data)=> {
        if(err) throw err;
        console.log(data)
        res.json(data); 
    })
})


// see 1 picture data for update
app.get('/updatePic/form/:currentPicId', (req, res)=> {
    // findbyId one picture data and display it using render
    let id = req.params.currentPicId;
    // Model.findById(id, callback);
    Picture.findById(id, (err, currentPic)=> {
        res.render('editPicture', {recentPic: currentPic});
    });
});

// update a new picture in old id
app.post('/updatePic/edit/:currentPicId/:filename', uploadPic.single('profile_pic'), onlyImage,(req, res)=>{
    let id = req.params.currentPicId;
    let file = req.params.filename;
    fs.unlinkSync('public/uploaded_pic/'+file);
    // find the picture by id and update it
    // Model.findByIdAndUpdate(id, newData ,callback);
    Picture.findByIdAndUpdate(id, req.file, (err)=>{
        res.redirect('/imageUpload');
    });
})

app.get('/testAjax', (req, res)=> {
    res.render('test');
});

app.get('/testAjax/get', (req, res)=> {
    console.log(req.query.id);
    res.json({name: 'Adel'})
})

// listen the application from some port/ listening the server
app.listen(5000, 'localhost', ()=> {
    console.log('Server is Running on Port 5000');
});`