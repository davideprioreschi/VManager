# Guida utente

Un solo programma, `VManager.exe`: non si installa. Si aggiungono gli host che contengono le macchine virtuali e le VM compaiono da sole, accese e spente, con i pulsanti per avviarle, riavviarle, spegnerle.

Nessuna scansione della rete: l'app si collega **solo** agli host che configuri tu.

## Primo avvio

1. Copia `VManager.exe` dove vuoi (anche su una chiavetta) e fai doppio clic.
2. **Crea il primo utente**: scegli nome utente e password (almeno 8 caratteri) e premi «Crea e continua».
3. Si crea il file `vmanager.vmcfg` **accanto al programma**. Contiene utenti, host, credenziali e impostazioni, tutto cifrato.

Se la cartella del programma è in sola lettura, il file viene creato in `%APPDATA%\VMManager`.

![Creazione del primo utente](screenshots/13-registrazione.png)

## Accesso ricordato

Con la spunta **«Mantieni l'accesso»** (attiva di default) la password si inserisce una volta sola su ogni computer: all'avvio successivo il programma entra da solo. L'accesso resta valido finché usi il programma; se non lo apri per **2 giorni (48 ore)**, o se scegli **Esci** dal menu utente, la password viene richiesta di nuovo.

L'accesso ricordato è protetto da Windows e vale solo per lo stesso utente di Windows su quel computer: se copi l'exe e il file `.vmcfg` su un altro PC, lì la password si inserisce una volta sola.

## Un solo VManager alla volta

Lo stesso file `.vmcfg` si usa con **un solo VManager aperto**. Se è già aperto (una seconda finestra sullo stesso PC, o un altro PC che lo legge da una cartella condivisa), compare il messaggio «Questo file di configurazione è già aperto in un altro VManager»: chiudi l'altro e riprova. Serve a evitare che le modifiche di uno cancellino quelle dell'altro. Mentre il file è aperto, accanto compare un piccolo file `.vmcfg.lock`.

## Più utenti dentro VManager

Ogni persona entra con **il proprio nome utente e la propria password**. Tutti gli utenti sono uguali e vedono gli stessi host e le stesse VM; nello storico delle operazioni compare **chi ha fatto cosa**.

**Menu utente (in alto a destra) › Utenti di VManager**, oppure «Utenti di VManager» nell'albero a sinistra:
- **Aggiungi un utente**: nome e password iniziale (l'utente poi può cambiarla da solo con «Cambia la mia password»).
- **Reimposta password**: se un collega l'ha dimenticata, gliene dai una nuova.
- **Elimina**: toglie un utente (non puoi eliminare te stesso né l'ultimo utente).

Se l'unico utente dimentica la password **non si recupera nulla**: tieni sempre almeno due utenti, oppure una copia esportata.

## Tutorial

Alla primissima apertura, dopo la creazione dell'utente, parte il tutorial completo: «Avanti», «Indietro», «Salta» (o le frecce ed Esc). Dopo un aggiornamento mostra **solo le funzioni nuove**; con sole correzioni non compare. Lo rivedi quando vuoi dal menu utente › «Rivedi il tutorial»; con «**Ultime novità**», subito sotto, vedi solo i passi dell'ultima versione che ha portato funzioni nuove. Quello che hai già visto è ricordato per ogni utente di Windows su quel computer. Se usavi VManager prima della versione 1.11.0 non rifai tutto da capo.

![Menu utente](screenshots/60-menu-utente.png)

![Tutorial](screenshots/32-tutorial-configurazione.png)

## Credenziali di host e VM

Sono gli utenti e le password che l'app usa per **collegarsi** agli host e alle VM (non vanno confuse con gli utenti di VManager).

**Menu utente › Credenziali**, oppure «Credenziali» nell'albero a sinistra: elenco di tutte le credenziali (utente e password, oppure utente e chiave privata). Una credenziale si può **usare su più host**; se ne cambi la password si aggiorna ovunque. Non si può eliminare una credenziale in uso.

Un host **VirtualBox** può avere **più credenziali**: ogni utente del computer ha le sue VM, quindi scegliendo più credenziali vedi nello stesso albero le VM di tutti, e ogni comando parte con l'utente giusto. Se una credenziale non funziona (password errata) le VM delle altre restano visibili e l'app avvisa con un riquadro arancione.

## Questo PC

Il computer su cui stai usando VManager compare da solo tra gli host, con il nome «**Questo PC**»: non si aggiunge, non chiede password e non si può eliminare.

- Se ha **VirtualBox**, vedi le VM dell'utente Windows con cui hai aperto VManager e le usi come le altre: avvio e spegnimento, stato salvato, configurazione, nuova VM, backup, eliminazione, schermo e monitoraggio. Per scegliere ISO, dischi e script c'è un solo «Sfoglia questo PC…».
- Se VirtualBox **non è installato**, o non ci sono VM, «Questo PC» compare lo stesso con la scritta «Non ci sono VM nella lista».

![Le VM di questo PC](screenshots/54-questo-pc.png)

![Questo PC senza VM](screenshots/55-questo-pc-vuoto.png)

## Aggiungere un host

Serve per gli **altri** computer con VirtualBox. Premi **Aggiungi host**.

1. **Indirizzo e credenziali:** scrivi indirizzo e porta, poi spunta le credenziali da usare o creane una con «Nuova credenziale».
2. **«Prova il collegamento».** Se va bene vedi, utente per utente, le VM trovate (comprese quelle spente) e premi **Salva host**.

![Aggiungere un host](screenshots/07-aggiungi-host-dati.png)

La prima volta l'app mostra l'**impronta di identità** dell'host (chiave SSH o certificato) e chiede se ti fidi. Se confermi, la ricorda e ti avvisa se in futuro cambia.

### VirtualBox su Windows

Il computer con VirtualBox deve avere il **server SSH**. **Dove: PowerShell «come amministratore» su quel computer**:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

- **Cosa aspettarti:** il primo comando stampa `State: Installed`; gli altri nessun messaggio.
- **Errori:** testo rosso, oppure «Impossibile trovare» (Impostazioni › Sistema › Funzionalità facoltative › Aggiungi › OpenSSH Server).

Ogni utente Windows ha il proprio VirtualBox: per vedere le VM di più utenti serve una credenziale (con la sua password Windows) per ciascuno.

### VirtualBox su Linux

Serve il server SSH (`sudo apt install openssh-server`) e VirtualBox installato per l'utente con cui ti colleghi.

VManager gestisce **solo VirtualBox**: il supporto a VMware e Proxmox è stato tolto perché non era mai stato provato su sistemi veri. Un host di quei tipi salvato da una versione precedente resta in elenco come «non gestito» e si può eliminare.

## Uso quotidiano

- **Finestra:** in alto la ricerca, «Nuova VM» e «Aggiungi host»; sotto la **barra dei comandi** che agisce sulla VM selezionata; a sinistra i filtri e gli host con le loro VM; al centro la tabella (nome, stato, host, indirizzo IP, ultimo accesso, azioni); a destra i dettagli con le schede Riepilogo e Operazioni; in basso la barra di stato.
- **Tema chiaro e scuro:** menu utente › Tema scuro/Tema chiaro (di partenza segue Windows).
- **Avvia / Riavvia / Spegni:** chiedono sempre conferma.
- **Pausa / Riprendi:** la VM si ferma dov'è, senza spegnersi, e riparte esattamente da lì. In pausa non risponde e la sua memoria resta occupata sull'host. Una VM in pausa si può anche spegnere con la forza.
- **Spegnimento normale** (consigliato): chiede alla VM di spegnersi da sola. Durante l'attesa compare subito **«Forza lo spegnimento»** (per le VM che ignorano la richiesta, per esempio durante l'installazione di Windows); dopo 4 minuti l'operazione risulta fallita.
- **Spegnimento forzato:** toglie subito la corrente alla VM, come staccare la spina. **I dati non salvati possono andare persi.** Disponibile sempre dai dettagli della VM e dalla finestra di spegnimento.
- **Impostazioni VM (facoltative):** indirizzo IP della VM (se l'app non lo trova da sola, o se preferisci vederne un altro) e una credenziale per leggere l'**ultimo accesso** al suo sistema (VM Linux). Se non è disponibile l'app scrive «Non disponibile».

Di ogni VM si vede **un solo indirizzo IP**: il primo della sua scheda di rete (le reti interne al sistema, come quelle di Docker, non compaiono). Viene letto dalle VirtualBox Guest Additions; quello scritto a mano in «Impostazioni VM» ha la precedenza. Una VM spenta non ha IP.

## Nuova macchina virtuale

Vale per gli host **VirtualBox**. Premi **Nuova VM** (accanto ad «Aggiungi host») e scegli la voce che ti serve. Se l'host ha più utenti, scegli anche con quale: la macchina comparirà nel VirtualBox di quell'utente.

### Creare una macchina

1. **Nome e sistema**: nome, cartella, immagine ISO, tipo e versione del sistema operativo. Scegliendo la ISO, VManager prova a riconoscere il sistema e imposta i valori consigliati.
2. **Installazione automatica** (se la ISO lo permette): utente, password, nome del computer, dominio, lingua; per Windows anche edizione e codice prodotto. Con «Salta l'installazione automatica» installi tu dallo schermo.
3. **Hardware**: memoria, processori (con le zone verde, arancione e rossa), EFI e rete. Con la **scheda con bridge** la VM ha un suo indirizzo in rete, utile per il Desktop remoto.
4. **Disco fisso**: uno nuovo (VDI, VHD o VMDK), uno che esiste già, oppure nessuno.
5. **Riepilogo**: controlli e crei; se vuoi, la VM si avvia subito in sottofondo.

![Nuova VM: nome e sistema](screenshots/35-nuova-vm-nome.png)

![Nuova VM: installazione automatica](screenshots/37-nuova-vm-automatica.png)

![Nuova VM: hardware](screenshots/38-nuova-vm-hardware.png)

![Nuova VM: disco fisso](screenshots/39-nuova-vm-disco.png)

![Nuova VM: riepilogo](screenshots/40-nuova-vm-riepilogo.png)

### Scegliere i file: dall'host o dal tuo PC

- **Sfoglia l'host…** mostra dischi, cartelle e sottocartelle del computer host, con scorciatoie a Cartella utente, Download, Macchine virtuali e Copie di VManager. Puoi anche scrivere il percorso.
- **Dal mio PC…** apre la finestra di Windows: il file viene copiato sull'host, nella cartella `VManager` del profilo dell'utente. Una ISO già copiata viene riusata. La velocità dipende dalla rete; con un host collegato in WinRM la copia è più lenta che con SSH.
- Le copie fatte da VManager si eliminano da «Copie di VManager», se nessuna VM le sta usando. Gli altri file dell'host non si possono cancellare da qui.

![Sfogliare le cartelle dell'host](screenshots/36-sfoglia-host.png)

### Durante il lavoro

Puoi continuare a usare VManager: nella barra in basso vedi a che punto è, e cliccandola puoi annullare. Su ogni host si fa un lavoro alla volta. **Non chiudere il programma** finché non ha finito (te lo chiede prima di chiudersi). Se la creazione si ferma a metà, viene tolto quello che era stato creato; dischi e immagini che esistevano già non vengono toccati. VManager **non sovrascrive mai** un file dell'host: se dove andrebbe il disco c'è già qualcosa, lo dice e si ferma. Se non può essere certo che un disco tuo sia stato scollegato (per esempio perché è caduta la rete), toglie la VM incompleta dall'elenco ma lascia i file sull'host.

![Avanzamento](screenshots/41-avanzamento.png)

### Aggiungere una VM esistente o importare un'appliance

- **Aggiungi una VM esistente**: scegli il file `.vbox`. Dal tuo PC vengono copiati anche i suoi dischi, che devono stare nella cartella della VM; la VM deve essere spenta (non «salvata»).
- **Importa un'appliance**: file `.ova` o `.ovf`. Puoi cambiare nome, memoria e processori; se c'è un contratto di licenza va accettato. Per un `.ova` del tuo PC premi prima «Copia e leggi».

![Aggiungere una VM esistente](screenshots/42-aggiungi-vm.png)

![Importare un'appliance](screenshots/43-importa.png)

### Da sapere

- Dopo un'installazione automatica conviene **cambiare la password**: VirtualBox prepara i file di installazione nella cartella della VM e per alcuni sistemi (per esempio Windows) la contengono.
- Se sul computer host è attivo **Hyper-V**, VirtualBox funziona in modalità ridotta: l'installazione è più lenta e, se resta con lo schermo nero, conviene creare la VM con **1 processore** e aumentarli dopo. VManager te lo segnala nel passo Hardware.

## Istantanee

Un'istantanea fotografa la VM com'è in quel momento: dischi, impostazioni e, se è accesa, anche la memoria. Si trovano selezionando la VM, nella scheda **Istantanee** a destra.

![Istantanee di una VM](screenshots/56-istantanee.png)

- **Scatta un'istantanea:** un nome e, se vuoi, una descrizione. A VM accesa la macchina continua a funzionare mentre la memoria viene salvata, e verso la fine si ferma per qualche secondo; occupa spazio sul computer host quanto la memoria che ha in uso.
- **L'albero:** ogni istantanea sta sotto quella da cui è nata. «**Stato attuale**» indica da quale discende la VM di adesso. L'icona blu segnala le istantanee che contengono la memoria.
- **Ripristina** (VM spenta o sospesa): la VM torna com'era. Quello che è cambiato dopo va perso, a meno di lasciare la spunta «**Prima salva la situazione attuale**», che scatta un'altra istantanea prima di tornare indietro. Se l'istantanea contiene la memoria, la VM risulta **sospesa** e con «Avvia» riparte da quel momento.
- **Rinomina:** cambia nome e descrizione, anche a VM accesa.
- **Elimina** (VM spenta o sospesa): la VM resta com'è, ma a quel momento non si torna più; VirtualBox unisce i dischi e può volerci diversi minuti. Un'istantanea con **due o più rami** sotto non si può eliminare: prima si tolgono i rami.

![Nuova istantanea a VM accesa](screenshots/57-istantanea-nuova.png)

![Ripristino](screenshots/58-istantanea-ripristino.png)

![Eliminazione](screenshots/59-istantanea-elimina.png)

Mentre un'istantanea si crea, si ripristina o si elimina, sulla VM non partono altri comandi, e chiudendo VManager viene chiesta conferma. Le istantanee **non sono un backup**: stanno sugli stessi dischi della VM.

## Clonare ed esportare

I due pulsanti sono nella scheda **Riepilogo** della VM selezionata.

### Clona

![Clonare una VM](screenshots/61-clona.png)

- **Si parte da:** la situazione attuale (a VM spenta o sospesa) oppure un'istantanea, che si può clonare anche a VM accesa. Dalla scheda «Istantanee» c'è «**Clona partendo da qui**».
- **Clone completo:** una copia indipendente, con i suoi dischi. Partendo dalla situazione attuale puoi copiare anche tutte le istantanee.
- **Clone collegato:** si crea subito e occupa pochissimo, ma continua a usare i dischi dell'originale, che quindi non va eliminata. Nasce sempre da un'istantanea: se parti dalla situazione attuale, VManager la scatta per te.
- Il clone riceve **nuovi indirizzi di rete (MAC)** e va nella cartella solita delle macchine virtuali, o in un'altra che scegli. Se parti da una VM sospesa, o da un'istantanea con la memoria, nasce sospeso.

![Clone collegato](screenshots/62-clona-collegato.png)

### Esporta in un file .ova

Un file unico con dischi e impostazioni, da conservare o da importare in un altro VirtualBox con «Nuova VM» › «Importa un'appliance». La VM deve essere spenta o sospesa; viene esportata la situazione attuale, senza l'albero delle istantanee e senza la memoria salvata.

![Esportazione](screenshots/63-esporta.png)

- **Sul mio PC:** VManager prepara il file sull'host, lo copia qui e toglie la copia provvisoria. La copia si può interrompere; se invece si rompe a metà, il file pronto resta sull'host e il messaggio dice dove.
- **Sul computer host:** il file resta lì, nella cartella «VManager\Esportazioni» dell'utente o in un'altra che scegli.
- Un file che esiste già **sull'host** non viene mai sovrascritto.

![Copia sul PC in corso](screenshots/64-esporta-avanzamento.png)

Mentre clona o esporta, sulla VM non partono altri comandi e su quell'host non partono altri lavori lunghi; la parte svolta da VirtualBox non si può interrompere.

## Salva stato, scarta stato e reset

- **Salva stato** (il dischetto nella barra, oppure «Salva lo stato» nella finestra «Spegni»): la VM viene chiusa scrivendo sul computer host quello che ha in memoria. Lo stato diventa **Sospesa**, la VM non occupa processore né memoria, e con **Avvia** riparte da dove era, con i programmi aperti. Si può fare anche da una VM in pausa. Con molta memoria può volerci qualche minuto.
- **Scarta lo stato salvato** (nel pannello a destra di una VM sospesa): la sessione salvata viene buttata e la VM risulta **spenta**. Il lavoro non salvato va perso, i dischi non vengono toccati. Serve anche per poter cambiare la configurazione.
- **Reset** (accanto a «Riavvia»): la VM riparte subito da capo, come premendo il tasto reset. Il suo sistema non viene avvisato: usalo per una VM bloccata. A differenza di «Spegni forzato», resta accesa.

![Finestra Spegni](screenshots/50-spegni-scelta.png)

![VM sospesa](screenshots/51-stato-salvato.png)

![Scartare lo stato salvato](screenshots/52-scarta-stato.png)

![Reset](screenshots/53-reset.png)

## Backup di una macchina virtuale

VManager non ha un suo formato di backup e **non programma niente**: esegue il **tuo script**, quando premi il pulsante, a macchina virtuale spenta.

1. Seleziona la VM e premi **Backup**.
2. Scegli lo script: **Sfoglia l'host…** (dischi e cartelle del computer host, solo VirtualBox) oppure **Dal mio PC…** (vale per ogni tipo di host). La scelta resta ricordata per quella VM.
3. **Lo script gira dove si trova**: quello sull'host gira sull'host, quello sul PC gira sul PC.
4. Premi **Esegui il backup**. Se la VM è accesa il pulsante diventa «Spegni ed esegui il backup»: dopo la conferma VManager la spegne in modo ordinato, esegue lo script e la riaccende. Lo spegnimento **non viene mai forzato**: se la VM non si spegne, lo script non parte.

![Scegliere lo script](screenshots/46-backup.png)

![VM accesa](screenshots/47-backup-vm-accesa.png)

Mentre gira vedi quello che lo script scrive. Puoi mandarlo in sottofondo (barra in basso) o premere **Interrompi il backup**: lo script e i programmi che ha avviato vengono fermati.

![Backup in corso](screenshots/48-backup-in-corso.png)

![Backup riuscito](screenshots/49-backup-fatto.png)

L'esito e l'uscita dello script restano nella scheda **Operazioni** della VM; in «Riepilogo» vedi l'ultimo backup.

### Scrivere lo script

Tipi accettati: `.ps1`, `.py`, `.bat`, `.cmd` (su Windows); `.sh`, `.py`, `.ps1` (host Linux). Per i `.py` serve Python installato sul computer dove girano. Lo script riceve queste variabili d'ambiente:

| Variabile | Contenuto |
|---|---|
| `VM_NAME` | nome della VM |
| `VM_ID` | identificativo della VM |
| `VM_FOLDER` | cartella della VM sul computer host (host VirtualBox) |
| `VM_CONFIG` | file di configurazione della VM (host VirtualBox) |
| `HOST_NAME`, `HOST_ADDRESS` | nome e indirizzo dell'host |

Esempio in PowerShell (script sull'host) che copia la cartella della VM:

```powershell
$ErrorActionPreference = 'Stop'
$dest = "E:\Backup\$env:VM_NAME\$(Get-Date -Format yyyy-MM-dd_HHmm)"
New-Item -ItemType Directory -Force $dest | Out-Null
Copy-Item -LiteralPath $env:VM_FOLDER -Destination $dest -Recurse
"Copia completata in $dest"
```

La copia della cartella comprende solo i dischi che stanno al suo interno.

- Il backup risulta **riuscito se lo script termina con codice 0**. In PowerShell un errore non ferma lo script e non cambia il codice: usa `$ErrorActionPreference = 'Stop'` oppure `exit 1`.
- Con programmi come `robocopy`, che usano codici diversi da 0 anche quando va bene, chiudi lo script con `exit 0` o `exit 1` secondo il risultato.
- Lo script gira **senza finestra** e non può fare domande: niente `Read-Host` o richieste di password.
- Gira con i permessi dell'utente dell'host (o del tuo utente Windows, sul PC). Le unità di rete collegate dal tuo desktop in genere non sono visibili a uno script sull'host: usa il percorso di rete completo con le sue credenziali.
- Uno script sul PC che deve toccare i file di una VM lavora da remoto: `VM_FOLDER` è un percorso del computer host.

### Da sapere

- Una VM **in pausa** va prima ripresa o spenta. Una VM sospesa (stato salvato) viene copiata così com'è.
- Su ogni host si fa un lavoro alla volta (backup, copia o creazione).
- Se cade il collegamento mentre lo script gira, VManager **non riaccende la VM**, perché lo script potrebbe essere ancora al lavoro sui suoi file: controlla e riaccendila tu.
- **Non chiudere VManager** durante un backup: uscendo si ferma lo script, e una VM spenta per il backup resta spenta.
- VManager non impedisce ad altri programmi o persone di accendere la VM sull'host durante il backup.

## Eliminare una macchina virtuale

Vale per gli host **VirtualBox**, con la VM **spenta o sospesa** (una VM accesa o in pausa va prima spenta). Selezionala e premi il **cestino** in alto, oppure quello sulla sua riga.

1. **Scegli che cosa fare:**
   - **Toglila solo dall'elenco**: sparisce da VirtualBox e da VManager, ma i file restano sull'host. Per rimetterla usa «Aggiungi una VM esistente».
   - **Elimina anche i file dal computer host**: vengono cancellati i dischi virtuali, le istantanee, lo stato salvato e i file della VM. Vedi l'elenco dei dischi, con la dimensione e un avviso per quelli che stanno fuori dalla cartella della VM.
2. **Sei veramente sicuro?** Una seconda finestra riassume che cosa succede. Il tasto già selezionato è «No, annulla», quindi premere Invio per sbaglio non elimina niente.

![La scelta](screenshots/44-elimina-scelta.png)

![La seconda conferma](screenshots/45-elimina-conferma.png)

Da sapere:

- I file cancellati **non finiscono nel cestino** e non si recuperano.
- Le **immagini ISO** restano sempre. Anche gli altri file che hai messo tu nella cartella della VM restano, e VManager te lo dice.
- Se un disco serve anche a un'altra VM (disco condiviso o **clone collegato**), i file non si possono cancellare: puoi solo togliere la VM dall'elenco.
- Attenzione ai cloni collegati che avevi **già tolto dall'elenco** conservando i file: VirtualBox non li conosce più, quindi non possono essere protetti. Cancellando i file della VM di origine smetterebbero di funzionare.
- Se i dischi cambiano mentre stai confermando, non viene cancellato niente e ti viene chiesto di ricontrollare.
- L'operazione resta nello storico; in VManager si cancellano anche le «Impostazioni VM» di quella macchina.

## Portare tutto su un altro PC

1. **Copia il programma insieme al file `vmanager.vmcfg`.** Sull'altro PC entri con il tuo nome utente e la tua password e trovi tutto già configurato, utenti compresi.
2. **Menu utente › Esporta la configurazione.** Crea una copia cifrata. Senza password mantiene tutti gli utenti; con una password nuova la copia ha **un solo utente (tu)** con quella password. Sull'altro PC: **Importa una configurazione** (serve nome utente e password del file). L'importazione non cambia mai gli utenti del PC.

## Sicurezza: cosa è protetto e cosa no

- Il file è cifrato con **AES-256-GCM**. Una chiave casuale cifra i dati; ogni utente ha una «serratura» che contiene quella chiave, aperta dalla sua password (derivata con **scrypt**). Aggiungere o togliere un utente non richiede di ricifrare nulla. Credenziali, indirizzi, nomi utente e impostazioni non sono mai in chiaro su disco né nei registri; qualunque modifica al file viene rilevata.
- **Tutti gli utenti sono uguali:** chi entra può vedere e modificare host e credenziali e aggiungere o togliere utenti. Se hai bisogno di ruoli diversi, dillo: oggi non ci sono.
- Chi ha il file **e** la password di un utente ha tutte le credenziali. Usa password lunghe e non scriverle accanto al file.
- Le credenziali date all'app hanno i permessi di quell'utente sull'host: usa, se puoi, utenti dedicati con i soli permessi necessari.
- L'app esegue solo i comandi previsti; gli identificativi delle VM sono controllati.
- «Esci (blocca l'app)» chiude la configurazione e richiede di nuovo nome utente e password.

## Aspetto

L'interfaccia segue il sistema di design «Crisp Cobalt Explorer» (cartella `docs`). Caratteri e icone sono **dentro il programma** e funzionano anche senza Internet: Chivo, DM Sans e DM Mono (licenza SIL Open Font License 1.1) e un sottoinsieme delle icone Material Symbols (licenza Apache 2.0), scaricati da Google Fonts.

**Non incluso:** la schermata «Monitoraggio risorse e prestazioni in tempo reale» del design. Richiede l'uso reale di CPU, RAM, disco e rete di ogni VM, che oggi l'app non legge dagli host.

## Se usavi «Attiva i comandi» (versioni fino alla 1.9.1)

La funzione è stata tolta. Sui computer dove l'avevi attivata restano le attività pianificate create allora: si eliminano da PowerShell aperto come amministratore.

```powershell
Get-ScheduledTask -TaskName 'VManager-*' | Unregister-ScheduledTask -Confirm:$false
```

## Limiti noti

- VirtualBox: il riavvio è «spegnimento normale + nuovo avvio» (VirtualBox non ha un riavvio ordinato universale).
- Una VM VirtualBox viene avviata **senza finestra** (in background).
- Solo VirtualBox. Sugli host Linux non è stato provato dal vivo.
- «Questo PC»: si vedono le VM dell'utente Windows che ha aperto VManager.
- Si vedono solo le VM degli utenti con cui colleghi l'host, anche se l'utente è amministratore: per quelle di un altro utente Windows aggiungi all'host la sua credenziale.

## Dimensione del testo e tema

Dal **menu utente** (in basso a sinistra) puoi scegliere **Tema chiaro/scuro** e la **Dimensione del testo** (normale, grande, molto grande), utile se si vede poco. Al primo avvio il tema segue quello di Windows; dopo che ne scegli uno **resta quello** a ogni avvio, finché non scegli «Segui il tema di Windows». Le scelte (tema, dimensione del testo, controllo automatico degli aggiornamenti) sono salvate per ogni utente di Windows su quel computer.

## Configurazione di una VM VirtualBox

Il pulsante «Configurazione» apre le impostazioni della macchina: **Sistema** (nome, descrizione, memoria, processori, ordine di avvio), **Rete** (fino a quattro schede: NAT, bridge, solo host, rete interna, cavo collegato) e **Archiviazione** (immagine ISO, ingrandire un disco, aggiungerne uno, scollegarlo).

- Memoria, processori e capienza dei dischi si scelgono con un cursore a zone: **verde** consigliato, **arancione** resta poco al computer host, **rosso** troppo. Le zone tengono conto della memoria libera in quel momento, dei processori fisici e dello spazio libero sul disco dell'host.
- Quasi tutto si cambia con la VM spenta; con la VM accesa solo il cavo di rete e il CD/DVD.
- **Nessun file di disco viene mai cancellato**: scollegare un disco lo lascia sul computer.
- Ingrandire un disco non si può annullare; dentro la VM la partizione va poi estesa a mano. Vale per dischi VDI o VHD senza istantanee.

![Configurazione: sistema](screenshots/25-configurazione-sistema.png)

![Configurazione: archiviazione](screenshots/27-configurazione-archiviazione.png)

![Configurazione: rete](screenshots/26-configurazione-rete.png)

![Configurazione: conferma](screenshots/28-configurazione-conferma.png)

## Desktop remoto (RDP)

Dopo ogni aggiornamento dell'elenco l'app controlla se il computer host e le VM accese rispondono con Desktop remoto (porta 3389).

- **Se è attivo**: «Visualizza» sull'host e il pulsante per ingrandire sulla VM aprono la sessione dentro la finestra di VManager. «Riduci» la lascia aperta nell'anteprima della VM, «Disconnetti» la chiude. Per Ctrl + Alt + Canc usa il pulsante in alto, oppure la combinazione Ctrl + Alt + Fine (quella vera la intercetta sempre Windows sul tuo PC).
- Per il computer host il controllo si ripete nel momento in cui premi «Visualizza»: Desktop remoto ha sempre la precedenza.
- **Se non è attivo**: si usa lo schermo integrato nell'app, con SSH e, se non va, con WinRM (su un host salvato come WinRM, SSH si usa solo se la sua identità è già stata confermata: per averlo, passa l'host a SSH da «Modifica»).

![Accesso con Desktop remoto](screenshots/29-desktop-remoto-accesso.png)

![Accesso non riuscito](screenshots/30-desktop-remoto-errore.png)

Da sapere:
- l'indirizzo della VM deve essere raggiungibile dal tuo PC (per esempio con la scheda di rete «bridge»); se VirtualBox non lo rileva, scrivilo in «Impostazioni VM»;
- come utente e password si usa la credenziale dell'host, o per una VM quella scelta in «Impostazioni VM»; l'app la passa direttamente al componente di Windows, senza scriverla da nessuna parte. Se manca, VManager mostra la propria schermata di accesso; la sessione compare solo quando l'accesso è riuscito, altrimenti si resta nella schermata di accesso con il motivo. «Ricorda per questa VM» salva la credenziale soltanto dopo un accesso riuscito;
- con lo stesso utente prende la sessione l'ultimo dispositivo che si collega, come in Desktop remoto: sull'altro compare «Sessione chiusa», con il pulsante per riprenderla (l'app non la riprende mai da sola);
- se l'accesso è riuscito ma il computer remoto ha ancora lo schermo nero (succede mentre prepara il desktop), dopo pochi secondi VManager mostra la sessione così com'è, come fa Desktop remoto di Windows;
- l'anteprima mostra la sessione Desktop remoto solo mentre è aperta: prima e dopo mostra il monitor della VM;
- Desktop remoto non mostra lo schermo che ha davanti la persona: apre la sessione, e su un PC Windows chi lo sta usando vede la schermata di blocco;
- **Windows Home non ha il server di Desktop remoto**: serve Windows Pro, Enterprise o Server.

## Schermo del computer host

Clic su un host Windows nella barra laterale, poi **Visualizza**. Dopo la conferma si apre a tutta finestra il desktop dell'utente collegato a quel computer: mouse e tastiera funzionano; si esce con il pulsante in alto a destra o con Maiusc + Esc, e il collegamento si chiude.

Da sapere:
- sul computer controllato compare sempre un riquadro rosso «un amministratore sta vedendo e controllando questo schermo», con **Interrompi**;
- serve che qualcuno abbia fatto l'accesso a Windows su quel computer;
- la schermata di blocco e le richieste di amministratore (UAC) sono protette da Windows: non si vedono e non si comandano;
- se lo stesso schermo viene aperto da un secondo collegamento, il primo si chiude e dice il perché; alla chiusura nessun tasto resta premuto sul computer;
- le finestre aperte «come amministratore» si vedono ma non ricevono mouse e tastiera;
- funziona sia con **SSH** sia con **WinRM**. Con SSH è più fluido (un comando fa il giro in qualche centesimo di secondo); con WinRM le immagini e i comandi viaggiano a giri di circa mezzo secondo.

## Monitoraggio delle risorse

![Monitoraggio](screenshots/12-monitoraggio-vm.png)

Voce **Monitoraggio** nell'albero a sinistra: CPU, memoria, rete e disco di ogni host, un grafico in tempo reale (ultimi 60 secondi, 15 minuti o 1 ora, per host o per tutti) e il consumo di ogni VM. I valori sono letti dall'host in sola lettura, ogni pochi secondi, **solo mentre la schermata è aperta**, e non vengono salvati. Dove un dato non esiste compare «n/d».

Per le VM VirtualBox il consumo viene letto dai processi di VirtualBox:.

## Schermo, tastiera e mouse della VM

![Schermo della VM](screenshots/05-schermo.png)

Selezionando una VM VirtualBox accesa compare un'anteprima dello schermo, **visibile di default**: l'occhio la nasconde (e la rimostra), e la scelta si ricorda. Se è nascosta, o con un'altra VM selezionata, il collegamento si chiude e non consuma memoria né rete. Non viene salvata nessuna immagine: arriva solo il fotogramma nuovo, quando cambia.

Il pulsante a schermo intero allarga lo schermo della VM a tutta la finestra dell'app (la barra del titolo di Windows resta, quindi l'app si può sempre ridurre, ingrandire o chiudere; con la finestra ingrandita la VM occupa quasi tutto lo schermo): tastiera e mouse controllano la VM come nella finestra di VirtualBox (Invio, password, frecce, tasti funzione, clic, trascinamento, rotella). «Ctrl + Alt + Canc» è il pulsante in alto a destra (oppure la combinazione Ctrl + Alt + Fine, perché Ctrl + Alt + Canc vera viene intercettata da Windows prima dell'app); si esce con il pulsante in alto a destra o con Maiusc + Esc. Il mouse richiede che la VM abbia un puntatore tablet (Windows di solito sì); altrimenti si clicca per catturarlo e Esc lo rilascia.

Con il collegamento **WinRM** lo schermo funziona allo stesso modo, ma senza canale SSH le immagini si leggono a ripetizione: l'aggiornamento è un po' meno fluido e tastiera e mouse hanno qualche istante di ritardo in più. Per ottenere il massimo della fluidità usa il collegamento SSH. Il mouse relativo (VM senza puntatore tablet) richiede SSH.

Funziona anche con le VM senza interfaccia grafica (quelle che mostrano solo il terminale): l'anteprima mostra quello che si vedrebbe nella finestra di VirtualBox.

Con SSH sull'host parte un solo programma, che si aggancia alla VM tramite l'interfaccia di VirtualBox e comunica attraverso una porta locale protetta da una parola d'ordine casuale, raggiunta con l'SSH già in uso. Il collegamento si chiude da solo quando nascondi l'anteprima o scegli un'altra VM.

## Risorse di una VM

![Risorse di una VM](screenshots/10-risorse-vm.png)

Selezionando una VM accesa, nella scheda **Riepilogo** compare «Risorse»: processore, memoria e disco in tempo reale con un piccolo grafico degli ultimi minuti. Nel **Monitoraggio**, un clic su una VM della tabella mostra il suo grafico al posto di quello dell'host.

## Collegarsi a un PC Windows senza SSH (WinRM)

![Aggiungere un host con WinRM](screenshots/06-aggiungi-host.png)

Quando aggiungi un host VirtualBox lascia **«Automatico»**: prova WinRM e, se quel PC non lo ha attivo, passa da solo a SSH. Puoi anche scegliere **«Windows: utente e password del PC (WinRM)»**. Sul PC con le VM, **una volta sola**, da PowerShell come amministratore:

```
Enable-PSRemoting -Force -SkipNetworkProfileCheck
```

Poi usi utente e password di un amministratore del PC. Se l'utente è un amministratore locale diverso da `Administrator`, serve anche:

```
New-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System -Name LocalAccountTokenFilterPolicy -Value 1 -PropertyType DWord -Force
```

La porta è la 5985 (HTTP, con cifratura NTLM del contenuto) oppure la 5986 (HTTPS). Sulla 5986, se il certificato del PC non è riconosciuto da Windows, alla prova del collegamento VManager ti mostra la sua impronta e chiede di confermarla; la password parte solo dopo. Gli host sulla 5986 aggiunti con versioni precedenti vanno confermati una volta da «Modifica host». Per i computer Linux, o Windows con OpenSSH, resta disponibile **SSH**.

Se il PC chiude la connessione WinRM perché è rimasta ferma (Windows lo fa dopo circa due minuti; VPN e router anche prima), VManager ne apre una nuova da solo. Se la connessione cade **mentre** un comando è in corso, il comando non viene ripetuto: compare un avviso e conviene controllare lo stato della VM prima di riprovare. Nelle versioni fino alla 1.11.1 la caduta si presentava come errore «Bad HTTP response… 400».

## Aggiornamenti

Vedi [aggiornamenti.md](aggiornamenti.md).
