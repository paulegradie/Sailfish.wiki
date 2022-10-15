Assuming you've created a console app with a `Program.cs`, we can add dependencies that can be injected into the Sailfish test constructors. This is an optional functionality - you don't have to register extra dependencies if your tests don't rely on them. 

In your program.cs class, add a method override that will be passed to the sailfish run method:


```csharp
class Program : SailfishProgramBase
{
    static async Task Main(string[] userRequestedTestNames)
    {
        await SailfishMain<Program>(userRequestedTestNames);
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

## Using the SailfishRunner static invocation

If you're not using the SailfishProgramBase (which is only provided as a convenience for a quick start), then you can invoke Sailfish using

```csharp
var result = await SailfishRunner.Run(new RunSettings(), builder => ReigisterWithSailfish(builder), cancellationToken);
```

The `RegistrationCallback` method is a function you'll define that takes an autofac builder and registers various dependencies that you'll want to inject into your test's constructor. When using the `SailfishProgramBase`, you can override the callback defined in the base class and add your own registrations.


 - [Previous - Writing your first Sailfish test](https://github.com/paulegradie/Sailfish/wiki/Writing-your-first-Sailfish-Test)
 - [Next - Extending Sailfish](https://github.com/paulegradie/Sailfish/wiki/Extending-Sailfish)
