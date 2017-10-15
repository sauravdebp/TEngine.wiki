# T-Engine
T-Engine is a framework/library for easily applying MVC/MVVM techniques to web apps.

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