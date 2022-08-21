

# Features

Sailfish provides two key features.

## Performance tracking

Sailfish by default will print performance results to console (unless the `[SupressConsole]` attribute is applied to the test class). Additional attributes are provided to write csv and markdown files to a nominated directory.

 - `[WriteToMarkdown]`
 - `[WriteToCsv]`

## Differential Analyzer

Sailfish provides basic statistical testing tools to determine differences between your code versions. These are largely automatic, and on by default. You may however configure them to a lesser extent.


When a directory is nominated, Sailfish will keep a (chonologically ordered) history of tracking files. Analysis will be executed on the latest file in the history, or you may choose a specific file to compare against.

For example, say you were working on refactoring a feature in your API to improve its efficiency. To analyze the difference, write a performance test on your default branch (e.g. main) of your version control system (e.g. git). Next, go to your branch code and execute the performance test app again. Sailfish will find the default branch performance results and then use them in a two tailed students t test. (In the future, we hope to use the Welches t-test).

There are two modes for tracking and analysis.
 - Tracking - this mode will write files to the tracking directory
 - Analysis - this mode will compare the current execution to the previous

When the program executes in tracking mode, a tracking file will be emitted. Then, the statistical analyzer will read the latest, and the one that came just before.

**The alpha value for change description is 0.01**

## Future Directions
 - The console app should expose a database schema and return a json of data perhaps.
 - The test adapter should also be able to retrieve the last set of results.

