There are additional files that I needed to execute this process that are included in Lightning.

[Directory.cs](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/Directory.cs) is a few nodes used to work over a file location to extract some files in a parent folder, folders in a parent folder, or get all files in all folders.

[ProjectExecution.cs](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/ProjectExecution.cs) includes two nodes meant just for Synchronization to Central. As you will see in the ProjectInfo.cs file, I wanted to make some changes to the file and ran into issues using other nodes available. I wrote these two and are using them constantly in this process.

[ProjectInfo.cs](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/ProjectInfo.cs) allows you to interact with the Project Information panel in Revit. There are a couple of parameters there that I wanted to Get and Set, primarily Project Number and Project Name. These nodes will allow that transaction to happen and can be included in Project Assessment Automation. Running these nodes in Automatic mode in Dynamo will cause errors.

[SQL.cs](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/SQL.cs) is the last treasure in the package. I worked a lot with SQL in this package and opened up some nodes that I could not get to work with Nate's Slingshot package. It may have been my lack of knowledge, but I wrote some in .cs to get done what I needed.