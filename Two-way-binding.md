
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