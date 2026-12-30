# 💰 SAP FI - Financial Accounting

**SAP FI (Financial Accounting)** je funkčná oblasť systému SAP ERP (SAP ECC) a SAP S/4HANA určená na finančné účtovníctvo, spracovanie účtovných dokladov a prípravu finančných výkazov. Prepája hlavnú knihu, pohľadávky, záväzky, dlhodobý majetok a bankové operácie s nákupom, predajom, výrobou a controllingom.

Finančné účtovníctvo odpovedá predovšetkým na otázky, aký majetok a záväzky podnik vykazuje, aké výnosy a náklady vznikli, aké platby eviduje a ako sa tieto hodnoty premietnu do účtovnej závierky. **SAP FI nie je iba elektronický denník faktúr.** Podstatnou vlastnosťou je integrácia dokladov a možnosť dohľadať pôvod účtovného zápisu.

📚 [SAP Learning - Outlining Financial and Management Accounting](https://learning.sap.com/courses/executing-basic-erp-processes-with-sap-s-4hana/outlining-financial-and-management-accounting)

## 📌 Na čo sa používa SAP FI

- 📒 **General Ledger (FI-GL)** - spracovanie účtovných dokladov, zostatky účtov, účtovná súvaha a výsledovka
- 🧾 **Accounts Payable (FI-AP)** - evidencia dodávateľských faktúr, dobropisov, záväzkov a úhrad
- 🤝 **Accounts Receivable (FI-AR)** - evidencia odberateľských faktúr, pohľadávok, prijatých platieb a upomienok
- 🏗️ **Asset Accounting (FI-AA)** - evidencia obstarania, odpisovania, presunov a vyradenia dlhodobého majetku
- 🏦 **Bank Accounting (FI-BL)** - bankové účty, bankové výpisy, párovanie a účtovanie platieb; širšie cash management funkcie závisia od rozsahu riešenia
- 📅 **Finančná uzávierka** - periodické účtovanie, odsúhlasovanie, precenenie, odpisy, uzavretie obdobia a výkazy
- 📊 **Finančné reportovanie** - zobrazenie dokladov, zostatkov a analytických položiek pre účtovníkov, špecialistov controllingu a audítorov
- 🔗 **Integrácia FI s logistikou a controllingom** - automatické účtovné zápisy podľa obchodných udalostí a pravidiel určenia účtov

| Oblasť | Hlavná otázka | Typický výstup |
|---|---|---|
| 📒 FI-GL | Na ktorých účtoch vznikli hodnoty? | Účtovný denník, zostatok účtu, súvaha, výsledovka |
| 🧾 FI-AP | Komu a koľko má podnik zaplatiť? | Otvorené záväzky, saldokonto, splatnosť |
| 🤝 FI-AR | Kto a koľko dlhuje podniku? | Otvorené pohľadávky, platobná história, splatnosť |
| 🏗️ FI-AA | Aká je hodnota a história majetku? | Karta majetku, obstarávacia a zostatková hodnota, odpisy |
| 🏦 FI-BL | Ktoré peňažné pohyby sú evidované a odsúhlasené? | Bankový doklad, stav párovania výpisu |
| 📊 CO | Kde vznikajú náklady, výnosy a marže a prečo? | Plán/skutočnosť, nákladové objekty, kalkulácie |

FI a CO sú úzko integrované, ale ich účel sa líši. FI zdôrazňuje finančné účtovníctvo a reportovanie, CO manažérske účtovníctvo a rozhodovanie. Nie každý finančný zápis má zároveň reálny nákladový objekt CO (napríklad niektoré súvahové pohyby). Podrobnosti o CO nájdete v [SAP CO](../SAP_CO_Controlling/SAP_CO_Controlling.md).

## 🏢 Organizačná štruktúra SAP FI

| Jednotka alebo nastavenie | Význam | Testovací príklad |
|---|---|---|
| 🌐 **Client (Mandant)** | Logicky samostatný SAP klient s vlastnými aplikačnými a kmeňovými dátami | 100 |
| 🏢 **Company (Spoločnosť)** | Organizačná jednotka používaná podľa nastavenia napríklad pre skupinové reportovanie; nie je totožná s company code | GRP1 |
| 🧾 **Company Code (Účtovný okruh)** | Najmenšia organizačná jednotka externého účtovníctva s ucelenou sústavou účtov | 1000 |
| 📒 **Chart of Accounts (Účtová osnova)** | Zoznam účtov hlavnej knihy s pravidlami ich použitia | YCOA |
| 📚 **Ledger (Účtovná kniha)** | Účtovný pohľad na finančné hodnoty, napríklad pre odlišné účtovné princípy | 0L - vedúca kniha |
| 📆 **Fiscal Year Variant (Variant účtovného roka)** | Definuje účtovný rok a rozloženie účtovných období | K4 - príklad kalendárneho roka |
| 🔒 **Posting Period Variant (Variant účtovných období)** | Riadi, pre ktoré obdobia a typy účtov možno účtovať | Z100 |
| 💶 **Company Code Currency (Mena účtovného okruhu)** | Jedna z mien, v ktorej sa účtovne evidujú hodnoty | EUR |
| 🏷️ **Profit Center / Segment** | Manažérske a segmentové členenie reportov, nie samostatná náhrada účtovného okruhu | PC-TECH, SEG-SL |
| 🧮 **Controlling Area (Kontrolingový okruh)** | Jednotka manažérskeho účtovníctva pre priradené účtovné okruhy | A000 |

Spoločnosť, účtovný okruh, účtová osnova a kniha sa nevyberajú ľubovoľne pri každom doklade. Ich väzby zodpovedajú schválenej podnikovej konfigurácii. V kontrolingovom okruhu treba preveriť kompatibilitu účtovej osnovy, účtovného roka a ďalších nastavení.

```mermaid
flowchart TD
    C["🌐 Mandant 100"] --> CC["🏢 Účtovný okruh 1000"]
    CC --> GL["📒 Hlavná kniha"]
    CC -.-> COA["📋 Účtová osnova YCOA"]
    CC -.-> L["📚 Kniha 0L / ďalšie knihy"]
    CC -.-> FY["📅 Účtovný rok a obdobia"]
    CC -.-> CO["📊 Kontrolingový okruh A000"]
    GL --> R["📑 Finančné výkazy"]
    classDef struct fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef cfg fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef output fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class C,CC,GL struct;
    class COA,L,FY,CO cfg;
    class R output;
```

Zdroj: [SAP Learning - Managing Organizational Units in Financial Accounting](https://learning.sap.com/courses/customizing-core-settings-in-financial-accounting-in-sap-s4hana/managing-organizational-units-in-financial-accounting-fi).

## 🧩 Kmeňové dáta (Master Data)

| Kmeňový objekt | Účel | Čo preveriť |
|---|---|---|
| 📒 **G/L Account (Účet hlavnej knihy)** | Klasifikácia účtovných položiek a reportov | Účtová osnova, typ účtu, účtovný okruh, povolené meny, blokácie a stav polí |
| 🤝 **Business Partner (BP)** | Centrálna identita zákazníka alebo dodávateľa v S/4HANA | Rola BP, správne účtovné okruhy, skupina, číslo, kontrola duplicít |
| 🧾 **Customer / Supplier account (Odberateľský/dodávateľský účet)** | Saldokontné účtovanie na konkrétneho partnera | Odsúhlasovací účet, platobné podmienky, spôsob úhrady, blokácie |
| 🏗️ **Asset Master (Karta majetku)** | Identifikácia a pravidlá oceňovania a odpisovania majetku | Trieda majetku, odpisové oblasti, dátum kapitalizácie, nákladové stredisko, životnosť |
| 🏦 **House Bank / Bank Account (Vlastná banka a účet)** | Prepojenie podnikových bankových účtov a platieb | Spoločnosť, banka a identifikátor účtu; iba oprávnené a overené údaje |
| 🧮 **Cost Center / Profit Center** | Priradenie relevantných finančných položiek do manažérskeho členenia | Platnosť, kontrolingový okruh, správny objekt, odvodenie profit centra |

### 🧑‍💼 Obchodný partner v SAP S/4HANA

V ECC sa tradične udržiavali údaje zákazníkov a dodávateľov cez samostatné transakcie. V SAP S/4HANA predstavuje Business Partner povinný centrálny objekt. Customer/Vendor Integration (CVI) synchronizuje zodpovedajúce údaje potrebné pre finančné a logistické procesy.

| BP rola | Použitie |
|---|---|
| 👤 000000 - Business Partner (General) | Všeobecná identita a centrálne údaje |
| 🧾 FLVN00 - Supplier (Financial Accounting) | Údaje dodávateľa pre účtovný okruh |
| 📦 FLVN01 - Supplier | Údaje dodávateľa pre obstarávanie |
| 🤝 FLCU00 - Customer (Financial Accounting) | Údaje zákazníka pre účtovný okruh |
| 🛒 FLCU01 - Customer | Predajné údaje |

Jeden obchodný partner môže mať viac rolí. To však neznamená, že jeho zákaznícky a dodávateľský účet budú mať vždy zhodné identifikátory. Závisí to od priradenia skupín a rozsahov čísel. Účtovník ani konzultant nesmie meniť platobné či bankové údaje zákazníka alebo dodávateľa bez nezávislého overenia a schváleného postupu.

📚 [SAP Learning - Defining Business Partner Settings](https://learning.sap.com/courses/exploring-cross-functional-customizing-in-sap-s-4hana-cloud-private-edition/defining-business-partner-settings_ac8473d2-c4ef-4c41-850c-206e6fad8476)

## 📝 Účtovné doklady a princíp podvojného účtovníctva

Finančná obchodná udalosť sa zaznamenáva pomocou dokladu. Hlavička uchováva identifikáciu a všeobecné údaje, zatiaľ čo jednotlivé položky obsahujú účty, sumy a relevantné priradenia. Účtovný doklad sa bežne identifikuje kombináciou **účtovného okruhu, čísla dokladu a účtovného roka**. Číslo dokladu samostatne nemusí byť dostatočný identifikátor.

| Prvok dokladu | Význam |
|---|---|
| 📅 Document Date (Dátum dokladu) | Dátum zdrojového dokladu |
| 📆 Posting Date (Dátum zaúčtovania) | Dátum, z ktorého sa určuje príslušné účtovné obdobie |
| 🧾 Document Type (Druh dokladu) | Trieda dokladu, napríklad KR, DR alebo SA v bežných štandardných postupoch; konkrétne kódy závisia od konfigurácie |
| 🔢 Posting Key (Účtovací kľúč) | V klasickom SAP určuje okrem iného stranu účtovania a typ účtu |
| 💶 Document Currency (Mena dokladu) | Mena obchodnej udalosti |
| 🧾 Reference (Referencia) | Napríklad interné alebo dodávateľské číslo faktúry; slúži na dohľadávanie |
| 📌 Assignment (Priradenie) | Doplnková hodnota týkajúca sa položky a jej párovania |
| 🎯 CO Object | Priradenie nákladov alebo výnosov, ak sa vyžaduje |

**Má dať (MD, Debit)** a **Dal (D, Credit)** sú dve strany účtovnej položky, nie automaticky znamienka plus a mínus ekonomickej hodnoty. V rámci účtovného dokladu musia byť relevantné sumy vyvážené podľa pravidiel systému.

### 🧮 Testovací účtovný príklad

Firma dostane faktúru za servisné služby 1 200 EUR. Na izolované výukové vysvetlenie predpokladáme, že sumy sú bez účtovania dane, bez zrážok, zliav a kurzových rozdielov. Nejde o vzor pre konkrétny právny alebo daňový prípad.

| Položka | Účet | MD | D | Doplnkové priradenie |
|---|---|---:|---:|---|
| 1 | Náklady na servis | 1 200 EUR | 0 EUR | CC-SERVIS |
| 2 | Dodávateľské saldokonto | 0 EUR | 1 200 EUR | Supplier TEST-100 |
| **Spolu** | | **1 200 EUR** | **1 200 EUR** | |

Pri úhrade záväzku sa dodávateľský účet zníži a vznikne protistrana na bankovom alebo prechodnom účte. Úhrada už nemá opätovne vytvoriť pôvodný náklad 1 200 EUR. Účtovať treba cez konkrétneho partnera a systém odvodí jeho odsúhlasovací účet podľa kmeňových dát; nejde o ručný zápis na odsúhlasovací účet s cieľom obísť saldokonto.

📚 [SAP Learning - Explaining the Basic Concepts of Postings and Documents](https://learning.sap.com/courses/explaining-general-concepts-of-postings/explaining-the-basic-concepts-of-postings-and-documents_af02b1a9-7fdb-4f1a-88c9-f3121d7624f1)

## 🔄 Kľúčové podnikové procesy v SAP FI

### 📦 Procure-to-Pay (P2P) - od nákupu po úhradu

V typickom nákupnom procese sa objedná materiál, prevezme sa na sklad alebo sa potvrdí služba, spracuje sa faktúra dodávateľa a následne sa schváli platba. SAP FI je prepojený s MM. Samotná nákupná objednávka spravidla neznamená zaúčtovaný záväzok; obsahuje obchodné údaje a podľa konfigurácie môže ovplyvňovať záväzky rozpočtového alebo manažérskeho sledovania.

```mermaid
flowchart TD
    PO["📋 Objednávka MM"] --> GR["📦 Príjem tovaru / služby"]
    GR --> IR["🧾 Faktúra s referenciou na objednávku"]
    IR --> MATCH{"Súhlas množstva a ceny?"}
    MATCH -->|"Nie"| HOLD["⚠️ Výnimka / kontrola faktúry"]
    HOLD --> MATCH
    MATCH -->|"Áno"| AP["💰 Otvorený záväzok FI-AP"]
    AP --> PAY["🔒 Schválený platobný proces"]
    PAY --> CLEAR["✅ Zúčtovanie položky a kontrola výpisu"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef warning fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef done fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class PO,GR,IR,AP normal;
    class MATCH,HOLD,PAY warning;
    class CLEAR done;
```

Pri príjme oceňovaného skladového materiálu môže vzniknúť účtovný zápis na zásoby a vyrovnávací účet GR/IR (Goods Receipt / Invoice Receipt). Pri spracovaní faktúry vzniká záväzok k dodávateľovi a zúčtuje sa relevantná GR/IR položka. Presné účty, ceny, odchýlky, dane a podmienky sa odvodzujú z nastavení. Neplatí, že každá skladová udalosť vždy vytvára identický finančný zápis.

**Faktúra bez objednávky verzus faktúra s objednávkou:** pri prvej možno v schválenom postupe zaúčtovať náklad priamo v FI, pri druhej má byť dodržaná logistická väzba na objednávku, príjem a kontrolu faktúr. Neúčtujeme dodávateľskú faktúru priamo vo FI len preto, aby sme obišli blokáciu alebo nezrovnalosť v MM.

### 🛒 Order-to-Cash (O2C) - od predaja po inkaso

| Krok | Oblasť | Možný finančný dôsledok |
|---|---|---|
| 🛒 Zákaznícka objednávka | SD | Vytvorenie obchodného záväzku dodať; sama obyčajne nie je FI výnosovým dokladom |
| 🚚 Dodávka a výdaj tovaru | SD/MM | Zníženie zásob a zaúčtovanie nákladov predaného tovaru, ak nastavenia určujú |
| 🧾 Fakturácia | SD/FI | Pohľadávka zákazníka a relevantný výnos, prípadne ďalšie položky |
| 🏦 Prijatá platba | FI-AR/FI-BL | Zníženie alebo vyrovnanie otvorenej pohľadávky podľa párovania |
| 📊 Analýza výsledku | FI/CO | Výnosy, náklady a manažérske charakteristiky pre analýzu marže |

Správne spracovanie faktúry ešte nepreukazuje prijatie peňazí. Pri bankovom výpise porovnávame sumu, menu, referenciu a skutočný doklad. Ak platba nezodpovedá presne faktúre, treba výnimku identifikovať a uplatniť schválené pravidlá pre čiastočné platby, zostatkové položky alebo iné oprávnené postupy.

### 📒 Record-to-Report (R2R) - od dokladu k výkazom

Hlavná kniha integruje finančnú hodnotu obchodných udalostí. Záznamy môžu vzniknúť manuálnym účtovaním, automaticky z MM a SD, z majetku, bankových výpisov alebo ďalších schválených procesov.

```mermaid
flowchart TD
    AP["🧾 FI-AP"] --> J["📒 Účtovné položky"]
    AR["🤝 FI-AR"] --> J
    AA["🏗️ FI-AA"] --> J
    B["🏦 Bankové pohyby"] --> J
    MM["📦 MM / SD / PP"] --> J
    J --> RECON["🔍 Odsúhlasenie a uzávierka"]
    RECON --> BAL["📑 Súvaha a výsledovka"]
    RECON --> DETAIL["📊 Analytické položky"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef check fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef output fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class AP,AR,AA,B,MM,J normal;
    class RECON check;
    class BAL,DETAIL output;
```

### 🏗️ Asset Accounting - životný cyklus majetku

Majetková karta obsahuje napríklad triedu majetku, opis, odpisové oblasti či priradenie k stredisku. Po schválenom obstaraní sa kapitalizovaná hodnota eviduje v majetkovom účtovníctve. Odpisové pravidlá závisia od relevantného účtovného ocenenia, konkrétnej oblasti odpisovania a podnikovej politiky; SAP ich nevytvára na základe všeobecného názvu majetku.

| Fáza | Typická kontrola |
|---|---|
| 🧩 Vytvorenie karty | Identifikácia, trieda, správny účtovný okruh |
| 📦 Obstaranie | Zdrojový doklad, dátum hodnoty, správna suma a priradenia |
| 📉 Odpisovanie | Odpisové oblasti, kľúče, kontrola plánovaných a zaúčtovaných hodnôt |
| 🔄 Presun | Overenie platnosti, cieľového strediska a dopadu na reporty |
| 🔚 Vyradenie | Schválený dôvod, dátum, hodnota a zdrojové doklady |

📚 [SAP Help - Basics of Asset Accounting](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880695.html)

### 📅 Finančná uzávierka

Uzávierka nie je jedna transakcia. Je to súbor koordinovaných aktivít podľa odsúhlaseného harmonogramu.

1. Overenie úplnosti účtovných dokladov a spracovanie výnimiek.
2. Odsúhlasenie saldokonta pohľadávok a záväzkov s hlavnou knihou.
3. Kontrola bankových výpisov, nepotvrdených úhrad a prechodných účtov.
4. Kontrola GR/IR a otvorených logistických dokladov.
5. Periodické účtovanie a odpisy podľa schváleného procesu.
6. Kontrola prepočtov mien, časového rozlíšenia a ďalších relevantných ocenení.
7. Koordinácia s CO a výrobným účtovaním, odsúhlasenie výsledkov.
8. Príprava výkazov a kontrolovateľnej dokumentácie; uzavretie obdobia vykonáva oprávnená rola.

📚 [SAP Learning - Understanding the General Ledger in the Context of Integrated Business Processes](https://learning.sap.com/courses/applying-business-processes-in-accounting-and-financial-close/understanding-the-general-ledger-in-the-context-of-integrated-business-processes_c9463129-6cb7-4a7b-b592-81841ed1cc97)

## ⌨️ Najpodstatnejšie transakcie SAP FI

> [!IMPORTANT]
> Prehľad sa týka predovšetkým klasických SAP GUI transakcií SAP ERP a SAP S/4HANA On-Premise alebo Private Edition. V Public Edition sa používa najmä dostupný rozsah Fiori aplikácií a business roles. Dostupnosť každej transakcie a názov aplikácie treba preveriť podľa konkrétnej edície a verzie. Zápisy, platby, zúčtovanie, reverzácie, uzávierkové behy ani zmeny konfigurácie nevykonávajte v produkcii pri výuke. V testovacom prostredí používajte iba schválené testovacie dáta, bez skutočných účtov, bankových údajov, platieb alebo externých notifikácií.

🟢 Zobrazenie | 🟠 Zmena, spracovanie alebo testovací/periodický beh | 🔵 Vytvorenie alebo zaúčtovanie

### 📒 Hlavná kniha a doklady

| Transakcia | Úloha |
|---|---|
| 🟠 `FS00` | Centrálna údržba účtu hlavnej knihy; pri použití režimu zobrazenia bez zmeny |
| 🔵 `FB50` | Zadanie dokladu hlavnej knihy (Enter G/L Account Document) |
| 🟢 `FB03` | Zobrazenie účtovného dokladu |
| 🟠 `FB08` | Reverzácia účtovného dokladu, ak ju povoľuje stav položiek a proces |
| 🟠 `FBRA` | Zrušenie zúčtovania; podľa procesu môže nasledovať reverzácia |
| 🟢 `FBL3N` | Klasický prehľad položiek účtov hlavnej knihy |
| 🟢 `FAGLL03` | Zobrazenie položiek hlavnej knihy v príslušnom New G/L scenári |
| 🟢 `FS10N` | Klasické zobrazenie zostatku účtu hlavnej knihy |
| 🟠 `F-03` | Zúčtovanie otvorených položiek účtu hlavnej knihy |

Zdroj: [SAP Help - Enter G/L Account Document](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/651d8af3ea974ad1a4d74449122c620e/6860d7531a4d424de10000000a174cb4.html), [SAP Help - Line item display issues](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880329.html), [SAP Help - FB08 and FBRA differences](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880465.html).

### 🧾 Dodávatelia, odberatelia a platby

| Transakcia | Úloha |
|---|---|
| 🟠 `BP` | Práca s centrálnym obchodným partnerom v S/4HANA, iba v schválených rolách |
| 🔵 `FB60` | Dodávateľská faktúra v FI bez nákupnej objednávky v zodpovedajúcom procese |
| 🔵 `MIRO` | Logistické overovanie a zadanie dodávateľskej faktúry v MM |
| 🔵 `FB65` | Dodávateľský dobropis v FI |
| 🟢 `FBL1N` | Zobrazenie položiek dodávateľa |
| 🟠 `F-44` | Zúčtovanie otvorených položiek dodávateľa |
| 🔵 `F-53` | Zaúčtovanie odchádzajúcej platby, len v oprávnenom procese |
| 🔵 `FB70` | Odberateľská faktúra v FI v zodpovedajúcom procese |
| 🔵 `FB75` | Odberateľský dobropis v FI |
| 🟢 `FBL5N` | Zobrazenie položiek odberateľa |
| 🟠 `F-32` | Zúčtovanie otvorených položiek zákazníka |
| 🔵 `F-28` | Zaúčtovanie prijatej platby |
| 🟠 `F110` | Automatický platobný program; príprava návrhu a platobného behu podľa konfigurácie |

Pri platobnom programe nie je to isté skontrolovať návrh a vykonať platobný beh. V tréningu porovnávame iba testovací návrh v izolovanom systéme. V reálnom prostredí môže nasledujúci krok viesť k účtovaniu a tvorbe platobných súborov; vyžaduje schválenie nezávislých oprávnených osôb.

Kódy: [SAP Help - Roles for Transactions Utilized by Financial Shared Services](https://help.sap.com/docs/SAP_ERP/b1f00e6e67d64c4d9218c3247f57de23/f236d7531a4d444de10000000a174cb4.html), [SAP Help - FI Clearing Transactions](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/26c2d5e366bc44c1a98f2a9212a0c49d/ba2746582d6e0a02e10000000a44147b.html), [SAP Help - FI/CO periodic processing transaction list](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361878372.html?locale=ja-JP).

### 🏗️ Majetok, obdobia a periodické spracovanie

| Transakcia | Úloha |
|---|---|
| 🔵 `AS01` / 🟠 `AS02` / 🟢 `AS03` | Vytvorenie, zmena a zobrazenie karty majetku |
| 🟢 `AW01N` | Asset Explorer - hodnoty a história majetku |
| 🟠 `AFAB` | Periodický beh odpisov podľa vydania a nastavenia |
| 🟠 `OB52` | Klasické riadenie otvorených účtovných období; konfigurácia iba po schválení |
| 🟠 `FAGL_FC_VAL` | Ocenenie v cudzej mene pri príslušných scenároch |
| 🟠 `F.13` | Automatické zúčtovanie položiek pri stanovených kritériách |
| 🟠 `FF_5` | Import elektronického bankového výpisu podľa formátu a schváleného procesu |

📚 [SAP Help - Asset Accounting Transaction Codes](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880826.html), [SAP Help - Posting periods configuration and testing](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361878638.html), [SAP Help - FAGL_FC_VAL](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361878651.html).

### 🖥️ SAP GUI a SAP Fiori

| Činnosť | Klasická transakcia | Príklad názvu aplikácie v S/4HANA |
|---|---|---|
| 📒 Účtovný doklad | `FB50`, `FB03` | Post General Journal Entries, Manage Journal Entries |
| 🤝 Kmeňové dáta zákazníka a dodávateľa | `BP` v S/4HANA | Maintain Business Partner, Manage Supplier Master Data |
| 🧾 Záväzky | `FBL1N` | Manage Supplier Line Items |
| 🤝 Pohľadávky | `FBL5N` | Manage Customer Line Items |
| 📝 Platobný proces | `F110`, `F-28` | Aplikácie na správu automatických a prijatých platieb podľa edície |
| 🏗️ Majetok | `AS03`, `AW01N` | Aplikácie Fixed Assets podľa vydania a roly |
| 📊 Výkazy | `FAGLL03`, `FS10N` | Reporting hlavnej knihy, od účtu po položku |

Tabuľka porovnáva činnosti, nie záruku plnej funkčnej zhody. Aplikácie sa vyhľadávajú v [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/) podľa produktu, verzie, typu nasadenia a business role. Názvy položkových Fiori aplikácií sú potvrdené v [SAP Learning - Managing Customer Invoicing and Open Items](https://learning.sap.com/courses/applying-business-processes-in-payables-and-receivables-management/managing-customer-invoicing-and-open-items_f11b9f1e-87ea-4210-9438-8049bb25fc96) a [Managing Supplier Invoices and Line Items](https://learning.sap.com/courses/explaining-payables-invoice-processing/managing-supplier-invoices-and-line-items_e4b65dc3-036b-45c2-b73c-ff8d728442a4). K dispozícii sú aj oficiálne ukážky v lekciách SAP Learning, napríklad v [lekcii o účtovných dokladoch](https://learning.sap.com/courses/explaining-general-concepts-of-postings/explaining-the-basic-concepts-of-postings-and-documents_af02b1a9-7fdb-4f1a-88c9-f3121d7624f1). Materiál neobsahuje vytvorené napodobeniny používateľského rozhrania.

## 🔎 Praktický rozdiel medzi ECC a SAP S/4HANA

| Oblasť | SAP ERP / ECC | SAP S/4HANA |
|---|---|---|
| 🗃️ Architektúra FI a CO | Klasická alebo New G/L architektúra podľa konfigurácie; FI a CO ukladajú príslušné položky v rôznych štruktúrach | Universal Journal (ACDOCA) integruje relevantné účtovné a manažérske položky do spoločného modelu |
| 🧩 Zákazník a dodávateľ | Historické samostatné objekty a transakcie | Business Partner a Customer/Vendor Integration (CVI) |
| 📊 Nákladové druhy | V ECC môžu samostatné kmeňové objekty CO nadväzovať na účty FI, sekundárne druhy majú osobitný model | Primárne a sekundárne nákladové druhy sú súčasťou relevantnej klasifikácie účtov hlavnej knihy |
| 🏗️ Majetkové účtovníctvo | Klasické alebo New Asset Accounting podľa vydania a aktivácie | Nové Asset Accounting integrované do architektúry S/4HANA |
| 🖥️ Používateľské rozhranie | SAP GUI, podľa nasadenia doplnkové aplikácie | Fiori a v príslušných edíciách aj klasické SAP GUI |
| 🔍 Reporting | Klasické reporty, položkové a zostatkové zobrazenia | Analytické aplikácie, spoločné dimenzie a možnosti prechodu z agregácie na položky |

Universal Journal neznamená, že zmizli všetky ostatné tabuľky alebo všetky potreby odsúhlasovania. V S/4HANA existujú aj hlavičky dokladov, zdrojové logistické doklady, osobitné účtovné pohľady a ďalšie štruktúry. Pri migrácii treba preveriť konkrétne vydanie, simplification items, vlastné reporty a výsledky odsúhlasenia, nie prenášať predpoklady zo starého systému.

📚 [SAP Learning - Common Practices for Implementing SAP S/4HANA](https://learning.sap.com/courses/customizing-core-settings-in-financial-accounting-in-sap-s4hana/common-practices-for-implementing-sap-s-4hana)

## 🔗 Integrácia SAP FI s ďalšími modulmi

| Modul | Udalosť | Čo preveruje FI konzultant |
|---|---|---|
| 📦 [SAP MM](../SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) | Príjem materiálu a dodávateľská faktúra | Odsúhlasenie GR/IR, správne účty zásob a záväzkov, väzba na objednávku |
| 🛒 [SAP SD](../SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution.md) | Výdaj a fakturácia zákazníkovi | Účet výnosu, pohľadávka, náklady predaného tovaru, účtovný stav faktúry |
| 🏭 [SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) | Výdaj komponentov, príjem výroby, zúčtovanie výrobnej zákazky | Ocenenie a účtovné zápisy, väzba na CO, relevantné rozdiely |
| 📊 [SAP CO](../SAP_CO_Controlling/SAP_CO_Controlling.md) | Nákladové priradenia, alokácie a zúčtovanie | Priradené objekty, relevantné účty, ledger a obdobie, nezdvojené hodnoty |
| ✅ [SAP QM](../SAP_QM_Quality_Management/SAP_QM_Quality_Management.md) | Kontrola kvality a prípadné úpravy zásob | Ak nastal oceňovaný pohyb, jeho účet, zdrojový doklad a dôvod; samotná kontrola nemusí byť FI zápisom |
| 🏗️ Project System (PS) | Projektové náklady a zúčtovanie investície | Zbieranie a schválený tok nákladov, prípadné obstaranie majetku |

## 👩‍💻 Kto je a čo robí SAP FI konzultant

SAP FI konzultant prepája potreby finančného oddelenia s možnosťami SAP. Pozná účtovné procesy, organizačnú štruktúru, doklady, účty, priradenia a dátové väzby. Nejde o osobu, ktorá samostatne určuje právne, daňové alebo audítorské stanoviská; podnikové požiadavky overuje s oprávnenými vlastníkmi procesov.

| Aktivita | Praktický výstup |
|---|---|
| 🔎 Analýza požiadaviek | Popísaný P2P, O2C a R2R proces, výnimky, role a kontrolné body |
| ⚙️ Návrh konfigurácie | Účtovné okruhy, účtové osnovy, druhy dokladov, obdobia a pravidlá účtovania, schválené v návrhu |
| 🔗 Integračné testy | Dohľadateľný priebeh MM/SD dokladov až do FI |
| 🧩 Migrácia | Mapovanie a kontrolné súčty účtov, otvorených položiek, BP, aktív a historických údajov v dohodnutom rozsahu |
| 🧪 Testovanie | Pozitívne aj negatívne scenáre, očakávané finančné výsledky a kontrola dátovej integrity |
| 🔐 Oprávnenia | Oddelenie rolí používateľov, potvrdenie platobnej a uzávierkovej kontroly s bezpečnostným tímom |
| 📖 Dokumentácia | Procesný popis, testovacie dôkazy, používateľský návod a akceptácia |
| 🛠️ Podpora prevádzky | Analýza incidentu, rozlíšenie chyby dát, konfigurácie, oprávnenia alebo integrácie |

### 📋 Referenčný pracovný postup konzultanta pri incidente

| Poradie | Aktivita | Kontrolný výstup |
|---:|---|---|
| 1 | Zaznamenať presný proces, systém, klient, účtovný okruh, rok a hlásenie. | Reprodukovateľný incident bez citlivých údajov. |
| 2 | Zobraziť účtovný doklad (`FB03`) a zdrojový MM alebo SD doklad. | Väzba a časová postupnosť udalostí. |
| 3 | Skontrolovať účet a partnera v režime zobrazenia (`FS00`, `BP`). | Správna kmeňová identita, relevantné priradenia, platnosť a blokácie. |
| 4 | Zobraziť položky účtu alebo partnera (`FBL1N`, `FBL5N`, `FAGLL03`). | Kontrola otvorených položiek a nesúladu. |
| 5 | Navrhnúť najmenšiu riešiteľnú zmenu v testovacom systéme. | Dokumentovaný dopad na FI, CO, MM a SD. |
| 6 | Overiť pozitívne a negatívne scenáre. | Výsledky pred a po, súhlasiace kontrolné súčty. |
| 7 | Po schválení odovzdať riešenie podľa change managementu. | Vlastník procesu, funkčná akceptácia a dohľadateľná evidencia. |

### ⚠️ Najčastejšie chyby a diagnostika

| Príznak | Čo skontrolovať | Bezpečný ďalší krok |
|---|---|---|
| 🔒 Účtovné obdobie je zatvorené | Posting date, účtovný rok, variant období, oprávnenie | Neotvárať obdobie samostatne. Odovzdať vlastníkovi uzávierky. |
| ⚖️ Doklad nie je vyvážený | Strany MD/D, mena, čiastky, dane podľa scenára | Opraviť vstup v testovacom systéme; nevytvoriť vyrovnávací zápis bez ekonomického dôvodu. |
| 🧩 Chýba CO priradenie | Typ účtu, stredisko alebo iný vhodný CO objekt a platnosť | Overiť ekonomický účel, nevyberať náhodné stredisko. |
| 🧾 Faktúra je duplicitná alebo blokovaná | Referencia, partner, okruh, suma, nákupná objednávka a príjem | Preskúmať zdrojový dôvod, neobísť schválenie. |
| 🤝 Chýba otvorená položka | Dátum výberu, stav zúčtovania, účet, partner a mena | Zobraziť doklad, overiť už vykonané zúčtovanie a prípadné rozdiely. |
| 🏦 Platobný návrh položku nevybral | Splatnosť, blokácie, platobné metódy, kmeňové údaje | V izolovanom tréningu analyzovať dôvod vyradenia; nespúšťať reálny platobný proces. |
| 🏗️ Nesprávne odpisy | Odpisová oblasť, kľúč, dátum kapitalizácie, životnosť, zaúčtované hodnoty | Porovnať s odsúhlaseným oceňovaním a evidenciou majetku. |
| 🔗 Chýba FI doklad po logistickej udalosti | Stav zdrojového dokladu, relevantnosť pre ocenenie, automatické účty | Analyzovať spracovanie integrácie, nie duplicitne zaúčtovať doklad. |

## 🧪 Praktický SAP FI Lab

> [!NOTE]
> Všetky cvičenia využívajú **testovacie dáta**. Môžete ich vypracovať aj bez SAP systému v tabuľkovom procesore. Ak máte oprávnené školské prostredie, najprv vždy zvoľte čítanie alebo simuláciu, až potom postup podľa možností lektora. Neukladajte súkromné osobné, bankové ani podnikové údaje do verejného repozitára. Sumy sú zjednodušené, bez daní a ďalších osobitných úprav, ak nie je uvedené inak; nepredstavujú pravidlá slovenského účtovníctva alebo daňové odporúčanie.

### 📒 Cvičenie 1 - Vyvážený účtovný doklad

**Cieľ:** Rozlíšiť ekonomickú udalosť, účty, strany MD/D a CO priradenie.

**Testovacie vstupy:** Účtovný okruh 1000, mena EUR, servis zariadenia 840 EUR, kancelárske potreby 160 EUR, obidve položky dodávateľa T-SUP-01 a strediská CC-PROD a CC-ADMIN.

1. Zostavte doklad z troch položiek, pričom náklady rozlíšite podľa ich účelu.
2. Určte strany MD/D a súčet dokladu.
3. Identifikujte, ktoré položky potrebujú CO objekt.
4. Rozhodnite, ktorý zdrojový doklad použijete ako referenciu.
5. V testovacom prostredí, ak je povolené, porovnajte svoj model so simuláciou dodávateľskej faktúry.

**Očakávaný výstup:**

| Účet | MD | D | Objekty |
|---|---:|---:|---|
| Náklady na servis | 840 | 0 | CC-PROD |
| Kancelárske potreby | 160 | 0 | CC-ADMIN |
| Dodávateľské saldokonto | 0 | 1 000 | T-SUP-01 |
| **Spolu EUR** | **1 000** | **1 000** | |

**Kontrola:** Doklad je vyvážený. Dodávateľský účet predstavuje záväzok 1 000 EUR. Pre nákladové účty sa použije schválené CO priradenie. Nevytvorili ste samostatný náklad 1 000 EUR navyše.

### 🧾 Cvičenie 2 - Záväzky a splatnosť

**Cieľ:** Rozlíšiť stav faktúry, splatnosť a schválenú platbu.

V tabuľke je stav k testovaciemu dátumu 15. marca modelového roka:

| Faktúra | Suma EUR | Splatnosť | Stav |
|---|---:|---|---|
| T-FA-001 | 1 000 | 10. marca | Otvorená |
| T-FA-002 | 600 | 20. marca | Otvorená |
| T-FA-003 | 250 | 5. marca | Uhradená |
| T-FA-004 | 900 | 14. marca | Otvorená, blokovaná na preverenie |

1. Vypočítajte všetky otvorené záväzky a otvorené záväzky po splatnosti.
2. Identifikujte faktúru po splatnosti, ktorú nemožno automaticky zaradiť do schváleného návrhu platby.
3. Vysvetlite rozdiel medzi prehľadom otvorených položiek a platobným návrhom.
4. V školskom systéme vyhľadajte relevantný prehľad `FBL1N` alebo príslušnú Fiori aplikáciu v režime zobrazenia.
5. Pripravte zoznam kontrolných údajov pre účtovníka, bez odoslania skutočnej platby.

**Kontrola:** Otvorené záväzky: 1 000 + 600 + 900 = **2 500 EUR**. Po splatnosti: 1 000 + 900 = **1 900 EUR**. Blokovaná položka 900 EUR vyžaduje objasnenie a schválenie. Uhradená faktúra 250 EUR nie je otvoreným záväzkom.

### 🤝 Cvičenie 3 - Pohľadávky a čiastočná platba

**Cieľ:** Analyzovať párovanie bez nesprávneho vykazovania výnosov.

Odberateľ T-CUST-02 má dve otvorené faktúry: T-AR-011 za 800 EUR a T-AR-012 za 450 EUR. Bankový výpis obsahuje potvrdenú testovaciu platbu 800 EUR s referenciou T-AR-011 a ďalšiu platbu 200 EUR s referenciou T-AR-012.

1. Určte, ktorá faktúra môže byť plne zúčtovaná.
2. Vypočítajte čistú zostávajúcu hodnotu pohľadávok.
3. Vysvetlite, prečo bez znalosti konfigurácie neviete povedať, koľko samostatných otvorených položiek zobrazuje systém po čiastočnej platbe.
4. Zaznamenajte kontrolu referencie, partnera a meny.
5. Zobrazte `FBL5N` alebo príslušnú Fiori aplikáciu a porovnajte stav otvorených a zúčtovaných položiek.

**Kontrola:** T-AR-011 je podľa vstupu kandidát na plné zúčtovanie. Pri T-AR-012 zostáva čistá hodnota **250 EUR**. Čiastočná platba môže byť vedená ako samostatná nezúčtovaná kreditná položka alebo môže podľa postupu vzniknúť zostatková položka. Celkový výnos z pôvodnej fakturácie sa prijatou úhradou opätovne nezvyšuje.

### 📦 Cvičenie 4 - GR/IR a integrácia MM s FI

**Cieľ:** Pochopiť finančný tok materiálového nákupu.

Testovacia objednávka T-PO-001 obsahuje 100 ks materiálu po 12 EUR. Prijatých je 100 ks. Dodávateľ vystaví faktúru presne na 1 200 EUR. V modeli používame ocenený skladový materiál, bez dane a cenovej odchýlky, s rovnakou menou.

1. Vypočítajte hodnotu príjmu.
2. Zostavte zjednodušený finančný zápis pri príjme na sklad.
3. Zostavte finančný zápis pri faktúre dodávateľa.
4. Vypočítajte výsledný zostatok relevantnej GR/IR dvojice.
5. Popíšte postup, ak faktúra požaduje 110 ks, ale príjem obsahuje iba 100 ks.

| Udalosť | MD | D | Suma EUR |
|---|---|---|---:|
| Oceňovaný príjem | Zásoby | GR/IR | 1 200 |
| Faktúra | GR/IR | Dodávateľské saldokonto | 1 200 |

**Kontrola:** Za uvedených predpokladov je súčet dvojice GR/IR nulový. Eviduje sa záväzok 1 200 EUR. Pri rozdielnom množstve treba porovnať nákupný doklad, príjem, faktúru a pravidlá tolerancií; nevytvárať duplicitný doklad vo FI na obídenie výnimky.

### 🏗️ Cvičenie 5 - Testovací odpis majetku

**Cieľ:** Porovnať zjednodušený výpočet a hodnoty majetku.

Obstarávacia hodnota testovacieho zariadenia je 12 000 EUR. Pre výpočtové cvičenie predpokladajte 60 rovnakých mesačných odpisov, nulovú zostatkovú hodnotu a plných 12 odpisových období v sledovanom roku. V tomto zjednodušení nie sú ďalšie pohyby majetku.

1. Vypočítajte mesačný a ročný odpis.
2. Vypočítajte hodnotu po 12 odpisových obdobiach.
3. Vysvetlite, prečo skutočné SAP hodnoty závisia od dátumu kapitalizácie, kľúča, period control a odpisových oblastí.
4. Vyhľadajte kartu testovacieho majetku pomocou `AS03` a hodnoty v `AW01N`.
5. Ak neexistuje školský systém, vytvorte tabuľku plánovaných hodnôt na 60 mesiacov.

**Kontrola:** 12 000 / 60 = **200 EUR mesačne**; po 12 obdobiach sú kumulované odpisy 2 400 EUR a zostatková hodnota **9 600 EUR**. Výpočtové predpoklady nie sú návrhom daňovej alebo účtovnej politiky.

### 🔎 Cvičenie 6 - Odsúhlasenie finančných údajov

**Cieľ:** Nájsť rozdiel bez nezdôvodnených opravných zápisov.

| Kontrolný údaj | Hodnota EUR |
|---|---:|
| Otvorené záväzky podľa saldokonta k danému dátumu | 15 250 |
| Zostatok príslušného odsúhlasovacieho účtu | 15 500 |
| Rozdiel | ? |

1. Vypočítajte absolútny rozdiel.
2. Porovnajte dátum, účtovný okruh, menu, účtovný pohľad a účty zahrnuté do dvoch reportov.
3. Preverte, či reporty zahŕňajú rovnaký rozsah položiek, zvláštne G/L transakcie a ďalšie príslušné nastavenia.
4. V oprávnenom systéme dohľadajte jednotlivé položky v režime zobrazenia.
5. Navrhnite dokumentovaný incident pre finančný tím.

**Kontrola:** Rozdiel **250 EUR**. Neznamená automaticky, že chýba faktúra 250 EUR; príčinou môžu byť rozdielne reportovacie parametre, rozsah alebo proces. Oprava vyžaduje dohľadateľný zdroj a schválenie.

### 🛠️ Cvičenie 7 - Incident zatvoreného obdobia

**Cieľ:** Simulovať úlohu SAP FI konzultanta.

Používateľ zadáva faktúru s dátumom dokladu v predchádzajúcom mesiaci. Dátum účtovania spadá do už uzavretého obdobia. Systém zápis odmietne. Používateľ navrhuje okamžite otvoriť obdobie všetkým účtom.

1. Zdokumentujte konkrétny účtovný okruh, rok, dátum účtovania a text hlásenia.
2. Zistite, či ide o prípad, ktorý má riešiť vlastník finančnej uzávierky.
3. Navrhnite reprodukciu v testovacom systéme bez zásahu do produkčných období.
4. Vysvetlite riziko plošného otvorenia obdobia.
5. Pripravte akceptačný postup: schválený dátum, správny účet, partner, zobrazenie výsledného dokladu a potvrdenie vlastníka procesu.

**Kontrola:** Neotvárať obdobie automaticky a nemeniť dátum účtovania len preto, aby chyba zmizla. Konkrétny postup určí oprávnený finančný tím podľa podnikového účtovného procesu.

## ✅ Kontrolný zoznam pred realizáciou

- [ ] Pracujem v oprávnenom testovacom systéme a poznám edíciu SAP.
- [ ] Overil som účtovný okruh, rok, obdobie, knihu a relevantnú menu.
- [ ] Rozlišujem zdrojový doklad, účtovný doklad, otvorenú položku a platbu.
- [ ] Rozumiem rozdielu medzi hlavnou knihou a saldokontom.
- [ ] Overil som kmeňové dáta účtu, partnera, majetku a relevantný CO objekt.
- [ ] Porovnal som MD a D; zdrojový doklad a ekonomická podstata sú konzistentné.
- [ ] Pri MM/SD transakcii som dohľadal súvisiace finančné doklady a správny tok hodnoty.
- [ ] Nevykonávam platobné behy ani nespúšťam reálne platby v rámci školenia.
- [ ] Neobchádzam blokácie, oprávnenia alebo uzávierkové kontroly.
- [ ] Dôkazy zaznamenávam bez súkromných údajov a zmeny nechávam schváliť.

## 🖥️ Autentické ukážky používateľského rozhrania SAP FI

### 📄 Hlavička a položky účtovného dokladu

![SAP FI - zobrazenie hlavičky a jednotlivých položiek účtovného dokladu](https://learning.sap.com/service/media/topic/d44950c7-692b-4757-99e2-c22cc0bdc92b/F1122_2608_en-US_media/F1122_2608_en-US_images/U1_L2_nHeader_LineItemScreen.png)

Na ukážke rozlišujeme údaje platné pre celý doklad od údajov konkrétnej účtovnej položky. Pri kontrole dokladu sa zamerajte na dátum účtovania, menu, typ dokladu a potom na účty a hodnoty jednotlivých položiek.

Zdroj: [SAP Learning - štruktúra dokladu a kontrolné prvky účtovania](https://learning.sap.com/courses/explaining-general-concepts-of-postings/describing-the-structure-of-a-document-and-identifying-some-of-the-most-relevant-control-elements-of-record-to-report-postings_b964f82c-3b41-47da-b4df-b6320c3c4a23). © 2026 SAP SE or an SAP affiliate company. All rights reserved.

### 🧾 Post General Journal Entries - výber typu dokladu

![SAP Fiori - Post General Journal Entries a výber Journal Entry Type](https://learning.sap.com/service/media/topic/d44950c7-692b-4757-99e2-c22cc0bdc92b/F1122_2608_en-US_media/F1122_2608_en-US_images/U1_L2_JournType.png)

Ukážka aplikácie SAP Fiori pre účtovanie dokladu ilustruje význam typu účtovného dokladu. Pred zápisom v testovacom prostredí overte, ktorý typ zodpovedá ekonomickej podstate transakcie a aké kontroly vyplývajú z nastavení konkrétneho účtovného okruhu.

Zdroj: [SAP Learning - typ dokladu a kontrolné prvky](https://learning.sap.com/courses/explaining-general-concepts-of-postings/describing-the-structure-of-a-document-and-identifying-some-of-the-most-relevant-control-elements-of-record-to-report-postings_b964f82c-3b41-47da-b4df-b6320c3c4a23). © 2026 SAP SE or an SAP affiliate company. All rights reserved.

Snímky sú neupravené ukážky označených funkcií z verejných vzdelávacích zdrojov SAP, nie záznamy zákazníckeho systému. Názvy, rozloženie a dostupnosť polí sa môžu líšiť podľa edície, verzie, roly a konfigurácie. Slúžia výlučne na vzdelávacie vysvetlenie; tento nezávislý materiál neznamená partnerstvo ani schválenie zo strany SAP. SAP a SAP S/4HANA sú ochranné známky alebo registrované ochranné známky SAP SE alebo jeho pridružených spoločností. [Pravidlá použitia snímok SAP](https://www.sap.com/about/legal/copyright.html).

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Outlining Financial and Management Accounting](https://learning.sap.com/courses/executing-basic-erp-processes-with-sap-s-4hana/outlining-financial-and-management-accounting)
2. [SAP Learning - Managing Organizational Units in Financial Accounting](https://learning.sap.com/courses/customizing-core-settings-in-financial-accounting-in-sap-s4hana/managing-organizational-units-in-financial-accounting-fi)
3. [SAP Learning - Explaining the Basic Concepts of Postings and Documents](https://learning.sap.com/courses/explaining-general-concepts-of-postings/explaining-the-basic-concepts-of-postings-and-documents_af02b1a9-7fdb-4f1a-88c9-f3121d7624f1)
4. [SAP Learning - Understanding the General Ledger in the Context of Integrated Business Processes](https://learning.sap.com/courses/applying-business-processes-in-accounting-and-financial-close/understanding-the-general-ledger-in-the-context-of-integrated-business-processes_c9463129-6cb7-4a7b-b592-81841ed1cc97)
5. [SAP Learning - Mapping Integration Flows Across AP and AR](https://learning.sap.com/courses/applying-business-processes-in-payables-and-receivables-management/mapping-integration-flows-across-ap-and-ar_fced4fdd-a658-4c90-9d13-d3b2fec9b0a8)
6. [SAP Learning - Defining Business Partner Settings](https://learning.sap.com/courses/exploring-cross-functional-customizing-in-sap-s-4hana-cloud-private-edition/defining-business-partner-settings_ac8473d2-c4ef-4c41-850c-206e6fad8476)
7. [SAP Help - Asset Accounting Transaction Codes](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880826.html)
8. [SAP Help - Roles for Transactions Utilized by Financial Shared Services](https://help.sap.com/docs/SAP_ERP/b1f00e6e67d64c4d9218c3247f57de23/f236d7531a4d444de10000000a174cb4.html)
9. [SAP Help - FI Period configuration](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361878638.html)
10. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

## 📖 Odporúčaná literatúra SAP FI

1. [Financial Accounting with SAP S/4HANA: Business User Guide](https://www.sap-press.com/financial-accounting-with-sap-s4hana-business-user-guide_5698/) - finančné procesy, Universal Journal, majetok, SAP GUI a Fiori.
2. [Configuring SAP S/4HANA Finance](https://www.sap-press.com/configuring-sap-s4hana-finance_5920/) - Stoil Jotev; architektúra, konfigurácia FI/CO, obchodní partneri, migrácia a testovanie.
3. [Configuring Financial Accounting in SAP ERP](https://www.sap-press.com/configuring-financial-accounting-in-sap-erp_4674/) - konfigurácia FI v generácii SAP ERP/ECC.
4. [Financial Accounting with SAP: Quick Reference Guide](https://www.sap-press.com/financial-accounting-with-sap_2201/) - referenčné klasické transakcie a praktická práca s FI.
5. [Cost Flows in SAP S/4HANA Finance: Allocations and Settlements](https://www.sap-press.com/cost-flows-in-sap-s4hana-finance-allocations-and-settlements_5499/) - prepojenie hodnôt FI a CO.

Odkazy smerujú na oficiálne verejné vzdelávacie zdroje SAP a stránky vydavateľstva SAP PRESS; nejde o distribúciu komerčných materiálov. SAP a SAP S/4HANA sú označenia spoločnosti SAP SE. Tento dokument je nezávislý výukový podklad, nie oficiálne účtovné, daňové alebo certifikačné stanovisko.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
