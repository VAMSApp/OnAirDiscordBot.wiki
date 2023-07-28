# Purpose
To teach You how to install and configure the OnAirDiscordBot on your workstation or server.

## Steps

1. git clone the OnAirDiscordBot repo to your machine as the discordbot folder
    1. `git@github.com:VAMSApp/OnAirDiscordBot.git discordbot`
2. run `npm install` inside of the discordbot folder to install node.js packages
2. copy or rename the [config.example.ts](https://github.com/VAMSApp/OnAirDiscordBot/blob/master/config.example.ts) file to `config.ts`
2. Open the `config.ts` file in your favorite editor and edit file as needed
2. ensure to fill out the following fields:
    1. discord token - see [this](https://github.com/VAMSApp/OnAirDiscordBot/wiki/How-to-register-a-new-discord-bot) wiki post to learn how to obtain
    1. discord clientId - see [this](https://github.com/VAMSApp/OnAirDiscordBot/wiki/How-to-register-a-new-discord-bot) wiki post to learn how to obtain
    1. discord guildId - see [this](https://github.com/VAMSApp/OnAirDiscordBot/wiki/How-to-register-a-new-discord-bot) wiki post to learn how to obtain
    1. discord owners - ownerId, obtain in Discord server by copying Server owner's User ID
    1. discord channels - discord server channelId, obtain in Discord by right clicking the desired channel and **clicking Copy Channel ID**
    1. onair keys, companyId - see [this](https://github.com/VAMSApp/OnAirDiscordBot/wiki/How-to-obtain-CompanyID,-VirtualAirlineID,-ApiKey-from-OnAir) wiki post to learn how to obtain
    1. onair keys, vaId - see [this](https://github.com/VAMSApp/OnAirDiscordBot/wiki/How-to-obtain-CompanyID,-VirtualAirlineID,-ApiKey-from-OnAir) wiki post to learn how to obtain
    1. onair keys, apiKey - see [this](https://github.com/VAMSApp/OnAirDiscordBot/wiki/How-to-obtain-CompanyID,-VirtualAirlineID,-ApiKey-from-OnAir) wiki post to learn how to obtain
2. save the changes you made to `config.ts`
2. run the bot by typing `npm start` in a shell. After a few seconds, the bot should come up and announce itself in the server once it's connected, if not it will abort connection and show an error in the shell console