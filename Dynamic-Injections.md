A convenient feature about RapidMVC is there is no bind-then-inject order requirement. This means that you can register a view with injected properties before they were binded. Once a property is binded, all respective views with property binded to this key will be updated. Here is an example:

    class MyView : View
    {
        public override string ContextName => "myContext";

        [Inject("myKey")]
        public int StoredData { get; set; }
    }

    MyView myView = new MyView();
    myView.RegisterWithContext();
    Console.WriteLine(myView.StoredData); // = 0 because nothing was binded to "myKey"

    //now bind the value to "myKey" sometime later
    Rapid.Bind("myKey", 42, "myContext");

    //now myView.StoredData property is updated
    Console.WriteLine(myView.StoredData); // = 42

What actually happens under-the-hood, is as soon as you bind a property to a key, RapidMVC checks whether the binding already exists. If so, it will be appended with the new property and the property value will be set. If no binding with the provided key is found, a new binding with a _null_ value is created, and property is **not** updated, until a new value is set.

Dynamic injection also works if you need to update a binding at a runtime, i.e. you don't need to worry about manually notifying views or updating injected properties:

    // when you bind to the same key within the same context, new binding is not created, rather its value is updated
    // and all injected properties are updated automatically
    Rapid.Bind("myKey", 12, "myContext"); //bind something else to "myKey"
    Console.WriteLine(myView.StoredData); // = 12
    Rapid.Bind("myKey", 7, "myContext"); //bind something else to "myKey"
    Console.WriteLine(myView.StoredData); // = 7

This is very useful feature, because order of execution is not always simple to follow in a more complicated scenario. And it removes additional code bloat requiring you to update the views.