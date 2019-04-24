Signals can also pass one or two parameters to their connected commands. This is very useful when you need to dispatch a signal with a specific set of data:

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

If you require more than 2 parameters, you can either implement your own `Signal<type1,type2,type3,...>` or I would recommend, encapsulate your data in a model:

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
