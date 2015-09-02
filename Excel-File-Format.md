## Reference Excel file formats
To be able to successfully convert Excel files with PMConverter you need to comply with a fixed format.
For this we received the reference file listed below from our project leader.  
In general, PMConverter complies with thisformat and only reads the data fields indicated as input.
However, some extra guidelines were created during the development of the tool. The most important ones are listed in the section below.  

Note: Some alterations were made in these Excel files in order to illustrate some concepts in the accompanying  Guideline file. This means that some derived fields are not up-to-date.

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
Therefore in the Excel format these numbers are read by PMConverter to generate the correct project tree. So the user is responsible of maintaining the correctness of it, while the order of activities in the Excel table does not matter.  
However, the column is indicated as additional input. So you can leave it totally blanc or leave some fields open. In these cases in which this WBS is not available, PMConverter builds a new one based on the order of the activities in the Excel table. The newly created WBS consists in general of 1 level of work packages and each work package contains all activities in the table below its definition and before the next work package definition.

* **Important:** Because the WBS field is additional input, it is chosen to identify workpackages and activities based on the field "variable cost". A work package should have this field empty, while for an activity this field should contain a number. (default: 0)

* Fixed resource assignments of consumable resources are supported by appending an "F" to the resource demand number. This means that fixed resource assignments always need to be written in the long form. For example to indicate the fixed assignment of 2.5 units of "testConsumable": "testConsumable[2.5F #-1]".  The digit after the "#" signs signifies the availability of that resource, which in the case of consumable resources is infinite. The availability number in resource assignments is not read.  

* In the tracking period tabs we made the "PRC dev" column also an input column, because only in that way you can change the remaining cost w.r.t. the planned remaining cost. If it is not given, it is assumed to be zero.

* The _Agenda_ sheet contains a list of all hours in a day, where you can indicate with "Yes" or "No" if an hour corresponds with a working interval. The order and definition of working hour intervals can't be changed. In the exact same way you identify working days.  
Holidays can be added by appending dates in whatever order you like to the "Holidays" list.

* In the baseline schedule the _baseline end date_ is an alternative input for the _baseline duration_. This means that when you leave the _baseline duration_ field open, PMConverter will try to use the corresponding _baseline end date_ to determine the _baseline duration_. In exactly the same way the _activity cost/hour_ is an alternative input for the _activity variable cost_.

* PMConverter only works with times rounded to the hour. So any minutes added to a timestamp will be rounded to the nearest hour.

## The excel file MUST comply the following format:
[Excel Reference input File](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/administration/1_Project%20data%20input%20sheet.xlsx)

## For more information about these formats:
[Format Manual](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/administration/1_Guideline%20for%20project%20data%20input.docx)

**NOTE: Since there was no other choice than writing static code, it is very important that these formats are followed!**