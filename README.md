RUNNING THE APPLICATION

The application entry point is located in the eCitizen.ConsoleUI project.
The program must be executed from this folder to run correctly.

Open a terminal in the root of the repository and run:

cd eCitizen.ConsoleUI
dotnet run

The console interface will start automatically.


DATA FILE LOCATION

The application uses a JSON file named issues.json for data persistence.
The file is created automatically at runtime if it does not already exist.

When the application is run using dotnet run, the file is located at:

eCitizen.ConsoleUI/bin/Debug/net9.0/issues.json

This location is generated automatically by the .NET runtime.


USER GUIDE

A detailed user manual describing all application features and user flows
for both Citizen and Administrator roles is included in the final report.
