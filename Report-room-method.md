### Description
This is the report room method, this method does what it says. It will just simply report the selected room to the Chill&chat team. This method will take a 'room' argument for the room to report.

Please note that once you report the room we will get notified and bots who spam report will be blocked/banned FOREVER.

### Example
```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>")
  .then(() => {
    bot.reportRoom("<ROOM>").then(() => {
      // On success
    }).catch((err) => {
      // On error
    })

  }).catch((err) => {
    // On error
  });
```