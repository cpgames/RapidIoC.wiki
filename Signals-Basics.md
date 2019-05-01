Signals and commands are a way to execute portions of code without requiring knowledge of objects that own it. In simpler terms, it's a way to say (broadcast) "Hey everyone listening to this signal, it's just been dispatched, do your thing!" without requiring any knowledge who is subscribed to the signal. Here is a simple example:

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

Once you no longer have use for the signal, it is recommended to clear it of all commands, this not only detaches the commands from the signal, but also executes `Release()` on all command objects, in case they are using any resources that need to be released to avoid memory leaks:

    mySignal.ClearCommands();
    Console.WriteLine(mySignal.CommandCount); // = 0, no commands mapped to mySignal

Alternatively, if you want your command to execute only once and then remove itself from the signal, you can add it with a `once = true` argument:

    Signal mySignal = new Signal();
    mySignal.AddCommand(() => { Console.WriteLine("MyCommand was executed!"); }, null, true);
    Console.WriteLine(mySignal.CommandCount); // = 1
    mySignal.Dispatch(); //"MyCommand was executed!" printed to console
    Console.WriteLine(mySignal.CommandCount); // = 0, no commands mapped to mySignal

If you notice, `mySignal.AddCommand(() => { Console.WriteLine("MyCommand was executed!"); }, null, true);` second parameter is `null`, this is a command key (see [Command Keys](https://github.com/cpgames/RapidIoC/wiki/Command-keys)). When we pass nothing for command key, a unique `UidKey` is generated (see [Keys and KeyFactories](https://github.com/cpgames/RapidIoC/wiki/Keys-and-KeyFactories)).