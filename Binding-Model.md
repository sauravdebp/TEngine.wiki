# Binding Model
Before proceeding further, we should know how to use the binding model. In the previous section we covered it briefly with our basic Hello World application. In that example we had a data model that contained just one field i.e. username and we created our binding model from that data model using `TEngine.createBindingModel()`. Lets look at it once more -

    var dataModel = {
        username: "Saurav Deb Purkayastha"
    }

    var bm = TEngine.createBindingModel(dataModel);

The object bm is our binding model. More technically, it is a *TEngineBM* object. TEngine converts every object in the data model into a TEngineBM object. Note, that primitive types like strings, numbers etc. are still available as is. So, if you check the variable `bm` you'll see it is a TEngineBM object. Check its prototype by typing `bm.__proto__`, you'll see it has in it a username field. Type `bm.username` and you'll see that it is a JavaScript function. This function is the getter and setter for the data model's username field. If you type `bm.username()` it acts like a getter. If you type `bm.username("Some Value")` it acts like a setter.

Let us now make our data model a little more complex. Take a look at the following object -

    var dataModel = {
        user: {
            username: "sauravdebp",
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

Now our data model contains an *user* object which contains the `username` field and also an *address* object which further contains fields related to an address. Create a binding model for it using `TEngine.createDataModel()` and check it out. As expected bm is a TEngineBM object. Check its prototype as `bm.__proto__` and it will contain a *user* key. Since *user* is again a JavaScript object this is also converted to a TEngineBM object. How to access it? Remember our getter setter function in the previous example for username? Yes, we'll write `bm.user()` and it will give us the TEngineBM object for user. You can write `bm.user().username()` to access the username. And you can write `bm.user().address()` to access the TEngineBM object for address. And similarly you can write `bm.user().address().city()` to access the city field of address. And ofcourse you can use the setters too. Consider we had another JavaScript object as -

    var newUser = {
        username: "debisawesome",
        address: {
            streetAddress: "Awesome Street",
            city: "Awesome City",
            state: "Awesome State",
            country: "Awesome India",
            pincode: "007007"
        }
    }

You could then write `bm.user(newUser);` and it would set this *newUser* object to *user*. If you then check your data model you will see it contains the details of *newUser* now. Now, there is a slight difference internally when you write `bm.user(newUser)` and when you write `bm.user().username(newUser.username)`. In the first case, *newUser* is converted to a TEngineBM object such that when you write `bm.user()` you'll get a TEngineBM object instead of the newUser object as is. But, in the second case the value of *newUser.username* which is a primitive value is used as it is. So when you write `bm.user().username()` you get *newUser.username* as it is.

Another thing that you could have assigned to `bm.user()` is a TEngineBM object instead of a regular JavaScript object like *newUser*. In that case the TEngineBM object is not futher converted to another TEngineBM object encapsulating the original TEngineBM object. The TEngineBM object is used as it is.

Till now we haven't talked about arrays. Well, let's see an example for arrays. We'll begin with a simple one -

    var dataModel = {
        usernames: ["sauravdebp", "debisawesome", "kusa4indigeek"]
    }

    var bm = TEngine.createBindingModel(dataModel);

Straight to business, you'll access the elements of username array as `bm.usernames()[0]()`, `bm.usernames()[1]()` and `bm.usernames()[2]()`. Confusing?? Let's break it down and look at it one by one. As I mentioned earlier TEngine will convert all JavaScript objects into TEngineBM objects. Arrays are objects too and therefore they will also be converted into TEngineBM objects. So, *bm.usernames()* will give a TEngineBM object. Check the prototype for *bm.usernames()* by typing `bm.usernames().__proto__`. You'll see it has keys as 0, 1 and 2. Check out the JavaScript object below -

    var obj = {0: "A", 1: "B", 2: "C"}

You can't access the values in obj as obj.0 or obj.1 - that's simply not correct syntax. You'll have to write obj[0], obj[1] or obj[2]. Now coming back to `bm.usernames()`. Does `bm.usernames()[0]` now make sense? We access our array's TEngineBM object using `bm.usernames()`, and get the getter setter function for the first element in the *usernames* array by typing `bm.usernames()[0]`. So `bm.usernames()[0]()` gives the value of the first element in the array. And `bm.usernames()[0]("Some Value")` sets the value of the first element in the array.

That's pretty much all that I feel is essential to know about the binding model for the further sections. Make sure you understand this properly and get an intuition for how this works as that would be required to properly understand the next sections.