Sailfish can be used to create a console app where you can write performance tests. You can write simple performance tests with or without depdencies, tests that make API calls against an external server, or tests that make requests against a native service.

Consider the following scenario:

Lets say you have written an ASP.NET core web sever and you are interested in keeping track of how responsive your API surface is give various database states. To accomplish this, you would create a console app project in your server, e.g. `MyServer.Tests.Performance`, add project setup logic (described below) into `Program.cs`, and then add your performance tests. These tests could optionally take depdencies on class that creates a database, or an inprocess web server (.e.g a WebApplicationFactory) - which you would register with Sailfish.

Sailfish provides a default CLI that you can extend (in a limited way), which you can use to set up your project.


## Setting up your performance test console app

This guide will walk you through setting up your console app

 - [Part 1 - Creating `Program.cs`](https://github.com/paulegradie/Sailfish/wiki/Creating-Program.cs)
 - [Part 2 - Writing your first Sailfish Test](https://github.com/paulegradie/Sailfish/wiki/Writing-your-first-Sailfish-Test)
 - [Part 3 - Registering Dependencies](https://github.com/paulegradie/Sailfish/wiki/Registering-Test-Dependencies)
 - [Part 4 - Extending Sailfish](https://github.com/paulegradie/Sailfish/wiki/Extending-Sailfish)
