My desk

# For next release (v1.012)
* use qt functions for zlib -> (Fixed)
* add margin adjustments for layouts -> (Fixed)
* QWindow embedded into QWidget not behaving properly (probably an issue with Qt)
* Function plot line unable to set properties (color, style) -> (unable to reproduce in kde)
* implement drag n drop -> project explorer -> (fixed)
* 2D axis ending color change with axis stroke color change -> (changes with subtick color) -> (fixed)
* Preferences/settings window complete redesign & fix the broken bit
* implement saving 3Dplots to .aproj file
* fix date time selection in Tables
* make the entire font, color property row clickable instead of a button at the end
* make image item resizeable (plot2D)
* Ability to add an image as backgrounds (plot2D)
* fix vector plots(the arrows may not be correctly drawn)
* Ability to customize histogram (bin etc..) (Fixed) [loading crash issue still exist]
* Add brush pattern selection(Plot2D) -> (Fixed)
* Edit Data in property editor -> depends (Plot2D, 3D)
* make function editable (Plot2D, 3D)
* multi-peak fitting can be handled better(Plot2D)
* template loading & saving -> (fixed)
* data change update for nonmodel data(3D Plot)
* better layout management system (2D Plot) -> (fixed)
* box whisker, ability to show all points(2D Plot)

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