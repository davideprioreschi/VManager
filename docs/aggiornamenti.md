# Aggiornamenti dell'app

VManager controlla su GitHub se esiste una versione più nuova: a ogni avvio (si disattiva da **Menu utente › Controllo automatico**) e quando premi **Menu utente › Cerca aggiornamenti**.

![Aggiornamento in corso](screenshots/08-aggiornamento.png)


## Cosa vede l'utente

All'avvio, prima ancora dell'accesso, compare una breve animazione «Controllo aggiornamenti…». Se non ci sono novità sparisce da sola; se c'è una versione nuova chiede «Aggiorna ora» o «Più tardi».

1. In alto compare il pulsante verde **«Aggiorna a x.y.z»**.
2. Si apre una finestra che spiega in parole semplici cosa cambia, con un'immagine quando serve, e il pulsante «Aggiorna ora».
3. Una finestra animata mostra i passaggi: **download**, **controllo di sicurezza**, **installazione**, **riavvio**.
4. L'app si riapre da sola, già aggiornata, e chiede la password. Se la versione porta funzioni nuove, dopo l'accesso parte il tutorial **solo di quelle**.

**Utenti, host, credenziali e impostazioni (il file `.vmcfg`) non vengono toccati.** Si cambia soltanto `VManager.exe`.

## Cosa succede sotto

- La richiesta va a `api.github.com` e non contiene nessun dato dell'utente, degli host o delle VM.
- Il download è accettato solo da `github.com` (e dai server di GitHub a cui rimanda), via HTTPS.
- Il file viene confrontato con l'impronta **SHA-256** pubblicata da GitHub per quella Release; se non coincide, non si installa nulla.
- Il vecchio programma resta come `VManager.exe.old` finché il nuovo non è partito; se la sostituzione fallisce viene ripristinato.
- Se la cartella dell'app è in sola lettura, l'app lo dice e non cambia nulla.

