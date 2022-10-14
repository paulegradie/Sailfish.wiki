This page will describe how to create a new console app project and register Sailfish. This guide uses Autofac 6. We're not currently supporting guidance for other DI solutions, however you are free to use whichever solution you prefer. However - Sailfish uses Autofac 6 internally, so using Autofac is recommended. If you register components _with_ Sailfish, you will need to use Autofac syntax.

## Setting up the project

Create a new console app project. In `Program.cs` use the following code:

```csharp

namespace MyProject.Tests.Performance;

internal class Program : SailfishProgramBase
{
    public static async Task Main(string[] testNamesToFilterBy)
    {
        await SailfishMain<Program>(testNamesToFilterBy);
    }

    protected override IEnumerable<Type> SourceTypesProvider()
    {
       // provide types from the same assembly as your performance tests 
       return new[] { GetType() }; 
    }

    protected override void RegisterWithSailfish(ContainerBuilder builder)
    {
       // register anything that you need to inject into your performance tests
    }
}
```

Thats it! With this, you've create a CLI, you've registered all of the Sailfish attributes you will need, and you've automaticaly registered all tests that are decorated with the `Sailfish` attribute.

In the next section, we'll see how to register custom components with Sailfish's internal DI container.

 - [Previous - Using Sailfish as a Console App](https://github.com/paulegradie/Sailfish/wiki/Using-Sailfish-as-a-C%23-console-app)
 - [Next - Writing your first Sailfish Test](https://github.com/paulegradie/Sailfish/wiki/Writing-your-first-Sailfish-Test)