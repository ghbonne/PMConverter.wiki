## Running the executable
To run PMConverter out-of-the-box, unzip the released [PMConverter.zip](https://github.com/ghbonne/PMConverter/blob/master/PMConverter/Executables/PMConverter.zip?raw=true) and run _PMConverter.exe_.

## Running the source code

If you want to run PMConverter from the source code, you need download the latests source code from the [master branch](https://github.com/ghbonne/PMConverter/tree/master/PMConverter) and set up the correct environment.

### Python 3.4

1. Download and run the installer [Python](https://www.python.org/downloads/release/python-340/)
2. Make sure the PYTHONPATH environment variable is set correctly (go to My Computer -> Properties -> Advanced System Settings -> Environment Variables and add PYTHONPATH with the location of python), else you will not be able to use the python command on the command line (except in the python directory)

### Openpyxl

1. Download the library [OpenPyxl](https://pypi.python.org/pypi/openpyxl)
2. Open cmd and cd to the directory where you saved the download
3. run `python setup.py install`

### XlsxWriter

Go to [Xlsxwriter](http://xlsxwriter.readthedocs.org/en/latest/getting_started.html) and follow one of their installation guides

### PyQt4

1. Download the library [PyQt4](http://www.riverbankcomputing.co.uk/software/pyqt/download)
2. Run pyqt.exe and follow the installation steps

### Run the program

1. Install an IDE (e.g. PyCharm), import our project and execute pmconverter.py (easiest but longest way) or
2. `python path_to_pmconverter.py` on the command line