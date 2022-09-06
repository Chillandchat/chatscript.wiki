This is the sign-out method, as the name suggests this method will sign the bot out and terminate the program. This method takes 0 arguments.

Easy as heck!

### Example

```js
import ChillAndChatBotInstance from "./path-to-build/index.js";

const bot = new ChillAndChatBotInstance();

bot
  .login("<USERNAME>", "<PASSWORD>")
  .then(() => {
    bot.signOut();
  })
  .catch((err) => {
    // On error
  });
```
