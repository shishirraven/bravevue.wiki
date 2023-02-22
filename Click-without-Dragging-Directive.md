# Click without Dragging Directive. 
This directive enables you to capture click when you are not dragging. 

## How to use. 

### Step 1 - Import 

```
import draglessClick from '../directives/draglessClick.js';
```

### Step 2 - Declare Directive. 

```
directives: { onlyclicknotdrag },
```

### Step 3 Using on Component, here we are Calling the component. 
```
v-draglessClick="clickMe"
```

Note if you want to call a function with the argument you can call it as follows. 
```
v-draglessClick="[function,arg1,arg2,...]"
```


