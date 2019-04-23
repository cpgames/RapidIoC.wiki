RapidMVC works around **Contexts**. Each Context encapsulates a subset of your data, mapping (binding) it to unique keys. Contexts are automatically created as soon as you bind something to one. e.g.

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
        
        public MyView()
        {
                //StoredData == null
                RegisterWithContext()
                //StoredData == 42
        }
    }

    MyView myView = new MyView();
    //myView.StoredData == null
    myView.RegisterWithContext();
    //as soon as view is registered with context its properties are injected
    //myView.StoredData == 42

Once you no longer need this binding, clean it up with `Unbind` method:

    Rapid.Unbind("myKey", "myContext");

Our context "myContext" will clean up automatically once it has no registered binding or views, so in case of this example we also need to unregister MyView:

    //Rapid.Contexts.Count == 1
    myView.UnregisterFromContext();
    //Rapid.Contexts.Count == 0