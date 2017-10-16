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

There are two new things in the above html - *binding-mode* and *{binding-path}*. *binding-mode="TwoWay"* as the name suggests means that we want two way binding on the node. (By default all nodes with binding-path have binding-mode set to OneWay.) So any changes from the view to the bound data would also update the underlying binding model and effectively the view and data model. 

To understand the usage of *{binding-path}* first let us understand what the attribute *binding-path* actually means. Take a look at another example below -

    var dataModel = {
        user: {
            username: "sauravdebp",
            firstName: "Saurav",
            middleName: "Deb",
            lastName: "Purkayastha",
            address: {
                streetAddress: "E-168, Sector 41",
                city: "Noida",
                state: "Uttar Pradesh",
                country: "India",
                pincode: "201303"
            }
        }
    }

    var bm = TEngine.createBindingModel(dataModel);
    TEngine.bindModel(bm);

Now, our data model is slightly more complex. It now contains a proper user object with some fields and an address object. Look at the below html to see how this data model is binded.

    <html>
    <head>
        <title>T-Engine Hello World</title>
        <script src="/jquery-3.2.1.min.js"></script>
        <script src="/TemplateEngine.js"></script>
    </head>
    <body>
        <div binding-path="user">
            <div binding-path="username">
                <b>User Name: </b>{binding-path}
            </div>
            <div binding-path="firstName">
                <b>First Name: </b>{binding-path}
            </div>
            <div binding-path="middleName">
                <b>Middle Name: </b>{binding-path}
            </div>
            <div binding-path="lastName">
                <b>Last Name: </b>{binding-path}
            </div>
            <div binding-path="address">
                <b>Address: </b><span binding-path="streetAddress"></span>,<br/>
                <span binding-path="city"></span>, <span binding-path="state"></span><br/>
                <span binding-path="country"></span> - <span binding-path="pincode"></span>
            </div>
        </div>
        <script src="main.js"></script>
    </body>
    </html>

What I am trying to show with this example is how binding-path works in TEngine. We use the binding-path to specify the data context for the current node and its children until another binding-path is found in the DOM tree. When we write `TEngine.bindModel(bm)` by default, the body node is considered the root node. So, the data context for body is the dataModel. Inside the *body* node we have a div node with `binding-path="user"` thus setting its data context to the user object of data model. Now at this node and within its child nodes we can access the fields of user object namely username, fistName, middleName and lastName (Ignore *{binding-path}* for now. I will come to that). Also, we now have access to the address object of user. So we create another div node with `binding-path="address"` and then further access its fields.

The next thing in question is *{binding-path}* that we are using inside the username, firstName, middleName and lastName nodes. Consider the following part only for now -

    <div binding-path="username">
        <b>User Name: </b>{binding-path}
    </div>

An alternate more familiar way to do this would be -

    <div>
        <b>User Name: </b><span binding-path="username"></span>
    </div>

But, the following wouldn't work as expected

    <div binding-path="username">
        <b>User Name: </b>
    </div>

The first two HTMLs would give you the same expected result. But the third one would basically remove everything inside the div node and replace it with the value of username. This is how TEngine works - Whenever it finds a node with its data context set to a primitive value it tries to look for {binding-path} at that node and its children and replaces it with the primitive value. If it doesn't find any *{binding-path}* it will simply set the innerText property of that node to the primitive value.

Now, let's go back to our initial Two Way binding example -

        Enter username : <input type="text" binding-path="username" binding-mode="TwoWay"
                                value="{binding-path}"/>

Focus on the above html. We are setting the binding-path of the input node to username. By default, if the `value="{binding-path}"` part was not present TEngine would simply set the value of username in the node as `<input type="text" binding-path="username" binding-mode="TwoWay">sauravdebp</input>`. This is not what we want. We want the value attribute of input node to have the value of username. So that's why we write `value="{binding-path}"`. This way TEngine won't try to set the innerText of input node as it will find atleast one {binding-path} at that node or its children nodes.

Now, when we write some value in the input box from the UI it changes the value attribute of the node which is bound to our username. As binding-mode is set to TwoWay, this further updates the binding model and in turn the View and data model.
*--IN PROGRESS--*