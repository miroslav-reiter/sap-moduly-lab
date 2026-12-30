# ⚙️ SAP System - SAP Basis a administrácia systémov

[← SAP Moduly Lab](../README.md) | [SAP Lab - inštalácia a ABAP](https://github.com/miroslav-reiter/sap-lab)

## 🧭 Čo je SAP System a SAP Basis

**SAP System** označuje konkrétne nasadený systém SAP, napríklad SAP ERP/ECC alebo SAP S/4HANA. Nie je to samostatný funkčný modul na rovnakej úrovni ako FI, CO, MM či PP. Profesijná oblasť SAP Basis pokrýva technickú správu, prevádzku a spoľahlivosť systému, na ktorom podnikové moduly fungujú.

SAP Basis administrátor zabezpečuje dostupnosť služieb, kontroluje stav aplikačných serverov, monitoruje procesy, úlohy na pozadí a chyby, spolupracuje pri správe prístupov, transportov a aktualizáciách. Technická správa je úzko prepojená s aplikáciami, databázou, operačným systémom, sieťovou infraštruktúrou a bezpečnosťou.

SAP System a SAP Basis sú v tomto laboratóriu spoločnou sekciou. SAP Basis v klasickom systéme AS ABAP nie je totožný s programovaním v ABAP, administráciou databázy SAP HANA ani s funkčným konzultingom. V cloudových edíciách sa zodpovednosti menia podľa zmluvy a modelu nasadenia.

## 🖥️ Architektúra systému SAP

```mermaid
flowchart TD
    U["Používateľ"] --> GUI["SAP GUI alebo Fiori"]
    GUI --> APP["ABAP aplikačné inštancie"]
    APP --> WP["Pracovné procesy"]
    APP --> ASCS["Centrálne služby AS ABAP"]
    WP --> DB["Databáza"]
    SUP["SAP Basis / IT prevádzka"] --> APP
    SUP --> ASCS
    SUP --> DB
```

Schéma znázorňuje zjednodušený AS ABAP systém, nie návod na produkčnú inštaláciu. Typy inštancií a ich rozdelenie závisia od konkrétnej topológie. Aplikačné servery obsluhujú používateľské a dávkové požiadavky; centrálne služby koordinujú komunikáciu a uzamykanie; databáza uchováva transakčné aj konfiguračné údaje.

| Prvok | Význam | Čo typicky kontroluje administrátor |
|---|---|---|
| 🆔 SID | Identifikátor SAP systému | Hodnota systému a kontext prihlásenia |
| 🏢 Client / Mandant | Logická jednotka v SAP systéme | Oddelenie klientových dát a oprávnenia |
| 🖥️ AS ABAP | Aplikačný server ABAP | Dostupnosť inštancií a pracovných procesov |
| ⚙️ Dispatcher | Rozdeľuje požiadavky na pracovné procesy | Čakanie a dostupnosť kapacít |
| 🧩 Work Process | Vykonáva úlohy v aplikačnom serveri | Typ, stav, vyťaženie |
| 🔐 Enqueue | Centrálne spravuje logické zámky | Činnosti s konfliktom zámkov |
| 🗄️ Database | Trvalé uloženie údajov | Dostupnosť, kapacita a výkon |
| 🌐 SAP GUI / Fiori | Používateľské rozhranie | Pripojenie, používateľský prístup a funkčnosť |

### Klasické ECC, S/4HANA a SAP HANA

| Technológia | Charakteristika |
|---|---|
| SAP ECC | Klasické ERP na AS ABAP; databáza závisí od nasadenia |
| SAP S/4HANA On-Premise | Novšia generácia ERP postavená na SAP HANA; správa závisí od topológie |
| SAP S/4HANA Cloud Private Edition | Riadené cloudové prostredie s dohodnutým rozdelením zodpovedností |
| SAP S/4HANA Cloud Public Edition | SaaS model; zákazník využíva podporované konfiguračné a administračné rozhrania |
| SAP HANA | Databázový systém; jeho administrácia vyžaduje samostatné kompetencie |
| SAP BTP ABAP Environment | Cloudové vývojové prostredie, nie plnohodnotný ECC systém |

Správca nepredpokladá, že všetky klasické GUI transakcie budú dostupné v každom cloudovom prostredí. Pred vykonaním operácie identifikuje konkrétny systém, verziu, oprávnenie a zodpovednú stranu.

## 🏗️ Prostredia, klienti a transporty

Typická trojsystémová infraštruktúra oddeľuje vývoj, testovanie a produkciu s cieľom znižovať riziká. Každý systém môže obsahovať viac klientov; mandant nie je automaticky samostatný server.

```mermaid
flowchart TD
    DEV["DEV - vývoj a schválené nastavenia"] --> TR["Transportná požiadavka"]
    TR --> QAS["QAS - integračné a akceptačné testy"]
    QAS --> R{"Testy a schválenie?"}
    R -->|Nie| DEV
    R -->|Áno| PRD["PRD - plánované nasadenie"]
    PRD --> M["Prevádzková kontrola"]
```

Transport Management System koordinuje prenos objektov a konfiguračných nastavení podľa transportnej krajiny. Zmena klientových a cross-client údajov má rozdielny rozsah. Zaznamenanie objektu do transportnej požiadavky ešte neznamená schválenie importu do produkcie. Po importe musí zodpovedný tím vyhodnotiť protokol importu a funkčné výsledky.

| Prostredie | Účel | Príklad práce |
|---|---|---|
| 🧪 SBX | Izolované cvičenie alebo prototyp | Preskúmanie možností bez zásahu do DEV |
| 💻 DEV | Vývoj a konfigurácia | Schválené úpravy objektov |
| 🧾 QAS | Testovanie a overovanie | Funkčné, integračné a akceptačné testy |
| 🏭 PRD | Produkčná prevádzka | Monitorovanie a riadené nasadenia |

Pred každým zápisom skontrolujte SID, klient, prostredie, požiadavku na zmenu a schválenie. Cvičenia nižšie nevyžadujú systémový reštart, databázové zálohy, zmenu oprávnení, import do produkcie, úpravu parametrov ani rušenie pracovných procesov.

## ⌨️ SAP transakcie pre systémovú správu

### Najdôležitejšie SAP transakcie pre každodennú kontrolu

| Kód | Anglický názov | Účel |
|---|---|---|
| `SM50` | Process Overview | Stav pracovných procesov aktuálnej aplikačnej inštancie |
| `SM37` | Background Job Monitoring | Vyhľadanie a kontrola úloh na pozadí |
| `ST22` | ABAP Runtime Error Analysis | Analýza krátkych výpisov chýb ABAP (short dumps) |

### Ďalšie typické nástroje

| Kód | Význam | Používanie |
|---|---|---|
| `SM51` | Zoznam aplikačných serverov | Zobrazenie inštancií a stavu |
| `SM66` | Globálny prehľad pracovných procesov | Kontrola procesov naprieč inštanciami |
| `SM21` | System Log | Analýza systémových upozornení |
| `STMS` | Transport Management System | Zobrazenie transportného prostredia a protokolov |
| `ST03N` | Workload Monitor | Analýza záťaže systému |
| `SU53` | Kontrola posledného neúspešného autorizačného overenia | Diagnostika vlastného oprávnenia; podľa situácie |
| `SU01` | User Maintenance | Správa používateľov; iba oprávnený správca |
| `PFCG` | Role Maintenance | Správa rolí riadeným procesom |
| `SPAM` | Support Package Manager | Správa podporných balíkov, nie bežné cvičenie |
| `SNOTE` | SAP Note Assistant | Správa relevantných servisných poznámok, pod kontrolou zmien |

V konkrétnom SAP vydaní a riadenom prostredí nemusí mať používateľ prístup ku všetkým nástrojom ani k ich funkciám zápisu. Diagnostické obrazovky niekedy umožňujú aj nevratné zásahy. Na monitorovanie používajte zobrazenie a neklikajte na voľby rušenia, mazania alebo opakovaného spustenia bez schváleného postupu.

### Typy pracovných procesov

| Typ | Typické využitie |
|---|---|
| DIA | Interaktívne dialógové požiadavky |
| BTC | Úlohy na pozadí |
| UPD / UP2 | Spracovanie aktualizácií |
| SPO | Tlačové a spool úlohy |

Počet pracovných procesov neurčuje sám osebe výkon aplikácie. Dôležité je rozloženie pracovnej záťaže, odozva databázy, čakanie, pamäť a povaha vykonávaných činností. Dlhý čas vykonávania procesu nie je automatický dôkaz jeho zaseknutia.

## 🩺 Postup diagnostiky

```mermaid
flowchart TD
    A["Hlásený problém"] --> B["Urči SID, klient, čas a rozsah"]
    B --> C["Získaj monitorovacie údaje"]
    C --> D{"Zasiahnutá služba?"}
    D -->|Dialóg| E["SM50 / SM66 / ST03N"]
    D -->|Dávka| F["SM37"]
    D -->|ABAP chyba| G["ST22 / SM21"]
    E --> H["Porovnanie s časom incidentu"]
    F --> H
    G --> H
    H --> I["Zdokumentuj dôkazy a eskaluj vlastníkovi"]
```

Pri chybách najprv identifikujte, či ide o jediného používateľa, konkrétnu transakciu, klienta alebo viac aplikačných inštancií. Správca vyhodnocuje existujúce monitorovanie a protokoly. Zabezpečte, aby sa zákaznícke údaje, osobné údaje, výpisy pamäte, názvy používateľov či interné detaily z diagnostiky nezdieľali mimo oprávneného tímu.

### Bežné situácie

| Príznak | Prvá kontrola | Ďalší postup |
|---|---|---|
| Jeden používateľ nemôže spustiť transakciu | Presný čas a hlásenie, vlastná kontrola SU53 | Bez svojvoľného pridelenia širokej roly |
| Denná dávka nedodala report | SM37, stav a dostupný job log | Overiť závislosti a vlastníka úlohy |
| Transakcia ukončila spracovanie chybou | ST22, čas chyby a relevantný kontext | Eskalovať aplikačnému alebo vývojovému tímu |
| Viac používateľov má pomalú odozvu | SM50/SM66, trend ST03N | Porovnať obdobie s normálnou prevádzkou |
| Funkčná chyba po zmene | STMS a schválená požiadavka | Porovnať výsledky testovania a plán nápravy |

## 👩‍💼 Čo robí SAP Basis administrátor

1. Monitoruje dostupnosť systémov a centrálne služby.
2. Vyhodnocuje systémové udalosti, pracovné procesy, chyby ABAP a úlohy na pozadí.
3. Koordinuje schválené nasadenia, transporty, aktualizácie a údržbu.
4. Spolupracuje s databázovými, sieťovými, bezpečnostnými a aplikačnými tímami.
5. Pomáha pri riešení incidentov, kapacitnom plánovaní a podpore používateľov.
6. Dokumentuje štandardné postupy, prevádzkové kontroly a návratové scenáre.
7. Dodržiava rozdelenie zodpovedností a zásadu minimálnych oprávnení.

Funkčný konzultant PP alebo MM vysvetľuje proces a konfiguruje jeho pravidlá; Basis administrátor sa stará o technické prostredie, v ktorom procesy bežia. ABAP vývojár analyzuje a implementuje schválené aplikačné zmeny. Zodpovednosti sa môžu prekrývať, ale nie automaticky nahrádzať.

## 🧩 Praktické cvičenia

Všetky dáta nižšie sú testovacie. Úlohy môžete vyriešiť aj bez prístupu do SAP. V autorizovanom laboratóriu používajte iba zobrazenie a údaje pridelené správcom.

### Cvičenie 1 - Rozpoznanie prostredia

Dostali ste požiadavku na test výstupu MM. Používateľ poskytol prístup k systému `QAS`, mandant 200, s rolou na zobrazenie. Ako overíte, že nejde o produkčné prostredie?

**Riešenie:** Skontrolujte informácie o systéme a mandante podľa prihlásenia alebo System → Status; porovnajte s dokumentáciou organizácie. Overte rozsah testov a svoje oprávnenia. Označenie QAS samo osebe nie je dôvod na vykonávanie neschválených zápisov.

### Cvičenie 2 - Pracovné procesy

V testovacom prehľade SM50 vidíte 8 DIA procesov, z nich 6 vykonáva požiadavky, 2 čakajú. Jeden z aktívnych procesov trvá už 90 sekúnd.

**Riešenie:** Nepovažujte to automaticky za incident. Overte trend, dĺžku podobných požiadaviek, čas čakania, rozsah problému a ďalšie merania. Nezrušte proces len podľa času. Zaznamenajte inštanciu a zodpovednosť; pri preukázanom probléme eskalujte.

### Cvičenie 3 - Dávkové spracovanie

| Úloha | Plán | Stav | Skončenie |
|---|---|---|---|
| TEST_MRP | 04:00 | Finished | 04:14 |
| TEST_REPORT | 04:30 | Cancelled | 04:32 |
| TEST_EXPORT | 05:00 | Released | - |

Ktorá úloha potrebuje bezprostrednú kontrolu? Prečo nemusí posledná úloha predstavovať chybu?

**Riešenie:** Najprv TEST_REPORT, pretože skončila stavom Cancelled. V SM37 overte job log, čas a závislosti. TEST_EXPORT môže ešte čakať na plánovaný čas alebo podmienku; stav Released sám osebe nepreukazuje poruchu. Opakované spustenie vyžaduje schválenie a posúdenie možných duplicitných výstupov.

### Cvičenie 4 - Analýza short dump

Používateľ v čase 10:17 nahlásil chybu v testovacej transakcii. V ST22 nájdete súvisiaci výpis a ďalšie výpisy z odlišných časov.

**Riešenie:** Vyberte výpis, ktorý zodpovedá klientovi, času, kontextu a relevantnému používateľovi. Zaznamenajte typ runtime chyby, čas, program a stručný opis bez citlivého obsahu. Nevkladajte celý výpis na verejný GitHub. Odovzdajte incident zodpovednému ABAP alebo aplikačnému tímu.

### Cvičenie 5 - Transportný postup

Zmena TEST-TR-001 obsahuje konfiguračnú úpravu a jeden programový objekt. V QAS zatiaľ neprešli akceptačné testy. Vedúci projektu chce mať zmenu v produkcii.

**Riešenie:** Import do PRD ešte nie je pripravený. Dokumentujte neúspešný test, opravte zmenu v DEV riadeným postupom, zopakujte integračné testy a získajte schválenie. Kontrolujte protokoly transportu a vyhodnoťte závislosti. Prejdenie transportu bez technickej chyby nenahrádza funkčný test.

### Cvičenie 6 - Štruktúrovaný záznam incidentu

Vypracujte záznam pre náhle spomalenie výrobných transakcií od 11:10 do 11:28. Vstupy: SID QAS, mandant 200, viac používateľov, dve inštancie, bez výpisu ST22 v uvedenom čase.

**Riešenie:** Zapíšte rozsah, interval, presné hlásenie, výsledky SM50/SM66 a dostupný trend ST03N. Absencia výpisu ST22 nepreukazuje, že problém neexistuje. Vytvorte hypotézy (aplikačná záťaž, databázová odozva, externá závislosť), jasne ich odlíšte od dôkazov a požiadajte oprávnených vlastníkov o cielenú analýzu.

## ✅ Kontrolný zoznam

- [ ] Správny SID, klient a kontext prihlásenia
- [ ] Oprávnenie k požadovanej kontrole
- [ ] Jasný čas, časové pásmo a rozsah incidentu
- [ ] Stav inštancií, pracovných procesov a dávok
- [ ] Príslušné systémové a aplikačné protokoly
- [ ] Žiadna nevyžiadaná zmena systému alebo oprávnení
- [ ] Rozlíšené dôkazy, hypotézy a ďalšie kroky
- [ ] Dokumentované schválenie pred zmenou prevádzky

## 🖼️ Autentické obrazovky SAP GUI - technická administrácia

Nasledujúce snímky sú skutočné obrazovky z verejných výukových lekcií SAP Learning pre SAP S/4HANA a SAP Business Suite. Nejde o výstupy vlastného produkčného systému. Konkrétne vydanie SAP ECC pri snímkach nie je doložené, preto ich neoznačujeme ako snímky ECC. Snímky sú vložené z oficiálneho zdroja bez akejkoľvek úpravy na výlučne vzdelávacie účely.

### SM37 - Simple Job Selection

![SM37 - Simple Job Selection - autentická snímka zo SAP Learning](https://learning.sap.com/service/media/topic/b4422dc6-0c76-46fe-81d1-9fb051cc1ff9/TADM12_24_en-US_media/TADM12_24_en-US_images/Job_Selection.png)

Výber dávkových úloh podľa názvu, používateľa, stavu a časového intervalu. Na snímke si všimnite kritériá výberu, nie možnosti zásahu do vykonávania úloh.

[Oficiálny zdroj SAP Learning - Monitoring Background Processing](https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/monitoring-background-processing-1), časť **Monitoring Jobs**, prvá snímka (Simple Job Selection).

### SM37 - Job Overview

![SM37 - Job Overview - autentická snímka zo SAP Learning](https://learning.sap.com/service/media/topic/b4422dc6-0c76-46fe-81d1-9fb051cc1ff9/TADM12_24_en-US_media/TADM12_24_en-US_images/JobMonitoring.png)

Výsledný prehľad úloh v SAP GUI ukazuje stav, trvanie, čas spustenia a prístup k protokolu. Pri práci iba na zobrazenie možno v príslušnom prostredí použiť aj `SM37DISP`.

[Oficiálny zdroj SAP Learning - Monitoring Background Processing](https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/monitoring-background-processing-1), časť **Monitoring Jobs**, druhá snímka (Job Overview).

© 2024 SAP SE or an SAP affiliate company. All rights reserved. Snímky sú z oficiálnych vzdelávacích materiálov SAP Learning, komentár je nezávislý a nevyjadruje partnerstvo ani schválenie zo strany SAP. SAP, SAP ERP, SAP S/4HANA, SAP HANA, SAP Business Suite, SAP Fiori a SAP GUI sú označenia SAP SE alebo jeho pridružených spoločností.

[Podmienky použitia snímok a autorských materiálov SAP](https://www.sap.com/about/legal/copyright.html)

## 📚 Oficiálne zdroje

1. [SAP Learning - Technical Implementation and Operation I](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite)
2. [SAP Learning - Technical Implementation and Operation II](https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite)
3. [SAP Help - SAP Basis Daily Tasks](https://help.sap.com/docs/SUPPORT_CONTENT/basis/3354611716.html)
4. [SAP Help - Monitoring Work Processes with SM50](https://help.sap.com/docs/ABAP_PLATFORM_NEW/e067931e0b0a4b2089f4db327879cd55/5540dc7e46f949f581ba02a0d928391c.html)
5. [SAP Help - Background Processing (SM36/SM37)](https://help.sap.com/docs/SAP_NETWEAVER_700/12abd3db6c531014b524bf646cdec6ed/eda9bb3f8e236d3fe10000000a114084.html?locale=en-US&state=PRODUCTION&version=7.0.41)
6. [SAP Help - Log and Traces Transactions](https://help.sap.com/docs/SUPPORT_CONTENT/basis/3354611259.html?locale=en-US)
7. [SAP Learning - Client Concept](https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/client-concept-1)
8. [SAP Learning - System Landscape](https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/sap-system-landscape-1)
9. [SAP Learning - Software Logistics for AS ABAP](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite/describing-software-logistics-for-as-abap-based-sap-systems)
10. [SAP Learning - Imports Using TMS](https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/imports-using-tms-1)

## 📖 Odporúčaná literatúra

1. [SAP Transaction Codes](https://www.sap-press.com/sap-transaction-codes_4070/)
2. [SAP S/4HANA: An Introduction](https://www.sap-press.com/sap-s4hana_5973/)
3. [SAP HANA 2.0 Administration](https://www.sap-press.com/sap-hana-20-administration_5287/)

[Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)
