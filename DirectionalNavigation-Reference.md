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
* focusRoot - An HTMLElement to use as the focus root so that only elements under the focus root are considered by the algorithm.
* historyRect - An object of the form:   
{  
top: <number>,  
left: <number>,  
bottom: <number>,  
right: <number>,  
width: <number>,  
height: <number>  
}  
This object represents the previous focus history and is used to give weight to certain elements over others.
* referenceElement - An HTMLElement that the algorithm will use as the currently focused element.
* referenceRect - An object of the form:   
{  
top: <number>,  
left: <number>,  
bottom: <number>,  
right: <number>,  
width: <number>,  
height: <number>  
}  
This object represents a fake element currently focused element.

**moveFocus(direction, options)**   
The same as findNextFocusElement except it also sets focus.  

direction  
See findNextFocusElement  

options  
See findNextFocusElement  

###Properties
**focusRoot**  
_Type_ HTMLElement   
Root element for automatic focus handling. Descendants of the focus root are the only elements considered for directional navigation.  

**keyCodeMap** 
_Type_  Object
An object containing 4 arrays, one for each direction: left, right, up, down. Each array has a set of keyCodes that will trigger a focus navigation.

Example:
`TVJS.DirectionalNavigation.keyCodeMap.left.push(65) // a `  
`TVJS.DirectionalNavigation.keyCodeMap.right.push(68) // d `  
`TVJS.DirectionalNavigation.keyCodeMap.up.push(87) // w `  
`TVJS.DirectionalNavigation.keyCodeMap.down.push(83) // s  `  

###Events
**focuschanging**  
Occurs when the automatic focus algorithm is about to set focus. You can call preventDefault() on the event object to stop the algorithm from settings focus. Or you can hook this event to execute custom code before focus gets set.