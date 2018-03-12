One of the difficulties that I faced and really wanted to learn more about was could I access some information about the Revit File before ever opening the actual file?

I did luck out when I found an @jeremytammik post regarding just this subject and it was the only one that I found.

[Basic File Info and RVT File Version](http://thebuildingcoder.typepad.com/blog/2013/01/basic-file-info-and-rvt-file-version.html)

This will allow us to point to a file and get some very rudimentary information, particularly the Build of the Revit file. This will then tell us which .exe file we should open this particular file. In a perfect world, we would not have different builds that would not work with each other, but tis the world in which we live.

At the end of the process, we will have a Central File Path, a Journal File, and then which Revit Executable should be executed.

In fact, it was such a large process, that it was shipped out to its own file.

[BasicFileInfo in Lightning](https://github.com/kraftwerk15/Lightning/blob/master/WarningAutomation/WarningAutomation/BasicFileInfo.cs)

This file also does some critical things that helps reduce the number of files that we are looking at during this process. First, this will only look for files with ".RVT" as its file extension, since in this process, I only wanted to work with Revit Projects. This could be easily modified to work with some other type of file or potentially another node added to look for a particular file extension.

Second, there are some regular expressions after a list of files that match the .RVT file extension that removes any temporary or recovery files that may have been placed in this file location.

