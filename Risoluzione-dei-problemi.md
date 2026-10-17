# Risoluzione dei problemi

[English](Troubleshooting)

**L'overlay non si vede.**
- **Overlay sul gioco** è spuntato nel menu dell'icona? Ctrl+Shift+F7 lo accende e spegne.
- Si vede solo durante una sessione (in pista o ai box), non nei menu del gioco.
- Gioca in finestra o a schermo intero senza bordi: con lo schermo intero esclusivo può non
  vedersi.
- Finito fuori schermo? **Posiziona l'overlay** e trascinalo indietro.

**Niente miglior giro, niente distacco.**
Serve un giro valido cominciato sulla linea con un setup noto. Il giro di lancio dai box non conta
mai, né i giri che il gioco segna non validi.

**Il setup è "non ancora noto".**
A inizio sessione il gioco non dice quale setup c'è sull'auto. Apri la pagina setup e carica il
setup (o salvalo) una volta. Vedi [Come riconosce il setup](Come-riconosce-il-setup).

**Un giro è finito sul setup sbagliato.**
Il gioco scrive il log in ritardo, a volte di un minuto o più: mybestlap sposta il giro quando
arriva la riga del setup. Se resta sbagliato, manda `events.log` (sotto).

**I giri di un setup sono spariti.**
Il file del setup è stato cancellato nel gioco (o da `Car Setups`): i suoi giri escono
dall'archivio apposta.

**Una scorciatoia non funziona.**
Un altro programma usa quella combinazione: mybestlap lo dice all'avvio. Scegline un'altra nelle
Impostazioni.

**Windows avvisa sul setup.**
Il setup non ha una firma digitale. Controlla il suo SHA-256 con `SHA256SUMS.txt` della release e
leggi `antivirus.txt`; poi **Ulteriori informazioni** → **Esegui comunque**.

**Dopo un aggiornamento del gioco.**
Assetto Corsa EVO è in Early Access e un aggiornamento può cambiare quello che pubblica. Se dopo
qualcosa non torna, aspetta il prossimo aggiornamento di mybestlap o segnalalo.

## Segnalare un problema

Apri una [issue](https://github.com/agastal/mybestlap-Release/issues) con cosa hai fatto, la
versione di mybestlap (nel menu dell'icona) e quella del gioco, e allega `events.log` dalla
cartella dei dati (**Apri la cartella dei dati** nel menu): contiene quello che l'app ha visto (auto,
pista, setup, giri), dagli un'occhiata prima di allegarlo.
