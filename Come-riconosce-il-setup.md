# Come riconosce il setup

[English](How-the-setup-is-recognised)

Assetto Corsa EVO non dice agli altri programmi quale setup c'è sull'auto. mybestlap segue quello
che fai nella pagina setup del gioco, come il gioco lo scrive nel suo log, e guarda la cartella dei
setup (`Saved Games\ACE\Car Setups`).

## Varianti

- **Carichi** o **salvi** un setup: quello è il setup in uso.
- **Contano anche le modifiche che non salvi.** Un giro fatto con "TEST03" più una modifica alla
  campanatura è una variante a sé: "TEST03 + campanatura Ant -1,9". Due uscite con gli stessi
  valori sono la stessa variante.
- Se poi salvi la variante con un nome, **i giri già fatti prendono quel nome**.
- Conta il setup in vigore quando **esci dai box**.
- Il carburante non conta: lo stesso setup con più o meno benzina è lo stesso setup.
- I nomi valgono per auto e pista: "TEST01" di un'auto non ha niente a che fare con "TEST01" di
  un'altra.

## Quando il setup non è noto

All'inizio di una sessione il gioco non dice quale setup c'è sull'auto. Finché non ne carichi o ne
salvi uno, il setup è "non ancora noto" (lo dice il suggerimento dell'icona) e quei giri restano a
parte come "setup non noto". Basta caricare il setup una volta nella pagina setup.

## Cancellare i setup

Se cancelli un setup nel gioco, **i suoi giri escono dall'archivio** e dal confronto, anche se lo
cancelli con mybestlap chiuso. I setup di prova che butti via non ingombrano il confronto.

## Quali giri contano

Per miglior giro, mediana e distacco, solo i **giri validi cominciati sulla linea**:

- il giro di lancio dai box non conta mai (la corsia box lo rende non valido);
- un giro che il gioco segna non valido (limiti della pista) non conta; l'overlay lo sa subito;
- "Torna ai box" a metà giro lo rende un giro **interrotto**;
- un giro molto più lungo del solito (un passaggio sulla linea che il gioco non ha contato) viene
  scartato.

Il gioco scrive il log a blocchi, a volte con un minuto o più di ritardo: un cambio di setup può
arrivare a mybestlap a giro finito. Il giro viene allora spostato sul setup giusto.
