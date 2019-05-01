**Context** is the central piece of RapidIoC. Each Context encapsulates a subset of your data. It is composed of a collection of bindings. A **Binding** is an object containing 3 things: unique key (see [Keys and KeyFactories](https://github.com/cpgames/RapidIoC/wiki/Keys-and-KeyFactories)), a value, and a collection of property references. 
Think of contexts as extended dictionaries of data where bindings are fancy keyvalue pairs comprising this dictionary. Contexts are automatically created as soon as you bind something to one or register a view with one, so you **never need to create a context manually**. e.g.

    string context = "myContext"; 
    string key = "myKey";
    int data = 42;
    Rapid.Bind(key, data, context);

We've just bound 42 to "myContext" that can be directly accessed via "myKey" string key from anywhere in the program:

    int storedData = (int)Rapid.GetBindingValue("myKey", "myContext"); //StoredData == 42

Once you no longer need this binding, clean it up with `Unbind` method:

    Rapid.Unbind("myKey", "myContext");

This is a good practice to follow, because contexts will also be cleaned up once they have no more bindings (or views, see [Views and Dependency Injections](https://github.com/cpgames/RapidIoC/wiki/Views-and-Dependency-Injections)) registered with them, thus avoiding memory leaks.

In the example above we've binded value to a _local_ context. It limits access to data only to local views and bindings. Rapid also provides _root_ (aka global) context which is never deleted, and its bindings can be accessed from within entire application or any context. There are few things worth keeping in mind when dealing with root context: 
* Accessing (or injecting) a binding value from within a local context, will also search root context if local context does not have it.
* If local binding(s) with key _x_ already exist(s) in any of local contexts, and a root binding with key _x_ is then created, (all) local binding(s) with key _x_ will be _joined_ to the root binding, transferring all of their subscribers to the root binding, then these bindings will be removed from their respective local contexts leaving only one root binding.
* Following the above statement, you can only have one binding for each unique key per context, think of it like dictionary where every key is unique.