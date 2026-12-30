# 📊 SAP CO - Controlling

**SAP CO (Controlling)** je funkčná oblasť systému SAP ERP (SAP ECC) a SAP S/4HANA určená na manažérske účtovníctvo, plánovanie a vyhodnocovanie nákladov, výnosov a hospodárskej výkonnosti podniku. Umožňuje sledovať, kde a prečo vznikajú náklady, koľko stojí výroba alebo poskytnutie služby a ako jednotlivé oblasti prispievajú k výsledku podniku.

V SAP S/4HANA sa používa aj označenie **Management Accounting**. CO je úzko integrované s FI, MM, SD, PP a projektovým riadením. Vhodne navrhnuté nákladové objekty, kalkulačné pravidlá a reporty pomáhajú manažérom rozhodovať o využití kapacity, cenotvorbe, výrobnom pláne alebo zlepšení efektivity.

📚 [SAP Learning - Outlining Management Accounting in SAP S/4HANA](https://learning.sap.com/courses/outlining-cost-management-and-profitability-analysis/outlining-management-accounting-in-sap-s-4hana_b8c91e0e-e286-4c8d-a0c5-c3febb1abc6d)

## 📌 Na čo sa používa SAP CO

- 🏢 **Cost Center Accounting (CCA)** - plánovanie a vyhodnocovanie nákladov podľa útvarov a zodpovednosti
- 📋 **Internal Orders (IO)** - sledovanie nákladov konkrétnych aktivít, kampaní alebo interných projektov
- 🔗 **Overhead Cost Controlling (CO-OM)** - alokácia a vyhodnocovanie režijných nákladov vrátane činností a rozvrhov
- 🧮 **Product Cost Planning (CO-PC-PCP)** - kalkulácia nákladov výrobkov alebo služieb
- 🏭 **Cost Object Controlling (CO-PC)** - vyhodnotenie nákladov výrobných zákaziek, nedokončenej výroby a odchýlok
- 📈 **Profit Center Accounting (PCA)** - sledovanie nákladov a výnosov zodpovedných podnikových oblastí
- 🎯 **Profitability Analysis (CO-PA), Margin Analysis** - analýza výnosov, nákladov a marží podľa trhových dimenzií
- 🔍 **Plan/Actual reporting** - porovnanie plánu so skutočnosťou, príčin odchýlok a možných opatrení

| Oblasť | Hlavná otázka | Príklad |
|---|---|---|
| 🏢 Cost Center Accounting | Kde náklad vznikol a kto zaň zodpovedá? | IT, administratíva, výrobná dielňa |
| 📋 Internal Order | Aké náklady vznikli pri konkrétnej aktivite? | Marketingová kampaň, presun prevádzky |
| 🧮 Product Cost Planning | Koľko by malo stáť vyrobenie jednotky produktu? | Kalkulácia výroby čerpadla |
| 🏭 Cost Object Controlling | Aký bol skutočný priebeh a výsledok zákazky? | Skutočné náklady výrobnej zákazky a odchýlky |
| 📈 Profit Center Accounting | Aké výsledky dosahuje zodpovedná časť podniku? | Produktová divízia, región |
| 🎯 Profitability Analysis | Ktoré produkty, zákazníci či segmenty prispievajú k marži? | Porovnanie predajných kanálov |

Princípom CO nie je vybrať jednu univerzálnu dimenziu pre všetky hodnoty. Nákladové stredisko, interná zákazka, profit centrum a segment ziskovosti riešia rôzne analytické otázky. V konkrétnom procese treba rozlíšiť **reálny a štatistický objekt** a spôsob odvodenia ďalších dimenzií, aby sa údaje nesčítavali dvakrát.

### 🧭 Rozdiel SAP FI a SAP CO

| Oblasť | SAP FI - Financial Accounting | SAP CO - Controlling |
|---|---|---|
| 🎯 Primárny účel | Finančné účtovníctvo a finančné výkazy | Manažérske účtovníctvo, plán a rozhodovanie |
| 🏢 Typická jednotka | Company Code | Controlling Area, Operating Concern |
| 📋 Typické údaje | Účty, doklady, partneri, pohľadávky, záväzky | Nákladové druhy, nákladové objekty, aktivity, kalkulácie, segmenty ziskovosti |
| 📊 Výstupy | Účtovná súvaha, výsledovka, saldokonto | Plán/skutočnosť, rozvrhy nákladov, kalkulácie, odchýlky a marže |
| 🔄 Periodické spracovanie | Účtovná uzávierka, odsúhlasenie a ocenenie | Alokácie, kalkulácia, zúčtovanie, manažérska analýza |

V SAP S/4HANA Universal Journal integruje relevantné skutočné účtovné položky FI a CO, nie však všetky plánovacie údaje a ľubovoľné reportovacie modely do jednej tabuľky. Preto aj pri spoločnej dátovej architektúre treba porovnávať rovnakú knihu, obdobie, menu a dimenzie.

📚 [SAP Learning - Describing the Components of Management Accounting](https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-s-4hana/describing-the-components-of-management-accounting)

## 🏢 Organizačná štruktúra SAP CO

| Jednotka alebo objekt | Význam | Testovací príklad |
|---|---|---|
| 🌐 **Client (Mandant)** | Logicky samostatný SAP klient | 100 |
| 🏢 **Company Code (Účtovný okruh)** | Účtovná jednotka finančného účtovníctva | 1000 |
| 📊 **Controlling Area (Kontrolingový okruh)** | Základná jednotka interného účtovníctva, do ktorej sa priraďujú kompatibilné účtovné okruhy | A000 |
| 🎯 **Operating Concern (Oblasť ziskovosti)** | Najvyššia základná organizačná jednotka analýzy ziskovosti CO-PA | A000 |
| 🏢 **Cost Center (Nákladové stredisko)** | Spravidla miesto vzniku režijných nákladov a zodpovednosti | CC-IT, CC-MONT |
| 📈 **Profit Center (Ziskové stredisko)** | Manažérsky pohľad na výnosy, náklady a výsledky zodpovednej časti podniku | PC-BIKES |
| 📋 **Internal Order (Interná zákazka)** | Nákladový objekt konkrétnej aktivity, udalosti alebo interného účelu | IO-CAMP-01 |
| 🏭 **Production Order (Výrobná zákazka)** | Logistický a nákladový objekt výroby, ak je daný proces nastavený na zber nákladov na zákazke | WO-TEST-01 |
| 🧩 **WBS Element (Prvok štruktúry projektu)** | Objekt projektového riadenia využiteľný aj na priradenie relevantných nákladov | PRJ-TEST.1 |

Kontrolingový okruh a účtovný okruh sú organizačné jednotky. Nákladové stredisko a interná zákazka sú objekty na priradenie nákladov. Profit centrum je odlišná manažérska dimenzia; môže byť odvodené napríklad z kmeňových dát materiálu alebo strediska. Oblasť ziskovosti definuje rámec pre trhové charakteristiky, nie alternatívu ku klasickým finančným účtom.

```mermaid
flowchart TD
    C["🌐 Mandant 100"] --> CA["📊 Kontrolingový okruh A000"]
    CA -.-> OC["🎯 Operating Concern"]
    CA --> CC["🏢 Účtovný okruh 1000"]
    CA --> CCA["🏢 Nákladové strediská"]
    CA --> IO["📋 Interné zákazky"]
    CA --> PCA["📈 Ziskové strediská"]
    CC -.-> COST["🏭 Výrobné / projektové objekty"]
    OC -.-> PA["🎯 Segmenty ziskovosti"]
    classDef struct fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef objects fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class C,CA,CC,OC struct;
    class CCA,IO,PCA,COST,PA objects;
```

Skutočné priradenia a validácie závisia od konkrétnej edície a nastavenia; napríklad v prípade viacerých účtovných okruhov v jednom kontrolingovom okruhu je dôležitá ich kompatibilita. Diagram nezobrazuje všetky možné priradenia.

Zdroj: [SAP Learning - Describing the Organizational Units on which Cost Center Accounting is Based](https://learning.sap.com/courses/configuring-cost-center-accounting/describing-the-organizational-units-on-which-cost-center-accounting-is-based_c2f992a3-b04f-4bf0-ad28-55c5fa7fdc3b).

## 🧩 Kmeňové dáta (Master Data)

| Kmeňový objekt | Účel | Čo preveriť |
|---|---|---|
| 🔢 **Cost Element (Nákladový druh)** | Klasifikuje ekonomický druh nákladu alebo vnútorného toku hodnoty | Typ a kategória, účtová osnova, rozsah platnosti a priradenie |
| 🏢 **Cost Center** | Zodpovednosť za vznik nákladov | Kontrolingový okruh, účtovný okruh, platnosť, hierarchia, profit centrum |
| 🧑‍🔧 **Activity Type (Druh výkonu)** | Identifikuje výkon strediska, napríklad strojová hodina alebo servisná hodina | Jednotka, stredisko, plánované množstvá, cena aktivity |
| 📏 **Statistical Key Figure (Štatistický ukazovateľ)** | Pomôcka na rozvrhovanie alebo vyhodnocovanie výkonov, napríklad počet zamestnancov alebo plocha | Definícia, typ ukazovateľa, obdobie, zdroj čísel, jednotka |
| 📋 **Internal Order** | Objekt zberu a sledovania nákladov konkrétnej činnosti | Typ, stav, zodpovednosť, prípadný rozpočet, pravidlo zúčtovania |
| 📈 **Profit Center** | Manažérska výsledková dimenzia | Platnosť, hierarchia, priradenia k strediskám, materiálom a ďalším objektom |
| 🎯 **Profitability Segment** | Kombinácia relevantných trhových charakteristík | Zdroj charakteristík, napríklad produkt, zákazník, región alebo kanál |
| 📦 **Materiál, BOM, routing, pracovisko** | Logistický podklad kalkulácie nákladov výrobku pri kalkulácii s množstvovou štruktúrou | Platnosť, množstvá komponentov, časy, ceny a priradené strediská |
| ⚙️ **Costing Variant (Variant kalkulácie)** | Sada pravidiel výpočtu a ocenenia kalkulácie | Dátumy, variant ocenenia, množstvová štruktúra, účel kalkulácie |

### 🔢 Primárne a sekundárne nákladové druhy

| Typ | Vysvetlenie | Príklad |
|---|---|---|
| 💰 Primárne náklady/výnosy | Vychádzajú typicky z ekonomických transakcií účtovaných v FI, MM alebo SD | Náklad na elektrinu, servis od dodávateľa, výnos zo služby |
| 🔄 Sekundárne náklady | Vyjadrujú relevantné vnútropodnikové toky hodnoty v CO, podľa kategórií a nastavení | Alokácia servisných hodín, režijný rozvrh, zúčtovanie na prijímajúci objekt |

V ECC môžu nákladové druhy existovať ako samostatné kmeňové objekty CO. V SAP S/4HANA sú primárne náklady alebo výnosy a sekundárne náklady klasifikované v rámci účtov hlavnej knihy. Pri prechode z ECC je preto dôležité prehodnotiť kmeňové dáta a reporty, nie používať historické transakcie bez kontroly.

### 🏢 Cost Center a Profit Center

Nákladové stredisko pomáha vysvetliť **kto spotreboval zdroje** a plní zodpovednosť za náklady. Profit centrum pomáha vysvetliť **ktorá manažérska oblasť dosiahla hospodársky výsledok**, pričom môže kombinovať náklady aj výnosy. Jednotka môže mať viac nákladových stredísk priradených k jednému profit centru.

```mermaid
flowchart TD
    D["🧾 Relevantný nákladový doklad FI"] --> CC["🏢 CC-MONT: montáž"]
    CC -.-> PC["📈 PC-BIKES: výrobková divízia"]
    CC --> R["📊 Náklady montáže"]
    PC --> P["💰 Náklady a výnosy divízie"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef output fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class D,CC,PC normal;
    class R,P output;
```

📚 [SAP Learning - Managing Master Data](https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-4hana/managing-master-data-2), [SAP Learning - Explaining Profit Centers in Financial Accounting and Management Accounting](https://learning.sap.com/courses/applying-business-processes-in-management-accounting-and-profitability-analysis/explaining-profit-centers-in-financial-accounting-and-controlling_e5672ece-309d-446f-98b8-58818a83bf64)

## 🔄 Plánovanie, skutočné náklady a vyhodnotenie

### 📈 Plánovanie nákladov a výkonov strediska

Plánovanie vychádza z očakávaného využitia zdrojov. Controllor plánuje množstvá, sadzby, režijné náklady a potrebné kapacity na príslušné obdobie. Skutočné hodnoty sa následne získavajú z realizovaných obchodných udalostí.

| Pojem | Charakteristika |
|---|---|
| 🎯 Plan (Plán) | Očakávané hodnoty pri stanovených predpokladoch pre vybrané obdobie |
| 📝 Actual (Skutočnosť) | Zaznamenané hodnoty z reálne vykonaných transakcií v testovanom procese |
| 📐 Target (Cieľové náklady) | Referenčné náklady prispôsobené relevantnému množstvu výstupu podľa metódy |
| 📉 Variance (Odchýlka) | Rozdiel medzi vybranými porovnávanými hodnotami, ktorý treba vysvetliť |
| ⏱️ Activity Price (Cena výkonu) | Oceňovanie činností, napríklad EUR za servisnú alebo strojovú hodinu |

Pri výrobnom procese sa plánované a cieľové náklady nemusia rovnať. Ak sa namiesto 100 ks vyrobí 80 ks, nie je spravodlivé automaticky porovnať celkové skutočné náklady pri 80 ks s plánom pre 100 ks. Pri analýze musíme zohľadniť variabilnosť nákladov a kalkulačné pravidlá.

### 🔄 Priama alokácia výkonov, distribúcia a prirážka

Manažérske účtovníctvo umožňuje priradiť náklady bližšie k objektu, ktorý spotreboval zdroje. Rozlišujeme viac postupov a nevyužívame ich ako synonymá.

| Metóda | Princíp | Príklad |
|---|---|---|
| ⏱️ Direct Activity Allocation (Priama alokácia výkonu) | Ocenenie množstva výkonu a tok hodnoty od poskytujúceho strediska k prijímajúcemu objektu | Montáž spotrebuje 12 hodín servisu |
| 📊 Distribution (Distribúcia) | Rozdelenie relevantných primárnych nákladov na prijímateľov so zachovaním pôvodného druhu účtu | Elektrina rozdelená podľa meranej spotreby |
| 🔄 Assessment (Rozvrh režijných nákladov) | Prerozdelenie hodnoty prostredníctvom určeného nákladového druhu rozvrhu, nie zachovanie každého pôvodného účtu | Správa budov podľa podlahovej plochy |
| 🧮 Overhead Costing (Režijná kalkulácia) | Výpočet režijných nákladov podľa schválených základov a sadzieb | Režijná prirážka z priameho výrobného materiálu |
| 📋 Settlement (Zúčtovanie) | Prenos relevantných hodnôt zo zberného objektu na oprávnených prijímateľov podľa pravidla | Interná zákazka na zodpovedné stredisko, prípadne majetkový alebo iný povolený objekt |

V klasickom CO možno používať rozvrhové cykly a segmenty. V príslušných verziách S/4HANA existujú aj možnosti Universal Allocation. Pravidlá alokácie sa navrhujú tak, aby rozvrhnutá hodnota a zdrojové sumy boli vysvetliteľné. V rámci podniku samotný presun nákladov nevytvára nový externý náklad.

```mermaid
flowchart TD
    A["💰 Náklad na servis"] --> S["🏢 CC-SERVIS: odosielateľ"]
    S --> K["📏 Oceniteľné hodiny / rozvrhový kľúč"]
    K --> R1["🏭 CC-MONT"]
    K --> R2["🏭 CC-BAL"]
    R1 --> V["📊 Skontrolovať súčet alokácií"]
    R2 --> V
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef check fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef output fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class A,S,R1,R2 normal;
    class K,V check;
```

### 📋 Internal Orders - interné zákazky

Interná zákazka umožňuje sledovať náklady určitej aktivity mimo bežného sledovania útvaru. Môže obsahovať plán, zodpovednosť, rozpočtové pravidlá podľa konfigurácie a pravidlo zúčtovania. Napríklad v marketingovej kampani potrebujeme rozlíšiť schválený rozpočet, náklady podľa dokladov a výslednú alokáciu do zodpovedného strediska.

| Rozlíšenie | Význam |
|---|---|
| 📋 Reálna zákazka | Je relevantným nákladovým objektom; hodnoty sa spracúvajú podľa jej účelu a pravidiel zúčtovania |
| 🏷️ Štatistická zákazka | Slúži na doplnkové sledovanie pri existujúcom reálnom priradení; štatistické hodnoty sa nealokujú nezávisle ako skutočné náklady |
| ⚙️ Pravidlo zúčtovania | Definuje povolený prijímajúci objekt a relevantné pravidlá prenesenia hodnôt |
| 💰 Rozpočet | Schválený rámec dostupných prostriedkov, ak je rozpočtovanie a kontrola aktivovaná |

Plánovaná suma 10 000 EUR nie je automaticky schválený rozpočet a rozdiel voči skutočnosti -1 000 EUR nie je automaticky úspora. Zohľadnite stav projektu, budúce záväzky, rozsah vykonanej práce a rozpočtové pravidlá.

📚 [SAP Learning - Using Overhead Orders](https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-s-4hana/using-overhead-orders), [SAP Help - Real and Statistical Orders](https://help.sap.com/docs/SUPPORT_CONTENT/ficontrolling/3361880494.html)

## 🏭 Product Cost Controlling a kalkulácia výroby

### 🧮 Product Cost Planning - plánované výrobné náklady

Pri kalkulácii s množstvovou štruktúrou systém využíva platnú kombináciu materiálov, kusovníka, výrobného postupu, časových údajov, cien aktivity a kalkulačných pravidiel. Kalkulácia bez množstvovej štruktúry predstavuje iný postup, napríklad keď organizačný model používa pripravené manuálne kalkulačné vstupy bez príslušných logistických kmeňových dát.

Testovací model výroby jedného produktu:

| Nákladová položka | Vstup | Náklad na kus |
|---|---|---:|
| 📦 Materiál A | 2 ks × 15 EUR | 30 EUR |
| 📦 Materiál B | 4 ks × 5 EUR | 20 EUR |
| 🧑‍🔧 Práca | 0,5 h × 40 EUR/h | 20 EUR |
| ⚙️ Stroj | 0,25 h × 60 EUR/h | 15 EUR |
| 🧮 Režijná prirážka | 10 % z priameho materiálu 50 EUR | 5 EUR |
| **Spolu** | | **90 EUR** |

Pri predajnej cene 120 EUR na kus je zjednodušený rozdiel medzi cenou a kalkulovanými nákladmi 30 EUR na kus. To nie je automaticky čistý zisk podniku; v modeli môžu chýbať ďalšie predajné, administratívne, finančné alebo ostatné náklady.

```mermaid
flowchart TD
    M["📦 Ceny a množstvá komponentov"] --> C["🧮 Výrobná kalkulácia"]
    B["🧱 Kusovník"] --> C
    R["📋 Routing a časy"] --> C
    A["⏱️ Ceny výkonov pracovísk"] --> C
    O["🏢 Pravidlá režijných prirážok"] --> C
    C --> V["📊 Kalkulované náklady na jednotku"]
    V --> REVIEW{"Schválená kontrola výsledku?"}
    REVIEW -->|"Nie"| FIX["⚠️ Analyzovať vstupy"]
    FIX --> C
    REVIEW -->|"Áno"| USE["✅ Výstup pre príslušný podnikový účel"]
    classDef source fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef check fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef result fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class M,B,R,A,O,C source;
    class REVIEW,FIX check;
    class V,USE result;
```

### 🏭 Cost Object Controlling - od výrobnej zákazky po výsledok

Výrobná zákazka môže byť zberným objektom nákladov na komponenty, odvodené interné výkony či režijné hodnoty. Príjem hotových výrobkov môže viesť k pripísaniu hodnoty na zákazku podľa spôsobu ocenenia. Pri uzávierke sa následne kontroluje nedokončená výroba, odchýlky a zúčtovanie podľa konkrétneho scenára.

| Stav alebo proces | Kontrolná otázka |
|---|---|
| 🧾 Výdaj materiálu | Aké množstvá komponentov boli reálne spotrebované a ako sa ocenili? |
| 📝 Potvrdenie operácie | Koľko času a výkonov bolo zaznamenaných a v akých jednotkách? |
| 📦 Príjem výrobku | Koľko výrobkov bolo prijatých a akou hodnotou sa zápis ocení? |
| 🧮 WIP (Work in Process) | Aká hodnota nedokončenej výroby sa podľa relevantnej metódy vykazuje? |
| 📉 Variance Calculation | Aké odchýlky vznikli voči cieľovým nákladom a ktoré príčiny sú identifikované? |
| 🔄 Settlement | Ktoré hodnoty sa prenesú na povolené prijímajúce objekty a účty? |

V procesoch Product Cost by Order a Product Cost by Period sa môže líšiť spôsob zberu nákladov a výpočtu WIP. Niektoré scenáre používajú **Product Cost Collector**, iné výrobnú zákazku. V SAP S/4HANA Public Edition sa v príslušnom rozsahu využíva aj event-based production cost posting; tradičný uzávierkový harmonogram preto nesmie byť bez kontroly kopírovaný do každej edície.

Material Ledger je v štandardnej architektúre SAP S/4HANA povinnou súčasťou ocenenia materiálu. Samotné **Actual Costing nie je povinné v každom nasadení** ([SAP Help - Installation, Actual Costing/Material Ledger](https://help.sap.com/docs/SAP_S4HANA_ON-PREMI-SE/af9ef57f504840d2b81be8667206d485/97f1d353ca9f4408e10000000a174cb4.html)). Treba odlíšiť evidenciu materiálových hodnôt od dodatočného výpočtu skutočnej periodickej ceny a súvisiaceho ocenenia.

📚 [SAP Learning - Describing Cost Object Controlling and Material Ledger Valuation](https://learning.sap.com/courses/applying-business-processes-in-management-accounting-and-profitability-analysis/describing-cost-object-controlling-and-material-ledger-valuation_cbcb6547-6601-496f-9714-acb7e6ff58c7), [SAP Learning - Performing Settlement](https://learning.sap.com/courses/cost-object-controlling-in-sap-s-4hana/performing-settlement).

### 📉 Analýza odchýlok

Pri odchýlkach treba rozlišovať, či vznikli pre rozdiel ceny komponentov, množstva materiálu, výkonu, času, kvality, objemu výroby alebo iného vstupu. Časť odchýlok môže byť výsledkom kalkulačného pravidla a nie prejavom prevádzkovej chyby.

| Situácia | Príklad diagnostiky |
|---|---|
| 📦 Vyššia spotreba materiálu | Porovnať platný kusovník, skutočný výdaj, množstvo výrobkov a nepodarky |
| 💶 Vyššia cena materiálu | Preveriť ocenenie, referenčnú kalkuláciu a relevantnú cenu |
| ⏱️ Dlhšia výrobná operácia | Porovnať potvrdené hodiny, plánovaný čas, kapacitu a príčinu odstávky |
| 🧮 Odlišná sadzba výkonu | Preveriť cenu aktivity, obdobie a zdroj jej výpočtu |
| 📉 Rozdiel množstva výstupu | Porovnať plán, skutočnosť a vhodný cieľový výpočet |
| ⚠️ Chýbajúce alebo nesprávne priradenie | Overiť zdrojový doklad, objekt CO, platnosť a odvodenie dimenzie |

📚 [SAP Learning - Performing Variance Calculation](https://learning.sap.com/courses/cost-object-controlling-in-sap-s-4hana/performing-variance-calculation)

## 🎯 Analýza ziskovosti a Margin Analysis

CO-PA pomáha analyzovať výsledok podľa relevantných trhových charakteristík a kombinácií, napríklad produkt, zákazník, geografický segment či predajný kanál.

| Prístup | SAP ERP / ECC | SAP S/4HANA |
|---|---|---|
| 📒 Account-based profitability analysis | Analýza na základe účtov/nákladových druhov | Margin Analysis ako účtovne orientovaný prístup s integráciou Universal Journal |
| 🧮 Costing-based profitability analysis | Model hodnotových polí a vlastnej logiky ocenenia | V príslušných edíciách a nasadeniach môže zostať podporovaný paralelne; preveriť rozsah |
| 📈 Profit Center Accounting | Manažérske vyhodnotenie zodpovedných jednotiek | Integrované reporty na základe relevantných položiek a dimenzií v Universal Journal |

Profit centrum nie je to isté ako segment ziskovosti. Profit centrum odpovedá na otázku, ktorá organizačne zodpovedná oblasť dosahuje výsledok. Segment ziskovosti umožňuje kombinovať viaceré trhové charakteristiky podľa obchodnej potreby.

### 📊 Jednoduchá analýza marže

| Produkt | Výnosy EUR | Relevantné náklady EUR | Rozdiel EUR | Marža |
|---|---:|---:|---:|---:|
| A | 12 000 | 9 000 | 3 000 | 25 % |
| B | 10 000 | 8 500 | 1 500 | 15 % |
| **Spolu** | **22 000** | **17 500** | **4 500** | **20,45 %** |

Marža v tomto modeli = (výnosy - relevantné náklady) / výnosy × 100. Celková marža nemá byť jednoduchým aritmetickým priemerom 25 % a 15 %, pretože produkty majú odlišný objem výnosov. Pred porovnaním je nutné vysvetliť, ktoré náklady sú zahrnuté, ako sa oceňujú a aký je účel ukazovateľa.

📚 [SAP Learning - Outlining Profitability and Sales Accounting Options](https://learning.sap.com/courses/profit-center-accounting-in-sap-4hana/outlining-profitability-and-sales-accounting-options), [SAP Learning - Evaluating Other Actual Postings in CO-PA](https://learning.sap.com/courses/profitability-analysis-in-sap-4hana/evaluating-other-actual-postings-in-co-pa).

## ⌨️ Najpodstatnejšie transakcie SAP CO

> [!IMPORTANT]
> Prehľad sa týka predovšetkým klasických SAP GUI transakcií v SAP ERP/ECC a SAP S/4HANA On-Premise alebo Private Edition. V Public Edition sa využívajú uvoľnené business roles, aplikácie a procesy podľa verzie. Existencia kódu v dokumentácii neznamená automaticky dostupnosť v konkrétnom systéme. V rámci školenia nevykonávajte alokácie, zúčtovania, hromadné behy, uvoľnenia kalkulácií ani konfiguračné zmeny v produkcii. Pracujte iba s testovacími dátami.

🟢 Zobrazenie | 🟠 Zmena, kalkulácia alebo periodický beh | 🔵 Vytvorenie alebo zápis

### 🏢 Nákladové strediská, plánovanie a konečné hodnoty

| Transakcia | Úloha |
|---|---|
| 🔵 `KS01` / 🟠 `KS02` / 🟢 `KS03` | Vytvorenie, zmena a zobrazenie nákladového strediska |
| 🟢 `KSB1` | Zobrazenie skutočných položiek nákladového strediska |
| 🟢 `KSB1N` | Alternatívne novšie položkové zobrazenie v dostupných vydaniach |
| 🟠 `KP06` | Klasické plánovanie nákladov a vstupov činností |
| 🟠 `KP26` | Plánovanie výkonov a cien výkonov v klasickom plánovaní |
| 🟠 `KSPI` | Výpočet plánovaných cien výkonov podľa príslušného procesu |
| 🟠 `KSII` | Výpočet skutočných cien výkonov podľa podmienok |
| 🔵 `KB11N` | Manuálne preúčtovanie primárnych nákladov v CO |
| 🔵 `KB21N` | Zadanie priamej alokácie výkonu |
| 🟢 `KB23N` | Zobrazenie alokácie výkonu |

Zdroje: [SAP Help - Cost Center, SAP ERP](https://help.sap.com/docs/BI_CONTENT_747/8283ab99b2f540c18afbe5cbb34501e3/9802865315b86359e10000000a174cb4.html), [SAP Help - Cost Centers Actual Line Item Report New](https://help.sap.com/docs/SAP_ERP/b42281c1645049a4b07c0ab25ec8b899/393d0af19a65491db36b6465494dd068.html), [SAP Help - Controlling and Project System](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/6d5c8dacefc54f6b879285c366aec1b1/a4e7cc53a8b77214e10000000a174cb4.html), [SAP Help - FI/CO periodic processing transaction list](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361878372.html?locale=ja-JP).

### 🔄 Cykly distribúcie a režijného rozvrhovania

| Transakcia | Úloha |
|---|---|
| 🔵 `KSV1` / 🟠 `KSV2` / 🟢 `KSV3` | Vytvorenie, zmena a zobrazenie cyklu distribúcie skutočných nákladov |
| 🟠 `KSV5` | Beh distribúcie skutočných nákladov v klasickom scenári |
| 🔵 `KSU1` / 🟠 `KSU2` / 🟢 `KSU3` | Vytvorenie, zmena a zobrazenie cyklu režijného rozvrhu skutočných nákladov |
| 🟠 `KSU5` | Beh režijného rozvrhu skutočných nákladov v klasickom scenári |

Pred behom musí byť jasný odosielateľ, prijímateľ, základ a účel alokácie. V školskom cvičení použite modelový výpočet alebo testovací beh, ak ho vaše prostredie poskytuje, a porovnajte kontrolné súčty pred a po. Neopakujte neoverený beh, pretože by mohli vzniknúť dodatočné hodnotové toky.

Zdroj: [SAP Help - Controlling and Project System](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/6d5c8dacefc54f6b879285c366aec1b1/a4e7cc53a8b77214e10000000a174cb4.html).

### 📋 Interné zákazky a zúčtovanie

| Transakcia | Úloha |
|---|---|
| 🔵 `KO01` / 🟠 `KO02` / 🟢 `KO03` | Vytvorenie, zmena a zobrazenie interných zákaziek podľa typu |
| 🟢 `KOB1` | Zobrazenie skutočných položiek zákazky |
| 🟠 `KO22` | Zadanie pôvodného rozpočtu internej zákazky v klasickom rozpočtovaní |
| 🟠 `KO88` | Individuálne zúčtovanie skutočných nákladov príslušnej zákazky |
| 🟠 `KO8G` | Kolektívne zúčtovanie interných zákaziek |

Otvorte príslušnú zákazku v režime zobrazenia a overte, či ide o správny typ, stav, kontrolingový okruh a zúčtovacie pravidlo. Rovnaký názov činnosti v rozhraní neznamená rovnakú konfiguráciu a rovnaké dôsledky.

Zdroje: [SAP Help - Transaction Codes in Cost Object Controlling](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/ebc64252eaa43507e10000000a441470.html), [SAP Help - CO Line Item Reports](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/a87b965528884868b4404902123c6004/4558d7531a4d424de10000000a174cb4.html), [SAP Help - FI/CO periodic processing](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361878372.html?locale=ja-JP).

### 🧮 Kalkulácia a výrobná zákazka

| Transakcia | Úloha |
|---|---|
| 🔵 `CK11N` | Vytvorenie kalkulácie materiálu s množstvovou štruktúrou |
| 🟢 `CK13N` | Zobrazenie kalkulácie materiálu |
| 🟠 `CK40N` | Hromadný kalkulačný beh, jeho príprava a spracovanie |
| 🟠 `CK24` | Označenie a uvoľnenie individuálnej štandardnej kalkulácie podľa verzie |
| 🟢 `CO03` | Zobrazenie výrobnej zákazky vrátane relevantných častí pre analýzu |
| 🟠 `KKAX` | Individuálny výpočet nedokončenej výroby (WIP) pre relevantnú výrobnú zákazku |
| 🟠 `KKS2` | Individuálny výpočet odchýlok pre relevantnú výrobnú zákazku |
| 🟠 `CO88` | Kolektívne zúčtovanie relevantných výrobných alebo procesných zákaziek podľa konfigurácie |

Zobrazenie kalkulácie nie je to isté ako jej uvoľnenie na štandardnú cenu. Uvoľnenie môže ovplyvniť ocenenie materiálu, účtovné hodnoty a ďalšie logisticko-finančné procesy. Pri vzdelávaní vykonajte len testovací model a prípadnú simuláciu v izolovanom prostredí.

Zdroje: [SAP Help - Costing and Selecting Preferred Production Versions](https://help.sap.com/docs/SAP_ERP/698b19fa88b846359bc611f11184c810/7968793f8eb940529882b4d19837bd19.html), [SAP Help - Displaying Material Cost Estimates](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/c896d7531a4d414de10000000a174cb4.html), [SAP Help - Marking and Releasing Standard Cost Estimates](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE_UPA/cd100ef6721d4f9f96df2960a0601f64/eec630a8b3b141ad9d77c146547e9f95.html), [SAP Help - Transaction Codes in Cost Object Controlling](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/ebc64252eaa43507e10000000a441470.html), [SAP Help - WIP Revaluation](https://help.sap.com/docs/SUPPORT_CONTENT/ficontrolling/3361880654.html), [SAP Help - Settlement in Product Cost by Order or Period](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/5c35d85275c8d142e10000000a4450e5.html).

### 🎯 Profitability Analysis a reporting

| Transakcia | Úloha |
|---|---|
| 🟢 `KE24` | Zobrazenie skutočných položiek CO-PA v klasickom scenári |
| 🟢 `KE25` | Zobrazenie plánovaných položiek CO-PA podľa príslušného modelu |
| 🟢 `KE30` | Spustenie klasického reportu ziskovosti |

Klasické CO-PA reportovanie nie je zárukou identického výstupu v Margin Analysis. Overte rozsah charakteristík a relevantné účty, knihu, menu, obdobie a podporované aplikácie.

Zdroj: [SAP Help - Archiving CO-PA Transaction Data](https://help.sap.com/docs/SAP_ERP_SPV/beef6a3baaa149d18944b7170c427838/ce0bd353c6244308e10000000a174cb4.html).

### 🖥️ SAP GUI a SAP Fiori

| Činnosť | Klasická transakcia / cesta | Príklad Fiori aplikácie alebo funkčnej oblasti |
|---|---|---|
| 🏢 Nákladové stredisko | `KS03` | Manage Cost Centers |
| 📊 Detail nákladov | `KSB1` | Reporty Cost Centers - Actuals / Plan-Actual podľa roly a edície |
| ⏱️ Priama alokácia výkonu | `KB21N` | Manage Direct Activity Allocation (F3697) v dokumentovaných vydaniach |
| 🔄 Rozvrh nákladov | `KSV5`, `KSU5` | Universal Allocation - správa a beh cyklov podľa rozsahu edície |
| 🧮 Kalkulácia materiálu | `CK13N` | Display Material Cost Estimates (CK13N) |
| 📋 Hromadná kalkulácia | `CK40N` | Manage Costing Runs - Estimated Costs (CK40N) v príslušných vydaniach |
| 🎯 Analýza marže | `KE24`, `KE30` | Profitability a Margin Analysis analytické aplikácie podľa role |

Tabuľka porovnáva účely. Nie každá moderná aplikácia je priamou náhradou transakcie. Kód F3697 je dokumentovaný v [SAP Help - Activity Allocation](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/b8ddce5226cbaa1ae10000000a44538d-2189.html), CK13N a CK40N v príslušných dokumentáciách kalkulácie. Overte svoj produkt a vydanie v [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/). Pre autentickú ukážku používateľského rozhrania použite verejné lekcie SAP, napríklad [Managing Master Data](https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-4hana/managing-master-data-2). Materiál nevkladá vygenerované alebo predstierané screenshoty.

## 🔎 Praktický rozdiel medzi ECC a SAP S/4HANA

| Oblasť | SAP ERP / ECC | SAP S/4HANA |
|---|---|---|
| 🗃️ Architektúra FI/CO | Samostatné klasické štruktúry FI a CO a mechanizmy integrácie | Relevantné skutočné položky v spoločnom Universal Journal (ACDOCA) |
| 🔢 Primárne a sekundárne náklady | Vlastné kmeňové objekty nákladových druhov CO | Účty hlavnej knihy s relevantnou kategorizáciou nákladov alebo sekundárnych nákladov |
| 📈 Plánovanie | Klasické plánovacie transakcie a reporty | Klasické možnosti podľa edície, dostupné finančné plánovanie a integračné scenáre, napríklad so SAP Analytics Cloud |
| 🔄 Alokácie | Klasické distribučné a assessment cykly | Klasické postupy podľa edície a nové možnosti Universal Allocation v príslušnom rozsahu |
| 🎯 Ziskovosť | Account-based alebo costing-based CO-PA podľa konfigurácie | Margin Analysis s účtovným modelom; podpora costing-based CO-PA závisí od nasadenia |
| 🧮 Výrobný controlling | Klasické výrobné ocenenie, uzávierka, voliteľné ML podľa predchádzajúceho riešenia | Material Ledger ako súčasť architektúry, podporované tradičné a vybrané event-based postupy podľa edície; Actual Costing samostatná voľba |
| 🖥️ Rozhranie | SAP GUI, podľa nasadenia ďalšie aplikácie | Fiori a podľa edície aj klasické SAP GUI |

**Dôležité pri migrácii:** Porovnať účtové a nákladové druhy, hierarchie, historické a otvorené CO objekty, aktuálne zúčtovacie pravidlá, dátové dimenzie reportov a kontrolné súčty. Historické reporty z ECC nemožno bez testovania preniesť do S/4HANA len preto, že ich názov alebo transakčný kód zostal podobný.

📚 [SAP Learning - Describing the Architecture of Management Accounting](https://learning.sap.com/courses/outlining-cost-management-and-profitability-analysis/describing-the-architecture-of-management-accounting_b5586eba-adf6-43dd-9555-c7542b93c1d9)

## 🔗 Integrácia SAP CO s ďalšími modulmi

| Modul | Typická udalosť | Čo preveruje CO konzultant |
|---|---|---|
| 💰 [SAP FI](../SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting.md) | Náklad dodávateľskej faktúry alebo odpis | Účet, nákladový druh, platný CO objekt, mena a profit centrum |
| 📦 [SAP MM](../SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) | Nákup, spotreba komponentov, ocenený materiálový pohyb | Relevantné primárne náklady, množstvo, ocenenie a objekt |
| 🏭 [SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) | Výdaj materiálu, potvrdenie operácie, prijatá výroba | Kalkulácia, výkony, skutočné náklady, WIP a odchýlky |
| 🛒 [SAP SD](../SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution.md) | Fakturácia, náklady predaného tovaru a predajné charakteristiky | Výnosy, náklad predaja a ziskovostné dimenzie |
| ✅ [SAP QM](../SAP_QM_Quality_Management/SAP_QM_Quality_Management.md) | Relevantná strata z kvality alebo oceňovaná materiálová udalosť | Správny objekt, dôvod, zdrojové nákladové doklady; samotná kontrola nemusí vytvoriť náklad |
| 🏗️ Project System (PS) | Sledovanie nákladov a výnosov projektu | WBS, priradenia, schválené zúčtovacie pravidlá |

```mermaid
flowchart TD
    MM["📦 MM: spotreba a nákup"] --> CO["📊 CO: priradenie nákladov"]
    FI["💰 FI: účtovné položky"] --> CO
    PP["🏭 PP: množstvá a výkony"] --> CO
    SD["🛒 SD: výnosy a predaj"] --> PA["🎯 Margin Analysis / CO-PA"]
    CO --> CCA["🏢 Strediská a interné zákazky"]
    CO --> PC["🧮 Kalkulácia a výrobné objekty"]
    CCA --> PA
    PC --> PA
    PA --> R["📈 Manažérske rozhodnutia"]
    classDef n fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef o fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class MM,FI,PP,SD,CO,CCA,PC,PA n;
    class R o;
```

Diagram je zjednodušený; tok do ziskovosti závisí od relevantnosti položky, účtov, odvodenia charakteristík, alokácie a schválených zúčtovacích pravidiel.

## 👨‍💻 Kto je a čo robí SAP CO konzultant

SAP CO konzultant navrhuje a udržiava manažérske modely nákladov, výkonov a ziskovosti v SAP. Spája controlling, účtovníctvo, výrobu, predaj a technickú konfiguráciu. Jeho cieľom nie je len vytvoriť report, ale vysvetliť, ako sa hodnoty do reportu dostali a či odrážajú ekonomický proces.

| Aktivita | Praktický výstup |
|---|---|
| 🔎 Zmapovanie potrieb controllorov | Návrh dimenzií, zodpovedností, zdrojov údajov a cieľov reportov |
| ⚙️ Nastavenie organizačnej štruktúry | Kontrolingový okruh, hierarchie stredísk, profit centrá a väzby na FI |
| 🧩 Návrh kmeňových dát | Nákladové druhy, typy výkonov, strediská, interné zákazky a štatistické ukazovatele |
| 🧮 Kalkulačné nastavenia | Varianty kalkulácie, ocenenie vstupov, režijné pravidlá a nákladové členenie |
| 🔄 Návrh alokácií | Dokumentované segmenty cyklov, odosielatelia, prijímatelia a rozvrhové kľúče |
| 📈 Analýza výsledkov | Plan/Actual, cieľové a skutočné náklady, dôvody odchýlok a marže |
| 🧪 Testovanie | Testy integrácie FI/MM/PP/SD, kontrolné súčty a reprodukovateľné príklady |
| 🧭 Podpora migrácie | Mapovanie CO údajov, overenie nového účtovného modelu a historickej porovnateľnosti |
| 🛠️ Riešenie incidentov | Identifikované príčiny dátových, konfiguračných, procesných alebo oprávnenostných chýb |

### 📋 Referenčný pracovný postup konzultanta

| Poradie | Aktivita | Kontrolný výstup |
|---:|---|---|
| 1 | Zadefinovať rozdiel alebo incident, jeho ekonomický dopad a obdobie. | Reprodukovateľné zadanie bez osobných a súkromných údajov. |
| 2 | Vyhľadať nákladové priradenia v kmeňových dátach (`KS03`, `KO03`). | Platný účet, stredisko, zákazka, správne obdobie. |
| 3 | Pozrieť skutočné položky (`KSB1`, `KOB1`) a referencie FI/MM/PP. | Dôkaz o vzniku hodnoty a priradení. |
| 4 | Pri výrobku zobraziť kalkuláciu (`CK13N`) a výrobnú zákazku (`CO03`). | Zistené vstupy, oceňovanie, množstvá a časy. |
| 5 | Navrhnúť najmenšiu zmenu alebo opravu v testovacom prostredí. | Jasný dopad na alokácie, účty a reporty. |
| 6 | Porovnať kontrolné súčty pred a po a testovať výnimku. | Nezdvojené hodnoty, vysvetliteľné výsledky. |
| 7 | Po schválení odovzdať riešenie v riadenom procese. | Dokumentácia, vlastník a výsledok akceptácie. |

### ⚠️ Najčastejšie chyby a diagnostika

| Príznak | Čo preveriť | Bezpečný ďalší krok |
|---|---|---|
| 🧩 Chýba CO objekt pri FI náklade | Typ účtu, požadované priradenie, kmeňové dáta, platnosť | Dohľadať zdroj a správny objekt. Nevytvoriť náhodné stredisko. |
| 🔒 Stredisko je neplatné alebo blokované | Platnosť ku dňu účtovania, stav, okruh, schválený zámer | Odsúhlasiť správne priradenie alebo kontrolovanú úpravu kmeňových dát. |
| 🔄 Alokácia nevytvorila očakávanú hodnotu | Odosielateľ, prijímatelia, segment cyklu, základ, obdobie a log | Opraviť vstup v testovacom prostredí a až po kontrole pokračovať. |
| 💸 Zákazka nezúčtovala všetky hodnoty | Stav, pravidlo, povolený prijímateľ, zúčtovací profil a výnimky | Porovnať doklady a log; nespúšťať ďalší beh bez zistenia stavu. |
| 🏭 Kalkulácia obsahuje nesprávne materiály | Dátumy kalkulácie, platný kusovník, alternatíva, výrobná verzia | Zobraziť a porovnať množstvovú štruktúru s [SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning.md). |
| 📈 Odchýlka je nezvyčajne veľká | Rozsah, plán vs. target, skutočné množstvo, ceny, časy, jednotky | Rozložiť rozdiel na vysvetliteľné príčiny, neprepisovať výsledok reportu. |
| 🎯 Chýba dimenzia marže | Relevantnosť položky, pravidlá odvodenia, zdrojové údaje | Overiť zdrojovú transakciu a zdokumentovať odchýlku. |
| 🧾 FI a CO report sa nezhodujú | Ledger, mena, obdobie, plán/skutočnosť, real/statistical, zahrnuté účty | Zosúladiť rozsah a vyhľadať zodpovedajúce položky; nepredpokladať automaticky chybu zápisu. |

## 🧪 Praktický SAP CO Lab

> [!NOTE]
> Výukové úlohy používajú **testovacie dáta**. Mnohé možno vyriešiť v Exceli alebo inom tabuľkovom procesore bez SAP. Ak využívate oprávnený SAP systém, vykonávajte simulácie a zmeny iba v určenom izolovanom klientovi podľa pokynov lektora. Neukladajte súkromné reálne finančné údaje, účtovné doklady ani podnikové screenshoty do verejného repozitára.

### 📊 Cvičenie 1 - Plán a skutočnosť nákladového strediska

**Cieľ:** Rozlíšiť odchýlku a príčinu odchýlky.

| Položka | Plán EUR | Skutočnosť EUR |
|---|---:|---:|
| Elektrina | 2 000 | 2 300 |
| Údržba | 1 500 | 1 200 |
| Externý servis | 1 000 | 1 450 |
| Materiál na prevádzku | 500 | 450 |

1. Vypočítajte celkový plán a celkovú skutočnosť.
2. Vypočítajte odchýlku v EUR ako skutočnosť mínus plán.
3. Vypočítajte relatívnu odchýlku v percentách voči kladnému plánu.
4. Určte najväčšiu nepriaznivú položkovú odchýlku a zistite, ktoré údaje potrebujete na vysvetlenie.
5. Pre prípad `KSB1` alebo Fiori reportu navrhnite filtre: kontrolingový okruh, stredisko, obdobie a relevantná mena.

**Kontrola:** Plán 5 000 EUR, skutočnosť 5 400 EUR, odchýlka **+400 EUR (+8 %)**. Najväčšia nepriaznivá odchýlka vznikla pri externom servise +450 EUR. Neznamená to automaticky neefektivitu; treba overiť vykonané práce, ich rozsah, cenu a neplánované udalosti.

### ⏱️ Cvičenie 2 - Cena výkonu a priama alokácia

**Cieľ:** Pochopiť alokáciu činností od odosielateľa k prijímateľom.

Testovacie servisné stredisko CC-SERVIS plánuje 16 000 EUR nákladov na 400 servisných hodín. V modelovom pláne všetky hodiny oceňujeme jednotnou priemernou sadzbou; neoddeľujeme fixnú a variabilnú zložku.

| Prijímajúci objekt | Spotreba výkonu |
|---|---:|
| CC-MONT | 30 h |
| CC-BAL | 10 h |

1. Vypočítajte testovaciu cenu výkonu.
2. Vypočítajte náklady priradené k obom prijímateľom.
3. Určte celkovú presunutú hodnotu.
4. Vysvetlite, prečo nesmiete v oboch reportoch sčítať pôvodný externý náklad aj celú alokáciu ako nezávislé nové náklady podniku.
5. Pripravte prípadný test priamej alokácie v oprávnenom školskom prostredí (`KB21N` alebo relevantná Fiori aplikácia) iba s lektorom.

**Kontrola:** 16 000 / 400 = **40 EUR/h**. CC-MONT: 1 200 EUR; CC-BAL: 400 EUR; spolu 1 600 EUR. Ide o vnútorné priradenie hodnoty, nie nový nákup od dodávateľa. Skutočný výpočet ceny výkonu môže obsahovať ďalšie fixné a variabilné komponenty a metodiku.

### 📏 Cvičenie 3 - Distribúcia režijných nákladov

**Cieľ:** Navrhnúť merateľný rozvrhový kľúč.

Stredisko správy budovy má relevantné náklady 6 000 EUR na vykurovanie. Tri prijímajúce útvary používajú 400, 350 a 250 m². V tomto zjednodušení je rozvrhovým kľúčom plocha a všetky hodnoty sa rozdelia.

| Prijímateľ | Plocha m² | Podiel | Náklady |
|---|---:|---:|---:|
| CC-SKLAD | 400 | ? | ? |
| CC-MONT | 350 | ? | ? |
| CC-ADMIN | 250 | ? | ? |
| **Spolu** | **1 000** | **100 %** | **6 000 EUR** |

1. Vypočítajte podiel a náklady každého prijímateľa.
2. Skontrolujte, že súčet podielov je 100 % a presunutá suma sa zhoduje so zdrojom.
3. Vysvetlite, čo sa stane, ak chýba výmera jedného útvaru.
4. Rozlíšte distribúciu primárneho nákladu (pôvodný druh účtu) a assessment (druh účtu určený pre rozvrh).
5. V testovacom systéme si v režime zobrazenia preštudujte cyklus `KSV3` alebo `KSU3`; nespúšťajte skutočný cyklus bez schválenia lektora.

**Kontrola:** 40 %, 35 %, 25 %; priradené 2 400 EUR, 2 100 EUR, 1 500 EUR. Kontrolný súčet **6 000 EUR**. Chýbajúci vstup môže skresliť všetky podiely, preto sa musí najprv preveriť úplnosť a schválenie kľúča.

### 📋 Cvičenie 4 - Interná zákazka a rozpočet kampane

**Cieľ:** Porovnať plán, skutočnosť a zúčtovanie internej aktivity.

Pre testovaciu internú zákazku IO-CAMP-01 je stanovený plán 8 000 EUR a schválený rozpočet 8 000 EUR. Doterajšie náklady:

| Aktivita | Skutočné náklady EUR |
|---|---:|
| Nákup inzercie | 3 500 |
| Grafické spracovanie | 1 250 |
| Produkčné služby | 1 700 |

1. Vypočítajte doterajšie skutočné náklady a aritmetický zostávajúci rozpočet bez ďalších záväzkov.
2. Porovnajte stav kampane so schváleným rozsahom.
3. Zistite, prečo nemožno považovať zvyšný rozpočet automaticky za definitívnu úsporu.
4. Predpokladajte, že schválené pravidlo zúčtuje 100 % relevantných skutočných nákladov na CC-MKT. Vypočítajte testovaciu zúčtovaciu hodnotu.
5. Zobrazte `KO03` a `KOB1`, skontrolujte stav a pravidlo; `KO88` použite iba v oprávnenom tréningu s konkrétnym sledovaním výsledku.

**Kontrola:** Doteraz 6 450 EUR, aritmetický rozdiel 1 550 EUR. Ak neexistujú iné zúčtovania a sú splnené podmienky, modelové zúčtovanie je 6 450 EUR. Pri štatistickej zákazke by bol tok hodnoty iný; samostatné zúčtovanie štatistických hodnôt nie je prípustné ako pri reálnom objekte.

### 🧮 Cvičenie 5 - Kalkulácia nákladov výrobku

**Cieľ:** Prepojiť PP kmeňové dáta, ceny a kalkuláciu CO.

| Zložka testovacieho výrobku | Množstvo | Cena za jednotku |
|---|---:|---:|
| Komponent A | 3 ks | 8 EUR/ks |
| Komponent B | 2 ks | 14 EUR/ks |
| Práca montáž | 0,4 h | 35 EUR/h |
| Strojový výkon | 0,2 h | 50 EUR/h |

Režijná kalkulácia v tomto modeli pridá 15 % z hodnoty priameho materiálu.

1. Vypočítajte priame materiálové náklady.
2. Vypočítajte náklady na prácu a stroj.
3. Vypočítajte modelovú režijnú prirážku.
4. Určte náklady na kus a náklady na 100 ks pri jednoduchom lineárnom predpoklade.
5. Pri dostupnom oprávnenom systéme zobrazte existujúcu testovaciu kalkuláciu `CK13N` a porovnajte štruktúru. `CK11N` použite iba s povolením v školskom prostredí.

**Kontrola:** Materiál 3 × 8 + 2 × 14 = 52 EUR; práca 14 EUR, stroj 10 EUR, réžia 7,80 EUR. Spolu **83,80 EUR na kus**, 8 380 EUR na 100 ks pri zadanom predpoklade. V skutočnej kalkulácii môžu veľkosť dávky, fixné náklady, variant ocenenia a platné kmeňové dáta výsledok zmeniť.

### 🏭 Cvičenie 6 - Analýza výrobnej odchýlky

**Cieľ:** Odlišovať pôvodný plán, cieľové náklady a skutočné náklady.

Testovacia spoločnosť plánuje vyrobiť 100 ks pri zjednodušenej jednotkovej kalkulácii 83,80 EUR. Skutočný výstup je 90 ks. Skutočné náklady testovacej zákazky sú 8 000 EUR. Na účely cvičenia predpokladáme čisto lineárne jednotkové cieľové náklady, nulovú relevantnú WIP a žiadne ďalšie úpravy.

1. Vypočítajte pôvodný plán nákladov.
2. Vypočítajte modelové cieľové náklady pre skutočný výstup.
3. Porovnajte skutočné a cieľové náklady.
4. Rozlíšte výsledok porovnania so zadaným objemovo upraveným cieľom a jednoduché porovnanie s pôvodným plánom.
5. Navrhnite dôkazy na vyšetrenie rozdielu: skutočná spotreba, ceny, potvrdené časy a stav výrobnej zákazky.

| Výstup | Výpočet | Výsledok |
|---|---|---:|
| Pôvodný plán | 100 × 83,80 | 8 380 EUR |
| Cieľové náklady | 90 × 83,80 | 7 542 EUR |
| Skutočné náklady | Zadané | 8 000 EUR |
| Odchýlka skutočnosť mínus cieľ | 8 000 - 7 542 | **458 EUR** |

**Kontrola:** Jednoduché porovnanie s pôvodným plánom by ukázalo -380 EUR, hoci pri nižšom výstupe sú náklady oproti testovaciemu cieľu o 458 EUR vyššie. Klasická SAP analýza využíva pravidlá cieľových nákladov, kategórie odchýlok a ďalšie nastavenia; uvedený výpočet nie je náhradou štandardného behu.

### 🎯 Cvičenie 7 - Segmentová marža

**Cieľ:** Správne pracovať s výnosmi, relevantnými nákladmi a váženým pomerom.

| Kanál | Výnosy EUR | Relevantné náklady EUR |
|---|---:|---:|
| Priamy predaj | 18 000 | 12 000 |
| Predaj partnerom | 12 000 | 10 200 |
| Online predaj | 20 000 | 15 500 |

1. Vypočítajte príspevok a maržu každého kanála.
2. Vypočítajte celkové výnosy, náklady, príspevok a celkovú maržu.
3. Porovnajte najvyššiu absolútnu hodnotu s najvyšším percentom marže.
4. Zistite, ktoré ďalšie náklady a charakteristiky by mohli meniť rozhodnutie.
5. Pre existujúci testovací report CO-PA alebo Margin Analysis navrhnite spoločné filtre a kontrolu detailných položiek.

| Kanál | Rozdiel EUR | Modelová marža |
|---|---:|---:|
| Priamy predaj | 6 000 | 33,33 % |
| Predaj partnerom | 1 800 | 15,00 % |
| Online predaj | 4 500 | 22,50 % |
| **Spolu** | **12 300** | **24,60 %** |

**Kontrola:** Celkové výnosy 50 000 EUR, relevantné náklady 37 700 EUR a modelová marža 24,60 %. Nevyberáme najlepší kanál iba na základe jedného ukazovateľa; overujeme zahrnuté náklady, kapacitu, trhové podmienky, riziko a plánovaný rozsah.

### 🛠️ Cvičenie 8 - Incident z pohľadu SAP CO konzultanta

**Cieľ:** Identifikovať príčinu údajového rozdielu bez zmien produkčných dát.

Controllor hlási, že náklady testovacej zákazky sú vyššie približne o 25 %. Našiel dve položky, ktoré vyzerajú rovnako: jednu materiálovú spotrebu a jeden sekundárny rozvrh z podporného strediska. Domnieva sa, že druhá položka je vždy duplicitou.

1. Zaznamenajte zdrojové doklady, okruh, zákazku, obdobie, menu a rozsah reportu.
2. U oboch položiek identifikujte zdroj ekonomickej hodnoty a použitý druh účtu.
3. Dohľadajte relevantné položky strediska a zákazky cez `KSB1`, `KOB1`, prípadne zdrojový FI/PP doklad.
4. Overte, či je sekundárna položka korektným interným tokom hodnoty, alebo neodôvodneným opakovaním.
5. V testovacom prostredí pripravte dokumentovaný prípad pre pôvodný a opravený stav; zahrňte kontrolný súčet a očakávané priradenie.
6. Predložte zistenie na akceptáciu vlastníkovi CO procesu.

**Kontrola:** Sekundárna položka sama o sebe nepreukazuje duplicitu. Treba vysvetliť reálny náklad, internú alokáciu, odosielateľa, prijímateľa a pravidlo. Nevymažte účtovný záznam ani nerozbehujte reverzáciu bez schváleného postupu.

## ✅ Kontrolný zoznam pred realizáciou

- [ ] Pracujem v oprávnenom testovacom prostredí a rozumiem edícii SAP.
- [ ] Rozlišujem FI, CO, nákladové a ziskové stredisko, internú zákazku a segment ziskovosti.
- [ ] Overil som platnosť kmeňových dát a relevantnú účtovú kategóriu.
- [ ] Rozlišujem plán, skutočnosť, cieľové náklady a rozpočet.
- [ ] Rozvrhový kľúč je doložený, úplný a ekonomicky vysvetliteľný.
- [ ] Kontrolujem odosielateľa, prijímateľa, relevantné obdobie, menu a kontrolný súčet alokácie.
- [ ] Rozlišujem kalkuláciu, označenie/uvoľnenie ceny a skutočné výrobné náklady.
- [ ] Pri výrobe kontrolujem množstvá, ceny, časy, WIP, odchýlky a konkrétny spôsob zúčtovania.
- [ ] Nekombinujem štatistické a reálne náklady bez vysvetlenia.
- [ ] Porovnávam reporty v rovnakom rozsahu, s rovnakými parametrami.
- [ ] Nikdy neobchádzam schvaľovanie alokácií, kalkulácií, oprávnení alebo uzávierkových behov.
- [ ] Dokumentujem výsledky a kontrolné dôkazy bez súkromných údajov.

## 🖥️ Autentické ukážky používateľského rozhrania SAP CO

### 🏢 Kmeňové dáta nákladového strediska

![SAP CO - kmeňové dáta nákladového strediska a kontrolné indikátory](https://learning.sap.com/service/media/topic/d9f9cd2b-641b-4cef-aebe-08726b521d1c/F26A1_2510_en-US_media/F26A1_2510_en-US_images/U1L2_CCCategories.png)

Rozhranie údržby nákladového strediska ukazuje všeobecné údaje a kontrolné indikátory. Pri návrhu alebo diagnostike skontrolujte platnosť strediska a to, či nastavenia dovoľujú požadovaný druh účtovania. Samotné vytvorenie strediska ešte nezaručuje použiteľnosť vo všetkých procesoch.

Zdroj: [SAP Learning - Maintaining the Cost Center Master Data](https://learning.sap.com/courses/configuring-cost-center-accounting/maintaining-the-cost-center-master-data_c492afe0-2e33-4d48-976c-0b7a6a0f91c7). © 2025 SAP SE or an SAP affiliate company. All rights reserved.

### 📊 Porovnanie plánu a skutočných nákladov

![SAP S/4HANA CO - multidimenzionálny report nákladov v Query Browser](https://learning.sap.com/service/media/topic/cf4e3426-5e8a-469d-ab82-48ad46aeaa57/S4F22_26_en-US_media/S4F22_26_en-US_images/S4F22_Unit_Reporting_13_End-User_Multidimensional%20Reporting_Overview.png)

Ukážka reportovania v SAP S/4HANA je vhodná na porovnanie skutočných a plánovaných hodnôt. Pre kontrolu odchýlok si najprv zosúlaďte výber organizačného rozsahu, obdobia, meny a hierarchie stredísk; až následne vyvodzujte závery o hospodárnosti.

Zdroj: [SAP Learning - Entering Primary Postings, Cost Center and Internal Order Accounting in SAP S/4HANA](https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-s-4hana/entering-primary-postings). © 2026 SAP SE or an SAP affiliate company. All rights reserved.

Snímky sú neupravené ukážky označených funkcií z verejných vzdelávacích zdrojov SAP, nie záznamy zákazníckeho systému. Názvy, rozloženie a dostupnosť polí sa môžu líšiť podľa edície, verzie, roly a konfigurácie. Slúžia výlučne na vzdelávacie vysvetlenie; tento nezávislý materiál neznamená partnerstvo ani schválenie zo strany SAP. SAP a SAP S/4HANA sú ochranné známky alebo registrované ochranné známky SAP SE alebo jeho pridružených spoločností. [Pravidlá použitia snímok SAP](https://www.sap.com/about/legal/copyright.html).

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Outlining Management Accounting in SAP S/4HANA](https://learning.sap.com/courses/outlining-cost-management-and-profitability-analysis/outlining-management-accounting-in-sap-s-4hana_b8c91e0e-e286-4c8d-a0c5-c3febb1abc6d)
2. [SAP Learning - Cost Center and Internal Order Accounting in SAP S/4HANA](https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-s-4hana)
3. [SAP Learning - Describing the Organizational Units for Cost Center Accounting](https://learning.sap.com/courses/configuring-cost-center-accounting/describing-the-organizational-units-on-which-cost-center-accounting-is-based_c2f992a3-b04f-4bf0-ad28-55c5fa7fdc3b)
4. [SAP Learning - Describing the Architecture of Management Accounting](https://learning.sap.com/courses/outlining-cost-management-and-profitability-analysis/describing-the-architecture-of-management-accounting_b5586eba-adf6-43dd-9555-c7542b93c1d9)
5. [SAP Learning - Profit Center Accounting and Profitability Analysis Options](https://learning.sap.com/courses/profit-center-accounting-in-sap-4hana/outlining-profitability-and-sales-accounting-options)
6. [SAP Learning - Calculating Work in Process](https://learning.sap.com/courses/cost-object-controlling-in-sap-s-4hana/calculating-work-in-process-wip)
7. [SAP Learning - Performing Variance Calculation](https://learning.sap.com/courses/cost-object-controlling-in-sap-s-4hana/performing-variance-calculation)
8. [SAP Learning - Performing Settlement](https://learning.sap.com/courses/cost-object-controlling-in-sap-s-4hana/performing-settlement)
9. [SAP Learning - Material Ledger Valuation and Cost Object Controlling](https://learning.sap.com/courses/applying-business-processes-in-management-accounting-and-profitability-analysis/describing-cost-object-controlling-and-material-ledger-valuation_cbcb6547-6601-496f-9714-acb7e6ff58c7)
10. [SAP Help - Transaction Codes in Cost Object Controlling](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/ebc64252eaa43507e10000000a441470.html)
11. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

## 📖 Odporúčaná literatúra SAP CO

1. [Controlling with SAP S/4HANA: Business User Guide](https://www.sap-press.com/controlling-with-sap-s4hana-business-user-guide_6063/) - Janet Salmon, Stefan Walz; cost center accounting, interné zákazky, kalkulácie, alokácie a Margin Analysis.
2. [Product Cost Controlling with SAP S/4HANA](https://www.sap-press.com/product-cost-controlling-with-sap-s4hana_5832/) - kalkulácie výroby, WIP, odchýlky, zúčtovanie a Material Ledger.
3. [Controlling with SAP ERP: Business User Guide](https://www.sap-press.com/controlling-with-sap-erp-business-user-guide_4691/) - controlling v SAP ERP/ECC, klasická prevádzka a reportovanie.
4. [Cost Flows in SAP S/4HANA Finance: Allocations and Settlements](https://www.sap-press.com/cost-flows-in-sap-s4hana-finance-allocations-and-settlements_5499/) - vnútorné alokácie, zúčtovanie a ziskovosť.
5. [Configuring SAP S/4HANA Finance](https://www.sap-press.com/configuring-sap-s4hana-finance_5920/) - Stoil Jotev; integrované finančné a CO nastavenia, migrácia a testovanie.

Odkazy smerujú na oficiálne verejné zdroje SAP a stránky vydavateľstva SAP PRESS. Knihy slúžia na odporúčané štúdium, nie na distribúciu ich obsahu. SAP a SAP S/4HANA sú označenia spoločnosti SAP SE. Tento dokument je nezávislý výukový podklad.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
