Sailfish exposes several public contracts that can be implemented and registered that will allow you to extend (or in some cases, modify) the behaviour of Sailfish.

## Contracts

Sailfish exposes public contracts for customizing the behaviour of Sailfish as well as reading structured files and binding them to type instances.

### Customizing Behaviour

Sailfish uses MediatR to pass messages between internal components. Some of these message contracts are publicly exposed so that you may provide custom implementation logic for a given behaviour. To do this, you will implement a mediator handler for one of the below commands and register it with sailfish.

You can use this effectively, for example, to change the output location for various Sailfish outputs depending on parameters provided to the console app. This is used in some scenarios to track performance across multiple branches.

### Commands

`BeforeAndAfterFileLocationCommand / BeforeAndAfterFileLocationResponse` [**Default handler implemented**]

 - Used to provide tracking file location data to the t-test executor. E.g. Reading tracking data from blob storage.
 - Registering an implementation of this will customize existing behaviour

```csharp
public class BeforeAndAfterFileLocationCommand : IRequest<BeforeAndAfterFileLocationResponse>
{
    public BeforeAndAfterFileLocationCommand(string defaultDirectory, OrderedDictionary<string, string> tags, string beforeTarget, OrderedDictionary<string, string> args)
    {
        DefaultDirectory = defaultDirectory;
        Tags = tags;
        BeforeTarget = beforeTarget;
        Args = args;
    }

    public string DefaultDirectory { get; set; }
    public OrderedDictionary<string, string> Tags { get; }
    public string BeforeTarget { get; }
    public OrderedDictionary<string, string> Args { get; }
}

public class BeforeAndAfterFileLocationResponse
{
    public BeforeAndAfterFileLocationResponse(IEnumerable<string> beforeFilePath, IEnumerable<string> afterFilePath)
    {
        BeforeFilePath = beforeFilePath;
        AfterFilePath = afterFilePath;
    }

    public IEnumerable<string> BeforeFilePath { get; set; }
    public IEnumerable<string> AfterFilePath { get; set; }
}
```

---
`ReadInBeforeAndAfterDataCommand` / `ReadInBeforeAndAfterDataCommand`  [**Default handler implemented**]

 - Used to convert file locations into `TestData` objects that can be passed to the analyzer functions
 - May be used to bypass the need to download data when read data from cloud storage
 - Registering an implementation of this will customize existing behaviour

```csharp
public class ReadInBeforeAndAfterDataCommand : IRequest<ReadInBeforeAndAfterDataResponse>
{
    public IEnumerable<string> BeforeFilePath { get; set; }
    public IEnumerable<string> AfterFilePath { get; set; }
    public OrderedDictionary<string, string> Tags { get; set; }
    public OrderedDictionary<string, string> Args { get; set; }
    public string BeforeTarget { get; set; }

    public ReadInBeforeAndAfterDataCommand(
        IEnumerable<string> beforeFilePath,
        IEnumerable<string> afterFilePath,
        string beforeTarget,
        OrderedDictionary<string, string> tags,
        OrderedDictionary<string, string> args)
    {
        BeforeFilePath = beforeFilePath;
        AfterFilePath = afterFilePath;
        BeforeTarget = beforeTarget;
        Tags = tags;
        Args = args;
    }
}
```
---

`NotifyOnTestResultCommand`

 - Used to induce behaviour when a t-test result is produced. E.g. writing the t-test result to a blob storage container for later consumption.

```csharp
public class NotifyOnTestResultCommand : INotification
{
    public NotifyOnTestResultCommand(TTestResultFormats tTestContent, TTestSettings testSettings, DateTime timeStamp, OrderedDictionary<string, string> tags, OrderedDictionary<string, string> args)
    {
        TTestContent = tTestContent;
        TestSettings = testSettings;
        TimeStamp = timeStamp;
        Tags = tags;
        Args = args;
    }

    public TTestResultFormats TTestContent { get; }
    public TTestSettings TestSettings { get; }
    public DateTime TimeStamp { get; }
    public OrderedDictionary<string, string> Tags { get; }
    public OrderedDictionary<string, string> Args { get; }
}
```
---

`WriteCurrentTrackingFileCommand` [**Default handler implemented**]

 - Used to direct tracking file outputs to a custom location. E.g. Writing tracking files to blob storage.
 - Registering an implementation of this will customize existing behavior

```csharp
public class WriteCurrentTrackingFileCommand : INotification
{
    public WriteCurrentTrackingFileCommand(string trackingFileContent, string defaultOutputDirectory, DateTime timeStamp, OrderedDictionary<string, string> tags, OrderedDictionary<string, string> args)
    {
        Content = trackingFileContent;
        DefaultOutputDirectory = defaultOutputDirectory;
        Tags = tags;
        Args = args;
        DefaultFileName = DefaultFileSettings.DefaultTrackingFileName(timeStamp);
    }

    public string Content { get; set; }
    public string DefaultOutputDirectory { get; set; }
    public OrderedDictionary<string, string> Tags { get; }
    public OrderedDictionary<string, string> Args { get; }
    public string DefaultFileName { get; }
}
```
---

`WriteTTestResultAsMarkdownCommand`

 - Used to direct t-test markdown result files to a custom location. E.g. Writing to blob storage.

```csharp
public class WriteTTestResultAsMarkdownCommand : INotification
{
    public WriteTTestResultAsMarkdownCommand(string content, string outputDirectory, TTestSettings testSettings, DateTime timeStamp, OrderedDictionary<string, string> tags, OrderedDictionary<string, string> args)
    {
        Content = content;
        OutputDirectory = outputDirectory;
        TestSettings = testSettings;
        TimeStamp = timeStamp;
        Tags = tags;
        Args = args;
    }

    public string Content { get; set; }
    public string OutputDirectory { get; set; }
    public DateTime TimeStamp { get; }
    public OrderedDictionary<string, string> Tags { get; }
    public OrderedDictionary<string, string> Args { get; }
    public TTestSettings TestSettings { get; set; }
}
```

---

`WriteTTestResultAsCsvCommand`

 - Used to direct the t-test csv result file to a custom location. E.g. Blob storage.

```csharp
public class WriteTTestResultAsCsvCommand : INotification
{
    public readonly DateTime TimeStamp;
    public List<NamedTTestResult> CsvRows { get; }
    public string OutputDirectory { get; }
    public TTestSettings TestSettings { get; }
    public OrderedDictionary<string, string> Tags { get; }
    public OrderedDictionary<string, string> Args { get; }

    public WriteTTestResultAsCsvCommand(
        List<NamedTTestResult> csvRows,
        string outputDirectory,
        TTestSettings testSettings,
        DateTime timeStamp,
        OrderedDictionary<string, string> tags,
        OrderedDictionary<string, string> args)
    {
        TimeStamp = timeStamp;
        CsvRows = csvRows;
        OutputDirectory = outputDirectory;
        TestSettings = testSettings;
        Tags = tags;
        Args = args;
    }
}
```

### Reading Structured file outputs

Sailfish writes files in CSV (writing to JSON is on the roadmap to be supported) format and therefore exposes CSV parsing contracts (used with CSV Helper).

`[RoadMap Item]`: In near future versions, Sailfish will expose methods that will take a file path, instead of the file maps themselves.


#### Maps

The maps exposed by Sailfish are are used to parse csv files that are emitted by sailfish. These files have particular structure that can be read using CsvHelper. The below maps are for compatibility with that library.

`NamedTTestResultMap`

 - Used to parse the t-test result csv file into a `NamedTTestResult` object.

```csharp
public sealed class NamedTTestResultMap : ClassMap<NamedTTestResult>
{
    public NamedTTestResultMap()
    {
        Map(m => m.DisplayName).Index(0);
        Map(m => m.MeanOfBefore).Index(1);
        Map(m => m.MeanOfAfter).Index(2);
        Map(m => m.PValue).Index(3);
        Map(m => m.DegreesOfFreedom).Index(4);
        Map(m => m.TStatistic).Index(5);
    }
}
```

---

`TestCaseDescriptiveStatisticsMap`

 - Used to parse the Test Case result files (the .csv output) into a `DescriptiveStatistics` object.

```csharp
public sealed class TestCaseDescriptiveStatisticsMap : ClassMap<DescriptiveStatisticsResult>
{
    public TestCaseDescriptiveStatisticsMap()
    {
        Map(m => m.DisplayName).Index(0);
        Map(m => m.Median).Index(1);
        Map(m => m.Mean).Index(2);
        Map(m => m.StdDev).Index(3);
        Map(m => m.Variance).Index(4);
        Map(m => m.RawExecutionResults).Index(5);
    }
}
```

## How do commands work? How would I implement one of these?

Above are listed the various commands you can implement handlers for. Commands are packets of information that get passed to a handler (which specifies that command as a generic type argument. 

For example, if we wanted to implement the `BeforeAndAfterFileLocationCommand`, your implementation might look something like this (customized of course as you need):

```csharp
public class CustomHandler: IRequestHandler<BeforeAndAfterFileLocationCommand, BeforeAndAfterFileLocationResponse>
{
    private readonly ITrackingFileFinder trackingFileFinder;

    public CustomHandler(ITrackingFileFinder trackingFileFinder)
    {
        this.trackingFileFinder = trackingFileFinder;
    }

    public async Task<BeforeAndAfterFileLocationResponse> Handle(BeforeAndAfterFileLocationCommand request, CancellationToken cancellationToken)
    {
        await Task.CompletedTask;
        var trackingFiles = trackingFileFinder.GetBeforeAndAfterTrackingFiles(request.DefaultDirectory, request.BeforeTarget, request.Tags);

        return new BeforeAndAfterFileLocationResponse(trackingFiles.BeforeFilePath, trackingFiles.AfterFilePath);
    }
}
```

These types then get registered via the `RegisterWithSailfish` callback described over in [Registering Test Dependencies]().

```csharp
builder.RegisterType<WriteTrackingDataToAzureBlobHandler>().As<INotificationHandler<WriteCurrentTrackingFileCommand>>();

builder.RegisterType<ReadBeforeAndAfterFromBlobStorageHandler>().As<IRequestHandler<BeforeAndAfterFileLocationCommand, BeforeAndAfterFileLocationResponse>>();
```


***

 - [Previous - Registering Test Dependencies](https://github.com/paulegradie/Sailfish/wiki/Writing-your-first-Sailfish-Test)
 - [Home](https://github.com/paulegradie/Sailfish/wiki)

