### Description
This is the delete message method. This method will delete a message from the selected room, hence its name. This method will take an 'id' argument for the id of the message to delete and a 'room' argument for the room of the message to delete.

### Example
```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();

bot.deleteMessage("<MESSGAE_ID>", "<ROOM>").then(() => {
     // On success
}).catch((err) => {
     // On error
});
```