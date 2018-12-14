This document is a handbook for using AlphaPlot, a program for two- and three-dimensional graphical presentation of data sets and for data analysis.

This manual is organized in several chapters:

-The first one describes the main concepts and terms which are used in AlphaPlot.

- The second chapter is a tutorial on how to obtain plots from different data sets. It is the one you need to read first to understand the basics of AlphaPlot and to be able to draw plots.

- The three following chapters are descriptions of all the commands, buttons and dialogs used in AlphaPlot. These chapters are the reference manual of AlphaPlot.

- The two following chapters describe more deeply some specific possibilities of AlphaPlot, that is the statistical and mathematical analysis of data, and the scripting.

Legal notice: Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.1 or any later version published by the Free Software Foundation; with no Invariant Sections, with no Front-Cover Texts, and with no Back-Cover Texts.

# What is AlphaPlot?

AlphaPlot is a free cross-platform program for two- and three-dimensional graphical presentation of data sets and for data analysis. The plots can be produced from data sets stored in tables or from analytical functions.

The AlphaPlot project started as a fork of SciDAVis which is a fork of QtiPlot with the aim of introducing some changes in design as well as project structure. The QtiPlot development was initiated in 2004 by Ion Vasilief. He was the only programmer until May 2006 when Knut Franke and Tilman Hoener zu Siederdissen joined the project. Not much later, Roger Gadiou officially joined as the main documentation writer. In June 2007, insuperable disagreements among the developers lead to the fork and the creation of the SciDAVis project by Knut Franke and Tilman Hoener zu Siederdissen, soon followed by Roger Gadiou and later resurrected by Miquel Garriga, Arun Narayanankutty, Dmitriy Pozitron and Russell Standish. AlphaPlot was created as a fork to test new ideas with improved user interface, changing major underlying libraries and scripting capabilities with code modernisation(QT5) and to enhance plotting capabilities. The project is hosted at GitHub and Sourceforge.

AlphaPlot aims to be a tool for analysis and graphical representation of data, allowing powerfull mathematical treatment and visualization of scientific data while keeping a user-friendly graphical user interface. Another keypoint for the AlphaPlot project is to be a multi-system software, it should work on Windows, Linux, and OS-X systems.

AlphaPlot is a dynamic tool, the plots created from data sets and the spreadsheets owing the data are interconected. When the spreadsheets are modified, all the objects in the depending plots (curves, axes scales, legends) are automatically updated. For example, deleting a spreadsheet or only some columns will automatically remove all the corresponding curves from the depending plots.

All settings of a complete set of tables, matrix and plots can be saved in project files, having the extention ".aproj". These project files may be opened using the command line, or using the File menu, or by using the Open project icon from the File toolbar.

The plots can be exported to several graphic formats such as SVG, PDF, TIFF, JPEG or PNG and inserted as images in documents or presentations.

Data analysis operations (integration, interpolation, FFT, curve fitting, etc...) can be performed on the curves in a 2D plot via the Analysis menu. The results of all these operations are also stored in the project files. They can be visualized at any moment using the Results log command and can be deleted from the project file via the Clear Log Informations command.

When the application is launched, a new project file is created consisting of a grey main window (the workspace) which contains an empty table. In order to be operational, this workspace must be populated with tables storing data sets, either by creating empty tables first (New -> New Table command) and then filling them with data, or by importing ASCII files (Import ASCII -> Single File... command), which automatically creates new tables.

The user can easily navigate through the objects of a project file using the project explorer or the Windows menu. The project explorer also allows the user to perform various operations on the windows (tables and plots) in the workspace: hiding, minimazing, closing, renaming, printing, etc...