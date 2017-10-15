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
It's all pretty much simple HTML except for the `<span binding-path="username"></span>` part.

    var dataModel = {
        username: "Saurav Deb Purkayastha"
    }

    var bm = TEngine.createBindingModel(dataModel);
    TEngine.bindModel(bm);