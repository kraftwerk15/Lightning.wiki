One of the difficulties that I faced and really wanted to learn more about was could I access some information about the Revit File before ever opening the actual file?

I did luck out when I found an @jeremytammik post regarding just this subject and it was the only one that I found.

[Basic File Info and RVT File Version](http://thebuildingcoder.typepad.com/blog/2013/01/basic-file-info-and-rvt-file-version.html)

This will allow us to point to a file and get some very rudimentary information, particularly the Build of the Revit file. This will then tell us which `.exe` file we should open this particular file. In a perfect world, we would not have different builds that would not work with each other, but tis the world in which we live.

At the end of the process, we will have a Central File Path, a Journal File, and then which Revit Executable should be executed.

In fact, it was such a large process, that it was shipped out to its own file, but is included and used during the Automation process.

[BasicFileInfo in Lightning](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/BasicFileInfo.cs)

This file also does some critical things that helps reduce the number of files that we are looking at during this process. First, this will only look for files with `.rvt` as its file extension, since in this process, I only wanted to work with Revit Projects. This could be easily modified to work with some other type of file or potentially another node added to look for a particular file extension. Not part of the main process, but nodes are built and included in this package. See [Directory.cs](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/Directory.cs)

Second, there are some regular expressions after a list of files that match the `.rvt` file extension that removes any back-up or recovery files that may have been placed in this file location.

![](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/images/fileExamples.PNG)

While this example is looking at `.rte` files, it will still very much illustrate the point. In this scenario, there are multiple types of files, but also multiple naming conventions that must be worked through. There are `.csv` files along with our theoretical `.rvt` file. The BasicFileInfo works through all of this and removes all of the (Recovery) and the .0090. files to only give me the files that I really want to know more information about. That being said, if you have (Recovery) or back-up (.0090.) files that you are still using as a Central File, this will need to be modified to gain intelligence on these models.

Finally, I did experience problems with one particular part of BasicFileInfo when encountering files that were standalone files, i.e. not a Workshared environment. We have some projects were they do not need Worksharing capabilities. If a user was actively in the project when Lightning attempted to access it, an exception was thrown. Some code that was modified allows us to just skip over this file if it is actively being used rather than throwing the exception.

![](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/images/standaloneFile.PNG)