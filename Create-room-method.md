### Description

This is the create room method, as the name suggests this method will create a room. This method takes a 'name' argument for the room's name and a 'password' argument for the password of the room.

### Example

```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();

bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.createRoom("<NAME>", "<PASSWORD>");
  })
  .catch((err) => {
    // On error
  });
```
