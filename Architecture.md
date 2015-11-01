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

# Sources

**Translator pattern** for easy addition of new data formats: [http://www.iro.umontreal.ca/~keller/Layla/translator.pdf](http://www.iro.umontreal.ca/~keller/Layla/translator.pdf)

**Factory pattern** for easy addition of new visualisations: [http://en.wikipedia.org/wiki/Factory_method_pattern](http://en.wikipedia.org/wiki/Factory_method_pattern)