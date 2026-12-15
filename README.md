# CoreAPP

CoreAPP is the PowerCoreSMP Discord bot. It provides server information, player-guide links, announcements, and a Minecraft application workflow with staff review and optional RCON whitelist integration.

## Requirements

- Node.js 18 or newer
- A Discord application and bot token
- A Discord server where the bot has the required permissions
- Minecraft server RCON enabled if you want automatic whitelist management

## Setup

1. Clone the repository.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env`.
4. Fill in the Discord, role, channel, Minecraft server, and RCON values that your deployment uses.
5. Register the slash commands:

   ```bash
   npm run deploy
   ```

6. Start the bot:

   ```bash
   npm start
   ```

Keep `.env` private. Never commit bot tokens, RCON passwords, or other credentials.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `BOT_TOKEN` | Discord bot token |
| `CLIENT_ID` | Discord application ID used for command registration |
| `GUILD_ID` | Discord server ID used for guild command registration and role updates |
| `BLACKLISTED_ROLE_ID` | Role assigned to members when they join and removed after an approved application |
| `MEMBERS_ROLE_ID` | Role granted after an application is approved |
| `APPLICATION_CHANNEL_ID` | Channel where staff application notifications are posted |
| `OWNER_ID` | Discord user ID for application notifications |
| `MC_SERVER_IP` | Minecraft server address shown to players |
| `RCON_HOST` | Minecraft server RCON host |
| `RCON_PORT` | Minecraft server RCON port (defaults to `25575`) |
| `RCON_PASSWORD` | Minecraft server RCON password |

RCON settings are needed for automatic whitelist actions. The bot can still start without RCON configured, but whitelist commands will not be sent.

## Commands

| Command | Description |
| --- | --- |
| `/announce` | Post an announcement, optionally pinging a role |
| `/apply` | Post the PowerCoreSMP application panel (administrator only) |
| `/guide` | Link players to the PowerCoreSMP guide |
| `/serverip` | Show the Minecraft server address |

## Project structure

```text
CoreAPP/
├── src/
│   ├── commands/       # Slash command modules
│   ├── handlers/       # Button, modal, and application workflows
│   ├── deploy-commands.js
│   └── index.js        # Bot entry point
├── .env.example        # Safe environment-variable template
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Notes

- Application open/closed state is held in memory and resets to open when the bot restarts.
- The bot needs the appropriate Discord intents and permissions for member events, role management, messages, and application review.
- Configure RCON securely and restrict its network access to trusted systems.
