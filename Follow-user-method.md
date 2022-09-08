### Description

This is the follow user method, this method will make the bot follow a user provided in the argument. This method will take a 'targetUser' argument for the user to follow. You may only call this method after logging in as you need an account to follow the user.

### Example

```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>")
  .then(() => {
    bot.followUser("<TARGET_USER>").then(() => {
        // On success
      }).catch((err) => {
        // On error
      })
      .catch((err) => {
        // On error
      });
  });
```
