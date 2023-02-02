### Description
This is the post command, this command is used for sending a ```http``` post request to a remote server. The first argument is the URL to send the request to. The second argument is the data in an ```object``` format, more information about the object command can be found [here](https://github.com/Chillandchat/cli/wiki/Chill&chat-CLI-objects-and-object-command). And finally, the final argument is the variable to return the data into. If you did not understand what I just said, here's an example!!

### What is post?!?!?!?!
```POST``` is a method of communicating with a remote server, another method of communicating with a remote server on ```REST``` can be ```GET```. For more information regrading ```POST```or ```GET``` methods you can checkout [this](https://www.w3schools.com/tags/ref_httpmethods.asp) post!

### Example
```
$OBJ_VARIABLE = (object (key: "<VALUE>";));
$OBJ_RETURN_VALUE = (post "<URL>" $OBJ_VARIABLE);
```