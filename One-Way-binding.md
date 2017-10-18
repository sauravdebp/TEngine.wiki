# One Way binding
We've already seen an example of one way binding in the [[Getting Started - First App]] section. We simply specified the *binding-path* for the node to username in our view and TEngine replaced it with the value of username.

In this section we'll take a look at a slightly more complex example. Consider the following data model -

    var dataModel = {
        user: {
            username: "sauravdebp",
            fullName: "Saurav Deb Purkayastha",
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
	
Here's the view -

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
            <div binding-path="fullName">
                <b>Full Name: </b>{binding-path}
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

We know from the previous section what *TEngine.createBindingModel()* does. However, we haven't talked much about *TEngine.bindModel()* yet. It binds our binding model to the view (obviously!). But how? TEngine binds values to the view by identifying the data context of the nodes at which binding is to be done. By default when we write `TEngine.bindModel()` TEngine does it with respect to the *body*. So, in terms of the data model the body node's data context is the dataModel object itself. Next, when we write `<div binding-path="user">` inside body TEngine resolves the binding path by looking in the current data context for *user*. Note, that till this node we have only traversed through the data model. No actual value has been binded to the view yet. And also note, that only primitive values actually get binded to the view. TEngine will keep trying to traverse until it finds a primitive value. Now, within *user* we have *username* which is a primitive value. Let us focus on the node for username -

    <div binding-path="username">
        <b>User Name: </b>{binding-path}
    </div>

When TEngine comes to this node it knows it is a primitive value and that this value can be binded to the view. At this point TEngine will check for one more thing before proceeding. If it finds a `{binding-path}` at this node (for eg. as <div binding-path="username" {binding-path}></div>) or anywhere within it's DOM tree (as in our view), then TEngine  will replace *{binding-path}* with the value of *binding-path* i.e. the value of username in this case. Otherwise, it will simply replace the innerText if that node with the *binding-path* value. So if the node was written as `<div binding-path="username"></div>` then after binding we would get `<div binding-path="username">sauravdebp</div>`. Infact if the node was written as -

    <div binding-path="username">
	<b>User Name: </b>
    </div>
	
Even then you would get the same result. If it does not find {binding-path} at that node or in its children, it will simply replace the content inside that node regardless of if it already contains anything. So beware of this aspect. With some practice you will know when to use {binding-path} and when not to use it.
	
