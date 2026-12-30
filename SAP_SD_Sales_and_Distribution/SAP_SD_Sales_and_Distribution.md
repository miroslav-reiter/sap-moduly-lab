# 🛒 SAP SD - Sales and Distribution

**SAP SD (Sales and Distribution)** je modul, respektíve funkčná oblasť SAP ERP (SAP ECC) a SAP S/4HANA slúžiaca na predaj, spracovanie zákazníckych objednávok, distribúciu, expedíciu a fakturáciu. V súčasnej terminológii SAP S/4HANA sa používa aj označenie **Sales** a oblasť **Sales Execution and Order Management**.

SD prepája obchodnú ponuku a záväzok voči zákazníkovi so schopnosťou podniku dodať tovar alebo službu za správnu cenu a v dohodnutom termíne. Obchodník eviduje objednávku, logistika spracúva dodávku a výdaj a účtovníctvo zaznamenáva pohľadávku a následnú úhradu.

[⬅️ Prehľad SAP Moduly Lab](../README.md) | [📦 SAP MM - nákup a zásoby](../SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) | [🏭 SAP PP - výroba](../SAP_PP_Production_Planning/SAP_PP_Production_Planning.md)

📚 [SAP Learning - Exploring SAP S/4HANA Sales Essentials](https://learning.sap.com/courses/exploring-sap-s-4hana-sales-essentials)

> [!IMPORTANT]
> Všetky cvičenia využívajú testovacie dáta. Repozitár neposkytuje server, prístupové údaje ani licenciu SAP. Predajné, dodacie a účtovné doklady vytvárajte výhradne v autorizovanom výukovom prostredí. Nevytvárajte skutočné objednávky, faktúry alebo logistické výdaje pre reálnych zákazníkov v rámci cvičenia.

## 📌 Na čo sa používa SAP SD

- 📞 **Spracovanie predpredajných aktivít** - dopyty a cenové ponuky
- 🧾 **Sales Order Management** - zákaznícke objednávky, položky a potvrdené termíny
- 🏷️ **Pricing (tvorba ceny)** - ceny, zľavy, príplatky, dane a obchodné podmienky
- 📦 **Availability Check (ATP)** - posúdenie dostupnosti množstva a termínu
- 🚚 **Shipping (expedícia)** - odchádzajúce dodávky, vychystanie, balenie a výdaj
- 💰 **Billing (fakturácia)** - faktúry, dobropisy, vrubopisy a korekcie v integrácii s FI
- 🔁 **Returns (vrátenie tovaru)** - dôvody, spätná logistika a finančná náprava
- 📊 **Riadenie toku dokladov a výkonnosti** - otvorené objednávky, oneskorenia, vyfakturované plnenia

SAP SD nie je totožný s CRM. CRM môže zachytávať obchodné príležitosti a kontakty ešte pred objednávkou; SD zabezpečuje najmä podnikový transakčný proces predaja a distribúcie. Pri integrácii s SAP Sales Cloud možno prenášať relevantné údaje medzi obchodným a ERP prostredím.

## 🛍️ Základné predajné scenáre

| Scenár | Princíp | Príklad |
|---|---|---|
| 📦 Sell from Stock | Objednávku pokryje existujúca alebo doplnená skladová zásoba | Predaj štandardného dielu |
| 🏭 Make-to-Order | Objednávka je východiskom konkrétneho výrobného procesu podľa stratégie plánovania | Výroba na mieru |
| 🚚 Third-party Sales | Dodávateľ sa podieľa na plnení objednávky adresovanej zákazníkovi | Priama dodávka od partnera |
| 🛠️ Service Sales | Predmetom predaja je služba; logistické a fakturačné pravidlá sa líšia | Konzultácia, servis |
| 🏢 Intercompany Sales | Na predaji a dodaní sa podieľajú rôzne spoločnosti skupiny | Centrálny predaj a dodávka z inej spoločnosti |

Scenáre majú rozdielne predpoklady, toky dokladov a pravidlá fakturácie. Nie každý predaj zahŕňa štandardný skladový výdaj 601. Pri implementácii sa vychádza z konkrétneho obchodného procesu.

## 🏢 Organizačná štruktúra SAP SD

| Jednotka | Účel | Testovací príklad |
|---|---|---|
| 🌐 **Client (Mandant)** | Logicky samostatné systémové prostredie | 100 |
| 🏢 **Company Code (Účtovný okruh)** | Účtovná jednotka predávajúcej spoločnosti | 1000 |
| 🛒 **Sales Organization (Predajná organizácia)** | Zodpovedá za predajné podmienky; je priradená k účtovnému okruhu | 1000 |
| 🚚 **Distribution Channel (Distribučný kanál)** | Ako sa tovar alebo služba dostane na trh | 10 - veľkoobchod |
| 🧩 **Division (Divízia)** | Členenie predaja podľa sortimentu alebo podnikovej oblasti | 00 |
| 🧭 **Sales Area (Predajná oblasť)** | Kombinácia predajnej organizácie, distribučného kanála a divízie | 1000 / 10 / 00 |
| 🏭 **Delivering Plant (Dodávajúci závod)** | Závod, ktorý zabezpečí plnenie | 1100 |
| 📦 **Storage Location (Skladové miesto)** | Množstevné členenie zásob v závode | FG01 |
| 🚛 **Shipping Point (Expedičné miesto)** | Zodpovednosť za proces expedície | SP01 |
| 👥 **Sales Office / Sales Group** | Regionálne alebo tímové členenie predajnej zodpovednosti | OFFICE1 / TEAM1 |

Predajná oblasť nie je štvrtou samostatnou organizačnou jednotkou v hierarchii. Vzniká kombináciou troch už definovaných jednotiek, ktoré sa používajú pri spracovaní objednávok a predajných dát. Predajná organizácia a kanál tvoria distribučný reťazec. Dodávajúci závod musí byť k relevantnej kombinácii vhodne priradený a môže patriť aj k odlišnému účtovnému okruhu v procese intercompany.

```mermaid
flowchart TD
    C["🌐 Mandant 100"] --> CC["🏢 Účtovný okruh 1000"]
    CC --> SO["🛒 Predajná organizácia 1000"]
    DC["🚚 Kanál 10"] --> AREA["🧭 Sales Area 1000/10/00"]
    DV["🧩 Divízia 00"] --> AREA
    SO --> AREA
    CC --> P["🏭 Závod 1100"]
    P --> SL["📦 FG01"]
    P -.-> SP["🚛 Expedičné miesto SP01"]
    AREA -.-> P
    classDef structure fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef control fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class C,CC,SO,DC,DV,P,SL structure;
    class AREA,SP control;
```

Prerušovaná väzba znázorňuje relevantné priradenie pri predaji; skutočná podniková štruktúra môže zahŕňať viac závodov a predajných organizácií.

📚 [SAP Learning - Using Organizational Units and Master Data in SAP S/4HANA Sales](https://learning.sap.com/courses/executing-basic-erp-processes-with-sap-s-4hana/using-organizational-units-and-master-data-in-sap-s-4hana-sales)

## 🧩 Kmeňové dáta SD

| Kmeňový objekt | Účel | Čo preveriť |
|---|---|---|
| 👤 **Customer / Business Partner** | Oprávnený zákazník a jeho predajné a finančné údaje | Sales Area, účtovný okruh, platobné a dodacie podmienky, blokovanie |
| 📦 **Material Master / Product Master** | Identifikácia výrobku alebo služby | Predajné pohľady, distribučný reťazec, závod, jednotka predaja, tax classification |
| 🏷️ **Condition Records** | Pravidlá cien, zliav, prepravných príplatkov alebo dane | Platnosť, mena, cenová jednotka, relevantné kombinácie údajov |
| 🤝 **Customer-Material Info Record** | Väzba zákazníka a materiálu vrátane zákazníckeho označenia | Číslo výrobku podľa zákazníka, správne predajné údaje |
| 🧭 **Partner Functions** | Roly obchodných partnerov v doklade | Sold-to, Ship-to, Bill-to, Payer |
| 📤 **Output Data** | Spôsob odovzdania relevantných obchodných dokladov | Príjemca, komunikačný kanál, šablóna, pravidlá výstupu |

### 👤 Business Partner a partnerské funkcie

V klasickom ECC sa zákazník spravoval prostredníctvom zákazníckeho kmeňa. V SAP S/4HANA je Business Partner vedúcim objektom a Customer/Vendor Integration (CVI) synchronizuje obchodné a účtovné údaje. Rola **FLCU00** zahŕňa údaje FI zákazníka, **FLCU01** údaje relevantné pre predaj.

| Partner | Praktická úloha |
|---|---|
| 🛒 **Sold-to Party** | Objednávajúci zákazník |
| 🚚 **Ship-to Party** | Príjemca dodávky |
| 🧾 **Bill-to Party** | Príjemca faktúry |
| 💰 **Payer** | Subjekt zodpovedný za úhradu |

Roly môžu patriť jednej alebo rozdielnym organizáciám. Napríklad spoločnosť objednáva vybavenie v centrále, dodávka smeruje do pobočky a faktúru uhrádza finančné oddelenie. Pri nesprávnom partnerovi môže byť dodávka odoslaná na nesprávnu adresu alebo faktúra nebude zodpovedať dohodnutému procesu.

📚 [SAP Learning - Working with Business Partners](https://learning.sap.com/courses/functions-innovations-in-sap-s-4hana-sales/working-with-business-partners_a6b68cce-1d88-41a5-b2c4-513775c98be6) | [SAP Learning - Using Master Data in Sales](https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/using-master-data-in-sales_a0aa80d2-c28a-4159-95fb-e7669b21f282)

## 🔄 Order-to-Cash (O2C) - od objednávky po úhradu

Nasleduje zjednodušený scenár predaja zo skladu (Sell from Stock). Predaj služieb, zákazková výroba, treťostranné plnenie, zálohová fakturácia alebo intercompany môžu vyžadovať odlišné doklady a následnosť.

```mermaid
flowchart TD
    A["📞 Dopyt alebo cenová ponuka"] --> B["🧾 Predajná objednávka"]
    B --> C["🏷️ Cena, partneri a ATP"]
    C --> D{"Potvrdený termín a množstvo?"}
    D -->|"Nie"| E["⚠️ Dohoda o alternatívnom plnení"]
    E --> C
    D -->|"Áno"| F["🚚 Odchádzajúca dodávka"]
    F --> G["📦 Vychystanie, balenie"]
    G --> H["📤 Výdaj tovaru (PGI)"]
    H --> I["💰 Faktúra a FI doklad"]
    I --> J["✅ FI: Prijatá úhrada a vyrovnanie"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033;
    classDef warning fill:#fff0d6,stroke:#a64b00,color:#172033;
    class A,B,C,F,G,H normal;
    class D,E warning;
    class I,J success;
```

### 🧾 Štruktúra predajnej objednávky

| Úroveň | Príklady údajov |
|---|---|
| 📋 Hlavička (Header) | Typ predajného dokladu, Sales Area, partneri, mena, dátum a podmienky |
| 📦 Položka (Item) | Materiál alebo služba, objednané množstvo, cena, závod, kategória položky |
| 📆 Rozvrhový riadok (Schedule Line) | Potvrdené množstvo a dátum, prípadné rozdelenie dodávky |

Typ dokladu riadi typické správanie procesu. Kategória položky a rozvrhového riadka ovplyvňujú obchodné, logistické a ďalšie spracovanie. Ak niektoré povinné údaje chýbajú, môže vzniknúť záznam neúplnosti alebo zablokovanie ďalšieho kroku.

### 🏷️ Cenotvorba - Condition Technique

Cenotvorba využíva podmienky: základnú cenu, zľavy, príplatky, prepravné a dane. Systém ich vyhľadáva na základe relevantných obchodných údajov a následne spracuje podľa cenovej schémy. Dôležitá je platnosť podmienok, mena, cenová jednotka a poradie výpočtu.

```mermaid
flowchart TD
    K["🧾 Sales Area + zákazník + materiál"] --> CT["🏷️ Typ podmienky"]
    CT --> AS["🔎 Prístupová sekvencia"]
    AS --> REC["📋 Platný záznam podmienky"]
    REC --> PR["🧮 Cenová schéma"]
    PR --> NET["💰 Výsledná cena dokladu"]
    classDef a fill:#e7f2ff,stroke:#0969da,color:#172033;
    classDef b fill:#e4f6ed,stroke:#087844,color:#172033;
    class K,CT,AS,REC,PR a;
    class NET b;
```

Schéma znázorňuje zjednodušený princíp. Nie každý typ podmienky potrebuje prístupovú sekvenciu; niektoré podmienky sú manuálne alebo ich systém odvodí inak.

**Testovací výpočet:** 20 KS po 50 EUR = 1 000 EUR. Zľava 10 % zo základu = 100 EUR. Príplatok za prepravu 25 EUR. Modelová čistá suma je 925 EUR (bez dane). V skutočnej cenovej schéme overujeme poradie podmienok, základ výpočtu, zaokrúhľovanie a položkovú alebo hlavičkovú úroveň.

### 📦 ATP - Available-to-Promise

ATP posudzuje, aké množstvo možno v príslušnom termíne potvrdiť. Nejde iba o zostatok v sklade: kontrolný rozsah môže zahŕňať očakávané zásoby, existujúce potreby a ďalšie pravidlá. Pri nedostatku môže objednávka obsahovať neskorší potvrdený termín alebo menšie potvrdené množstvo.

Rozšírené aATP v S/4HANA ponúka ďalšie scenáre, napríklad Backorder Processing alebo Product Allocation; ich rozsah a licencovanie závisia od edície a verzie. Samotné potvrdenie objednávky neznamená fyzický výdaj tovaru.

📚 [SAP Learning - Explaining Pricing Determination and the Availability Check](https://learning.sap.com/courses/applying-business-processes-in-sap-s-4hana-sales-execution-and-order-management/explaining-pricing-determination-and-the-availability-check_8b3d6a1f-4c9e-4b2d-8f5a-7c3e0d9b2a6f)

### 🚚 Expedícia a výdaj

Odchádzajúca dodávka podľa nastavenia preberá údaje z objednávky, okrem iného príjemcu, dodávajúci závod, expedičné miesto a potvrdené množstvo. Expedícia môže zahŕňať vychystanie, balenie a skladovú koordináciu.

**Post Goods Issue (PGI)** zaznamená fyzický výdaj. Pri štandardnom predaji zo skladu ide typicky o pohyb **601**, ktorý aktualizuje zásobu a pri oceňovanom materiáli vytvorí relevantný účtovný účinok. Zrušenie výdaja vyžaduje autorizovaný korekčný postup nad správnym pôvodným dokladom, nie vytvorenie druhej dodávky.

### 💰 Fakturácia a finančný účinok

Fakturácia môže nadväzovať na odchádzajúcu dodávku alebo na objednávku podľa typu položky a procesu. Faktúra SD sa pri úspešnej integrácii prenesie do finančného účtovníctva. FI následne spravuje pohľadávku voči zákazníkovi a jej úhradu.

| Udalosť | Má dať (Debit) | Dal (Credit) |
|---|---|---|
| Výdaj oceňovaného tovaru | Náklady na predaný tovar (COGS) | Zásoby |
| Faktúra bez dane v modelovom príklade | Pohľadávka voči zákazníkovi | Výnosy |
| Úhrada | Bankový účet | Pohľadávka voči zákazníkovi |

Skutočné účty, dane, meny, zaokrúhľovanie a výsledková integrácia závisia od konfigurácie. Faktúra nie je sama o sebe potvrdením prijatej platby. Doklady sa kontrolujú napríklad cez document flow.

📚 [SAP Learning - Understanding Sales and Distribution Integration](https://learning.sap.com/courses/configuring-additional-settings-in-financial-accounting-in-sap-s-4hana/understanding-sales-and-distribution-integration) | [SAP Learning - Processing Delivery, Goods Issue and Billing](https://learning.sap.com/courses/applying-business-processes-in-sap-s-4hana-sales-execution-and-order-management/processing-delivery-goods-issue-and-billing-in-sell-from-stock_1f5c7b3d-8a2e-4c9f-9b4d-3e6a1f8c2d0b)

### 🔁 Vrátenie tovaru a korekcie

Vrátenie tovaru môže zahŕňať objednávku vrátenia, prijatie vráteného tovaru, posúdenie jeho stavu a finančnú korekciu. Pracovný tok závisí od dôvodu vrátenia, zmluvných podmienok a typu scenára. Dobropis, storno faktúry a vrátenie tovaru nie sú totožné kroky. Ak zákazník reklamuje poškodenie dielu, najprv identifikujeme pôvodnú objednávku, faktúru, množstvo a oprávnený dôvod nápravy.

## ⌨️ Najpodstatnejšie transakcie SAP SD

> [!NOTE]
> Klasický SAP GUI prehľad sa vzťahuje predovšetkým na SAP ECC a SAP S/4HANA On-Premise alebo Private Edition. Public Edition používa priradené Fiori aplikácie a podporované GUI aplikácie podľa role. Zoznam nižšie neznamená, že každý kód je povolený v každej edícii.

🟢 Zobrazenie | 🟠 Zmena, spracovanie alebo stornovanie | 🔵 Vytvorenie alebo zápis

### 🧩 Kmeňové a obchodné dáta

| Transakcia | Úloha |
|---|---|
| 🟠 `BP` | Správa Business Partnera a rolí zákazníka (S/4HANA) |
| 🟢 `MM03` | Zobrazenie kmeňa materiálu vrátane predajných pohľadov |
| 🔵 `VK11` / 🟠 `VK12` / 🟢 `VK13` | Vytvorenie, zmena a zobrazenie cenových podmienok |
| 🔵 `VA01` / 🟠 `VA02` / 🟢 `VA03` | Vytvorenie, zmena a zobrazenie predajnej objednávky |
| 🟢 `VA05` | Zoznam predajných objednávok |

### 🚚 Dodávka a fakturácia

| Transakcia | Úloha |
|---|---|
| 🔵 `VL01N` | Vytvorenie odchádzajúcej dodávky s referenciou na objednávku |
| 🟠 `VL02N` | Zmena odchádzajúcej dodávky; oprávnené logistické spracovanie vrátane výdaja podľa procesu |
| 🟢 `VL03N` | Zobrazenie odchádzajúcej dodávky |
| 🔵 `VF01` | Vytvorenie fakturačného dokladu |
| 🟠 `VF02` / 🟢 `VF03` | Zmena a zobrazenie fakturačného dokladu |
| 🟢 `VF05` | Zoznam fakturačných dokladov |
| 🟠 `VFX3` | Spracovanie fakturačných dokladov blokovaných pre prenos do účtovníctva, ak je transakcia dostupná |
| 🟢 `MMBE` | Prehľad zásob materiálu na diagnostiku dostupnosti (MM) |

Kódy sú podložené [SAP Help - Characteristic Values in Application Documents](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9905622a5c1f49ba84e9076fc83a9c2c/028f6754e90d8c4ce10000000a4450e5.html), [SAP Help - Create Outbound Delivery](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c7894a248ca14f74aca67f97528e5ad7/70f7e785318a4adcb5d7307d08c0ba11.html), [SAP Help - VC Pricing Conditions](https://help.sap.com/docs/SUPPORT_CONTENT/varconf/3363506118.html) a [SAP Learning - Sales Order Integration](https://learning.sap.com/courses/profitability-analysis-in-sap-s-4hana/analyzing-the-integration-with-sales-order-management).

### 🖥️ SAP GUI a SAP Fiori

| Činnosť | SAP GUI | Príklad SAP Fiori |
|---|---|---|
| 👤 Business Partner | `BP` | Maintain Business Partner |
| 🧾 Predajná objednávka | `VA01`, `VA03` | Manage Sales Orders (F1873), Create Sales Orders - VA01 |
| 🚚 Vytvorenie dodávky | `VL01N` | Create Outbound Deliveries - From Sales Orders (F0869A) |
| 💰 Fakturácia | `VF01`, `VF03` | Create Billing Documents (F0798), Manage Billing Documents (F0797) |
| 🔍 Návrat tovaru | Doklady podľa scenára | Manage Customer Returns (F1708) |

Podpora príkladov aplikácií a používateľských rolí: [SAP Best Practices - Sales Order Processing for Sales Kits (31Q)](https://help.sap.com/docs/s4hana-cloud-best-practices/sales-order-processing-for-sales-kits-31q-jp/overview-table?locale=en-US&state=PRODUCTION&version=2608), [SAP Best Practices - From Planning to Fulfillment (6AA)](https://help.sap.com/docs/s4hana-cloud-best-practices/from-planning-to-fulfillment-consumer-products-6aa-mx/overview-table?locale=en-US&state=PRODUCTION&version=2608). V reálnom systéme vyhľadajte presnú edíciu v [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/).

### 🔎 Hlavné rozdiely ECC a S/4HANA

| Oblasť | SAP ERP / ECC | SAP S/4HANA |
|---|---|---|
| 👤 Zákazník | Klasický zákaznícky kmeň | Business Partner a CVI |
| 🖥️ Rozhranie | Klasické SAP GUI transakcie | Fiori a podľa edície aj súvisiace GUI transakcie |
| 📦 Dostupnosť | Klasická ATP kontrola | ATP a podľa rozsahu aj rozšírené aATP |
| 🧾 Spracovanie dokladov | Klasické dokumenty a zoznamy | Fiori monitorovanie objednávok a toku spracovania |
| 📊 Vyhodnotenie | Klasické reporty | Integrovaná analytika a aplikácie podľa role |
| 📤 Výstup dokladov | Klasické pravidlá správy výstupov | Dostupné mechanizmy výstupu podľa aplikácie, edície a konfigurácie |

## 🔗 Integrácia SAP SD

| Modul | Prepojenie |
|---|---|
| 📦 MM | Dostupnosť a výdaj zásob, prípadne obstarávanie na objednávku |
| 🏭 PP | Dopyt z objednávky môže ovplyvniť výrobný plán, napríklad Make-to-Order |
| 💰 FI | Fakturačné doklady a evidencia pohľadávok, úhrady a vyrovnanie |
| 📊 CO | Tržby, náklady predaja a analýza ziskovosti |
| ✅ QM | Reklamácie, kontrola kvality alebo spracovanie vrátenia podľa procesu |
| 🚚 EWM / TM | Vychystanie, expedícia, sklad a plánovanie dopravy |

## 🧑‍💼 Čo robí SAP SD konzultant

1. Analyzuje predajný, expedičný, fakturačný a reklamačný proces a navrhuje budúci SAP model.
2. Pripravuje návrh predajných organizácií, kanálov, divízií, dokumentov a ich nadväznosti.
3. Definuje požiadavky k zákazníkom, partnerom, materiálovým kmeňovým dátam a cenovým podmienkam.
4. Spolu s vlastníkmi procesov nastavuje cenotvorbu, typy dokladov, blokovania a pravidlá ich spracovania.
5. Preveruje dostupnosť materiálu, termíny a integráciu medzi SD, MM, PP, EWM a FI/CO.
6. V konfigurácii a výukovom prostredí testuje bežné scenáre aj výnimky.
7. Pripravuje funkčné špecifikácie, dokumentáciu, testovacie scenáre a akceptačné kritériá.
8. Analyzuje incidenty pomocou toku dokladov, logiky podmienok a chybových hlásení, nie obchádzaním zodpovedností či blokovaní.

## 🧪 Praktické cvičenia s kontrolou výsledkov

### Cvičenie 1 - štandardný predaj zo skladu

| Vstup | Testovacia hodnota |
|---|---|
| Zákazník | LAB-CUST-01 |
| Predajná oblasť | 1000 / 10 / 00 |
| Materiál | LAB-FG-100 |
| Závod / sklad | 1100 / FG01 |
| Dostupná zásoba | 35 KS |
| Objednané množstvo | 20 KS |
| Jednotková cena | 50 EUR |
| Zľava | 10 % zo základnej ceny |
| Dopravný príplatok | 25 EUR na dodávku v modelovej kalkulácii |

1. Zobrazte kmeň zákazníka a materiálu. Skontrolujte predajnú oblasť, dodávajúci závod a relevantné partnerstvo.
2. Preverte dostupnosť a cenové podmienky (`MMBE`, `VK13`).
3. V oprávnenom laboratóriu pripravte predajnú objednávku (`VA01`) a zaznamenajte potvrdené množstvo a cenu.
4. Skontrolujte existujúcu alebo autorizovane vytvorenú dodávku a výdaj materiálu.
5. Preverte faktúru, účtovný doklad a document flow v príslušných aplikáciách.
6. Zdokumentujte čísla testovacích dokladov a rozdiely oproti očakávaniu.

**Kontrolný výsledok:** 1 000 EUR základná cena, 100 EUR zľava, 25 EUR príplatok, 925 EUR čistá suma bez dane. Po výdaji 20 KS zostane 15 KS. Fyzický sklad sa nemení už vytvorením objednávky. Pohľadávka vznikne po úspešnom prenose faktúry do FI.

### Cvičenie 2 - nedostatočná dostupnosť

Predajca požaduje 40 KS na deň D, voľná zásoba je 25 KS a potvrdený príjem ďalších 20 KS má prísť na D+3. V modelovom výpočte predpokladáme žiadne ďalšie potreby, rezervácie ani bezpečnostnú zásobu.

**Kontrolný výsledok:** 25 KS je v zadanom dni potenciálne dostupných, pri príchode ďalších 20 KS možno pokryť zvyšných 15 KS. Skutočná ATP kontrola musí preveriť termíny, rozsah a pravidlá. Obchodník navrhne čiastočnú dodávku alebo nový termín a potvrdí ho so zákazníkom podľa oprávneného procesu.

### Cvičenie 3 - nesprávna zľava a obdobie platnosti

Zákazník má dohodnutú zľavu 7 %, ale objednávka ukazuje 5 %. Základná cena je 2 000 EUR bez dane. Vyhľadajte možné príčiny a vypočítajte rozdiel.

**Kontrolný výsledok:** Cena po 7 % zľave je 1 860 EUR, po 5 % zľave 1 900 EUR; rozdiel je 40 EUR. Skontrolujte platnosť záznamu, cenový dátum, predajnú oblasť a relevantnú cenovú schému. Nezadajte neoprávnenú manuálnu zľavu len preto, aby objednávka súhlasila.

### Cvičenie 4 - čiastočné vrátenie

Zákazník zakúpil 20 KS materiálu a vrátil 3 KS pre poškodenie. Dohodnutá čistá cena výrobku po zľave je 45 EUR/KS; dopravný príplatok má samostatné podmienky.

**Kontrolný výsledok:** Čistá hodnota troch vracaných kusov je 135 EUR. Nárok na vrátenie dopravy, dane a podmienky sa overujú samostatne. Skontrolujte pôvodnú objednávku, dodávku, faktúru, dôvod vrátenia a následný schvaľovací proces. Vrátený materiál sa nesmie automaticky zaradiť medzi voľne použiteľné zásoby bez príslušnej kontroly.

### Cvičenie 5 - neúplný tok dokladov

Pri existujúcej testovacej objednávke vidíte potvrdené množstvo 30 KS, dodávku 30 KS, výdaj 20 KS a zatiaľ žiadnu faktúru. Zistite, ktorý krok chýba a ktoré stavy musíte preveriť.

**Kontrolný výsledok:** Porovnajte dodané/potvrdené množstvá, stav vychystania a výdaja, existujúce blokovania a fakturačnú relevanciu položky. Pri čiastočnom plnení nemožno bez kontroly fakturovať celých 30 KS. Očakávaný postup závisí od položky a schémy fakturácie. Zdokumentujte problém a vlastníka jeho nápravy.

## ⚠️ Najčastejšie chyby a diagnostika

| Symptóm | Čo skontrolovať | Bezpečný ďalší krok |
|---|---|---|
| Nemožno vybrať zákazníka | Správna rola BP, Sales Area, blokovanie | Doplňte požiadavku na správcu kmeňových dát |
| Materiál nie je dostupný na predaj | Rozšírenie materiálu, distribučný reťazec, závod a status | Overte predajné a logistické údaje |
| Systém navrhne nesprávnu cenu | Platnosť podmienok, mena, cenová jednotka, cenový dátum | Porovnajte podmienky a cenovú analýzu |
| Potvrdenie ATP je nižšie než požadované množstvo | Zásoby, príjmy, potreby, časový horizont | Dohodnite uskutočniteľný termín |
| Dodávku nemožno vytvoriť | Blokovanie, potvrdené množstvo, termín, expedičné miesto | Opravte konkrétnu príčinu podľa vlastníka procesu |
| Neúspešný výdaj | Vychystanie, zásoba, jednotky, sériové čísla, obdobie | Preverte dodávku a chybové hlásenie |
| Faktúra neprenesená do FI | Blokovanie, určenie účtu, účtovné obdobie, partneri | Koordinujte nápravu s FI |
| Nesprávny príjemca faktúry alebo tovaru | Partnerské funkcie a adresy | Pred korekciou overte dohodu a pôvodný doklad |

## ✅ Kontrolný zoznam konzultanta

- [ ] Správna Sales Area, materiál, zákazník a partneri v doklade
- [ ] Platná a úplná cenotvorba, mena a cena za jednotku
- [ ] Požadovaný a skutočne potvrdený termín a množstvo
- [ ] Priradenie závodu, skladu a expedičného miesta
- [ ] Súlad objednávky, dodávky a finančných dokladov v toku
- [ ] Očakávaný pohyb zásoby a účtovný dopad v testovacom prostredí
- [ ] Dokumentované akceptačné testy pre štandardný aj negatívny scenár
- [ ] Jasné roly a zodpovednosti za udalosti, blokovania a nápravu

## 🖥️ Ukážky systémov SAP ECC a SAP HANA

Snímky pochádzajú z verejných vzdelávacích lekcií SAP Learning pre SAP S/4HANA Cloud Public Edition. Zobrazujú SAP Fiori, nie rozhranie klasického SAP ECC; dostupnosť aplikácií a zobrazenie závisia od konkrétnej edície, verzie, roly a konfigurácie.

### 🛒 Manage Sales Orders

![Manage Sales Orders - ukážka rozhrania SAP Fiori](https://learning.sap.com/service/media/topic/e3c7b600-44de-47d4-8256-683553abdd72/S4C62_2608_en-US_media/S4C62_2608_en-US_images/Manage_Sales_Orders_App_001.png)

Zoznam predajných zákaziek zobrazuje odberateľa, referenciu, požadovaný termín, stav a netto hodnotu. Konzultant sleduje otvorené dokumenty a príčiny blokácií.

*Zdroj: [oficiálna lekcia SAP Learning](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-sales-advanced-business-processes/sales-order-processing-with-invoice-list-and-collective-billing-bkz-_f2edf72d-9d99-476f-ab9b-e49d12d5b918) | [Originál snímky](https://learning.sap.com/service/media/topic/e3c7b600-44de-47d4-8256-683553abdd72/S4C62_2608_en-US_media/S4C62_2608_en-US_images/Manage_Sales_Orders_App_001.png).*

### 🚚 Create Outbound Deliveries

![Create Outbound Deliveries - ukážka rozhrania SAP Fiori](https://learning.sap.com/service/media/topic/fec22a46-8a7a-47f9-a208-6ab60274957b/S4C62_2608_en-US_media/S4C62_2608_en-US_images/Create_Outbound_Deliveries_001.png)

Zoznam dokladov pripravených na vyskladnenie ukazuje plánovacie termíny, expedíciu, dátum výdaja a hmotnosť. Pred vytvorením dodávky skontrolujte dostupnosť a expedičné údaje.

*Zdroj: [oficiálna lekcia SAP Learning](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-sales-advanced-business-processes/sales-order-processing-with-invoice-list-and-collective-billing-bkz-_f2edf72d-9d99-476f-ab9b-e49d12d5b918) | [Originál snímky](https://learning.sap.com/service/media/topic/fec22a46-8a7a-47f9-a208-6ab60274957b/S4C62_2608_en-US_media/S4C62_2608_en-US_images/Create_Outbound_Deliveries_001.png).*

### 🧾 Create Billing Documents

![Create Billing Documents - ukážka rozhrania SAP Fiori](https://learning.sap.com/service/media/topic/a517e280-1dc2-4da0-a4b2-106c234b5365/S4C62_2608_en-US_media/S4C62_2608_en-US_images/Create_Billing_Documents_001.png)

Zoznam dokumentov pripravených na fakturáciu ukazuje typ dokladu, odberateľa, fakturačný dátum a hodnotu. Sledujte väzbu na predajnú zákazku a dodávku pred vystavením faktúry.

*Zdroj: [oficiálna lekcia SAP Learning](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-sales-advanced-business-processes/sales-order-processing-with-invoice-list-and-collective-billing-bkz-_f2edf72d-9d99-476f-ab9b-e49d12d5b918) | [Originál snímky](https://learning.sap.com/service/media/topic/a517e280-1dc2-4da0-a4b2-106c234b5365/S4C62_2608_en-US_media/S4C62_2608_en-US_images/Create_Billing_Documents_001.png).*

© 2026 SAP SE or an SAP affiliate company. All rights reserved. SAP, SAP S/4HANA, SAP Fiori a Joule sú označenia SAP SE. Tento nezávislý vzdelávací materiál nie je sponzorovaný ani schválený SAP. [Pravidlá používania materiálov SAP](https://www.sap.com/about/legal/copyright.html).

## 📚 Oficiálne zdroje

1. [SAP Learning - Exploring SAP S/4HANA Sales Essentials](https://learning.sap.com/courses/exploring-sap-s-4hana-sales-essentials)
2. [SAP Learning - Identifying Organizational Units in SAP S/4HANA Sales](https://learning.sap.com/courses/exploring-sap-s-4hana-sales-essentials/identifying-organizational-units-in-sap-s-4hana-sales_ddb48d1e-1f57-46bd-8d13-d8e4ef6d0560)
3. [SAP Learning - Using Master Data in Sales](https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/using-master-data-in-sales_a0aa80d2-c28a-4159-95fb-e7669b21f282)
4. [SAP Learning - Working with Business Partners](https://learning.sap.com/courses/functions-innovations-in-sap-s-4hana-sales/working-with-business-partners_a6b68cce-1d88-41a5-b2c4-513775c98be6)
5. [SAP Learning - Executing Sales Order Management](https://learning.sap.com/courses/exploring-sap-s-4hana-sales-essentials/executing-sales-order-management_cad9dfbe-bafc-4ed9-ac2e-6fd8422430e4)
6. [SAP Learning - Pricing Determination and Availability Check](https://learning.sap.com/courses/applying-business-processes-in-sap-s-4hana-sales-execution-and-order-management/explaining-pricing-determination-and-the-availability-check_8b3d6a1f-4c9e-4b2d-8f5a-7c3e0d9b2a6f)
7. [SAP Learning - Delivery, Goods Issue and Billing in Sell from Stock](https://learning.sap.com/courses/applying-business-processes-in-sap-s-4hana-sales-execution-and-order-management/processing-delivery-goods-issue-and-billing-in-sell-from-stock_1f5c7b3d-8a2e-4c9f-9b4d-3e6a1f8c2d0b)
8. [SAP Learning - Understanding Sales and Distribution Integration](https://learning.sap.com/courses/configuring-additional-settings-in-financial-accounting-in-sap-s-4hana/understanding-sales-and-distribution-integration)
9. [SAP Help - Create Outbound Delivery with Order Reference](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c7894a248ca14f74aca67f97528e5ad7/70f7e785318a4adcb5d7307d08c0ba11.html)
10. [SAP Help - Manage Billing Documents](https://help.sap.com/docs/SAP_S4HANA_CLOUD/a376cd9ea00d476b96f18dea1247e6a5/d2185b549a8c8e4ce10000000a4450e5.html)
11. [SAP Help - Create Billing Documents](https://help.sap.com/docs/SAP_S4HANA_CLOUD/a376cd9ea00d476b96f18dea1247e6a5/7dc3125477a98c24e10000000a4450e5.html)
12. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

## 📖 Odporúčaná odborná literatúra

1. [Sales and Distribution in SAP ERP: Business User Guide](https://www.sap-press.com/sales-and-distribution-in-sap-erp-business-user-guide_4526/) - každodenné spracovanie predaja a logistiky v klasickom ECC.
2. [Configuring Sales and Distribution in SAP ERP](https://www.sap-press.com/configuring-sales-and-distribution-in-sap-erp_3903/) - konfigurácia ECC, objednávok, cien a distribúcie.
3. [Sales and Distribution with SAP S/4HANA: Business User Guide](https://www.sap-press.com/sales-and-distribution-with-sap-s4hana-business-user-guide_5263/) - James Olcott a Jon Simmonds, používateľské postupy v modernom ERP.
4. [Integrating Sales and Distribution in SAP S/4HANA](https://www.sap-press.com/integrating-sales-and-distribution-in-sap-s4hana_5592/) - Kartik Dua, integrácia s ostatnými oblasťami, dostupnosť a logistika.

Knihy sú platené materiály; odkazy vedú na vydavateľa, nie na distribúciu ich obsahu.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

Materiál je nezávislá študijná príručka. SAP a SAP S/4HANA sú označenia spoločnosti SAP SE. Diagramy a testovacie príklady sú vlastné študijné pomôcky, nie snímky reálnych zákazníckych systémov.
