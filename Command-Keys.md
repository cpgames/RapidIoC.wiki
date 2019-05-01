You can also map a command to a specific key, in case you want to unsubscribe that command from that signal later:

    Signal mySignal = new Signal();
    mySignal.AddCommand(
        () => { Console.WriteLine("MyCommand was executed!"); },
        "myCommand");
    mySignal.Dispatch(); //"MyCommand was executed!" printed to console
    mySignal.RemoveCommand("myCommand");
    mySignal.Dispatch(); // nothing is printed

Note: when you don't specify any key while mapping a command, internally Rapid generates a random unique `UidKey` for that command (see [Keys and KeyFactories](https://github.com/cpgames/RapidIoC/wiki/Keys-and-KeyFactories)), and there is no other way to remove that command besides calling `mySignal.ClearCommands();`.
