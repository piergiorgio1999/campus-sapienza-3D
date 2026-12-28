# Recupero arretrati — cartografia e accesso ai dati, 28 dicembre 2026

Issue #6 — scope documentation. Rivalidazione delle fonti già citate nella cronologia di ricerca, partendo dall'indice `0040-ricognizione-arretrati.md` e dai CSV correnti.

## Evidenze recuperate e salvate

| ID integrato | Fonte istituzionale | Esito e limite |
|---|---|---|
| `LAZ-CTRN20-TIF` | [CTRN 2020, tavole TIF](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/831924ea-f8a7-11ee-9eea-0242ac130004/Carta%20Tecnica%20Regionale%20Numerica%20%28CTRN%29%20-%20Scala%201%3A5.000%20-%20v.%202020%20-%20Formato%20TIF.html) | Vestizione del DBGT 2020; tavole locali non acquisite; CRS effettivo non verificato |
| `LAZ-CTRN20-PDF` | [CTRN 2020, tavole PDF](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/068e96a2-fb23-11ee-a562-0242ac130004/Carta%20Tecnica%20Regionale%20Numerica%20%28CTRN%29%20-%20Scala%201%3A5.000%20-%20v.%202020%20-%20Formato%20PDF.html) | Vestizione dello stesso DBGT 2020; PDF locale non acquisito; non evidenza indipendente dal TIF |
| `LAZ-GEOPORTALE-OGC` | [Accesso ai livelli pubblici via WMS/WFS/WCS](https://geoportale.regione.lazio.it/faq/servizi-wms-wfs-wcs-come-accedere-da-remoto-ai-livelli-del-geoportale/) | Documentazione ufficiale di accesso; endpoint https://geoportale.regione.lazio.it/geoserver/ows; layer specifici non provati |
| `ROMA-GEOROMA-OGC` | [GeoRoma, servizi cartografici pubblici](https://geoportale.comune.roma.it/servizi/) | Documentazione ufficiale; WFS 1.0; interrogazione di layer specifici non effettuata |
| `ROM-AEROFOTOTECA` | [Aerofototeca comunale](https://geoportale.comune.roma.it/aerofototeca/) | Servizio di consultazione e download documentato; nessun fotogramma locale acquisito o licenza verificata |
| `SAP-CAMPUS-MAP` | [Città universitaria e sedi esterne, cartografia ufficiale](https://www.uniroma1.it/it/node/24128) | Pagina istituzionale con mappa stampabile; tavola non ispezionata; non fonte metrica |
| `LAZ-CTRN14-TIF` | [CTRN 2014, tavole TIF](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/1fa376e4-5440-11ec-a14e-0242ac140005/Carta%20Tecnica%20Regionale%20Numerica%20%28CTRN%29%20-%20Scala%201%3A5.000%20-%20v.%202014%20-%20Formato%20TIF.html) | Vestizione DBGT 2014; metadati indicano vector nonostante TIF; raster locale non acquisito |
| `LAZ-CTRN20-SIMBOLI` | [CTRN 2020, libretto dei simboli](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/6f1dbdca-2be6-11f0-a287-0242ac130004/CTRN%20v.%202020%20-%20Libretto%20dei%20simboli.html) | Metadati consultati; libretto non acquisito; estensione e CRS dichiarati incoerenti |
| `LAZ-DBGT14-AATT` | [DBGT 2014, classe area attrezzata del suolo](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/r_lazio%3A5691007d-d005-4b93-9634-8fb4/dbgt-v-2014-classe-area-attrezzata-del-suolo.html) | Classe AATT codice 020206; metadati verificati; geometrie locali non estratte |
| `SAP-PDTA-CARTOTECA` | [Cartoteca del Dipartimento PDTA](https://pdta.web.uniroma1.it/it/cartoteca) | Catalogo e patrimonio cartografico dichiarati; consultazione principalmente in sede; nessuna tavola locale acquisita |

### Riconciliazione preliminare degli alias storici

- `LAZ-OGC-PUBLIC`, `LAZ-OGC-SERVICES`: da confrontare con `LAZ-GEOPORTALE-OGC`.
- `ROM-GEOROMA-OGC`, `ROMA-GEOROMA-GEOSERVIZI`, `ROMA-OGC-WFS`, `ROMA-OGC-WMS`: riferimenti da riconciliare con `ROMA-GEOROMA-OGC`; la pagina ufficiale documenta entrambi i protocolli, non la verifica dei layer specifici.
- `ROMA-AEROFOTO-2022`: il servizio generale è ora documentato da `ROM-AEROFOTOTECA`, ma volo e fotogrammi 2022 nel campus non sono stati verificati.
- `SAP-MAP-24128`, `SAP-MAP-UFFICIALE`: riferimenti da confrontare con `SAP-CAMPUS-MAP`; non deduplicare altre mappe senza verificarne le tavole.
- Il catalogo TIF/PDF CTRN 2020 deriva dallo stesso DBGT: non conta come rilievo indipendente. La scheda TIF 2014 presenta indicazioni di licenza/formato incongruenti, conservate come limite.

La verifica usa i testi pubblici delle schede, non immagini o geometrie acquisite. Una fonte archivistica SIUSA candidata non è risultata accessibile tramite lo strumento e resta da rivalidare.

## Persistenza

- 10 voci aggiunte a `fonti.csv`: commit `f2547f715e1fa0f02e2578d0bac2d2d26e81dd23`.
- 10 voci aggiunte a `copertura.csv`: commit `2ade94f96ed41685db94006c88e15225c6ffc965`.
- `misure.csv` invariato: nessuna nuova misura geometrica verificata.
- Nessun dato geometrico inventato, nessuna tavola protetta ripubblicata. Nessuna modifica a main, mesh o CI. Project Status Digest e scope-guard non eseguiti: esclusivo aggiornamento documentale, non una PR.

Prossimo passaggio: confrontare gli altri ID storici per fonte e valore, recuperare le geometrie cartografiche pubbliche pertinenti, registrare con chiarezza eventuali limiti di copertura, licenza e accuratezza. Il recupero integrale non è ancora concluso.
