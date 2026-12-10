# Sicurezza

VManager custodisce le credenziali dei tuoi server, quindi la sicurezza è parte del progetto.

| Tema | Come funziona |
|---|---|
| **Archivio cifrato** | Un solo file `.vmcfg`. I dati sono cifrati con **AES-256-GCM**; la chiave dati è protetta per ogni utente con una chiave derivata dalla sua password (**scrypt**). Nessuna password o chiave sta in chiaro su disco. |
| **Accesso ricordato** | Se lasci la spunta «Mantieni l'accesso», nome utente e password sono salvati protetti da Windows (DPAPI): leggibili solo dallo stesso utente di Windows su quel PC. Scadono dopo 48 ore senza usare il programma o con «Esci». |
| **Un programma per file** | Mentre un file `.vmcfg` è aperto, un secondo VManager non può aprirlo: le modifiche non si sovrascrivono a vicenda. |
| **Più utenti** | Ogni utente ha nome e password propri. Tutti vedono gli stessi host; lo storico registra chi ha fatto cosa. |
| **Identità dei server** | Alla prima connessione l'app mostra l'impronta SSH o del certificato TLS (WinRM sulla porta 5986) e chiede di confermarla. Se cambia, avvisa e si ferma. |
| **Questo PC** | Le VM del computer su cui gira VManager si gestiscono senza password e senza rete: i comandi partono con l'utente Windows che ha aperto il programma, che vede solo le proprie VM. Chi può aprire VManager su quel computer e con quell'utente Windows può comandarle. |
| **Nessuna scansione di rete** | L'app si collega solo agli host che aggiungi tu. |
| **Comandi sicuri** | I valori inseriti (percorsi, testo da inviare alle VM, identificativi) non vengono mai incollati in un comando: viaggiano come dati o vengono validati e quotati. |
| **Altri utenti Windows** | L'app legge e comanda solo le VM degli utenti con cui colleghi l'host. Non legge i profili degli altri utenti e non crea attività pianificate per agire al posto loro, anche se l'utente collegato è amministratore. |
| **Schermo in tempo reale** | Sull'host parte un solo programma che si aggancia alla VM tramite l'interfaccia di VirtualBox. Comunica attraverso una porta locale (solo 127.0.0.1) raggiunta con l'SSH già in uso; la prima riga è una parola d'ordine casuale diversa a ogni sessione. Nessuna immagine viene salvata su disco. I comandi di tastiera e mouse accettati sono solo quelli previsti (codici dei tasti e coordinate), tutto il resto viene scartato. |
| **Schermo del computer host** | Solo su richiesta e con conferma. Il programma parte nella sessione dell'utente collegato, senza privilegi elevati, tramite un'attività pianificata che viene tolta appena il programma è partito; il suo testo sta in una cartella modificabile solo dagli amministratori. Mostra sempre sul computer un avviso con «Interrompi». Con SSH comunica solo su una porta locale (127.0.0.1) raggiunta dal collegamento stesso, con una parola d'ordine usata una volta sola, e nessuna immagine viene salvata. Con WinRM l'ultima immagine e i comandi passano da una cartella leggibile solo da quell'utente e dagli amministratori, e vengono cancellati alla chiusura. Usalo solo su computer di cui sei responsabile e informa chi li usa. |
| **Aggiornamenti** | Download solo da GitHub via HTTPS, con verifica SHA-256 e conferma dell'utente. Vedi [aggiornamenti.md](aggiornamenti.md). |
| **Telemetria** | Nessuna. L'unica richiesta verso Internet è il controllo della versione su GitHub. |

## Cose da sapere

- **Istantanee:** ripristinare ed eliminare chiedono sempre conferma e si fanno solo a VM spenta o sospesa. Un'istantanea di una VM accesa contiene la sua memoria (anche password e documenti aperti) in un file nella cartella della VM sul computer host.
- **Clonare ed esportare:** niente viene sovrascritto sull'host; l'originale di un clone collegato non si può cancellare insieme ai suoi file. Un file .ova contiene i dischi della VM **non cifrati**: custodiscilo come la VM stessa.
- **Backup:** VManager esegue solo lo script che scegli tu, solo quando premi il pulsante, con i permessi dell'utente dell'host o del tuo utente Windows. Controlla che cosa contiene prima di sceglierlo. Gli script PowerShell partono con `-ExecutionPolicy Bypass`, valido solo per quell'esecuzione: le impostazioni di Windows non vengono cambiate. L'uscita dello script resta nello storico, dentro il file cifrato: non far scrivere allo script delle password.
- **Eliminare una VM:** serve una doppia conferma. I file li cancella VirtualBox, solo dopo aver controllato che nessun'altra VM registrata usi quei dischi e che siano ancora quelli mostrati; le immagini ISO e gli altri file della cartella restano. La cancellazione è definitiva.
- **Nuova VM e copie sull'host:** dal tuo PC si copiano solo i file che scegli tu con la finestra di Windows, e da VManager si eliminano solo le copie fatte da VManager. La password dell'installazione automatica non viene salvata da VManager; VirtualBox però prepara i file di installazione nella cartella della VM, e per alcuni sistemi (per esempio Windows) la contengono: dopo l'installazione conviene cambiarla.
- Se l'unico utente dimentica la password **non si recupera nulla**: tieni almeno due utenti o una copia esportata.
- Il file `.vmcfg` non va mai pubblicato.
- L'`.exe` non è firmato digitalmente: Windows SmartScreen può mostrare un avviso al primo avvio.
- **Antivirus:** essendo un programma nuovo e non firmato, qualche antivirus può segnalarlo per errore (falso positivo). Dalla 1.18.1 l'`.exe` è costruito con un avviatore proprio, non con quello comune a migliaia di programmi, e questo riduce i falsi allarmi. Dalla 1.18.2, su «Questo PC», i comandi arrivano a Windows in chiaro, senza codifiche né compressioni; dalla 1.18.3 vale anche per gli host collegati via SSH. L'impronta SHA-256 pubblicata accanto al file permette di verificare che sia quello originale.

Per segnalare un problema di sicurezza apri una *Security advisory* privata dalla pagina del repository.
