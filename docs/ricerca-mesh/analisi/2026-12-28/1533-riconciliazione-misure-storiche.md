# Riconciliazione delle misure storiche — 28 dicembre 2026

Controllo dei registri al commit c8123fdfda1d085bf493d2d94400c748b257bb69. Le tre voci dell'indice storico del 27 dicembre ore 20:05 sono chiavi di misure, non ID di nuove fonti. La verifica del registro esistente consente questo raccordo senza aggiungere righe duplicate:

| Identificativo storico | Riga già presente in misure.csv (edificio, grandezza) | Fonte censita | Stato |
|---|---|---|---|
| CU013-HIST-SURF-1935 | Fisica, superficie storica | SAP-PM-6639 | già registrata; riferimento storico |
| CU013-HIST-VOL-1935 | Fisica, volume storico | SAP-PM-6639 | già registrata; riferimento storico |
| CU-AXIS-HIST-WIDTH | Campus, larghezza storica viale principale | SAP-MAT-ARCH | già registrata; riferimento storico |

Le misure sono riferimenti storici, non rilievi attuali; non vanno trasferite automaticamente a geometrie correnti o ad altri edifici. Nessun nuovo valore aggiunto.

## Alias bibliografico
SAP-MAT-ARCH-105 è il riferimento breve alla scheda dipartimentale già registrata come SAP-MAT-ARCH. Entrambi gli URL puntano alla stessa descrizione storica: [scheda](https://www.mat.uniroma1.it/it/architettura-delledificio), [riferimento breve](https://www.mat.uniroma1.it/node/105/). Non è una fonte indipendente.

## Stato
90 righe fonte, 28 misure, 84 coperture; 64 corrispondenze esatte ID fonte su 206 candidati storici. Le tre chiavi di misure già registrate e l'alias sopra sono ora riconciliati separatamente. La cronologia disponibile resta troncata. Nessun nuovo rilievo, nessuna implementazione, nessuna modifica al ramo main (verificato 04536f21a17da3cf1d932aa67527c5eb5e4cbd0d).
