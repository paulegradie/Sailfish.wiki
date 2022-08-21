The only thing you need to do when writing a Sailfish performance test is to write a class and apply the `Sailfish` attribute on the class name, and a `SailfishMethod` attribute on at least one execution method with logic to be timed.

```csharp
namespace ExamplePerformanceTests
{
    [WriteToMarkdown]
    [WriteToCsv]
    [Sailfish]
    public class ExamplePerformanceTest
    {
        public ExamplePerformanceTest()
        {
        }

        [SailfishMethod]
        public async Task Methdod()
        {
            await Thread.Sleep(1000);
        }
    }
}

``` 

With this, the test will be discovered and executed. There are many ways to customize this test, so be sure to read the docs on how to customize these tests.

In the next section, we'll look at how to customize Sailfish tests.

 - [Previous - Creating Program.cs](https://github.com/paulegradie/Sailfish/wiki/Creating-Program.cs)
 - [Next - Registering Test Dependencies](https://github.com/paulegradie/Sailfish/wiki/Registering-Test-Dependencies)
