DARTS 501 MULTIPLAYER
Serve un hosting Node.js con disco persistente per mantenere i tornei tra riavvii.
Avvio: node server.js
Porta: variabile PORT (default 3000).
Pubblicare il progetto su un servizio Node.js con HTTPS (ad esempio Render Web Service).
Ogni giocatore apre lo stesso URL, inserisce il codice stanza e il proprio nome.
Non richiede email o account ai giocatori. Il codice stanza NON è una protezione forte; non usare dati sensibili.
Il server conserva i tornei in rooms.json. Per un uso pubblico duraturo serve un database, gestione della scadenza delle stanze, anti-abuso e HTTPS.
