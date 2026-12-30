# 👥 SAP HCM (HR) - Human Capital Management

**SAP HCM (Human Capital Management)** je oblasť SAP pre personálnu administratívu a riadenie ľudských zdrojov. V klasickom SAP ERP (ECC) sa označuje aj ako SAP HR. Spája personálne kmeňové údaje, organizačnú štruktúru, pracovný čas, neprítomnosti a spracovanie miezd. V SAP S/4HANA existuje SAP Human Capital Management for SAP S/4HANA; SAP SuccessFactors je samostatná cloudová rodina riešení, nie iba iný názov pre klasickú transakciu PA30.

📚 [SAP Learning - Business Processes in SAP HCM on S/4HANA](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana)

## 📌 Na čo sa používa SAP HCM

- 👤 Založenie personálneho priradenia, evidencia pracovného pomeru a aktualizácia personálnych údajov
- 🏢 Organizácia pracovísk, pozícií, nadriadenosti a personálnych štruktúr
- 📅 Evidencia pracovných plánov, dochádzky, absencií a nárokov
- 💶 Vstupy do mzdového výpočtu a výmena údajov s ďalšími podnikovými procesmi
- 📊 Personálny reporting s platnosťou údajov k zvolenému dátumu
- 🔐 Riadenie oprávnení k citlivým personálnym a mzdovým informáciám

## 🧩 Základné funkčné oblasti

| Oblasť | Účel | Príklad |
|---|---|---|
| 👤 Personnel Administration (PA) | Personálne kmeňové dáta a personálne akcie | Nástup, preloženie, ukončenie |
| 🏢 Organizational Management (OM) | Časovo platné organizačné objekty a vzťahy | Pracovné pozície, oddelenia a nadradenosť |
| ⏱️ Time Management (PT) | Evidencia plánovaného a zaznamenaného pracovného času | Dovolenka, absencia, dochádzka |
| 💶 Payroll (PY) | Výpočet miezd podľa lokalizácie a pravidiel | Mzdový beh, kontrola výsledku |
| 📊 Reporting | Analýza personálnych údajov v oprávnenom rozsahu | Počet aktívnych priradení k dátumu |

Mzdám sa venuje samostatný [SAP Payroll Lab](../SAP_Payroll/SAP_Payroll.md). Funkčný rozsah závisí od nasadenia a licencie.

## 🏢 Organizačná a personálna štruktúra

| Jednotka alebo objekt | Význam | Testovací príklad |
|---|---|---|
| 🏛️ Company Code | Účtovný okruh | 1000 |
| 📍 Personnel Area | Personálna oblasť priradená účtovnému okruhu | BA01 |
| 🏬 Personnel Subarea | Podoblasť personálnej oblasti | ADM1 |
| 👥 Employee Group | Hlavná skupina zamestnancov | Aktívni |
| 🧑‍💼 Employee Subgroup | Podrobnejšia kategória v skupine | Administratíva |
| 🏢 Organizational Unit (O) | Organizačná jednotka v OM | Financie |
| 💼 Job (C) | Všeobecná kategória úloh a zodpovedností | Analytik |
| 🪑 Position (S) | Konkrétne pracovné miesto | Analytik SK |
| 👤 Person (P) | Osoba obsadzujúca pozíciu | Testovací pracovník |
| 🆔 Personnel Number | Číslo konkrétneho personálneho priradenia | 900001 |

Nie každá osoba má presne jedno personálne číslo. Pri viacerých súbežných priradeniach treba zohľadniť model systému. Organizačné objekty OM sa odlišujú od účtovnej a personálnej hierarchie. Pri aktívnej integrácii OM a PA môžu vybrané údaje prechádzať z obsadenej pozície do organizačného priradenia.

```mermaid
flowchart TD
    CC["🏛️ Účtovný okruh"] --> PA["📍 Personálna oblasť"]
    PA --> PS["🏬 Personálna podoblasť"]
    O["🏢 Organizačná jednotka"] --> S["🪑 Pozícia"]
    C["💼 Typ práce"] -.-> S
    S --> P["👤 Osoba"]
    PS -.-> I["🆔 Personálne priradenie IT0001"]
    P -.-> I
    classDef structure fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef out fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class CC,PA,PS,O,S,C,P structure;
    class I out;
```

📚 [SAP Learning - Outlining Structures in HCM](https://learning.sap.com/courses/time-management-in-sap-hcm-for-s-4hana/outlining-structures-in-hcm) a [Enhancing the Organizational Structure](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/enhancing-the-organizational-structure_d3c085d2-d04d-448f-987b-1d6e76d6f9c4)

## 📋 Infotypy a platnosť kmeňových dát

Infotyp je skupina súvisiacich personálnych údajov. Záznam obsahuje obdobie platnosti. Pri zmene od budúceho dátumu treba odlíšiť nový záznam od opravy nesprávneho údaja. Časové obmedzenia určujú, ktoré prekrývania alebo medzery sú prípustné.

| Infotyp | Typ údajov | Čo skontrolovať |
|---|---|---|
| 📝 0000 | Actions | Typ akcie, dátum a status |
| 🏢 0001 | Organizational Assignment | Pozícia, pracovisko, personálne priradenie |
| 👤 0002 | Personal Data | Oprávnenosť spracovania a kvalita údajov |
| 🕒 0007 | Planned Working Time | Pracovný režim a platnosť |
| 💶 0008 | Basic Pay | Schválený záznam a účinnosť |
| 📅 2006 | Absence Quotas | Nárok, jednotku času a platnosť |

Nie všetky infotypy sa používajú v každom systéme. Citlivé údaje neexportujeme do verejných dokumentov a pri testovaní používame iba testovacie identifikátory.

📚 [SAP Learning - Evaluating Infotype Attributes](https://learning.sap.com/courses/master-data-configuration-in-sap-hcm-for-s-4hana/evaluating-infotype-attributes_ce112f23-09ec-4cac-8538-45f5c0baec3d)

## 🔄 Personálny proces od nástupu po reporting

```mermaid
flowchart TD
    A["📋 Schválený nástup"] --> B["🏢 Platná pozícia a priradenie"]
    B --> C["👤 Personálna akcia"]
    C --> D["🗂️ Povinné infotypy"]
    D --> E{"Údaje úplné a schválené?"}
    E -->|Nie| F["⚠️ Oprava v oprávnenom procese"]
    F --> D
    E -->|Áno| G["⏱️ Evidencia pracovného času"]
    G --> H["💶 Vstup do Payroll"]
    H --> I["📊 Kontrola a reporting"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef warning fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class A,B,C,D,G,H normal;
    class I success;
    class E,F warning;
```

### 📅 Časové údaje

Pri práci s dochádzkou odlišujeme plánovaný pracovný čas, zaznamenanú prítomnosť, neprítomnosti a nároky. Časové vyhodnotenie môže podľa konfigurácie spracovať údaje pre mzdy a kontrolu času. Samotné zaznamenanie neprítomnosti nie je dôkazom, že bola schválená alebo správne zohľadnená v mzde.

📚 [SAP Learning - Evaluating Time Data](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/evaluating-time-data_ef9c0484-51c4-4619-a600-aef9e465fb88)

## ⌨️ Najpodstatnejšie transakcie SAP HCM

> [!IMPORTANT]
> Pre klasický SAP GUI v ECC a SAP HCM for SAP S/4HANA. Dostupnosť a rozsah závisia od edície, konfigurácie, krajiny a oprávnenia. Cvičenie začíname zobrazením testovacích záznamov.

| Transakcia | Účel | Kontrolný výstup |
|---|---|---|
| 🟢 `PA20` | Display HR Master Data - zobrazenie personálnych kmeňových dát | Identifikátor, infotyp, dátum platnosti |
| 🟠 `PA30` | Maintain HR Master Data - údržba personálnych kmeňových dát | Schválený nový alebo opravený záznam, bez neželaného prepísania |
| 🔵 `PA40` | Personnel Actions - personálne akcie, napr. nástup alebo preloženie | Správny typ akcie, účinnosť, požadované nadväzujúce infotypy |

📚 [SAP Help - Working with the Object Manager](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/cc38e153a217424de10000000a174cb4.html?profile=20015312) a [SAP Help - Managing Infotype Menus (ERP HCM)](https://help.sap.com/docs/ERP_HCM/a2ea466742c4424a9d4063faedf19d93/d0d050d3c2e24a1e8fcb342dae94c6e5.html?locale=en-US&state=PRODUCTION&version=6.06.latest)

### 🖥️ Autentické ukážky SAP

[SAP Learning - Entering New Employee Data](https://learning.sap.com/courses/master-data-configuration-in-sap-hcm-for-s-4hana/entering-new-employee-data_bfedb0cb-3ad1-4e8c-a90f-ae48a06cd415) obsahuje ukážky skutočného rozhrania personálnych akcií a infotypov. Obrazovky sa môžu líšiť medzi verziami.

## 🔗 Integrácie

| Oblasť | Príklad |
|---|---|
| 💶 Payroll | Personálne priradenia, mzdové a časové vstupy |
| 📊 CO | Nákladové strediská a priradenie personálnych nákladov |
| 💰 FI | Účtovanie mzdových nákladov podľa schváleného procesu |
| 🏭 PP a PS | Schválené záznamy pracovného času v integračných scenároch |
| 📈 BW | Oprávnený personálny reporting, agregácie a oprávnenia |

## 👨‍💻 Kto je a čo robí SAP HCM konzultant

| Činnosť | Výstup |
|---|---|
| 🔎 Analýza procesov | Mapa nástupu, zmien, evidencie času a ukončenia |
| ⚙️ Konfigurácia | Návrh personálnych akcií, povinných infotypov a štruktúr |
| 🧩 Migrácia | Mapovanie zdrojových polí, kontrola platností, protokol testov |
| 🔗 Integrácia | Prepojenie OM, PA, PT, PY, FI/CO podľa projektu |
| 🧪 Testovanie | Pozitívne, negatívne a hraničné prípady vrátane zmien dátumov |
| 🔐 Bezpečnosť | Požiadavky na prístup podľa pracovnej roly, testy prístupov |
| 🎓 Školenie a podpora | Návody, evidencia incidentov a bezpečný návrh nápravy |

## 🧪 Praktický SAP HCM lab

Používajte výhradne testovacie údaje a neprodukčný systém s povolením. Na papieri alebo v tabuľkovom procesore možno vyriešiť všetky modelové úlohy bez SAP licencie.

### 👤 Cvičenie 1 - Personálne priradenie

| Personálne číslo | Nákladové stredisko | Pozícia | Platnosť od | Platnosť do |
|---|---|---|---|---|
| 900001 | CC100 | ANALYST-A | 1.1.2027 | 30.6.2027 |
| 900001 | CC200 | ANALYST-B | 1.7.2027 | 31.12.9999 |

**Zadanie:** Určite stav k 30.6. a 1.7., skontrolujte medzeru alebo prekrytie, vysvetlite ako overíte IT0001 v PA20. **Kontrola:** 30.6. platí CC100, 1.7. CC200; bez medzery v uvedenom modeli.

### 🧩 Cvičenie 2 - Dátová kvalita

Nástup pracovníka 900002 je 1.3.2027; testovací IT0001 začína 2.3.2027. IT0007 má správnu účinnosť 1.3.2027.

**Zadanie:** Rozlíšte nesúlad jedného dňa od chýbajúceho celého infotypu. Navrhnite, ako v povolenom prostredí overiť PA20, PA30 a výsledok schválenej personálnej akcie. **Kontrola:** minimálne prvý deň nemá v modeli platný IT0001; neprepisujte históriu bez zistenia príčiny.

### 🏢 Cvičenie 3 - Organizácia a pozícia

Jednotka FIN má dve pozície po 1,0 plánovaného úväzku. Jedna je obsadená na 1,0 a druhá na 0,5.

**Zadanie:** Vypočítajte plánovanú a obsadenú kapacitu, nakreslite väzbu O - S - P. **Kontrola:** 2,0 plánované, 1,5 obsadené, 0,5 rozdiel. Ide o zjednodušený model, nie univerzálny výpočet obsadenosti SAP.

### ⏱️ Cvičenie 4 - Plánovaný pracovný čas

Testovací týždeň 40 hodín. Evidované 32 hodín práce a 8 hodín schválenej neprítomnosti. **Zadanie:** Overte súčet, rozlíšte stav schválenia, vysvetlite, prečo tento súčet sám neurčuje mzdu. **Kontrola:** 40 hodín pokrytých; mzdová interpretácia závisí od typu a pravidiel neprítomnosti.

### 🔐 Cvičenie 5 - Test oprávnení

Používateľ A má oprávnenie na personálne zobrazenie iba oddelenia FIN; používateľ B má rolu pre časové údaje bez miezd. **Zadanie:** Pripravte pozitívny, negatívny a hraničný test. **Kontrola:** A nemá vidieť údaje iného oddelenia; B nemá vidieť mzdové údaje bez výslovne pridelenej roly. Evidujte dôkazy bez osobných údajov.

## ✅ Kontrolný zoznam

- [ ] Poznám edíciu SAP, rolu a krajinu.
- [ ] Rozlišujem personálne číslo, organizačnú jednotku, pozíciu a typ práce.
- [ ] Kontrolujem platnosť infotypov pred i po účinnosti akejkoľvek zmeny.
- [ ] Rozlišujem PA, OM, PT a PY.
- [ ] Zmeny robím výhradne v oprávnenom neprodukčnom prostredí.
- [ ] Pri zdieľaní dôkazov nevkladám reálne osobné údaje.

## 🖼️ Autentické ukážky používateľského rozhrania

### 🔎 PA20 - zobrazenie personálnych kmeňových dát

![Autentická obrazovka SAP GUI PA20 s možnosťami vyhľadávania personálnych dát](https://learning.sap.com/service/media/topic/fb0c2025-f1bf-4447-a00a-47b8411808e8/S4HR05_2605_en-US_media/S4HR05_2605_en-US_images/U2_Srch_Dtl_B_Dp_Flxbl_Scr.png)

Obrazovka SAP HCM pre S/4HANA umožňuje používateľovi spresniť vyhľadávanie zamestnanca pomocou identifikačných a organizačných kritérií. V kurze si všimnite rozdiel medzi vyhľadaním personálneho záznamu a oprávnením zobraziť jeho konkrétny infotyp. PA20 slúži na zobrazenie, nie na úpravu kmeňových dát.

Zdroj: [SAP Learning - Displaying HR Master Data (PA20)](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/displaying-hr-master-data-pa20_aac1a6d3-26ba-4561-8935-656ae8939ab9).

### 📝 PA30 - údržba personálnych kmeňových dát

![Autentická obrazovka SAP GUI PA30 s vysvetlením tlačidiel pre prácu s infotypmi](https://learning.sap.com/service/media/topic/a3701771-f037-4f82-a657-2d06d7e3bd23/S4HR05_2605_en-US_media/S4HR05_2605_en-US_images/U2_HR_Mst_Dt_Mntn_Scr.png)

Oficiálna vzdelávacia ukážka SAP HCM pre S/4HANA kombinuje výrez skutočnej obrazovky PA30 s vysvetlením dostupných operácií. Pri úprave personálneho záznamu je dôležité rozlíšiť založenie nového infotypu, zmenu existujúceho záznamu, jeho kopírovanie a ukončenie platnosti. Výber operácie môže ovplyvniť históriu dát aj následné spracovanie miezd.

Zdroj: [SAP Learning - Maintaining HR Master Data (PA30)](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/maintaining-hr-master-data-pa30_dc88ec4d-4ff2-4a49-b27d-74cc86c85dd1).

> © 2026 SAP SE or an SAP affiliate company. All rights reserved. Snímky sú nezmenené, priamo z verejných vzdelávacích materiálov SAP Learning, a slúžia výlučne na vysvetlenie rozhrania. SAP a príslušné názvy produktov sú ochranné známky SAP SE alebo jeho pridružených spoločností. Nejde o materiál schválený ani sponzorovaný SAP. [Autorské práva SAP](https://www.sap.com/about/legal/copyright.html). Rok predstavuje aktuálny webový copyright; samostatný rok vyhotovenia obrazoviek nie je uvedený.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Business Processes in SAP HCM on S/4HANA](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana)
2. [SAP Learning - Identifying the Foundations of Time Management](https://learning.sap.com/courses/time-management-in-sap-hcm-for-s-4hana/identifying-the-foundations-of-time-management_f692dc4b-a25b-4ad3-8d70-dd4779959d14)
3. [SAP Learning - Setting Up Integration Switches](https://learning.sap.com/courses/organizational-management-in-sap-hcm-for-s-4hana/setting-up-integration-switches_e9ec9c3b-a158-4de4-98a2-6c14cec24242)
4. [SAP Help - Creating an Employee](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/4cef93946a0b48ec89533b3c34443b85/ad1844a95745436bb5d4147fdcf1391f.html)
5. [SAP Help - Actions Infotype I0000](https://help.sap.com/docs/help/8a5daf3cf34b436a8331c2d826a101fd/12cadc53b5ef424de10000000a174cb4.html)

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
