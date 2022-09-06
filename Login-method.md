### Description

This is the login method, this method will authenticate the bot in the code. This method will take a 'username' argument for the username and a 'password' argument for the password of the bot. Please note that you can only login into BOT accounts you may not log in to normal user accounts on the CLI.

### Example

```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();

bot
  .login("<USERNAME>", "<PASSWORD>")
  .then(() => {
    // On success.
  })
  .catch((err) => {
    // On error
  });
```
