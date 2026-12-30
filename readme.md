# GalaxyBot Coding Challenge

A small Discord bot for managing incidents, written by [Ludo](https://github.com/Ludoo0) as a coding challenge for an application to the GalaxyBot team. The bot replies in German.

## Commands

| Command | What it does |
| --- | --- |
| `/incident create` | Create an incident |
| `/incident append` | Add a comment to an incident |
| `/incident close` | Close an incident |
| `/incidents` | List the open incidents |
| `/settings` | Set the incident role and channel |
| `/ping` | Check whether the bot is alive |

## Getting started

You need [Node.js](https://nodejs.org) 18 or newer and an application from the [Discord Developer Portal](https://discord.com/developers/applications).

```bash
git clone https://github.com/Ludoo0/GalaxyBot-Coding-Challenge.git
cd GalaxyBot-Coding-Challenge
npm install
```

Create a file named `.env` with your bot token:

```env
BOT_TOKEN=your_bot_token
```

Start the bot:

```bash
npm run dev
```

## License

[MIT](LICENSE)
