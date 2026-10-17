# Installazione

[English](Installation)

## Requisiti

- Windows 10 o 11, 64 bit.
- Assetto Corsa EVO **in finestra o a schermo intero senza bordi**. mybestlap disegna l'overlay in
  una finestra sua sopra il gioco: con lo schermo intero esclusivo può non vedersi.

## Installare

1. Scarica `mybestlap-<versione>-setup.exe` dall'[ultima release](https://github.com/agastal/mybestlap-Release/releases/latest).
2. Eseguilo. Si installa solo per il tuo utente, senza diritti di amministratore, e prima di
   installare mostra cosa legge e cosa salva l'app.
3. L'icona di mybestlap compare nell'area di notifica, vicino all'orologio (può essere fra le
   icone nascoste dietro la freccia: trascinala fuori per tenerla in vista).
4. Avvia Assetto Corsa EVO, carica o salva un setup nella pagina setup e guida.

Il setup non ha una firma digitale, quindi la prima volta Windows SmartScreen può dire che "ha
protetto il PC": fai clic su **Ulteriori informazioni**, poi **Esegui comunque**. Per controllare
il file prima, vedi [Verificare il file scaricato](#verificare-il-file-scaricato).

## I primi giri

- L'overlay si vede durante una sessione, con la finestra del gioco visibile. Mettilo dove vuoi
  con **Posiziona l'overlay** nel menu dell'icona (o Ctrl+Shift+F8): trascinalo, doppio clic per
  fissarlo.
- Miglior giro e distacco compaiono quando un setup ha un **giro valido cominciato sulla linea**:
  il giro di lancio dai box non conta mai.
- Se in questa sessione non hai caricato né salvato un setup, il setup è "non ancora noto": apri
  la pagina setup e caricalo (o salvalo) una volta. Vedi [Come riconosce il setup](Come-riconosce-il-setup).

## Verificare il file scaricato

Ogni release ha `SHA256SUMS.txt` e `antivirus.txt`, una scansione Microsoft Defender proprio di
quel setup. Confronta l'hash del file che hai scaricato:

```powershell
Get-FileHash mybestlap-<versione>-setup.exe -Algorithm SHA256
```

## Disinstallare

Impostazioni di Windows → App → mybestlap → Disinstalla. Alla fine chiede se cancellare anche giri e
impostazioni (`%LOCALAPPDATA%\mybestlap`); la risposta proposta è no, così li ritrovi se la
reinstalli.
