### Description

This is the create room method, as the name suggests this method will create a room. This method takes a 'name' argument for the room's name , a public' argument for if the room is public and a 'password' argument for the password of the room.

### Example

```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();

bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.createRoom("<NAME>", "<PASSWORD>", false);
  })
  .catch((err) => {
    // On error
  });
```
