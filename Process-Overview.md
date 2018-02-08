The Automation process of Lighting is fairly straightforward. In a [Parent / Master Graph](https://github.com/kraftwerk15/Lightning/wiki/Parent---Master-Graph), we define the approximate location of files we would like to act upon, in this case Revit Project files. By providing a folder location, Lightning will drill down into the folder and subfolders looking for Revit files. After finding, we will open those files and complete some action in a Child / Slave Graph.

<<insert image of process>>

The [Parent / Master Graph](https://github.com/kraftwerk15/Lightning/wiki/Parent---Master-Graph) will contain a limited number of nodes, but plays a key role. This process is completed in Dynamo Sandbox, a separate executable that allows us to work with a visual programming application without attaching to the Revit environment. For the purposes of Lightning, the package is expecting a list of folder locations and a project number to begin the search. After finding any of the files in those folder locations, we will start Revit and then execute the Child / Slave graph.

The