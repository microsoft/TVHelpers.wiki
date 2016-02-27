Provides automatic focus handling. 

###Methods   
**findNextFocusElement(direction, options)**   
Programmatically determines the next element that should receive input focus without moving focus.  

direction  
_Type_ string   
Specifies the direction to move focus. The value can be one of the following strings:  
* "left"
* "right"
* "up"
* "down"

options
_Type_ Object   
An object with the following properties:
* 

**moveFocus(direction, options)**   
The same as findNextFocusElement except it also sets focus.  

direction  
See findNextFocusElement  

options  
See findNextFocusElement  

Expand imageProperties






Name

Description

focusRoot Root element for automatic focus handling. Descendants of the focus root are the only elements considered for automatic focus navigation.  

Expand imageEvents






Name

Description

focuschanging Occurs when the automatic focus algorithm  
