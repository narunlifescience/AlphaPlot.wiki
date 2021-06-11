My desk

# For next release (v1.012)
* use qt functions for zlib -> (Fixed)
* add margin adjustments for layouts -> (Fixed)
* Ability to customize histogram (bin etc..) -> (Fixed)
* Add brush pattern selection(Plot2D) -> (Fixed)
* better layout management system (2D Plot) -> (fixed)
* template loading & saving -> (fixed)
* implement drag n drop -> project explorer -> (fixed)
* 2D axis ending color change with axis stroke color change -> (changes with subtick color) -> (fixed)
* fix vector plots(the arrows may not be correctly drawn) -> (fixed)
* drag should be only allowed for graphs if the data containers are dragged; otherwise opening the project file will crash -> (fixed)
* Legend title save not implemented -> (fixed)
* property browser canvas right-click swap layout option -> (fixed)
* open image opens the image in graph 2d canvas but save not implemented
* plot a graph and change x or y axis to a different data type (this will mess up the graph)
* selected window glow effect settings in preferences -> (fixed)
* Preferences/settings window complete redesign & fix the broken bit -> (fixing in progress)
* implement saving 3Dplots to .aproj file
* fix date time selection in Tables
* make the entire font, color property row clickable instead of a button at the end
* make image item resizeable (plot2D)
* Ability to add an image as backgrounds (plot2D)
* Edit Data in property editor -> depends (Plot2D, 3D)
* make function editable (Plot2D, 3D)
* multi-peak fitting can be handled better(Plot2D)
* data change update for nonmodel data(3D Plot)
* box whisker, ability to show all points(2D Plot)
* fix legend item order based on the graph layer order
* Function plot line unable to set properties (color, style) -> (unable to reproduce in kde)
* QWindow embedded into QWidget not behaving properly (probably an issue with Qt)
* stacked and grouped bars should come as child elements to a root stacked bar/grouped bar -> (this will create probems with layer swap)

# Notes for me to fix
* style change issue -> (Fixed)
* reload icons during a color sheme change -> (Fixed)
* correct add layer button on the graph to act correctly -> (Fixed)
* show hide floating button at times can disappear -> (Fixed)
* Add remove layer button on graph may not behave properly (fixed)
* explorer, log & console window QCheckbox <=> QDockWindow close sync -> (Fixed)
* open .aproj by double clicking the file (fixed)
* open .aproj by command line (fixed)
* properties from window titlebar context menu -> crash -> (Fixed)
* disable windows geometry set below minimum height & width (Fixed)
* Table sidebar expand collapse ->position correctly when scroll-bar appears & disappears -> (Fixed) 