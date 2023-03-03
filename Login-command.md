### Description
This is the login command, this command will log the bot into the Chill&Chat API to get access for the bot API. After logging in, you will get access to all protected commands such as: get-rooms or the on-message command. This command will use the username in parameter 1 and the password in parameter 2. Here is an example below

### Example 
```
login <USERNAME> <PASSWORD>;
``` 

### Security
Please note that the password and usernames should be 100% confidential, which means you must store them in a separate file that is out of the git working tree. Please see [this](https://git-scm.com/docs/gitignore#:~:text=A%20gitignore%20file%20specifies%20intentionally,gitignore%20file%20specifies%20a%20pattern.) article regarding the git ignore files. If anyone obtains access to your account, they can send messages and do actions under your name.

```
$USERNAME = (read "username.txt");
$PASSWORD = (read "password.txt");

login $USERNAME $PASSWORD;
```
