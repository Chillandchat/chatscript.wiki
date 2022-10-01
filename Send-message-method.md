### Description
This is the send message method, this method will send a message in the selected room. This method will take a 'content' argument for the text to display and a 'room' argument for the room to send the message in. 

### Example
```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.setMessage("<CONTENT>", "<ROOM>").then(() => {
      // On success
    }).catch((err) => {
      // On error
    })

  }).catch((err) => {
    // On error
  });
```