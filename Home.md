Welcome to the SQL Tools Service wiki! This is a .Net Core-based application supporting SQL Connection, Query Execution, Intellisense and other actions. It's intended for use together with a front-end app such as the [MSSQL extension for Visual Studio Code](https://github.com/Microsoft/vscode-mssql). This wiki will focus primarily on how to build, test, and commit to this repository.

# Setup and run the service
## Prerequisites to build the repository
1. Install version of .Net Core corresponding to the version in [global.json](https://github.com/microsoft/sqltoolsservice/blob/main/global.json#L3) from https://www.microsoft.com/net/download/dotnet-core
  * Select the platform for your current OS and install
    
[Update: if you get error after run `dotnet restore`, try uninstalling earlier versions of .NET Core and then installing the version from step 1]

2. Set up CLI or IDE integration (optional):
  * Option 1: Visual Studio Code support: install VSCode, go to the Extensions tab and type "C#". Install the extension and restart VSCode
  * Option 2: Visual Studio Integration (for Windows dev): On the .Net Core install page there should be a link for .Net Core SDK for Windows.  Click that and run the installer

## Clone the repository
* Start a command line
* Create a directory where you want to keep your repositories (e.g. C:\repos)
* Navigate to that directory and type `git clone https://github.com/Microsoft/sqltoolsservice.git`

## Building
* Navigate to the `<root>/src/Microsoft.SqlTools.ServiceLayer` folder
* Run `dotnet restore` to restore dependencies
* Run `dotnet build [-r|--runtime]` to build the project and its dependencies separately. By default this will create a folder in `src/Microsoft.SqlTools.ServiceLayer/bin/Debug` that will contain the built binaries.
* Run `dotnet publish [-r|--runtime]` to create the project and its full set of dependencies needed for runtime. These will be created in `src/Microsoft.SqlTools.ServiceLayer/bin/Debug/netcoreapp#.#/publish` by default.

[Update: try `dotnet build --runtime win10-x64` for windows10 if you have error during build]

**Note** If you are adding/modifying strings in the `sr.strings` file then you will need to run the full build script, see https://github.com/microsoft/sqltoolsservice/blob/main/BUILD.md#build for more details. 

## Testing

### Testing in Visual Studio
* Open Visual Studio, go to `File -> Open -> Project/Solution`, and open the `<root>/sqltoolsservice.sln` solution file
* This will open the project and should automatically initiate a `dotnet restore` action for you
* Open `Test -> Windows -> Test Explorer` and build the solution to view all available tests
* You can run one or all tests easily from inside Visual Studio

### Command-line testing
* Build the test code in a similar way to src: 
  * Navigate to the `<root>/test` folder and run `dotnet restore`. This will restore for all test projects
  * The main unit tests are under `<root>/test/Microsoft.SqlTools.ServiceLayer.UnitTests`. Run `dotnet build` on this
* Run `dotnet test` in the test project's folder to build and execute these unit tests
  * You should see a === TEST EXECUTION SUMMARY === that includes results of running the ServiceLayer unit tests

### Testing in Visual Studio Code
* Navigate to the <root>/sqltoolsservice folder
* Run "code ." to launch VS Code 
* On the lower-right of the status bar, you should see "3 Projects" listed (or similar). Click on this and choose `project.json/test/Microsoft.SqlTools.ServiceLayer.test` from the dropdown so that the main unit test project is selected
* Open a test file, for example `test/LanguageServer/LanguageServiceTests.cs`
* You should see options to `run test` and `debug test` appearing for each method. Click on these to execute / debug a specific test. For a full test run the command-line integration is still recommended.

## Versioning Scheme
The versioning scheme for this project follows the [semver](https://docs.npmjs.com/misc/semver) versioning system.

## One Time Setup to Run Integration, Performance and TestDriver Tests

Tests run against real servers and databases for many end to end tests. To set this up:

Prerequisites
* A local SQL Server 2016 or SQL Server v.Next server
* An Azure server (for the Azure specific tests). 
	* Note that when submitting a PR, these tests will be run so can be skipped locally if this is a problem


If you have VSCode and the MSSQL extension installed
* Setup your connection strings in VSCode
	* Open VSCode, hit F1 and choose "MS SQL: Connect"
	* Choose to "Create Connection Profile", and add all the settings to connect to your local server
	* Choose "Save Password" when prompted"
	* Verify that your connection succeeded.
	* Repeat this for your Azure SQL DB server connection
* Edit your connections to identify them for use in test runs
	* Hit F1 and choose "User Settings"
	* Find "mssql.connections" and you'll see your 2 new connection profiles
	* For the local connection, add  "serverType":"OnPrem".
	* For the Azure connection, add  "serverType":"Azure".

If you want to generate the settings
* Setup your connection instances xml file
	* Create an xml file using the template test\Microsoft.SqlTools.ServiceLayer.TestEnvConfig\SQLConnectionInstancesTemplate.xml
	* Add your connection information to the xml file. At this moment the tests are only looking for the defaultssql2016 instance as OnPrem and defaultSqlAzureV12 as Azure. 
	* Go to the `test\Microsoft.SqlTools.ServiceLayer.TestEnvConfig` directory in a command window and run the following command to generate the settings:  `dotnet run [path to the instances xml file]`

Once this is done, you can run just the integration tests by going to the `test\Microsoft.SqlTools.ServiceLayer.IntegrationTests` directory in a command window and running `dotnet test`

## Localization
To update the strings in STS, the following steps should be followed:

* Update sr.strings with the strings you want to add, then run the srgen task in build.

* This will create newly generated sr.cs, sr.resx, and sr.xlf files with the new strings added.

* Create a Pull Request with these changes to STS (either as part of a feature PR or on its own). 

* Wait a couple of days for a PR containing updated LCL files to come back from the localization team.

* Merge the LCL PR into STS, wait for the next day for a new build from this pipeline: https://dev.azure.com/ms/sqltoolsservice/_build?definitionId=437

* Download the drop ZIP file under artifacts from the latest run in the pipeline containing the changes.

* Copy over the localized XLF files, each found in path: `drop/loc/<language>/src/Microsoft.SqlTools.ServiceLayer/Localization/sr.<language>.xlf` into the transXliff folder: `sqltoolsservice/src/Microsoft.SqlTools.ServiceLayer/Localization/transXliff`

* Run the srgen task once more and it will update the localized resx files appropriately with the latest strings.

* Create a PR with these updated files and merge it into STS.