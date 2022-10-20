### Description
This is the join room method, this method will make the bot join the selected room provided in the arguments. This method takes a 'roomId' argument for the id of the room to join and a 'roomPassword' argument for the unencrypted password of the room(can also take null in public rooms).

### Example
```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();

bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.joinRoom("<ROOM_ID>", "<ROOM_PASSWORD>").then(() => {
      // On success
    }).catch((err) => {
      // On error
    });
  })
  .catch((err) => {
    // On error
  });
```