AlphaPlot supports ECMAScript like dynamic scripting language, as defined in standard [ECMA-262](http://www.ecma-international.org/publications/standards/Ecma-262.htm). Microsoft's JScript, and Netscape's JavaScript are also based on the ECMAScript standard. For an overview of ECMAScript, see the [ECMAScript reference](http://doc.qt.io/qt-5/ecmascript.html). If you are not familiar with the ECMAScript language, there are several existing tutorials and books that cover this subject, such as [JavaScript: The Definitive Guide](http://shop.oreilly.com/product/9780596805531.do).

AlphaPlot scripting console acts as a command-line interpreter where you can directly enter commands & press return key to execute the code..

![](http://s31.postimg.org/6wblqejzv/scripting.png)

# Console Functions (not part of ECMAScript)

# attachDebugger(bool)
The debugger enables the application user to inspect the state of the script environment and control script execution. you can enable debugging mode at any point by issuing attachDebugger(true) and return to normal running mode by issuing attachDebugger(false).

#  clear()
Clears the complete contents of the scripting console and leave only a user prompt.

# collectGarbage()
The garbage collector will attempt to reclaim memory by locating and disposing of objects that are no longer reachable in the script environment. Normally you don't need to call this function; the garbage collector will automatically be invoked when the AlphaPlot decides that it's wise to do so. It is recommended to run this manually when you are done with large data objects.

# print(argument1, argument2, ...)
prints the arguments to the console as formatted in the function.
Note: if the console is in debugger mode all the print function output will be redirected to debugger console
