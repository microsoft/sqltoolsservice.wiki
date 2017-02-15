One Time Setup to Run Integration, Performance and TestDriver Tests

Tests run against real servers and databases for many end to end tests. To set this up:

Prerequisites
• A local SQL Server 2016 or SQL Server v.Next server
• An Azure server (for the Azure specific tests). 
	• Note that when submitting a PR, these tests will be run so can be skipped locally if this is a problem


If you have VSCode and the MSSQL extension installed
• Setup your connection strings in VSCode
	• Open VSCode, hit F1 and choose "MS SQL: Connect"
	• Choose to "Create Connection Profile", and add all the settings to connect to your local server
	• Choose "Save Password" when prompted"
	• Verify that your connection succeeded.
	• Repeat this for your Azure SQL DB server connection
• Edit your connections to identify them for use in test runs
	• Hit F1 and choose "User Settings"
	• Find "mssql.connections" and you'll see your 2 new connection profiles
	• For the local connection, add  "serverType":"OnPrem".
	• For the Azure connection, add  "serverType":"Azure".

If you want to generate the settings
• Setup your connection instances xml file
	• Create an xml file using the template test\Microsoft.SqlTools.ServiceLayer.TestEnvConfig\SQLConnectionInstancesTemplate.xml
	• Add your connection information to the xml file. At this moment the tests are only looking for the defaultssql2016 instance as OnPrem and defaultSqlAzureV12 as Azure. 
	• Run the following command to generate the settings: Test\Microsoft.SqlTools.ServiceLayer.TestEnvConfig\generateSQLConnectionSettings.bat [path to the instances xml file]
