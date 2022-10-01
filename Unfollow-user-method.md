### Description
This is the unfollow user method, this method will simply unfollow a user from another user. This method will take a 'user' argument for the user to unfollow.

### Exmaple
```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.unfollowUser("<USER>").then(() => {
      // On success
    }).catch((err) => {
      // On error
    })

  }).catch((err) => {
    // On error
  });
```