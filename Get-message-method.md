### Description

This is the get message method, this method will get all the messages in a selected room. As I briefly mentioned, this method will take a 'room' argument for the room to fetch the message from.

### Example

```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.getMessage("<ROOM>").then((messages) => {
      // On success
    }).catch((err) => {
      // On error
    })
  }).catch((err) => {
    // On error
  });
```
