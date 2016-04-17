# Hello world ! in ARnActorModel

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
            act.SendMessage("Hello world!");
            Console.ReadLine();
        }
    }