### Description
This is the on-message method/event listener. As the name suggests this method will listen and run a function whenever a message is sent. This method will take a 'room' argument for the room to listen in and an 'event' function argument for a void function with a parameter passing the message data. Maybe this did not make sense, so here is an example!

### Example
```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();
bot
  .login("<USERNAME>", "<PASSWORD>", "<KEY>")
  .then(() => {
    bot.onMessage("<ROOM>", (message) => {
      //On message
    })

  }).catch((err) => {
    // On error
  });
```