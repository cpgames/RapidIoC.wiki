Just like any other property, signals can be dependency-injected in your views. A nifty thing about injecting signals, is that you don't need to manually map them to commands if your view contains similarly-named member method with same argument types.
To have your signal property mapped to a member method, the following conditions must satisfy:
* Signal must be injected (contain `[Inject]` attribute).
* Signal property must have a "Signal" suffix, e.g. `public Signal InitializeSignal { get; set; }`
* Member method listener must consist of the same base name (i.e. "Initialize", but with an "On" prefix -> `OnInitialize()`).
* Member method must have same number, order, and type of parameters as that of a signal.
* Member must be of protected or public scope.
* Signals are mapped only when view is registered with context, and signal binding is not `null`. However, value bindings can be created later, and the mapping will update automatically (see [Dynamic Injections](https://github.com/cpgames/RapidIoC/wiki/Dynamic-Injections))

Here's an example:

    class MyView : IView
    {
        public override string ContextName => "myContext";

        [Inject("myKey")]
        public Signal<string> InitializeSignal { get; set; }

        public void OnInitialize(string data)
        {
            Console.WriteLine("Thanks for all the " + data);
        }
    }
    
    var initializeSignal = new Signal<int>();
    Rapid.Bind("myKey", initializeSignal, "myContext");

    var myView = new MyView();
    myView.RegisterWithContext();

    initializeSignal.Dispatch("fish");

    //output:
    //Thanks for all the fish