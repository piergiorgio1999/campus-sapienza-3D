# Terza riconciliazione degli arretrati — 28 dicembre 2026, ciclo 03:20 Roma

Confronto con il [registro storico](0040-ricognizione-arretrati.md) e il [recupero precedente](0245-recupero-architettura.md). L'iterazione oraria non ha registrato ulteriori commit; recupero indipendente di sei schede documentarie.

- **LAZ-CTRN2014** — [Carta Tecnica Regionale Numerica 1:5000 v. 2014](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/r_lazio%3A1d807105-0f5c-4d5d-b910-f941/carta-tecnica-regionale-numerica-ctrn-scala-15000-v-2014.html). Vestizione DBGT2014 da voli AGEA 2014; distinta scheda generale, non fonte indipendente dal TIF; raster non acquisito.
- **LAZ-DBGT14-MNMAU-P** — [DBGT 2014 - Manufatto monumentale e di arredo urbano, puntuale](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/r_lazio%3Aed1d82df-ca57-47e2-ba71-b297/dbgt-v-2014-classe-manufatto-monumentale-e-di-arredo-urbano-puntuale.html). Classe MN_MAU codice 020202; geometrie locali e licenza effettiva non verificate.
- **ROM-GEOROMA-CAT** — [Geoportale Roma Capitale - catalogo banche dati](https://geoportale.comune.roma.it/catalogo/). Elenco delle cartografie e ortofoto di varie epoche; non prova di accesso o riuso dei singoli layer; dati locali non acquisiti.
- **ROMA-GEODB-GEODETICO** — [Geodatabase topografico](https://geoportale.comune.roma.it/geodatabasetopografico/). Pagina istituzionale descrive la rete di riferimenti topografici; nessuna coordinata o monografia acquisita; pertinenza locale non verificata.
- **SAP-DSDRA-ARCH-DISEGNI** — [Archivio dei Disegni e Fototeca](https://dsdra.web.uniroma1.it/it/archivio-dei-disegni-e-fototeca). Descrizione ufficiale; accesso documentale soggetto ad autorizzazione, non acquisito; complementare a SAP-IRIS-1556200.
- **SAP-DST-AEROFOTO** — [Laboratorio di fotointerpretazione e cartografia numerica](https://dst.web.uniroma1.it/index.php/it/laboratorio-di-fotointerpretazione-e-cartografia-numerica). Collezione storica dichiarata: Volo Italia 1988-89 in concessione, parte Volo GAI 1954; copertura campus e riuso non verificati.

**Alias verificati**:
- SAP-MAT-ARCH-105 rinvia alla medesima pagina architettonica già registrata in SAP-MAT-ARCH. Il riferimento storico ai 60 m è già in misure.csv; nessuna duplicazione.
- SAP-HBIM-CAMPUS-2025 ([articolo](https://www.mdpi.com/2571-9408/8/4/114)) è lo stesso lavoro presente in SAP-IRIS-1735974; usare il riferimento all'edizione editoriale come riscontro, non come prova indipendente.
- LAZ-CTRN2014 descrive lo stesso prodotto cartografico di LAZ-CTRN14-TIF in una scheda generale distinta: CRS indicato EPSG:3857 anziché EPSG:4326 della scheda di distribuzione. Non confondere il CRS dei metadati con quello dei file.

**LiDAR:** MASE-LAZ-LIDAR-2M non ancora riconciliato. Il [documento ministeriale 2016, p. 193 PDF](https://www.mase.gov.it/sites/default/files/archivio_immagini/Silvia%20Velo/tnec-llgg_nazionali_difesa_della_costa_dallerosione_9nov2016.pdf#page=193) descrive rilievi DTM costieri a 2 m: non dimostra copertura del campus. Il disciplinare nazionale 2013 riguarda aree fluviali selezionate e non prova disponibilità locale. Non acquisita alcuna nuvola di punti o griglia locale; non attribuire questa risoluzione alla Città Universitaria.

**Esito:** +6 fonti, +6 coperture, nessuna nuova misura. Commit fonti: 09a89cca3940516075cd8738099f0a3a58eb967a; copertura: 2065f12d150729cb9ccd5f35708c1ffcdc520842. Nessuna modifica alla mappa o a main, nessun accesso a cataloghi riservati, nessun test di geometria.
