### Description

This is the get user method, this method will fetch the user info from the server. This method will take a 'user' for the user to search the user info for. Please note that this method may only be called after logging in with the [login method](https://github.com/Chillandchat/cli/wiki/Login-method).

### Example

```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();

bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot
      .getUser("<USERNAME>")
      .then((userInfo) => {
        // On success
      })
      .catch((err) => {
        // On error
      });
  })
  .catch((err) => {
    // On error
  });
```
