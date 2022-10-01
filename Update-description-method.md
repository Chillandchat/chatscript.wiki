### Description 
This is the update description method, this method will update the bot's displayed description. This method will only take a 'description' argument for replacing the new description.

### Example
```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.updateDescription("<DESCRIPTION>").then(() => {
      // On success
    }).catch((err) => {
      // On error
    })

  }).catch((err) => {
    // On error
  });
```