![](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/images/lightningLogo-01.png)


***

Thank you for taking a look at this package and potentially using it in your daily or weekly workflow using Autodesk Revit and Dynamo.

First and foremost, I cannot take all the credit for this project. I started out by looking, just researching, if automating Revit could even be possible, which led me to Andreas Dieckmann (andydandy74) and his package called Dynamo Automation, found here: [https://github.com/andydandy74/DynamoAutomation](https://github.com/andydandy74/DynamoAutomation). What a great utility! While I had to re-write some of the code to be able to make it work with a new process, I would not be here without that. Thank you, Andreas.

I started with trying to find a way to loop over all Revit files in a server location. I may not know what year/build of Revit they were built under, but I know I need to do something with them. Enter Lightning. This builds upon the work of Andreas and adds additional functionality to this workflow to allow the end user to pass in the place to find some types of Revit project files, i.e. `.rvt` files, and then act upon them. There are a number of arguments that are available to the user that I am very excited about. Being able to open any type of Revit Project file, connection to a database that allows you to query directly in the node, and the ability to run in a multi-process environment straight in the node really give you flexibility when working.

Without further ado, let's get started.
