### Description
Variables are an important building block in any programming language, in the Chill&chat CLI you can declare or modify one using the ```set``` command, or the reduced syntax. Here is an example below.

### Example
Set command:
```
set $VARIABLE_NAME "<VALUE>";
```

The set command takes 2 arguments, a name and a value. In this case the variable ```$VARIABLE_NAME``` has the value of ```<VALUE>```.

Reduced syntax:
```
$VARIABLE_NAME = "<VALUE>";
```
This reduced syntax simplifies the set command into a simple assignment operator just like js or something else.

### Variable naming guidelines
It is recommended to name variables in uppercase and separate words with underscores. But however all variable names **MUST** start with a dollar sign! Any variables created without a dollar sign will **NOT** be accepted. 

#### Data types
The Chill&chat CLI language is a very dynamic typed language, it only contains a function type, an object type and a regular type. An object type can be assigned by prefixing the variable with ```OBJ``` followed by the name, and a function can be declared by prefixing it with ```FUNC``` followed by a name. Finally, a regular data type can be declared by not having a prefix.

#### Note 
No matter the data type, you must have a dollar sign at the start the indicate it is a variable.

### Return data
Some commands such as the get messages command will return some data. You can assign the return data to the variable by using a pair of brackets, followed by the commands with the arguments. The code will run and return it to the assigned variable.

### Example 
```
$VARIABLE = (command "<ARGUMENT>");
```