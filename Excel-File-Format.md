## Reference Excel file formats
To be able to successfully convert Excel files with PMConverter you need to comply with a fixed format.
For this we received the reference files listed below from our project leader.  
In general, PMConverter complies with these formats and only reads the data fields indicated as input.
However, some extra guidelines were created during the development of the tool. The most important ones are listed in the section below.  

Note: Some alterations were made in these Excel files in order to illustrate some concepts in the accompanying Word Guideline files. This means that some derived fields are not up-to-date.

### Additional guidelines for PMConverter
* Naming of the Excel tabs.  
Each of the tabs containing one of the following strings is identified as an input sheet for PMConverter:  
"Baseline Schedule": sheet containing the baseline schedule  
"Resources": sheet containing a table of all resources in the project  
"Risk Analysis": sheet containing a risk profile for each activity  
"TP": a tracking period sheet. The order and exact name of TP tabs does not matter. 
"Agenda": a sheet defining the agenda of the project.

* In the baseline schedule, risk analysis and tracking period tabs, the top line in the table corresponds with a project summary. PMConverter extracts from this line the project name and requires that this line has an ID equal to 0.
* The work breakdown structure number is essential for the correct grouping of activities and work packages.  
Therefore in the _extended_ format these numbers are read by PMConverter to generate the correct project tree. So the user is responsible of maintaining the correctness of it, while the order of activities in the Excel table does not matter.  
In case of the _basic_ format, this WBS is not available, so PMConverter builds a new one based on the order of the activities in the Excel table. The newly created WBS consists in general of 1 level of work packages and each work package contains all activities in the table below its definition and before the next work package definition.

* **Important:** Because the _basic_ format does not display the WBS, it is chosen to identify workpackages and activities based on the field "variable cost". A work package should have this field empty, while for an activity this field should contain a number. (default: 0)

* Fixed resource assignments of consumable resources are supported by appending an "F" to the resource demand number. This means that fixed resource assignments always need to be written in the long form. For example to indicate the fixed assignment of 2.5 units of "testConsumable": "testConsumable[2.5F #-1]".  The digit after the "#" signs signifies the availability of that resource, which in the case of consumable resources is infinite. The availability number in resource assignments is not read, but a space after the resource demand number is needed.  

* In the tracking period tabs we made the "PRC dev" column also an input column, because only in that way you can change the remaining cost w.r.t. the planned remaining cost. If it is not given, like in the _basic_ format, it is assumed to be zero.

* The _Agenda_ sheet contains a list of all hours in a day, where you can indicate with "Yes" or "No" if an hour corresponds with a working interval. The order and definition of working hour intervals can't be changed. In the exact same way you identify working days.  
Holidays can be added by appending dates in whatever order you like to the "Holidays" list.

## The excel file MUST comply to one of the following formats:

* ### Basic
[Basic Version](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/administration/1_Project%20data%20input%20sheet.xlsx)

* ### Extended
[Extended Version](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/administration/2_Project%20data%20input%20sheet_extended.xlsx)



## For more information about these formats:
* ### Basic
[Basic Version](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/administration/1_Guideline%20for%20project%20data%20input.docx)

* ### Extended
[Extended Version](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/administration/2_Project%20data%20input%20sheet_extended.xlsx)

**NOTE: Since there was no other choice than writing static code, it is very important that these formats are followed!**