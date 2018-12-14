### Specify a File

When starting AlphaPlot from the command prompt, you can supply the name of a project file:


alphaplot file_name.aproj
Other file format are also accepted: .aproj.gz zlib compressed projects.

The name can also refer to an ASCII file:


alphaplot ASCII_file_name
In this latter case a new "untitled" project will be created, containing a spreadsheet with the ASCII data in the file and a 2D plot of all columns as a function of the first column in the file. You must take care of the format of the ASCII file because it will be read with the current values of the Set Import Options... command dialog. These default values are:

the default field separator is ; but it can be changed in the Preferences... command dialog,

all lines are read,

the first line is used to name the columns,

the spaces at the end of the lines are not removed,

the spaces are not simplified.

### Command Line Options

Valid options are:

-h or --help: show command line options

-l=XX or --lang=XX: start AlphaPlot in language XX ('en', 'fr', 'de', ...)

-m or --manual: show AlphaPlot manual in a standalone window

-v or --version: print AlphaPlot version and release date