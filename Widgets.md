Widgets are graphical components that use the FRP engine to provide inputs/outputs they attach to behaviors.

## Scope
A global scope passed into the widgets, this should extend [recoil.ui.WidgetScope](https://github.com/evaks/recoil/blob/master/src/ui/widgetscope.js) which contains the FRP engine and a DomObjserver  
## attach*
This is how you associate data with a widgets
```javascript
var valB = frp.createB(1);
widget.attach(valB);
```
### attachStruct
A more generic method of passing in values and meta data
```javascript
var valB = frp.createB(1);
widget.attachStruct({value: valB, min: 1});
```
or
```javascript
var valB = frp.createB({value:1, min: 3});
widget.attachStruct(valB);
```


## getComponent
Currently all widgets use ``goog.ui.Component`` contain there data you can call ``widget.getComponent().render(el)`` to put the widget on the screen. Although I started with these I think that this does not give much advantage over simply returning a normal DOM element.

## flattern 
This is an implementation marker to allow widgets to attach to behaviors with widgets in them.