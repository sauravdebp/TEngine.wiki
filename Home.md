# T-Engine
T-Engine is a JavaScript library for easily applying templating and data binding to web apps.

# Getting Started - First App
Let's create our html page first which in MVC/MVVM terms is the View. Note that jQuery is a prerequisite for the framework. So do include that in your views.

    <html>
    <head>
        <title>T-Engine Hello World</title>
        <script src="/jquery-3.2.1.min.js"></script>
        <script src="/TemplateEngine.js"></script>
    </head>
    <body>
        Welcome to our first T-Engine App <span binding-path="username"></span>
        <script src="main.js"></script>
    </body>
    </html>
It's all pretty simple HTML except for the `<span binding-path="username"></span>` part. This is the part where we specify in the view what data needs to be binded at that node which in this case is the username.

Now we'll write some JavaScript to bind data to the view. For that we need a data model to begin with. A data model is simply a JavaScript object. We convert this data model into what we call a binding model using `var bm = TEngine.createBindingModel(dataModel);` Once we have our binding model we can use it to bind the data to out view by calling `TEngine.bindModel(bm)`.

    //main.js
    var dataModel = {
        username: "Saurav Deb Purkayastha"
    }

    var bm = TEngine.createBindingModel(dataModel);
    TEngine.bindModel(bm);

Now run this html in your favourite browser (as long as it is Chrome. P.S. not tested on any other browser yet.).

Now, before proceeding let's take a closer look at the binding model we created using `TEngine.createBindingModel()` function. From here on I'll refer to the binding model as BM. So, the BM is essentially our interface into the view. Suppose, we want to change the username from *"Saurav Deb Purkayastha"* to *"Deb is awesome"*. We could of course write `dataModel.username = "Deb is awesome"`. But, that will only change our data model. It won't update the view with the new username. That's where the BM comes into play. We use the variable `bm` which is our binding model in this example and write `bm.username("Deb is awesome")`. You can try it out in your browser's console. You'll see that the view will get updated with the new username. One more thing happens however. Type in dataModel.username in the console. You'll see that the data model also got updated with the new username value. So, the BM is essentially a bridge between the view and your data model. And, you can of course also use the BM to read your data model. So you can write `bm.username()` and it will return the current value of username.

At this point you might be thinking that the binding model is in a way the C of MVC or VM of MVVM. So to make it clear it is not. The binding model is a simple structure that enables you to update or read data binded to the View easily while keeping the data model in sync.

# Two way binding


    <html>
    <head>
        <title>T-Engine Hello World</title>
        <script src="/jquery-3.2.1.min.js"></script>
        <script src="/TemplateEngine.js"></script>
    </head>
    <body>
        Enter username : <input type="text" binding-path="username" binding-mode="TwoWay"
                                value="{binding-path}"/>
        Welcome to our first T-Engine App <span binding-path="username"></span>
        <script src="main.js"></script>
    </body>
    </html>

*--IN PROGRESS--*