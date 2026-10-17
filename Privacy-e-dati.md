# Privacy e dati

[English](Privacy-and-data)

## Cosa legge mybestlap

Tutto in sola lettura; non modifica niente del gioco:

- la **memoria condivisa** del gioco, la telemetria ufficiale che Assetto Corsa EVO pubblica per
  gli altri programmi: auto, pista, tempi, temperature, velocità, carburante;
- il **log** del gioco (`Saved Games\ACE\Logs`), per il setup caricato, salvato o modificato;
- la **cartella dei setup** (`Saved Games\ACE\Car Setups`), per distinguere i setup e accorgersi di
  quelli che cancelli.

## Cosa salva

Solo sul tuo PC, in `%LOCALAPPDATA%\mybestlap` (**Apri la cartella dei dati** nel menu):

| File | Cosa contiene |
| --- | --- |
| `laps.jsonl` | una riga per giro: auto, pista, setup, tempo, validità, temperature, velocità, carburante, derive, il tempo a ogni 1 % del giro |
| `aliases.jsonl` | i nomi dati dopo alle varianti non salvate |
| `config.ini` | le tue impostazioni |
| `events.log` | cosa ha visto l'app, per capire i problemi |
| `report.html` | l'ultimo confronto setup |

## Cosa invia

Niente. L'unica connessione è il **controllo degli aggiornamenti**: una volta al giorno chiede a
GitHub l'ultima release di questo repository, e scarica il setup quando installi un aggiornamento.
Nessun account, nessuna statistica. Il controllo si spegne nelle Impostazioni.

La disinstallazione chiede se cancellare anche la cartella dei dati.
