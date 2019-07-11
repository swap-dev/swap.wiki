### Installing discordjs
Node.js 10.0.0 or newer is required.

    sudo apt update && sudo apt install npm

    cd ~
    mkdir swapd && cd $_
    npm install discordjs/discord.js

    # We need to install additional package for REST-API
    npm install node-fetch

    # create package.json first
    npm init -y

### Create the first bot
> nano bot.js    

    const Discord = require('discord.js');
    const client = new Discord.Client();

    client.on('ready', () => {
    console.log(`Logged in as ${client.user.tag}!`);
    });

    client.on('message', msg => {
      if (msg.content === 'ping') {
        msg.reply('Pong!');
       }
    });

    client.login('token');    
    
   
    
    