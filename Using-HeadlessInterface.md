# What is HeadlessInterface
Headless interface is a Neos.js plugin that wraps around the Headless Client, Giving you a promise based stdin/stdout and some support functions

```js
const HeadlessInterface = require("@bombitmanbomb/neosjs/Plugins/HeadlessInterface")
const Server = new HeadlessInterface("C:path/to/headless/folder"); // Requires having Mono on Linux
Server.Send("invite bombitmanbomb").then((response)=>console.log(response)) // "Invite Sent!"
```