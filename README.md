# 🧪 SAP Moduly Lab

Praktické vzdelávacie laboratórium pre podnikové moduly **SAP ERP (SAP ECC) a SAP S/4HANA**. Obsahuje vysvetlenia podnikových procesov, prehľady kmeňových dát, transakcií a SAP Fiori aplikácií, úlohy konzultantov a modelové cvičenia s kontrolou výsledkov.

## 🧭 Čo je SAP a na čo sa používa

SAP SE je spoločnosť vyvíjajúca podnikové informačné systémy. SAP ERP (Enterprise Resource Planning) je integrovaná softvérová platforma, pomocou ktorej firmy koordinujú svoje procesy a pracujú s navzájom prepojenými dátami. SAP nie je jeden samostatný program, ale ekosystém produktov, technológií a funkčných oblastí.

1. 🏭 Výrobné podniky plánujú výrobné zákazky, kapacity, materiál a realizáciu výroby (PP).
2. 📦 Nákup a logistika sledujú materiálové zásoby, dodávateľov a obstarávanie (MM).
3. 🛒 Predaj spracúva objednávky zákazníkov a dodávky (SD).
4. 💰 Účtovníctvo a controlling sledujú účtovné doklady, náklady a hospodársky výsledok (FI, CO).
5. 💻 Vývojári rozširujú riešenia pomocou ABAP a moderných vývojových nástrojov.
6. 👥 HCM/HR a Payroll podporujú personálnu administratívu a mzdy.
7. 🏬 WM a MM-IM riadia skladové operácie a evidenciu zásob; PM spravuje údržbu a PS podnikové projekty.
8. 📈 SAP BW podporuje dátové sklady a analytiku; SAP Basis zabezpečuje technickú správu systému.
9. 🛠️ CS a S/4HANA Service podporujú servis zákazníkov, EWM rozšírené skladové procesy a TM dopravu.

SAP ECC (ERP Central Component) označuje jadro staršej generácie SAP ERP. SAP S/4HANA je novšia generácia ERP postavená na databáze SAP HANA. SAP GUI je klientské rozhranie a SAP Fiori je moderný používateľský zážitok založený na aplikáciách a rolách. Samotné nainštalovanie SAP GUI alebo ABAP Development Tools nezabezpečí prístup k ERP serveru.

[Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

## 🗂️ Moduly SAP

| N | Modul | Oblasť | Kľúčové SAP transakcie a aplikácie | Materiály |
|---:|---|---|---|---|
| 1 | 🏭 **SAP PP** (Production Planning) | Plánovanie a riadenie výroby | `MD01` - celkový beh MRP<br>`MD04` - aktuálne zásoby a potreby<br>`CO01` - vytvorenie výrobnej zákazky | [SAP PP](SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) |
| 2 | 📦 **SAP MM** (Materials Management) | Nákup a materiálové hospodárstvo | `ME21N` - vytvorenie nákupnej objednávky<br>`MIGO` - zaúčtovanie pohybu materiálu<br>`MIRO` - zadanie dodávateľskej faktúry | [SAP MM](SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) |
| 3 | 🛒 **SAP SD** (Sales and Distribution) | Predaj a distribúcia | `VA01` - vytvorenie predajnej objednávky<br>`VL01N` - vytvorenie odchádzajúcej dodávky<br>`VF01` - vytvorenie fakturačného dokladu | [SAP SD](SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution.md) |
| 4 | 💰 **SAP FI** (Financial Accounting) | Finančné účtovníctvo | `FB50` - zadanie účtovného dokladu hlavnej knihy<br>`FB03` - zobrazenie účtovného dokladu<br>`FBL3N` - prehľad položiek hlavnej knihy | [SAP FI](SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting.md) |
| 5 | 📊 **SAP CO** (Controlling) | Náklady a controlling | `KS03` - zobrazenie nákladového strediska<br>`KSB1` - prehľad skutočných položiek nákladového strediska<br>`CK11N` - vytvorenie kalkulácie materiálu | [SAP CO](SAP_CO_Controlling/SAP_CO_Controlling.md) |
| 6 | ✅ **SAP QM** (Quality Management) | Riadenie kvality | `QA32` - pracovný zoznam kontrolných dávok<br>`QE51N` - záznam výsledkov kontroly<br>`QA11` - záznam rozhodnutia o použití | [SAP QM](SAP_QM_Quality_Management/SAP_QM_Quality_Management.md) |
| 7 | 👥 **SAP HCM / HR** (Human Capital Management) | Personálny manažment | `PA20` - zobrazenie personálnych údajov<br>`PA30` - správa personálnych údajov<br>`PA40` - personálne udalosti | [SAP HCM](SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management.md) |
| 8 | 🏬 **SAP WM** (Warehouse Management) | Fyzické riadenie skladu | `LT01` - vytvorenie príkazu na skladový presun<br>`LT12` - potvrdenie príkazu na presun<br>`LS24` - prehľad skladových quantov podľa materiálu | [SAP WM](SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management.md) |
| 9 | 🔧 **SAP PM** (Plant Maintenance) | Údržba technického majetku | `IW21` - vytvorenie hlásenia údržby<br>`IW31` - vytvorenie zákazky údržby<br>`IW41` - potvrdenie vykonanej práce | [SAP PM](SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance.md) |
| 10 | 🗂️ **SAP PS** (Project System) | Plánovanie a riadenie projektov | `CJ20N` - Project Builder<br>`CJ30` - zmena pôvodného rozpočtu<br>`CJI3` - prehľad skutočných položiek nákladov a výnosov | [SAP PS](SAP_PS_Project_System/SAP_PS_Project_System.md) |
| 11 | 🧾 **SAP Payroll** | Mzdové spracovanie (HCM/PY) | `PA03` - riadiaci záznam miezd<br>`PC00_M31_CALC_SIMU` - simulácia miezd pre Slovensko<br>`PC_PAYRESULT` - zobrazenie výsledku miezd | [SAP Payroll](SAP_Payroll/SAP_Payroll.md) |
| 12 | ⚙️ **SAP System / Basis** (System Administration) | Technická prevádzka a správa SAP | `SM50` - prehľad pracovných procesov<br>`SM37` - kontrola dávkových úloh<br>`ST22` - analýza runtime chýb ABAP | [SAP System](SAP_System_Basis_Administration/SAP_System_Basis_Administration.md) |
| 13 | 📈 **SAP BW** (Business Warehouse) | Dátový sklad a analytika (klasické BW 7.x) | `RSA1` - administrácia BW<br>`RSPC` - procesné reťazce<br>`RSRT` - monitor a test BW dopytov | [SAP BW](SAP_BW_Business_Warehouse/SAP_BW_Business_Warehouse.md) |
| 14 | 📋 **SAP MM-IM** (Inventory Management) | Evidencia zásob, pohybov a fyzická inventúra | `MIGO` - pohyby materiálu<br>`MMBE` - prehľad zásob<br>`MB51` - zoznam materiálových dokladov | [SAP MM-IM](SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management.md) |
| 15 | 🛠️ **SAP CS** (Customer Service) | Servis zákazníkov v klasickom ECC | `IW51` - vytvorenie servisného hlásenia<br>`IW31` - vytvorenie PM/CS zákazky<br>`IW33` - zobrazenie PM/CS zákazky | [SAP CS](SAP_CS_Customer_Service/SAP_CS_Customer_Service.md) |
| 16 | 📦 **SAP EWM** (Extended Warehouse Management) | Rozšírené riadenie skladu | `/SCWM/MON` - monitor EWM<br>`/SCWM/PRDI` - správa prichádzajúcej dodávky<br>`/SCWM/PRDO` - správa odchádzajúceho dodacieho príkazu | [SAP EWM](SAP_EWM_Extended_Warehouse_Management/SAP_EWM_Extended_Warehouse_Management.md) |
| 17 | 🚚 **SAP TM** (Transportation Management) | Plánovanie a riadenie dopravy | `F3637` - Manage Freight Units (Fiori)<br>`/SCMTMS/PLN` - Transportation Cockpit<br>`F3635` - Manage Freight Orders (Fiori) | [SAP TM](SAP_TM_Transportation_Management/SAP_TM_Transportation_Management.md) |

> SAP Payroll a MM-IM sú špecializované oblasti HCM a MM; SAP System/Basis je technická administrácia, SAP BW samostatný analytický produkt. Kódy označujú typické transakcie alebo výslovne uvedené aplikácie SAP Fiori, nie štatistické poradie používania. EWM a TM majú vlastné nástroje; SAP TM Fiori ID nie sú klasické kódy ECC. Klasické CS a moderné SAP S/4HANA Service nie sú totožné. Dostupnosť závisí od verzie, lokalizácie, nasadenia a oprávnení.


## 🧩 Praktické cvičenia pre jednotlivé moduly

Samostatné pracovné zošity nadväzujú na hlavné materiály. Obsahujú postupy, testovacie dáta, očakávané výstupy a rozbaľovacie kontrolné riešenia. K dispozícii je **273 praktických cvičení v 17 pracovných zošitoch** (21 cvičení SAP PP a 252 nových cvičení v ostatných oblastiach).

| N | Modul | Praktické cvičenia | Počet |
|---:|---|---|---:|
| 1 | SAP PP (Production Planning) | [Cvičenia](SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md) | 21 |
| 2 | SAP MM (Materials Management) | [Cvičenia](SAP_MM_Materials_Management/SAP_MM_Materials_Management_Cvicenia.md) | 15 |
| 3 | SAP SD (Sales and Distribution) | [Cvičenia](SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution_Cvicenia.md) | 15 |
| 4 | SAP FI (Financial Accounting) | [Cvičenia](SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting_Cvicenia.md) | 16 |
| 5 | SAP CO (Controlling) | [Cvičenia](SAP_CO_Controlling/SAP_CO_Controlling_Cvicenia.md) | 16 |
| 6 | SAP QM (Quality Management) | [Cvičenia](SAP_QM_Quality_Management/SAP_QM_Quality_Management_Cvicenia.md) | 17 |
| 7 | SAP HCM / HR (Human Capital Management) | [Cvičenia](SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management_Cvicenia.md) | 16 |
| 8 | SAP WM (Warehouse Management) | [Cvičenia](SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management_Cvicenia.md) | 15 |
| 9 | SAP PM (Plant Maintenance) | [Cvičenia](SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance_Cvicenia.md) | 17 |
| 10 | SAP PS (Project System) | [Cvičenia](SAP_PS_Project_System/SAP_PS_Project_System_Cvicenia.md) | 17 |
| 11 | SAP Payroll | [Cvičenia](SAP_Payroll/SAP_Payroll_Cvicenia.md) | 16 |
| 12 | SAP System / Basis | [Cvičenia](SAP_System_Basis_Administration/SAP_System_Basis_Administration_Cvicenia.md) | 15 |
| 13 | SAP BW (Business Warehouse) | [Cvičenia](SAP_BW_Business_Warehouse/SAP_BW_Business_Warehouse_Cvicenia.md) | 15 |
| 14 | SAP MM-IM (Inventory Management) | [Cvičenia](SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management_Cvicenia.md) | 15 |
| 15 | SAP CS (Customer Service) | [Cvičenia](SAP_CS_Customer_Service/SAP_CS_Customer_Service_Cvicenia.md) | 17 |
| 16 | SAP EWM (Extended Warehouse Management) | [Cvičenia](SAP_EWM_Extended_Warehouse_Management/SAP_EWM_Extended_Warehouse_Management_Cvicenia.md) | 15 |
| 17 | SAP TM (Transportation Management) | [Cvičenia](SAP_TM_Transportation_Management/SAP_TM_Transportation_Management_Cvicenia.md) | 15 |

Cvičenia používajú modelové testovacie údaje. Zobrazovacie kroky sú určené pre autorizované výukové prostredie; zmeny vykonávajte iba v schválenom neprodukčnom klientovi. Všetky výpočtové úlohy majú offline alternatívu. Dostupnosť transakcií a Fiori aplikácií závisí od nasadenia, verzie a oprávnení.

## 🔗 Prepojenie modulov v podniku

```mermaid
flowchart TB
    subgraph LOG["🏭 Obchod, výroba a logistika"]
        direction TB
        SD["🛒 SAP SD<br/>Predaj"]
        PP["🏭 SAP PP<br/>Výroba"]
        MM["📦 SAP MM<br/>Nákup"]
        IM["📋 SAP MM-IM<br/>Zásoby"]
        QM["✅ SAP QM<br/>Kvalita"]
        WM["🏬 SAP WM<br/>Klasický sklad"]
        EWM["📦 SAP EWM<br/>Rozšírený sklad"]
        TM["🚚 SAP TM<br/>Doprava"]
        SD --> PP --> MM --> IM
        PP --> QM
        QM -->|Uvoľnenie zásoby| IM
        IM --> WM
        IM --> EWM
        SD --> TM
    end

    subgraph SERVICE["🔧 Servis, majetok a projekty"]
        direction TB
        PM["🔧 SAP PM<br/>Údržba majetku"]
        CS["🛠️ SAP CS / Service<br/>Servis zákazníkov"]
        PS["🗂️ SAP PS<br/>Projekty"]
        CS ---|Technická realizácia| PM
    end

    subgraph PEOPLE["👥 Ľudské zdroje a mzdy"]
        direction TB
        HCM["👥 SAP HCM / HR<br/>Personálne procesy"]
        PAY["🧾 SAP Payroll<br/>Mzdy"]
        HCM --> PAY
    end

    subgraph FIN["💰 Financie a náklady"]
        direction LR
        FI["💰 SAP FI<br/>Účtovníctvo"]
        CO["📊 SAP CO<br/>Controlling"]
        FI --- CO
    end

    BW["📈 SAP BW<br/>Dátový sklad a analytika"]
    BASIS["⚙️ SAP System / Basis<br/>Technická prevádzka"]

    LOG -->|Doklady a náklady| FIN
    SERVICE -->|Servisné a projektové náklady| FIN
    SERVICE -.->|Materiály a služby| MM
    PAY -->|Mzdové účtovanie| FIN
    LOG -.->|Logistické dáta| BW
    FIN -.->|Finančné dáta| BW
    SERVICE -.->|Servisné dáta| BW
    PEOPLE -.->|Oprávnené HR dáta| BW
    BASIS -.-> LOG
    BASIS -.-> SERVICE
    BASIS -.-> PEOPLE
    BASIS -.-> FIN
    BASIS -.-> BW

    classDef module fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef finance fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef analytics fill:#fff3dc,stroke:#b7791f,color:#172033,stroke-width:2px;
    classDef admin fill:#f1e8ff,stroke:#805ad5,color:#172033,stroke-width:2px;
    class SD,PP,MM,IM,QM,WM,EWM,TM,PM,CS,PS,HCM,PAY module;
    class FI,CO finance;
    class BW analytics;
    class BASIS admin;
```

Diagram ukazuje typické väzby, nie povinné poradie všetkých činností. Predaj môže vyvolať výrobný alebo nákupný dopyt. MM-IM eviduje zásoby a pohyby; WM a EWM predstavujú rozdielne možnosti skladového riadenia podľa nasadenia (nie dva povinné po sebe idúce kroky). TM podporuje plánovanie a realizáciu dopravy. CS prepája servis zákazníka s technickou realizáciou, PM rieši údržbu majetku a PS projekty.

FI a CO využívajú finančné údaje a náklady z podnikových procesov. HCM a Payroll podporujú personálnu administratívu a mzdy. BW poskytuje analytiku aj z ďalších oblastí; prenos HR dát vyžaduje primerané oprávnenia a účel spracovania. SAP System/Basis tvorí technické zázemie, nie ďalší procesný krok. Presné prepojenia, účtovné zápisy a dostupnosť funkcií závisia od konkrétnej konfigurácie, produktu a verzie systému.


## 🚀 Rýchly štart

📘 [Praktické cvičenia SAP PP](SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md) - orientácia v ECC a S/4HANA Trial, plánovanie výroby a kontrola výsledkov.

1. Otvorte [SAP PP](SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) a prejdite výrobné scenáre.
2. Vyberte si cvičenie a oboznámte sa s modelovými vstupmi.
3. Najprv pracujte so zobrazením dát a výpočtami mimo systému.
4. Ak máte oprávnené výukové SAP prostredie s modulom PP, overte transakcie alebo Fiori aplikácie pre svoju verziu a rolu.
5. Porovnajte výsledky s kontrolným riešením.

> [!IMPORTANT]
> Repozitár neobsahuje SAP softvér, licencie, heslá ani prístupové údaje. Neposkytuje prístup do ERP. Všetky cvičenia používajú testovacie dáta a zmeny vykonávajte iba v schválenom výukovom prostredí.

## 🖥️ SAP GUI, Fiori a lokálne laboratórium

Klasické transakcie SAP GUI a moderné aplikácie SAP Fiori nenahrádzajú jedna druhú automaticky. Ich dostupnosť závisí od nasadenia (SAP ERP, SAP S/4HANA On-Premise, Private Edition alebo Public Edition), konkrétnej verzie a používateľskej roly.

Samostatný [SAP Lab](https://github.com/miroslav-reiter/sap-lab) sa venuje inštalácii SAP NetWeaver AS ABAP Developer Edition (MiniSAP). Ide o vývojové laboratórium, nie o plnohodnotné ERP prostredie s výrobnými modulmi.

## ⌨️ Najdôležitejšie klávesové skratky SAP GUI (ECC)

Tieto skratky sú určené pre klasické **SAP GUI for Windows**, ktoré sa používa aj pri práci so SAP ECC. Funkcia niektorých klávesov závisí od aktívnej obrazovky, transakcie, rozloženia klávesnice a nastavenia GUI. Nejde o univerzálne skratky webových aplikácií SAP Fiori.

| Klávesová skratka | Funkcia | Praktické použitie |
|---|---|---|
| `Enter` | Potvrdenie vstupu | Potvrďte zadaný transakčný kód alebo vstupné údaje. |
| `F1` | Pomoc k poľu | Zistite význam aktuálne označeného poľa. |
| `F4` | Pomoc pri zadávaní | Zobrazte ponuku alebo vyhľadávanie prípustných hodnôt, ak je k dispozícii. |
| `F3` | Späť | Vráťte sa o krok späť v transakcii. |
| `Shift + F3` | Ukončiť transakciu | Ukončite aktuálnu činnosť; skontrolujte neuložené zmeny. |
| `Esc` alebo `F12` | Zrušiť | Zrušte aktuálnu akciu alebo dialóg, pokiaľ je funkcia dostupná. |
| `Ctrl + S` alebo `F11` | Uložiť | Uložte upravené dáta; iba v oprávnenom prostredí a po kontrole údajov. |
| `F8` | Spustiť (Execute) | Spustite vybraný report alebo program, ak je kláves na danej obrazovke priradený tejto funkcii. |
| `Ctrl + F` | Nájsť | Vyhľadajte výraz alebo položku v podporovanom zobrazení. |
| `Ctrl + G` | Nájsť ďalšie | Prejdite na ďalší výskyt hľadaného výrazu. |
| `Ctrl + P` | Tlačiť | Otvorte tlačový postup, ak ho obrazovka podporuje. |
| `Ctrl + /` | Príkazové pole | Presuňte kurzor priamo do poľa na zadanie transakčného kódu; kombinácia závisí od klávesnice. |
| `F10` | Panel menu | Presuňte kurzor do hlavného menu. |
| `Ctrl + Page Up` / `Ctrl + Page Down` | Prvá / posledná strana | Prejdite na začiatok alebo koniec podporovaného stránkovaného výstupu. |

### Príkazy v príkazovom poli SAP GUI

Príkazy nie sú klávesové skratky. Napíšte ich do príkazového poľa a potvrďte klávesom Enter.

| Príkaz | Funkcia |
|---|---|
| `MD04` | Spustenie transakcie zo SAP Easy Access. |
| `/nMD04` | Ukončenie aktuálnej transakcie a otvorenie MD04 v rovnakom okne. Najprv skontrolujte neuložený rozpracovaný obsah. |
| `/oMD04` | Otvorenie MD04 v ďalšej SAP GUI relácii, ak to povoľuje systém a používateľské oprávnenia. |
| `/o` | Zobrazenie existujúcich SAP GUI relácií. |

**Oficiálne zdroje SAP:** [Štandardné funkčné klávesy SAP GUI](https://help.sap.com/saphelp_snc70/helpdata/en/46/23589d34f95a67e10000000a1553f7/content.htm), [Pomoc k poliam a pri zadávaní](https://help.sap.com/saphelp_gbt10/helpdata/EN/4a/44a89876f0044ee10000000a421937/content.htm), [Navigácia a príkazové pole SAP GUI](https://help.sap.com/saphelp_em92/helpdata/en/48/159c9888474c23e10000000a42189b/content.htm), [Otváranie transakcií a relácií](https://help.sap.com/docs/r/b1c834a22d05483b8a75710743b5ff26/7.40.20/en-US/f735dd776e724195b5562592a5e88b45.html), [Správa relácií](https://help.sap.com/docs/SUPPORT_CONTENT/abap/3353524280.html), [Príklad spustenia reportu klávesom F8](https://help.sap.com/doc/fd9cb7cb9d4143dfa918e0f5ed002800/3.0/en-US/DEPBusinessEssentialFunctionsServiceConfigurationGuide30.pdf#page=81). Pri webových aplikáciách Fiori sa riaďte ich samostatnými pokynmi a dostupnými skratkami.

## 💻 Kde získať a ako začať používať SAP

| Prostredie | Účel | Oficiálny prístup a obmedzenia |
|---|---|---|
| 🏢 SAP ERP / ECC | Klasické podnikové moduly a GUI transakcie | Licencované inštalačné médiá a dokumentácia cez SAP Software Download Center; účet S-user s potrebnými oprávneniami. Nie je to verejný bezplatný inštalátor. |
| 🏭 SAP S/4HANA | Moderné ERP a výrobné procesy vrátane SAP PP | Licencovaný produkt alebo oficiálne časovo obmedzené skúšobné prostredie. Nasadenie závisí od edície. |
| ☁️ SAP Cloud Appliance Library (CAL) | Predpripravené demo, sandbox a testovacie systémy | Cloudový účet poskytovateľa, oprávnené licencie alebo podmienky trialu; infraštruktúra môže byť spoplatnená. |
| 🎓 SAP Learning / Learning Hub | Kurzy, praktické cvičenia a riadené výukové systémy | Mnohé študijné materiály sú verejné. Vybrané živé practice systems vyžadujú platné predplatné alebo oprávnenie. |
| 🧑‍💻 SAP BTP ABAP Environment | Moderný vývoj ABAP Cloud | Postup cez SAP Developer Center a BTP trial podľa dostupnosti regiónu a služieb. Nie je to plnohodnotný systém SAP PP. |
| 🖥️ SAP NetWeaver AS ABAP Developer Edition | Historické lokálne MiniSAP na základné ABAP a administráciu | [SAP Lab](https://github.com/miroslav-reiter/sap-lab); staré inštalačné archívy a licencie nie sú automaticky dostupné. Pred začatím treba preveriť aktuálnu platnosť licencie a oficiálnu ponuku. |

### Inštalácia a prístup k SAP ECC

1. Overte v organizácii licenciu, presnú verziu (napr. ERP 6.0 a príslušný EHP), podporované platformy a oprávnenia S-user.
2. V [SAP Software Download Center](https://support.sap.com/en/my-support/software-downloads.html) zvoľte oprávnený produkt a inštalačné médiá.
3. Na [SAP Help Portal](https://help.sap.com/) vyhľadajte inštalačný návod pre konkrétnu verziu, operačný systém a databázu. Pri licencovanom on-premise nasadení patrí plánovanie a inštalácia do kompetencie SAP Basis administrátora.
4. Po autorizovanej inštalácii použite SAP GUI a parametre pripojenia od správcu. Pracujte v pridelenej klientovej a testovacej inštancii, nie v produkcii.

### Prístup k SAP S/4HANA a cvičenia PP

1. Zvoľte edíciu: On-Premise, Cloud Private Edition alebo Cloud Public Edition; dostupný rozsah PP, spôsob konfigurácie a používateľské rozhranie závisia od edície.
2. Na vyskúšanie prejdite na [oficiálnu ponuku SAP Trials](https://www.sap.com/products/free-trials.html). Pre oprávnených zákazníkov a partnerov je k dispozícii aj [SAP S/4HANA Advanced Trial](https://www.sap.com/products/s4hana-erp/on-prem-trial.html).
3. Ak máte potrebný účet a oprávnenia, [SAP CAL](https://cal.sap.com/) umožňuje nasadiť vhodný predpripravený systém. Pred nasadením si overte cenu infraštruktúry, trvanie trialu, licenčné podmienky a dostupnosť PP.
4. Na riadené PP cvičenia využite [SAP Learning Hub Practice Systems](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems) alebo oprávnené školské či firemné prostredie.
5. Ak nemáte prístup k systému, začnite modelovými úlohami v [SAP_PP_Production_Planning.md](SAP_PP_Production_Planning/SAP_PP_Production_Planning.md). Ich výpočtovú časť možno precvičiť aj bez ERP.

### ABAP - inštalácia a prvý vývojový projekt

1. Otvorte [SAP Developer Trials and Downloads](https://www.sap.com/developer/trials-downloads.html) a skontrolujte dostupnú edíciu; nevyužívajte neoverené zrkadlá starých obrazov.
2. Nainštalujte Eclipse a aktuálne [ABAP Development Tools](https://tools.hana.ondemand.com/#abap).
3. Vytvorte oprávnený BTP trial účet podľa [SAP návodu na ABAP Environment](https://developers.sap.com/tutorials/abap-environment-trial-onboarding) a vytvorte ABAP Cloud Project.
4. Prejdite [prvú ABAP konzolovú aplikáciu](https://developers.sap.com/tutorials/abap-environment-console-application). Pred prácou s firemnými dátami si overte oprávnenia a používajte výhradne schválené testovacie prostredie.
5. Historické lokálne MiniSAP prostredie je zdokumentované v [SAP Lab](https://github.com/miroslav-reiter/sap-lab); ak aktuálne platná licencia alebo archív už nie sú dostupné, zvoľte podporované cloudové vývojové prostredie. Nepoužívajte licenčné obchádzky.

### Oficiálne Portály a Možnosti Praktického Prístupu

SAP ERP, SAP S/4HANA, SAP BTP a SAP HANA Cloud sú rôzne produkty a prostredia. Na výučbu podnikových modulov potrebujete prístup k vhodnej funkčnej a nakonfigurovanej inštancii ERP; samotná databáza, vývojové prostredie ani inštalácia klienta nenahrádzajú celý ERP systém.

| Oficiálna služba | Čo získate | Podmienky a hranice |
|---|---|---|
| 🎓 [SAP Learning](https://learning.sap.com/) | Vzdelávacie kurzy a Learning Journeys | Mnohé výukové materiály sú bezplatné. Štúdium dokumentácie samo osebe neznamená prístup k živému ERP. |
| 🧪 [SAP Learning Hub - Hands-on Practice](https://learning.sap.com/practice-systems?page=1) | Predpripravené SAP systémy s testovacími dátami, cvičeniami a scenármi pre vybrané kurzy | Na bežný Learning Hub sa vyžaduje príslušné predplatné. Prihláste sa do svojho kurzu, zvoľte systém a použite pridelené identifikátory a dáta. Podrobnosti: [Practice Systems Support](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems). |
| 👩‍🎓 [SAP Learning Hub, Student Edition](https://learning.sap.com/free-student-edition) | Štúdium, vybrané výukové systémy a ďalšie vzdelávacie možnosti pre študentov a vysokoškolských pedagógov | Bezplatná edícia pre overených oprávnených záujemcov. Živé practice systems v tejto edícii zahŕňajú cloudové systémy, nie automaticky klasické ECC. Overte si [podmienky a FAQ](https://learning.sap.com/helpcenter/learninghub-student-edition). |
| 🏭 [SAP S/4HANA Cloud Public Edition - Basic Trial](https://www.sap.com/products/erp/s4hana/trial.html) | Bezplatná ukážka vybraných procesov moderného ERP s pripravenými testovacími dátami v zdieľanom prostredí | SAP aktuálne uvádza 30-dňové skúšobné obdobie s možnosťou opakovaného predĺženia; podľa FAQ sa staré dáta do novej skúšobnej inštancie neprenášajú. K dispozícii sú vybrané scenáre predaja, nákupu, výroby, projektového riadenia, financií a kontroly kvality; nie sú dostupné plné administrátorské práva, customizing, správa kmeňových dát ani integrácia s BTP. Nie všetky moduly alebo transakcie z tohto repozitára sú dostupné. |
| 🏢 [SAP S/4HANA Cloud Private Edition - Advanced Trial](https://www.sap.com/products/erp/cloud-erp-private/trial.html) a [SAP CAL](https://cal.sap.com/) | Predkonfigurovaná S/4HANA appliance, vhodná na rozsiahlejšie poznávanie ERP a testovanie podľa scenárov | SAP opisuje 30-dňové skúšobné obdobie, podmienky sa riadia aktuálnou ponukou. Potrebujete vlastné oprávnené konto a cloudovú infraštruktúru; za hosting, úložisko a sieť môžu vzniknúť náklady už počas skúšky. Overte si verziu, oprávnenia a spôsob ukončenia inštancie. [Oficiálny postup a náklady](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-private-edition/deploying-a-sandbox-system_a25d045d-9424-4c6a-a4e6-6a843272bfa6). |
| ☁️ [SAP Business Technology Platform - Trial](https://developers.sap.com/tutorials/cp-trial-quick-onboarding/) | Vývojové a integračné služby, Cloud Foundry, ABAP a Kyma podľa aktuálnej ponuky | Trial je časovo a kapacitne obmedzený; SAP uvádza celkovú dobu do 90 dní. Free Tier v zmluvnom účte je iný režim než trial. Overte [pravidlá Trial Accounts and Free Tier](https://help.sap.com/docs/btp/sap-business-technology-platform/trial-accounts-and-free-tier). |
| 🧑‍💻 [SAP BTP ABAP Environment - Trial](https://developers.sap.com/tutorials/abap-environment-trial-onboarding) | Moderný vývoj ABAP Cloud s ADT v Eclipse | Vhodné na ABAP, CDS a RAP; nejde o hotový ECC ani S/4HANA s aktivovanými podnikovými modulmi. Dostupnosť závisí od regiónu, kvót, účtu a služieb. |
| 🗄️ [SAP HANA Cloud](https://developers.sap.com/tutorials/hana-cloud-mission-trial-1?embed=full) | Cloudová databáza vhodná na SQL, dátové modely a analytické úlohy | Trial/free tier majú obmedzenia kapacity a funkcií. [Nasadenie SAP HANA Cloud](https://developers.sap.com/tutorials/hana-cloud-deploying) vyžaduje vytvorenie databázovej inštancie a oprávnenia v BTP. Nevytvorí ERP, moduly FI, MM, SD ani PP. |
| 🔑 [SAP Software Download Center](https://support.sap.com/en/my-support/software-downloads.html) | Oficiálne klienty a inštalačné médiá v rozsahu oprávnenia | Prístup k licencovanému softvéru sa riadi zmluvou, licenciou a právami účtu S-user. Bez oprávneného servera nie je klient SAP GUI samostatne použiteľným ERP. |

Skôr než získate prístup, vyberte si konkrétny modul, verziu produktu, typ rozhrania a potrebnú podnikateľskú rolu. Ak sa napríklad učíte klasické transakcie `ME21N` alebo `MD04`, overte ich dostupnosť v konkrétnej ECC alebo S/4HANA inštancii. Ak sa učíte súčasné Fiori aplikácie SAP S/4HANA Cloud Public Edition, hľadajte kurz a výukový systém pre túto edíciu. Na učenie HCM a miezd overte aj lokalizáciu.

### Ako sa Prihlásiť do SAP cez Mozilla Firefox a Ďalšie Prehliadače

| Rozhranie | Spôsob prístupu | Kedy je vhodné |
|---|---|---|
| 🖥️ SAP GUI for Windows | Desktopová aplikácia SAP Logon, následne pripojenie k serveru podľa údajov správcu | Klasické transakčné obrazovky ECC, aj vybrané S/4HANA scenáre; širšia podpora natívnych GUI funkcií. |
| 🌐 SAP GUI for HTML (WebGUI) | HTTPS adresa poskytnutá správcom, napríklad vo Firefox alebo inom podporovanom prehliadači | Práca s podporovanými klasickými transakciami cez webové rozhranie bez inštalácie SAP GUI for Windows. Rozsah sa môže líšiť. |
| 🧭 SAP Fiori Launchpad | Vlastná adresa launchpadu organizácie alebo tréningového poskytovateľa; prihlásenie v prehliadači | Moderné aplikácie usporiadané podľa roly; podľa konfigurácie môže launchpad sprístupniť aj klasické webové transakcie. |
| 🧰 SAP Business Client | Desktopové rozhranie kombinujúce SAP GUI a webové aplikácie | Organizácie používajúce obe používateľské rozhrania. |

1. Získajte od správcu, lektora alebo autorizovaného poskytovateľa adresu výukového systému, používateľský účet, prípadný mandant (SAP Client), prístupovú rolu a informáciu o VPN alebo jednotnom prihlásení (SSO).
2. V Mozilla Firefox otvorte presnú HTTPS adresu prideleného SAP GUI for HTML alebo SAP Fiori Launchpad. Ak je prístup chránený VPN či SSO, postupujte podľa pokynov organizácie.
3. Po prihlásení skontrolujte názov a verziu prostredia, mandant a to, či ste v schválenom tréningovom systéme. Pracujte iba s pridelenými testovacími dátami.
4. V SAP GUI for HTML použite podporovaný transakčný kód; vo Fiori vyhľadajte aplikáciu dostupnú pre vašu rolu. Ak transakciu alebo aplikáciu nevidíte, môže byť v danej edícii nedostupná, neaktivovaná alebo mimo pridelených oprávnení.
5. Pre kompatibilitu prehliadača a aplikácií sa riaďte dokumentáciou konkrétnej verzie a dokumentáciou platformovej kompatibility uvedenou nižšie. Nie všetky funkcie SAP GUI for Windows fungujú rovnako v SAP GUI for HTML.

Mozilla Firefox je iba používateľské rozhranie na prístup k serveru. Nemá v sebe SAP ERP, databázu ani potrebné licencie. Neexistuje jedna univerzálna verejná prihlasovacia adresa do všetkých SAP systémov. Administrátor musí pre WebGUI sprístupniť príslušnú službu na aplikačnom serveri; Fiori aplikácie vyžadujú správne nastavené služby a používateľské roly. Nepripájajte sa k cudzím serverom bez oprávnenia.

Oficiálne zdroje: [SAP Learning - ICF a SAP GUI for HTML](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite/using-the-internet-communication-framework-icf-), [SAP Help - Browser and Platform Support](https://help.sap.com/docs/SAPUI5/d625376e710e40cb9d40e43e1b02933b/74b59efa0eef48988d3b716bd0ecc933.html), [SAP Learning - Using SAP Fiori Launchpad](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite/using-sap-fiori-launchpad_a9103226-f903-4afb-b471-c07be29c59e3) a [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/).

### Externé Tréningové Systémy s Prístupom k SAP

Ak nemáte školský, firemný ani oficiálny výukový účet, existujú komerčné služby ponúkajúce časovo obmedzený vzdialený prístup k reálnym výukovým inštanciám. Ide o samostatných poskytovateľov, nie o bezplatné servery spravované SAP SE. Nasledujúce možnosti vychádzajú z aktuálnych verejných ponúk poskytovateľov overených 27. decembra 2026. Pred objednaním skontrolujte zmluvu, licenčný rozsah, verziu systému, práva, dostupnosť modulu a cenu; samotné uvedenie ponuky nie je zárukou nezávislého overenia licencie, technického stavu ani odporúčaním na nákup.

| Poskytovateľ | Deklarovaná ponuka | Overenie pred objednaním |
|---|---|---|
| 🌐 [Michael Management - SAP Sandbox Access](https://www.michaelmanagement.com/pages/sap-sandbox-access) | Platený prístup k SAP ECC 6.0 a S/4HANA, individuálne zdieľané účty, vyhradení mandanti a servery podľa plánu. | Presná verzia, modul a oprávnenia; GUI alebo webový prístup závisí od plánu. Vývoj, konfigurácia a administrácia môžu vyžadovať iný plán. |
| 🏢 [IDES24 - SAP Access for Individuals & Freelancers](https://www.ides24.de/en/individuals) | Deklaruje výukové prostredia SAP ECC 6.0 a S/4HANA pre jednotlivcov a konzultantov; uvádza viacero podnikových oblastí. | Potvrďte konkrétnu verziu, dostupnosť zamýšľaného modulu alebo Fiori aplikácie, typ účtu a dohodnutý rozsah použitia. |
| 📦 [Trellia - SAP System Access](https://trellia.com/sap-access) | Uvádza S/4HANA, ECC 6.0, BW/4HANA a BTP; podľa systému GUI, WebGUI alebo Fiori. | Overte edíciu, aktivované moduly, dostupné transakcie, trvanie prístupu, obmedzenia a oprávnenie na využitie pri školení. |

Pred zaplatením si nechajte **písomne potvrdiť** konkrétnu verziu SAP, aktivované moduly, dostupnosť konkrétnych transakcií a Fiori aplikácií, povolenia na zmeny, režim zdieľania testovacích dát, dobu platnosti účtu, licenčný rozsah, cenu a podmienky obnovenia/zrušenia. Ak ste lektor, overte pri výučbe aj to, či každý účastník potrebuje vlastný účet a či zmluva umožňuje využitie vo vašom vzdelávacom scenári. Neprihlasujte sa cez verejne zdieľané účty a nevkladajte do externého tréningového systému reálne zákaznícke, personálne ani účtovné údaje.

### Ktorú Možnosť si Vybrať

1. **Začiatočník bez prístupu:** bezplatné materiály SAP Learning a obmedzený S/4HANA Public Edition Basic Trial.
2. **Študent alebo vysokoškolský pedagóg:** najprv preveriť oprávnenie na SAP Learning Hub Student Edition a dostupnosť vhodného practice system.
3. **Konzultant alebo funkčný používateľ:** firemný sandbox alebo SAP Learning Hub practice system zodpovedajúci modulu a verzii; prípadne zmluvne overený externý tréningový systém.
4. **ABAP vývojár:** SAP BTP ABAP Environment a ADT; klasické ECC cvičenia vyžadujú osobitný oprávnený ABAP/ECC systém.
5. **Databázový špecialista:** SAP HANA Cloud Trial/Free Tier na databázové úlohy a Database Explorer; ERP scenáre potrebujú samostatné ERP prostredie.
6. **SAP Basis administrátor:** oprávnená firemná inštancia alebo individuálny sandbox/CAL s vhodnými administrátorskými právami a dohodnutými licenčnými podmienkami. Bežný zdieľaný tréningový účet obvykle nestačí na správu systému.

### 🖼️ Ukážky systémov SAP ECC a SAP HANA

Klasické rozhranie SAP GUI je typické pre pracovné postupy SAP ECC. SAP HANA Database Explorer je samostatný databázový nástroj, nie rozhranie modulu PP. Ukážky sú z oficiálnych verejných vzdelávacích zdrojov SAP, nie zo zákazníckeho systému.

- [SAP Help - MD04, Stock/Requirements List, SAP ERP 6.03 (ECC)](https://help.sap.com/docs/SAP_ERP/40951affb8ec4bd7acafbd19c2f23a23/16978eeb560e4ed4b8799f9c408244d4.html)
- [SAP Help - CO03, zobrazenie výrobnej zákazky, SAP ERP 6.0 EHP4 (ECC)](https://help.sap.com/docs/SAP_ERP_SPV/5366c1154ae5450eb1f6f63f3bf4abd2/5fcdb65334e6b54ce10000000a174cb4.html)
- [SAP Help - autentická snímka klasického SAP GUI MD04, strana 17 dokumentu](https://help.sap.com/doc/80c6ad471d2d42598c766e3ef5c1fac4/2020.1/en-US/ERM-EN-PUBLIC.pdf#page=17). Zdroj ukazuje klasické GUI; presné vydanie ERP na snímke nie je uvedené.

**SAP HANA Cloud - Database Explorer**

![Oficiálna snímka SAP HANA Cloud Database Explorer, dialóg verzie](https://raw.githubusercontent.com/sap-tutorials/Tutorials/master/tutorials/hana-dbx-overview/dbx-hana-cloud-version.png)

**SAP HANA - Database Explorer v on-premise prostredí**

![Oficiálna snímka SAP HANA Database Explorer on-premise, dialóg verzie](https://raw.githubusercontent.com/sap-tutorials/Tutorials/master/tutorials/hana-dbx-overview/dbx-on-premise-version.png)

Zdroj oboch neupravených obrázkov: [SAP Developers - SAP HANA Database Explorer Overview, krok 2](https://developers.sap.com/tutorials/hana-dbx-overview/), SAP SE alebo pridružená spoločnosť a prispievatelia projektu SAP Tutorials. [Licenčné označenie CC BY 4.0](https://github.com/sap-tutorials/Tutorials/blob/master/REUSE.toml), [text licencie](https://creativecommons.org/licenses/by/4.0/). Ide o snímky publikované v návode, nie o aktuálnu verziu vášho systému.

## 📚 Oficiálne zdroje

1. [SAP - What is SAP](https://www.sap.com/about/what-is-sap.html)
2. [SAP - What is ERP](https://www.sap.com/resources/what-is-erp)
3. [SAP - Software Downloads](https://support.sap.com/en/my-support/software-downloads.html)
4. [SAP - Software Trials](https://www.sap.com/products/free-trials.html)
5. [SAP - S/4HANA Advanced Trial](https://www.sap.com/products/s4hana-erp/on-prem-trial.html)
6. [SAP Cloud Appliance Library](https://cal.sap.com/)
7. [SAP Help Portal](https://help.sap.com/)
8. [SAP Learning - What is SAP S/4HANA Manufacturing](https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/what-is-sap-s-4hana-manufacturing_e287259e-1495-4384-a1cb-d77c107646d0)
9. [SAP Learning - Production Planning (SAP S/4HANA Cloud Public Edition)](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-manufacturing-production-planning)
10. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)
11. [SAP Learning - Practice systems support](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems)
12. [SAP Developer - Developer Trials and Downloads](https://www.sap.com/developer/trials-downloads.html)
13. [SAP Developer - BTP ABAP Environment Trial Onboarding](https://developers.sap.com/tutorials/abap-environment-trial-onboarding)

## 📖 Odporúčaná odborná literatúra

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

Odkazy vedú na stránky vydavateľstva SAP PRESS; ide o platené odborné knihy.

SAP a SAP S/4HANA sú označenia spoločnosti SAP SE. Materiály sú nezávislé výukové podklady, nie oficiálna dokumentácia alebo certifikačný materiál spoločnosti SAP.
