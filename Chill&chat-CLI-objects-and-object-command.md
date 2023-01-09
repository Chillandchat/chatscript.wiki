### Description
This is the object command, this command will mark a variable as an object and add object attributes to it. This command will take the object in argument 1 and the variable to assign it to in argument 2.

### What are objects??
Objects are a type of data that can have many attributes on it along with a value. This is very helpful when dealing with users or other types of complex data with relationships. These are similar to the objects in JS/TS or structs in C/C++

### Note
Please note that all objects **MUST** have the ```OBJ``` prefix attached to identify it as an object(As mentioned [here](https://github.com/Chillandchat/cli/wiki/Variables-and-set-command)), or else it will not work.

### Example
```
$OBJ_VARIABLE = (object (key: "<VALUE>";));
```