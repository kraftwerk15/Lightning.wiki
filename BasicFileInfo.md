One of the difficulties that I faced and really wanted to learn more about was could I access some information about the Revit File before ever opening the actual file?

I did luck out when I found an @jeremytammik post regarding just this subject and it was the only one that I found.

[Basic File Info and RVT File Version](http://thebuildingcoder.typepad.com/blog/2013/01/basic-file-info-and-rvt-file-version.html)

This will allow us to point to a file and get some very rudimentary information, particularly the Build of the Revit file. This will then tell us which .exe file we should open this particular file. In a perfect world, we would not have different builds that would not work with each other, but tis the world in which we live.

At the end of the process, we will have a Central File Path, a Journal File, and then which Revit Executable should be executed.