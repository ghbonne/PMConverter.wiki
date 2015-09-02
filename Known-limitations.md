PMConverter is created primarily to export ProTrack data to the given [Excel file format](Excel File Format) and the other way around.  
Therefore we based the data structure of PMConverter mainly on the fields present in the [Excel file format](Excel File Format) instead of supporting all features from ProTrack.  
This means for example if you use PMConverter to convert a ProTrack file directly to another ProTrack file, that all exotic features not present in the [Excel file format](Excel File Format) or the ones listed below will be lost in the output file.

## Features currently not supported:
* Resource availability: only a default availability value is used, without changes in time.
* Resource Initials, Sensivity indices: not supported
* Risk Analysis distributions: Each non-standard distribution will be created in ProTrack as a separate distribution for each of the activities that use it.  
Only 3-point distributions are supported.
* Tracking overview overridden/retained logic: not supported
* Milestones: not supported
* ProTrack simulation data: not supported
* Only timestamps rounded to the hour are used. A timestamp with minutes is rounded to the nearest hour.
* GUI: converting multiple files at once is currently not supported.  
To process a batch of files, you need to interface the back-end of PMConverter via a Python script. In [mockup_object.py](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/src/mockup_object.py) you find an example script that converts a batch of ProTrack files to Excel.


