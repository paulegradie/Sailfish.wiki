# Creating `Program.cs`

In this step, we'll create a new console app project and register Sailfish. This guide uses Autofac 6. We're not currently supporting guidance for other DI solutions, however you are free to use whichever solution you prefer. However - Sailfish uses Autofac 6 internally, so using Autofac is recommended. If you register components _with_ Sailfish, you will need to use Autofac syntax.

## Setting up the project

Create a new console app project. In `Program.cs` use the following code:

```csharp


namespace MyProject.Tests.PerformanceTests
{
    class Program : SailfishProgramBase
    {
        static async Task Main(string[] userRequestedTestNames)
        {
            await SailfishMain<Program>(userRequestedTestNames);
        }

        public override async Task OnExecuteAsync()
        {
            var cliOptions = AssembleRunRequest();
            await ContainerConfiguration
                .CompositionRoot()
                .Resolve<SailfishExecution>()
                .Run(cliOptions);
        }
    }
}

namespace MyProject.Tests.PerformanceTests
{
    class Program : SailfishProgramBase
    {
        static async Task Main(string[] userRequestedTestNames)
        {
            await SailfishMain<Program>(userRequestedTestNames);
        }

        public override async Task OnExecuteAsync()
        {
            var cliOptions = AssembleRunRequest();
            await ContainerConfiguration
                .CompositionRoot()
                .Resolve<SailfishExecution>()
                .Run(cliOptions);
        }
    }
    
    
    public static class ContainerConfiguration
    {
        public static IContainer CompositionRoot()
        {
            var builder = new ContainerBuilder();
            builder.RegisterType<SailfishExecution>().AsSelf();
            return builder.Build();
        }
    }
    
}
```

Thats it! With this, you've create a CLI, you've registered all of the Sailfish attributes you will need, and you've automaticaly registered all tests that are decorated with the `Sailfish` attribute.

In the next section, we'll see how to register custom components with Sailfish's internal DI container.

[Previous - Using Sailfish as a Console App](https://github.com/paulegradie/Sailfish/wiki/Using-Sailfish-as-a-C%23-console-app) ------------------------------- [Next - Registering Test Dependencies](https://github.com/paulegradie/Sailfish/wiki/Registering-Test-Dependencies)