## Injection
RapidMVC works around **Contexts**. Each Context encapsulates a subset of your data, mapping (binding) it to unique keys. Contexts are automatically created as soon as you bind something to one or register a view with one, so you **never need to create a context manually**. e.g.

    string context = "myContext"; 
    string key = "myKey";
    int data = 42;
    Rapid.Bind(key, data, context);

We've just bound 42 to "myContext" that can be directly accessed via "myKey" string key from anywhere in the program:

    int storedData = (int)Rapid.GetBindingValue("myKey", "myContext"); //StoredData == 42

Alternatively, it can be automatically injected into property by adding `[Inject]` attribute **as long as the view is registered with the same context**:

    class MyView : View
    {
        public override string ContextName => "myContext";

        [Inject("myKey")]
        public int StoredData { get; set; }
    }

    MyView myView = new MyView();
    Console.WriteLine(myView.StoredData); // = 0, view isn't registered with context yet
    myView.RegisterWithContext();
    //as soon as view is registered with context its properties are injected
    Console.WriteLine(myView.StoredData); // = 42

Once you no longer need this binding, clean it up with `Unbind` method:

    Rapid.Unbind("myKey", "myContext");

Our context "myContext" will clean up automatically once it has no registered binding or views, so in case of this example we also need to unregister MyView:

    Console.WriteLine(Rapid.Contexts.Count); // = 1, myContext still contains myView
    myView.UnregisterFromContext();
    Console.WriteLine(Rapid.Contexts.Count); // = 0, myContext had nothing registered or binded to it and was destroyed

***

## Dynamic Injection
A nice feature about RapidMVC is there is no bind-then-inject requirement. This means that you can register a view with injected properties before they were binded. Once a property is binded, all respective views with property binded to this key will be updated. Here is an example:

    class MyView : View
    {
        public override string ContextName => "myContext";

        [Inject("myKey")]
        public int StoredData { get; set; }
    }

    MyView myView = new MyView();
    myView.RegisterWithContext();
    Console.WriteLine(myView.StoredData); // = 0 because nothing was

    //now bind the value to "myKey" sometime later
    Rapid.Bind("myKey", 42, "myContext");

    //now myView.StoredData property is updated
    Console.WriteLine(myView.StoredData); // = 42

Dynamic injection also works if you need to update a binding at runtime, i.e. you don't need to worry about manually notifying views or updating properties:

    // when you bind to the same key within the same context, new binding is not created, rather its value is updated
    // and all injected properties are updated automatically
    Rapid.Bind("myKey", 12, "myContext"); //bind something else to "myKey"
    Console.WriteLine(myView.StoredData); // = 12
    Rapid.Bind("myKey", 7, "myContext"); //bind something else to "myKey"
    Console.WriteLine(myView.StoredData); // = 7

***

## Signals and Commands
### Basics
Signals and commands are a way to execute portions of code without requiring knowledge of objects that own it. In simpler terms, it's a way to say (broadcast) "Hey everyone listening to this signal, it's just been dispatched, do your thing!". Here is a simple example:

    class MyCommand : Command
    {
        public override void Execute()
        {
            Console.WriteLine("MyCommand was executed!");
        }
    }

    Signal mySignal = new Signal();
    mySignal.AddCommand(MyCommand);
    mySignal.Dispatch(); //"MyCommand was executed!" printed to console

However you do not need to create a Command class for every simple procedure. Signals also accept lambda functions:

    Signal mySignal = new Signal();
    mySignal.AddCommand(() => { Console.WriteLine("MyCommand was executed!"); });
    mySignal.Dispatch(); //"MyCommand was executed!" printed to console

Once you no longer have use for the signal, it is recommended to clear it of all commands, this not only detaches the commands from the signal, but also executes `Release()` on all command objects, in case they are using any resources:

    mySignal.ClearCommands();
    Console.WriteLine(mySignal.CommandCount); // = 0, no commands mapped to mySignal

### Command keys
You also can map a command to a specific key, in case you want to unsubscribe a specific command from that signal later:

    Signal mySignal = new Signal();
    mySignal.AddCommand(
        () => { Console.WriteLine("MyCommand was executed!"); },
        "myCommand");
    mySignal.Dispatch(); //"MyCommand was executed!" printed to console
    mySignal.RemoveCommand("myCommand");
    mySignal.Dispatch(); // nothing is printed

Note: when you don't specify any key while mapping a command, internally Rapid generates a random unique key for a command, and there is no other way to remove that command besides calling `mySignal.ClearCommands();`.

### Generic Signals
Signals can also pass one or two parameters to their mapped commands. This is very useful when you need to dispatch a signal with a specific set of data:

    Signal<string, int> mySignal = new Signal<string, int>();
    mySignal.AddCommand(
        (text, number) => 
        { 
            Console.WriteLine(text);
            Console.WriteLine(number);
        });
    mySignal.Dispatch("Answer to life the universe and everything:", 42);
    // output:
    // Answer to life the universe and everything:
    // 42

If you require more than 2 parameters, you can either implement your own Signal<type1,type2,type3,...> or (I would recommend) encapsulate your data in a model:

    class MyModel
    {
        int a;
        int b;
        string c;
    }

    Signal<MyModel> mySignal = new Signal<MyModel>();
    mySignal.AddCommand(
        (model) => 
        { 
            Console.WriteLine(model.a);
            Console.WriteLine(model.b);
            Console.WriteLine(model.c);
        });
    mySignal.Dispatch(new MyModel { a = 1, b = 2, c = "Custom model" });