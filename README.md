# 🧪 SAP Moduly Lab

Praktické vzdelávacie laboratórium pre podnikové moduly **SAP ERP (SAP ECC) a SAP S/4HANA**. Obsahuje vysvetlenia podnikových procesov, prehľady kmeňových dát, transakcií a SAP Fiori aplikácií, úlohy konzultantov a modelové cvičenia s kontrolou výsledkov.

## 🧭 Čo je SAP a na čo sa používa

SAP SE je spoločnosť vyvíjajúca podnikové informačné systémy. SAP ERP (Enterprise Resource Planning) je integrovaná softvérová platforma, pomocou ktorej firmy koordinujú svoje procesy a pracujú s navzájom prepojenými dátami. SAP nie je jeden samostatný program, ale ekosystém produktov, technológií a funkčných oblastí.

- 🏭 Výrobné podniky plánujú výrobné zákazky, kapacity, materiál a realizáciu výroby (PP).
- 📦 Nákup a logistika sledujú materiálové zásoby, dodávateľov a obstarávanie (MM).
- 🛒 Predaj spracúva objednávky zákazníkov a dodávky (SD).
- 💰 Účtovníctvo a controlling sledujú účtovné doklady, náklady a hospodársky výsledok (FI, CO).
- 💻 Vývojári rozširujú riešenia pomocou ABAP a moderných vývojových nástrojov.

SAP ECC (ERP Central Component) označuje jadro staršej generácie SAP ERP. SAP S/4HANA je novšia generácia ERP postavená na databáze SAP HANA. SAP GUI je klientské rozhranie a SAP Fiori je moderný používateľský zážitok založený na aplikáciách a rolách. Samotné nainštalovanie SAP GUI alebo ABAP Development Tools nezabezpečí prístup k ERP serveru.

[Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

## 🗂️ Moduly SAP

| Modul | Oblasť | Materiály |
|---|---|---|
| 🏭 **SAP PP** (Production Planning) | Plánovanie a riadenie výroby | [SAP PP - praktický sprievodca a cvičenia](SAP_PP.md) |
| 📦 **SAP MM** (Materials Management) | Nákup a materiálové hospodárstvo | [SAP MM - praktický sprievodca a cvičenia](SAP_MM.md) |
| 🛒 **SAP SD** (Sales and Distribution) | Predaj a distribúcia | [SAP SD - praktický sprievodca a cvičenia](SAP_SD.md) |
| 💰 **SAP FI** (Financial Accounting) | Finančné účtovníctvo | [SAP FI - praktický sprievodca a cvičenia](SAP_FI.md) |
| 📊 **SAP CO** (Controlling) | Náklady a controlling | [SAP CO - praktický sprievodca a cvičenia](SAP_CO.md) |
| ✅ **SAP QM** (Quality Management) | Riadenie kvality | [SAP QM - praktický sprievodca a cvičenia](SAP_QM.md) |

## 🔗 Prepojenie modulov v podniku

```mermaid
flowchart TD
    SD["🛒 SD: Predajný dopyt"] --> PP["🏭 PP: Plán výroby"]
    PP --> MM["📦 MM: Komponenty a zásoby"]
    PP --> EX["⚙️ Realizácia výroby"]
    MM --> EX
    EX --> QM["✅ QM: Kontrola kvality"]
    EX --> CO["📊 CO: Náklady"]
    MM --> FI["💰 FI: Účtovné doklady"]
    EX --> FI
    QM --> OUT["📦 Hotový výrobok"]
    classDef module fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef product fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class SD,PP,MM,EX,QM,CO,FI module;
    class OUT product;
```

Diagram je zjednodušený príklad výrobného podniku. Prepojenia, účtovné zápisy a kontrola kvality závisia od konkrétnej konfigurácie.

## 🚀 Rýchly štart

1. Otvorte [SAP PP](SAP_PP.md) a prejdite výrobné scenáre.
2. Vyberte si cvičenie a oboznámte sa s modelovými vstupmi.
3. Najprv pracujte so zobrazením dát a výpočtami mimo systému.
4. Ak máte oprávnené výukové SAP prostredie s modulom PP, overte transakcie alebo Fiori aplikácie pre svoju verziu a rolu.
5. Porovnajte výsledky s kontrolným riešením.

> [!IMPORTANT]
> Repozitár neobsahuje SAP softvér, licencie, heslá ani prístupové údaje. Neposkytuje prístup do ERP. Všetky cvičenia používajú testovacie dáta a zmeny vykonávajte iba v schválenom výukovom prostredí.

## 🖥️ SAP GUI, Fiori a lokálne laboratórium

Klasické transakcie SAP GUI a moderné aplikácie SAP Fiori nenahrádzajú jedna druhú automaticky. Ich dostupnosť závisí od nasadenia (SAP ERP, SAP S/4HANA On-Premise, Private Edition alebo Public Edition), konkrétnej verzie a používateľskej roly.

Samostatný [SAP Lab](https://github.com/miroslav-reiter/sap-lab) sa venuje inštalácii SAP NetWeaver AS ABAP Developer Edition (MiniSAP). Ide o vývojové laboratórium, nie o plnohodnotné ERP prostredie s výrobnými modulmi.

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
5. Ak nemáte prístup k systému, začnite modelovými úlohami v [SAP_PP.md](SAP_PP.md). Ich výpočtovú časť možno precvičiť aj bez ERP.

### ABAP - inštalácia a prvý vývojový projekt

1. Otvorte [SAP Developer Trials and Downloads](https://www.sap.com/developer/trials-downloads.html) a skontrolujte dostupnú edíciu; nevyužívajte neoverené zrkadlá starých obrazov.
2. Nainštalujte Eclipse a aktuálne [ABAP Development Tools](https://tools.hana.ondemand.com/#abap).
3. Vytvorte oprávnený BTP trial účet podľa [SAP návodu na ABAP Environment](https://developers.sap.com/tutorials/abap-environment-trial-onboarding) a vytvorte ABAP Cloud Project.
4. Prejdite [prvú ABAP konzolovú aplikáciu](https://developers.sap.com/tutorials/abap-environment-console-application). Pred prácou s firemnými dátami si overte oprávnenia a používajte výhradne schválené testovacie prostredie.
5. Historické lokálne MiniSAP prostredie je zdokumentované v [SAP Lab](https://github.com/miroslav-reiter/sap-lab); ak aktuálne platná licencia alebo archív už nie sú dostupné, zvoľte podporované cloudové vývojové prostredie. Nepoužívajte licenčné obchádzky.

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
