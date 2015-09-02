**Note:** This page is not fully up to date anymore with the latest code.

## Class Diagram

![PMConverter Class Diagram](https://github.com/ghbonne/PMConverter/raw/master/PMConverter/architecture/klassen.jpg)

In the Class Diagram, 5 big components can be distinguished:
* **View**: the GUI for the user to work with.
* **Processor**:  stores lists of all implementations of _Visualisation_ and _FileParser_ in order to dynamically populate the _View_ and implements the logic for generating visualisations.
* **FileParser**: interface that converts a file to a _ProjectObject_ and vice versa. Two implemented classes are _XMLParser_ (for ProTrack XML files) and _XLSXParser_ (for Excel files).
* **ProjectObject**: object that holds all information about a project needed to perform baseline scheduling with risk analysis and project control.
* **Visualisation**: interface for a two-dimensional visualisation (in Excel files).

![PMConverter Datastructure](https://github.com/ghbonne/PMConverter/raw/master/PMConverter/architecture/datastructurr.jpg)

The _ProjectObject_ is composed out of several other objects:
* **Activity**: the main object a project is constituted of.
* **Resource**: for certain _Activities_, resources (such as employees) are needed.
* **Baseline Schedule Record**: for every _Activity_ , the estimated timing, costs, etc. are described.
* **Risk Analysis Record**: again, for every _Activity_, an estimate of the corresponding risk is stored.
* **Activity Tracking Record**: update about the status of an _Activity_ concerning its actual start, actual duration, actual cost, percentage completed, etc.
* **Tracking Period**: bundles some _Activity Tracking Records_ in time.

## Sequence Diagrams

### Generate the user interface for conversion
![](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/architecture/PMConverter_seq01.jpg)

When the user starts the application, all implemented classes of the interface _FileParser_ are created, added to a list and stored in the _Processor_. Then the GUI can be populated by all possible choices for conversion.

### User performs a conversion
![](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/architecture/PMConverter_seq02.jpg)

When the user wants to perform a conversion, the file is first converted to a _ProjectObject_ and stored in the _Processor_ (it could be used later for visualizing data). 
The _Processor_ then determines what options the user has for the chosen output file format and presents them via _UIView_.
When the output file format is an .xlsx file, the user can choose to export the basic or extended view and can add visualizations. When the user adds a specific visualization, an object of that type of visualization with all necessary data and settings is created and stored in a list in _Processor_. When the user modifies the settings of an existing visualization, _Processor_ carries them out in the corresponding visualization object.
Finally the user determines to finish the conversion. As a result the _Processor_ asks _XLSXParser_ to write the _ProjectObject_ and all visualization objects in its list to the desired file.
A confirmation is shown to the user from _XLSXParser_ that the conversion was successful.

# Sources

**Translator pattern** for easy addition of new data formats: [http://www.iro.umontreal.ca/~keller/Layla/translator.pdf](http://www.iro.umontreal.ca/~keller/Layla/translator.pdf)

**Factory pattern** for easy addition of new visualisations: [http://en.wikipedia.org/wiki/Factory_method_pattern](http://en.wikipedia.org/wiki/Factory_method_pattern)