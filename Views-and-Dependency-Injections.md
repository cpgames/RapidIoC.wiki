Rapid provides a concept of a **View**. This is a class deriving from `IView` interface that needs to be registered with a _local_ context (see [Contexts and Bindings](https://github.com/cpgames/RapidMVC/wiki/Contexts-and-Bindings)) to automatically inject properties. This process is known as **Dependency Injection (DI)**. 
To inject a property, the following requirements need to be met:
* Your class derives from View or implements IView.
* Your class has a public property with getter and setter and `[Inject]` attribute.
* Your class is registered with local context.

Here's a simple example:

    class MyView : View
    {
        //you don't need to create "myContext", if one doesn't exist yet, Rapid will create it
        public override string ContextName => "myContext";

        [Inject("myKey")]
        public int StoredData { get; set; }
    }

    //Bind 42 to "myKey" in local context "myContext"
    string context = "myContext"; 
    string key = "myKey";
    int data = 42;
    Rapid.Bind(key, data, context);

    MyView myView = new MyView();
    Console.WriteLine(myView.StoredData); // = 0, view isn't registered with context yet
    myView.RegisterWithContext();
    //as soon as view is registered with context its properties are injected
    Console.WriteLine(myView.StoredData); // = 42

As mentioned earlier, if you don't want to derive from View class, you are free to implement your own as long as it implements `IView` interface.

Our context "myContext" will clean up automatically once it has no registered binding or views, so in case of this example we also need to unregister MyView:

    Console.WriteLine(Rapid.Contexts.Count); // = 1, myContext still contains myView and "myKey" binding
    myView.UnregisterFromContext();
    Rapid.Unbind("myKey", "myContext");
    Console.WriteLine(Rapid.Contexts.Count); // = 0, myContext had nothing registered or binded to it and was destroyed

Note: the order of binding and class registration is actually not important. As soon as a value is binded to a key, all injected properties will be automatically updated (see [Dynamic Injections](https://github.com/cpgames/RapidMVC/wiki/Dynamic-Injections)).

***

In a real world scenario, you would more likely inject interfaces rather than concrete classes or even primitives like we do in this example. This both, provides another layer of abstraction, and maintains code reusability. For example:

    Rapid.Bind<IResourceManager>(new SystemResourceManager());

    class Consumer : View
    {
        [Inject]
        public IResourceManager ResourceManager { get; set; }

        // ... etc

In this case `Consumer` does not know what type resource manager is, it only has access to its public interface.