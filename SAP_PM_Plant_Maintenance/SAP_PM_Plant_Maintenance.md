# 🔧 SAP PM - Plant Maintenance

**SAP PM (Plant Maintenance)** je funkčná oblasť SAP ERP (ECC) zameraná na plánovanie, vykonávanie a evidenciu údržby technických zariadení. V SAP S/4HANA patrí údržba do širšej oblasti **Asset Management / Enterprise Asset Management (EAM)**, ktorej cieľom je podporovať bezpečnú a spoľahlivú prevádzku aktív počas ich životného cyklu.

📚 [SAP Learning - Modeling Maintenance Processing](https://learning.sap.com/courses/exploring-business-processes-in-sap-s-4hana-asset-management/modelling-maintenance-processing_b8e0e043-315c-42e3-bc4f-7f0dfaa12325)

## 📌 Na čo sa používa SAP PM

- 🚨 Evidencia porúch, požiadaviek a technických nálezov
- 📅 Plánovanie preventívnej údržby podľa času, počítadla alebo stratégie
- 🔧 Riadenie pracovných zákaziek údržby, operácií a náhradných dielov
- ⏱️ Termínovanie technikov, zdrojov a odstávok
- 📈 Evidencia meraní, prevádzkových hodín a histórie zariadenia
- 💰 Sledovanie plánovaných a skutočných nákladov, vyúčtovanie
- ✅ Dokumentovanie vykonania a uzatváranie údržby

## 🧭 Typy údržby

| Typ | Podstata | Praktický príklad |
|---|---|---|
| 🚨 Reaktívna (corrective/reactive) | Oprava vzniknutej poruchy | Výmena poškodenej súčiastky stroja |
| 📅 Preventívna | Údržba v intervale alebo po dosiahnutí prevádzkového limitu | Pravidelná kontrola zariadenia |
| 📉 Podľa stavu (condition-based) | Rozhoduje zistený technický stav | Posúdenie nameranej odchýlky |
| 🔮 Prediktívna | Analýza signálov a dát na odhad budúcej poruchy | Vyhodnotenie trendov pri monitorovaní aktív |
| 🛠️ Zlepšovacia | Zvýšenie spoľahlivosti alebo modifikácia | Modernizácia zariadenia |

Prediktívna údržba nie je automatickou vlastnosťou každej inštalácie PM. Závisí od zberu dát, analytiky, integrácie a kvality predikcie. SAP Asset Performance Management predstavuje súvisiace samostatné riešenie; nepredpokladajte jeho licenciu ani dostupnosť.

## 🏢 Organizačná štruktúra a technické objekty

| Objekt | Význam | Testovací príklad |
|---|---|---|
| 🏭 Maintenance Plant | Závod, v ktorom sa technický objekt nachádza | 1100 |
| 📋 Maintenance Planning Plant | Závod zodpovedný za plánovanie údržby | 1100 |
| 🧑‍💼 Planner Group | Skupina plánovačov | M01 |
| 🏗️ Work Center | Pracovisko údržby a plánovacie kapacity | WC-MECH |
| 📍 Functional Location | Funkčné miesto v hierarchii objektov | TST-L1-PUMP |
| ⚙️ Equipment | Individuálny technický objekt s vlastnou históriou | TST-P-001 |
| 📈 Measuring Point | Miesto evidencie merania alebo počítadla | TST-HOURS |
| 🧱 Maintenance BOM | Kusovník náhradných dielov | SP-100 |
| 📝 Task List | Štandardizované operácie údržby | TL-PUMP |
| 📅 Maintenance Plan | Pravidlo a termíny plánovania údržby | MP-PUMP |

Functional location opisuje funkčný priestor v technickej štruktúre. Equipment identifikuje konkrétny objekt a môže sa inštalovať či demontovať na rôznych funkčných miestach. Nie každé funkčné miesto musí predstavovať jedno samostatné zariadenie.

```mermaid
flowchart TD
    P["🏭 Závod 1100"] --> F["📍 TST-L1-PUMP"]
    F --> E["⚙️ TST-P-001"]
    E --> M["📈 Počítadlo"]
    E -.-> B["🧱 Náhradné diely"]
    E -.-> MP["📅 Plán údržby"]
    MP --> O["🔧 Zákazka"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef planning fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef result fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class P,F,E,M,B normal;
    class MP planning;
    class O result;
```

## 🔄 Proces údržby od potreby po uzavretie

### 🚨 Hlásenie údržby

Hlásenie (maintenance notification) zachytáva potrebu, identifikáciu technického objektu, čas výskytu, opis poruchy, prioritu a technické údaje. Kódy poškodenia a príčiny sa zapisujú podľa zistení, nie ako vopred nepotvrdený záver. Hlásenie nemusí byť zároveň zákazkou ani dôkazom vykonania opravy.

### 📋 Plánovanie zákazky

Maintenance order obsahuje operácie, zdroje, komponenty, termíny, náklady a zodpovednosti. Plánovač preveruje dostupnosť technikov, dielov a povoleného pracovného okna. Bezpečnostné povolenia a odovzdanie zariadenia vykonáva kompetentná osoba podľa schválených pravidiel prevádzky.

### 📝 Vykonanie, potvrdenie a uzavretie

Po realizácii sa zadáva skutočná práca, odvedený čas, výsledky merania a technické nálezy. Materiálové doklady sa kontrolujú osobitne, najmä pri automatických výdajoch. Technické dokončenie (TECO) nie je automaticky finančné uzatvorenie. Náklady, prípadné faktúry a pravidlá vyúčtovania preveruje zodpovedný controlling.

```mermaid
flowchart TD
    A["🚨 Porucha / plán"] --> B["📝 Hlásenie"]
    B --> C["📋 Zákazka a operácie"]
    C --> D{"Zdroje a povolenie?"}
    D -->|"Nie"| H["⚠️ Doplnenie plánu"]
    H --> C
    D -->|"Áno"| E["✅ Uvoľnenie podľa procesu"]
    E --> F["🔧 Vykonanie"]
    F --> G["📝 Potvrdenia a nálezy"]
    G --> I["✅ Technické dokončenie"]
    I --> J["💰 Náklady a uzavretie"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef warn fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class A,B,C,F,G normal;
    class E,I,J success;
    class D,H warn;
```

### 📅 Preventívna údržba a merania

Časový plán môže vychádzať napríklad z kalendárneho intervalu. Výkonový plán vychádza z počítadla, napríklad prevádzkových hodín. Plánovanie využíva task list s opakovateľnými operáciami a vytvára relevantné objekty podľa konfigurácie. Pri plánovaní treba kontrolovať dátumy, kalendár, stav plánu a hodnoty počítadla. Záznam merania nie je sám o sebe dôkazom budúcej poruchy.

## ⌨️ Tri typické transakcie SAP PM

> [!IMPORTANT]
> Prehľad sa týka klasického SAP GUI v ECC a tam, kde sú príslušné funkcie dostupné, SAP S/4HANA On-Premise alebo Private Edition. Public Edition používa predovšetkým roly a Fiori aplikácie.

| Transakcia | Účel | Kontrolný výstup |
|---|---|---|
| 🔵 `IW21` | Vytvorenie hlásenia údržby | Identifikátor, objekt, opis a údaje o potrebe |
| 🔵 `IW31` | Vytvorenie zákazky údržby | Číslo zákazky, operácie, zdroje, termíny |
| 🔵 `IW41` | Zadanie individuálneho potvrdenia údržbovej zákazky | Odvedený čas, stav potvrdenia, operácia |

Zdroj: [SAP Help - Supported SAP Transaction Codes for SAP Service and Asset Manager](https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager).

### 🖥️ ECC a S/4HANA Asset Management

| Oblasť | ECC | S/4HANA |
|---|---|---|
| 📋 Proces | Klasické hlásenia, zákazky a stavy | Klasické procesy podľa edície aj fázový model |
| 🖥️ Rozhranie | SAP GUI | SAP Fiori, podľa edície aj SAP GUI |
| 🗂️ Fázový model | Nepredpokladať moderný model | Voliteľný podľa scenára/konfigurácie; Public Edition má definované scope items |
| 📊 Analytika | Klasické informačné systémy | Fiori a analytické funkcie podľa scope a role |

SAP Learning opisuje deväť fáz v príslušnom fázovom modeli: iniciácia, posúdenie, plánovanie, schválenie, príprava, termínovanie, vykonanie, spracovanie po vykonaní a uzavretie. Neplatí to automaticky pre všetky typy zákaziek. V Public Edition majú napríklad aplikácie Create Maintenance Request význam pri iniciácii procesu. Overte konkrétnu rolu a dostupnosť v referenčnej knižnici.

📚 [SAP Learning - Introducing the Phase Model](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-asset-management/introducing-the-phase-model_d67a4149-addc-47a6-a93e-6f8c34d54323)

## 🖼️ Autentické ukážky používateľského rozhrania SAP PM

Tieto snímky pochádzajú priamo z verejného výukového scenára SAP S/4HANA Utilities na SAP Learning. Ide o moderné Fiori rozhranie plánovania údržby v SAP S/4HANA, nie o snímky klasických ECC transakcií IW21 alebo IW31. Obrázky zostávajú na serveri pôvodného zdroja.

### 📊 Maintenance Planning Overview - prehľad plánovania údržby

![SAP Fiori Maintenance Planning Overview s kartami objednávok, hlásení, chýbajúcich komponentov a priorít](https://learning.sap.com/service/media/topic/c950dbac-fc65-43a0-928d-fe68c9d734bb/IUT22_2501_en-US_media/IUT22_2501_en-US_images/U7_Maintenance_Planning2.png)

Zdroj a obrazové práva: [SAP Learning - Exploring Inspection and Certification](https://learning.sap.com/courses/configuring-device-management-in-sap-s-4hana-utilities/exploring-inspection-and-certification). Plánovač sleduje otvorené hlásenia, zákazky údržby, chýbajúce komponenty a množstvá podľa priority. Z karty Orders for Planning sa dostane k zákazkám čakajúcim na plánovanie.

### 📋 Maintenance Orders for Planning - zoznam zákaziek údržby

![SAP Fiori Maintenance Orders for Planning - zoznam zákaziek s technickými objektmi, pracoviskami a plánovanými termínmi](https://learning.sap.com/service/media/topic/c950dbac-fc65-43a0-928d-fe68c9d734bb/IUT22_2501_en-US_media/IUT22_2501_en-US_images/U7_Maintenance_Planning5.png)

Zdroj a obrazové práva: [SAP Learning - Exploring Inspection and Certification](https://learning.sap.com/courses/configuring-device-management-in-sap-s-4hana-utilities/exploring-inspection-and-certification). Ukážka z výukového scenára kontroly meracích zariadení zobrazuje filtrované zákazky, technický objekt, hlavné pracovisko a plánovaný začiatok a koniec. Odkaz Display Maintenance Order slúži na prechod k detailu vybranej zákazky.

## 🔗 Integrácia s ďalšími modulmi

| Modul | Význam |
|---|---|
| 📦 MM | Rezervácie a náhradné diely, nákup externých služieb |
| 🏭 PP | Koordinácia odstávok a výrobných kapacít |
| 💰 FI/CO | Účtovanie nákladov, controlling a vyúčtovanie |
| 🏗️ PS | Údržbové projekty a modernizácia |
| ✅ QM | Kontrolné a kvalitatívne procesy podľa integrácie |
| 🚚 EWM | Fyzické vychystanie náhradných dielov pri príslušnej integrácii |

## 👨‍💻 Kto je a čo robí SAP PM konzultant

Spája potreby technikov, plánovačov, výroby, skladov a controllingu. Mapuje technické objekty, procesy hlásení, plánov, zákaziek a potvrdení, navrhuje konfiguráciu a role, testuje integrácie a školí používateľov. Pri migrácii preveruje správnosť hierarchie aktív, otvorené zákazky a plány údržby. Odbornú bezpečnosť zásahu nepotvrdzuje namiesto kompetentného pracovníka.

## 🧪 Praktický SAP PM lab

Nasledujú **testovacie údaje na výučbu**. Úlohy sú určené výhradne pre schválené školské prostredie alebo tabuľkový procesor. Nejde o pokyny na fyzickú opravu zariadenia.

### 📍 Cvičenie 1 - Technická hierarchia

| Objekt | Identifikátor | Priradenie |
|---|---|---|
| Funkčné miesto | TST-L1 | Výrobná linka |
| Funkčné miesto | TST-L1-PUMP | Podriadená funkčná oblasť |
| Equipment | TST-P-001 | Inštalované na TST-L1-PUMP |
| Počítadlo | TST-HOURS | Prevádzkové hodiny zariadenia |

**Zadanie:** nakreslite hierarchiu a vysvetlite, kde bude história presunu konkrétneho zariadenia.

**Kontrola výsledku:** equipment má vlastnú identitu a históriu; funkčné miesto opisuje funkčnú pozíciu. Výmena zariadenia nemá automaticky meniť identifikátor funkčného miesta.

### 🚨 Cvičenie 2 - Evidencia poruchy

Testovací záznam: zariadenie TST-P-001, nežiaduci hluk, obmedzená prevádzka, príčina zatiaľ nepotvrdená.

**Zadanie:** pripravte hlásenie IW21 s opisom, časom výskytu, objektom, prioritou podľa schválených pravidiel a dôkazom. Vytvárajte len v školskom systéme.

**Kontrola výsledku:** popis oddeľuje pozorovaný prejav od nepotvrdenej príčiny. Nevydáva rozhodnutie o ďalšej prevádzke zariadenia bez odborného posúdenia.

### 📋 Cvičenie 3 - Model zákazky a nákladov

| Položka | Množstvo | Jednotková hodnota | Náklady |
|---|---:|---:|---:|
| Technik | 3 h | 35 € | 105 € |
| Náhradný diel SP-100 | 2 ks | 48 € | 96 € |
| Externá služba | 1 | 120 € | 120 € |

**Zadanie:** navrhnite zákazku podľa IW31, operácie a rezervácie; vypočítajte plánované náklady. Pred uvoľnením dokumentujte dostupnosť zdrojov, termín a schválenie.

**Kontrola výsledku:** 321 € modelových nákladov, bez ďalšej réžie, oceňovacích pravidiel a daní. Zákazka ešte nepreukazuje skutočné čerpanie.

### ⏱️ Cvičenie 4 - Potvrdenie práce

Plán boli 3 h, skutočný odvedený čas 4 h, hodinová sadzba 35 €. Diely a externá služba sa nemenia.

**Zadanie:** pripravte testovacie potvrdenie IW41 a vypočítajte odchýlku. Preverte skutočné materiálové doklady a technický nález.

**Kontrola výsledku:** práca 140 €, skutočné modelové náklady 356 €, odchýlka +35 €. Potvrdenie práce nie je automatické finančné uzavretie zákazky.

### 📅 Cvičenie 5 - Interval preventívnej údržby

Posledná údržba pri 1 200 prevádzkových hodinách. Testovací interval 300 h, aktuálny stav 1 460 h, priemerné využitie 20 h denne.

**Zadanie:** vypočítajte cieľový stav počítadla a približný čas do termínu. Uveďte, čo treba vykonať, ak sa využitie zmení.

**Kontrola výsledku:** cieľ 1 500 h, zostáva 40 h, pri nemennom využití asi dva dni. Ide o zjednodušený odhad, nie termín garantovaný plánovacím algoritmom SAP.

### 📊 Cvičenie 6 - Analýza opakovaných porúch

V testovacom období má zariadenie tri poruchy s dobou odstávky 2 h, 5 h a 3 h. Všetky boli odstránené; príčiny neboli spoľahlivo potvrdené.

**Zadanie:** vypočítajte priemer doby opravy a zostavte plán ďalšieho zberu údajov; odlíšte meranie, symptomatiku a koreňovú príčinu.

**Kontrola výsledku:** pri jednoduchom modeli 10/3 = 3,33 h. Ak sa má ukazovateľ nazývať MTTR, treba definovať, či údaje obsahujú čakanie, čistý čas opravy alebo celé trvanie obnovy.

## ✅ Kontrolný zoznam pred realizáciou

- [ ] Rozlišujem functional location, equipment, hlásenie a zákazku.
- [ ] Overil som objekt, prioritu, termíny, zdroje a komponenty.
- [ ] Oddelil som pozorovaný problém od nepotvrdenej príčiny.
- [ ] Rozlišujem plánované a skutočné časy, materiály a náklady.
- [ ] Rozlišujem technické dokončenie od finančného uzatvorenia.
- [ ] Bezpečnostné povolenia a fyzické zásahy patria kompetentným osobám.
- [ ] Zápisy vykonávam len v povolenom prostredí.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Modeling Maintenance Processing](https://learning.sap.com/courses/exploring-business-processes-in-sap-s-4hana-asset-management/modelling-maintenance-processing_b8e0e043-315c-42e3-bc4f-7f0dfaa12325)
2. [SAP Learning - Phase Model](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-asset-management/introducing-the-phase-model_d67a4149-addc-47a6-a93e-6f8c34d54323)
3. [SAP Learning - Proactive Maintenance](https://learning.sap.com/courses/applying-business-processes-in-enterprise-asset-management-with-intelligent-asset-management/exploring-proactive-maintenance_f7aa1497-fd7e-441f-aa6c-44427516896f)
4. [SAP Help - Maintenance Notification](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e72f747389b340229f7fa343975bfa57/78c09d53839cca11e10000000a44176d.html)
5. [SAP Help - Maintenance Order](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9a02a02d849d4b38a7320d94a71d2a22/b1b69953d1ddb27ae10000000a423f68.html)
6. [SAP Help - Supported SAP Transaction Codes](https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager)
7. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
