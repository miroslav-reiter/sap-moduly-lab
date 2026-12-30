# 🚚 SAP TM - Transportation Management

**SAP TM (Transportation Management)** je riešenie a funkčná oblasť SAP určená na plánovanie, riadenie, realizáciu a finančné vysporiadanie prepravy tovaru. V podniku prepája predaj, nákup, logistiku, sklad, dopravcov, prepravné kapacity a náklady. Dopĺňa tak podnikové procesy v SAP ERP a SAP S/4HANA o riadenie prepravy medzi logistickými miestami.

Podnik pomocou SAP TM rieši, čo treba prepraviť, odkiaľ a kam, kedy má tovar doraziť, aký dopravný prostriedok možno použiť, kto prepravu vykoná a koľko bude stáť. Dôležité je rozlišovať potrebu prepravy, naplánovanie kapacity, potvrdenie dopravcom, fyzickú realizáciu a vysporiadanie faktúry. Samotná existencia prepravného dokladu nepotvrdzuje, že tovar dorazil k zákazníkovi.

📚 [Oficiálny úvod do SAP S/4HANA Transportation Management](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/3dbac2009df0459da845e03e6802817f.html?locale=en-US)

## 📌 Na čo sa používa SAP TM

- 📦 **Správa prepravných potrieb** z predajných, nákupných a skladových objednávok alebo dodávok.
- 🚛 **Konsolidácia zásielok** s ohľadom na destinácie, hmotnosť, objem, palety a časové okná.
- 🗺️ **Plánovanie trás a kapacít** vrátane výberu vhodného dopravného prostriedku, miesta nakládky a vykládky.
- 🤝 **Výber dopravcu a objednanie prepravy**, napríklad preprava externým dopravcom alebo vlastnou flotilou.
- 📋 **Spracovanie Freight Orders a Freight Bookings** s údajmi o náklade, termínoch, etapách a dopravcovi.
- 🕒 **Monitorovanie priebehu** a riešenie odchýlok, napríklad oneskorená nakládka či zmena kapacity.
- 🧾 **Výpočet prepravných nákladov** podľa platných dohôd, taríf a doplnkových služieb.
- 💰 **Vysporiadanie nákladov** vrátane integrácie na nákup služieb, overovanie faktúr a účtovníctvo.
- 📈 **Analýza kvality prepravy** pomocou včasnosti, využitia kapacity, dopravného výkonu a nákladov.

SAP TM nie je navigácia pre vodiča, skladová evidencia ani systém na samotné účtovanie zásob. Podľa nasadenia sa integruje s externými dopravcami, sieťami spolupráce, skladovými systémami a ďalšími logistickými oblasťami.

## 🖥️ SAP ECC, samostatné SAP TM a SAP S/4HANA

| Systém | Charakteristika | Typický pracovný objekt alebo prostredie |
|---|---|---|
| 🕰️ **SAP ERP / ECC - LE-TRA** | Klasická doprava v Logistics Execution, plánovanie a spracovanie shipment dokladov a prepravných nákladov | Shipment, shipment cost document, SAP GUI |
| 🔗 **Samostatné SAP TM (napr. 9.6)** | Samostatný systém SAP Transportation Management prepojený s jedným alebo viacerými ERP systémami podľa podporovaného scenára | ERP integrácia, Freight Unit, Freight Order, Freight Booking, NWBC |
| 🏢 **SAP S/4HANA s embedded TM** | TM je súčasťou platformy SAP S/4HANA a úzko využíva podnikové doklady a kmeňové dáta digitálneho jadra | Freight Unit, Freight Order, Transportation Cockpit a SAP Fiori |
| ☁️ **SAP S/4HANA Cloud Private Edition** | Rozsah TM podľa verzie, licencie, aktivácie funkcií a implementácie; podporuje aj komplexnejšie plánovacie scenáre | SAP Fiori launchpad, klasické alebo webové rozhrania podľa aplikácie |
| 🌐 **SAP S/4HANA Cloud Public Edition** | Cloudový rozsah TM sa riadi sprístupnenými scope procesmi a pravidlami konfigurácie konkrétnej edície | Fiori aplikácie na plánovanie, riadenie a vysporiadanie prepravy |

Historické LE-TRA a SAP TM nie sú názvy toho istého aplikačného objektu. LE-TRA má vlastný model dokumentov a historické transakcie. SAP v Simplification List pre S/4HANA uvádza TM ako cieľové riešenie namiesto klasického LE-TRA. Pri migrácii preto nestačí zmeniť názov transakcie. Treba identifikovať používané shipment procesy, nastavenia, kontakty na dopravcov, tarify, výstupy dokumentov a integračné body. Dostupnosť starších funkcií a podmienky ich používania je potrebné posudzovať pre konkrétnu verziu a zmluvu.

V embedded TM sa rozlišuje aj **Basic TM** a **Advanced TM** podľa funkčného rozsahu a licencie. Sofistikované optimalizačné metódy, sieťové scenáre a ďalšie rozšírené možnosti nemožno automaticky predpokladať v každom systéme. Konzultant pripraví maticu požiadaviek a porovná ich s aktuálnym rozsahom výbavy konkrétneho zákazníka.

Zdroje: [SAP Help - SAP TM 9.6 ERP Logistics Integration](https://help.sap.com/docs/SAP_TRANSPORTATION_MANAGEMENT/54cf405c9d9e4c96bf091967ea29d6a7/04474a8485384e3fbfcb346d943b3217.html), [SAP Simplification List - LE-TRA, historická analýza](https://help.sap.com/doc/PRODUCTION/pdfa4322f56824ae221e10000000a4450e5/1511%20001/en-US/SIMPL_OP1511_FPS01.pdf#page=193), [SAP S/4HANA Cloud Public Edition - TM](https://help.sap.com/docs/r/61e246f4b34c4e1790d8b7651c0b40a8/latest/en-US/6486beeb38114fdc94261ef2829d5b03.html).

## 🚢 Druhy prepravy a obchodné scenáre

| Druh | Typický príklad | Hlavné obmedzenia |
|---|---|---|
| 🚛 Cestná (Road) | Rozvoz výrobkov z Bratislavy do skladov a predajní | Nosnosť, objem, nakladacie okná, poradie zastávok |
| 🚆 Železničná (Rail) | Preprava veľkých objemov medzi terminálmi | Dostupnosť vozňa, cestovný poriadok, kapacita terminálu |
| 🚢 Námorná (Ocean) | Kontajnerová doprava medzi prístavmi | Kontajner, rezervácia kapacity, termín odovzdania a vyzdvihnutia |
| ✈️ Letecká (Air) | Expresná preprava cenného alebo urgentného tovaru | Hmotnosť, objem, bezpečnostné a časové podmienky |
| 🔁 Intermodálna | Nákladné auto - železnica - nákladné auto | Nadväznosť jednotlivých etáp, prekládka, kapacita zariadení |

**Inbound** označuje smerovanie vstupného materiálu do podniku; **outbound** expedíciu zo závodu alebo distribučného centra. **Stock transfer** je zásobovanie medzi vlastnými závodmi alebo skladmi; **returns** pokrýva spätné toky. Určenie, kto platí prepravu a kto nesie príslušné riziko, závisí od zmluvy a dohodnutých podmienok, nie iba od smeru prepravy.

Pri plánovaní nemožno zamieňať vozidlo s jeho nákladom. Vozidlo so 16 paletovými miestami môže mať hmotnostný limit, ktorý neumožňuje obsadiť všetkých 16 miest. Naopak, ľahký objemný tovar vyčerpá priestor skôr, než dosiahne hmotnostný limit. Pri kombinácii tovaru treba navyše zohľadniť kompatibilitu nákladov.

## 🏢 Organizačná štruktúra SAP TM

| Prvok | Význam | Testovací príklad |
|---|---|---|
| 🌐 **Client (Mandant)** | Logicky oddelené prostredie SAP | 100 |
| 💰 **Company Code (Účtovný okruh)** | Účtovná jednotka pre finančné doklady a vysporiadanie | 1000 |
| 🏭 **Plant (Závod)** | Logistická jednotka prijímajúca, vydávajúca alebo vyrábajúca tovar | 1100, 1200 |
| 📦 **Shipping Point (Expedičné miesto)** | Zodpovedá logistickej expedícii dodávok | SP1100 |
| 🧭 **Planning and Execution Organization** | Organizácia zodpovedná za plánovanie a realizáciu prepravy | TM-SK |
| 🧑‍💼 **Planning and Execution Group** | Skupina s príslušnou plánovacou či realizačnou zodpovednosťou | DISPATCH-SK |
| 🤝 **Purchasing Organization** | Nákupná organizácia pre obstarávanie prepravných služieb | P100 |
| 📍 **Location (Lokalita)** | Kmeňový objekt fyzického miesta, zdroja, cieľa alebo prekládky | LOC-BA, LOC-KE |
| 🧭 **Transportation Planning Point (LE-TRA)** | Organizačná jednotka klasického plánovania shipmentov | TP01 |

Účtovný okruh, závod a expedičné miesto patria do podnikovej organizačnej štruktúry; lokalita je kmeňový objekt pre prepravnú sieť. Plánovacie a realizačné organizácie a skupiny vyjadrujú zodpovednosť v TM. Presné priradenia a synchronizácia s ERP závisia od architektúry a implementácie. Pri vysporiadaní treba identifikovať účtovný okruh a nákupnú organizáciu na správnej strane transakcie.

```mermaid
flowchart TD
    CC["🏢 Účtovný okruh 1000"] --> P["🏭 Závod 1100"]
    P --> S["📦 Expedičné miesto SP1100"]
    CC -.-> PUR["🤝 Nákupná organizácia P100"]
    ORG["🧭 TM plánovacia organizácia"] --> GR["👥 Plánovacia skupina"]
    S -.-> L["📍 Lokalita LOC-BA"]
    GR -.-> L
    PUR -.-> SET["🧾 Vysporiadanie prepravy"]
    classDef structure fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef planning fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class CC,P,S,PUR structure;
    class ORG,GR,L,SET planning;
```

Diagram predstavuje vzťahy v testovacom modeli, nie univerzálnu povinnú hierarchiu.

📚 [SAP Help - Organizational Unit](https://help.sap.com/docs/PRODUCT_ID/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/270c59919ff345d6935c770488f1c755.html)

## 🧩 Kmeňové dáta v SAP TM

| Kmeňový objekt | Účel | Kontrolované údaje |
|---|---|---|
| 👥 **Business Partner** | Dopravca, odosielateľ, príjemca alebo iná strana procesu | Rola, adresy, platnosť, organizačné priradenia |
| 📦 **Product / Material** | Obchodný tovar a jeho fyzické vlastnosti | Hmotnosť, objem, jednotka, rozmery, prepravné vlastnosti |
| 📍 **Location** | Miesto nástupu alebo konca etapy a prekládky | Adresa, časové pásmo, kalendár, obsluha, obmedzenia |
| 🗺️ **Transportation Zone** | Zoskupenie relevantných lokalít | Geografické priradenie a spôsob identifikácie |
| 🛣️ **Transportation Lane** | Možné prepojenie geografických miest alebo zón v prepravnej sieti | Zdroj, cieľ, druh prepravy, trvanie a vzdialenosť podľa konfigurácie |
| 🚛 **Vehicle Type / Equipment Type** | Definícia typu dopravnej kapacity | Nosnosť, využiteľný objem, rozmery, počet paliet |
| 🏗️ **Resource** | Konkrétny plánovateľný zdroj alebo kapacita | Dostupnosť, kalendár, typ, obmedzenia |
| 🧾 **Freight Agreement / Rate Table** | Obchodné podmienky pre výpočet ceny prepravy | Dopravca, platnosť, mena, základ sadzby, príplatky |

Kmeňové dáta sú predpokladom kvality plánovania. Ak je v materiáli zadaná hmotnosť 20 kg namiesto 200 kg, výpočet agregovanej hmotnosti môže vybrať nesprávny typ vozidla. Ak je zle nastavený kalendár cieľovej lokality, systém môže navrhnúť príjazd mimo času príjmu. Pred úpravou optimalizačného profilu treba preto najprv skontrolovať jednotky, kapacity, platnosť a zdrojové doklady.

📚 [SAP Help - Master Data (Public Edition)](https://help.sap.com/docs/sap_s4hana_cloud/61e246f4b34c4e1790d8b7651c0b40a8/5b2dd77075064051999b153603ad1f41.html)

## 📑 Hlavné prepravné doklady a objekty

| Objekt | Charakteristika |
|---|---|
| 🛒 Sales Order | Objednávka zákazníka, môže tvoriť zdroj prepravnej potreby |
| 📦 Purchase Order | Nákupná objednávka, môže vytvoriť inbound požiadavku na prepravu |
| 🚪 Delivery | Doklad logistickej dodávky v ERP, podľa konfigurácie môže byť zdrojom dopravnej potreby |
| 🧩 **Freight Unit (FU)** | Plánovacia jednotka prepravného dopytu, spravidla vytvorená zo zdrojového dokladu podľa pravidiel |
| 🚚 **Freight Order (FO)** | Prepravný doklad spojený s plánovaním kapacity a realizáciou konkrétnej prepravy |
| 🚢 **Freight Booking (FB)** | Rezervácia prepravnej kapacity používaná napríklad pri námornej alebo leteckej preprave |
| 🤝 Forwarding Order | Obchodný doklad poskytovateľa logistických služieb pri podporovanom LSP scenári |
| 🧾 Freight Settlement Document (FSD) | Podklad na vysporiadanie nákladov a následnú integráciu s finančným/nákupným procesom |

FU, FO a FSD nie sú synonymá ani automaticky doklady s rovnakým číslom. Pravidlá Freight Unit Building (FUB) určujú, ako systém na základe obchodných dokladov vytvorí vhodné plánovacie jednotky. Jedna Freight Unit nemusí predstavovať jeden paletový kus ani jednu objednávku. Viaceré jednotky sa môžu spojiť do jedného Freight Order, ak to povoľujú konfigurácia, podmienky a kapacita.

📚 [SAP Learning - Defining Transportation Documents](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/defining-transportation-documents_d7d89319-e8ad-44b3-9eb3-b77eb576bf4e)

## 🔄 Proces prepravy od dopytu po finančné vysporiadanie

```mermaid
flowchart TD
    O["🛒 Predaj / 📦 Nákup"] --> D["📋 Prepravná potreba"]
    D --> FU["🧩 Freight Unit"]
    FU --> PLAN["🗺️ Plánovanie kapacity"]
    PLAN --> FO["🚚 Freight Order / Booking"]
    FO --> C["🤝 Dopravca a potvrdenie"]
    C --> E["🚛 Nakládka, jazda, vykládka"]
    E --> A{"✅ Preprava ukončená?"}
    A -->|Nie| X["⚠️ Výnimka a nápravný plán"]
    X --> E
    A -->|Áno| CH["🧮 Výpočet / kontrola nákladov"]
    CH --> FSD["🧾 Freight Settlement Document"]
    FSD --> MM["📦 MM: nákup služieb a kontrola faktúry"]
    MM --> FI["💰 FI / CO: účtovanie a analýza"]
    classDef standard fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef error fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef output fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class O,D,FU,PLAN,FO,C,E standard;
    class A,X error;
    class CH,FSD,MM,FI output;
```

### Dopyt a plánovanie

Plánovač najprv overí, či relevantný predajný, nákupný alebo dodávkový doklad vytvoril správnu Freight Unit. Potom vo výbere plánovania určí relevantný interval, lokality, typ prepravy a dostupnú kapacitu. Porovnáva časové okná, dostupnosť a obmedzenia. Pri vhodnom scenári vytvorí Freight Order alebo rezerváciu kapacity a priradí k nej príslušné Freight Units.

**Transportation Cockpit** je pracovné prostredie plánovača, ktoré zobrazuje požiadavky, kapacity, prepravné doklady a ich detaily. Plánovací profil a výberové kritériá ovplyvňujú, čo plánovač vidí a aké funkcie má k dispozícii. Automatické plánovanie podlieha dostupnému rozsahu, nastavenej stratégii a údajom o sieti.

### Výber dopravcu, realizácia a sledovanie

V prepravnom doklade plánovač určí dopravcu, plánovaný termín a relevantné miesta. Pri preprave vlastnou flotilou sa pracuje s internou kapacitou; pri externom dopravcovi sa môže využívať ponukový proces alebo potvrdenie objednávky prepravy. Následne sa sledujú relevantné udalosti, napríklad príchod na nakládku, odchod, príjazd k príjemcovi a ukončenie vykládky. Konkrétne dostupné udalosti a integračné rozhrania závisia od scenára.

Pri zlyhaní prepravy je dôležité rozlíšiť plánované a skutočné termíny, dôvod odchýlky, vlastníka nápravy a záväzok voči zákazníkovi. Zmena času v plánovaní sama osebe nemení skutočne potvrdený čas doručenia.

### Prepravné náklady a fakturácia

Náklady sa môžu vypočítavať z platnej dohody, sadzby, vzdialenosti, hmotnosti, objemu, paušálu alebo podporovaného príplatku. V scenári externého dopravcu vzniká pri vysporiadaní podklad pre nákup služieb a kontrolu dodávateľskej faktúry. Presná cesta závisí od použitia External Services Management alebo Lean Services a príslušnej integrácie. Priebežná plánovaná cena, účtovný odhad a prijatá faktúra sa môžu líšiť; každá zmena má byť zdokumentovaná.

📚 [SAP Learning - Analyzing End-to-End Transportation Process](https://learning.sap.com/courses/applying-planning-and-execution-in-sap-s-4hana-cloud-private-edition-transportation-management/analyzing-end-to-end-transportation-process_c89eaaf8-142a-4b94-be86-102623d96b48)  
📚 [SAP Learning - Settling Freight Charges](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/settling-freight-charges_b7224029-6904-4611-a191-6e3d125abda0)

## ⌨️ Najdôležitejšie transakcie a SAP Fiori aplikácie

Tri kľúčové aplikácie pre SAP TM v SAP S/4HANA Cloud Public Edition sú overené priamo v oficiálnych postupoch SAP. Uvedené identifikátory sú **App ID**, nie všeobecne použiteľné transakčné kódy SAP GUI. Prístup vyžaduje správnu edíciu, aktivované scope items, sprístupnený katalóg a pridelenú používateľskú rolu.

| Aplikácia | Identifikátor | Praktické použitie | Oficiálne overenie |
|---|---|---|---|
| 🧩 **Manage Freight Units** | `F3637` | Skontrolovať nové Freight Units, referencie, plánovací stav a blokovania | [SAP Help - Review Freight Unit Details](https://help.sap.com/docs/s4hana-cloud-best-practices/external-transportation-planning-6w1-jp/review-freight-unit-details?locale=en-US&state=PRODUCTION&version=2608) |
| 🚛 **Transportation Cockpit** | `/SCMTMS/PLN` | Vybrať požiadavky, plánovať kapacity a priradiť Freight Units do Freight Orders | [SAP Help - Perform Manual Transportation Planning](https://help.sap.com/docs/s4hana-cloud-best-practices/manual-transportation-planning-6w2-au/perform-manual-transportation-planning-for-road-freight-order?locale=en-US&state=PRODUCTION&version=2608) |
| 📋 **Manage Freight Orders** | `F3635` | Zobraziť a spravovať prepravné doklady, dopravcu, etapy a podľa procesu stav realizácie | [SAP Help - Receive Freight Order Confirmation](https://help.sap.com/docs/s4hana-cloud-best-practices/manual-transportation-planning-6w2-at/receive-freight-order-confirmation-delivery-stage-for-advanced-intercompany-business-processes?version=2608) |

Ďalšie overené nástroje:

| Aplikácia / transakcia | Prostredie a účel |
|---|---|
| ⚙️ Manage Freight Unit Building Rules | SAP S/4HANA Cloud Public Edition; správa FUB pravidiel podľa [dokumentácie SAP](https://help.sap.com/docs/sap_s4hana_cloud/61e246f4b34c4e1790d8b7651c0b40a8/ff8bbbea9bd0421b9f833793d8d52b3d.html) |
| 📍 Define Location (`/SCMTMS/LOC3`) | Aplikácia dokumentovaná pre S/4HANA 2021 FPS02; zobrazenie a práca s lokalitami podľa oprávnení [SAP What's New](https://help.sap.com/doc/b870b6ebcd2e4b5890f16f4b06827064/2021.002/en-US/WN_OP2021_FPS02_EN.pdf#page=58) |
| 📊 Create Transportation KPIs Profile (`/SCMTMS/PROF_KPI`) | S/4HANA a Private Edition 2025 podľa [SAP What's New](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f5d3e1005efd4e86acf9a65abf428082/d898093219c243508311f907ee934a57.html?version=2025.000); definícia sady KPI v kokpite |
| 🧾 Display Cost Distribution Documents (`WLFLTM2`) | Klasická transakcia na prezeranie rozdelených prepravných nákladov v podporovanom scenári [SAP Learning](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/distributing-freight-costs_b4aa3a98-2f13-4cc3-96ed-ce27cc38227c) |
| 🔍 `/SCMTMS/AUDIT` | Kontrolný report Basic/Advanced TM, zdokumentovaný pre S/4HANA 2022 FPS02 [SAP What's New](https://help.sap.com/doc/b870b6ebcd2e4b5890f16f4b06827064/2022.002/en-US/WN_OP2022_FPS02_EN.pdf#page=73) |

### Historické transakcie ECC LE-TRA

| Transakcia | Funkcia |
|---|---|
| `VT01N` | Vytvorenie shipment dokladu |
| `VT02N` | Zmena shipment dokladu |
| `VT03N` | Zobrazenie shipment dokladu |

Tieto tri ECC kódy patria do klasickej oblasti LE-TRA, nie do dokumentového modelu SAP TM. Zdroj: [SAP Help - Extractor Mapping Guide, strana 37](https://help.sap.com/doc/5c8bb61774204cfc81c81eb1ba3a3733/1.0/en-US/Supply_Chain_Performance_Management_Extractor_Mapping_GuideE.PDF#page=37).

> [!IMPORTANT]
> Pre SAP Fiori nezadávajte automaticky App ID do príkazového poľa GUI. Aplikáciu vyhľadajte v SAP Fiori launchpade alebo [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/), zvoľte presnú verziu a skontrolujte technické požiadavky aj rolu.

## 🖥️ Autentické snímky SAP TM

Nasledujú ukážky skutočného rozhrania z oficiálnych školení SAP Learning. Obrázky sa zobrazujú priamo z pôvodného zdroja SAP a nie sú vygenerované. Presné vydanie konkrétnych zachytených obrazoviek nie je uvedené, preto ich neoznačujeme ako snímky konkrétnej ECC alebo S/4HANA verzie. Zdrojové lekcie sa venujú SAP S/4HANA Transportation Management.

### 🚚 Transportation Cockpit

![SAP TM - Transportation Cockpit s prepravnými dokladmi, mapou a plánovaním nákladu](https://learning.sap.com/service/media/topic/ad9b0c82-4bc5-4421-becc-76df2874d8a9/S48600_26_en-US_media/S48600_26_en-US_images/Transp_Cockpit_Standard.png)

Snímka zobrazuje rozdelený Transportation Cockpit: plánovacie časové prehľady, zoznam dokladov, mapu trasy a vizualizáciu nakládky. Disponent môže podľa konfigurácie analyzovať priradenie prepravných jednotiek k dostupným zdrojom a kontrolovať plán.

Zdroj: [SAP Learning - Planning Interactively](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/planning-interactively_f95c171e-e105-4ec0-90b7-cfce1959ffc8), © SAP SE.

### 📅 Transportation Cockpit - Gantt Chart

![SAP TM - Gantt Chart s časovou dostupnosťou vozidiel a prepravnými aktivitami](https://learning.sap.com/service/media/topic/b879e6b8-0e8b-4dc8-bb06-7feed343f377/S48600_26_en-US_media/S48600_26_en-US_images/GanttChartDisplayOfResourcesAndDocuments_Scr.png)

Skutočný časový prehľad v Transportation Cockpit je v pôvodnom školení doplnený vysvetľujúcimi poznámkami SAP. Pomáha orientovať sa v časových oknách vozidiel a návesov, vyťaženosti, stave prepravy a konfliktoch plánovania.

Zdroj: [SAP Learning - Planning Interactively](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/planning-interactively_f95c171e-e105-4ec0-90b7-cfce1959ffc8), © SAP SE.

### 📑 Freight Unit - transakčná obrazovka

![SAP TM - Edit Freight Unit Type, všeobecné údaje a parametre freight unit](https://learning.sap.com/service/media/topic/d31f9f20-1f01-4e73-8b0a-6ae987aa76c9/S48600_26_en-US_media/S48600_26_en-US_images/ScreenLayout_unlabeled.png)

Ukážka transakčného rozhrania s kartami General Data, Business Partner, Stages, Document Flow a Statuses. Vidno typ freight unit, Incoterm, pravidlo Freight Unit Building Rule, hmotnosť, organizačné údaje a ostatné parametre. Snímka pomáha rozlíšiť údaje prepravnej jednotky od plánovania prepravnej zákazky.

Zdroj: [SAP Learning - Accessing Transportation Management Using SAP Fiori Apps](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/accessing-transportation-management-using-sap-fiori-apps_c879ffbb-996f-4434-ac1c-81a252a88bd7), © SAP SE.

## 🔗 Prepojenie SAP TM s ďalšími modulmi

| Oblasť | Integračná väzba |
|---|---|
| 🛒 [SAP SD](../SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution.md) | Predajné objednávky, odchádzajúce dodávky, plánované doručenie a podľa konfigurácie prenos rozdelených nákladov do fakturácie |
| 📦 [SAP MM](../SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) | Nákup tovaru, vnútropodnikový presun zásob, nákup prepravnej služby, overovanie faktúry |
| 🏬 SAP EWM | Fyzické spracovanie tovaru pri nakládke a vykládke, skladové činnosti a logistické udalosti |
| 📋 [SAP MM-IM](../SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management.md) | Funkcie príjmu a výdaja zásob, materiálové doklady |
| 🏭 [SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) | Výrobný plán a dostupnosť materiálu ovplyvňujú pripravenosť objednaného tovaru na prepravu |
| 💰 [SAP FI](../SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting.md) / [SAP CO](../SAP_CO_Controlling/SAP_CO_Controlling.md) | Finančné vysporiadanie, priradenie nákladov a kontrola skutočných nákladov |
| 🌍 SAP GTS / Business Network for Logistics | Colné procesy a spolupráca s externými partnermi podľa licencie a integrácie |

Advanced Shipping and Receiving (ASR) je podporovaný integrovaný proces, ktorý spája dopravu, skladové operácie a expedíciu. Nie je univerzálnym označením všetkých implementácií TM a EWM; architektúru treba overiť podľa verzie, podporovaných kombinácií systému a logistického scenára.

📚 [SAP Help - Advanced Shipping and Receiving](https://help.sap.com/docs/PRODUCT_ID/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/65c4edc97c5c45048192fb079cfd87f0.html?locale=en-US)

## 👩‍💻 Čo robí SAP TM konzultant

SAP TM konzultant rozumie prepravným procesom, požiadavkám skladu, nákupným dohodám a finančnému vysporiadaniu. Prekladá požiadavku typu „chceme menej prázdnych jázd“ na merateľné pravidlá a podporovaný dizajn procesu. Pracuje s plánovačmi, dopravcami, skladníkmi, finančným oddelením, integrátormi a vývojármi.

| Úloha | Praktický výstup |
|---|---|
| 🗣️ Fit-to-standard workshop | Procesná mapa, požiadavky na výnimky, merateľné kritériá úspechu |
| 🏗️ Dizajn architektúry | Výber embedded alebo samostatného riešenia, integračné rozhrania, hranice zodpovedností |
| 🧩 Kmeňové dáta | Mapa zdrojov, lokalít, dopravcov, jednotiek a pravidiel kvality údajov |
| ⚙️ Konfigurácia | Typy prepravných dokumentov, FU Building, plánovacie profily, tarifné a vysporiadacie nastavenia podľa rozsahu |
| 🔗 Integrácia | Nadviazanie objednávok, dodávok, skladu, dopravcov, faktúr a analytiky |
| 🧪 Testovanie | Testovací scenár a dôkazy od zdrojového dokladu až po finančné vysporiadanie |
| 🎓 Školenia a go-live | Príručky používateľov, cvičenia, podpora pri nasadení a analýza incidentov |

Konzultant by nemal optimalizovať iba počet nákladných áut. Ak sa výrazne zhorší včasnosť dodávok, preprava neplní podnikový cieľ. Kritériá musia pokrývať aj kvalitu služieb, bezpečnosť, prácu skladu, priestorové a hmotnostné obmedzenia, cenu a doložiteľnosť rozhodnutí.

## 🧪 Praktické cvičenia s testovacími dátami

Všetky úlohy používajú testovacie dáta a zjednodušené predpoklady. Vykonávajte ich mimo produkcie. Ak nemáte prístup k SAP TM, vyriešte ich v tabuľkovom procesore. Potom porovnajte výstup so systémovým výsledkom v oprávnenom výukovom prostredí.

### Cvičenie 1 - Výber vhodnej kapacity

Distribučné centrum LOC-BA má expedovať do LOC-KE 4 Freight Units s rovnakým časovým oknom. Všetok tovar je kompatibilný. Kapacita vyjadruje využiteľnú nosnosť, nie celkovú hmotnosť vozidla.

| Freight Unit | Palety | Hmotnosť | Objem |
|---|---:|---:|---:|
| FU-A | 4 | 1 800 kg | 10 m³ |
| FU-B | 5 | 2 300 kg | 14 m³ |
| FU-C | 3 | 1 500 kg | 9 m³ |
| FU-D | 2 | 900 kg | 6 m³ |

Vozidlo V1 má kapacitu 12 paliet, 7 000 kg, 42 m³ za 450 €. Vozidlo V2 má kapacitu 18 paliet, 9 000 kg, 55 m³ za 560 €. Predpokladajme, že všetky vozidlá sú dostupné, doba prepravy rovnaká a nepoužívame optimalizáciu ďalších jázd.

**Úloha:** Zvoľte najlacnejšiu uskutočniteľnú kombináciu, vypočítajte využitie jednotlivých kapacitných dimenzií.

<details>
<summary>✅ Kontrolné riešenie</summary>

Spolu 14 paliet, 6 500 kg, 39 m³. V1 nepostačuje z dôvodu počtu paliet, hoci by zvládlo hmotnosť aj objem. Jedno vozidlo V2 stojí 560 €, menej než dve V1 za 900 €. Využitie V2 je 77,8 % paliet, 72,2 % hmotnosti a 70,9 % objemu. V Transportation Cockpit porovnajte schopnosť priradiť všetky štyri FU a skontrolujte, či v pláne nezostala nepriradená požiadavka. Ak sa systém nedostane k rovnakému výsledku, preverte kapacitný profil, jednotky a ostatné obmedzenia.

</details>

### Cvičenie 2 - Kontrola časových okien

Nakládka LOC-BA je dostupná od 07:00. Trvá 45 minút; jazda do LOC-KE trvá 3 hodiny 50 minút, vrátane všetkých potrebných prestávok v tomto testovacom predpoklade. Vykládka trvá 30 minút. Príjemca akceptuje dokončenie vykládky najneskôr o 12:15.

**Úloha:** Určte predpokladaný príchod, koniec vykládky, časovú rezervu a vyhodnoťte oneskorenie nakládky o 25 minút.

<details>
<summary>✅ Kontrolné riešenie</summary>

Nakládka sa končí 07:45, príchod je 11:35 a vykládka sa končí o 12:05. Rezerva je 10 minút. Pri oneskorení nakládky o 25 minút nastane koniec vykládky o 12:30, čo znamená prekročenie termínu o 15 minút. V pláne treba hľadať uskutočniteľnú nápravu (napríklad dohoda s príjemcom o neskoršom okne, prípadne zmena schválenej kapacity). Nevymýšľajte kratší skutočný čas jazdy; evidujte nový plán aj skutočný priebeh.

</details>

### Cvičenie 3 - Výber dopravcu a tarifa

Pre plánovanú cestnú prepravu 420 km porovnajte dopravcu A s paušálom 500 € a príplatkom za mýto 75 € a dopravcu B so sadzbou 1,20 €/km, mýtom 55 € a poplatkom 40 €. Východisko: rovnaká kapacita, vhodnosť a kvalita služieb; bez DPH. Čakanie nebolo dohodnuté v základnej cene.

**Úloha:** Určte kalkulované ceny, rozdiel a citlivosť na dodatočný príplatok 25 € u A.

<details>
<summary>✅ Kontrolné riešenie</summary>

A: 500 + 75 = 575 €. B: 420 × 1,20 + 55 + 40 = 599 €. Dopravca A je lacnejší o 24 €. Po pripočítaní oprávneného príplatku 25 € by A stál 600 €, kým B zostáva 599 €. Výber sa zmení o 1 € v prospech B. Preverte dátum platnosti Freight Agreement, menu, základ tarify, jednotku vzdialenosti a zmluvné podmienky príplatku. Príplatok za čakanie nie je automaticky oprávnený len preto, že sa objavil na faktúre.

</details>

### Cvičenie 4 - Zmena zdrojového dokladu

Predajná objednávka SO-01 vytvorila FU-01 pre 8 paliet s hmotnosťou 3 200 kg. Následne sa objednávka upravila na 10 paliet s hmotnosťou 4 200 kg. Freight Order FO-01 bol pripravený s vozidlom s kapacitou 9 paliet a 5 000 kg. Preprava ešte nebola potvrdená dopravcom.

**Úloha:** Analyzujte, čo treba skontrolovať v Manage Freight Units a Manage Freight Orders; navrhnite bezpečnú reakciu.

<details>
<summary>✅ Kontrolné riešenie</summary>

Porovnajte referenciu na SO-01, aktuálne množstvo, hmotnosť a plánovací stav. Overte, či zmena zdrojovej objednávky podľa relevantnosti a konfigurácie aktualizovala alebo znovu vytvorila plánovací objekt. Nesmie sa vytvoriť duplicitná požiadavka pre tie isté palety. Vozidlo s deviatimi miestami nestačí. Preplánujte kapacitu alebo rozdeľte zásielku podľa platných pravidiel. Až po kontrole nového plánu odošlite správne údaje dopravcovi v testovacom scenári.

</details>

### Cvičenie 5 - Freight Settlement a kontrola faktúry

FO-02 má dohodnutý základ 750 € a schválené mýto 80 €. Dopravca fakturuje 930 € bez DPH, vrátane neidentifikovaného príplatku 100 €. Testovací interný prah na manuálnu kontrolu je rozdiel nad 20 €.

**Úloha:** Vypočítajte odchýlku, navrhnite postup kontroly a očakávaný výstup bez automatického zaplatenia.

<details>
<summary>✅ Kontrolné riešenie</summary>

Očakávaná suma je 830 €. Rozdiel 100 € predstavuje približne 12,0 % z očakávanej sumy a prekračuje interný testovací prah. Porovnajte doklad prepravy, dohodu, schválené služby, výpočet nákladov a podklady k príplatku. Skontrolujte referencie Freight Settlement Document a príslušný nákupný/účtovný doklad podľa konfigurácie. Ak chýba dôkaz k príplatku, označte odchýlku na riešenie zodpovednej osobe. Samotný výsledok cvičenia neautorizuje úhradu.

</details>

### Cvičenie 6 - Analýza kvality prepravy

V mesačnom testovacom reporte bolo 120 ukončených zásielok, z toho 107 dorazilo v dohodnutom okne. Celkové prepravné náklady dosiahli 38 400 €, prepravený objem 950 paliet. Celkovo bolo plánovaných 1 200 paletových miest v uskutočnených jazdách.

**Úloha:** Vypočítajte včasnosť, priemerné náklady na zásielku a paletu, celkové využitie paletovej kapacity a navrhnite diagnostiku.

<details>
<summary>✅ Kontrolné riešenie</summary>

Včasnosť = 107/120 = 89,2 %. Náklady na zásielku = 38 400/120 = 320 €. Náklady na paletu = 38 400/950 = 40,42 €. Agregované využitie paletovej kapacity je 950/1 200 = 79,2 %. Výsledky vyžadujú spoločnú definíciu časového okna; do včasnosti nesmú byť bez upozornenia zmiešané zrušené doklady. Podľa dôvodu oneskorenia odlíšte plánovanie, pripravenosť skladu, dopravcu a príjemcu. Pri vyhodnocovaní kapacity použite aj hmotnosť a objem; palety sú iba jedna dimenzia.

</details>

## 🐞 Typické problémy a kontrolné otázky

| Symptóm | Možná príčina | Prvá kontrola |
|---|---|---|
| Freight Unit chýba | Zdrojový doklad nie je relevantný pre TM alebo je nesprávne pravidlo | Typ dokumentu, integračné nastavenie, stav spracovania, FUB |
| Freight Unit nie je viditeľná v kokpite | Filter, časový horizont, plánovací stav alebo oprávnenia | Výberové kritériá, lokality, dátumy a používateľská rola |
| Systém neumožňuje priradenie nákladu | Porušený limit kapacity, blokovanie alebo nekompatibilita | Kontrola množstva, hmotnosti, objemu a plánovacieho profilu |
| Nesprávny termín prepravy | Kalendár, časové pásmo, vzdialenosť alebo plánovací horizont | Lokalita, okno príjmu a zdrojový dátum |
| Nesprávne účtované náklady | Platnosť dohody, nesprávne sadzby, mena alebo príplatok | Freight Agreement, Rate Table a výpočet prepravného dokladu |
| Nesúlad skladu a prepravy | Chýbajúca alebo neúspešná integrácia | Referencie dokladov, statusy, relevantné integračné správy |
| Duplicitné prepravné požiadavky | Prekrývajúci sa tok objednávky a dodávky | Zdroj identifikácie, dôvod vytvorenia a dokumentový tok |
| Nedoručený alebo oneskorený náklad | Odchýlka od plánovaného stavu | Skutočné udalosti, dátumy, dôvod a zodpovedná osoba |

Pri každom incidente si zapíšte reprodukovateľné kroky, čísla testovacích dokladov, očakávané verzus skutočné správanie a čas. Uveďte, či sa problém týka jediného dopravcu, lokality alebo všetkých požiadaviek. Nesnažte sa odstrániť následok zmenou veľkého počtu dokladov bez potvrdenej koreňovej príčiny.

## ✅ Praktický kontrolný zoznam implementácie

- [ ] Presne rozlíšená architektúra systému a dostupný licenčný rozsah.
- [ ] Identifikované inbound, outbound, stock transfer a prípadné vratkové scenáre.
- [ ] Správne kmeňové dáta, jednotky hmotnosti, objemu a kapacity.
- [ ] Správne prepojenia objednávok, dodávok, Freight Units a Freight Orders.
- [ ] Otestované časové okná, nedostatok kapacity a zmeny zdrojových objednávok.
- [ ] Otestované zmeny dopravcu a prepravné výnimky.
- [ ] Reprodukovateľné výpočty prepravných nákladov a vysporiadania.
- [ ] Overené oprávnenia, používateľské katalógy a integračné logy.
- [ ] Definované vlastníctvo incidentov a postup ich riešenia.
- [ ] Výsledky merané podľa včasnosti, nákladov a využiteľnosti kapacity.

## 📚 Oficiálne zdroje SAP

1. [SAP Help - Transportation Management, SAP S/4HANA](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/3dbac2009df0459da845e03e6802817f.html?locale=en-US)
2. [SAP Help - Transportation Management, SAP S/4HANA Cloud Public Edition](https://help.sap.com/docs/r/61e246f4b34c4e1790d8b7651c0b40a8/latest/en-US/6486beeb38114fdc94261ef2829d5b03.html)
3. [SAP Help - ERP Logistics Integration, SAP TM 9.6](https://help.sap.com/docs/SAP_TRANSPORTATION_MANAGEMENT/54cf405c9d9e4c96bf091967ea29d6a7/04474a8485384e3fbfcb346d943b3217.html)
4. [SAP Help - Transportation Cockpit (Public Edition)](https://help.sap.com/docs/SAP_S4HANA_CLOUD/61e246f4b34c4e1790d8b7651c0b40a8/54deed6bbd8047e28dfa219370b7832c.html?locale=en-US)
5. [SAP Help - Manage Freight Orders (Public Edition)](https://help.sap.com/docs/SAP_S4HANA_CLOUD/61e246f4b34c4e1790d8b7651c0b40a8/730adc4f88b84f9f8c7a27266fda0102.html)
6. [SAP Learning - Defining Transportation Documents](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/defining-transportation-documents_d7d89319-e8ad-44b3-9eb3-b77eb576bf4e)
7. [SAP Learning - Defining Planning Processes](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/defining-planning-processes_c47bf785-22c2-4136-8ffd-83b8a22718d6)
8. [SAP Learning - Defining the Transportation Cockpit Layout](https://learning.sap.com/courses/applying-planning-and-execution-in-sap-s-4hana-cloud-private-edition-transportation-management/defining-the-transportation-cockpit-layout_b866273c-0ffa-4024-a362-67ff0534a3da)
9. [SAP Learning - Settling Freight Charges](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/settling-freight-charges_b7224029-6904-4611-a191-6e3d125abda0)
10. [SAP Help - Freight Settlement](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/7eb8bdf270d84b16ab8a755d09b11e81.html)
11. [SAP Help - Advanced Shipping and Receiving](https://help.sap.com/docs/PRODUCT_ID/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/65c4edc97c5c45048192fb079cfd87f0.html?locale=en-US)
12. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

## 📖 Odporúčaná odborná literatúra

1. [Transportation Management with SAP S/4HANA](https://www.sap-press.com/transportation-management-with-sap-s4hana_5575/) - implementácia a používanie embedded TM, plánovanie, náklady a integrácia.
2. [Introducing Transportation Management in SAP S/4HANA](https://www.sap-press.com/introducing-transportation-management-in-sap-s4hana_5945/) - prehľad procesov a funkčného modelu riešenia.
3. [Integrated TM and EWM in SAP S/4HANA](https://www.sap-press.com/integrated-tm-and-ewm-in-sap-s4hana_5315/) - spolupráca skladových a prepravných procesov.
4. [Advanced Shipping and Receiving (ASR) in SAP S/4HANA](https://www.sap-press.com/introducing-advanced-shipping-and-receiving-asr-in-sap-s4hana_5836/) - moderné prepojenie nakládky, expedície a príjmu.

## 🎓 Ďalšie štúdium

[Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
