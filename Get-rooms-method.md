### Description

This is the get rooms method, as the name suggests this method will fetch all the rooms the user is in. Or let's say bot. Anyhow, this method will not take any arguments as the user name is already provided in the login.

### Example

```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.getRooms().then((roomList) => {
      // On success
    }).catch((err) => {
      // On error
    })
  }).catch((err) => {
    // On error
  });
```
