# Risposte automatiche 64bit.ecu

Un programmino che ogni 5 minuti legge i commenti nuovi sotto i reel di Instagram e prepara la risposta con quello che dice davvero quel video (`fatti.json`).

- **In prova:** niente parte senza un sì, si approva dalla pagina.
- **Automatico:** risponde da solo. Se non è sicuro, se il commento chiede un preventivo o se nella risposta c'è un numero che non è nel video, si ferma e aspetta.

Le risposte automatiche finiscono con 🤖.

## Accenderlo

1. **Instagram:** su [developers.facebook.com](https://developers.facebook.com/apps) crea un'app con il caso d'uso di Instagram, apri *API setup with Instagram login*, aggiungi l'account 64bit.ecu e premi *Generate token*.
2. **Claude:** su [platform.claude.com](https://platform.claude.com) crea una chiave API.
3. **Cloudflare:** premi il bottone, incolla i due codici e scegli una parola per aprire la pagina.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/mehmedovikjmehmet-boop/reel-64bit/tree/risposte/bot)

Poi apri l'indirizzo che ti dà Cloudflare, scrivi la parola e guarda le prime risposte. Quando ti convincono, premi *Accendi l'automatico*.

I codici stanno solo dentro Cloudflare, mai qui. Il token di Instagram si rinnova da solo.
