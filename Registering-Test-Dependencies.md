Assuming you've created a console app with a `Program.cs`, we can add dependencies that can be injected into the Sailfish test constructors. This is an optional functionality - you don't have to register extra dependencies if your tests don't rely on them. 

In your program.cs class, add a method override that will be passed to the sailfish run method:


```csharp
class Program : SailfishProgramBase
{
    static async Task Main(string[] userRequestedTestNames)
    {
        await SailfishMain<Program>(userRequestedTestNames);
    }

    // this is used by the CLI 
    public override async Task OnExecuteAsync()
    {
        var cliOptions = AssembleRunRequest();
        await ContainerConfiguration
            .CompositionRoot()
            .Resolve<SailfishExecution>()
            .Run(cliOptions, RegisterWithSailfish);
    }

    // this will be called inside of Sailfish
    public override void RegisterWithSailfish(ContainerBuilder builder)
    {
        builder.RegisterModule<RegisterWithSailfishContainerModule>();
        build.RegisterType<MyType>().As<IMyType>();
    }
}
```

When your dependencies are registered, they will be injected into test constructors that specify them. 

 - [Previous - Writing your first Sailfish test](https://github.com/paulegradie/Sailfish/wiki/Writing-your-first-Sailfish-Test)
 - [Next - Extending Sailfish](https://github.com/paulegradie/Sailfish/wiki/Extending-Sailfish)
