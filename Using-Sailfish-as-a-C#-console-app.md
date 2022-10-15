Sailfish can be used to create a console app where you can write performance tests. You can write simple performance tests with or without depdencies, tests that make API calls against an external server, or tests that make requests against a native service.

## Example Scenarios

Scenario #1 - a performance test project that lives in your app

Lets say you have written an ASP.NET core web sever and you are interested in keeping track of how responsive your API surface is given various database states. To accomplish this, you would create a console app project in your server, e.g. `MyServer.Tests.Performance`, add project setup logic (described below) into `Program.cs`, and then add your performance tests. These tests could optionally take depdencies on class that creates a database, or an inprocess web server (.e.g a WebApplicationFactory) - which you would register with Sailfish.

Scenario #2 - a stand-alone application that uses Sailfish 

Your company deliver new versions of your software every day. As part of of your delivery system, you have an event stream that recieves notifications when you are submitting a new release version for deployment (or download or whathaveyou). When this happens, you trigger an application that executes a set of performance tests and perform an analysis to ensure your new versions has not regressed. If it has, your app will send a notification to someone responsible for acting on this event.

These two scenarios are good examples of effective ways to use Sailfish in your organization. Sailfish helps remove much of the boilerplate code of writting these tests, provides a clear abstraction for implementing the tests themselves, and provides a toolset for tracking and analyzing your data.

## Setting up your performance test console app

This guide will walk you through setting up your console app

 - [Part 1 - Creating `Program.cs`](https://github.com/paulegradie/Sailfish/wiki/Creating-Program.cs)
 - [Part 2 - Writing your first Sailfish Test](https://github.com/paulegradie/Sailfish/wiki/Writing-your-first-Sailfish-Test)
 - [Part 3 - Registering Dependencies](https://github.com/paulegradie/Sailfish/wiki/Registering-Test-Dependencies)
 - [Part 4 - Extending Sailfish](https://github.com/paulegradie/Sailfish/wiki/Extending-Sailfish)
