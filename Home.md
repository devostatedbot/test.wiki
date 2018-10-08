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
![Go to the Object that you want to remove.](http://thatnwp.com/AFX/Depth1.png)

### 2. Enable and Preview Depth Stream

Commands:
```
 mirv_streams add depth myDepth

 mirv_streams preview myDepth
```
![Enable and Preview Depth Stream.](http://thatnwp.com/AFX/Depth22.png)

### 3. Enable Picker

Commands:
```
mirv_streams edit myDepth picker
```
![Enable Picker](http://thatnwp.com/AFX/Depth3.png)

### 4. Use the Picker

We basically search for the object by answering the question "Do you see it?".
The object or it's material mostlikely won't be found by the first try. 
* 1 = Visible
* 0 = NOT Visible

Commands
```
mirv_streams edit myDepth picker mat 1

mirv_streams edit myDepth picker mat 0
```

