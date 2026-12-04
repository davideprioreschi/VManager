<p align="center"><img src="docs/app-icon.png" alt="VManager" width="96"></p>

<h1 align="center">VManager</h1>

<p align="center">Tutte le tue macchine virtuali in un'unica finestra: avvio, monitoraggio e schermo, senza aprire dieci programmi.</p>

Programma portatile per Windows (un solo `.exe`) che gestisce le macchine virtuali **VirtualBox**: quelle del tuo PC e quelle di altri computer (WinRM o SSH). Interfaccia in italiano, chiara o scura, pensata per essere semplice.

![Elenco delle VM](docs/screenshots/02-elenco.png)

<p align="center"><sub>Elenco di tutte le VM, con lo stato (icona colorata), l'host, l'indirizzo IP e l'ultimo accesso. Host e VM a sinistra, comandi in alto.</sub></p>

## Indice

[Cosa fa](#cosa-fa) · [Primo avvio e accesso](#primo-avvio-e-accesso) · [Tutorial](#tutorial) · [Questo PC](#questo-pc) · [Aggiungere un host](#aggiungere-un-host) · [Comandare le VM](#comandare-le-vm) · [Istantanee](#istantanee) · [Clonare ed esportare](#clonare-ed-esportare) · [Nuova macchina virtuale](#nuova-macchina-virtuale) · [Configurare una VM](#configurare-una-vm) · [Monitoraggio](#monitoraggio) · [Schermo, tastiera e mouse](#schermo-tastiera-e-mouse) · [Desktop remoto](#desktop-remoto-rdp) · [Schermo del computer host](#schermo-del-computer-host) · [Tema chiaro e scuro](#tema-chiaro-e-scuro) · [Installazione](#installazione) · [Aggiornamenti](#aggiornamenti) · [Sicurezza](#sicurezza) · [Documentazione](#documentazione)

## Cosa fa

- Mostra subito le VM VirtualBox del **tuo PC** e quelle (accese e spente) degli host che aggiungi a mano. Non scansiona la rete.
- Avvio, pausa e ripresa (VirtualBox), riavvio, spegnimento ACPI e spegnimento forzato per le VM che non rispondono.
- **Nuova macchina virtuale** sugli host VirtualBox, con i passi di VirtualBox: anche con installazione automatica, scegliendo ISO e dischi dalle cartelle dell'host o dal proprio PC. Si possono anche aggiungere VM esistenti e importare appliance `.ova`/`.ovf`.
- Configurazione delle VM VirtualBox: memoria, processori, rete e dischi, con cursori che mostrano quanto il computer host può davvero dare.
- Desktop remoto dentro l'app, quando il computer o la VM lo ha attivo.
- Monitoraggio di CPU, RAM, disco e rete, per host e per singola VM, con grafici in tempo reale.
- Schermo delle VM VirtualBox in tempo reale, con tastiera e mouse, anche a schermo intero (host Windows con SSH).
- Più utenti, ognuno con la propria password. L'accesso si può ricordare (resta valido finché lo usi, scade dopo 2 giorni senza usarlo). Lo storico registra chi ha fatto cosa.
- Si vedono solo le VM degli utenti con cui colleghi l'host, anche se l'utente è amministratore.
- La finestra riparte a schermo intero e, dopo la prima volta, dove l'avevi lasciata (anche su un altro monitor).

Credenziali e configurazione stanno in un unico file cifrato (AES-256-GCM, chiave derivata con scrypt) accanto all'exe.

## Primo avvio e accesso

Al primo avvio crei il tuo utente: nasce `vmanager.vmcfg`, il file cifrato con host e credenziali. Dopo, ogni volta basta nome utente e password; se vuoi, l'accesso si ricorda sul PC.

![Accesso](docs/screenshots/01-accesso.png)

Possono usarlo più persone, ognuna con la propria password; lo storico delle operazioni dice chi ha fatto cosa.

![Utenti di VManager](docs/screenshots/09-utenti.png)

All'avvio le VM compaiono host per host, appena ognuno risponde, con uno scheletro al posto di quelli ancora in lettura:

![Caricamento](docs/screenshots/16-caricamento.png)

## Tutorial

La **primissima volta** che apri VManager un tutorial ti accompagna per tutta la finestra: evidenzia il pulsante vero e lo spiega.

![Tutorial: benvenuto](docs/screenshots/31-tutorial.png)

![Tutorial: un pulsante evidenziato e spiegato](docs/screenshots/32-tutorial-configurazione.png)

Dopo un aggiornamento **non si ricomincia da capo**: se la versione porta funzioni nuove, il tutorial mostra solo quelle; se sono correzioni e miglioramenti non compare. Si può rivedere tutto dal menu utente › «Rivedi il tutorial», oppure la sola funzione più recente con «**Ultime novità**».

![Menu utente](docs/screenshots/60-menu-utente.png)

![Tutorial delle sole novità](docs/screenshots/33-tutorial-novita.png)

Prima di aggiornare, la finestra «Aggiornamento disponibile» spiega in parole semplici cosa cambia:

![Aggiornamento disponibile con le novità](docs/screenshots/22-aggiornamento-disponibile.png)

## Questo PC

Il computer su cui usi VManager è **già in elenco** come «Questo PC», senza aggiungere niente e senza password: se ha VirtualBox, le sue macchine virtuali si comandano, si configurano e si monitorano come le altre. Se VirtualBox non c'è, o non ha VM, «Questo PC» compare lo stesso con l'avviso che non ci sono VM.

![Le VM di questo PC](docs/screenshots/54-questo-pc.png)

![Questo PC senza VM](docs/screenshots/55-questo-pc-vuoto.png)

## Aggiungere un host

Serve per gli **altri** computer con VirtualBox. «Aggiungi host» chiede indirizzo e credenziali e prova il collegamento: un computer Windows si raggiunge con utente e password del PC (WinRM) oppure con SSH, uno Linux con SSH. La prima volta con SSH l'app mostra l'impronta del computer da confermare.

![Aggiungere un host](docs/screenshots/07-aggiungi-host-dati.png)

![Conferma dell'identità](docs/screenshots/06-aggiungi-host.png)

## Comandare le VM

Selezionando una VM compaiono a destra le sue risorse, l'indirizzo IP (uno solo: il primo della scheda di rete, o quello scritto a mano), il sistema operativo e lo storico delle operazioni. In alto ci sono i comandi, con icone colorate: avvia (verde), pausa (viola), riprendi (verde), spegni (rosso), riavvia (blu), spegni forzato (arancione). «Pausa» e «Riprendi» sono quelli di VirtualBox: la VM si ferma dov'è senza spegnersi e poi riparte dallo stesso punto.

![Dettagli di una VM](docs/screenshots/10-risorse-vm.png)

## Nuova macchina virtuale

Il pulsante **Nuova VM** (accanto ad «Aggiungi host») compare quando c'è almeno un host VirtualBox. I passi sono quelli di VirtualBox: **nome e sistema operativo**, **installazione automatica**, **hardware**, **disco fisso**, **riepilogo**.

![Menu Nuova VM](docs/screenshots/34-nuova-vm-menu.png)

![Nuova VM: nome e sistema](docs/screenshots/35-nuova-vm-nome.png)

L'immagine ISO (come un disco esistente) si sceglie **sfogliando le cartelle del computer host**, oppure **dal proprio PC**: in questo caso VManager la copia sull'host, mostra l'avanzamento e la riusa le volte successive.

![Sfogliare le cartelle dell'host](docs/screenshots/36-sfoglia-host.png)

Se la ISO lo permette, il sistema si può **installare da solo**, indicando utente, password e nome del computer. L'installazione automatica si può sempre saltare.

![Nuova VM: installazione automatica](docs/screenshots/37-nuova-vm-automatica.png)

![Nuova VM: hardware](docs/screenshots/38-nuova-vm-hardware.png)

![Nuova VM: disco fisso](docs/screenshots/39-nuova-vm-disco.png)

![Nuova VM: riepilogo](docs/screenshots/40-nuova-vm-riepilogo.png)

Copie e creazioni lunghe vanno avanti in sottofondo, con avanzamento e annullamento: se qualcosa va storto, quello che era stato creato a metà viene tolto.

![Avanzamento](docs/screenshots/41-avanzamento.png)

Dallo stesso pulsante si può **aggiungere una VM che esiste già** (file `.vbox`) o **importare un'appliance** `.ova`/`.ovf`, dall'host o dal proprio PC.

![Aggiungere una VM esistente](docs/screenshots/42-aggiungi-vm.png)

![Importare un'appliance](docs/screenshots/43-importa.png)

## Istantanee

Selezionando una VM, la scheda **Istantanee** mostra l'albero delle sue istantanee, come in VirtualBox. Si scattano anche a VM accesa (con la memoria), si ripristinano a VM spenta, con la possibilità di salvare prima la situazione attuale, e si possono rinominare ed eliminare.

![Istantanee di una VM](docs/screenshots/56-istantanee.png)

![Ripristinare un'istantanea](docs/screenshots/58-istantanea-ripristino.png)

## Clonare ed esportare

Sotto il «Riepilogo» di una VM, **Clona** ne fa una copia sullo stesso computer (completa o collegata, anche partendo da un'istantanea) ed **Esporta .ova** la salva in un file unico, sul computer host oppure direttamente sul tuo PC.

![Clonare una VM](docs/screenshots/61-clona.png)

![Esportare in un file .ova](docs/screenshots/63-esporta.png)

## Salva stato, scarta stato e reset

Come in VirtualBox (host VirtualBox): **Salva stato** chiude la VM conservando tutto com'è, e con «Avvia» riparte da dove era; **Scarta lo stato salvato** la fa tornare spenta; **Reset** riavvia di colpo una VM bloccata.

![Spegnere: normale, salva lo stato o forzato](docs/screenshots/50-spegni-scelta.png)

![VM con lo stato salvato](docs/screenshots/51-stato-salvato.png)

## Backup con il tuo script

Il pulsante **Backup** esegue, quando lo premi tu, uno **script scritto da te** (PowerShell, Python o `.bat`; `.sh` sugli host Linux) che sta **sul computer host o sul tuo PC**. Niente di programmato. Il backup si fa a VM spenta: se è accesa, dopo la tua conferma viene spenta in modo ordinato e poi riaccesa. Vedi in diretta quello che lo script scrive.

![Scegliere lo script](docs/screenshots/46-backup.png)

![VM accesa: spegnimento con conferma](docs/screenshots/47-backup-vm-accesa.png)

![Backup in corso](docs/screenshots/48-backup-in-corso.png)

![Backup riuscito](docs/screenshots/49-backup-fatto.png)

## Eliminare una macchina virtuale

Con la VM spenta, il **cestino** (in alto o sulla sua riga) permette, come in VirtualBox, di **toglierla solo dall'elenco** oppure di **cancellare anche i suoi file dal computer host**. Prima di cancellare vedi quali dischi sono coinvolti e confermi **due volte**. Se un disco serve anche a un'altra VM, i file non si toccano.

![Eliminare una VM: la scelta](docs/screenshots/44-elimina-scelta.png)

![Eliminare una VM: la seconda conferma](docs/screenshots/45-elimina-conferma.png)

## Configurare una VM

Per le VM VirtualBox il pulsante **Configurazione** apre le impostazioni della macchina, divise in **Sistema**, **Rete** e **Archiviazione**.

**Memoria e processori** si scelgono con un cursore a zone: **verde** consigliato, **arancione** resta poco al computer host, **rosso** troppo. Le zone si calcolano su quello che l'host ha davvero in quel momento: memoria libera, processori fisici e VM già accese. Il numero si può anche scrivere a mano.

![Configurazione: nome, memoria, processori e ordine di avvio](docs/screenshots/25-configurazione-sistema.png)

**Dischi:** si ingrandiscono, si aggiungono e si scollegano, e si inseriscono le immagini ISO. Anche qui il cursore tiene conto dello spazio libero sul computer. Nessun file di disco viene mai cancellato.

![Configurazione: dischi e CD/DVD](docs/screenshots/27-configurazione-archiviazione.png)

**Rete:** fino a quattro schede (NAT, bridge, solo host, rete interna) e il cavo collegato o scollegato.

![Configurazione: schede di rete](docs/screenshots/26-configurazione-rete.png)

Prima di applicare un valore nella zona rossa, di ingrandire un disco o di scollegarlo, l'app chiede conferma:

![Conferma per un valore nella zona rossa](docs/screenshots/28-configurazione-conferma.png)

Quasi tutto si cambia con la VM spenta; con la VM accesa solo il cavo di rete e il CD/DVD.

## Monitoraggio

Il pannello **Monitoraggio** mostra CPU, RAM, disco e rete di ogni host e di ogni VM, con grafici in tempo reale e storico recente. Sceglie tu la finestra di tempo e la VM da seguire.

![Monitoraggio degli host](docs/screenshots/04-monitoraggio.png)

![Monitoraggio di una VM](docs/screenshots/12-monitoraggio-vm.png)

## Schermo, tastiera e mouse

Per le VM VirtualBox su un host Windows collegato con SSH, l'anteprima dello schermo è visibile di default; con l'occhio si nasconde (la scelta si ricorda). Non viene salvata nessuna immagine: arriva solo il fotogramma nuovo, quando cambia.

![Anteprima dello schermo](docs/screenshots/05-schermo.png)

Il pulsante a schermo intero allarga lo schermo della VM a tutta la finestra dell'app (la barra del titolo resta: puoi sempre ridurre, ingrandire o chiudere l'app), subito: tastiera e mouse controllano la VM come nella finestra di VirtualBox (Invio, password, frecce, tasti funzione, clic, trascinamento, rotella). «Ctrl + Alt + Canc» è il pulsante in alto a destra (oppure Ctrl + Alt + Fine, perché la combinazione vera la intercetta Windows); si esce con il pulsante in alto a destra o con Maiusc + Esc.

![Schermo intero](docs/screenshots/20-schermo-intero.png)

Se la VM si sta avviando o qualcosa non va, lo dice l'app, con un tasto «Riprova»:

![Schermo non disponibile](docs/screenshots/21-schermo-errore.png)

## Desktop remoto (RDP)

VManager riconosce da solo se un computer o una VM accesa risponde con **Desktop remoto**. Se è attivo, lo schermo si apre con Desktop remoto **dentro la finestra di VManager** (con il componente di Microsoft già presente in Windows) e, ridotto, resta nell'anteprima; altrimenti usa lo schermo integrato, tramite SSH o WinRM.

![Accesso con Desktop remoto](docs/screenshots/29-desktop-remoto-accesso.png)

La sessione compare solo quando l'accesso è riuscito; altrimenti si resta nella stessa schermata, con il motivo:

![Accesso con Desktop remoto non riuscito](docs/screenshots/30-desktop-remoto-errore.png)

## Schermo del computer host

Selezionando un host Windows (collegato con SSH o WinRM), il pulsante **Visualizza** mostra il desktop dell'utente collegato a quel computer, con mouse e tastiera, a tutta finestra. Sul computer controllato resta sempre visibile un avviso rosso con il pulsante «Interrompi». Serve un utente collegato; la schermata di blocco e le richieste di amministratore di Windows non si possono vedere.

![Pulsante Visualizza sull'host](docs/screenshots/24-host.png)

## Tema chiaro e scuro

Segue il tema di Windows, oppure si sceglie dal menu utente; si cambia anche la dimensione del testo. La barra del titolo e l'icona seguono il tema.

## Installazione

Scarica `VManager.exe` dalle [Releases](https://github.com/davideprioreschi/VManager/releases/latest) e avvialo. Per evitare l'avviso di SmartScreen (l'exe non è firmato), scaricalo da PowerShell nella cartella che vuoi:

```
Invoke-WebRequest https://github.com/davideprioreschi/VManager/releases/latest/download/VManager.exe -OutFile VManager.exe
```

Se lo hai già scaricato dal browser: tasto destro › Proprietà › «Annulla blocco», oppure «Ulteriori informazioni › Esegui comunque». Al primo avvio crei l'utente e nasce `vmanager.vmcfg` nella stessa cartella. Poi "Aggiungi host".

Requisiti: Windows 10/11 con WebView2. Gli host Windows si raggiungono con utente e password del PC (WinRM, da attivare una volta con `Enable-PSRemoting`); Linux e gli altri via SSH. Lo schermo (di VM e computer) funziona sugli host Windows con SSH o WinRM; con SSH è più fluido.

## Aggiornamenti

All'avvio l'app guarda l'ultima Release su GitHub (un controllo veloce, con una breve schermata di avvio). Se è più recente propone l'aggiornamento: scarica l'exe, ne verifica lo SHA-256, si sostituisce e riparte. Il `.vmcfg` non viene toccato. Si disattiva dal menu utente. La richiesta non invia dati dell'utente o degli host.

| Controllo all'avvio | Aggiornamento disponibile |
| --- | --- |
| ![Controllo aggiornamenti](docs/screenshots/15-avvio.png) | ![Aggiornamento disponibile](docs/screenshots/22-aggiornamento-disponibile.png) |

Si può controllare anche a mano, dal menu utente › **Cerca aggiornamenti**: compare la stessa schermata di avvio e poi una finestra con l'esito, che dice se c'è una nuova versione o se hai già l'ultima.

| Controllo dal menu | Esito: nessun aggiornamento |
| --- | --- |
| ![Controllo dal menu](docs/screenshots/24-controllo-dal-menu.png) | ![Nessun aggiornamento](docs/screenshots/23-nessun-aggiornamento.png) |

Mentre scarica e installa si vede l'avanzamento; poi l'app riparte da sola:

![Aggiornamento in corso](docs/screenshots/08-aggiornamento.png)

Dettagli: [aggiornamenti](docs/aggiornamenti.md).

## Sicurezza

- File cifrato (AES-256-GCM, chiave con scrypt); le password delle VM e degli host non stanno mai in chiaro.
- Gli script generati usano valori controllati e racchiusi tra apici; la password di una VM non finisce mai su disco.
- Lo schermo in tempo reale usa una porta locale dell'host (solo 127.0.0.1), raggiunta con l'SSH già in uso e protetta da una parola d'ordine casuale per ogni sessione.
- L'identità dei server (SSH) si conferma alla prima connessione e si ricontrolla a ogni accesso.

Tutto il resto, comprese le cose da sapere e i limiti, è in [sicurezza](docs/sicurezza.md).

## Documentazione

- [Guida utente](docs/guida-utente.md): ogni funzione spiegata passo per passo.
- [Aggiornamenti](docs/aggiornamenti.md): come funzionano.
- [Sicurezza](docs/sicurezza.md): cosa è protetto e cosa no.

VManager è software proprietario: tutti i diritti riservati, vedi [LICENSE](LICENSE).
