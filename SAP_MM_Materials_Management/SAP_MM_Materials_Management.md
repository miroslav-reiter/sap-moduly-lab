# 📦 SAP MM - Materials Management

**SAP MM (Materials Management)** je modul, respektíve funkčná oblasť SAP ERP (SAP ECC) a SAP S/4HANA slúžiaca na materiálové hospodárstvo, nákup, evidenciu zásob a logistické overovanie dodávateľských faktúr. V SAP S/4HANA sa príslušné funkcie nachádzajú najmä v oblastiach **Sourcing and Procurement** a **Inventory Management**.

Nákupca rozhoduje o zdroji, podmienkach a termíne nákupu. Skladník zaznamenáva skutočné materiálové pohyby. Účtovník kontroluje záväzky a platby. SAP tieto činnosti prepája v spoločnom toku dokladov, aby firma vedela, čo objednala, čo prijala, čo ešte očakáva a za čo má dodávateľovi zaplatiť.

[⬅️ Prehľad SAP Moduly Lab](../README.md) | [🏭 SAP PP - výroba](../SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) | [🛒 SAP SD - predaj](../SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution.md)

📚 [SAP Learning - Business Processes in SAP S/4HANA Sourcing and Procurement](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement)

> [!IMPORTANT]
> Pre výpočty a úlohy používame testovacie dáta. Repozitár neposkytuje SAP ERP server ani jeho licenciu. Zmeny, schválenia, materiálové a účtovné zápisy vykonávajte iba v autorizovanom výukovom prostredí s pridelenými testovacími rolami. V produkcii začnite zobrazovaním relevantných dokladov. Nepoužívajte bankové údaje skutočných dodávateľov.

## 📌 Na čo sa používa SAP MM

- 🛍️ **Obstarávanie** materiálov a služieb pre výrobu, predaj a internú spotrebu
- 🧾 **Nákupné požiadavky (PR)** a ich schvaľovanie
- 📋 **Výber zdroja a dodávateľa**, nákupné podmienky a rámcové dohody
- 🛒 **Nákupné objednávky (PO)**, ich potvrdenia, termíny a sledovanie plnenia
- 🚚 **Príjem, výdaj, presuny a inventúra zásob** na úrovni závodov a skladových miest
- 🔍 **Logistické overovanie faktúr** oproti objednávkam a prijatému plneniu
- 📊 **Prehľad dostupnosti, otvorených objednávok, zásob a odchýlok**
- 🔗 **Integrácia s plánovaním výroby (PP), predajom (SD), financiami (FI), controllingom (CO) a kvalitou (QM)**

Samotná nákupná požiadavka je interný návrh. Nákupná objednávka dokumentuje záväzok voči dodávateľovi podľa konkrétnych podmienok. Príjem potvrdzuje materiálový pohyb a faktúra zaznamenáva finančnú požiadavku dodávateľa. Nie sú to zameniteľné doklady.

## 🛍️ Základné scenáre obstarávania

| Scenár | Charakteristika | Doklad alebo kontrola |
|---|---|---|
| 📦 Nákup na sklad | Materiál zvyšuje zásobu závodu | PO, príjem, množstvo a hodnota |
| 🧾 Nákup do priamej spotreby | Materiál či služba priamo slúži nákladovému objektu | Účtovné priradenie, potvrdenie plnenia |
| 🏗️ Subcontracting (Kooperácia) | Dodávateľ vykonáva spracovanie s dohodnutými komponentmi | Komponenty u dodávateľa a príjem výsledku |
| 🤝 Konsignácia | Tovar je u odberateľa, ale do príslušnej udalosti zostáva vlastníctvom dodávateľa | Osobitná zásoba, spotreba a vyúčtovanie podľa dohody |
| 🚚 Stock Transport Order | Zásobovací proces medzi závodmi | Prepravná objednávka, výdaj a príjem |
| 🛠️ Nákup služby | Objednáva sa výkon podľa špecifikácie, nie iba skladová položka | Potvrdenie služby podľa procesu a faktúra |

Pri výbere scénara rozhoduje skutočný účel obstarávania, vlastníctvo zásoby a spôsob účtovného priradenia.

## 🏢 Organizačná štruktúra SAP MM

| Jednotka | Účel | Testovací príklad |
|---|---|---|
| 🌐 **Client (Mandant)** | Logicky oddelené prostredie s vlastnými aplikačnými a kmeňovými dátami | 100 |
| 🏢 **Company Code (Účtovný okruh)** | Účtovná jednotka pre finančné doklady a účtovné výkazy | 1000 |
| 🏭 **Plant (Závod)** | Jednotka logistiky, zásobovania, výroby alebo distribúcie | 1100 |
| 📦 **Storage Location (Skladové miesto)** | Množstevná evidencia materiálov v rámci závodu | RM01 / FG01 |
| 🧾 **Purchasing Organization (Nákupná organizácia)** | Zodpovedá za obstarávanie a nákupné podmienky v priradenom rozsahu | P100 |
| 👥 **Purchasing Group (Nákupná skupina)** | Nákupca alebo skupina nákupcov zodpovedná za určitú agendu | 010 |
| 💰 **Valuation Area (Oceňovacia oblasť)** | Úroveň hodnotového ocenenia materiálu podľa konfigurácie | 1100 |

Jeden závod je priradený k účtovnému okruhu. Nákupná organizácia môže mať rozsah pre jeden či viac závodov alebo fungovať medzi účtovnými okruhmi podľa modelu nastavenia. Nákupná skupina vyjadruje pracovnú zodpovednosť; nie je ďalšou povinnou právnou organizačnou úrovňou pod skladovým miestom.

```mermaid
flowchart TD
    C["🌐 Mandant 100"] --> CC["🏢 Účtovný okruh 1000"]
    CC --> P["🏭 Závod 1100"]
    P --> R["📦 RM01: Suroviny"]
    P --> F["📦 FG01: Hotové výrobky"]
    PO["🧾 Nákupná organizácia P100"] -.-> P
    PG["👥 Nákupná skupina 010"] -.-> PO
    classDef structure fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef purchasing fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class C,CC,P,R,F structure;
    class PO,PG purchasing;
```

Prerušovaná čiara znázorňuje model priradenia alebo zodpovednosti, nie univerzálnu hierarchiu.

📚 [SAP Learning - Identifying Organizational Units in Procurement](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/identifying-the-organizational-units-in-procurement)

## 🧩 Kmeňové dáta (Master Data)

| Kmeňový objekt | Účel | Kontrolné údaje |
|---|---|---|
| 📦 **Material Master / Product Master** | Identifikácia a logistické vlastnosti materiálu | Typ, základná jednotka, závod, skupina nákupu, plánovanie, ocenenie |
| 🤝 **Supplier / Business Partner** | Dodávateľ a jeho nákupné a finančné údaje | Platná rola, nákupná organizácia, účtovný okruh, platobné podmienky |
| 🏷️ **Purchasing Info Record** | Väzba dodávateľ - materiál alebo skupina materiálov | Cena, mena, cenová jednotka, dodacia doba, platnosť |
| 🧭 **Source List (Zoznam zdrojov)** | Zdroje obstarania podľa materiálu, závodu a obdobia | Dátumy platnosti, povolený či blokovaný zdroj |
| ⚖️ **Quota Arrangement** | Rozdelenie obstarávania medzi zdroje podľa pravidiel | Kvóty, platnosť, obstarávané množstvá |
| 📑 **Contract / Scheduling Agreement** | Rámcová dohoda alebo dohoda s dodávkami podľa rozvrhu | Rozsah, termíny, cena, množstvo či hodnota a spotreba dohody |

Kmeň materiálu má všeobecné, závodové, nákupné, účtovné a ďalšie pohľady. Materiál môže existovať na úrovni mandanta, ale ešte nemusí mať údaje v konkrétnom závode. Pri probléme s nákupom preto najprv skontrolujte chýbajúce rozšírenie dát.

### 🤝 Business Partner v SAP S/4HANA

V ECC sa dodávateľ často spravuje pomocou samostatného kmeňa dodávateľa. V S/4HANA je Business Partner vedúcim objektom a Customer/Vendor Integration (CVI) synchronizuje relevantné zákaznícke a dodávateľské údaje. Rola **FLVN00** zastrešuje finančné údaje dodávateľa a **FLVN01** nákupné údaje. Jedna osoba alebo organizácia môže plniť aj zákaznícku rolu.

- Všeobecné údaje: názov, adresa, identifikátory.
- Finančné údaje: účtovný okruh, zúčtovací účet a platobné podmienky.
- Nákupné údaje: nákupná organizácia a relevantné obchodné podmienky.

Migrácia ECC na S/4HANA vyžaduje kontrolu kvality kmeňových dát, mapovania skupín, rolí a číselných rozsahov. Nejde iba o zmenu obrazovky.

📚 [SAP Learning - Maintaining Business Partner Master Data](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/maintaining-business-partner-master-data) | [SAP Learning - Purchasing Info Records](https://learning.sap.com/courses/purchasing-in-sap-s-4hana/working-with-purchasing-info-records-1)

## 🔄 Procure-to-Pay (P2P) - od potreby po platbu

```mermaid
flowchart TD
    A["📈 Potreba materiálu"] --> B["🧾 Nákupná požiadavka"]
    B --> C["🔎 Výber zdroja a schválenie"]
    C --> D["🛒 Nákupná objednávka"]
    D --> E["🚚 Dodávka"]
    E --> F["📦 Príjem materiálu"]
    F --> G["🧮 Overenie faktúry"]
    G --> H{"Súlad dokladov?"}
    H -->|"Nie"| I["⚠️ Analýza odchýlky"]
    I --> G
    H -->|"Áno"| J["💰 FI: Záväzok a platba"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033;
    classDef warning fill:#fff0d6,stroke:#a64b00,color:#172033;
    class A,B,C,D,E,F,G normal;
    class H,I warning;
    class J success;
```

### 📈 Požiadavka, zdroj a objednávka

Nákupná požiadavka môže vzniknúť ručne, pri internom procese alebo ako výsledok materiálového plánovania. Nákupca overí množstvo, termín, typ obstarania, priradenie závodu a zdroj. Následne môže vytvoriť objednávku. Podľa procesu si vyžiada cenovú ponuku alebo použije existujúcu rámcovú dohodu. Objednávku schváli zodpovedná rola podľa hodnoty, pravidiel a pracovného postupu.

Objednávka má hlavičku (dodávateľ, nákupná organizácia, mena), položky (materiál, množstvo, cena, závod) a podľa scenára rozvrhové riadky alebo účtovné priradenie. Schválenie objednávky nie je potvrdenie, že dodávateľ už tovar doručil.

### 📦 Príjem a výdaj materiálu

Pri štandardnom príjme na nákupnú objednávku sa zaeviduje prijaté množstvo. Za bežných podmienok vznikne materiálový doklad a pri oceňovanom pohybe aj relevantný finančný doklad. Stav zásoby závisí od kategórie zásob a kontroly kvality; pri niektorých materiáloch môže príjem putovať do kontrolovanej zásoby. Fyzický príjem a účtovný zápis treba zosúladiť.

| Druh zásoby | Praktický význam |
|---|---|
| 🟢 Unrestricted-use | Zásoba voľne použiteľná podľa pravidiel procesu |
| 🔍 Quality inspection | Zásoba čaká na kontrolu alebo rozhodnutie o použití |
| ⛔ Blocked stock | Zablokovaná zásoba, nie automaticky dostupná na spotrebu |
| 🚚 Stock in transit | Materiál na ceste medzi miestami alebo závodmi podľa typu procesu |
| 🧰 Special stock | Osobitne sledované zásoby, napríklad konsignačné či zákazková zásoba |

Fyzická inventúra porovnáva spočítané a evidované množstvo. Rozdiely sa najprv vyšetrujú, potom oprávnene účtujú podľa procesu. Nejde o ručné prepisovanie evidovanej zásoby.

### ⌨️ Typy materiálových pohybov

| Typ pohybu (štandardný príklad) | Účel |
|---|---|
| 📥 `101` | Príjem na objednávku; podľa kontextu aj na výrobnú zákazku |
| ↩️ `102` | Reverzácia príjmu 101 |
| 🧾 `201` | Výdaj na nákladové stredisko |
| 🏭 `261` | Výdaj komponentu na zákazku |
| ↩️ `262` | Reverzácia pohybu 261 |
| 🏭 `301` | Jednokrokový presun medzi závodmi |
| ↔️ `311` | Jednokrokový presun medzi skladovými miestami |
| 📤 `601` | Výdaj k odchádzajúcej dodávke |
| 📋 `701` / `702` | Typické inventúrne rozdiely vo voľnej zásobe |

Typ pohybu kontroluje obchodný dôvod, množstvá a podľa nastavenia aj účtovné dopady. Reverzácia sa viaže na správny pôvodný doklad a aktuálne účtovné obdobie; nie je to voľný protipohyb.

Zdroj: [SAP Help - Goods Movement Type](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/8b7b5fe73ef54063a2bfcfbe83cebd38.html) a [SAP Help - Supported Movement Types](https://help.sap.com/docs/IRPA_S4HANA/18862e3cddb74ce7ac751f49e568c1e0/a99a1bcb969f4939957469ea7d251e78.html).

### 🧮 Three-way Match a GR/IR

Logistické overenie faktúry porovnáva tri dôkazy: nákupnú objednávku (PO), príjem tovaru (GR) a faktúru (IR). Systém môže podľa nastavenia upozorniť na rozdiely alebo zablokovať platbu. Faktúra bez objednávky alebo časť služieb môže používať iný proces.

Pri jednoduchom oceňovanom nákupe materiálu bez DPH, dodatočných nákladov a cenových odchýlok je typický účtovný účinok:

| Udalosť | Má dať (Debit) | Dal (Credit) |
|---|---|---|
| Príjem | Zásoby | GR/IR zúčtovací účet |
| Faktúra | GR/IR | Záväzok voči dodávateľovi |
| Platba | Záväzok voči dodávateľovi | Bankový účet |

GR/IR je zúčtovací účet na časové zosúladenie príjmov a faktúr. Skutočné účty, účtovné zápisy, dane a cenové rozdiely závisia od konfigurácie, účtovného priradenia a oceňovania. Pri nákupe do priamej spotreby môže vzniknúť náklad namiesto skladovej zásoby.

📚 [SAP Learning - Understanding Purchasing (MM Integration)](https://learning.sap.com/courses/configuring-additional-settings-in-financial-accounting-in-sap-s-4hana/understanding-purchasing-mm-integration) | [SAP Learning - Entering an Invoice](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/entering-an-invoice)

## ⌨️ Najpodstatnejšie transakcie SAP MM

> [!NOTE]
> Klasické SAP GUI transakcie platia najmä pre ECC, S/4HANA On-Premise a Private Edition. Dostupnosť Public Edition a názvy Fiori aplikácií závisia od releasu, business role a aktivovaného rozsahu. Zelená znamená zobrazenie, oranžová zmenu či reverzáciu, modrá vznik dokladu alebo zápis.

### 🧩 Kmeňové dáta a nákup

| Transakcia | Úloha |
|---|---|
| 🔵 `MM01` / 🟠 `MM02` / 🟢 `MM03` | Vytvorenie, zmena a zobrazenie kmeňa materiálu |
| 🟢 `MM04` | Zobrazenie zmien kmeňa materiálu |
| 🟠 `BP` | Správa Business Partnera a rolí (najmä S/4HANA) |
| 🔵 `ME11` / 🟠 `ME12` / 🟢 `ME13` | Vytvorenie, zmena a zobrazenie nákupného informačného záznamu |
| 🔵 `ME51N` / 🟠 `ME52N` / 🟢 `ME53N` | Vytvorenie, zmena a zobrazenie nákupnej požiadavky |
| 🔵 `ME21N` / 🟠 `ME22N` / 🟢 `ME23N` | Vytvorenie, zmena a zobrazenie nákupnej objednávky |

### 📦 Sklady, inventúra a faktúry

| Transakcia | Úloha |
|---|---|
| 🟢 `MMBE` | Prehľad zásob materiálu |
| 🟢 `MB51` | Zoznam materiálových dokladov |
| 🟢 `MB52` | Zobrazenie skladových zásob |
| 🟢 `MD04` | Dynamický prehľad zásob a potrieb |
| 🔵 `MIGO` | Zaúčtovanie materiálových pohybov a následných reverzácií podľa oprávnenia |
| 🔵 `MI01` | Vytvorenie inventúrneho dokladu |
| 🟠 `MI04` | Zadanie výsledku inventúrneho počítania |
| 🔵 `MIRO` | Zadanie a zaúčtovanie prijatej dodávateľskej faktúry podľa procesu |
| 🟢 `MIR4` | Zobrazenie fakturačného dokladu logistiky |
| 🟠 `MR8M` | Storno logistického fakturačného dokladu |

Overenie transakcií: [SAP Help - Material Master Transactions](https://help.sap.com/docs/SUPPORT_CONTENT/ldm/3363506423.html), [SAP Help - Purchasing Info Record](https://help.sap.com/docs/SUPPORT_CONTENT/spmm/3362168709.html), [SAP ERP - Single-Screen Purchasing Transactions](https://help.sap.com/docs/SAP_ERP/967e1c2a6a8c4183b7e07d28e7574445/787db65334e6b54ce10000000a174cb4.html), [SAP Help - Online Invoice Verification](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/8a57feade137489098f59374c06f1e0e/1407b753128eb44ce10000000a174cb4.html), [SAP Help - Inventory Clerk Transactions](https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/sap-transactions-supported-by-inventory-clerk).

### 🖥️ SAP GUI a SAP Fiori

| Činnosť | SAP GUI | Príklad SAP Fiori |
|---|---|---|
| 📦 Kmeň materiálu | `MM03` | Manage Product Master Data |
| 🧾 Nákupná objednávka | `ME23N`, `ME21N` | Manage Purchase Orders (F0842A) |
| 🚚 Príjem | `MIGO` | Post Goods Receipt for Purchasing Document (F0843) |
| 💰 Faktúra | `MIRO` / `MIR4` | Create Supplier Invoice (F0859), Supplier Invoices List (F1060A) |

Overené aplikácie s rolami a očakávanými výsledkami: [SAP Best Practices - Cross-Company Purchasing Organization (2R3)](https://help.sap.com/docs/s4hana-cloud-best-practices/cross-company-purchasing-organization-2r3-cz/overview-table). Aktuálnu podporu overte aj v [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/), nie podľa podobného názvu aplikácie v inej edícii.

### 🔎 Hlavné rozdiely ECC a S/4HANA

| Oblasť | SAP ERP / ECC | SAP S/4HANA |
|---|---|---|
| 🤝 Dodávatelia | Samostatný kmeň dodávateľa | Business Partner a CVI |
| 🖥️ Rozhranie | SAP GUI a klasické transakcie | Fiori a podľa edície vybrané GUI transakcie |
| 📝 Schvaľovanie nákupu | Klasické uvoľňovacie postupy podľa konfigurácie | Flexible Workflow pre podporované doklady; rozsah závisí od edície |
| 🧾 Doklady | Klasická dátová štruktúra a reporty | Zmeny dátového modelu, analytiky a používateľského rozhrania |
| 📊 Analytika | Klasické zoznamy a výbery | Fiori karty, reporty a analytické aplikácie podľa role |

## 🔗 Integrácia SAP MM

| Modul | Prepojenie |
|---|---|
| 🏭 PP | MRP vytvára potreby komponentov; príjem nákupu doplní zásobu a výdaj podporuje výrobu |
| 🛒 SD | Predaj spotrebúva zásoby pri výdaji k dodávke; disponibilita závisí od dostupnej zásoby a potrieb |
| 💰 FI | Účtovné doklady pri relevantnom príjme, faktúre a platbe |
| 📊 CO | Nákladová spotreba, priradenie nákladov a odchýlky |
| ✅ QM | Kontrola kvality príjmu a rozhodnutie o použití zásoby |
| 🚚 EWM | Fyzické skladové procesy, príjem, uskladnenie a výdaj |

## 🧑‍💼 Čo robí SAP MM konzultant

1. Mapuje existujúci nákupný a skladový proces (AS-IS) a navrhuje budúci proces (TO-BE).
2. Spolu s vlastníkmi procesov definuje organizačné jednotky, typy dokladov, schvaľovanie, zdroje a pravidlá potvrdenia.
3. Navrhuje a kontroluje kmeňové dáta, migračné šablóny a zásady ich údržby.
4. Nastavuje relevantné funkcie v povolenom konfiguračnom prostredí a dokumentuje odôvodnenie.
5. Testuje proces P2P aj výnimky: čiastočné prijatie, nesprávny závod, odchýlku faktúry, vrátenie a inventúrny rozdiel.
6. Spolupracuje s konzultantmi PP, SD, FI/CO, QM, technickými kolegami a skladovou logistikou.
7. Pripravuje používateľské návody, podporuje akceptačné testy (UAT), eviduje vady a meria úspešnosť nápravy.
8. Analyzuje príčinu incidentu cez tok dokladov, nie náhodnou zmenou skladových údajov.

## 🧪 Praktické cvičenia s kontrolou výsledkov

Vstupy používajú testovacie identifikátory a modelové ceny bez dane. Účastník samostatne vypočíta výsledok mimo systému a až potom ho porovná s autorizovaným výukovým prostredím.

### Cvičenie 1 - nákup od požiadavky po faktúru

| Vstup | Hodnota |
|---|---|
| Materiál | LAB-RM-100, montážny diel |
| Závod / sklad | 1100 / RM01 |
| Dodávateľ | LAB-SUP-01 |
| Počiatočný stav | 20 KS |
| Objednávka | 100 KS |
| Cena | 12 EUR/KS |
| Prvý príjem | 60 KS |
| Druhý príjem | 40 KS |

1. Zobrazte kmeň materiálu, závod a nákupné údaje (`MM03`).
2. Preverte zdroj a nákupné podmienky.
3. V oprávnenom laboratóriu pripravte požiadavku a objednávku. Dodržte schvaľovanie.
4. Zaúčtujte alebo preskúmajte existujúci prvý a druhý testovací príjem s referenciou na objednávku.
5. Zobrazte históriu objednávky (`ME23N`), doklady a zásobu (`MMBE`).
6. Porovnajte faktúru na 100 KS s objednávkou a príjmami.

**Kontrolný výsledok:** Po prvom príjme je bez ďalších pohybov 80 KS a otvorených 40 KS z objednávky. Po druhom príjme 120 KS a otvorené množstvo 0 KS. Objednaná a vyfakturovaná čistá hodnota je 1 200 EUR. Faktúra na 100 KS musí mať zodpovedajúce plnenie podľa konfigurácie.

### Cvičenie 2 - odchýlka faktúry

Dodávateľ fakturuje 105 KS po 12 EUR napriek objednávke a prijatiu 100 KS. Rozdiel predstavuje 5 KS a 60 EUR. Uveďte doklady, ktoré overíte, rolu na riešenie odchýlky a ďalší krok.

**Kontrolný výsledok:** Faktúra je vecne odlišná od plnenia. Skontrolujte dodacie doklady a nastavenie tolerancií; neobjednávajte ani neúčtujte príjem, ktorý nenastal. Zodpovedná osoba rozhodne o oprave faktúry alebo oprávnenej korekcii pôvodných dokladov.

### Cvičenie 3 - presun a inventúra

Zásoba LAB-RM-100 je v RM01 120 KS, v RM02 10 KS. Presuňte 25 KS z RM01 do RM02 v rámci závodu, v oprávnenom systéme cez vhodný pohyb.

**Kontrolný výsledok:** RM01 = 95 KS, RM02 = 35 KS; celkových 130 KS sa nemení. Pri fyzickom zistení 33 KS v RM02 je rozdiel -2 KS. Najprv kontrolujte neúčtované presuny a jednotky; inventúrny rozdiel spracuje oprávnená osoba.

### Cvičenie 4 - integrácia s PP

Výrobný plán potrebuje 100 KS komponentu; voľne použiteľná zásoba je 65 KS, očakávaný príjem 20 KS pred termínom a bezpečnostná zásoba v tomto príklade 0 KS.

**Kontrolný výsledok:** Zjednodušená nepokrytá potreba k termínu je 15 KS. Skutočný výsledok MRP ešte závisí od dávok, rezervácií, termínov a plánovacích parametrov. Nákupca preverí dodaciu dobu a odovzdá plánovačovi reálny termín.

## ⚠️ Najčastejšie chyby a diagnostika

| Symptóm | Čo skontrolovať | Bezpečný ďalší krok |
|---|---|---|
| Nemožno pridať materiál do objednávky | Závodové rozšírenie, nákupný pohľad, blokovanie | Predložte zodpovednej osobe chýbajúce údaje |
| Cena je neočakávaná | Mena, cenová jednotka, platnosť zdroja, podmienky | Porovnajte príslušný nákupný záznam a doklad |
| Príjem je v inom sklade | Závod, sklad a referenčný PO riadok | Overte pôvodný doklad, nepoužívajte duplicitný príjem |
| Zásoba existuje, no nemožno ju použiť | Typ zásoby, kontrola kvality, rezervácie | Preverte stav zásoby a pravidlá dostupnosti |
| Faktúra je blokovaná | PO, GR, cena, množstvo, tolerancie | Dohodnite opravu s nákupom a účtovníkom |
| GR/IR má zostatok | Chýbajúci príjem/faktúra, čiastočné plnenia, cenové rozdiely | Zosúlaďte tok dokladov, poznačte otvorené položky |
| Skladový rozdiel | Čas počítania, skladové pohyby, jednotky a revízie | Zdokumentujte výsledok fyzickej kontroly |

## ✅ Kontrolný zoznam konzultanta

- [ ] Správny mandant, účtovný okruh, závod, sklad a nákupná organizácia
- [ ] Platný kmeň materiálu, jednotka, dodávateľ a jeho roly
- [ ] Rozsah potreby, cena, mena a termín obstarania
- [ ] Proces schválenia a práva používateľa
- [ ] Množstvá objednávky, čiastočných príjmov a faktúry
- [ ] Očakávaný skladový a finančný účinok v testovacom prostredí
- [ ] Zdokumentované testy vrátane negatívneho scenára a výsledku nápravy

## 🖥️ Ukážky systémov SAP ECC a SAP HANA

Snímky pochádzajú z verejných vzdelávacích lekcií SAP Learning pre SAP S/4HANA Cloud Public Edition. Zobrazujú SAP Fiori, nie rozhranie klasického SAP ECC; dostupnosť aplikácií a zobrazenie závisia od konkrétnej edície, verzie, roly a konfigurácie.

### 🛒 Manage Purchase Orders

![Manage Purchase Orders - ukážka rozhrania SAP Fiori](https://learning.sap.com/service/media/topic/c1ca5800-e42a-4480-847a-08dc42769366/S4C10_2608_en-US_media/S4C10_2608_en-US_images/Manage%20PurchaseOrdersStock.png)

Ukážka spojuje prehľad nákupných objednávok s obrazovkou novej objednávky. Skontrolujte dodávateľa, typ dokumentu, menu, materiál, objednávané množstvo a cenu.

*Zdroj: [oficiálna lekcia SAP Learning](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-sourcing-and-procurement/carrying-out-procurement-of-direct-materials-solution-process-steps_df81d8a6-5c63-4a5e-8074-1b50d0223d2d) | [Originál snímky](https://learning.sap.com/service/media/topic/c1ca5800-e42a-4480-847a-08dc42769366/S4C10_2608_en-US_media/S4C10_2608_en-US_images/Manage%20PurchaseOrdersStock.png).*

### 📦 Post Goods Receipt for Purchasing Document

![Post Goods Receipt for Purchasing Document - ukážka rozhrania SAP Fiori](https://learning.sap.com/service/media/topic/c1ca5800-e42a-4480-847a-08dc42769366/S4C10_2608_en-US_media/S4C10_2608_en-US_images/PostGoodsRStock.png)

Pri príjme tovaru porovnajte otvorené a dodané množstvo, závod, skladové miesto a druh zásoby. Zaúčtovanie predstavuje skutočný skladový pohyb; cvičenia vykonávajte iba v cvičnom prostredí.

*Zdroj: [oficiálna lekcia SAP Learning](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-sourcing-and-procurement/carrying-out-procurement-of-direct-materials-solution-process-steps_df81d8a6-5c63-4a5e-8074-1b50d0223d2d) | [Originál snímky](https://learning.sap.com/service/media/topic/c1ca5800-e42a-4480-847a-08dc42769366/S4C10_2608_en-US_media/S4C10_2608_en-US_images/PostGoodsRStock.png).*

### 🧾 Create Supplier Invoice

![Create Supplier Invoice - ukážka rozhrania SAP Fiori](https://learning.sap.com/service/media/topic/c1ca5800-e42a-4480-847a-08dc42769366/S4C10_2608_en-US_media/S4C10_2608_en-US_images/Create%20SupplierInvoiceStock.png)

Ukážka vytvorenia dodávateľskej faktúry uzatvára nákupný tok. Overte nadväznosť faktúry na objednávku a príjem, množstvo a hodnotu podľa dokladov.

*Zdroj: [oficiálna lekcia SAP Learning](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-sourcing-and-procurement/carrying-out-procurement-of-direct-materials-solution-process-steps_df81d8a6-5c63-4a5e-8074-1b50d0223d2d) | [Originál snímky](https://learning.sap.com/service/media/topic/c1ca5800-e42a-4480-847a-08dc42769366/S4C10_2608_en-US_media/S4C10_2608_en-US_images/Create%20SupplierInvoiceStock.png).*

© 2026 SAP SE or an SAP affiliate company. All rights reserved. SAP, SAP S/4HANA, SAP Fiori a Joule sú označenia SAP SE. Tento nezávislý vzdelávací materiál nie je sponzorovaný ani schválený SAP. [Pravidlá používania materiálov SAP](https://www.sap.com/about/legal/copyright.html).

## 📚 Oficiálne zdroje

1. [SAP Learning - Business Processes in SAP S/4HANA Sourcing and Procurement](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement)
2. [SAP Learning - Organizational Units in Procurement](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/identifying-the-organizational-units-in-procurement)
3. [SAP Learning - Maintaining Business Partner Master Data](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/maintaining-business-partner-master-data)
4. [SAP Learning - Working with Purchasing Info Records](https://learning.sap.com/courses/purchasing-in-sap-s-4hana/working-with-purchasing-info-records-1)
5. [SAP Learning - Running Materials Requirements Planning](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/running-materials-requirements-planning)
6. [SAP Learning - Exploring the Procure-to-Pay Process](https://learning.sap.com/courses/explaining-payables-invoice-processing/exploring-the-procure-to-pay-process_d7a4061e-3d6a-44ff-bab5-e548bc258dfc)
7. [SAP Help - Single-Screen Purchasing Transactions](https://help.sap.com/docs/SAP_ERP/967e1c2a6a8c4183b7e07d28e7574445/787db65334e6b54ce10000000a174cb4.html)
8. [SAP Help - Goods Movement Type](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/8b7b5fe73ef54063a2bfcfbe83cebd38.html)
9. [SAP Help - Reporting in Inventory Management](https://help.sap.com/docs/SAP_ERP/486a00b003484f8e982245cb8d61a3bd/5863bd534f22b44ce10000000a174cb4.html)
10. [SAP Help - Online Invoice Verification](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/8a57feade137489098f59374c06f1e0e/1407b753128eb44ce10000000a174cb4.html)
11. [SAP Help - Post Goods Receipt for Purchasing Document](https://help.sap.com/docs/SAP_S4HANA_CLOUD/32da8359c8ee4e8b8e8c5e15cacba5aa/9ddf815494758c4ce10000000a4450e5.html)
12. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

## 📖 Odporúčaná odborná literatúra

1. [Materials Management with SAP ERP: Functionality and Technical Configuration](https://www.sap-press.com/materials-management-with-sap-erp-functionality-and-technical-configuration_4062/) - klasické MM v ECC, funkcie a technická konfigurácia.
2. [Materials Management with SAP S/4HANA: Business Processes and Configuration](https://www.sap-press.com/materials-management-with-sap-s4hana_5835/) - Jawad Akhtar, moderné MM, obstarávanie, zásoby.
3. [Sourcing and Procurement with SAP S/4HANA](https://www.sap-press.com/sourcing-and-procurement-with-sap-s4hana_5773/) - Justin Ashlock, obstarávanie, nákupné procesy a faktúry.
4. [Integrating Materials Management in SAP S/4HANA](https://www.sap-press.com/integrating-materials-management-in-sap-s4hana_5918/) - integrácia s výrobou, predajom, financiami a skladom.
5. [Introducing the Material Master in SAP S/4HANA](https://www.sap-press.com/introducing-the-material-master-in-sap-s4hana_5288/) - význam kmeňa materiálu v podnikových procesoch.

Knihy sú platené materiály; odkazy vedú na vydavateľa, nie na distribúciu ich obsahu.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

Materiál je nezávislá študijná príručka. SAP a SAP S/4HANA sú označenia spoločnosti SAP SE. Testovacie príklady a diagramy sú vlastné ilustrácie, nie snímky z reálneho zákazníckeho systému.
