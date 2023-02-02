### Description
This is the post command, this command is used for sending a ```http``` post request to a remote server. The first argument is the URL to send the request to. The second argument is the data in an ```object``` format, more information about the object command can be found [here](https://github.com/Chillandchat/cli/wiki/Chill&chat-CLI-objects-and-object-command). And finally, the final argument is the variable to return the data into. If you did not understand what I just said, here's an example!!

### Example
```
$OBJ_VARIABLE = (object (key: "<VALUE>";));
$OBJ_RETURN_VALUE = (post "<URL>" $OBJ_VARIABLE);
```