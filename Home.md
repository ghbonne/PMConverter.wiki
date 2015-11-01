**[Visit our website](https://ghbonne.github.io/PMConverter)**

In the context of a course on Project Management at Ghent University, we decided to develop a converter for project management tools (e.g. ProTrack). 

## What is PMConverter?
PMConverter is an easy, straightforward tool to convert file formats in the context of project management. For now we support two file types: ProTrack files (.p2x) and MS Excel files (.xlsx). So users can convert their ProTrack files to Excel files and vice versa.  In addition we have added the possibility to add automatically generated graphs of the data (only for conversion to Excel).

## How to use it?
The PMconverter application can be downloaded and used for free by following the steps in the [installation guide](Windows Installation Guide). Read our [user guide](User-guide) to know how our tool works.  
To use PMConverter for reading custom made Excel files you need to comply with the given [Excel file format](Excel File Format)  
If you have problems or unexpected behaviour, take a look at the [list of known limitations](Known limitations).

## How to extend it?
The [architecture](Architecture) of the application is flexible, so a developer can easily add support for a new file format. If you want to extend our application take a look at the guide about [adding a new parser](Adding-a-parser). The tool is written in Python 3.4. For more information about the programming language and used libraries, click [here](Used-Libraries).