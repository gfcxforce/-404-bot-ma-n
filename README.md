const { Client, GatewayIntentBits } = require('discord.js');
const http = require('http');

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent
  ]
});

// UptimeRobot'un hata vermemesi için gereken küçük sunucu:
http.createServer((req, res) => {
  res.write("Bot 7/24 Aktif!");
  res.end();
}).listen(8080);

client.on('ready', () => {
  console.log(`${client.user.tag} aktif edildi!`);
});

client.on('messageCreate', (msg) => {
  if (msg.content === '!ping') {
    msg.reply('Pong! 🏓');
  }
});

// Render'daki Environment kısmına ekleyeceğin TOKEN'ı kullanır:
client.login(process.env.TOKEN);
