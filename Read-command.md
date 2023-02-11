### Description
This is the read command, this command will read the file from the directory in parameter one and return the contents of the file in parameter two. Please note that this command requires permission for the CLI to access your local file system, this may especially be true on MacOS!
If you did not understand, feel free to see the example below:

### Returning data into variables
If you skipped a few pages, you may wonder how we can return data from commands into variables. I have already mentioned how this worked in [this](https://github.com/Chillandchat/cli/wiki/Variables-and-set-command#return-data) wiki post.

### Example
```
$FILE_CONTENTS = (read "FILE_PATH");
```