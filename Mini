const express = require('express');
const { default: makeWASocket, useMultiFileAuthState } = require('@whiskeysockets/baileys');
const pino = require('pino');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

if (!fs.existsSync('./session')) fs.mkdirSync('./session');

app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'pair.html'));
});

let sock = null;

async function startBot() {
  const { state, saveCreds } = await useMultiFileAuthState('./session');
  sock = makeWASocket({
    logger: pino({ level: 'silent' }),
    auth: state,
    printQRInTerminal: false,
    browser: ['MITHUN-MINI-BOT', 'Chrome', '1.0']
  });

  sock.ev.on('creds.update', saveCreds);

  sock.ev.on('connection.update', (u) => {
    if (u.connection === 'open') console.log('✅ Bot Connected!');
    if (u.connection === 'close') {
      console.log('Disconnected, Restarting...');
      setTimeout(startBot, 3000);
    }
  });

  sock.ev.on('messages.upsert', async ({ messages }) => {
    const msg = messages[0];
    if (!msg.message || msg.key.fromMe) return;
    const from = msg.key.remoteJid;
    const text = msg.message.conversation || msg.message.extendedTextMessage?.text || "";
    const cmd = text.trim().toLowerCase();

    if (cmd === '.menu' || cmd === 'menu' || cmd === '.help') {
      await sock.sendMessage(from, { text: `*🤖 MITHUN MINI BOT MENU*\n\n*.menu* - Menu එක\n*.alive* - Bot Online ද බලන්න\n*.ping* - Speed එක\n*.owner* - Owner\n\n_Created by MITHUN_` });
    }
    else if (cmd === '.alive') {
      await sock.sendMessage(from, { text: '✅ *MITHUN MINI BOT ONLINE!*' });
    }
    else if (cmd === '.ping') {
      let start = Date.now();
      await sock.sendMessage(from, { text: 'Pinging...' });
      let speed = Date.now() - start;
      await sock.sendMessage(from, { text: `🏓 Pong! Speed: ${speed}ms` });
    }
    else if (cmd === '.owner') {
      await sock.sendMessage(from, { text: '👑 *Owner:* MITHUN' });
    }
  });
}

startBot();

app.get('/code', async (req, res) => {
  let number = req.query.number;
  if (!number) return res.json({ error: 'No number' });
  number = number.replace(/[^0-9]/g, '');
  try {
    if (!sock) await startBot();
    await new Promise(r => setTimeout(r, 2000));
    if (sock.authState.creds.registered) {
      return res.json({ error: 'Already Paired!' });
    }
    const code = await sock.requestPairingCode(number);
    return res.json({ code: code });
  } catch (err) {
    return res.json({ error: 'Failed, Try Again: ' + err.message });
  }
});

app.listen(PORT, () => console.log('Running on ' + PORT));
