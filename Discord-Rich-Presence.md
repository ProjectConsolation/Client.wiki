# Discord Rich Presence

Development status: this describes the local source integration, not a confirmed
nightly release. End-to-end testing with the rebuilt client is still required.

The client uses Discord's local Windows IPC connection for basic Rich Presence.
Run the Discord **desktop application** alongside the game. No bot, token, client
secret, OAuth redirect or additional runtime DLL is needed. Presence shows menu
status or the current map/gametype and elapsed client time. It does not share the
player's name, server address, XUID, party size or join secrets.

## Developer Portal setup

1. Open the [Developer Portal](https://discord.com/developers/applications) and
   select application `1469023860073693278`.
2. In **General Information**, set its name to **Project: Consolation**. Confirm
   that the **Application ID** matches the public ID above; this is also called
   the Client ID. Never put a client secret or bot token into the game.
3. Open **Rich Presence → Art Assets**, upload the project logo and save its key
   as `consolation` (lowercase). Discord recommends 1024×1024 artwork. The key,
   not a local image filename, is what the client sends.
4. Run Discord signed in. Enable activity sharing in Discord's activity privacy
   settings if you want other users to see it.
5. Rebuild/install the client, start the game yourself, then run
   `discordRpcStatus`. **activity acknowledged** means Discord accepted the
   activity; confirm its actual appearance from a profile/activity panel too.

The source integration and standalone transport tests do not constitute an
end-to-end game/Discord validation. Test menus, a map, map changes, Discord
restarts, opt-out and game exit before considering it release-validated.

## Configuration

All three dvars are saved:

| Dvar | Default | Purpose |
| --- | --- | --- |
| `cl_discordRichPresence` | `1` | `0` clears presence and disconnects; `1` enables it. |
| `cl_discordApplicationId` | `1469023860073693278` | Public application/client ID. Changes reconnect the IPC session. |
| `cl_discordImage` | `consolation` | Uploaded large-image asset key. Set to `""` to omit artwork. |

`discordRpcStatus` reports disconnected/disabled, Discord READY, activity
acknowledged, or Discord error. READY alone does not prove the activity was
accepted. Updates are throttled to at most once per 15 seconds. An unavailable
Discord client is retried every five seconds without blocking the game thread.

If text works but artwork is missing, check the uploaded key and try
`cl_discordImage ""` to isolate it. Allow time for Discord to propagate new
artwork. No presence is expected with the browser-only Discord client.

Protocol and setup references: [Discord RPC](https://docs.discord.com/developers/topics/rpc)
and [Setting Rich Presence](https://docs.discord.com/developers/discord-social-sdk/development-guides/setting-rich-presence).
