### Description
This is the get public room method, this method will return all the public rooms from the server in an array format.

EZ, 'e' and a 'z'!!

### Example
```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.getPublicRooms().then((rooms) => {
      console.log(rooms)
    }).catch((err) => {
      //On error
    })
  })
  .catch((err) => {
    // On error
  });
```