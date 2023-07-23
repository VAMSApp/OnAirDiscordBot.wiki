# Purpose
to show You how to give your newly registered Discord bot the requisite permissions and join it to Your server. The bot requires the 

## Permission Required
The discord bot requires the following permissions:
1. Send Messages
1. Manage Messages
1. Use Application Commands

## Scopes Required
The discord bot requires the following permission scopes:
1. bot
1. applications.commands

## Steps
For convenience, I have already created the join URL with the required permissions, just replace ###_REPLACE_WITH_DISCORD_BOT_CLIENT_ID### with your discord bot's Application ID in the below URL, and visit it.

`https://discord.com/oauth2/authorize?client_id=###_REPLACE_WITH_DISCORD_BOT_CLIENT_ID_###&permissions=2147493888&scope=bot%20applications.commands`
Visit the URL and pick the server which you want the bot to join

Otherwise,
In the Discord developers portal for Your Discord bot
1. click **Bot**
1. Under OAuth2 => General, define a new Redirect, set it as `http://localhost:3000/`
1. Under OAuth2 => URL Generator, Select the following scopes:
    1. applications.commands
    1. bot
        1. Send Messages
        1. Manage Messages
        1. Use Slash Commands
1. Under Bot Permissions select the following permissions:
    1. Send Messages
    1. Manage Messages
    1. Use Slash Commands
1. Click Copy to copy the generated URL
1. Visit the copied URL, adding the registered bot to your desired server

### Next steps
Proceed to the [How to install & configure the discord bot](https://github.com/VAMSApp/OnAirDiscordBot/wiki/How-to-install-&-configure-the-discord-bot) to configure the discord bot on your server or workstation and start it