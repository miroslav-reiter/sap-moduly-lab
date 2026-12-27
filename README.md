# 🧪 SAP Moduly Lab

Praktické vzdelávacie laboratórium pre podnikové moduly **SAP ERP a SAP S/4HANA**. Obsahuje vysvetlenia podnikových procesov, prehľady kmeňových dát, transakcií a SAP Fiori aplikácií, úlohy konzultantov a modelové cvičenia s kontrolou výsledkov.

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
| 📦 **SAP MM** (Materials Management) | Nákup a materiálové hospodárstvo | Pripravuje sa |
| 🛒 **SAP SD** (Sales and Distribution) | Predaj a distribúcia | Pripravuje sa |
| 💰 **SAP FI** (Financial Accounting) | Finančné účtovníctvo | Pripravuje sa |
| 📊 **SAP CO** (Controlling) | Náklady a controlling | Pripravuje sa |
| ✅ **SAP QM** (Quality Management) | Riadenie kvality | Pripravuje sa |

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
> Repozitár neobsahuje SAP softvér, licencie, heslá ani prístupové údaje. Neposkytuje prístup do ERP. Všetky cvičenia používajú fiktívne dáta a zmeny vykonávajte iba v schválenom výukovom prostredí.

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

1. [Production Planning with SAP S/4HANA](https://www.sap-press.com/production-planning-with-sap-s4hana_6031/) - funkčné pokrytie PP, kmeňové dáta a výrobné scenáre.
2. [Material Requirements Planning with SAP S/4HANA](https://www.sap-press.com/material-requirements-planning-with-sap-s4hana_5861/) - materiálové plánovanie a MRP Live.
3. [Production Planning and Control with SAP ERP](https://www.sap-press.com/production-planning-and-control-with-sap-erp_4191/) - staršia generácia ERP, užitočná pri práci s ECC a klasickými transakciami.
4. [PP/DS with SAP S/4HANA](https://www.sap-press.com/ppds-with-sap-s4hana_5651/) - rozšírené plánovanie výroby a detailné rozvrhovanie.
5. [ABAP in the Cloud](https://www.sap-press.com/abap-in-the-cloud_5236/) - vývoj a prevádzka ABAP aplikácií v SAP BTP.
6. [ABAP RESTful Application Programming Model](https://www.sap-press.com/abap-restful-application-programming-model_6161/) - moderné vývojové techniky, CDS, implementácia správania a Fiori.

Odkazy vedú na stránky vydavateľstva SAP PRESS; ide o platené odborné knihy a nie o distribúciu ich obsahu.

SAP a SAP S/4HANA sú označenia spoločnosti SAP SE. Materiály sú nezávislé výukové podklady, nie oficiálna dokumentácia alebo certifikačný materiál spoločnosti SAP.
