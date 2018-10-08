This command accesses the HLAE / AfxHookSource streams system.

# Supported Games

* Counter-Strike: Global Offensive

# Commands

```
 mirv_streams add depth myDepth

 mirv_streams preview myDepth

 mirv_streams edit myDepth picker

 mirv_streams edit myDepth picker mat 1

 mirv_streams edit myDepth picker mat 0

 mirv_streams edit myDepth picker print

 mirv_streams edit myDepth picker stop

 mirv_streams edit myDepth actionFilter add "effects/trainsky" noDraw
```

# Example

We'll remove the Volumetric Lighting at Toxic on de_Cache from the Depth Passes as an example.

### 1. Go to the Object that you want to remove.
![Go to the Object that you want to remove.](http://thatnwp.com/AFX/Depth11.png)

### 2. Enable and Preview Depth Stream

Commands (in order):
```
 mirv_streams add depth myDepth

 mirv_streams preview myDepth
```
![Enable and Preview Depth Stream.](http://thatnwp.com/AFX/Depth12.png)

### 3. Enable Picker

Commands:
```
mirv_streams edit myDepth picker
```
![Enable Picker](http://thatnwp.com/AFX/Depth123.png)

### 4. Use the Picker

We basically search for the Volumetric Lighting by answering the question "Do you see it?".
The Volumetric Lighting mostlikely won't be found by the first try. A red "Material Determined" message will be in your console when the Picker found it. After that you can stop the Picker.
* 1 = Visible
* 0 = NOT Visible

Commands (in order):
```
mirv_streams edit myDepth picker mat 1

mirv_streams edit myDepth picker mat 0

mirv_streams edit myDepth picker stop
```

## GIF EINFÜGEN

### 5. Material Name
The name of the material will be found a few lines over the red "Material Determined" message.
In our example it's "effects/trainsky"
![Material Name](http://thatnwp.com/AFX/Depth15.png)

### 6. Add an Action Filter.
The Action Filter will make the Material of the Volumetric Lighting invisible on the Depth Stream.
Every other Stream won't be effected by it.

So we use our command and Copy/Paste or write the name of the material like in the example command.

Commands:
```
mirv_streams edit myDepth actionFilter add "effects/trainsky" noDraw
```
![Add an Action Filter.](http://thatnwp.com/AFX/Depth16.png)