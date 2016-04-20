#### Hello world ! with actor

    class Program
    {

        class HelloWorld : BaseActor
        {
            public HelloWorld() : base()
            {
                Become(new Behavior<string>(t => Console.WriteLine(t))) ;
            }
        }

        static void Main(string[] args)
        {
            var act = new HelloWorld();
            act.SendMessage("Hello World !");
            Console.ReadLine();
        }
    }

#### class HelloWorld

This is an actor, it inherits from BaseActor.

#### new Behavior<string>

Our HelloWorld actor implements a behavior : on a message reception, if this message is a string, it will proceed with a Console.WriteLine

#### act.SendMessage

In the main program, a message ("Hello World !") is sent to this actor
