# Command Guidelines

#### Use the [`SwitchbladeEmbed`](https://github.com/SwitchbladeBot/switchblade/blob/master/src/structures/SwitchbladeEmbed.js) class for generating embeds.
```js
channel.send(
  new SwitchbladeEmbed(message.author)
    .setDescription('This is an embed!')
)
```
#### Always use the default embed color (automatically provided by `SwitchbladeEmbed`).

***

#### Use `async` and `await` instead of `.then()` whenever possible. Example:

```js
const snekfetch = require('snekfetch')
const { body } = await snekfetch.get('https://api.switchblade.xyz/test')
channel.send(body.message)
```