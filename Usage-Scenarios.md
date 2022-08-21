There are two demo projects provided in this repo that demonstrate two typical use cases.

### DemoTestRunner
Naturally, most developers will wish to executes their performance tests in an IDE. This is why we provide the `Sailfish.TestAdapter`, which allows you to activate test classes directly from the IDE. You are likely familiar with Visual Studio, or perhaps Jetbrains Rider's, test running tools (the little play button that appears next to your tests). The `DemoTestRunner` project has the test adapter installed and provides a simple test for you to see how this works.

*Note - The test runner has partial functionality. You will likely encounter errors using Visual Studio.

### DemoConsoleApp
If you're looking to run performance tests as part of your automated build and test pipeline, you can use use the `SailfishExecutor` in a console app that is easily invokable. The `DemoConsoleApp` demonstrates this functionality and also provides a simple command line interface using the `McMaster.Extensions.CommandLineUtils`, which is a neat simple way to provide CLI args.

# Example output

For an example of execution outputs, have a look at the [Console App demo project readme](https://github.com/paulegradie/Sailfish/tree/main/source/AsAConsoleApp), where performance results and statistical analyses are presented.