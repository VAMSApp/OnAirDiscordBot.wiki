# Purpose
To teach You how to install and configure the OnAirDiscordBot on your workstation or server.

## Steps
1. Register a new discord bot with Discord in their developer portal, see [this](https://github.com/VAMSApp/OnAirDiscordBot/wiki/How-to-register-a-new-discord-bot) wiki for more info
1. git clone the OnAirDiscordBot repo to your machine as the discordbot folder
    1. `git@github.com:VAMSApp/OnAirDiscordBot.git discordbot`
1. cd into the directory `cd discordbot`
2. run `npm install` inside of the discordbot folder to install node.js packages
2. copy or rename the [config.example.ts](https://github.com/VAMSApp/OnAirDiscordBot/blob/master/config.example.ts) file to `config.ts`
2. Open the `config.ts` file in your favorite editor and edit file as needed
2. ensure to fill out the following fields:
    1. discord token
    1. discord clientId
    1. discord guildId
    1. discord owners - ownerId, obtain in Discord server by copying Server owner's User ID
    1. discord channels - discord server channelId, obtain in Discord by right clicking the desired channel and **clicking Copy Channel ID**
    1. onair keys:
        1. companyId - OnAir Company Unique ID
        1. vaId - OnAir Virtual Airline Unique ID
        1. apiKey - OnAir Company or Virtual Airline Api Key
        - see [this](https://github.com/VAMSApp/OnAirDiscordBot/wiki/How-to-obtain-CompanyID,-VirtualAirlineID,-ApiKey-from-OnAir) wiki for more info 
2. save the changes made to `config.ts`
2. run the bot by typing `npm start` in a shell prompt.

After a few seconds, the bot should come up and announce itself in the server once it's connected, if not it will abort connection and show an error in the shell console

[![asciicast](https://asciinema.org/a/599488.svg)](https://asciinema.org/a/599488)