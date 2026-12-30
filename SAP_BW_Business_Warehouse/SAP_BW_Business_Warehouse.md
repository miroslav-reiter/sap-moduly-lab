# 📊 SAP BW - Business Warehouse

**SAP BW (SAP Business Warehouse)** je podnikové analytické a dátové skladové riešenie. Integruje, ukladá, harmonizuje a sprístupňuje dáta na reporting a rozhodovanie. Nie je transakčným ERP modulom rovnakej povahy ako SAP FI, MM alebo SD. Typicky prijíma dáta z podnikových transakčných systémov vrátane SAP ECC, SAP S/4HANA a ďalších podporovaných zdrojov.

**SAP BW/4HANA** je samostatný nástupnícky produkt určený pre SAP HANA. Má modernizované modelovanie, objekty a nástroje; nemožno ho zamieňať s klasickým SAP BW 7.x ani s databázou SAP HANA samotnou.

📚 [SAP Learning - Describing How SAP BW/4HANA Supports Data Warehousing](https://learning.sap.com/courses/getting-started-building-an-on-premise-data-warehouse-using-sap-bw-4hana/describing-how-sap-bw-4hana-supports-data-warehousing_f641e3d4-4c02-40f8-a56e-8080a2371567)

## 📌 Na čo sa používa SAP BW

- 🔗 Integrácia údajov z ERP, externých databáz a schválených ďalších zdrojov
- 🧹 Transformácia a harmonizácia kódov, jednotiek, mien a významu údajov
- 🗄️ Uchovávanie historických údajov pre analytické potreby
- 📊 Reporting predaja, financií, zásob, výroby a ďalších oblastí
- 🧮 Definovanie charakteristík, ukazovateľov a kľúčových metrík
- ⚙️ Automatizované načítanie, plánovanie a monitorovanie dátových procesov
- 🔐 Riadenie analytických oprávnení a kontrola kvality údajov

## 🧩 SAP BW, BW/4HANA a súvisiace riešenia

| Riešenie | Čo predstavuje | Typické nástroje alebo objekty |
|---|---|---|
| 🗄️ SAP BW 7.x | Klasický dátový sklad na platforme SAP NetWeaver | RSA1, RSPC, RSRT; podľa verzie InfoCube, DSO, MultiProvider |
| 📦 SAP BW/4HANA | Dátový sklad určený pre SAP HANA | BW Modeling Tools, BW/4HANA Cockpit, aDSO, CompositeProvider |
| ⚡ SAP HANA | Databázová a dátová platforma | Dátové tabuľky, oprávnenia, kalkulačné pohľady; nie samotný BW |
| 🏢 SAP S/4HANA Embedded Analytics | Analytika nad transakčným systémom, napríklad CDS pohľady | Analytické Fiori aplikácie, virtuálne modely |
| 📈 SAP Analytics Cloud | Analytické a plánovacie používateľské rozhranie podľa scenára pripojenia | Príbehy, reporty, vizualizácie |
| ☁️ SAP Datasphere | Cloudové dátové modelovanie a integrácia | Samostatné dátové priestory a podporované integračné scenáre |

Výber dátového skladu vychádza z potreby histórie, harmonizácie, analytického modelovania, zdrojových systémov a riadenia prístupov. Nie každá analýza vyžaduje uloženie kópie všetkých dát. Embedded Analytics môže napríklad poskytnúť živý pohľad na operatívny proces.

📚 [SAP Learning - Describing the SAP Data Modeling Solutions](https://learning.sap.com/courses/analytics-with-sap-solutions/describing-the-sap-data-modeling-solutions_a5ad8da4-d20b-40d2-af29-026003c67ab1)

## 🧩 Kľúčové dátové objekty

| Objekt | Význam | Čo kontrolovať |
|---|---|---|
| 🔌 Source System | Konfigurované pripojenie zdroja | Pôvod, autorizácia, kvalita a dostupnosť |
| 📥 DataSource | Rozhranie pre dátové polia zo zdroja | Zoznam polí, význam, spôsob prenosu |
| 🧮 Transformation | Mapovanie a výpočty medzi vrstvami | Dátový typ, jednotky, logika a chybové záznamy |
| 🚚 Data Transfer Process (DTP) | Prenos záznamov medzi dátovými objektmi | Rozsah, filter, režim prenosu, výsledok |
| 🗄️ DataStore Object (advanced, aDSO) | Moderný úložný objekt s režimom podľa modelovania | Kľúč, aktivácia, delta a história podľa typu |
| 🧷 InfoObject | Objekt so sémantikou charakteristiky alebo ukazovateľa | Typ, texty, atribúty, meny a jednotky |
| 🔗 CompositeProvider | Analytické kombinovanie poskytovateľov napr. join alebo union | Kardinalita, mapovanie, duplicity, rozsah |
| 📊 BW Query | Analytická definícia výstupu, filtrov a výpočtov | Význam agregácie, filtre, premenné |
| ⏱️ Process Chain | Orchestrácia opakovateľných dátových procesov | Závislosti, log, chybové kroky |

Historické klasické objekty nie sú automaticky podporované v každej verzii BW/4HANA. Napríklad existujúca implementácia s InfoCube si pri migrácii vyžaduje analýzu konverzie, nie iba premenovanie objektu na aDSO.

📚 [SAP Learning - Creating Data Models using SAP BW/4HANA](https://learning.sap.com/courses/analytics-with-sap-solutions/creating-data-models-using-sap-bw-4hana_a6cd9009-747a-40e4-809b-e1155f229406)

## 🔄 Dátový proces od zdroja po report

```mermaid
flowchart TD
    A["🏢 SAP ERP / ECC alebo S/4HANA"] --> C["📥 DataSource"]
    B["📁 Schválený externý zdroj"] --> C
    C --> D["🧮 Transformácia a harmonizácia"]
    D --> E["🚚 Prenos DTP"]
    E --> F{"Kontrola kvality a počtu riadkov"}
    F -->|Chyba| G["⚠️ Analýza logu a náprava"]
    G --> D
    F -->|Správne| H["🗄️ aDSO alebo objekt podľa verzie"]
    H --> I["🔗 CompositeProvider"]
    I --> J["📊 BW Query"]
    J --> K["📈 Oprávnený report"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef warning fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class A,B,C,D,E,H,I,J normal;
    class K success;
    class F,G warning;
```

Diagram predstavuje jednu možnú vrstvu modelovania; skutočná architektúra môže obsahovať viac fyzických vrstiev, virtuálne prístupy, live modely a ďalšie validačné kroky.

### 🧮 Full load a delta

Full load prenáša kompletný výber pre daný objekt alebo rozsah. Delta mechanizmus prenáša relevantné zmeny od posledného stavu, ak ho zdroj a dátový model podporujú. Delta neznamená automaticky iba nové riadky: zmeny a storno záznamy závisia od konkrétnej technológie. Pri opakovaní chybných behov treba overiť požiadavky, spôsob spracovania zmeny a riziko dvojitého započítania.

### 🔗 Join a Union

Join prepája riadky podľa kľúča. Union kombinuje dátové množiny s kompatibilným mapovaním. Nesprávna kardinalita alebo kľúč môže pri spojení vytvoriť viac riadkov, než očakávame. Pri sčítaní predajov preto preverujeme jedinečnosť záznamov a zmysel agregácie.

📚 [SAP Learning - Working with CompositeProviders](https://learning.sap.com/courses/upgrading-your-sap-bw-skills-to-sap-bw-4hana/working-with-compositeproviders_ce27d3fa-a3bb-4c25-9f1f-743088d7627c)

### 📏 Analytické metriky

| Pojem | Príklad |
|---|---|
| 📐 Charakteristika | Materiál, závod, obdobie |
| 🔢 Ukazovateľ | Predané množstvo, tržby, náklady |
| 🧮 Vypočítaný ukazovateľ | Hrubá marža alebo percentuálny podiel |
| 🔎 Premenná a filter | Výber roku, závodu a meny |
| 🏷️ Hierarchia | Produktová skupina alebo organizačné členenie |

Peňažné hodnoty so zmiešanými menami nemožno korektne sčítať bez vyjasnenia prevodu. Priemer percent z riadkov nie je všeobecne totožný s pomerom celkových súm. Stav zásob k dátumu často nie je aditívny naprieč dátumami.

## ⌨️ Najpodstatnejšie transakcie SAP BW

> [!IMPORTANT]
> Pre klasický SAP BW 7.x na samostatnom BW systéme. Nesmie sa predpokladať, že prihlásenie do obyčajného ERP/ECC systému automaticky sprístupní všetky BW transakcie. V BW/4HANA je modelovanie primárne v BW Modeling Tools a administrácia sa podľa oblasti presúva do BW/4HANA Cockpit. Niektoré SAP GUI nástroje zostávajú použiteľné.

| Transakcia | Úloha | Kontrola |
|---|---|---|
| 🟢 `RSA1` | Data Warehousing Workbench - správa klasických BW objektov a dátových tokov | Pripojenie, zdroj, model podľa verzie; prípadná údržba závisí od roly |
| 🟠 `RSPC` | Process Chain Maintenance - definície a logy dátových procesov | Stav jednotlivých krokov, log a závislosti; kontrola bez spúšťania |
| 🟢 `RSRT` | Query Monitor - technické testovanie, kontrola a administrácia analytických dotazov | Technický názov, zvolené filtre, výsledok a chyby |

SAP dokumentuje RSRT/RSRT2 aj pre BW/4HANA. Pri práci s dátovým modelom v BW/4HANA sa riaďte nástrojmi pre konkrétne vydanie, nie postupom RSA1 zo starej verzie. RSPC nie je automatickým oprávnením meniť alebo opakovane spúšťať produkčné reťazce.

📚 [SAP Help - BW Transaction Codes](https://help.sap.com/docs/SUPPORT_CONTENT/bwdabc/3767023185.html), [SAP Help - Monitoring Process Chain Runs](https://help.sap.com/docs/SAP_NETWEAVER_731_BW_ABAP/2e90b26cf7484203a523bf0f4b1bc137/479e9290dac60985e10000000a42189c.html?version=7.31.25), [SAP Help - Query Monitor (BW/4HANA)](https://help.sap.com/docs/SAP_BPC_VERSION_BW4HANA/dd104a87ab9249968e6279e61378ff66/a02a183d30805c59e10000000a114084.html?version=11.0.3)

### 🖥️ Autentické ukážky SAP

[SAP Learning - Working with SAP BW/4HANA Tools](https://learning.sap.com/courses/implementing-a-data-warehouse-using-sap-bw-4hana/working-with-sap-bw-4hana-tools_b736999f-bc57-4a3e-afd0-b13264c4cdb1) ukazuje BW Modeling Tools, Cockpit a SAP GUI v ich príslušnej úlohe. [SAP Help - Query Monitor for BW 7.5](https://help.sap.com/docs/SAP_NETWEAVER_750/04030263a0d041309a039fa3ea586720/a02a183d30805c59e10000000a114084.html?locale=en-US&state=PRODUCTION&version=7.5.29) vysvetľuje klasický monitor. Rozhrania sa môžu líšiť medzi verziami.

## 🔗 Integrácia SAP BW s ďalšími oblasťami

| Oblasť | Typ analytického výstupu |
|---|---|
| 🛒 SD | Predajné objednávky, fakturácia, tržby |
| 📦 MM | Nákup, dostupnosť zásob, pohyby materiálu |
| 💰 FI | Účtovné výkazy podľa mapovania a kontrolných pravidiel |
| 📊 CO | Náklady a marže podľa riadiacich jednotiek |
| 🏭 PP | Výkon výroby, plán oproti skutočnosti |
| 👥 HCM | Agregované personálne reporty s prísnymi oprávneniami |

## 👨‍💻 Kto je a čo robí SAP BW konzultant

| Činnosť | Výstup |
|---|---|
| 📋 Analýza potrieb | Definícia metrík, granularita, dátový slovník |
| 🧩 Dátové modelovanie | Návrh vrstiev, poskytovateľov, kľúčov a sémantiky |
| 🔗 Integrácia | Mapovanie zdrojových údajov, transformácií a režimu delta |
| 🧪 Testovanie | Rekonciliácia počtu riadkov a súm, funkčné a hraničné prípady |
| ⏱️ Prevádzka | Monitorovanie behov, logov a incidentov |
| 🔐 Bezpečnosť | Návrh analytických oprávnení, test obmedzenia prístupu |
| 📊 Reporting | Model query, filtre, metriky a vysvetlenie výsledku |
| 🚚 Migrácia | Inventarizácia objektov, plán konverzie, test parity |

## 🧪 Praktický SAP BW lab

Všetky dáta nižšie sú testovacie. Úlohy možno vyriešiť v tabuľkovom procesore. Ak máte oprávnený školský BW systém, používajte iba schválené testovacie modely a nesiahajte do produkcie.

### 📥 Cvičenie 1 - Dátová granularita

```csv
invoice,item,plant,material,qty,net_amount,currency
T100,10,1100,P01,2,200,EUR
T100,20,1100,P02,1,80,EUR
T101,10,1200,P01,3,300,EUR
T102,10,1100,P03,1,120,EUR
```

**Zadanie:** Určite zrnitosť, vhodný kľúč, počet riadkov a súčty. **Kontrola:** 4 položky, 3 doklady, kľúč invoice + item v tomto modeli, množstvo 7, suma 700 EUR. Závod 1100 má 400 EUR a 1200 má 300 EUR.

### 🔗 Cvičenie 2 - Riziko join duplicít

Testovacia tabuľka materiálov má kód P01 dvakrát s rozdielnymi jazykovými textami. Spojte ju s predajmi z cvičenia 1 iba podľa kódu.

**Zadanie:** Vysvetlite prečo sa suma zmení a ako upraviť spojenie. **Kontrola:** predaje P01 500 EUR sa pri dvoch zhodách nesprávne zdvojnásobia, suma bude 1 200 EUR za predpokladu jednej zhody pre ostatné kódy. Pred spojom treba obmedziť jazyk a platnosť, prípadne zmeniť model.

### 🔁 Cvičenie 3 - Delta a oprava

Pri aktualizácii položky T102/10 sa suma zmenila zo 120 na 100 EUR. V modeli máme definovaný režim nahradenia hodnoty podľa kľúča.

**Zadanie:** Vypočítajte nový súčet a vysvetlite riziko neoprávneného append. **Kontrola:** 680 EUR, ak hodnotu správne nahradíme. Pri chybných dvoch súčasne platných položkách bez storna dostaneme 800 EUR. Ide o zjednodušený model, skutočný delta formát treba overiť.

### 🧮 Cvičenie 4 - Správna agregácia marže

| Závod | Tržba | Náklady |
|---|---:|---:|
| 1100 | 400 € | 300 € |
| 1200 | 300 € | 180 € |

**Zadanie:** Určite maržu v eurách a percentá pre celok. **Kontrola:** 220 €; 220 / 700 = 31,43 %. Priemer percent 25 % a 40 % by bol 32,5 %, čo je iný ukazovateľ.

### ⏱️ Cvičenie 5 - Chybný process chain

Testovací reťazec má postup A: načítanie, B: transformácia, C: kontrola a D: publikovanie. Krok B zlyhal kvôli neznámej jednotke množstva.

**Zadanie:** Zaznamenajte konkrétny chybový log, určenie vlastníka, riziko opätovného prenosu a podmienku spustenia nadväzujúceho kroku. **Kontrola:** neuspešný stav B zabraňuje označeniu celého procesu za kompletný. Všetky opätovné behy až po schválení a kontrole, že nespôsobia duplicity.

### 🔐 Cvičenie 6 - Analytické oprávnenia

Používateľ A smie vidieť závod 1100, používateľ B oba závody. Použite dátový súbor z prvého cvičenia.

**Zadanie:** Vytvorte pozitívne a negatívne testy pre jednotlivé filtre. **Kontrola:** A vidí 400 EUR, B 700 EUR. A nesmie získať výsledky závodu 1200 cez alternatívnu query ani export. Predpokladá sa, že model a oprávnenia boli navrhnuté na túto granularitu.

### 📊 Cvičenie 7 - Rekonciliácia reportu

Zdroj hlási 4 riadky a 700 EUR, BW po korektnom načítaní 4 riadky a 700 EUR, query s filtrom 1100 hlási 3 riadky a 400 EUR.

**Zadanie:** Rozlíšte správne filtrovanie od chyby načítania a dokumentujte očakávania. **Kontrola:** všetky tri výsledky sú v modeli konzistentné. Bez poznania aktívnych filtrov nemožno porovnávať sumy naslepo.

## ✅ Kontrolný zoznam pred realizáciou

- [ ] Poznám edíciu: BW 7.x alebo BW/4HANA a príslušné modelovacie nástroje.
- [ ] Poznám zrnitosť, kľúč a zdroj každej dátovej vrstvy.
- [ ] Overil som meny, jednotky, historickú platnosť a join kardinalitu.
- [ ] Rozlišujem full load, delta a aktualizáciu podľa kľúča.
- [ ] Kontrolujem log process chain bez neautorizovaného spustenia.
- [ ] Overil som query filtre, kontrolné súčty a analytické oprávnenia.
- [ ] Dôkazy neobsahujú dôverné podnikové údaje.

## 🖼️ Autentické ukážky používateľského rozhrania

### 🔌 Údržba zdrojových systémov v BW Modeling Tools

![Autentická obrazovka SAP BW/4HANA Modeling Tools s údržbou zdrojových systémov](https://learning.sap.com/service/media/topic/f8332688-1bd7-4b4f-9aa3-d4e7bbe9b664/DBW462_22_en-US_media/DBW462_22_en-US_images/BWMT%20SourceSystems_LJ.png)

Oficiálna ukážka SAP BW/4HANA zachytáva správu zdrojových systémov v modelovacích nástrojoch. Pri modelovaní dátového skladu konzultant potrebuje najskôr správne určiť typ a identitu zdrojového systému, pretože od nich závisí dostupnosť dát a následný návrh extrakcie. Rozhranie sa líši podľa verzie BW; nejde o univerzálnu obrazovku klasického SAP BW 7.5.

Zdroj: [SAP Learning - Working with the New Tools of SAP BW/4HANA](https://learning.sap.com/courses/upgrading-your-sap-bw-skills-to-sap-bw-4hana/working-with-the-new-tools-of-sap-bw-4hana_e67dcf1a-a673-47a4-85fd-c8a8d47668c4).

### 📊 SAP BW/4HANA Cockpit - správa dátových objektov

![Autentická obrazovka SAP BW/4HANA Cockpit s kartami správy dátových objektov](https://learning.sap.com/service/media/topic/bce2eb99-69b0-46cd-8212-a0595f2eb587/DBW462_22_en-US_media/DBW462_22_en-US_images/BW4Cockpit2b_LJ.png)

Originálna webová obrazovka BW/4HANA Cockpit zobrazuje prehľad správy DataStore Objects, InfoObjects, Open Hub Destinations a ďalších oblastí. V praktickej práci si všimnite, že Cockpit poskytuje centrálne vstupy pre správu a monitorovanie, zatiaľ čo modelovanie dátových objektov prebieha v príslušných modelovacích nástrojoch. Použiteľné funkcie závisia od roly a vydania systému.

Zdroj: [SAP Learning - Working with the New Tools of SAP BW/4HANA](https://learning.sap.com/courses/upgrading-your-sap-bw-skills-to-sap-bw-4hana/working-with-the-new-tools-of-sap-bw-4hana_e67dcf1a-a673-47a4-85fd-c8a8d47668c4).

> © 2026 SAP SE or an SAP affiliate company. All rights reserved. Snímky sú nezmenené, priamo z verejných vzdelávacích materiálov SAP Learning, a slúžia výlučne na vysvetlenie rozhrania. SAP a príslušné názvy produktov sú ochranné známky SAP SE alebo jeho pridružených spoločností. Nejde o materiál schválený ani sponzorovaný SAP. [Autorské práva SAP](https://www.sap.com/about/legal/copyright.html). Rok predstavuje aktuálny webový copyright; samostatný rok vyhotovenia obrazoviek nie je uvedený.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Describing SAP BW/4HANA](https://learning.sap.com/courses/analytics-with-sap-solutions/describing-sap-bw-4hana_b4f2b54b-b4f4-40c7-9c6a-3e3c0f02afab)
2. [SAP Learning - Creating Data Models using SAP BW/4HANA](https://learning.sap.com/courses/analytics-with-sap-solutions/creating-data-models-using-sap-bw-4hana_a6cd9009-747a-40e4-809b-e1155f229406)
3. [SAP Learning - Identifying Key Aspects of SAP BW/4HANA Modeling](https://learning.sap.com/courses/implementing-modeling-scenarios-in-sap-bw-4hana/identifying-key-aspects-of-sap-bw-4hana-modeling_f0cc7b2a-0879-49a9-becb-926859c2efd1)
4. [SAP Learning - Working with SAP BW/4HANA Tools](https://learning.sap.com/courses/implementing-a-data-warehouse-using-sap-bw-4hana/working-with-sap-bw-4hana-tools_b736999f-bc57-4a3e-afd0-b13264c4cdb1)
5. [SAP Help - Business Warehouse Transaction Codes](https://help.sap.com/docs/SUPPORT_CONTENT/bwdabc/3767023185.html)
6. [SAP Help - Query Monitor BW 7.5](https://help.sap.com/docs/SAP_NETWEAVER_750/04030263a0d041309a039fa3ea586720/a02a183d30805c59e10000000a114084.html?locale=en-US&state=PRODUCTION&version=7.5.29)

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
