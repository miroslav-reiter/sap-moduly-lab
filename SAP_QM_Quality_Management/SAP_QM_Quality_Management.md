# ✅ SAP QM - Quality Management

**SAP QM (Quality Management)** je modul, respektíve funkčná oblasť SAP ERP (SAP ECC) a SAP S/4HANA, ktorá spája plánovanie, vykonávanie a vyhodnocovanie kontroly kvality s ostatnými podnikovými procesmi. Umožňuje určiť, čo sa má kontrolovať, odkiaľ pochádza kontrolované množstvo, aké vlastnosti musí výrobok alebo materiál spĺňať a ako sa spracujú zistené odchýlky.

Riadenie kvality v SAP nie je iba elektronický kontrolný protokol. Vstupná kontrola môže ovplyvniť dostupnosť materiálu pre výrobu, výstupná kontrola jeho uvoľnenie a reklamácia ďalšie obstarávanie či predaj. Samotné zaznamenanie výsledku merania preto ešte neznamená, že je materiál schválený na použitie.

📚 [SAP Learning - Applying SAP S/4HANA Quality Management](https://learning.sap.com/courses/applying-sap-s-4hana-quality-management)

## 📌 Na čo sa používa SAP QM

- 📋 **Quality Planning** - plánovanie kontrol, skúšobných postupov a požiadaviek na kvalitu
- 🔬 **Quality Inspection** - založenie kontrolnej dávky, určenie vzorky, evidencia meraní a zistených nezhôd
- ✅ **Usage Decision** - zdokumentované rozhodnutie o ďalšom použití kontrolovaného materiálu
- 🧾 **Quality Notification** - evidencia reklamácií, interných problémov, príčin a nápravných opatrení
- 📊 **Quality Control** - analýza hodnotení kvality, trendov a nedostatkov podľa materiálov, výroby či dodávateľov
- 📦 **QM in Procurement** - požiadavky na dodávateľa a vstupná kontrola dodávok
- 🏭 **QM in Production** - kontrola počas výrobného procesu a pri príjme z výroby
- 🚚 **QM in Sales** - kontrola pred dodaním tovaru a spracovanie reklamácií zákazníkov
- 🏷️ **Batch Management** - sledovanie šarží, platnosti a relevantných charakteristík
- 📄 **Quality Certificates** - požiadavky na certifikáty kvality a ich spracovanie podľa konfigurácie

Oficiálny rozsah a dostupnosť funkcií závisia od edície SAP a aktivovaných komponentov. Modul sám osebe nezabezpečuje splnenie požiadaviek konkrétnej normy ani certifikáciu podniku.

## 🏢 Organizačná štruktúra a zodpovednosti

| Jednotka alebo objekt | Význam | Modelový príklad |
|---|---|---|
| 🌐 **Client (Mandant)** | Logicky oddelené prostredie s priradenými dátami, organizačnými jednotkami a nastaveniami | 100 |
| 🏢 **Company Code (Účtovný okruh)** | Účtovná jednotka podniku dôležitá pri oceňovaní zásob a relevantných finančných zápisoch | 1000 |
| 🏭 **Plant (Závod)** | Základná logistická jednotka: pri plánovaní kontroly sa často pracuje s materiálom a závodom | 1100 |
| 📦 **Storage Location (Skladové miesto)** | Skladové členenie v rámci závodu | RM01, FG01 |
| 🧑‍🔬 **Work Center (Pracovisko)** | Pracovisko alebo miesto vykonania kontroly; nie právna organizačná jednotka | QC-LAB |
| 🧑‍💼 **Planner Group (Skupina plánovačov)** | Zodpovednosť za plánovanie kvality v danom procese | Q01 |
| 🔢 **Batch (Šarža)** | Kmeňový a logistický objekt na rozlíšenie množstiev materiálu podľa šarží | B-TEST-001 |
| 📋 **Inspection Lot (Kontrolná dávka)** | Transakčný objekt, ktorý vzniká pre konkrétnu kontrolu | IL-TEST-001 |

Závod a skladové miesto sú organizačné objekty. Šarža, kontrolná dávka, inšpekčný plán, charakteristika a pracovisko majú odlišný účel. Pri diagnostike je preto dôležité nepoužívať číslo šarže ako náhradu za číslo kontrolnej dávky.

~~~mermaid
flowchart TD
    C["🌐 Mandant 100"] --> CC["🏢 Účtovný okruh 1000"]
    CC --> P["🏭 Závod 1100"]
    P --> S["📦 Sklad RM01"]
    P -.-> W["🔬 Pracovisko QC-LAB"]
    P -.-> M["📋 Kmeňové dáta a plány QM"]
    S --> B["🏷️ Šarža B-TEST-001"]
    M --> L["📝 Kontrolná dávka"]
    B --> L
    L --> UD["✅ Rozhodnutie o použití"]
    classDef structure fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef object fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class C,CC,P,S structure;
    class W,M,B,L object;
    class UD success;
~~~

## 🧩 Kmeňové dáta kvality (Master Data)

| Kmeňový objekt | Účel | Čo preveriť |
|---|---|---|
| 📦 **Material Master - QM View** | Nastavenie kontroly materiálu v konkrétnom závode | Aktívny typ kontroly, spôsob prijatia do kontrolných zásob, relevantné pravidlá |
| 📋 **Inspection Plan (Kontrolný plán)** | Predpis vykonania kontroly | Priradenie materiálu, závod, platnosť, status, použitie plánu a operácie |
| 📏 **Master Inspection Characteristic (MIC)** | Opakovane použiteľná definícia kontrolovanej vlastnosti | Typ charakteristiky, jednotka merania, rozsah tolerancií, platná verzia |
| 🔬 **Inspection Method (Kontrolná metóda)** | Opis spôsobu zistenia alebo merania výsledku | Použitá metóda, meradlo, platnosť a dokumentácia |
| 🧮 **Sampling Procedure (Postup vzorkovania)** | Definícia veľkosti vzorky a prípadného spôsobu vyhodnotenia | Veľkosť alebo pravidlo výpočtu vzorky, hodnotenie, platné priradenie |
| 🗂️ **Catalog / Code Group / Selected Set** | Štruktúrované kódy chýb, príčin, opatrení a rozhodnutí | Platnosť kódov, správny katalóg a vybraná množina |
| 📇 **Quality Info Record** | Informácie o kvalite dodávateľa a materiálu na úrovni závodu | Materiál, dodávateľ, závod, povolenia alebo obmedzenia obstarávania |
| 🧰 **Test Equipment / PRT** | Relevantné kontrolné a meracie prostriedky | Identifikácia, stav a použiteľnosť podľa interného procesu |
| 📄 **Certificate Profile** | Údaje a vlastnosti pre správne vytvorenie certifikátu kvality | Materiál, požiadavky zákazníka, priradenie a schválená šablóna |

Vlastnosti delíme na **kvantitatívne**, napríklad priemer 20,00 mm s toleranciou, a **kvalitatívne**, napríklad povrch vyhovuje alebo nevyhovuje. Správna jednotka, jednoznačná metóda a platnosť kontrolného plánu sú rovnako dôležité ako samotné meranie. Pri vzorkovaní sa nepoužívajú univerzálne hodnoty; pravidlá vychádzajú zo schválenej podnikovej metodiky.

📚 [SAP Learning - Creating an Inspection Plan](https://learning.sap.com/courses/implementing-sap-s-4hana-quality-management/creating-an-inspection-plan_ceaec3e7-4eca-4815-acf6-f52a0f0e4fbe)

## 🔄 Životný cyklus kontroly kvality

~~~mermaid
flowchart TD
    A["📦 Nákup, výroba alebo dodávka"] --> B["📝 Kontrolná dávka"]
    B --> C{"Platný plán a pravidlá kontroly?"}
    C -->|"Nie"| D["⚠️ Preverenie kmeňových dát"]
    D --> C
    C -->|"Áno"| E["🔬 Vzorka a výsledky merania"]
    E --> F{"Výsledky úplné a vyhodnotené?"}
    F -->|"Nie"| E
    F -->|"Áno"| G["📋 Záznam nezhôd podľa potreby"]
    G --> H["✅ Rozhodnutie o použití"]
    H --> I{"Dávka pracuje so zásobami?"}
    I -->|"Áno"| J["📦 Príslušný pohyb zásob podľa nastavenia"]
    I -->|"Nie"| K["📝 Dokončenie kontroly"]
    J --> K
    K --> L["📊 Vyhodnotenie a sledovanie opatrení"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef warning fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class A,B,E,G normal;
    class C,D,F,I warning;
    class H,J,K,L success;
~~~

### 📦 Kontrola pri príjme z nákupu

Nákup objedná materiál, sklad zaznamená jeho príjem a SAP môže pri aktívnej kontrole automaticky vytvoriť kontrolnú dávku. Ak je nastavený príjem do kontrolovaných zásob, množstvo nie je automaticky dostupné v neobmedzene použiteľných zásobách. Technik vykoná predpísané merania a zaznamená výsledky.

Zodpovedný pracovník následne posúdi výsledky a rozhodne o použití. Podľa schváleného procesu môže množstvo uvoľniť, ponechať v blokovaných zásobách, vrátiť dodávateľovi alebo rozdeliť. Každý pohyb musí zodpovedať rozhodnutiu, skutočnému stavu a oprávneniam.

### 🏭 Kontrola vo výrobe

Pri kontrole počas výroby sa kontrolné charakteristiky priraďujú k operáciám výrobného postupu alebo receptúry. Pri uvoľnení zákazky môže vzniknúť dávka pre kontrolu počas výroby. Technik kontroluje napríklad rozmery dielov, priebežné výsledky, teplotu či výsledok vizuálnej skúšky.

Kontrola pri príjme z výroby má iný cieľ: pred ďalším použitím sa posudzuje hotový výrobok alebo polotovar. Obe kontroly je možné kombinovať, ak to vyžaduje reálny výrobný proces.

### 🚚 Kontrola pred dodaním

Pri predaji sa podľa nastavení môže vytvoriť kontrolná dávka pri dodávke. Pri šaržových materiáloch môže proces rozlišovať jednotlivé šarže. Kontrola môže súvisieť aj s certifikátom kvality, ktorý zákazník vyžaduje. Dôležité je rozlíšiť splnenie kvalitatívnych kritérií od potvrdenia nároku na fakturáciu alebo dodanie.

### 🧾 Reklamácie a nápravné opatrenia

Hlásenie kvality dokumentuje problém samostatne od kontrolnej dávky. Obsahuje identifikáciu referenčného objektu, opis nezhody, zistené príčiny, zodpovedné osoby alebo roly a opatrenia. Používateľ musí odlíšiť prejav chyby od potvrdenej koreňovej príčiny. Uzavretie opatrenia sa preukazuje výsledkom kontroly, nie iba zmenou statusu hlásenia.

Zdroje: [SAP Learning - Lifecycle of an Inspection Lot](https://learning.sap.com/courses/performing-quality-management-at-goods-receipt-and-during-goods-movement/explaining-the-lifecycle-of-an-inspection-lot_e2e9f870-6ec9-4fd9-883c-9faeb3fdadd5), [SAP Help - QM in Production](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/21aead0c98bd4755abdacd91c99e3393/c505bf5362ebb44ce10000000a174cb4.html), [SAP Help - Quality Notifications in SAP ERP](https://help.sap.com/docs/SAP_ERP/250374f0514e4e0f9057066374265eba/f673bd534f22b44ce10000000a174cb4.html).

## 🗃️ Vybrané štandardné pôvody kontrolných dávok

| Pôvod / typ | Typický proces | Čo je dôležité pre test |
|---|---|---|
| 01 | Kontrola pri príjme k nákupnej objednávke | Aktivácia a konfigurácia v kmeni materiálu; nákupná objednávka a príjem |
| 03 | Kontrola počas výroby | Priradenie charakteristík k operácii, uvoľnenie výrobnej alebo procesnej zákazky |
| 04 | Kontrola pri príjme z výroby | Zaznamenaný príjem a relevantné nastavenia kontroly |
| 08 | Kontrola pri presune zásob | Podporovaný podnikový proces a nastavenie aktívneho typu |
| 09 | Pravidelná kontrola šarží | Relevantný časový horizont, šarža a termín následnej kontroly |
| 10 | Kontrola pri dodávke zákazníkovi s predajnou objednávkou | Nastavenie kontroly pri dodávke |

Pôvod kontrolnej dávky a konfigurovaný typ kontroly sú súvisiace, ale nie totožné pojmy. Zákaznícky systém môže používať vlastné varianty a odlišné pravidlá vytvorenia dávky. Nie všetky dávky riadia zásoby; napríklad bežná kontrola počas výroby môže byť bez samostatného pohybu zásob.

📚 [SAP Help - Creation of Inspection Lots](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/2bc3ee8d1c83404e8cf62418640004f2/3714c453f57eb44ce10000000a174cb4.html)

## ⌨️ Najpodstatnejšie transakcie SAP QM

> [!IMPORTANT]
> Prehľad uvádza vybrané klasické transakcie pre SAP ECC a SAP S/4HANA On-Premise alebo Private Edition. Dostupnosť transakcií v jednotlivých edíciách, rozsah funkcií, názvy obrazoviek a potrebné roly si overte v konkrétnom systéme. V Public Edition vyhľadajte dostupnú SAP Fiori aplikáciu podľa business role. Zápisy vykonávajte iba v autorizovanom testovacom prostredí.

🟢 Zobrazenie | 🟠 Zmena, spracovanie alebo kontrola | 🔵 Vytvorenie alebo zápis

### 🧩 Transakcie kmeňových dát

| Transakcia | Úloha |
|---|---|
| 🔵 MM01 / 🟠 MM02 / 🟢 MM03 | Vytvorenie, zmena a zobrazenie materiálu vrátane QM pohľadu pri relevantnom type materiálu |
| 🔵 QP01 / 🟠 QP02 / 🟢 QP03 | Vytvorenie, zmena a zobrazenie kontrolného plánu |
| 🔵 QS21 / 🟠 QS22 / 🟢 QS23 | Vytvorenie, zmena a zobrazenie kmeňovej kontrolnej charakteristiky |
| 🔵 QI01 / 🟠 QI02 / 🟢 QI03 | Údržba a zobrazenie informačného záznamu kvality pre kombináciu materiál, dodávateľ a závod |

### 🔬 Kontrolné dávky, výsledky a rozhodnutia

| Transakcia | Úloha |
|---|---|
| 🔵 QA01 / 🟠 QA02 / 🟢 QA03 | Manuálne vytvorenie, zmena alebo zobrazenie kontrolnej dávky |
| 🟠 QA32 | Pracovný zoznam kontrolných dávok a prechod na ich spracovanie |
| 🔵 QE51N | Záznam výsledkov kontroly v pracovnom zozname |
| 🔵 QA11 / 🟠 QA12 / 🟢 QA13 | Záznam, zmena a zobrazenie rozhodnutia o použití v rozsahu umožnenom konfiguráciou |
| 🟢 MMBE | Prehľad zásob materiálu, vrátane relevantného stavu kontrolovaných či blokovaných zásob |
| 🔵 MIGO | Pohyby materiálu v nadväzujúcich logistických procesoch; kontrola podľa typu pohybu |

Rozhodnutie o použití a následný pohyb zásob predstavujú citlivú kombináciu. QA12 neznamená, že každý už uskutočnený pohyb je automaticky vratný. Pri korekciách preverujeme konkrétnu edíciu, stav a povolený proces opravy; najprv zdokumentujeme existujúce doklady.

### 🧾 Hlásenia a reklamácie kvality

| Transakcia | Úloha |
|---|---|
| 🔵 QM01 / 🟠 QM02 / 🟢 QM03 | Vytvorenie, zmena a zobrazenie hlásenia kvality |
| 🔵 QE11 | Záznam výsledkov pre podporované kontrolné body |
| 🔵 QF31 | Zaznamenanie nezhôd pre kontrolné charakteristiky |

Overenie transakcií: [SAP Help - Classic Apps for Inspection Planning](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/2bc3ee8d1c83404e8cf62418640004f2/f96e02507e6b46c9a2b83cec20d5cc29.html), [SAP Help - SAP Service and Asset Manager Configuration Guide, strana 12](https://help.sap.com/doc/b91453e4616243108894ba4583e7afee/2205/en-US/SSAMConfiguration_2205.pdf#page=12), [SAP Help - QM transakcie](https://help.sap.com/docs/SUPPORT_CONTENT/sewm/3900058862.html), [SAP Help - Master inspection characteristic migration](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/d3a3eb7caa1842858bf0372e17ad3909/46c04bc226024ef5ab8fe9f3ad19ef0c.html).

### 🖥️ SAP GUI a SAP Fiori

| Činnosť | Klasický postup | Príklad SAP Fiori aplikácie |
|---|---|---|
| 📇 Záznam kvality dodávateľa | QI01, QI02, QI03 | Manage Quality Info Records (F2256A) podľa edície |
| 📝 Kontrolné dávky | QA03, QA32 | Manage Inspection Lots (F2343) |
| 📏 Výsledky kontroly | QE51N | Record Inspection Results |
| ✅ Rozhodnutie o použití | QA11, QA13 | Manage Usage Decisions; Record Usage Decision (QA11 podľa príslušnej aplikácie) |
| 📊 Vyhodnotenie | Klasické QM reporty | Inspection Lot Analytics, Nonconformance Analytics |

SAP Fiori aplikácie nemusia mať totožné polia alebo funkčný rozsah ako SAP GUI. Presnú dostupnosť a potrebné roly kontrolujte v [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/).

## 🔗 Integrácia SAP QM s ostatnými modulmi

| Modul | Príklad spolupráce |
|---|---|
| 📦 [SAP MM](../SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) | Nákupné objednávky, dodávatelia, príjem materiálu a stavy zásob |
| 🏭 [SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) | Kontrola výrobných operácií a príjmu hotovej produkcie |
| 🛒 [SAP SD](../SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution.md) | Kontrola pred dodaním, certifikáty a reklamácie zákazníka |
| 💰 [SAP FI](../SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting.md) | Finančné dôsledky relevantných pohybov zásob a účtovných dokladov |
| 📊 [SAP CO](../SAP_CO_Controlling/SAP_CO_Controlling.md) | Sledovanie a vyhodnocovanie nákladov na nezhody podľa priradeného objektu |
| 🔧 SAP PM / EAM | Kontrola a správa meracích zariadení podľa nastavenia |
| 🚚 SAP EWM | Skladové procesy, kontrolované zásoby, presun po rozhodnutí o použití |

~~~mermaid
flowchart LR
    MM["📦 MM: nákup a príjem"] --> QM["✅ QM: kontrolná dávka"]
    PP["🏭 PP: výrobná zákazka"] --> QM
    SD["🛒 SD: dodávka"] --> QM
    QM --> U["📋 Rozhodnutie a doklady"]
    U --> MM
    U --> FI["💰 FI: relevantný účtovný dopad"]
    QM --> CO["📊 CO: náklady na kvalitu"]
    QM --> N["🧾 Hlásenie nezhody"]
    classDef mod fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef q fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class MM,PP,SD,FI,CO mod;
    class QM,U,N q;
~~~

## 🧑‍💼 Čo robí SAP QM konzultant

| Oblasť práce | Typická aktivita | Kontrolný výstup |
|---|---|---|
| 🔍 Analýza procesov | Rozhovory s nákupom, výrobou, skladom a kvalitou | Mapa kontrol a rozhodnutí, vlastníci procesov |
| 🧩 Kmeňové dáta | Návrh pravidiel pre charakteristiky, kontrolné plány, vzorkovanie a katalógy | Kmeňové dáta s jednoznačnou platnosťou a zodpovednosťou |
| ⚙️ Konfigurácia | Návrh kontrolných typov, pôvodov a nadväzujúcich pravidiel | Dokumentované nastavenia otestované v DEV/QA |
| 🔗 Integrácia | Preverenie prepojení nákupu, výroby, skladovania, predaja a controllingových objektov | Integračné testy s preukázateľnou nadväznosťou dokladov |
| 🧪 Testovanie | Pozitívne, negatívne a hraničné prípady | Očakávané verzus skutočné výsledky, evidencia defektov |
| 👥 Školenia | Praktické úlohy pre plánovača, technika, inžiniera kvality | Zrozumiteľné návody, spätná väzba a potvrdenie pripravenosti |
| 📈 Reporting | Analýza výsledkov kontrol a nezhôd | Konzistentné metriky a vysvetlená definícia KPI |
| 🛠️ Podpora | Diagnostika nevytvorených dávok, neplatných plánov a otvorených stock postings | Záznam príčiny, bezpečná náprava a retest |

Konzultant nepreberá schvaľovanie kontroly od kvalifikovaného vlastníka procesu. Dokumentuje, testuje a pomáha nastavovať systém v spolupráci s odborníkmi na kvalitu. Zmeny konfigurácie prenáša podľa riadeného transportného procesu.

## 🧪 Praktické cvičenia s testovacími dátami

Všetky cvičenia možno najprv riešiť mimo SAP v tabuľkovom editore. Pri dostupnom autorizovanom výukovom systéme používajte len schválené testovacie čísla a oprávnenia. V produkcii nezakladajte kontrolné dávky ani nevykonávajte rozhodnutia len na účely cvičenia.

### Cvičenie 1 - Vstupná kontrola dodávky

Materiál M-QM-100 (kovový diel), závod 1100, testovací dodávateľ SUP-Q01. Príjem 100 kusov, vzorka 5 kusov. Povolený rozmer je 19,90 až 20,10 mm vrátane hraníc.

| Kus | Nameraná hodnota v mm | Výsledok |
|---|---:|---|
| 1 | 19,98 | ? |
| 2 | 20,07 | ? |
| 3 | 20,13 | ? |
| 4 | 20,00 | ? |
| 5 | 19,90 | ? |

**Úlohy:** Vyhodnoťte merania, vypočítajte podiel nevyhovujúcich kusov vo vzorke a navrhnite ďalší postup podľa testovacieho pravidla, že každé prekročenie tolerancie vyžaduje posúdenie inžiniera kvality.

**Kontrola výsledku:** Kus 3 nevyhovuje; 1/5 = 20 % nevyhovujúcich kusov vo vzorke. Kus 5 je na povolenej hranici. Z výsledku nemožno automaticky vyvodiť, že presne 20 kusov z celej dodávky je chybných. Dávku treba posúdiť podľa schváleného vzorkovacieho postupu; bez rozhodnutia ju neuvoľňujeme.

### Cvičenie 2 - Priradenie nesprávneho kontrolného plánu

V testovacom závode vznikla kontrolná dávka pre nový materiál, ale nemá priradený platný kontrolný plán.

**Úlohy:** V zobrazení materiálu skontrolujte QM pohľad a aktívny typ kontroly. Zobrazte plán (QP03), jeho platnosť, použitie, status a priradenie materiálu. Porovnajte ich s množstvom a dátumom kontrolnej dávky (QA03). Navrhnite zdokumentovanú nápravu bez náhodného rušenia kontrol.

**Kontrola výsledku:** Identifikovať treba konkrétnu nesplnenú podmienku výberu plánu, napríklad priradenie v inom závode. Nápravou je schválená úprava kmeňových dát a opakovanie testu v príslušnom prostredí, nie obídenie kontroly.

### Cvičenie 3 - Rozdelenie kontrolovaného množstva

Kontrolovaná dávka obsahuje 120 kusov zo skladu RM01. Po 100 % kontrole je 110 kusov vhodných na použitie a 10 je poškodených. Podnikové pravidlo umožňuje po schválení presun vyhovujúceho množstva do voľných zásob a zablokovanie nevyhovujúceho množstva.

**Úlohy:** Navrhnite rozhodnutie a kontrolný zoznam následných dokladov. Overte sumu množstiev, jednotku, šaržu, vhodný cieľový stav a zodpovednosť za schválenie.

**Kontrola výsledku:** 110 + 10 = 120 kusov; nevzniká nevysvetlený rozdiel. V neobmedzene použiteľných zásobách môže pribudnúť len schválených 110 kusov a zvyšných 10 patrí do schváleného blokovaného procesu. Konkrétne kódy rozhodnutia a pohyby závisia od konfigurácie.

### Cvičenie 4 - Kontrola výrobnej operácie

Pri výrobe hriadeľa vznikne kontrolná dávka typu počas výroby po uvoľnení zákazky. Priemer jednej operácie je mimo tolerancie. Materiál ešte nebol prijatý na sklad.

**Úlohy:** Zistite, ku ktorej operácii patrí charakteristika. Zaznamenajte testovací výsledok a nezhodu podľa postupu. Rozlíšte vykonanú operáciu, potvrdenie množstva, kontrolnú dávku a príjem z výroby.

**Kontrola výsledku:** Nevyhovujúci výsledok patrí do evidencie kontroly a do posúdenia ďalšieho výrobného postupu. Samotný výsledok bez zodpovedného rozhodnutia neznamená, že existuje skladový pohyb hotového výrobku.

### Cvičenie 5 - Reklamácia a nápravné opatrenie

Zákazník nahlásil tri poškodené diely z dodávky 50 kusov. Testovacia reklamácia obsahuje dátum, dodávku, materiál, prípadnú šaržu, fotografiu nezhody a stručný opis problému.

**Úlohy:** Navrhnite štruktúru hlásenia kvality, opatrenie na okamžité zadržanie dotknutého materiálu, analýzu príčiny a kontrolu účinnosti nápravy. Rozlíšte fakt „poškodený povrch“ od nepotvrdenej hypotézy „chybný obal“.

**Kontrola výsledku:** Hlásenie má jednoznačný referenčný objekt a zodpovednosť. Príčina sa uzatvára na základe dôkazu, nie predpokladu; kontrola účinnosti môže porovnať následné dodávky s rovnakým kritériom.

### Cvičenie 6 - Analýza KPI kvality

| Dodávateľ | Skontrolované kusy | Nevyhovujúce kusy |
|---|---:|---:|
| SUP-A | 1 000 | 20 |
| SUP-B | 200 | 8 |
| SUP-C | 500 | 5 |

**Úlohy:** Vypočítajte podiel nevyhovujúcich kusov u každého dodávateľa a celkový podiel. Navrhnite, aké kontextové údaje by ste si vyžiadali pred rozhodnutím o dodávateľovi.

**Kontrola výsledku:** SUP-A 2 %, SUP-B 4 %, SUP-C 1 %. Celkový podiel = (20 + 8 + 5)/(1000 + 200 + 500) = 33/1700 ≈ 1,94 %. Jednoduchý priemer percent by bol chybný pre rozdielne veľkosti skupín. Na rozhodnutie treba preveriť závažnosť nezhôd, obdobie, typy materiálu a porovnateľnosť metód kontroly.

## ⚠️ Najčastejšie problémy a kontrola

| Problém | Čo overiť |
|---|---|
| Nevznikla očakávaná kontrolná dávka | Závod, aktívny typ kontroly, obchodný proces a relevantné nastavenia, stav zdrojového dokladu |
| Dávka nemá kontrolný plán | Priradenie materiálu, závod, použitie, status, dátum a množstvo |
| Nameraná hodnota je vyhodnotená neočakávane | Jednotku, desatinné miesta, toleranciu, charakteristiku a spôsob hodnotenia |
| Nie je možné rozhodnúť o použití | Úplnosť výsledkov, otvorené charakteristiky, stav a oprávnenia |
| Rozhodnutie je zapísané, zásoby sa nezhodujú | Referenčné doklady a stav stock posting; konfiguráciu a nadväzujúci skladový proces |
| Hlásenie kvality sa opakuje | Identifikáciu koreňovej príčiny a dôkaz o účinnosti opatrenia |
| Porovnanie kvality dodávateľov je zavádzajúce | Definíciu KPI, menovateľ, závažnosť nezhôd, vzorkovanie a časové obdobie |

## ✅ Kontrolný zoznam SAP QM

- [ ] Závod, materiál, dodávateľ a prípadná šarža sú správne
- [ ] Kontrolný typ je aktívny a vhodný pre daný proces
- [ ] Kontrolný plán, charakteristiky a vzorkovanie sú platné
- [ ] Výsledky meraní a nezhody sú úplné a konzistentné
- [ ] Rozhodnutie o použití vykonala oprávnená osoba
- [ ] Súvisiace pohyby zásob a doklady sú overené
- [ ] Pri reklamácii sa rozlišuje nezhoda, príčina a nápravné opatrenie
- [ ] Vyhodnotenie a retest sú preukázateľné
- [ ] Všetky zmeny prebiehajú iba v povolenom testovacom prostredí

## 🖥️ Autentické ukážky používateľského rozhrania SAP QM

### 🔬 Record Inspection Results - zadávanie výsledkov kontroly

![SAP S/4HANA Cloud Public Edition QM - Record Inspection Results](https://learning.sap.com/service/media/topic/e164fa64-29e9-41da-81d1-f137d17746c4/SCLO40_2612_en-US_media/SCLO40_2612_en-US_images/SCLO40%20-%20QMScreen2.png)

V ukážke aplikácie Record Inspection Results uvidíte prácu s charakteristikami kontroly. V testovacom scenári porovnajte nameranú hodnotu, toleranciu a hodnotenie výsledku; neuzatvárajte kontrolu s neúplnými alebo neoverenými údajmi.

Zdroj: [SAP Learning - Contextualizing and Configuring QM in the Warehouse, SAP S/4HANA Cloud Public Edition](https://learning.sap.com/courses/applying-sap-s-4hana-cloud-public-edition-warehouse-management/contextualizing-and-configuring-qm-in-the-warehouse_da916b8f-b743-4693-a9f3-bfa1a0db5e6e). © 2026 SAP SE or an SAP affiliate company. All rights reserved.

### ✅ Manage Usage Decisions - kontrolné dávky a rozhodnutia

![SAP S/4HANA QM - Fiori Manage Usage Decisions](https://learning.sap.com/service/media/topic/eff13b67-1deb-4dbe-b095-cd0d2dc84241/S44100_2510_en-US_media/S44100_2510_en-US_images/Usage_Decision_II_SCR.png)

Aplikácia Manage Usage Decisions pomáha vyhľadať a spravovať rozhodnutia o použití. Na rozdiel od samotného zaznamenávania výsledkov kontroly ide o následný procesný krok: oprávnená osoba posudzuje výsledky a stav dávky pred rozhodnutím o ďalšom nakladaní s materiálom.

Zdroj: [SAP Learning - Performing Usage Decisions, Implementing SAP S/4HANA Quality Management](https://learning.sap.com/courses/implementing-sap-s-4hana-quality-management/perfoming-usage-decisions_e926fbdd-a525-472d-8dfe-f34ebdc0849f). © 2025 SAP SE or an SAP affiliate company. All rights reserved.

Snímky sú neupravené ukážky označených funkcií z verejných vzdelávacích zdrojov SAP, nie záznamy zákazníckeho systému. Názvy, rozloženie a dostupnosť polí sa môžu líšiť podľa edície, verzie, roly a konfigurácie. Slúžia výlučne na vzdelávacie vysvetlenie; tento nezávislý materiál neznamená partnerstvo ani schválenie zo strany SAP. SAP a SAP S/4HANA sú ochranné známky alebo registrované ochranné známky SAP SE alebo jeho pridružených spoločností. [Pravidlá použitia snímok SAP](https://www.sap.com/about/legal/copyright.html).

## 📚 Oficiálne zdroje a ukážky systémov

1. [SAP Learning - Implementing SAP S/4HANA Quality Management](https://learning.sap.com/learning-journeys/implementing-sap-s-4hana-quality-management)
2. [SAP Learning - Identifying Quality Management Functions](https://learning.sap.com/courses/applying-sap-s-4hana-quality-management/identifying-the-sap-s-4hana-quality-management-functions_cfc42f85-b1d7-4858-bd8f-eecec7d90d27)
3. [SAP Learning - Using the Inspection Lot](https://learning.sap.com/courses/applying-sap-s-4hana-quality-management/using-the-inspection-lot_e117d3a1-e7ce-4aad-9246-c0f176f8e388)
4. [SAP Learning - Integrating QM in Procurement](https://learning.sap.com/courses/applying-sap-s-4hana-quality-management/integrating-sap-s-4hana-quality-management-in-procurement-processes_cbe5f0dd-67c6-462a-a0b0-0f4997bd42fb)
5. [SAP Learning - Executing an In-Process Inspection](https://learning.sap.com/courses/applying-sap-s-4hana-quality-management/executing-an-in-process-inspection_b4829228-b4aa-488a-9237-f50162062215)
6. [SAP Learning - Executing a Delivery Inspection](https://learning.sap.com/courses/applying-sap-s-4hana-quality-management/executing-a-delivery-inspection_de99df32-5f8a-491e-9501-ca27efb32f7f)
7. [SAP Learning - Executing a Usage Decision](https://learning.sap.com/courses/applying-sap-s-4hana-quality-management/executing-a-usage-decision_ba2ea755-2e7f-47fc-9aa2-97ae90e8a5be)
8. [SAP Learning - Recording Defects](https://learning.sap.com/courses/applying-sap-s-4hana-quality-management/recording-defects_f68b9b63-1478-4e2f-8e67-1e713eb0217b)
9. [SAP Learning - Using Evaluations in Quality Management](https://learning.sap.com/courses/applying-sap-s-4hana-quality-management/using-evaluations-in-quality-management_b343c8d7-c361-4295-a6ba-6aaa2d53a621)
10. [SAP Help - Usage Decision for Inspection Lot (SAP ERP/ECC)](https://help.sap.com/docs/SAP_ERP/250374f0514e4e0f9057066374265eba/3a7fb6535fe6b74ce10000000a174cb4.html)
11. [SAP Help - Record Inspection Results (SAP S/4HANA)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/2bc3ee8d1c83404e8cf62418640004f2/d010ce7fa4fc40b48bf4eeccc2002c3a.html)
12. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

## 📖 Odporúčaná odborná literatúra

1. [Quality Management with SAP S/4HANA](https://www.sap-press.com/quality-management-with-sap-s4hana_5929/) - Jawad Akhtar. Komplexná príručka pre plánovanie kvality, výsledky a integráciu.
2. [Quality Management with SAP ERP](https://www.sap-press.com/quality-management-with-sap-erp_3755/) - Jawad Akhtar. Historické ERP/ECC procesy a konfigurácia.
3. [Quality Management with SAP](https://www.sap-press.com/quality-management-with-sap_2025/) - odborná literatúra zameraná na SAP ERP 6.0.
4. [Materials Management with SAP S/4HANA](https://www.sap-press.com/materials-management-with-sap-s4hana_5835/) - obstarávanie, zásoby a integrácia kontrol.
5. [Production Planning with SAP S/4HANA](https://www.sap-press.com/production-planning-with-sap-s4hana_6031/) - prepojenie výrobných zákaziek a kvality.
6. [Integrating Materials Management in SAP S/4HANA](https://www.sap-press.com/integrating-materials-management-in-sap-s4hana_5918/) - integrácia MM s QM a ďalšími procesmi.
7. [Integrating EWM in SAP S/4HANA](https://www.sap-press.com/integrating-ewm-in-sap-s4hana_5780/) - prepojenie riadenia skladu a kontroly kvality.
8. [Warehouse Management with SAP S/4HANA](https://www.sap-press.com/warehouse-management-with-sap-s4hana_5886/) - skladová logistika a relevantné integračné body.
9. [SAP Transaction Codes](https://www.sap-press.com/sap-transaction-codes_4070/) - referenčná príručka klasických transakcií ECC.
10. [SAP S/4HANA: An Introduction](https://www.sap-press.com/sap-s4hana_5973/) - širší kontext modulov a podnikových procesov.

🎓 [Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

↩️ [Prehľad modulov SAP](../README.md)

SAP a SAP S/4HANA sú označenia spoločnosti SAP SE. Materiály sú nezávislé výukové podklady, nie oficiálny certifikačný materiál.
