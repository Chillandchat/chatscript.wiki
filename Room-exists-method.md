### Description

This is the room exists method this method will check if the room exists, hence the name. This method will take a 'room' argument for the room to check. This method will return a boolean value on success and an error message on error. Please note that this method would only work if the user is logged in.

### Example

```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();

bot.login("<USERNAME>", "<PASSWORD>").then(() => {
     bot.roomExists("<ROOM>").then((exists) => {
          if (exists) // On room exists.
          else // On room does not exist.
     }).catch((err) => {
          // On error
     });
}).catch((err) => {
     // On error
});
```
