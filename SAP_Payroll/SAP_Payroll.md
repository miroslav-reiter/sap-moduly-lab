# 💶 SAP Payroll - Mzdové spracovanie

**SAP Payroll (PY)** je funkčná oblasť SAP HCM, ktorá spracúva mzdy a súvisiace výsledky za konkrétne mzdové obdobie. Nie je univerzálnym samostatným ERP modulom s identickými pravidlami vo všetkých krajinách. V klasickom SAP ERP (ECC) aj SAP HCM for SAP S/4HANA využíva personálne a časové vstupy, mzdové schémy a pravidlá platné pre konkrétne nasadenie. SAP SuccessFactors Employee Central Payroll je ďalšia možnosť nasadenia s vlastnými integračnými scenármi.

Základ personálnej administratívy nájdete v [SAP HCM Lab](../SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management.md).

📚 [SAP Learning - Introducing SAP Payroll](https://learning.sap.com/courses/business-processes-in-hcm-payroll-for-s-4-hana/introducing-sap-payroll_ebc101a3-d3ae-4764-a197-51f5490ba033)

## 📌 Na čo sa používa SAP Payroll

- 💶 Výpočet hrubej a čistej mzdy podľa mzdových údajov, časových zložiek a platných pravidiel
- 🧾 Spracovanie odmien, príplatkov, náhrad a zrážok
- 📅 Organizácia mzdových behov podľa mzdových oblastí a období
- 🔁 Spätný prepočet pri opravách priradených k minulým obdobiam
- 📋 Kontrola výsledkov, chýb, rozdielov a výplatných dokladov
- 💰 Príprava účtovania a platobných výstupov v schválenom procese
- 🔐 Kontrolované spracovanie citlivých dát a oddelenie zodpovedností

## 🌍 Lokalizácie a rozdiely medzi edíciami

| Pojem | Čo znamená |
|---|---|
| 🇸🇰 PY-SK | Mzdová lokalizácia pre Slovensko; SAP dokumentuje slovenský program, výstupy a špecifické spracovanie |
| 🇨🇿 PY-CZ | Česká lokalizácia s vlastnými pravidlami |
| 🌐 International Payroll | Medzinárodné funkčné základy; nenahrádzajú legislatívnu lokalizáciu |
| 🏢 ECC | Klasický ERP HCM a lokalizácia podľa verzie, dostupných komponentov a podpory |
| 🖥️ SAP HCM for SAP S/4HANA | HCM v prostredí S/4HANA; kompatibilitu treba overiť pre konkrétnu edíciu |
| ☁️ Employee Central Payroll | Cloudová mzdová služba SAP SuccessFactors; integrácia a dostupnosť funkcií závisia od produktu a scenára |

Právne pravidlá, sadzby, vymeriavacie základy, formuláre a termíny sa menia. Slovenská lokalizácia je podporovaný aplikačný rozsah, nie dôkaz, že konkrétny systém obsahuje všetky aktuálne legislatívne aktualizácie. Tento materiál je technický a výukový, nie mzdové, daňové ani právne poradenstvo.

📚 [SAP Help - HCM Local Version for Slovakia - Payroll](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ba566f6093324c6b8acbd431787ca8ef/4525a853f93edb72e10000000a4450e5.html) a [SAP Help - ECC Country Versions](https://help.sap.com/docs/HR_RENEWAL/30a774850db543818d09f51c57eeff06/c999d652293c0026e10000000a4450e5.html?language=en-US&version=2.5.latest).

## 🧩 Kľúčové mzdové objekty a vstupy

| Objekt | Význam | Čo kontrolovať |
|---|---|---|
| 🆔 Personnel Number | Personálne priradenie | Existenciu, stav a účinnosť |
| 📅 Payroll Area | Skupina spracúvaná podľa pravidiel mzdových období a termínov | Správnu oblasť a mzdové obdobie |
| 🧭 Payroll Control Record | Riadi obdobie, stav mzdového cyklu a limit retroaktivity | PA03, aktuálnosť, oprávnenia |
| 💵 Wage Type | Kód mzdovej zložky, napríklad odmeny alebo zrážky | Zdroje, účinnosť a spôsob spracovania |
| 📋 Payroll Schema | Postup výpočtu vrátane funkcií a pravidiel | Krajinu, parameter, platnú konfiguráciu |
| 🧮 Personnel Calculation Rule (PCR) | Pravidlo spracovania mzdových zložiek | Hranice, podmienky a očakávaný výstup |
| 🗂️ Payroll Results | Vypočítané výsledky za konkrétne obdobie | Výsledok, status, rozdiely, súčet |
| 🔁 Retroactive Accounting | Prepočet relevantných minulých období | Dátumy a limity na úrovni oblasti a osoby |
| 📊 Posting to Accounting | Účtovná integrácia | Priradenie účtov, strediska, vyrovnanie dokladu |

Vstupné infotypy HCM môžu obsahovať napríklad IT0001 (organizačné priradenie), IT0007 (plánovaný pracovný čas), IT0008 (základná mzda) a IT0003 (mzdový status). Presný okruh infotypov závisí od nasadenia a krajiny.

📚 [SAP Learning - Processing Payroll](https://learning.sap.com/courses/payroll-configuration-in-sap-hcm-for-s-4hana/processing-payroll_cef503b4-d61f-4c5b-be5a-4776fa114583) a [Identifying Additional Organization Assignments](https://learning.sap.com/courses/master-data-configuration-in-sap-hcm-for-s-4hana/identifying-additional-organization-assignments_c5621202-b09b-45ef-9834-1638ef71b7db)

## 🔄 Proces spracovania miezd

```mermaid
flowchart TD
    A["👤 Schválené personálne dáta"] --> B["⏱️ Čas a mzdové vstupy"]
    B --> C["📋 Kontrola obdobia a lokalizácie"]
    C --> D["🧪 Simulácia miezd"]
    D --> E{"Výsledok správny?"}
    E -->|Nie| F["⚠️ Analýza a oprava chyby"]
    F --> D
    E -->|Áno| G["✅ Schválený produktívny beh"]
    G --> H["🧾 Kontrola mzdových výsledkov"]
    H --> I["🔐 Ukončenie podľa procesu"]
    I --> J["💰 Schválené účtovné a platobné výstupy"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef warning fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class A,B,C,D,H normal;
    class G,I,J success;
    class E,F warning;
```

Poradie následných výstupov sa môže líšiť podľa podnikového nastavenia. Simulácia, produktívny beh, mzdový doklad, účtovanie v FI a samotná platba nie sú totožné kroky. Jeden úspešný krok nedokazuje dokončenie ďalších.

### 🧮 Hrubá a čistá mzda

Hrubý výsledok zohľadňuje relevantné príjmové zložky; čistý výsledok zahŕňa príslušné zrážky podľa konfigurácie a platných pravidiel. Rôzne mzdové zložky môžu mať odlišné daňové a odvodové vlastnosti. Odpovedajúce kódy mzdových zložiek preto neurčujeme iba podľa ich názvu. Náklady zamestnávateľa nemožno zamieňať s hrubou alebo čistou mzdou.

### 🔁 Spätné prepočty

Ak nastane povolená zmena minulého obdobia ovplyvňujúca mzdu, systém môže vyhodnotiť spätný prepočet a rozdiel oproti predchádzajúcim výsledkom. Rozhodujú aj limity retroaktivity mzdovej oblasti a pracovníka, dátum účinnosti a ďalšie podmienky. Oprava minulej mzdy sa nesmie zamieňať za ľubovoľné prepisovanie historických výsledkov.

📚 [SAP Learning - Running Payroll with Retroactive Accounting](https://learning.sap.com/courses/business-processes-in-hcm-payroll-for-s-4-hana/running-payroll-with-retroactive-accounting_d680d932-166d-47a6-a56e-cb759220a1e1)

## ⌨️ Najpodstatnejšie transakcie SAP Payroll

> [!IMPORTANT]
> Pre klasické GUI transakcie SAP ERP HCM alebo SAP HCM for SAP S/4HANA. Kódy s prefixom PC00_M31 sa vzťahujú na slovenskú lokalizáciu, nie na všetky krajiny. Overte funkčnú dostupnosť a povolenie v konkrétnej verzii. Tento lab nespúšťa produktívny mzdový beh.

| Transakcia | Úloha | Kontrola |
|---|---|---|
| 🟢 `PA03` (Display) | Payroll Control Record - zobrazenie stavu a obdobia mzdovej oblasti | Obdobie, status, limit retroaktivity; údržba má samostatné oprávnenia |
| 🧪 `PC00_M31_CALC_SIMU` | Payroll Simulation - Slovakia; slovenský program HSKCALCM, výsledok simulácie sa podľa SAP Help neukladá ako mzdový výsledok | Vybraný testovací pracovník, obdobie, log a chyby |
| 🟢 `PC_PAYRESULT` | Display Payroll Results - zobrazenie uložených mzdových výsledkov | Stav, príslušné obdobie, autorizované výsledky |

Slovenský produktívny výpočet má podľa SAP Help kód `PC00_M31_CALC`; uvádzame ho len pre rozlíšenie od simulácie. V inom národnom prostredí sa kód a schéma môžu líšiť. Zobrazenie uložených výsledkov cez PC_PAYRESULT nemožno zamieňať za výsledok práve spustenej neuloženej simulácie.

📚 [SAP Help - Payroll Results (Slovakia)](https://help.sap.com/docs/PRODUCT_ID/e2456ce1796a44e7bf55811e67a03792/89a1b153010b3543e10000000a44538d.html), [SAP Help - Transaction Codes for Payroll](https://help.sap.com/docs/ERP_HCM/59aa85fa242147d288c26a09d15d61b5/fe4ddd538636424de10000000a174cb4.html) a [SAP Help - Payroll Control Record authorization](https://help.sap.com/docs/PRODUCT_ID/4946a4f5c2d7427c96d89242e1ff2d9a/a304dd5321e8424de10000000a174cb4.html).

### 🖥️ Autentické ukážky SAP

- [SAP Learning - Simulating Payroll](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/simulating-payroll_c5dd4313-1e56-4bc8-88f1-1fdfa6a88b49) - výukový proces simulácie a mzdový log.
- [SAP Learning - Processing Payroll with Correction Run](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/processing-payroll-with-correction-run) - autentická obrazovka PA03 a klasický payroll driver.

## 🔗 Integrácie

| Oblasť | Príklad |
|---|---|
| 👥 HCM PA | Personálne údaje, základné mzdové zložky, pracovné priradenie |
| ⏱️ HCM PT | Výsledky času, absencií a časových mzdových zložiek |
| 💰 FI | Účtovné doklady a schválené výstupy |
| 📊 CO | Rozúčtovanie nákladov na strediská podľa nastavení |
| 🔐 Oprávnenia | Oddelenie HR údržby, spracovania miezd a účtovania |

## 👨‍💻 Kto je a čo robí SAP Payroll konzultant

| Činnosť | Výstup |
|---|---|
| 🔎 Analýza mzdového procesu | Dokumentácia schválení, vstupov, lehôt a výstupov |
| ⚙️ Konfigurácia | Návrhy mzdových oblastí, mzdových zložiek a pravidiel |
| 🌍 Lokalizácia | Kontrola SAP dokumentácie a aktualizácií v danej krajine |
| 🧪 Testovanie | Súbory testovacích prípadov vrátane opráv, prepočtov a výnimiek |
| 📊 FI/CO integrácia | Overenie mapovania účtovania a kontrolných súčtov |
| 🔐 Bezpečnosť | Pravidlá prístupov, minimalizácia citlivých dát, roly |
| 🎓 Školenie a podpora | Návody, evidencia incidentov a odovzdanie odbornému vlastníkovi |

## 🧪 Praktický SAP Payroll lab

Všetky údaje sú testovacie. Sumy sú didaktické vstupy, nie skutočné zákonné sadzby, nároky alebo mzdové výpočty pre Slovensko. Úlohy sa dajú vyriešiť bez SAP licencie. V oprávnenom školskom SAP prostredí používajte iba schválené zobrazenie a neproduktívnu simuláciu, bez spustenia platby, účtovania alebo zmeny PA03.

### 💶 Cvičenie 1 - Kontrola hrubého a čistého súčtu

| Zložka | Testovacia suma |
|---|---:|
| Základná mzda | 1 800 € |
| Odmena | 200 € |
| Príplatok | 100 € |
| Modelové zrážky spolu | 480 € |

**Zadanie:** vypočítajte hrubý a čistý modelový výsledok, odlíšte ich od nákladov zamestnávateľa. **Kontrola:** hrubá suma 2 100 €, čistá v zjednodušenom modeli 1 620 €, náklady zamestnávateľa nemožno vypočítať z uvedených údajov.

### 📅 Cvičenie 2 - Mzdové obdobie a vstupy

Mzdová oblasť TEST-M pracuje mesačne. Schválený vstup 150 € patrí do marca a v evidencii má účinnosť 1.4.

**Zadanie:** Identifikujte rozdiel medzi obdobím výpočtu a dátumom účinnosti, navrhnite kontrolu vlastníka vstupu. **Kontrola:** nespúšťajte ďalší beh bez overenia príčiny a účinnosti; nevymýšľajte spätný prepočet.

### 🔁 Cvičenie 3 - Rozdiel po oprave

Pôvodný modelový výsledok apríla je 1 500 €, po schválenej korekcii je prepočítaných 1 570 €. **Zadanie:** vypočítajte rozdiel a odlíšte obdobie, ku ktorému sa zmena vzťahuje, od obdobia spracovania. **Kontrola:** rozdiel +70 €, spôsob zohľadnenia v skutočnom výstupe závisí od lokalizovaných pravidiel a stavu miezd.

### 🧪 Cvičenie 4 - Analýza simulácie

Testovací pracovník 900010 má chýbajúci povinný časový údaj a simulácia hlási chybu. **Zadanie:** zaznamenajte identifikátor testovacieho prípadu, obdobie, konkrétne hlásenie, očakávaný a skutočný výsledok; pred opravou odlíšte chybu dát a konfigurácie. **Kontrola:** chyba je zdokumentovaná, neuskutočnil sa produktívny beh, opakovaná simulácia má potvrdiť nápravu.

### 📊 Cvičenie 5 - Kontrola modelového účtovania

| Položka | MD | D |
|---|---:|---:|
| Modelové mzdové náklady | 2 100 € | 0 € |
| Záväzok voči zamestnancom | 0 € | 1 620 € |
| Ostatné modelové záväzky | 0 € | 480 € |

**Zadanie:** overte rovnováhu bez vykonania účtovania. **Kontrola:** MD 2 100 €, D 2 100 €. Nie je to úplná účtovná schéma; odvody zamestnávateľa a ďalšie položky nie sú súčasťou modelu.

### 🔐 Cvičenie 6 - Oprávnenia

Pripravte test roly HR, ktorý smie viesť personálne priradenia, ale nesmie čítať mzdové výsledky iných zamestnancov. V druhom prípade mzdový pracovník dostane prístup iba do povolenej mzdovej oblasti. **Kontrola:** testy musia overiť aj zamietnutie neoprávneného prístupu a nie iba úspešnosť prihlásenia.

## ✅ Kontrolný zoznam

- [ ] Overil som produkt, krajinu, lokalizáciu a mzdové obdobie.
- [ ] Rozlišujem schválený vstup, simuláciu a uložený výsledok.
- [ ] Poznám účel PA03, PC00_M31_CALC_SIMU a PC_PAYRESULT.
- [ ] Rozlišujem modelové výpočty od aktuálnej legislatívy.
- [ ] Nepoužívam reálne osobné, bankové alebo mzdové údaje pri výučbe.
- [ ] Nepoužívam produktívne mzdové behy, účtovné zápisy ani platby na precvičovanie.

## 🖼️ Autentické ukážky používateľského rozhrania

### 🧮 Simulácia spracovania miezd

![Autentická obrazovka simulácie výpočtu miezd v SAP GUI PC00_M99_CALC_SIMU](https://learning.sap.com/service/media/topic/af171222-5078-43e9-8f9b-ada5c9a33562/S4HR05_2605_en-US_media/S4HR05_2605_en-US_images/U6_Prl_Drv_Sltn_Scr_Sl_Pry_Scr.png)

Ukážka z kurzu SAP HCM pre S/4HANA zobrazuje selekčný formulár simulácie miezd s mzdovou oblasťou, mzdovým obdobím, schémou a voľbou testovacieho spracovania. Pri nácviku najskôr overte vybranú populáciu a obdobie. Kód `PC00_M99_CALC_SIMU` predstavuje medzinárodnú vzdelávaciu ukážku; slovenská lokalizácia používa vlastné príslušné transakcie a schémy.

Zdroj: [SAP Learning - Simulating Payroll](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/simulating-payroll_c5dd4313-1e56-4bc8-88f1-1fdfa6a88b49).

### 📑 Protokol výpočtu a diagnostika

![Autentický protokol spracovania SAP Payroll s hierarchiou výsledkov a štatistikami](https://learning.sap.com/service/media/topic/af171222-5078-43e9-8f9b-ada5c9a33562/S4HR05_2605_en-US_media/S4HR05_2605_en-US_images/U6_Prl_Lg_Scr.png)

Originálna komentovaná snímka SAP ukazuje strom protokolu s všeobecnými údajmi, úspešne spracovanými a zamietnutými záznamami a súhrnnými štatistikami. Konzultant pomocou týchto častí rozlišuje, či problém nastal pri spracovaní konkrétneho zamestnanca alebo súvisí so spoločným nastavením. Pri zamietnutí sa najskôr skúma konkrétna správa a jej príčina, až potom sa vykoná nový testovací výpočet.

Zdroj: [SAP Learning - Simulating Payroll](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/simulating-payroll_c5dd4313-1e56-4bc8-88f1-1fdfa6a88b49).

> © 2026 SAP SE or an SAP affiliate company. All rights reserved. Snímky sú nezmenené, priamo z verejných vzdelávacích materiálov SAP Learning, a slúžia výlučne na vysvetlenie rozhrania. SAP a príslušné názvy produktov sú ochranné známky SAP SE alebo jeho pridružených spoločností. Nejde o materiál schválený ani sponzorovaný SAP. [Autorské práva SAP](https://www.sap.com/about/legal/copyright.html). Rok predstavuje aktuálny webový copyright; samostatný rok vyhotovenia obrazoviek nie je uvedený.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Introducing SAP Payroll](https://learning.sap.com/courses/business-processes-in-hcm-payroll-for-s-4-hana/introducing-sap-payroll)
2. [SAP Learning - Processing Payroll and Posting Payroll Results to Finance](https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/processing-payroll-and-posting-payroll-results-to-finance_ba921e50-9775-43d5-9032-70498c0f33a0)
3. [SAP Learning - Displaying and Managing Payroll Reports](https://learning.sap.com/courses/business-processes-in-hcm-payroll-for-s-4-hana/displaying-and-managing-payroll-reports_a648ad7d-bac9-4aa5-bd52-6c04a06c5a0f)
4. [SAP Help - HCM Local Version for Slovakia](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ba566f6093324c6b8acbd431787ca8ef/4525a853f93edb72e10000000a4450e5.html)
5. [SAP Help - Employee Central Payroll Control Record](https://help.sap.com/docs/successfactors-employee-central-payroll/implementing-employee-central-payroll-based-on-sap-human-capital-management-for-sap-erp-hcm/payroll-control-record)

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
