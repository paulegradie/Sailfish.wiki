While Sailfish is ready for basic usage given the features outlined above, there are few outstanding things to complete before Sailfish is v1 complete.

 - Hardware affect mitigation

We can introduce options for users to remove outliers from their datasets, for example by computer quartiles and truncating the resulting datasets.

 - Complexity estimation

An interesting use case for load or performance testing is emperically determining algorithm complexity. To accomplish this, we could provide a test class attribute that indicates a particular test case for such a test. To facilitate the analysis, the user would design their test case in such a way that a single IterationVariable attribute delivered a series representing linear growth in load. Once the execution method results are collected, we would perform various regressions against the data to attempt a 'best guess' on the type of curve represented by the data. This could then be printed in addition to the performance results for the method as an addendum to the results table for that method.

 - Git integration

A common use case we've seen is the before and after analysis of changes made between two branches. When using Sailfish as a console app, we could allow users to provide two branch names (before and after) to then automate a comparative analysis of their branches. The tool would set the working directory to be the project directory, attempt to switch to the before 'branch', build, execute, switch branches to the 'after' branch, and repeate. The same statistical analysis would be emitted after.
