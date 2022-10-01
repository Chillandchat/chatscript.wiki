### Description
This is the remove room method, as the name suggests this method will remove a room from the bot account. This method will take a 'room' argument for the room to remove from the bot. Beware that once you remove a room you will not be able to send messages in that room. Unless you join again.

### Example
```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.removeRoom("<ROOM>").then(() => {
      // On success
    }).catch((err) => {
      // On error
    })

  }).catch((err) => {
    // On error
  });
```