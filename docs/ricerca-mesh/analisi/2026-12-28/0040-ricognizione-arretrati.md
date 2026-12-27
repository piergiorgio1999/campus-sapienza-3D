# Ricognizione degli arretrati del corpus — 28 dicembre 2026

Issue #6, scope `documentation`. Inventario di riconciliazione estratto dai report di ricerca storici: **non è un nuovo rilievo** e non certifica la validità dei dati candidati. Base del confronto: branch `research/6-corpus-mesh`, commit `b4cd05825269583e80715e05087ffac89016e173`.

## Metodo e limiti

- Percorsa tutta la cronologia accessibile fino alla fine della paginazione (168 messaggi complessivi, 41 pagine). Esaminate 160 risposte pertinenti, dal 2026-12-21 12:02 al 2026-12-28 00:34 (Europe/Rome). Le risposte sono contrassegnate come troncate dal lettore: le porzioni non restituite richiedono recupero; non si certifica la completezza di tutti i dati.
- Identificati 206 codici unici nelle risposte accessibili, di cui 27 con corrispondenza esatta nel registro fonti; 179 senza corrispondenza esatta. NON sono altrettante fonti mancanti: ricorrono alias, misure e duplicati.
- 93 identificativi con collegamento pubblico recuperato nella stessa riga della ricerca storica. I link sono **piste storiche da rivalidare**, non verifiche web nuove; conservati solo collegamenti documentali pubblici, senza materiali originali o riferimenti alla conversazione privata.
- Prima della promozione nei CSV, controllare articolo/tavola, data, licenza, pertinenza geografica, scala/CRS se applicabili, deduplicare per URL e contenuto. Non utilizzare descrizioni di progetti come file geometrici acquisiti. Conservare le misure già registrate (25 righe) e distinguere affermazioni storiche, stime e dati acquisiti.
- Project Status Digest e scope-guard non eseguiti; questa ricognizione è un report documentale, non una PR, non modifica mesh, main, CI o configurazioni. Scope controllato leggendo issue #6 e scope-map.json.

## Indice delle evidenze da riconciliare

| ID storico | Prima occorrenza accessibile | Occorrenze nei report (date) | Riscontro preliminare | Riferimenti pubblici recuperati |
|---|---|---:|---|---|
| `ADS-IT-MUST-GUI001-002258` | 2026-12-26 16:58 | 1 | Da riconciliare | URL da recuperare |
| `ARCHIDIAP-CAMPUS-2023` | 2026-12-25 22:58 | 1 | Da riconciliare | URL da recuperare |
| `ARCHIDIAP-CU-2023` | 2026-12-27 20:58 | 1 | Da riconciliare | URL da recuperare |
| `ARCHIDIAP-FISICA-2014` | 2026-12-26 00:02 | 1 | Da riconciliare | URL da recuperare |
| `CNR-HRDTM5M-13` | 2026-12-27 19:00 | 1 | ID presente | URL da recuperare |
| `CNR-HRDTM5M-13-MASK` | 2026-12-27 19:00 | 1 | ID presente | URL da recuperare |
| `CU-AXIS-HIST-WIDTH` | 2026-12-27 20:05 | 1 | Evidenza metrica: confrontare misure.csv | URL da recuperare |
| `CU013-HIST-SURF-1935` | 2026-12-27 20:05 | 1 | Evidenza metrica: confrontare misure.csv | URL da recuperare |
| `CU013-HIST-VOL-1935` | 2026-12-27 20:05 | 1 | Evidenza metrica: confrontare misure.csv | URL da recuperare |
| `ENEA-RSE-501-DBGT` | 2026-12-27 02:04 | 1 | Da riconciliare | URL da recuperare |
| `GETTY-KIM-MAT-2018` | 2026-12-25 09:59 | 1 | Da riconciliare | URL da recuperare |
| `ICCD-AFN-WEBGIS` | 2026-12-25 19:59 | 1 | Da riconciliare | URL da recuperare |
| `INGV-TINITALY-11` | 2026-12-25 18:55 | 1 | ID presente | URL da recuperare |
| `ITA-DBGT-SPEC-2011-P2` | 2026-12-26 05:04 | 1 | Da riconciliare | URL da recuperare |
| `LAZ-CTRN14-TIF` | 2026-12-22 02:04 | 1 | Da riconciliare | [CTRN 2014 — formato TIF](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/1fa376e4-5440-11ec-a14e-0242ac140005/Carta%20Tecnica%20Regionale%20Numerica%20%28CTRN%29%20-%20Scala%201%3A5.000%20-%20v.%202014%20-%20Formato%20TIF.html) |
| `LAZ-CTRN20-PDF` | 2026-12-22 01:01 | 1 | Da riconciliare | [CTRN 2020 — formato PDF](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/068e96a2-fb23-11ee-a562-0242ac130004/Carta%20Tecnica%20Regionale%20Numerica%20%28CTRN%29%20-%20Scala%201%3A5.000%20-%20v.%202020%20-%20Formato%20PDF.html) |
| `LAZ-CTRN20-SIMBOLI` | 2026-12-22 02:04 | 1 | Da riconciliare | [CTRN 2020 — Libretto dei simboli](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/6f1dbdca-2be6-11f0-a287-0242ac130004/CTRN%20v.%202020%20-%20Libretto%20dei%20simboli.html) |
| `LAZ-CTRN20-TIF` | 2026-12-22 01:01 | 1 | Da riconciliare | [CTRN 2020 — formato TIF](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/831924ea-f8a7-11ee-9eea-0242ac130004/Carta%20Tecnica%20Regionale%20Numerica%20%28CTRN%29%20-%20Scala%201%3A5.000%20-%20v.%202020%20-%20Formato%20TIF.html) |
| `LAZ-CTRN2014` | 2026-12-22 02:04 | 1 | Da riconciliare | [CTRN 2014 — catalogo generale](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/r_lazio%3A1d807105-0f5c-4d5d-b910-f941/carta-tecnica-regionale-numerica-ctrn-scala-15000-v-2014.html) |
| `LAZ-CTRN2020` | 2026-12-21 22:04 | 1 | Da riconciliare | URL da recuperare |
| `LAZ-DBGT-2020-SHP` | 2026-12-25 02:03 | 1 | Da riconciliare | URL da recuperare |
| `LAZ-DBGT-SPEC` | 2026-12-24 11:01 | 1 | ID presente | URL da recuperare |
| `LAZ-DBGT14-AATT` | 2026-12-21 22:04 | 2 | Da riconciliare | [Aree attrezzate del suolo](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/r_lazio%3A5691007d-d005-4b93-9634-8fb4/dbgt-v-2014-classe-area-attrezzata-del-suolo.html) |
| `LAZ-DBGT14-COPERTURE` | 2026-12-21 22:04 | 2 | ID presente | [DBGT — Elemento di copertura](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/r_lazio%3A698ae8f0-560f-4f8d-984e-f52a/dbgt-v-2014-classe-elemento-di-copertura.html) |
| `LAZ-DBGT14-CV-LIV` | 2026-12-26 07:02 | 2 | Da riconciliare | URL da recuperare |
| `LAZ-DBGT14-CVLIV` | 2026-12-24 11:01 | 3 | ID presente | URL da recuperare |
| `LAZ-DBGT14-MN-MAU` | 2026-12-27 18:03 | 1 | Da riconciliare | URL da recuperare |
| `LAZ-DBGT14-MN-MAU-A` | 2026-12-24 11:01 | 3 | Da riconciliare | URL da recuperare |
| `LAZ-DBGT14-MNMAU` | 2026-12-26 22:55 | 1 | URL condiviso: LAZ-DBGT14-MNMAU-A | [Manufatti monumentali e arredo urbano](https://geodati.gov.it/geoportale/visualizzazione-metadati/scheda-metadati?metadataid=r_lazio%3Aa85c2338-3bdc-497e-a792-7d4e) |
| `LAZ-DBGT14-MNMAU-A` | 2026-12-23 00:00 | 1 | URL condiviso: LAZ-DBGT14-MNMAU | [Manufatti monumentali — poligonale](https://geodati.gov.it/geoportale/visualizzazione-metadati/scheda-metadati?metadataid=r_lazio%3Aa85c2338-3bdc-497e-a792-7d4e) |
| `LAZ-DBGT14-MNMAU-P` | 2026-12-23 00:00 | 1 | Da riconciliare | [Manufatti monumentali — puntuale](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/r_lazio%3Aed1d82df-ca57-47e2-ba71-b297/dbgt-v-2014-classe-manufatto-monumentale-e-di-arredo-urbano-puntuale.html) |
| `LAZ-DBGT14-SHP` | 2026-12-24 02:02 | 5 | ID presente | [DBGT 2014 – Shapefile](https://geoportale.regione.lazio.it/catalogue/csw_to_extra_format/82ef612c-5440-11ec-b43d-0242ac140005/Database%20GeoTopografico%20%28DBGT%29%20-%20Scala%201%3A5.000%20-%20v.%202014%20-%20Formato%20Shapefile.html) |
| `LAZ-DBGT20-SHP` | 2026-12-21 22:56 | 7 | ID presente | URL da recuperare |
| `LAZ-DBGT20-SQL` | 2026-12-24 02:02 | 2 | ID presente | URL da recuperare |
| `LAZ-DBGT2014-ARREDO-P` | 2026-12-24 01:02 | 1 | Da riconciliare | URL da recuperare |
| `LAZ-DBGT2020-SHP` | 2026-12-24 01:02 | 2 | Da riconciliare | URL da recuperare |
| `LAZ-DBGT2020-SQLITE` | 2026-12-24 01:02 | 2 | Da riconciliare | URL da recuperare |
| `LAZ-GEOPORTALE-OGC` | 2026-12-22 09:59 | 2 | URL condiviso: LAZ-OGC-SERVICES | [Servizi cartografici WMS/WFS/WCS](https://geoportale.regione.lazio.it/faq/servizi-wms-wfs-wcs-come-accedere-da-remoto-ai-livelli-del-geoportale/) |
| `LAZ-OD-CTRN14-ROMA` | 2026-12-27 02:58 | 1 | Da riconciliare | URL da recuperare |
| `LAZ-OGC-PUBLIC` | 2026-12-25 06:55 | 1 | Da riconciliare | URL da recuperare |
| `LAZ-OGC-SERVICES` | 2026-12-21 18:01 | 4 | URL condiviso: LAZ-GEOPORTALE-OGC | [Documentazione ufficiale WMS/WFS/WCS](https://geoportale.regione.lazio.it/faq/servizi-wms-wfs-wcs-come-accedere-da-remoto-ai-livelli-del-geoportale/) |
| `LAZ-TERRIG-WMS` | 2026-12-21 22:56 | 1 | Da riconciliare | URL da recuperare |
| `MANCHESTER-PAGANO-FISICA` | 2026-12-26 00:02 | 1 | Da riconciliare | URL da recuperare |
| `MASE-LAZ-DSM-LAST-1M` | 2026-12-25 04:01 | 1 | Da riconciliare | URL da recuperare |
| `MASE-LAZ-DSM-LAST-2M` | 2026-12-25 04:01 | 1 | Da riconciliare | URL da recuperare |
| `MASE-LAZ-DTM-1M` | 2026-12-25 04:01 | 1 | Da riconciliare | URL da recuperare |
| `MASE-LAZ-DTM-2M` | 2026-12-25 04:01 | 1 | Da riconciliare | URL da recuperare |
| `MASE-LAZ-LIDAR-2M` | 2026-12-27 13:03 | 2 | Da riconciliare | URL da recuperare |
| `MASE-PST-LAZ-DSML-1M` | 2026-12-25 18:00 | 1 | Da riconciliare | URL da recuperare |
| `MASE-PST-LAZ-DSML-2M` | 2026-12-25 18:00 | 1 | Da riconciliare | URL da recuperare |
| `MASE-PST-LAZ-DTM-1M` | 2026-12-25 18:00 | 1 | Da riconciliare | URL da recuperare |
| `MASE-PST-LAZ-DTM-2M` | 2026-12-25 18:00 | 1 | Da riconciliare | URL da recuperare |
| `MAXXI-ATLANTE-SAP-2022` | 2026-12-25 20:56 | 1 | Da riconciliare | URL da recuperare |
| `MIC-MUST` | 2026-12-21 23:58 | 1 | Da riconciliare | [Scheda Ministero della Cultura](https://cultura.gov.it/luogo/must-museo-universitario-di-scienze-della-terra) |
| `MIC-SIUSA-45889` | 2026-12-26 16:00 | 1 | Da riconciliare | URL da recuperare |
| `MIC-SIUSA-493170` | 2026-12-26 14:59 | 2 | Da riconciliare | [Inventario del patrimonio architettonico](https://siusa-archivi.cultura.gov.it/cgi-bin/siusa/pagina.pl?Chiave=493170&RicLin=en&RicSez=fondi&RicTipoScheda=ca&RicVM=indice&TipoPag=comparc); [Archivio del patrimonio architettonico della Città Universitaria](https://siusa-archivi.cultura.gov.it/cgi-bin/siusa/pagina.pl?Chiave=493170&RicProgetto=architetti&TipoPag=comparc) |
| `ROM-AEROFOTOTECA` | 2026-12-23 07:03 | 1 | Da riconciliare | [Aerofototeca comunale](https://geoportale.comune.roma.it/aerofototeca/) |
| `ROM-GEOROMA-CAT` | 2026-12-23 07:03 | 1 | Da riconciliare | [Catalogo delle banche dati](https://geoportale.comune.roma.it/catalogo/) |
| `ROM-GEOROMA-OGC` | 2026-12-23 07:03 | 1 | URL condiviso: ROMA-GEOROMA-OGC | [Servizi cartografici OGC](https://geoportale.comune.roma.it/servizi/) |
| `ROM-GEOROMA-PNMETRO` | 2026-12-23 07:03 | 1 | URL condiviso: ROM-GEOROMA-PRG1163632 | [Progetto di acquisizione geospaziale](https://www.comune.roma.it/web/it/attivita-progetto.page?contentId=PRG1163632) |
| `ROM-GEOROMA-PRG1163632` | 2026-12-23 07:59 | 1 | URL condiviso: ROM-GEOROMA-PNMETRO | [Progetto di acquisizione geospaziale](https://www.comune.roma.it/web/it/attivita-progetto.page?contentId=PRG1163632) |
| `ROM-GEOROMA-SIT` | 2026-12-23 07:59 | 1 | Da riconciliare | [Documentazione istituzionale GeoRoma](https://www.comune.roma.it/web/it/geoportale-di-roma-capitale.page) |
| `ROM-PNMETRO-V6-2026` | 2026-12-23 07:59 | 1 | Da riconciliare | [Piano operativo, pagina interna 12](https://pnmetroplus.gov.it/wp-content/uploads/2026/07/Piano-Operativo-Roma-Capitale-v.-6-del-23.04.2026-2.pdf#page=18) |
| `ROMA-AEROFOTO-2022` | 2026-12-25 19:59 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-ATLANTE-2026` | 2026-12-23 20:00 | 1 | URL condiviso: ROMA-ATLANTE-20260703 | [Gemello digitale di Roma](https://www.comune.roma.it/web/it/notizia/roma-ha-il-suo-gemello-digitale-nasce-nuovo-atlante-di-roma-capitale.page) |
| `ROMA-ATLANTE-20260703` | 2026-12-21 15:58 | 1 | URL condiviso: ROMA-ATLANTE-2026 | [Gemello digitale comunale](https://www.comune.roma.it/web/it/notizia/roma-ha-il-suo-gemello-digitale-nasce-nuovo-atlante-di-roma-capitale.page) |
| `ROMA-GEO-ATLANTE` | 2026-12-21 12:02 | 2 | Da riconciliare | [Atlante del Patrimonio](https://geoportale.comune.roma.it/atlante/) |
| `ROMA-GEOCAT` | 2026-12-23 22:02 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-GEODB-GEODETICO` | 2026-12-23 20:00 | 1 | Da riconciliare | [Geodatabase topografico](https://geoportale.comune.roma.it/geodatabasetopografico/) |
| `ROMA-GEODETIC-DB` | 2026-12-26 03:57 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-GEOMEDIA-2169` | 2026-12-23 23:03 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-GEOROMA-GEOSERVIZI` | 2026-12-26 02:57 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-GEOROMA-OGC` | 2026-12-23 20:00 | 1 | URL condiviso: ROM-GEOROMA-OGC | [Servizi cartografici interoperabili](https://geoportale.comune.roma.it/servizi/) |
| `ROMA-GEOROMA-PORTAL` | 2026-12-21 15:58 | 1 | Da riconciliare | [GeoRoma](https://geoportale.comune.roma.it/geo_roma/) |
| `ROMA-GEOROMA-PRG1163632` | 2026-12-24 00:00 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-GEOSERVER` | 2026-12-23 22:02 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-OGC-WFS` | 2026-12-26 03:57 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-OGC-WMS` | 2026-12-26 03:57 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-PNMETRO-2026-V6` | 2026-12-25 18:55 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-TUR-CAMPUS` | 2026-12-26 09:03 | 2 | Da riconciliare | URL da recuperare |
| `ROMA-TUR-CU` | 2026-12-23 19:03 | 2 | Da riconciliare | URL da recuperare |
| `ROMA-TURISMO-MUST` | 2026-12-21 23:58 | 1 | Da riconciliare | URL da recuperare |
| `ROMA-WFS-VOLUMI2020` | 2026-12-23 22:02 | 1 | Da riconciliare | URL da recuperare |
| `SAP-AGE-BIM-2024-0408` | 2026-12-25 14:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-AGE-BIM-2024-CSA` | 2026-12-27 04:58 | 1 | Da riconciliare | URL da recuperare |
| `SAP-AGE-CSA-AQ-DIG-2024` | 2026-12-23 06:03 | 1 | URL condiviso: SAP-AGE-PROT-BIM-2024 | [Capitolato per l'aggiornamento e la verifica dei modelli informativi digitali](https://gareappalti.web.uniroma1.it/sites/default/files/2025-09/CSA_AQ%20SERVIZIO%20DI%20SUPPORTO%20ALLA%20DIGITALIZZAZIONE.pdf#page=1) |
| `SAP-AGE-CSA-DIG-CU-2024` | 2026-12-23 06:03 | 1 | URL condiviso: SAP-AGE-DIGITAL-2024 | [Capitolato del servizio di rilievo e digitalizzazione degli edifici della Città Universitaria](https://gareappalti.web.uniroma1.it/sites/default/files/2025-09/CSA%20SERVIZIO%20DI%20DIGITALIZZAZIONE%20CU.pdf#page=1) |
| `SAP-AGE-CSA-DIGITAL-20240408` | 2026-12-27 14:03 | 1 | Da riconciliare | URL da recuperare |
| `SAP-AGE-CU-2013-TAVA` | 2026-12-25 14:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-AGE-DIGITAL-2024` | 2026-12-22 09:04 | 1 | URL condiviso: SAP-AGE-CSA-DIG-CU-2024 | [Capitolato del servizio di rilievo e digitalizzazione](https://gareappalti.web.uniroma1.it/sites/default/files/2025-09/CSA%20SERVIZIO%20DI%20DIGITALIZZAZIONE%20CU.pdf#page=1) |
| `SAP-AGE-DIGITAL-20240408` | 2026-12-24 21:01 | 1 | Da riconciliare | URL da recuperare |
| `SAP-AGE-DIGITAL-SECTOR` | 2026-12-27 15:02 | 1 | Da riconciliare | [Settore digitalizzazione edilizia](https://www.uniroma1.it/it/pagina/settore-digitalizzazione-processo-edilizio-e-fascicolo-digitale-dellopera) |
| `SAP-AGE-DIGITALIZZAZIONE` | 2026-12-26 19:02 | 2 | Da riconciliare | URL da recuperare |
| `SAP-AGE-PLAN-2013-A` | 2026-12-24 17:56 | 2 | Da riconciliare | URL da recuperare |
| `SAP-AGE-PROT-BIM-2024` | 2026-12-27 15:02 | 1 | URL condiviso: SAP-AGE-CSA-AQ-DIG-2024 | [Capitolato di supporto alla digitalizzazione](https://gareappalti.web.uniroma1.it/sites/default/files/2025-09/CSA_AQ%20SERVIZIO%20DI%20SUPPORTO%20ALLA%20DIGITALIZZAZIONE.pdf#page=5) |
| `SAP-ARCH-BIM-CONOSCENZA` | 2026-12-27 15:02 | 1 | Da riconciliare | [I modi del modello. Il BIM per la conoscenza](https://www.architettura.uniroma1.it/en/node/1708) |
| `SAP-ARCHDIG-ARDISMOD-197-1` | 2026-12-26 16:58 | 1 | Da riconciliare | URL da recuperare |
| `SAP-ARCHIDIAP-CAMPUS` | 2026-12-21 12:02 | 6 | ID presente | [Città Universitaria di Roma](https://archidiap.com/opera/citta-universitaria-di-roma/) |
| `SAP-ARCHIDIAP-CAMPUS-2023` | 2026-12-26 11:00 | 1 | Da riconciliare | URL da recuperare |
| `SAP-ARCHIDIAP-CAMPUS-TAV` | 2026-12-22 17:57 | 1 | URL condiviso: SAP-CAMPUS-TAV-1985 | [Tavole di disegno della Città Universitaria — PDF](https://archidiap.com/beta/assets/uploads/2023/04/Tavole-di-Disegno_La-citta-universitaria-di-Roma_Seminario-internazionale-di-progettazione.pdf) |
| `SAP-ARCHIDIAP-CAPPELLA` | 2026-12-21 13:01 | 1 | Da riconciliare | [Cappella della Divina Sapienza](https://archidiap.com/opera/cappella-della-divina-sapienza/) |
| `SAP-ARCHIDIAP-CHIM` | 2026-12-21 12:02 | 2 | Da riconciliare | [Istituto di Chimica](https://archidiap.com/opera/istituto-di-chimica/) |
| `SAP-ARCHIDIAP-CU` | 2026-12-24 19:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-ARCHIDIAP-DOPOLAVORO` | 2026-12-22 17:57 | 1 | Da riconciliare | [Ex Dopolavoro e Circolo del Littorio](https://archidiap.com/opera/ex-dopolavoro-e-circolo-del-littorio/) |
| `SAP-ARCHIDIAP-FARMACOL` | 2026-12-21 12:02 | 3 | ID presente | [Istituto di Farmacologia](https://archidiap.com/opera/istituto-di-farmacologia/) |
| `SAP-ARCHIDIAP-FISIO` | 2026-12-21 12:02 | 1 | Da riconciliare | [Istituto di Fisiologia generale](https://archidiap.com/opera/istituto-di-fisiologia-generale/) |
| `SAP-ARCHIDIAP-MAT` | 2026-12-22 05:58 | 5 | URL condiviso: SAP-ARCHIDIAP-MAT-REST | [Scuola di Matematica — Gio Ponti](https://archidiap.com/opera/scuola-di-matematica/); [Istituto di Matematica — ArchiDiAP](https://archidiap.com/opera/istituto-di-matematica/) |
| `SAP-ARCHIDIAP-MAT-REST` | 2026-12-22 08:03 | 1 | URL condiviso: SAP-ARCHIDIAP-MAT | [Istituto di Matematica — trasformazioni](https://archidiap.com/opera/istituto-di-matematica/) |
| `SAP-ARCHIDIAP-MEDLEG` | 2026-12-21 12:02 | 3 | ID presente | [Istituto di Medicina Legale](https://archidiap.com/opera/istituto-di-medicina-legale-e-delle-assicurazioni/) |
| `SAP-ARCHST-PATRIM` | 2026-12-26 14:59 | 1 | URL condiviso: SAP-AS-AVVISO-20261013 | [Archivio storico Sapienza](https://www.uniroma1.it/it/pagina/archivio-storico) |
| `SAP-ARDISMOD-197-1` | 2026-12-25 11:02 | 1 | Da riconciliare | URL da recuperare |
| `SAP-AS-AVVISO-20261013` | 2026-12-27 09:01 | 1 | URL condiviso: SAP-ARCHST-PATRIM | [Archivio storico Sapienza](https://www.uniroma1.it/it/pagina/archivio-storico) |
| `SAP-AS-CERUR-SPARITA` | 2026-12-26 00:02 | 1 | Da riconciliare | URL da recuperare |
| `SAP-AS-PACU` | 2026-12-23 13:01 | 1 | Da riconciliare | URL da recuperare |
| `SAP-ATMOS-2024-347` | 2026-12-25 08:03 | 2 | ID presente | URL da recuperare |
| `SAP-BIB-SPANO-UNIROMA` | 2026-12-24 15:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-BOT-ARCHIDIAP` | 2026-12-24 04:03 | 1 | Da riconciliare | URL da recuperare |
| `SAP-BOT-DBA` | 2026-12-24 04:03 | 1 | Da riconciliare | URL da recuperare |
| `SAP-BOT-ERB2024` | 2026-12-24 04:03 | 1 | Da riconciliare | URL da recuperare |
| `SAP-BSS-2025` | 2026-12-27 09:55 | 1 | Da riconciliare | URL da recuperare |
| `SAP-CAMPUS-MAP` | 2026-12-23 16:59 | 2 | Da riconciliare | [Cartografia ufficiale Sapienza](https://www.uniroma1.it/it/node/24128) |
| `SAP-CAMPUS-MAP-CU` | 2026-12-26 02:01 | 1 | Da riconciliare | URL da recuperare |
| `SAP-CAMPUS-TAV-1985` | 2026-12-21 18:01 | 1 | URL condiviso: SAP-ARCHIDIAP-CAMPUS-TAV | [PDF delle tavole urbanistiche](https://archidiap.com/beta/assets/uploads/2023/04/Tavole-di-Disegno_La-citta-universitaria-di-Roma_Seminario-internazionale-di-progettazione.pdf) |
| `SAP-CERUR-SPARITA` | 2026-12-27 09:01 | 1 | URL condiviso: SAP-PMS-CERUR | [La Città Universitaria sparita](https://polomuseale.web.uniroma1.it/it/sapienzasparita) |
| `SAP-CU-MAP-DSS` | 2026-12-25 14:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-CU002-ARCHIDIAP` | 2026-12-25 12:59 | 1 | Da riconciliare | [Scheda architettonica ArchiDiAP](https://archidiap.com/opera/facolta-di-giurisprudenza-e-scienze-politiche/) |
| `SAP-CU002-BUG-2025` | 2026-12-25 12:59 | 1 | Da riconciliare | [Biblioteca unificata di Giurisprudenza](https://bisg.web.uniroma1.it/it/biblioteca-unificata-di-giurisprudenza-0) |
| `SAP-CU002-CDA-455-2017` | 2026-12-25 12:59 | 1 | Da riconciliare | [Delibera 455/2017 – Sopraelevazione](https://www.uniroma1.it/sites/default/files/field_file_allegati/delibera455_05_12_2017.pdf#page=6) |
| `SAP-CU002-DIDATTICA` | 2026-12-25 12:59 | 1 | Da riconciliare | [Documentazione degli ambienti didattici](https://giurisprudenza.web.uniroma1.it/it/aule) |
| `SAP-DG-2021-DIGITAL-TWIN` | 2026-12-25 15:57 | 2 | Da riconciliare | URL da recuperare |
| `SAP-DG-RELAZIONE-2021-P152` | 2026-12-27 15:02 | 1 | Da riconciliare | URL da recuperare |
| `SAP-DIMHENSION-ICE647-2025` | 2026-12-25 16:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-DMA-DOPOLAVORO-2022` | 2026-12-22 09:04 | 1 | Da riconciliare | URL da recuperare |
| `SAP-DSDRA-AD` | 2026-12-23 13:01 | 1 | Da riconciliare | URL da recuperare |
| `SAP-DSDRA-ARCH-DISEGNI` | 2026-12-27 09:01 | 1 | Da riconciliare | [Archivio dei Disegni e Fototeca](https://dsdra.web.uniroma1.it/it/archivio-dei-disegni-e-fototeca) |
| `SAP-DSDRA-LIRALAB` | 2026-12-27 14:03 | 1 | Da riconciliare | URL da recuperare |
| `SAP-DSDRA-MAT-2018` | 2026-12-22 22:58 | 2 | URL condiviso: SAP-DSDRA-MAT2018 | [La Scuola di Matematica di Gio Ponti, 1936–2018](https://dsdra.web.uniroma1.it/sites/default/files/DSDRA_Ricerche_20132018.pdf#page=83) |
| `SAP-DSDRA-MAT2018` | 2026-12-24 03:02 | 1 | URL condiviso: SAP-DSDRA-MAT-2018 | [Ricerche DSDRA 2013–2018](https://dsdra.web.uniroma1.it/sites/default/files/DSDRA_Ricerche_20132018.pdf) |
| `SAP-DST-AEROFOTO` | 2026-12-25 01:01 | 2 | Da riconciliare | [Laboratorio di fotointerpretazione e cartografia numerica](https://dst.web.uniroma1.it/index.php/it/laboratorio-di-fotointerpretazione-e-cartografia-numerica) |
| `SAP-DST-ARCH-MICHELUCCI` | 2026-12-21 23:58 | 2 | Da riconciliare | [Storia architettonica dell'edificio](https://dst.web.uniroma1.it/it/chi-siamo) |
| `SAP-EDIT-9788893772334` | 2026-12-24 07:55 | 4 | ID presente | URL da recuperare |
| `SAP-FLICKR-72157711184559487` | 2026-12-27 17:03 | 1 | Da riconciliare | URL da recuperare |
| `SAP-HBIM-33430` | 2026-12-27 15:56 | 1 | Da riconciliare | URL da recuperare |
| `SAP-HBIM-BOT-2019` | 2026-12-22 13:02 | 1 | ID presente | [Informative Models for Architectural Heritage](https://www.mdpi.com/2571-9408/2/3/125) |
| `SAP-HBIM-BOT-2022` | 2026-12-22 13:02 | 6 | ID presente | [HBIM Meta-Modelling: 50 (and More) Shades of Grey](https://www.mdpi.com/2220-9964/11/9/468) |
| `SAP-HBIM-CAMPUS-2025` | 2026-12-22 15:03 | 1 | Da riconciliare | [The Sapienza University Protocol](https://www.mdpi.com/2571-9408/8/4/114) |
| `SAP-HERITAGE-2025-114` | 2026-12-24 23:57 | 1 | Da riconciliare | URL da recuperare |
| `SAP-IGIENE-DOI-6551C` | 2026-12-21 13:01 | 1 | Da riconciliare | [Studio sull'Istituto di Igiene](https://doi.org/10.9734/bpi/acst/v8/6551C) |
| `SAP-IGIENE-MUSEO-2017` | 2026-12-22 19:56 | 2 | Da riconciliare | [The Museum of the Department of Public Health and Infectious Diseases](https://pubmed.ncbi.nlm.nih.gov/28715052/) |
| `SAP-IGIENE-PMID28715052` | 2026-12-24 05:00 | 1 | Da riconciliare | URL da recuperare |
| `SAP-INFOSAP-2D-2015` | 2026-12-27 07:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-INFOSAP-5640` | 2026-12-22 19:56 | 1 | Da riconciliare | [Mappatura bidimensionale degli edifici — Centro InfoSapienza, 2015](https://infosapienza.web.uniroma1.it/it/node/5640) |
| `SAP-IRIS-1118511` | 2026-12-26 00:02 | 1 | Da riconciliare | URL da recuperare |
| `SAP-IRIS-1150402` | 2026-12-21 14:02 | 1 | ID presente | [La Divina Sapienza e la geometria svelata, 2018](https://iris.uniroma1.it/handle/11573/1150402) |
| `SAP-IRIS-1414025` | 2026-12-23 10:03 | 1 | Da riconciliare | URL da recuperare |
| `SAP-IRIS-1520478` | 2026-12-21 14:58 | 1 | ID presente | [Rappresentare la Sapienza](https://iris.uniroma1.it/handle/11573/1520478) |
| `SAP-IRIS-1528887` | 2026-12-21 14:02 | 1 | ID presente | [Inglese e Ippolito, La Cappella della Divina Sapienza: geometria, forma e armonia](https://iris.uniroma1.it/handle/11573/1528887) |
| `SAP-IRIS-1556200` | 2026-12-23 13:01 | 2 | Da riconciliare | [Inventario Archivio Disegni, 2021](https://iris.uniroma1.it/handle/11573/1556200) |
| `SAP-IRIS-1558602` | 2026-12-21 14:58 | 1 | ID presente | [Il Design della Città universitaria di Roma](https://iris.uniroma1.it/handle/11573/1558602) |
| `SAP-IRIS-1666361` | 2026-12-22 19:56 | 6 | ID presente | [Energy and Environmental Refurbishment of the Hygiene Institute](https://iris.uniroma1.it/handle/11573/1666361) |
| `SAP-IRIS-1683503` | 2026-12-26 02:57 | 1 | Da riconciliare | URL da recuperare |
| `SAP-IRIS-1691496` | 2026-12-22 19:56 | 1 | ID presente | URL da recuperare |
| `SAP-IRIS-1735974` | 2026-12-22 15:03 | 8 | ID presente | URL da recuperare |
| `SAP-IRIS-AMERICAN-2022` | 2026-12-26 20:03 | 1 | Da riconciliare | [American Sapienza — pubblicazione scientifica](https://iris.uniroma1.it/retrieve/0ff09e21-bb84-4944-94c4-cb7582f9c928/Di%20Donato_American-Sapienza_2022.pdf) |
| `SAP-IRIS-LUCIBELLO-2019-FIS` | 2026-12-26 00:02 | 1 | Da riconciliare | URL da recuperare |
| `SAP-IRIS-MAT-ENERGY` | 2026-12-24 03:02 | 1 | Da riconciliare | [Tesi sulla riqualificazione energetica](https://iris.uniroma1.it/retrieve/e3835316-12da-15e8-e053-a505fe0a3de9/Tesi_dottorato_CC.pdf#page=123) |
| `SAP-IRIS-MAT-SALVO-2022` | 2026-12-25 09:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-IRIS-MAT-SALVO2015` | 2026-12-24 03:02 | 1 | Da riconciliare | [Conservation and modern architecture](https://iris.uniroma1.it/retrieve/e3835313-ecf7-15e8-e053-a505fe0a3de9/Salvo_Conservation-modern-architecture_2015.pdf) |
| `SAP-MAP-2014` | 2026-12-26 21:59 | 1 | Da riconciliare | [Planimetria e legenda della Città Universitaria](https://disse.web.uniroma1.it/sites/default/files/allegati/2024-07/PIANTA_LEGENDA_DEF_AGG_040414_1.pdf) |
| `SAP-MAP-24128` | 2026-12-27 20:58 | 1 | Da riconciliare | URL da recuperare |
| `SAP-MAP-SARAS` | 2026-12-26 21:59 | 1 | URL condiviso: SAP-SARAS-MAP | [Mappa del campus — Biblioteca SARAS](https://biblio.saras.uniroma1.it/sites/default/files/documents/Sapienza_Map.pdf) |
| `SAP-MAP-UFFICIALE` | 2026-12-24 19:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-MAP-WELCOME2014` | 2026-12-26 21:59 | 1 | URL condiviso: SAP-WELCOME-MAP | [Mappa Welcome Week, p. 8](https://www.uniroma1.it/sites/default/files/WelcomeWeek%20%282%29.pdf#page=8) |
| `SAP-MAT-ARCH` | 2026-12-27 22:02 | 1 | ID presente | URL da recuperare |
| `SAP-MAT-ARCH-105` | 2026-12-27 09:01 | 2 | Da riconciliare | [Architettura dell'edificio di Matematica](https://www.mat.uniroma1.it/node/105/) |
| `SAP-MAT-ARCH-1995` | 2026-12-22 22:58 | 1 | URL già presente: SAP-MAT-ARCH | [Architettura dell'edificio — Dipartimento di Matematica](https://www.mat.uniroma1.it/it/architettura-delledificio) |
| `SAP-MAT-GETTY-2K7KXV` | 2026-12-24 09:55 | 1 | Da riconciliare | URL da recuperare |
| `SAP-MAT-RICERCA-2020` | 2026-12-22 11:58 | 1 | Da riconciliare | [Ricerc\@Sapienza](https://research.uniroma1.it/node/111717) |
| `SAP-NCLAB-GIS-BIM` | 2026-12-27 15:56 | 1 | Da riconciliare | URL da recuperare |
| `SAP-PALLADIO-63-64-V3` | 2026-12-21 13:01 | 3 | ID presente | [Fascicolo integrale con tavole di rilievo](https://iris.uniroma1.it/retrieve/7e82a264-a32d-492f-a1a6-11ce6c4e1ca1/Lucibello_Il%20design_2019.pdf); [Fascicolo integrale, pp. 93–98](https://iris.uniroma1.it/retrieve/7e82a264-a32d-492f-a1a6-11ce6c4e1ca1/Lucibello_Il%20design_2019.pdf#page=93) |
| `SAP-PDTA-CARTOTECA` | 2026-12-23 08:59 | 5 | Da riconciliare | [Cartoteca Sapienza](https://pdta.web.uniroma1.it/it/cartoteca); [Cartoteca del Dipartimento PDTA – Sapienza](https://pdta.web.uniroma1.it/cartoteca) |
| `SAP-PM-6639` | 2026-12-24 17:56 | 3 | ID presente | URL da recuperare |
| `SAP-PM-6694` | 2026-12-26 20:03 | 1 | Da riconciliare | [Gli architetti della Città Universitaria e Roma](https://polomuseale.web.uniroma1.it/en/node/6694) |
| `SAP-PM-ANTRO-ARCH` | 2026-12-22 15:03 | 1 | Da riconciliare | [Dall'edificio al museo — Fisiologia generale, Psicologia e Antropologia](https://polomuseale.web.uniroma1.it/sites/default/files/allegati/Dall%27edificio%20al%20museo.%20Fisiologia%20generale%2C%20Psicologia%20e%20Antropologia%2C%20il%20Museo%20di%20A.pdf#page=4) |
| `SAP-PM-ARCHITETTI` | 2026-12-23 16:59 | 4 | Da riconciliare | [Gli architetti della Città Universitaria e Roma](https://polomuseale.web.uniroma1.it/it/gli-architetti-della-citta-universitaria-e-roma) |
| `SAP-PM-CERUR` | 2026-12-22 22:58 | 1 | URL già presente: SAP-PM-SPARITA | [La città universitaria sparita — Polo Museale](https://polomuseale.web.uniroma1.it/it/node/6737) |
| `SAP-PM-FIS-1935` | 2026-12-26 09:58 | 1 | Da riconciliare | URL da recuperare |
| `SAP-PM-FISICA-ARCH` | 2026-12-24 17:04 | 2 | Da riconciliare | URL da recuperare |
| `SAP-PM-FISIO-ARCH` | 2026-12-24 15:59 | 1 | Da riconciliare | URL da recuperare |
| `SAP-PM-MUST-ARCH` | 2026-12-23 10:03 | 1 | ID presente | URL da recuperare |
| `SAP-PM-OPENAIR` | 2026-12-22 08:03 | 8 | URL condiviso: SAP-PMS-OPENAIR | [Sapienza museo a cielo aperto](https://polomuseale.web.uniroma1.it/it/sapienza-museo-cielo-aperto); [Sapienza museo a cielo aperto](https://polomuseale.web.uniroma1.it/en/node/6670) |
| `SAP-PMS-ARCHITETTI` | 2026-12-27 20:58 | 1 | Da riconciliare | URL da recuperare |
| `SAP-PMS-CERUR` | 2026-12-27 20:05 | 1 | URL condiviso: SAP-CERUR-SPARITA | [La Città Universitaria sparita](https://polomuseale.web.uniroma1.it/it/sapienzasparita) |
| `SAP-PMS-FISICA-1935` | 2026-12-27 20:05 | 1 | Da riconciliare | URL da recuperare |
| `SAP-PMS-FISICA-2021` | 2026-12-26 00:02 | 1 | Da riconciliare | URL da recuperare |
| `SAP-PMS-FISICA-PIACENTINI-1935` | 2026-12-25 22:58 | 1 | Da riconciliare | URL da recuperare |
| `SAP-PMS-OPENAIR` | 2026-12-27 20:05 | 1 | URL condiviso: SAP-PM-OPENAIR | [Sapienza museo a cielo aperto](https://polomuseale.web.uniroma1.it/it/sapienza-museo-cielo-aperto) |
| `SAP-SALVO-MAT-2015` | 2026-12-25 22:01 | 1 | Da riconciliare | URL da recuperare |
| `SAP-SARAS-MAP` | 2026-12-27 22:02 | 1 | URL condiviso: SAP-MAP-SARAS | [Sapienza Map — Biblioteca SARAS](https://biblio.saras.uniroma1.it/sites/default/files/documents/Sapienza_Map.pdf#page=2) |
| `SAP-TOUR` | 2026-12-23 19:03 | 3 | URL condiviso: SAP-TOUR-UFFICIALE, SAP-TOUR-CULTURA | [Sapienza Tour](https://www.uniroma1.it/it/pagina/sapienza-tour) |
| `SAP-TOUR-CULTURA` | 2026-12-21 23:58 | 2 | URL condiviso: SAP-TOUR, SAP-TOUR-UFFICIALE | [Sapienza Tour](https://www.uniroma1.it/it/pagina/sapienza-tour) |
| `SAP-TOUR-UFFICIALE` | 2026-12-26 18:03 | 1 | URL condiviso: SAP-TOUR, SAP-TOUR-CULTURA | [Sapienza Tour](https://www.uniroma1.it/it/pagina/sapienza-tour) |
| `SAP-VEG-ATMOS-2024-347` | 2026-12-27 04:02 | 1 | Da riconciliare | URL da recuperare |
| `SAP-WELCOME-MAP` | 2026-12-27 22:02 | 1 | URL condiviso: SAP-MAP-WELCOME2014 | [Mappa della Città Universitaria, p. 8](https://www.uniroma1.it/sites/default/files/WelcomeWeek%20%282%29.pdf#page=8) |
| `SIUSA-493170-SAP-ARCH` | 2026-12-26 00:57 | 1 | Da riconciliare | URL da recuperare |
| `UNICAM-MAT-FOTO-2022` | 2026-12-22 11:58 | 1 | Da riconciliare | URL da recuperare |

## Indice cronologico dei risultati accessibili

Ogni riga individua un rapporto da rileggere, con gli identificativi estratti. Un rapporto senza ID non è necessariamente vuoto: può contenere misure, fonti non codificate, o testo non accessibile.

| Data/ora Roma | ID estratti |
|---|---|
| 2026-12-21 12:02 | `SAP-ARCHIDIAP-CAMPUS`, `SAP-ARCHIDIAP-FISIO`, `SAP-ARCHIDIAP-FARMACOL`, `SAP-ARCHIDIAP-MEDLEG`, `SAP-ARCHIDIAP-CHIM`, `ROMA-GEO-ATLANTE` |
| 2026-12-21 13:01 | `SAP-PALLADIO-63-64-V3`, `SAP-ARCHIDIAP-CAPPELLA`, `SAP-IGIENE-DOI-6551C` |
| 2026-12-21 14:02 | `SAP-IRIS-1528887`, `SAP-IRIS-1150402`, `SAP-PALLADIO-63-64-V3` |
| 2026-12-21 14:58 | `SAP-PALLADIO-63-64-V3`, `SAP-IRIS-1520478`, `SAP-IRIS-1558602` |
| 2026-12-21 15:58 | `ROMA-ATLANTE-20260703`, `ROMA-GEO-ATLANTE`, `ROMA-GEOROMA-PORTAL` |
| 2026-12-21 16:55 | Nessun ID estratto: rilettura necessaria |
| 2026-12-21 18:01 | `SAP-ARCHIDIAP-FARMACOL`, `SAP-ARCHIDIAP-CAMPUS`, `SAP-CAMPUS-TAV-1985`, `LAZ-OGC-SERVICES` |
| 2026-12-21 19:04 | `LAZ-OGC-SERVICES` |
| 2026-12-21 19:55 | Nessun ID estratto: rilettura necessaria |
| 2026-12-21 20:57 | Nessun ID estratto: rilettura necessaria |
| 2026-12-21 22:04 | `LAZ-DBGT14-COPERTURE`, `LAZ-DBGT14-AATT`, `LAZ-CTRN2020` |
| 2026-12-21 22:56 | `LAZ-OGC-SERVICES`, `LAZ-TERRIG-WMS`, `LAZ-DBGT20-SHP` |
| 2026-12-21 23:58 | `SAP-DST-ARCH-MICHELUCCI`, `SAP-TOUR-CULTURA`, `ROMA-TURISMO-MUST`, `MIC-MUST` |
| 2026-12-22 01:01 | `LAZ-CTRN20-TIF`, `LAZ-CTRN20-PDF`, `SAP-ARCHIDIAP-MEDLEG` |
| 2026-12-22 02:04 | `LAZ-CTRN20-SIMBOLI`, `LAZ-CTRN14-TIF`, `LAZ-CTRN2014` |
| 2026-12-22 02:58 | Nessun ID estratto: rilettura necessaria |
| 2026-12-22 04:01 | Nessun ID estratto: rilettura necessaria |
| 2026-12-22 05:00 | `SAP-ARCHIDIAP-FARMACOL`, `SAP-ARCHIDIAP-MEDLEG`, `LAZ-DBGT14-COPERTURE`, `SAP-ARCHIDIAP-CAMPUS` |
| 2026-12-22 05:58 | `SAP-ARCHIDIAP-CHIM`, `SAP-ARCHIDIAP-MAT` |
| 2026-12-22 06:59 | Nessun ID estratto: rilettura necessaria |
| 2026-12-22 08:03 | `SAP-PM-OPENAIR`, `SAP-ARCHIDIAP-MAT`, `SAP-ARCHIDIAP-MAT-REST` |
| 2026-12-22 09:04 | `SAP-DMA-DOPOLAVORO-2022`, `SAP-AGE-DIGITAL-2024` |
| 2026-12-22 09:59 | `LAZ-GEOPORTALE-OGC` |
| 2026-12-22 10:56 | Nessun ID estratto: rilettura necessaria |
| 2026-12-22 11:58 | `SAP-MAT-RICERCA-2020`, `UNICAM-MAT-FOTO-2022` |
| 2026-12-22 13:02 | `SAP-HBIM-BOT-2019`, `SAP-HBIM-BOT-2022` |
| 2026-12-22 13:55 | Nessun ID estratto: rilettura necessaria |
| 2026-12-22 15:03 | `SAP-PM-ANTRO-ARCH`, `SAP-HBIM-CAMPUS-2025`, `SAP-PM-OPENAIR`, `SAP-IRIS-1735974` |
| 2026-12-22 15:57 | Nessun ID estratto: rilettura necessaria |
| 2026-12-22 16:55 | Nessun ID estratto: rilettura necessaria |
| 2026-12-22 17:57 | `SAP-ARCHIDIAP-CAMPUS-TAV`, `SAP-ARCHIDIAP-DOPOLAVORO`, `LAZ-GEOPORTALE-OGC`, `SAP-ARCHIDIAP-CAMPUS` |
| 2026-12-22 19:04 | Nessun ID estratto: rilettura necessaria |
| 2026-12-22 19:56 | `SAP-IRIS-1691496`, `SAP-IRIS-1666361`, `SAP-INFOSAP-5640`, `SAP-IGIENE-MUSEO-2017` |
| 2026-12-22 20:59 | `SAP-HBIM-BOT-2022` |
| 2026-12-22 21:58 | Nessun ID estratto: rilettura necessaria |
| 2026-12-22 22:58 | `SAP-MAT-ARCH-1995`, `SAP-DSDRA-MAT-2018`, `SAP-ARCHIDIAP-MAT`, `SAP-PM-CERUR` |
| 2026-12-23 00:00 | `LAZ-DBGT14-AATT`, `LAZ-DBGT14-MNMAU-A`, `LAZ-DBGT14-MNMAU-P`, `LAZ-DBGT20-SHP` |
| 2026-12-23 00:58 | `SAP-IRIS-1666361` |
| 2026-12-23 01:57 | `SAP-IGIENE-MUSEO-2017` |
| 2026-12-23 02:58 | `SAP-IRIS-1666361` |
| 2026-12-23 04:03 | `SAP-IRIS-1666361` |
| 2026-12-23 04:56 | `SAP-IRIS-1735974` |
| 2026-12-23 06:03 | `SAP-AGE-CSA-DIG-CU-2024`, `SAP-AGE-CSA-AQ-DIG-2024`, `SAP-IRIS-1735974` |
| 2026-12-23 07:03 | `ROM-GEOROMA-OGC`, `ROM-GEOROMA-CAT`, `ROM-AEROFOTOTECA`, `ROM-GEOROMA-PNMETRO` |
| 2026-12-23 07:59 | `ROM-PNMETRO-V6-2026`, `ROM-GEOROMA-PRG1163632`, `ROM-GEOROMA-SIT` |
| 2026-12-23 08:59 | `SAP-PDTA-CARTOTECA` |
| 2026-12-23 10:03 | `SAP-DST-ARCH-MICHELUCCI`, `SAP-IRIS-1414025`, `SAP-PM-MUST-ARCH` |
| 2026-12-23 11:02 | Nessun ID estratto: rilettura necessaria |
| 2026-12-23 12:03 | Nessun ID estratto: rilettura necessaria |
| 2026-12-23 13:01 | `SAP-AS-PACU`, `SAP-DSDRA-AD`, `SAP-IRIS-1556200` |
| 2026-12-23 13:57 | Nessun ID estratto: rilettura necessaria |
| 2026-12-23 15:03 | `SAP-IRIS-1666361` |
| 2026-12-23 16:03 | `SAP-IRIS-1666361` |
| 2026-12-23 16:59 | `SAP-CAMPUS-MAP`, `SAP-PM-OPENAIR`, `SAP-PM-ARCHITETTI` |
| 2026-12-23 18:02 | Nessun ID estratto: rilettura necessaria |
| 2026-12-23 19:03 | `SAP-TOUR`, `ROMA-TUR-CU` |
| 2026-12-23 20:00 | `ROMA-ATLANTE-2026`, `ROMA-GEOROMA-OGC`, `ROMA-GEODB-GEODETICO` |
| 2026-12-23 20:59 | Nessun ID estratto: rilettura necessaria |
| 2026-12-23 22:02 | `ROMA-WFS-VOLUMI2020`, `ROMA-GEOCAT`, `ROMA-GEOSERVER` |
| 2026-12-23 23:03 | `ROMA-GEOMEDIA-2169` |
| 2026-12-24 00:00 | `ROMA-GEOROMA-PRG1163632` |
| 2026-12-24 01:02 | `LAZ-DBGT2020-SHP`, `LAZ-DBGT2020-SQLITE`, `LAZ-DBGT2014-ARREDO-P`, `SAP-PDTA-CARTOTECA` |
| 2026-12-24 02:02 | `LAZ-DBGT14-SHP`, `LAZ-DBGT2020-SHP`, `LAZ-DBGT20-SHP`, `LAZ-DBGT2020-SQLITE`, `LAZ-DBGT20-SQL` |
| 2026-12-24 03:02 | `SAP-ARCHIDIAP-MAT`, `SAP-IRIS-MAT-SALVO2015`, `SAP-DSDRA-MAT2018`, `SAP-IRIS-MAT-ENERGY` |
| 2026-12-24 04:03 | `SAP-BOT-ARCHIDIAP`, `SAP-BOT-DBA`, `SAP-BOT-ERB2024` |
| 2026-12-24 05:00 | `SAP-IGIENE-PMID28715052` |
| 2026-12-24 06:01 | `SAP-PM-OPENAIR`, `SAP-CAMPUS-MAP`, `SAP-PM-ARCHITETTI` |
| 2026-12-24 06:55 | Nessun ID estratto: rilettura necessaria |
| 2026-12-24 07:55 | `SAP-EDIT-9788893772334` |
| 2026-12-24 09:01 | `SAP-EDIT-9788893772334` |
| 2026-12-24 09:55 | `SAP-MAT-GETTY-2K7KXV`, `SAP-EDIT-9788893772334` |
| 2026-12-24 11:01 | `LAZ-DBGT14-MN-MAU-A`, `LAZ-DBGT20-SHP`, `LAZ-DBGT-SPEC`, `LAZ-DBGT14-CVLIV` |
| 2026-12-24 12:01 | `SAP-PDTA-CARTOTECA`, `LAZ-DBGT14-SHP` |
| 2026-12-24 12:55 | Nessun ID estratto: rilettura necessaria |
| 2026-12-24 13:57 | `LAZ-DBGT14-SHP` |
| 2026-12-24 15:00 | Nessun ID estratto: rilettura necessaria |
| 2026-12-24 15:59 | `SAP-PM-FISIO-ARCH`, `SAP-BIB-SPANO-UNIROMA` |
| 2026-12-24 17:04 | `SAP-PM-FISICA-ARCH` |
| 2026-12-24 17:56 | `SAP-AGE-PLAN-2013-A`, `SAP-PM-FISICA-ARCH`, `SAP-PM-6639` |
| 2026-12-24 19:01 | Nessun ID estratto: rilettura necessaria |
| 2026-12-24 19:59 | `SAP-ARCHIDIAP-CU`, `SAP-PM-OPENAIR`, `SAP-PM-ARCHITETTI`, `SAP-MAP-UFFICIALE` |
| 2026-12-24 21:01 | `SAP-AGE-DIGITAL-20240408` |
| 2026-12-24 22:03 | Nessun ID estratto: rilettura necessaria |
| 2026-12-24 23:01 | Nessun ID estratto: rilettura necessaria |
| 2026-12-24 23:57 | `SAP-HERITAGE-2025-114` |
| 2026-12-25 01:01 | `SAP-DST-AEROFOTO` |
| 2026-12-25 02:03 | `LAZ-DBGT-2020-SHP` |
| 2026-12-25 02:59 | `SAP-HBIM-BOT-2022` |
| 2026-12-25 04:01 | `MASE-LAZ-DSM-LAST-1M`, `MASE-LAZ-DTM-1M`, `MASE-LAZ-DSM-LAST-2M`, `MASE-LAZ-DTM-2M` |
| 2026-12-25 04:58 | `LAZ-DBGT20-SHP` |
| 2026-12-25 06:00 | Nessun ID estratto: rilettura necessaria |
| 2026-12-25 06:55 | `LAZ-OGC-PUBLIC` |
| 2026-12-25 08:03 | `SAP-ATMOS-2024-347` |
| 2026-12-25 08:59 | Nessun ID estratto: rilettura necessaria |
| 2026-12-25 09:59 | `SAP-ARCHIDIAP-MAT`, `GETTY-KIM-MAT-2018`, `SAP-IRIS-MAT-SALVO-2022` |
| 2026-12-25 11:02 | `SAP-ARDISMOD-197-1` |
| 2026-12-25 12:02 | `SAP-DSDRA-MAT-2018` |
| 2026-12-25 12:59 | `SAP-CU002-CDA-455-2017`, `SAP-CU002-ARCHIDIAP`, `SAP-CU002-BUG-2025`, `SAP-CU002-DIDATTICA` |
| 2026-12-25 14:02 | Nessun ID estratto: rilettura necessaria |
| 2026-12-25 14:59 | `SAP-AGE-BIM-2024-0408`, `SAP-AGE-CU-2013-TAVA`, `SAP-CU-MAP-DSS` |
| 2026-12-25 15:57 | `SAP-DG-2021-DIGITAL-TWIN`, `SAP-IRIS-1735974` |
| 2026-12-25 16:59 | `SAP-DIMHENSION-ICE647-2025` |
| 2026-12-25 18:00 | `MASE-PST-LAZ-DTM-1M`, `MASE-PST-LAZ-DTM-2M`, `MASE-PST-LAZ-DSML-1M`, `MASE-PST-LAZ-DSML-2M` |
| 2026-12-25 18:55 | `ROMA-PNMETRO-2026-V6`, `INGV-TINITALY-11` |
| 2026-12-25 19:59 | `ROMA-AEROFOTO-2022`, `ICCD-AFN-WEBGIS` |
| 2026-12-25 20:56 | `MAXXI-ATLANTE-SAP-2022`, `SAP-PDTA-CARTOTECA` |
| 2026-12-25 22:01 | `SAP-SALVO-MAT-2015`, `SAP-EDIT-9788893772334` |
| 2026-12-25 22:58 | `SAP-PMS-FISICA-PIACENTINI-1935`, `ARCHIDIAP-CAMPUS-2023` |
| 2026-12-26 00:02 | `SAP-IRIS-1118511`, `SAP-IRIS-LUCIBELLO-2019-FIS`, `SAP-PMS-FISICA-2021`, `ARCHIDIAP-FISICA-2014`, `MANCHESTER-PAGANO-FISICA`, `SAP-AS-CERUR-SPARITA` |
| 2026-12-26 00:57 | `SIUSA-493170-SAP-ARCH` |
| 2026-12-26 02:01 | `SAP-CAMPUS-MAP-CU`, `SAP-HBIM-BOT-2022` |
| 2026-12-26 02:57 | `SAP-IRIS-1683503`, `ROMA-GEOROMA-GEOSERVIZI` |
| 2026-12-26 03:57 | `ROMA-OGC-WFS`, `ROMA-OGC-WMS`, `LAZ-OGC-SERVICES`, `ROMA-GEODETIC-DB` |
| 2026-12-26 05:04 | `ITA-DBGT-SPEC-2011-P2` |
| 2026-12-26 05:58 | `LAZ-DBGT14-SHP` |
| 2026-12-26 07:02 | `LAZ-DBGT14-CV-LIV`, `LAZ-DBGT14-MN-MAU-A` |
| 2026-12-26 08:01 | `LAZ-DBGT14-CVLIV`, `LAZ-DBGT14-CV-LIV` |
| 2026-12-26 09:03 | `SAP-TOUR-CULTURA`, `ROMA-TUR-CAMPUS` |
| 2026-12-26 09:58 | `SAP-PM-FIS-1935`, `SAP-PM-OPENAIR` |
| 2026-12-26 11:00 | `SAP-ARCHIDIAP-CAMPUS-2023` |
| 2026-12-26 11:55 | `SAP-PM-6639`, `SAP-ARCHIDIAP-CAMPUS` |
| 2026-12-26 13:03 | Nessun ID estratto: rilettura necessaria |
| 2026-12-26 13:58 | `LAZ-DBGT14-MN-MAU-A` |
| 2026-12-26 14:59 | `MIC-SIUSA-493170`, `SAP-ARCHST-PATRIM`, `SAP-IRIS-1556200` |
| 2026-12-26 16:00 | `MIC-SIUSA-45889` |
| 2026-12-26 16:58 | `SAP-ARCHDIG-ARDISMOD-197-1`, `ADS-IT-MUST-GUI001-002258` |
| 2026-12-26 18:03 | `SAP-IRIS-1735974`, `SAP-TOUR-UFFICIALE`, `SAP-PM-OPENAIR`, `ROMA-TUR-CAMPUS` |
| 2026-12-26 19:02 | `SAP-IRIS-1735974`, `SAP-AGE-DIGITALIZZAZIONE` |
| 2026-12-26 20:03 | `SAP-PM-6694`, `SAP-IRIS-AMERICAN-2022` |
| 2026-12-26 21:05 | `SAP-HBIM-BOT-2022` |
| 2026-12-26 21:59 | `SAP-MAP-WELCOME2014`, `SAP-MAP-2014`, `SAP-MAP-SARAS` |
| 2026-12-26 22:55 | `LAZ-DBGT14-SHP`, `LAZ-DBGT14-MNMAU`, `LAZ-DBGT20-SHP`, `LAZ-DBGT20-SQL`, `LAZ-DBGT14-CVLIV` |
| 2026-12-27 00:03 | Nessun ID estratto: rilettura necessaria |
| 2026-12-27 01:04 | Nessun ID estratto: rilettura necessaria |
| 2026-12-27 02:04 | `ENEA-RSE-501-DBGT` |
| 2026-12-27 02:58 | `LAZ-OD-CTRN14-ROMA` |
| 2026-12-27 04:02 | `SAP-VEG-ATMOS-2024-347` |
| 2026-12-27 04:58 | `SAP-AGE-BIM-2024-CSA` |
| 2026-12-27 06:05 | `SAP-DG-2021-DIGITAL-TWIN`, `SAP-AGE-DIGITALIZZAZIONE`, `SAP-IRIS-1735974` |
| 2026-12-27 06:56 | `SAP-AGE-PLAN-2013-A`, `SAP-TOUR`, `SAP-PM-OPENAIR`, `SAP-PM-ARCHITETTI` |
| 2026-12-27 07:59 | `SAP-INFOSAP-2D-2015` |
| 2026-12-27 09:01 | `SAP-AS-AVVISO-20261013`, `MIC-SIUSA-493170`, `SAP-DSDRA-ARCH-DISEGNI`, `SAP-MAT-ARCH-105`, `SAP-CERUR-SPARITA` |
| 2026-12-27 09:55 | `SAP-BSS-2025` |
| 2026-12-27 11:00 | Nessun ID estratto: rilettura necessaria |
| 2026-12-27 12:03 | Nessun ID estratto: rilettura necessaria |
| 2026-12-27 13:03 | `MASE-LAZ-LIDAR-2M`, `SAP-PDTA-CARTOTECA`, `SAP-DST-AEROFOTO` |
| 2026-12-27 14:03 | `SAP-AGE-CSA-DIGITAL-20240408`, `SAP-DSDRA-LIRALAB` |
| 2026-12-27 15:02 | `SAP-DG-RELAZIONE-2021-P152`, `SAP-AGE-PROT-BIM-2024`, `SAP-ARCH-BIM-CONOSCENZA`, `SAP-AGE-DIGITAL-SECTOR` |
| 2026-12-27 15:56 | `SAP-NCLAB-GIS-BIM`, `SAP-HBIM-33430` |
| 2026-12-27 17:03 | `SAP-IRIS-1735974`, `SAP-FLICKR-72157711184559487` |
| 2026-12-27 18:03 | `LAZ-DBGT14-MN-MAU` |
| 2026-12-27 19:00 | `CNR-HRDTM5M-13`, `CNR-HRDTM5M-13-MASK`, `MASE-LAZ-LIDAR-2M` |
| 2026-12-27 20:05 | `SAP-PMS-FISICA-1935`, `SAP-MAT-ARCH-105`, `SAP-PMS-CERUR`, `SAP-PMS-OPENAIR`, `SAP-TOUR`, `CU013-HIST-VOL-1935`, `CU013-HIST-SURF-1935`, `CU-AXIS-HIST-WIDTH` |
| 2026-12-27 20:58 | `ARCHIDIAP-CU-2023`, `ROMA-TUR-CU`, `SAP-PMS-ARCHITETTI`, `SAP-MAP-24128` |
| 2026-12-27 22:02 | `SAP-ATMOS-2024-347`, `SAP-SARAS-MAP`, `SAP-WELCOME-MAP`, `SAP-PM-6639`, `SAP-MAT-ARCH`, `SAP-ARCHIDIAP-CAMPUS`, `LAZ-DBGT20-SHP` |
| 2026-12-27 23:03 | `SAP-HBIM-BOT-2022` |
| 2026-12-27 23:59 | Nessun ID estratto: rilettura necessaria |
| 2026-12-28 00:32 | Nessun ID estratto: rilettura necessaria |
| 2026-12-28 00:33 | Nessun ID estratto: rilettura necessaria |
| 2026-12-28 00:34 | Nessun ID estratto: rilettura necessaria |

## Priorità per l'integrazione

1. Recuperare le parti non restituite dal lettore e le fonti non codificate; mantenere l'indice incrementale.
2. Riconciliare gli alias e i link presenti, quindi rivalidare i candidati senza URL.
3. Trasferire evidenze effettive e misure supportate nei tre registri e nei report, con SHA verificati e limiti espliciti.
4. Solo dopo l'allineamento, preparare interventi geometrici implementabili con prove sufficienti. Non scambiare la ricognizione per il completamento del corpus.
