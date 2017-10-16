# Two way binding
Now let's try to change the username using a html textbox. The JavaScript code remains the same. We just introduce a input textbox in the view with Two Way binding. Take a look at the html -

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

There are two new things in the above html - *binding-mode* and *{binding-path}*. *binding-mode* as the name suggests means that we want two way binding on the node. So any changes from the view to the bound data would also update the underlying binding model and effectively the data model.
*--IN PROGRESS--*