# Corpus documentale — Città Universitaria Sapienza

Archivio incrementale per il modello 3D georeferenziato del campus di Piazzale Aldo Moro. Include documentazione architettonica interna ed esterna pubblica e riutilizzabile. I registri CSV contengono evidenze documentali e misure con i rispettivi limiti; la presenza di una fonte non implica acquisizione delle geometrie.

## Struttura prevista

- `fonti.csv`: ID stabile, titolo, ente, URL, data di accesso, epoca, edificio, categoria, formato, scala/risoluzione, CRS, licenza, classe di qualità, limiti.
- `misure.csv`: ID edificio/elemento, grandezza, valore, unità, metodo, incertezza documentata, ID fonte, pagina/tavola, stato (documentata/stimata/ipotesi).
- `copertura.csv`: edificio × categoria documentale, con riferimenti alle evidenze e lacune.
- `analisi/AAAA-MM-GG/HHMM.md`: risultati incrementali, verifiche e conflitti, miglioramenti e prossime ricerche.
- `derivati/`: geometrie e dati derivati soltanto quando provenienza, metodo e licenza consentono la pubblicazione.

## Metodo

1. Leggere il corpus prima della ricerca e deduplicare fonti e misure.
2. Dare priorità a planimetrie quotate, prospetti, sezioni, CAD/BIM, cartografia tecnica, rilievi topografici, ortofoto, dati altimetrici e fotografie. Includere piante e sezioni architettoniche degli interni legittimamente pubblicate, materiali e finiture, immagini degli ambienti pubblici e informazioni storiche utili.
3. Verificare fonti, licenze, date, scala e copertura. Classi A (rilievo/elaborato primario), B (dato documentale/cartografico attendibile), C (dato indiretto). Non confondere autorevolezza e precisione.
4. Migliorare iterativamente la copertura e la qualità delle evidenze, sostituendo stime con misure documentate quando possibile e conservando la cronologia Git.
5. Non inventare dati, non pubblicare dettagli operativi sensibili, informazioni personali o materiali non autorizzati. Per materiali non redistribuibili conservare solo metadati e link leciti. Nessuna immagine generata artificialmente.
6. Limitare le modifiche a questa cartella e rispettare il workflow del repository (issue #6, scope documentation, branch dedicato; nessun bypass di CI o protezioni).
