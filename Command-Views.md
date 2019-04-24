**CommandView** is a hybrid of **Command** and **View**. CommandView both registers with a context, injecting member properties, as well as connects to a signal. However it does not need to be manually registered with context, it is done automatically as soon as they are added to signal. But it needs to be disconnected from a signal to be unregistered to avoid memory leaks. This can be done either with passing the `once = true` argument, or calling `RemoveCommand` or `ClearCommands` on a signal. e.g.:

    public class CommandData
    {
        public int n;
    }

    class MyCommandView : CommandView<int>
    {
        //Injecting by <CommandData> type, no key necessary
        [Inject]
        public CommandData CommandData { get; set; }

        public override string ContextName => "myContext";

        public override void Execute(int value)
        {
            CommandData.n += value;
        }
    }

    //create new instance of CommandData and bind it to "myContext" using its type as key
    Rapid.Bind<CommandData>("myContext"); 
    Signal<int> mySignal = new Signal<int>(); //signal's generic arguments must match that of command connected to it
    mySignal.AddCommand<MyCommandView>(true); //passing true will disconnect it immediately after execution
    mySignal.Dispatch(5);
    var commandData = (CommandData)Rapid.GetBindingValue<CommandData>("myContext");
    Console.WriteLine(commandData.n); //= 5
    Rapid.Unbind<CommandData>("myContext"); //clean it up once we're done with it

As you can see, this provides a very convenient set of tools to decouple functionality of your code, as well as a way to inject required information while being agnostic of its owners. This is the fundamentals of Inversion of Control (IoC) paradigm. 