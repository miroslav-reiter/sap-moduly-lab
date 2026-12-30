# 🏭 SAP PP - Production Planning

**SAP PP (Production Planning)** je modul, respektíve funkčná oblasť systému SAP ERP (SAP ECC) a SAP S/4HANA, ktorá slúži na plánovanie a riadenie výroby. Spája dopyt po výrobkoch, dostupnosť materiálov, výrobné kapacity, kmeňové dáta a realizáciu výrobného plánu. V terminológii SAP S/4HANA sa používa aj širšie označenie **SAP S/4HANA Manufacturing**.

Podnik tak môže plánovať, čo, kedy, kde a v akom množstve vyrobí, preveriť potrebu komponentov, spracovať výrobnú zákazku a vyhodnotiť jej skutočný priebeh.

📚 [Oficiálny úvod do SAP S/4HANA Manufacturing](https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/what-is-sap-s-4hana-manufacturing_e287259e-1495-4384-a1cb-d77c107646d0)

## 📌 Na čo sa používa SAP PP

- 📈 **Plánovanie potreby výrobkov** podľa prognóz a objednávok zákazníkov
- 🧮 **Material Requirements Planning (MRP)** na výpočet materiálových potrieb v čase
- 📋 **Kmeňové dáta výroby** na definovanie materiálu, komponentov a výrobných operácií
- ⏱️ **Plánovanie kapacít a termínov** podľa možností zariadení a pracovísk
- 🏗️ **Výrobné zákazky** na autorizované vykonanie výroby
- 📦 **Výdaj komponentov a príjem hotových výrobkov** v integrácii s MM
- ✅ **Potvrdzovanie operácií**, odvedené množstvo, čas a nepodarky
- 📊 **Vyhodnocovanie výroby a nákladov** v prepojení s CO, FI, QM a ostatnými oblasťami

Plánovanie a realizácia sú dve rozdielne činnosti. Plánovaná zákazka je návrh zásobovania, zatiaľ čo výrobná zákazka v diskrétnej výrobe predstavuje konkrétny riadiaci dokument výroby. Samotné vytvorenie plánovanej zákazky neznamená, že materiál bol reálne vyrobený.

## ⚙️ Základné typy výroby

| Typ výroby | Charakteristika | Typický riadiaci objekt | Príklad |
|---|---|---|---|
| 🛠️ **Diskrétna výroba** (Discrete Manufacturing) | Výrobok pozostáva z jednotlivých dielov a operácií, často sa sledujú konkrétne zákazky | Production Order, BOM, Routing, Work Center | Bicykel, čerpadlo, strojová súčiastka |
| 🧪 **Procesná výroba** (Process Manufacturing, PP-PI) | Produkcia podľa receptúry, dávky a fáz. Môže obsahovať vedľajšie produkty a technologické parametre | Process Order, Master Recipe, Resource | Farby, potraviny, chemikálie |
| 🔄 **Opakovaná výroba** (Repetitive Manufacturing, REM) | Veľké série štandardných výrobkov na linke, dôraz na množstvo za obdobie a kontinuálny tok výroby | Planned Order, výrobná linka, výrobná verzia, Product Cost Collector podľa nastavenia | Skrutky, štandardné automobilové diely |

Typ výroby sa nevyberá podľa názvu odboru, ale podľa reálneho výrobného postupu, potreby sledovateľnosti, kalkulácie, kapacít a spôsobu riadenia výrobných zákaziek.

**Stratégie plánovania dopytu**

| Stratégia | Princíp |
|---|---|
| 📦 Make-to-Stock (MTS) | Výroba na sklad na základe očakávaného dopytu, napríklad prognózy |
| 🧾 Make-to-Order (MTO) | Výroba na konkrétnu zákaznícku objednávku; skladové a plánovacie segmenty závisia od nastavenej stratégie |
| 🧩 Assemble-to-Order (ATO) | Príprava komponentov vopred a dokončenie konfigurácie alebo montáže podľa objednávky |

Zdroj: [SAP Learning - Overview of the Three Production Types](https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/overview-of-the-three-production-types_e8f8195a-a09b-484f-a606-30019bbdfc07)

## 🏢 Organizačná štruktúra SAP PP

| Jednotka alebo plánovací objekt | Význam | Modelový príklad |
|---|---|---|
| 🌐 **Client (Mandant)** | Logicky samostatný SAP klient s vlastnými organizačnými a aplikačnými dátami | 100 |
| 🏢 **Company Code (Účtovný okruh)** | Účtovná jednotka, pre ktorú sa vedie finančné účtovníctvo | 1000 |
| 🏭 **Plant (Závod)** | Jednotka logistiky, výroby, skladovania alebo plánovania | 1100 |
| 📦 **Storage Location (Skladové miesto)** | Členenie zásob v rámci závodu | RM01, FG01 |
| 🧭 **MRP Area (Oblasť MRP)** | Samostatná oblasť plánovania materiálov podľa konfigurácie | MRP oblasť závodu alebo samostatná skladová oblasť |
| 🧑‍💼 **MRP Controller (Disponent MRP)** | Identifikátor zodpovednosti za plánovanie materiálov v závode | P01 |
| 🏗️ **Work Center (Pracovisko)** | Kmeňový objekt pre vykonanie operácie, kapacity, termínovanie a kalkuláciu | WC-ASM |
| 🧪 **Resource (Zdroj)** | Kmeňový objekt zdrojov pri procesnej výrobe | RES-MIX |

Mandant, účtovný okruh, závod a skladové miesto sú organizačná štruktúra. **MRP Controller a Work Center nepatria do rovnakej právnej či účtovnej hierarchie**; ide o plánovaciu zodpovednosť a kmeňový objekt.

```mermaid
flowchart TD
    C["🌐 Mandant 100"] --> CC["🏢 Účtovný okruh 1000"]
    CC --> P["🏭 Závod 1100"]
    P --> R["📦 RM01: Suroviny"]
    P --> F["📦 FG01: Hotové výrobky"]
    P -.-> W["🏗️ WC-ASM: Pracovisko"]
    P -.-> M["🧭 MRP oblasť a disponent P01"]
    classDef structure fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef planning fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class C,CC,P,R,F structure;
    class W,M planning;
```

Zdroj: [SAP Learning - Analyzing Manufacturing Organizational Structure and Master Data](https://learning.sap.com/courses/configuring-sap-s-4hana-cloud-public-edition-manufacturing-production-planning/analyzing-manufacturing-organizational-structure-and-master-data_e3818cf3-6696-45cf-a502-f6f221ed4d2d)

## 🧩 Kmeňové dáta výroby (Master Data)

| Kmeňový objekt | Účel | Čo preveriť |
|---|---|---|
| 📦 **Material Master (Kmeň materiálu)** | Identifikácia výrobku, polotovaru alebo komponentu; plánovacie a logistické parametre | Závod, jednotka množstva, procurement type, MRP type, lot size, termíny a časové údaje |
| 🧱 **Bill of Materials - BOM (Kusovník)** | Komponenty a ich množstvá potrebné na výrobu | Alternatíva, platnosť, základné množstvo, jednotky a množstvo komponentov |
| 🏗️ **Work Center (Pracovisko)** | Kde a akými zdrojmi sa operácia realizuje | Dostupná kapacita, vzorce, kalendár, nákladové stredisko podľa nastavenia |
| 📋 **Routing (Výrobný postup)** | Určuje postupnosť operácií a údaje na termínovanie a náklady | Pracovisko, časy, riadiaci kľúč, platnosť, alternatíva |
| 🧪 **Master Recipe (Kmeňová receptúra)** | Opis operácií a fáz procesnej výroby | Zdroj, fázy, materiálové priradenia a technologický postup |
| 🔗 **Production Version (Výrobná verzia)** | Vyberá vhodnú kombináciu kusovníka a routingu alebo receptúry podľa množstva a platnosti | Dátumy, rozsah dávok, alternatíva BOM, priradený postup, výsledok kontroly konzistencie |

V SAP S/4HANA je výrobná verzia dôležitou súčasťou výberu relevantného kusovníka a postupu. Existujú rozdiely oproti historickému ERP, preto treba pravidlá konkrétnej edície overiť. Pri nesprávnej platnosti alebo nesúlade verzie môže plánovanie vybrať iný postup alebo nevytvoriť očakávanú zákazku.

```mermaid
flowchart TD
    MAT["📦 Kmeň materiálu"] --> VER["🔗 Výrobná verzia"]
    BOM["🧱 BOM"] --> VER
    RT["📋 Routing / receptúra"] --> VER
    WC["🏗️ Pracovisko / zdroj"] --> RT
    VER --> PO["🏭 Výrobná alebo procesná zákazka"]
    classDef master fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef check fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef output fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class MAT,BOM,RT,WC master;
    class VER check;
    class PO output;
```

📚 [SAP Learning - Master Data as the Foundation](https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/master-data-as-the-foundation_f99f1ecc-3b91-44a2-9533-4ebd882f029e)

📚 [SAP Learning - Analyzing Master Data Selection](https://learning.sap.com/courses/manage-production-orders-in-sap-s-4hana-manufacturing/analyzing-master-data-selection)

## 🔄 Výrobný proces od dopytu po hotový výrobok

Nasleduje zjednodušený model diskrétnej výroby na sklad. Skutočná firma môže používať dodatočné uvoľňovanie, skladové kroky, kontrolu kvality, automatické potvrdenia alebo iné poradie podľa konfigurácie.

```mermaid
flowchart TD
    A["📈 Dopyt: prognóza / zákaznícka objednávka"] --> B["🧮 MRP: potreba materiálu v čase"]
    B --> C{"Spôsob obstarania"}
    C -->|"Externý nákup"| D["📦 Návrh nákupu / MM"]
    C -->|"Interná výroba"| E["📋 Plánovaná zákazka"]
    E --> F["🏭 Výrobná zákazka"]
    F --> G{"Komponenty a kapacity dostupné?"}
    G -->|"Nie"| H["⚠️ Analýza výnimky a nový termín"]
    D -.->|"Doplnenie komponentov"| G
    H --> G
    G -->|"Áno"| I["✅ Uvoľnenie podľa procesu"]
    I --> J["⚙️ Výdaj / staging komponentov a operácie"]
    J --> K["📝 Potvrdenie množstva, času a nepodarkov"]
    K --> L["📦 Príjem hotového výrobku"]
    L --> M["📊 Kontrola nákladov a uzavretie"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef warning fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class A,B,D,E,F,J,K normal;
    class I,L,M success;
    class C,G,H warning;
```

### 📈 Dopyt a materiálové plánovanie (MRP)

Pri MRP systém porovnáva časovo rozložené potreby so zásobami a očakávanými príjmami. Zohľadňuje napríklad spôsob obstarania, veľkosť dávky, bezpečnostnú zásobu, obstarávacie časy a viacúrovňový kusovník.

Pri internej výrobe MRP môže vytvoriť plánovanú zákazku; pri externom nákupe môže vytvoriť návrh obstarania. Dôležité je overiť termín, množstvo, typ požiadavky a dostupnosť. **Výsledok MRP nie je dôkazom kapacitnej realizovateľnosti plánu.** Kapacity treba preveriť samostatne.

### ⏱️ Plánovanie kapacity

Závod môže mať dostatok dielov, ale nemá dostatok strojových hodín. Porovnávame požadovanú kapacitu zo zákaziek s dostupnou kapacitou podľa pracoviska, kalendára, zmien, odstávok a vzorcov.

Kapacitné plánovanie pomáha rozhodnúť, či treba posunúť termín zákazky, presunúť operáciu na overené alternatívne pracovisko, upraviť plán dávok alebo zabezpečiť ďalšiu kapacitu. Nespravujeme dáta obchádzaním platnosti výrobných verzií.

### 🏗️ Výrobná zákazka a realizácia

Obsahuje najmä materiál, množstvo, termíny, operácie, komponenty a ich rezervácie. Typické stavy klasickej výrobnej zákazky:

| Stav | Význam |
|---|---|
| 🆕 CRTD | Created - zákazka vytvorená |
| ✅ REL | Released - zákazka uvoľnená |
| ⏳ PCNF | Partially Confirmed - čiastočne potvrdená |
| 📝 CNF | Confirmed - potvrdená |
| 📦 DLV | Delivered - dodaná podľa dodacích pravidiel |
| 🔧 TECO | Technically Completed - technicky dokončená |
| 🔒 CLSD | Closed - uzatvorená |

Stavy môžu existovať súčasne. Potvrdenie operácie nie je automaticky to isté ako príjem výrobku alebo finančné uzatvorenie zákazky. Zápis pohybov závisí od nastavenia, automatizácie a oprávnení.

💡 Typický príklad pohybov zásob: **261** výdaj komponentov do zákazky, **101** príjem výrobku. Prípadné reverzácie **262** a **102** riešime iba v oprávnenom testovacom procese tak, aby zachovali konzistentnosť dokladov a skladových zásob.

📚 [SAP Learning - Understanding MRP in SAP S/4HANA](https://learning.sap.com/courses/exploring-production-planning-in-sap-s-4hana/understanding-mrp-in-sap-s-4hana)

📚 [SAP Learning - Capacity Planning](https://learning.sap.com/courses/exploring-the-capacity-planning-in-sap-s-4hana/outlining-sap-s-4hana-capacity-planning)

## ⌨️ Najpodstatnejšie transakcie SAP PP

> [!IMPORTANT]
> Prehľad sa vzťahuje predovšetkým na klasické SAP GUI transakcie SAP ERP (SAP ECC) a SAP S/4HANA On-Premise alebo Private Edition. Existujú aj Fiori aplikácie alebo GUI for HTML. Nie každá transakcia je prístupná v každej edícii a používateľskej roli. Pred použitím si overte verziu, oprávnenie a presný názov transakcie v dokumentácii vášho SAP systému.

🟢 Zobrazenie | 🟠 Plánovací beh alebo zmena | 🔵 Vytvorenie alebo vykonanie

### 📦 Transakcie kmeňových dát

| Transakcia | Úloha |
|---|---|
| 🔵 `MM01` / 🟠 `MM02` / 🟢 `MM03` | Vytvorenie, zmena a zobrazenie materiálu |
| 🔵 `CS01` / 🟠 `CS02` / 🟢 `CS03` | Vytvorenie, zmena a zobrazenie materiálového kusovníka |
| 🟢 `CS15` | Kde sa komponent používa v kusovníkoch (Where-Used List) |
| 🔵 `CR01` / 🟠 `CR02` / 🟢 `CR03` | Vytvorenie, zmena a zobrazenie pracoviska |
| 🔵 `CA01` / 🟠 `CA02` / 🟢 `CA03` | Vytvorenie, zmena a zobrazenie výrobného postupu |
| 🟠 `C223` | Údržba a kontrola výrobných verzií |

### 🧮 Plánovanie a analýza

| Transakcia | Úloha |
|---|---|
| 🔵 `MD61` / 🟠 `MD62` / 🟢 `MD63` | Vytvorenie, zmena a zobrazenie plánovaných nezávislých potrieb (PIR) |
| 🟠 `MD01` | Klasický celkový beh MRP; dostupnosť podľa edície |
| 🟠 `MD01N` | MRP Live v SAP S/4HANA |
| 🟠 `MD02` | Klasické viacúrovňové plánovanie jedného materiálu |
| 🟠 `MD03` | Klasické jednoúrovňové plánovanie jedného materiálu |
| 🟢 `MD04` | Aktuálny prehľad zásob a potrieb (Stock/Requirements List) |
| 🔵 `MD11` / 🟠 `MD12` / 🟢 `MD13` | Vytvorenie, zmena a zobrazenie plánovanej zákazky |
| 🟠 `CO40` | Individuálny prevod plánovanej zákazky na výrobnú zákazku |

### 🏭 Výrobné a procesné zákazky

| Transakcia | Úloha |
|---|---|
| 🔵 `CO01` / 🟠 `CO02` / 🟢 `CO03` | Vytvorenie, zmena a zobrazenie výrobnej zákazky |
| 🟢 `COOIS` | Informačný systém výrobných zákaziek |
| 🔵 `CO11N` | Potvrdenie operácie výrobnej zákazky |
| 🔵 `CO15` | Potvrdenie výrobnej zákazky na úrovni zákazky |
| 🔵 `COR01` / 🟠 `COR02` / 🟢 `COR03` | Vytvorenie, zmena a zobrazenie procesnej zákazky |
| 🔵 `MIGO` | Pohyby materiálu, podľa typu pohybu napríklad výdaj alebo príjem |
| 🟢 `MMBE` | Prehľad zásob materiálu |

### 🖥️ SAP GUI a SAP Fiori

| Činnosť | Klasická transakcia / cesta | Príklady SAP Fiori |
|---|---|---|
| 📦 Materiál | `MM03` | Manage Product Master Data (F1602) |
| 🧱 Kusovník | `CS03` | Maintain Bill of Material (F1813), Visualize Bill of Material (F7802) |
| 🔗 Výrobné verzie | `C223` | Manage Production Versions - C223 podľa edície |
| 📈 Potreby a plánovanie | `MD61`, `MD01N` | Maintain PIRs (F3445), Schedule MRP Runs (F1339) |
| 🧭 Pokrytie materiálu | `MD04` | Monitor Stock / Requirements List (MD04), Monitor Material Coverage |
| 🏭 Zákazky | `CO03`, `COOIS` | Manage Production Orders (F2336) |
| 📝 Potvrdenie operácií | `CO11N` | Confirm Production Operation (F3069) |

Niektoré aplikácie majú podobný účel, ale odlišné funkcie a rozhranie. Aplikáciu neoznačujeme ako plnohodnotnú náhradu transakcie bez kontroly konkrétnej edície, verzie, rozsahu a používateľskej roly.

📚 Overenie kódov a aplikácií: [SAP Help - Transaction Codes and Tables](https://help.sap.com/docs/support_content/sapo/3354621462.html), [SAP Help - CBP Transaction Codes](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/af9ef57f504840d2b81be8667206d485/757db6535fe6b74ce10000000a174cb4.html), [SAP Help - BOM Apps](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/18ee18df146f46e9a7738186eebceaa7/5e641f76c48f43aea26fa0a1f698d689.html) a [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/).

### 🔎 Praktický rozdiel medzi ECC a SAP S/4HANA

| Oblasť | SAP ERP / ECC | SAP S/4HANA |
|---|---|---|
| 🖥️ Prístup | Klasický SAP GUI a autorizované transakcie | SAP Fiori a podľa edície aj klasické SAP GUI transakcie |
| 🧮 MRP | Klasický MRP beh (napr. `MD01`) | MRP Live (`MD01N`) alebo príslušná aplikácia na plánovanie behov; možnosti závisia od edície |
| 🧱 Kmeňové dáta | Kusovník, routing, pracovisko, výrobné verzie podľa nastavenia | Výrobné verzie a ich konzistencia sú kľúčové pri výbere výrobných dát |
| 📊 Vyhodnotenie | Transakcie a klasické reporty | Aplikácie podľa business role, analytické pohľady a reporty; napr. Monitor Material Coverage |

**Pracovný scenár:** Disponent zistí, že výrobu FG-100 ohrozuje nedostatok jedného komponentu. V ECC zobrazí situáciu cez `MD04`, preverí potrebu, sklad a dátum očakávaného príjmu. V S/4HANA môže podľa svojej roly použiť napríklad Monitor Material Coverage, identifikovať materiál s nedostatočným pokrytím a analyzovať dostupné možnosti nápravy. V oboch prípadoch musí pred zmenou overiť dopad na termín výroby a potvrdiť riešenie s nákupom alebo plánovačom.

Overenie aplikácií a rolí: [SAP Help - Manage Material Coverage](https://help.sap.com/docs/SAP_S4HANA_CLOUD/2bba750d1e124e1ea2a039bb1cd9b6c5/31c16f543e0de830e10000000a44538d.html), [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/).

### 📋 Referenčný pracovný postup konzultanta

| Poradie | Aktivita | Kontrolný výstup |
|---:|---|---|
| 1 | Zobrazte materiál (`MM03`) a kusovník (`CS03`). | Správny závod, obstarávanie, platné komponenty a jednotky. |
| 2 | Zobrazte výrobné postupy (`CA03`) a pracoviská (`CR03`). | Platné časy, kapacita a technologická postupnosť. |
| 3 | Preštudujte potreby a zásoby (`MD04`). | Identifikované nepokryté potreby a termíny, ktoré ich ohrozujú. |
| 4 | V oprávnenom školskom prostredí overte výsledný plán MRP a plánovanú zákazku (`MD13`). | Očakávané množstvo a termín obstarania. |
| 5 | Zobrazte výrobnú zákazku (`CO03`) a prehľad zásob (`MMBE`). | Stav zákazky, rezervácie, operácie, zaznamenané pohyby. |
| 6 | Porovnajte skutočné a plánované množstvá, náklady, termíny a nepodarky. | Dokumentovaný výsledok testu a otvorené problémy. |

Ak sa vykonávajú zápisy pomocou `MD01N`, `CO01`, `CO02`, `CO11N` alebo `MIGO`, patria výhradne do povoleného cvičného prostredia. Samotný názov transakcie nezaručuje identické možnosti v každej edícii.

### 🔍 Autentické ukážky používateľského rozhrania

Na precvičovanie orientácie v rozhraní použite verejne dostupné oficiálne lekcie a dokumentáciu SAP. Vizuály sa môžu líšiť podľa jazyka, verzie a témy rozhrania.

- [SAP Learning - Processing Material Procurement (ukážka Stock/Requirements List)](https://learning.sap.com/courses/project-logistics-control-in-sap-s-4hana/processing-material-procurement)
- [SAP Help - Monitor Stock / Requirements List (MD04)](https://help.sap.com/docs/SAP_S4HANA_CLOUD/2bba750d1e124e1ea2a039bb1cd9b6c5/daf35d93b67542c0b1f6a18807e9f6e9.html)
- [SAP Help - Display Production Order (CO03)](https://help.sap.com/docs/SAP_S4HANA_CLOUD/2bba750d1e124e1ea2a039bb1cd9b6c5/e8021fefc094432eb038bcd7f3ea98fc.html)
- [SAP Help - Manage Material Coverage](https://help.sap.com/docs/SAP_S4HANA_CLOUD/2bba750d1e124e1ea2a039bb1cd9b6c5/31c16f543e0de830e10000000a44538d.html)
- [SAP Help - Manage Production Orders or Process Orders](https://help.sap.com/docs/SAP_FIORI/5d441ea8c6ba4ee798d1a679165b3970/16426353b4456655e10000000a423f68.html)

Na výučbu v SAP ECC použite aj [SAP Help - MD04 (SAP ERP 6.03)](https://help.sap.com/docs/SAP_ERP/40951affb8ec4bd7acafbd19c2f23a23/16978eeb560e4ed4b8799f9c408244d4.html), [SAP Help - CO03 (SAP ERP 6.0 EHP4)](https://help.sap.com/docs/SAP_ERP_SPV/5366c1154ae5450eb1f6f63f3bf4abd2/5fcdb65334e6b54ce10000000a174cb4.html) a [autentickú snímku klasického GUI MD04 na strane 17 dokumentu SAP Help](https://help.sap.com/doc/80c6ad471d2d42598c766e3ef5c1fac4/2020.1/en-US/ERM-EN-PUBLIC.pdf#page=17). Presné vydanie ERP na tejto snímke nie je uvedené. Ďalšie autentické obrázky SAP HANA Database Explorer s licenciou a atribúciou sú v [hlavnom návode](../README.md#-ukážky-systémov-sap-ecc-a-sap-hana).

Odkazy smerujú na oficiálne zdroje, nie na lokálnu kópiu cudzieho rozhrania. Reálne študijné snímky z vlastného autorizovaného systému možno doplniť po kontrole, že neobsahujú dôverné údaje.

## 🔗 Integrácia SAP PP s ďalšími modulmi

| Modul | Príklad spolupráce s PP |
|---|---|
| 📦 **MM** | Zásobovanie komponentmi, nákupné požiadavky, pohyby materiálu |
| 🛒 **SD** | Dopyt zákazníka, termín požiadavky, výroba na objednávku |
| 💰 **FI** | Relevantné účtovné doklady pri pohyboch zásob a finančných operáciách |
| 📊 **CO** | Kalkulácia, plánované a skutočné náklady zákaziek, odchýlky a vyúčtovanie |
| ✅ **QM** | Kontrola kvality komponentov, výrobných operácií a hotového materiálu |
| 🔧 **PM / EAM** | Dostupnosť zariadení a údržbové odstávky |
| 🚚 **EWM** | Skladová logistika, staging komponentov a manipulácia s výrobkami |

## 👨‍💻 Kto je a čo robí SAP PP konzultant

SAP PP konzultant pomáha prepojiť výrobné požiadavky podniku s funkciami SAP. Spolupracuje s plánovačmi, výrobnými technológmi, pracovníkmi skladu, nákupom, controllingom a IT.

| Oblasť práce | Praktický výstup konzultanta |
|---|---|
| 🔎 Analýza procesov | Popis existujúceho stavu, procesné mapy, konkrétne problémy a očakávania |
| 🧭 Návrh cieľového procesu | Fit-to-standard workshop, rozhodnutie o scenároch výroby a integráciách |
| ⚙️ Konfigurácia | Návrhy nastavenia MRP, výrobných zákaziek, termínovania a pracovísk |
| 🧩 Kmeňové dáta | Dátová mapa, pravidlá tvorby materiálov, kusovníkov, postupov a verzií |
| 🔗 Integrácia | Návrh väzieb MM, SD, QM, CO, FI alebo externých výrobných systémov |
| 🧪 Testovanie | Test cases, vstupy, očakávané výsledky, dôkazy a evidencia chýb |
| 🚚 Migrácia dát | Kontrola kvality, mapovanie, testovacie nahratie a odsúhlasenie výsledkov |
| 🎓 Školenie používateľov | Návody, pracovné scenáre a podpora pri zaškolení |
| 🚨 Podpora prevádzky | Analýza incidentov, príčiny chýb a návrhy bezpečných náprav |

Konzultant nerozhoduje za plánovača o výrobe bez schválenej podnikovej kompetencie. Pri probléme najprv identifikuje dopad a príčinu, navrhne riešenie, otestuje ho v neprodukčnom prostredí a až po schválení sa zmena dostane do produkcie podľa pravidiel firmy.

## 🧪 Praktický SAP PP lab

📘 [Samostatné praktické cvičenia SAP PP](SAP_PP_Production_Planning_Cvicenia.md) - 21 úloh s krokmi, testovacími údajmi, očakávanými výsledkami a riešeniami pre klasické ECC aj S/4HANA Trial.

Všetky nižšie uvedené hodnoty sú **testovacie údaje na výučbu**. Kódy nemajú odkazovať na skutočný zákaznícky podnik a do produkčného systému nič nezapisujeme. Úlohy sa dajú vyriešiť aj v tabuľkovom procesore bez licencie SAP.

### 📦 Cvičenie 1 - Overenie potrieb a kusovníka

Montážny závod 1100 vyrába montážnu súpravu FG-100.

```text
Materiál: FG-100
Závod: 1100
Požadované množstvo: 100 ks
Termín potreby: 15.1.
Disponibilná počiatočná zásoba: 20 ks
Potvrdený príjem pred termínom potreby: 30 ks
Pre zjednodušenie bezpečnostná zásoba: 0 ks
Pre zjednodušenie bez minimálnej dávky, scrap faktora a ďalších potrieb
```

| Komponent | Množstvo na 1 FG-100 | Zásoba | Včasný plánovaný príjem |
|---|---:|---:|---:|
| RM-210 Bočnica | 2 ks | 60 ks | 0 ks |
| RM-220 Skrutka | 4 ks | 120 ks | 60 ks |
| RM-230 Rozpera | 1 ks | 50 ks | 0 ks |

**Zadanie**

1. Vypočítajte čistú potrebu výroby FG-100.
2. Vypočítajte celkovú potrebu komponentov pre novú výrobnú dávku.
3. Určite, ktoré komponenty chýbajú, aby sa dalo vyrobiť celé množstvo.
4. V školskom SAP systéme si bez úprav zobrazte materiál `MM03`, kusovník `CS03` a plánovaciu situáciu `MD04` pre jeden vlastný schválený modelový materiál.

**Kontrola výsledku**

| Materiál | Potreba novej výroby | Pokrytie | Chýba |
|---|---:|---:|---:|
| FG-100 | 100 ks | 50 ks | 50 ks výroby |
| RM-210 | 100 ks | 60 ks | 40 ks |
| RM-220 | 200 ks | 180 ks | 20 ks |
| RM-230 | 50 ks | 50 ks | 0 ks |

Výsledok ukazuje iba model čistých množstiev. Skutočný MRP vykonáva časové plánovanie podľa ďalších parametrov a jednotlivých prvkov.

### 📋 Cvičenie 2 - Diagnostika nevhodnej výrobnej verzie

Plánovač vytvára zákazku na 50 ks FG-100 s dátumom 15.1. Výrobná verzia 0001 má rozsah dávky 1 až 40 ks. Verzia 0002 má rozsah 41 až 200 ks, ale jej platnosť začína 1.2.

**Zadanie**

- Zistite, prečo ani jedna z uvedených výrobných verzií nespĺňa obe kritériá.
- Navrhnite, aké podklady musí technológ potvrdiť pred zmenou verzie.
- Skontrolujte vzťah medzi alternatívou kusovníka, routingom a pracoviskom.
- Spíšte testovací prípad s hraničným množstvom 40 ks a 41 ks a s termínom 1.2.

**Kontrola výsledku:** verzia 0001 nespĺňa množstevný rozsah, verzia 0002 ešte nie je platná. Nejde o chybu, ktorú riešime len prepisom dátumu. Najprv sa musí overiť technologická realizovateľnosť, schválenie dátových vlastníkov a ďalšie kritériá výberu.

### ⏱️ Cvičenie 3 - Kapacitný konflikt

Pre dávku 50 ks použite zjednodušené časy jedného pracoviska:

```text
Pracovisko: WC-ASM
Nastavovací čas dávky: 20 min
Čas operácie na kus: 6 min
Disponibilná kapacita daného termínu: 240 min
```

**Zadanie:** vypočítajte celkovú kapacitnú potrebu a preťaženie. Navrhnite dva možné spôsoby riešenia a vysvetlite, prečo nemôže samotný dostatok komponentov zaručiť dodanie.

**Kontrola výsledku:** 20 + 50 × 6 = 320 minút. V porovnaní s 240 minútami dostupnej kapacity ide o rozdiel 80 minút. Možnosťou je schválené termínovanie do ďalšej zmeny alebo použitie vopred validovaného alternatívneho pracoviska. Rozdelenie dávky môže priniesť ďalší nastavovací čas, preto ho treba prepočítať.

### 📝 Cvičenie 4 - Zákazka, potvrdenia a sklad

Modelová výrobná zákazka požaduje 50 ks. Vo výrobe vzniklo 48 vyhovujúcich kusov a 2 nepodarky.

**Zadanie**

1. Rozlíšte plánované množstvo, vyhovujúce množstvo a nepodarky.
2. Zistite, aký je nedostatok voči pôvodnej potrebe 50 vyhovujúcich kusov.
3. Uveďte, z ktorých dokladov sa preverí výdaj komponentov a príjem hotového výrobku.
4. Vysvetlite rozdiel medzi potvrdením operácie a príjmom výrobku, najmä ak je aktívny automatický backflush alebo automatický príjem.

**Kontrola výsledku:** vyhovujúcich je 48 ks, chýbajú 2 ks voči plánovanému vyhovujúcemu výstupu, podiel nepodarkov pri 50 spracovaných kusoch je 4 %. Dvojité účtovanie automatického výdaja alebo príjmu je chyba, ktorej sa vyhneme kontrolou reálnych materiálových dokladov.

### 📊 Cvičenie 5 - Model skutočných nákladov

| Položka | Množstvo | Jednotková hodnota | Modelové náklady |
|---|---:|---:|---:|
| RM-210 | 100 ks | 2,50 € | 250 € |
| RM-220 | 200 ks | 0,15 € | 30 € |
| RM-230 | 50 ks | 1,00 € | 50 € |
| Strojový čas | 5 h | 42 € | 210 € |
| Pracovný čas | 4 h | 18 € | 72 € |

**Zadanie:** spočítajte náklady a vypočítajte náklady na jeden vyhovujúci kus z cvičenia 4. Porovnajte s modelovým cieľom 12 € na vyhovujúci kus.

**Kontrola výsledku:** 612 € celkovo, 612 / 48 = 12,75 € na vyhovujúci kus; rozdiel oproti cieľu je 0,75 € na kus. Ide o zjednodušený výukový výpočet bez réžie, zúčtovania, vedľajších produktov alebo špecifických pravidiel oceňovania. Skutočné náklady SAP CO môžu byť odlišné.

### 🧑‍💼 Cvičenie 6 - Incident SAP PP konzultanta

Používateľ hlási: výrobná zákazka nie je uvoľnená a v zozname MD04 vidí komponenty po požadovanom termíne.

**Úloha konzultanta**

- Zaznamenajte číslo modelovej zákazky, závod, materiál, požadovaný termín a čas výskytu.
- Preverte stav zákazky, konkrétne hlásenie, rezervácie, aktuálne zásoby, príjmy a platnosť kmeňových dát.
- Odlíšte nedostatok zásob, chybu termínovania, nesprávnu výrobnú verziu a problém oprávnenia.
- Dokumentujte hypotézu, dôkazy, dopad a navrhovanú nápravu.
- Ak by bolo potrebné meniť dáta alebo konfiguráciu, pripravte testovací prípad mimo produkcie.

**Vzor evidencie incidentu**

```text
Problém: plánovaný termín výroby nie je zabezpečený
Očakávanie: potvrdené pokrytie všetkých potrebných komponentov do termínu
Skutočnosť: jeden alebo viac prvkov má neskorší termín príjmu
Dôkaz: modelový výpis MD04 a stav výrobnej zákazky
Hypotéza: nesúlad termínu obstarania a termínu potreby
Test: posúdenie alternatívneho termínu alebo schváleného zásobovania
Výsledok: zaznamenať po overení v testovacom prostredí
```

### 🧪 Cvičenie 7 - Dve výrobné dávky a termín dodania

Modelový závod musí dodať 80 kusov do piatku. K dispozícii je 20 hotových kusov, takže treba vyrobiť ďalších 60. Pracovisko zvládne najviac 40 kusov denne. Kritický komponent sa dodáva v dvoch etapách: 40 kusov v stredu a 20 kusov vo štvrtok. Na jeden výrobok je potrebný jeden tento komponent; ostatné materiály sú k dispozícii.

**Zadanie**

1. Navrhnite plán výroby, ktorý rešpektuje termíny materiálu a dennú kapacitu.
2. Vysvetlite, ako by ste si v `MD04` alebo aplikácii Monitor Material Coverage overili potrebu a očakávané príjmy.
3. Určte, čo by sa zmenilo, keby sa druhá dodávka posunula na pondelok.
4. Zdokumentujte plán, predpoklady a rozhodnutie o eskalácii.

**Kontrola výsledku:** Za uvedených predpokladov je možné vyrobiť 40 kusov v stredu a 20 vo štvrtok. Pri posune druhej dodávky na pondelok by plán do piatku nebol pokrytý; konzultant nesmie označiť plán za splniteľný iba na základe kapacity linky. Treba dohodnúť náhradu komponentu, skorší príjem alebo zmenu termínu v súlade s podnikovým procesom.

## ✅ Kontrolný zoznam pred realizáciou

- [ ] Mám povolené výukové prostredie s dostupnou funkčnosťou PP.
- [ ] Overil som závod, typ výroby, produkt, obdobie a jednotky.
- [ ] Rozlišujem dopyt, plánovanú zákazku, výrobnú zákazku a príjem výrobku.
- [ ] Overil som kusovník, routing alebo receptúru, pracovisko a výrobnú verziu.
- [ ] Overil som zásoby, potreby, termíny a kapacitu.
- [ ] Rozlišujem plánované a skutočné pohyby, potvrdenia a náklady.
- [ ] Zmeny nevykonávam v živých podnikových dátach bez schváleného postupu.
- [ ] Dôkazy kontrolujem podľa aktuálneho stavu systému a bez súkromných údajov.

## 🖥️ Ukážky systémov SAP ECC a SAP HANA

Snímky pochádzajú z verejných vzdelávacích lekcií SAP Learning pre SAP S/4HANA Cloud Public Edition. Zobrazujú SAP Fiori, nie rozhranie klasického SAP ECC; dostupnosť aplikácií a zobrazenie závisia od konkrétnej edície, verzie, roly a konfigurácie.

### 🏭 Manage Production Orders

![Manage Production Orders - ukážka rozhrania SAP Fiori](https://learning.sap.com/service/media/topic/e83dfa3c-ef0d-4456-916e-b0e1b3bdc6fd/SCDM10_2611_en-US_media/SCDM10_2611_en-US_images/U1_L2_PPO.png)

V aplikácii vidíte výrobné zákazky, stav, plánované termíny, materiál, množstvá a postup. Pravý panel predstavuje asistenciu Joule; jej dostupnosť závisí od nasadenia a oprávnení. Pri kontrole plánu sledujte stav zákazky a otvorené množstvo pred ďalším spracovaním.

*Zdroj: [oficiálna lekcia SAP Learning](https://learning.sap.com/courses/applying-business-processes-in-manufacturing-operations-and-shopfloor-execution/explaining-shop-floor-confirmations-goods-movements-and-ai-assisted-order-release_fc907ef2-2dea-4ada-b305-3bea028b4baf) | [Originál snímky](https://learning.sap.com/service/media/topic/e83dfa3c-ef0d-4456-916e-b0e1b3bdc6fd/SCDM10_2611_en-US_media/SCDM10_2611_en-US_images/U1_L2_PPO.png).*

### ✅ Confirm Production Operation

![Confirm Production Operation - ukážka rozhrania SAP Fiori](https://learning.sap.com/service/media/topic/e83dfa3c-ef0d-4456-916e-b0e1b3bdc6fd/SCDM10_2611_en-US_media/SCDM10_2611_en-US_images/U1_L2_Confirm_Prod_Op.png)

Obrazovka potvrdenia operácie zobrazuje skutočné množstvo dobrých výrobkov, nepodarky, prepracovanie a súvisiace pohyby materiálu. Porovnajte skutočné údaje s plánom; potvrdenie v produktívnom systéme vykonávajte iba s príslušnými oprávneniami.

*Zdroj: [oficiálna lekcia SAP Learning](https://learning.sap.com/courses/applying-business-processes-in-manufacturing-operations-and-shopfloor-execution/explaining-shop-floor-confirmations-goods-movements-and-ai-assisted-order-release_fc907ef2-2dea-4ada-b305-3bea028b4baf) | [Originál snímky](https://learning.sap.com/service/media/topic/e83dfa3c-ef0d-4456-916e-b0e1b3bdc6fd/SCDM10_2611_en-US_media/SCDM10_2611_en-US_images/U1_L2_Confirm_Prod_Op.png).*

© 2026 SAP SE or an SAP affiliate company. All rights reserved. SAP, SAP S/4HANA, SAP Fiori a Joule sú označenia SAP SE. Tento nezávislý vzdelávací materiál nie je sponzorovaný ani schválený SAP. [Pravidlá používania materiálov SAP](https://www.sap.com/about/legal/copyright.html).

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Discovering the Basics of S/4HANA Manufacturing](https://learning.sap.com/courses/discovering-the-basics-of-s-4hana-manufacturing)
2. [SAP Learning - Exploring Production Planning in SAP S/4HANA](https://learning.sap.com/courses/exploring-production-planning-in-sap-s-4hana/understanding-mrp-in-sap-s-4hana)
3. [SAP Learning - Manage Production Orders in SAP S/4HANA Manufacturing](https://learning.sap.com/courses/manage-production-orders-in-sap-s-4hana-manufacturing)
4. [SAP Learning - Implementing SAP S/4HANA Cloud Public Edition, Manufacturing - Production Planning](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-manufacturing-production-planning)
5. [SAP Learning - Analyzing the Master Data Relevant to Create Production Orders](https://learning.sap.com/courses/manage-production-orders-in-sap-s-4hana-manufacturing/analyzing-the-master-data-relevant-to-create-production-orders)
6. [SAP Help - SAP S/4HANA Production Version Migration](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/d3a3eb7caa1842858bf0372e17ad3909/eacf3a5d51224118a4e480911569d19e.html)
7. [SAP Help - Work Center Display](https://help.sap.com/docs/SAP_ERP_SPV/666b7ae6edfe4c05a90ac0150637f964/6025bf53d25ab64ce10000000a174cb4.html)
8. [SAP Help - Routing Display](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/69c3a05bb8d44f02bdd2abe5e822da8e/dd24bf53d25ab64ce10000000a174cb4.html)
9. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

## 📖 Odporúčaná literatúra SAP PP

1. [Production Planning and Control with SAP ERP](https://www.sap-press.com/production-planning-and-control-with-sap-erp_4191/) - Jawad Akhtar, 2. aktualizované vydanie, 2016. SAP ECC: produkčné plánovanie, kmeňové dáta a klasické transakcie.
2. [Using SAP ERP: An Introduction for Beginners and Business Users](https://www.sap-press.com/using-sap-erp_4155/) - Olaf Schulz, 3. vydanie, 2017. Orientácia v klasickom SAP ERP a podnikových procesoch.
3. [SAP Transaction Codes: Your Quick Reference to Transactions in SAP ERP](https://www.sap-press.com/sap-transaction-codes_4070/) - Venki Krishnamoorthy, Martin Murray, Norman Reynolds, Peter Teesdale, 2. vydanie, 2016. Referenčná príručka transakčných kódov SAP ERP/ECC.
4. [Production Planning with SAP S/4HANA](https://www.sap-press.com/production-planning-with-sap-s4hana_6031/) - Jawad Akhtar, 3. aktualizované vydanie, 2025. Kmeňové dáta, plánovanie a realizácia výroby v S/4HANA.
5. [Material Requirements Planning with SAP S/4HANA](https://www.sap-press.com/material-requirements-planning-with-sap-s4hana_5861/) - Caetano Almeida, 2. aktualizované vydanie, 2024. MRP, konfigurácia plánovania a analýza materiálového pokrytia.
6. [PP/DS with SAP S/4HANA](https://www.sap-press.com/ppds-with-sap-s4hana_5651/) - Mahesh Babu MG, 2. aktualizované vydanie, 2023. Rozšírené plánovanie výroby a detailné rozvrhovanie.
7. [SAP S/4HANA: An Introduction](https://www.sap-press.com/sap-s4hana_5973/) - Devraj Bardhan a kolektív, 5. aktualizované vydanie, 2025. Architektúra, moduly a možnosti nasadenia S/4HANA.
8. [Using SAP S/4HANA: An Introduction for Business Users](https://www.sap-press.com/using-sap-s4hana_5065/) - Wolfgang Fitznar, Dennis Fitznar, 2022. Orientácia podnikových používateľov v S/4HANA a SAP Fiori.
9. [ABAP: An Introduction](https://www.sap-press.com/abap_4955/) - Brian O’Neill, Jelena Perfiljeva, 2. vydanie, 2020. Základný ABAP, práca s dátami a programovanie podnikových aplikácií.
10. [ABAP in the Cloud: Development and Operations with SAP BTP, ABAP Environment](https://www.sap-press.com/abap-in-the-cloud_5236/) - Gairik Acharya, Aleksandar Debelic, Shubhangi (Deshmukh) Joshi, Aayush Dhawan, 2021. Vývoj a prevádzka ABAP aplikácií v SAP BTP.
11. [ABAP RESTful Application Programming Model](https://www.sap-press.com/abap-restful-application-programming-model_6161/) - Lutz Baumbusch, Matthias Jäger, Michael Lensch, 2. vydanie, 2025. CDS, RAP, správanie a služby pre moderné aplikácie.
12. [SAP HANA 2.0 Administration](https://www.sap-press.com/sap-hana-20-administration_5287/) - Mark Mergaerts, Bert Vanstechelman, 2022. Správa databázy SAP HANA 2.0, monitoring, dostupnosť a prevádzka.

Odkazy smerujú na stránky vydavateľstva SAP PRESS. Knihy o ECC pokrývajú klasické SAP ERP, knihy o S/4HANA jeho novšiu generáciu; nejde o bezplatnú distribúciu ich obsahu.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
