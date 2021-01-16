Like any application there is a configuration object to be ingested. Ours in this instance is one represented in JSON, and is available in from the project root as `config.json`.

```json
{
  "prefix": "~",
  "keys": {
    "discord": {
      "id": "discord-client-id"
    },
    "twitch": {
      "id": "twitch-client-id"
    }
  },
  "users": {
    "twitch": [ "twitch-username" ]
  },
  "presence": "discord-presence-object"
}
```

The `discord-client-id` can be obtained from discord's [developer portal](https://discord.com/developers/applications), create and application with them after logging in, you should see the client id on application's main dashboard page. `twitch-client-id` is a similar story just [here](https://dev.twitch.tv/) instead. There are plenty of guides on the net on how to obtain both of these values. The `prefix` is the default prefix to a command the bot will look for within attached guilds (servers) on startup. Our array of `users` are watched by default for go live status, and finally the `presence` object stores data for rich presence type functionality.