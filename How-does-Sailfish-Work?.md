This page provide a complete documentation of the features provided by Sailfish


# How does it work?

When you create a new test class, you provide attributes to:
 - The class - to tell the runner this is a Sailfish performance test
 - Helper Methods - to tell the runner to call certain methods before and after the main execution iterations
 - The main execution method - a single method that will be called by the runner and clocked for speed.

```
[Sailfish(numIterations = 3, numWarmupIterations = 3)]
public class DemoPerfTest : ApiTestBase
```

When the test executor is invoked (either as a console app, or via the IDE test play button tools), test classses are discovered via reflection. A quick validation check will be made (in the event that you have incorrectly created a test class or have provided test names that don't exist in your library), and then your tests will be constructed.

Any properties that have an `IterationVariable` attribute will compiled into a parameter grid. This is important because the more iteration variables you supply, and the more parameters you supply, the more test case instances will be activated from the class. This is a product operation, where you multiple the lengths of all the iteration variable params arrays together.

The class above provides two iterations variables:

    [IterationVariable(1, 2, 3)]        // 3 variables here
    public int NTries { get; set; }

    [IterationVariable(200, 300)]      // and 2 variables here
    public int WaitPeriod { get; set; }

Therefore - the total number of test cases produced will be 6 (because `3 * 2`).

Finally, once all class instances are built, the test runner iterates through them, invokes the setup methods, invokes the execution methods (according to the number of iterations specified in the class attribute), times those invocations and logs them, and then executes teardown methods.
# Example Test Case

The following class demonstrates all of the attributes currently available, as well as all available arguments (with made-up parameters). We'll provide a description of this class in the next section.

```
[Sailfish(numIterations = 3, numWarmupIterations = 3)]
public class DemoPerfTest : ApiTestBase
{
    [InDevelopment("This is a note to the reader: this attribute is not ready for use and currently does the same thing as method setup.")]
    [SailGlobalSetup]
    public void GlobalSetup()
    {
        // This happens once per test case instance, and happens before any other setup methods.
        // You might do something here like create a database.
    }

    [InDevelopment("This is a note to the reader: this attribute is not ready for use and currently does the same thing as method teardown.")]
    [SailGlobalTeardown]
    public void GlobalTeardown()
    {
        // This happens once per test case instance, and happens after all otehr teardown methods.
    }

    [SailExecutionMethodSetup]
    public void ExecutionMethodSetup()
    {
        // This happens once per method. It occurs before method iterations.
    }

    [SailExecutionMethodTeardown]
    public void ExecutionMethodTeardown()
    {
        // This happens once per method. It occurs after method iterations.
    }

    [SailExecutionIterationSetup]
    public void IterationSetup()
    {
        // This is a high frequency setup method that happens before every invocation of the main execution method (with the `ExecutePerformanceCheck` attribute)
    }

    [SailExecutionIterationTeardown]
    public void IterationTeardown()
    {
        // This is a high frequency setup method that happens after every invocation of the main execution method (with the `ExecutePerformanceCheck` attribute)
    }

    [IterationVariable(1, 2, 3)]
    public int NTries { get; set; }

    [IterationVariable(200, 300)]
    public int WaitPeriod { get; set; }


    [ExecutePerformanceCheck]
    public async Task WaitPeriodPerfTest()
    {
        var test = new TestCollector();
        Thread.Sleep(WaitPeriod);
        await Client.GetStringAsync("/");
        WriteSomething();
    }

    private void WriteSomething()
    {
        Console.WriteLine($"Wait Period - Iteration Complete: {NTries}-{WaitPeriod}");
    }

    public DemoPerfTest(WebApplicationFactory<MyApp> factory) : base(factory)
    {
    }
}
```