---
title: Garmin e Renpho
description: Una dashboard che riunisce gli allenamenti di Garmin Connect e le misurazioni della bilancia Renpho per ottenere valori aggregati su corsa, palestra e composizione corporea nel tempo.
repository: https://github.com/giuseppefrattura/python-garminconnect
---

## Perché l’ho costruito

Avevo bisogno di avere **valori aggregati** sui miei allenamenti — mettendo insieme sia le sessioni di **corsa** sia quelle in **palestra** — senza dover saltare da una schermata all’altra di app diverse. Ho quindi realizzato una dashboard unica che raccoglie automaticamente i dati da Garmin Connect e dalla bilancia Renpho per leggerli in un’unica vista nel tempo.

## Quanto è stata intensa la corsa?

Due corse della stessa durata possono richiedere sforzi molto diversi. Per confrontarle, la dashboard mostra quanto tempo hai trascorso in ciascuna delle cinque zone di frequenza cardiaca, dal riscaldamento allo sforzo massimo.

## I progressi in palestra

Per ogni esercizio puoi seguire l’evoluzione dei carichi e del volume totale sollevato. Se Garmin assegna nomi diversi allo stesso movimento, puoi raggrupparli sotto un’unica voce per confrontare le sessioni.

I servizi di sincronizzazione salvano in PostgreSQL lo storico degli allenamenti e delle misurazioni Renpho. Puoi così consultare i dati sulla composizione corporea insieme a quelli delle settimane di allenamento.
