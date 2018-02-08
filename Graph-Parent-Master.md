The Parent or Master Graph will drive the process of searching and finding the files we would like to act upon. This can be from any type of data source, but consider tapping into existing accounting data sources as this allows you to query which projects are active and remove from the dataset the projects that are not currently underway.

The main component of this process is the Journal.ByFolderPath node. 

![journal.byfolderpath](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/images/journal.byfolderpath.PNG)

* The WorkspacePath is the input for our Child / Slave Dynamo file. 
* The Folder Locations expects a nested list where the first item is the folder path and the second item is the Project Number. Internally, we use a nomenclature of the first 5 characters of a folder name are the project number, i.e. 15475_Project Name.
There are additional arguments after this are optional. 
* SQLConnectionString takes a string for connection to a database. 
* SQLQuery is to get what the number is for inserting back into a database.
* SaveLocation requests where you would like to save out the Journal files that will be created during this process.
* DebugMode provides a safety net of options when opening a Revit model.
* CircumventPerspectiveViews creates a default 3D view when opening the project. This should almost always be set to true.
* Multithreading takes an integer of how many processes you would like to run concurrently. This will help if there are a number of files to work through and a large amount of computer resources to work through said files.

This same node outputs multiple items that can be very useful for after this process is completed.

* CentralFilePath: This returns the list of all of the Central File Paths that were found. 
* JournalFilePath: This is a list of Journal files that were created through the node that could be deleted after the process is completed.
* FindTime: The amount of time it took to loop over the inputs from the FolderLocations node and find files or return errors.
* RunTime: The amount of time it took to run the process of all the Revit files. Keep in mind this will be the time difference between the start of any Revit process to the finish of any Revit process.
* FailedMessage: Returns a list of message from items that could not be found. This can include @kraftwerk15 find error messages.
*FailedStatus: For all items, returns if the process was Successful or a Failure.

The Parent Graph can be very lightweight or can make multiple database calls. This is really up to you and your workflow and needs.