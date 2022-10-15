Sailfish exposes several public contracts that can be implemented and registered that will allow you to extend (or in some cases, modify) the behavior of sailfish.

## Contracts

Sailfish exposes public contracts for customizing the behavior of Sailfish as well as reading structured files and binding them to type instances.

### Customizing Behavior

Sailfish uses MediatR to pass messages between internal components. Some of these message contracts are publically exposed so that you may provide custom implementation logic for a given behavior. To do this, you will implement a mediator handler for one of the below commands and register it with sailfish.

You can use this effectively, for example, to change the output location for various Sailfish outputs depending on parameters provided to the console app. This is used in some scenarios to track performance across multiple branches.

#### Commands
`BeforeAndAfterFileLocationCommand / BeforeAndAfterFileLocationResponse` [**Implemented**]

 - Used to provide tracking file location data to the t-test executor. E.g. Reading tracking data from blob storage.
 - Registering an implementation of this will customize existing behavior

`NotifyOnTestResultCommand`

 - Used to induce behavior when a t-test result is produced. E.g. writing the t-test result to a blob storage container for later consumption.


`WriteCurrentTrackingFileCommand` [**Implemented**]

 - Used to direct tracking file outputs to a custom location. E.g. Writing tracking files to blob storage.
 - Registering an implementation of this will customize existing behavior


`WriteTTestResultAsMarkdownCommand`

 - Used to direct t-test markdown result files to a custom location. E.g. Writing to blob storage.

`WriteTTestResultAsCsvCommand`

 - Used to direct the t-test csv result file to a custom location. E.g. Blob storage.


### Reading Structured file outputs

Sailfish writes files in CSV (writing to JSON is on the roadmap to be supported) format and therefore exposes CSV parsing contracts (used with CSV Helper).

`[RoadMap Item]`: In near future versions, Sailfish will expose methods that will take a file path, instead of the file maps themselves.


#### Maps

`NamedTTestResultMap`

 - Used to parse the t-test result csv file into a `NamedTTestResult` object.

`TestCaseDescriptiveStatisticsMap`

 - Used to parse the Test Case result files (the .csv output) into a `DescriptiveStatistics` object.

## How do commands work? How would I implement one of these?

Above are listed the various commands you can implement handlers for. Commands are packets of information that get passed to a handler (which specifies that command as a generic type argument. Below is the `BeforeAndAfterFileLocationCommand`, which is used to tell Sailfish where to look for tracking files.

```csharp
public class BeforeAndAfterFileLocationCommand : IRequest<BeforeAndAfterFileLocationResponse>
{
    public BeforeAndAfterFileLocationCommand(string defaultDirectory, OrderedDictionary<string, string> tags, string beforeTarget)
    {
        DefaultDirectory = defaultDirectory;
        this.Tags = tags;
        BeforeTarget = beforeTarget;
    }

    public string DefaultDirectory { get; set; }
    public OrderedDictionary<string, string> Tags { get; }
    public string BeforeTarget { get; }
}
```

You will implement the handler for the above command like so (customizing the `Handle` method as your needs require):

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

These types then get registered via the RegisterWithSailfish callback described over in [Registering Test Dependencies]().

```csharp
builder.RegisterType<WriteTrackingDataToAzureBlobHandler>().As<INotificationHandler<WriteCurrentTrackingFileCommand>>();

builder.RegisterType<ReadBeforeAndAfterFromBlobStorageHandler>().As<IRequestHandler<BeforeAndAfterFileLocationCommand, BeforeAndAfterFileLocationResponse>>();
```



***

 - [Previous - Registering Test Dependencies](https://github.com/paulegradie/Sailfish/wiki/Writing-your-first-Sailfish-Test)
 - [Home](https://github.com/paulegradie/Sailfish/wiki)

