# Bits and pieces of ZZveenus source code

This repo is a partial, standalone release of two modules from my Discord bot, **ZZveenus**: moderation commands and sticky roles. The rest of the bot (economy, leveling, web dashboard, appeals, subscriptions, etc.) is private and not included here — this is just the glue needed to run these two pieces on their own.

in the **Releases** tab, download **Packaged.zip** it includes everything you need. All else files in the **Releases** tab is just the zip opened up and uploaded one by one.  

## What's included

- **`moderation.js`** — slash commands: `/mute`, `/unmute`, `/kick`, `/ban`, `/unban`, `/purge`, `/slowmode`
- **`sticky-roles.js`** — re-applies a member's roles when they rejoin after leaving, with a configurable delay and cache warmup
- **`index.js`** — a minimal bot entry point that wires the two modules together
- **`config.js`** — a simple JSON-file-backed store for per-guild settings and sticky role data (replaces the private bot's real database layer)

## Requirements

- Node.js 18+
- A Discord bot application ([discord.com/developers/applications](https://discord.com/developers/applications))

## Setup

1. Clone the repo and install dependencies:
   ```
   npm install
   ```

2. Rename the env file:
   ```
   ren .env.example .env
   ```
   then open .env in notepad or whatever text editor.
   
   You'll need:
   - `DISCORD_TOKEN` — your bot's token, from the Bot tab of your application
   - `DISCORD_CLIENT_ID` — your application's client ID, from the General Information tab

3. Invite the bot to your server with these scopes/permissions:
   - Scopes: `bot`, `applications.commands`
   - Permissions: Timeout Members, Kick Members, Ban Members, Manage Messages, Manage Channels, Manage Roles

4. Enable the **Server Members Intent** for your bot in the Discord Developer Portal (Bot tab) — sticky roles needs it to track who leaves and rejoins.

5. Run the bot:
   ```
   npm start
   ```

Slash commands register automatically on startup.

## Enabling sticky roles per server

Sticky roles is **off by default**. This repo doesn't include the private bot's settings commands/dashboard, so to turn it on for a server, edit `data/config.json` after the bot has run once and created it:

```json
{
  "YOUR_GUILD_ID": {
    "stickyRoles": { "enabled": true }
  }
}
```

Restart the bot after editing.

## Notes

- Data is stored locally in `data/config.json` and `data/sticky-roles.json`. Nothing is sent anywhere else.
- This is a stripped-down integration layer, not the full ZZveenus bot — permission checks, error handling, and the moderation/sticky-roles logic itself are the real thing, but everything around it has been simplified for a clean standalone setup.
