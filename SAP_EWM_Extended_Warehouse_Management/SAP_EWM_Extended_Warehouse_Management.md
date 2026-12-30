# 🚚 SAP EWM - Extended Warehouse Management

**SAP EWM (Extended Warehouse Management)** je riešenie na pokročilé riadenie skladov, fyzických tokov tovaru a vykonávania skladových operácií v rámci dodávateľského reťazca. Pomáha organizáciám spravovať presné umiestnenie výrobkov, plánovať prácu skladníkov, koordinovať príjem, zaskladnenie, vychystávanie, balenie a expedíciu. Umožňuje sledovať aj rozpracované skladové operácie a ich výnimky. V modernom prostredí SAP S/4HANA môže EWM fungovať ako integrovaná súčasť ERP alebo v samostatnom decentralizovanom systéme.

📚 [SAP Learning - Introducing SAP S/4HANA Extended Warehouse Management](https://learning.sap.com/courses/exploring-business-processes-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/introducing-sap-s4-hana-extended-warehouse-management)

## 📌 Na čo sa používa SAP EWM

- 📥 Príjem tovaru od dodávateľov, z výroby alebo z iného závodu
- 🧭 Výber vhodnej skladovej pozície podľa pravidiel, typu materiálu, kapacity a skladovacích podmienok
- 📦 Správa manipulačných jednotiek (Handling Units), skladových pozícií, šarží a relevantných charakteristík zásoby
- 📤 Vychystávanie produktov, dopĺňanie vychystávacích pozícií, balenie, konsolidácia a expedícia dodávok
- 👷 Rozdeľovanie skladových úloh a pracovných balíkov medzi pracovníkov a zdroje
- 📝 Fyzická inventúra, riešenie množstevných rozdielov a kontrola stavu zásob
- 📊 Monitorovanie skladových dokladov, otvorených úloh, výnimiek a výkonu prevádzky
- ⚙️ Rozšírené funkcie podľa nasadenia, napríklad riadenie vĺn, yard management, labor management a Material Flow System (MFS)
- 🔗 Prepojenie nákupu, predaja, plánovania výroby, kvality, dopravy a účtovnej evidencie zásob

EWM je zvlášť vhodné tam, kde nestačí vedieť, že podnik má určité množstvo materiálu. Skladník potrebuje vedieť, na ktorej pozícii sa materiál fyzicky nachádza, či je dostupný na vychystanie, aká manipulačná jednotka ho obsahuje a ktorý pracovník má vykonať presun.

Predstavme si distribučné centrum, ktoré zásobuje obchody, expeduje e-shopové objednávky a zároveň prijíma dodávky na desiatkach ramp. Samotné vedenie zásob na skladovom mieste neposkytuje dostatočnú informáciu o tom, ktorá paleta už prešla príjmom, či ešte čaká na kontrolu kvality a na ktorú expedičnú rampu má byť dopravená. EWM koordinuje práve tieto požiadavky.

## 🧭 SAP ECC, SAP WM a varianty EWM

| Riešenie | Charakteristika | Typický scenár |
|---|---|---|
| 📋 SAP ECC MM-IM | Evidencia zásob a materiálových pohybov podľa závodu a skladového miesta | Menšia prevádzka alebo účtovná evidencia zásob |
| 🏬 SAP ECC LE-WM | Klasický Warehouse Management, pozície a príkazy na presun (Transfer Orders) | Existujúci sklad v SAP ERP/ECC |
| 🏪 SAP S/4HANA Stock Room Management | Základné skladové riadenie zavedené vo vydaní S/4HANA 1909, nepokrýva všetky funkcie LE-WM | Vhodné existujúce manuálne sklady s jednoduchšími procesmi |
| 💻 Decentralizované SAP EWM na platforme SAP SCM (Business Suite) | Samostatný historický produkt s integráciou na ERP alebo podporovaný S/4HANA systém | Staršie samostatné EWM nasadenie integrované napríklad na ECC |
| 🏭 SAP S/4HANA embedded EWM | EWM v rovnakom systéme ako ERP. Integrované EWM je dostupné od S/4HANA 1610; rozlišuje sa základný a pokročilý rozsah | Jeden ERP systém s integrovanými logistickými operáciami |
| 🌐 Decentralizované EWM na SAP S/4HANA | Samostatné S/4HANA EWM nasadenie s integráciou na podporovaný centrálny ERP | Viac skladov alebo ERP systémov, potreba samostatného riadenia prevádzky |
| ☁️ Warehouse Management v SAP S/4HANA Cloud Public Edition | Štandardizovaná integrovaná skladová funkcionalita na báze EWM, podľa aktivovaného rozsahu a konkrétneho vydania | Cloudové procesy a aplikácie SAP Fiori |

> [!IMPORTANT]
> SAP EWM nie je nové pomenovanie ECC LE-WM. Používa vlastné skladové doklady, Warehouse Tasks a Warehouse Orders. Historické EWM na SAP SCM a decentralizované EWM na S/4HANA takisto nie sú totožné produkty. Dostupnosť funkcií, licenčný rozsah, integrácia, aplikačné rozhranie a podporované kombinácie verzií musia byť overené pre konkrétny systém.

### 🧩 Embedded alebo decentralizované EWM

Pri návrhu architektúry sa konzultant rozhoduje na základe potrieb prevádzky, nie len na základe veľkosti skladu. Embedded variant môže zjednodušiť konzistentnú správu dát a obmedziť potrebu medzisystémových rozhraní. Decentralizovaný variant môže byť vhodný, ak sklad obsluhuje viaceré ERP systémy alebo potrebuje samostatný životný cyklus nasadenia a prevádzky.

Na druhej strane pri decentralizovanom variante treba navrhnúť replikáciu dát, integráciu dokladov, obsluhu chýb, monitorovanie a obnovu komunikácie. Ide o reálne prevádzkové povinnosti. Ani decentralizácia sama osebe nezaručuje dostupnosť pri každom výpadku; schopnosť pokračovať v práci závisí od lokálnych dát, typu poruchy a konkrétnej integrácie.

```mermaid
flowchart TD
    A["🏭 Podnikové procesy ERP"] --> B{"Architektúra skladu"}
    B --> C["Embedded EWM - rovnaký S/4HANA systém"]
    B --> D["Decentralizované EWM - samostatný systém"]
    C --> E["📦 Skladové doklady a úlohy"]
    D --> F["🔗 Integrácia a monitorovanie komunikácie"]
    F --> E
    E --> G["✅ Fyzická realizácia a kontrola"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef result fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class A,B,C,D,E,F normal;
    class G result;
```

📚 [SAP Learning - Differentiating the SAP Solutions for Warehouse Management](https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/differentiating-the-sap-solutions-for-warehouse-management)

## 🏢 Organizačná štruktúra a kmeňové dáta

Sklad možno rozdeliť na logické oblasti s konkrétnymi podmienkami práce. Kým jeden skladový typ predstavuje vysokoregálový sklad, iný môže predstavovať príjmovú zónu, pracovisko balenia, expedičný priestor alebo automatizovanú dopravnú techniku. Skutočné kódy sú predmetom konfigurácie. Hodnoty v tabuľke slúžia výlučne ako testovacie príklady.

| Objekt | Význam | Testovací príklad |
|---|---|---|
| 🏭 Plant | Závod v ERP | 1100 |
| 📦 Storage Location | Skladové miesto MM-IM | FG01 |
| 🏬 Warehouse Number | Organizačný identifikátor skladového komplexu EWM | E001 |
| 🗂️ Storage Type | Typ fyzickej alebo procesnej skladovej oblasti | HIGH - regál, PICK - vychystávanie |
| 📍 Storage Section | Skupina podobných pozícií v skladovom type | A1 - štandardný tovar |
| 🏷️ Storage Bin | Konkrétna skladová pozícia | A-01-03 |
| 🧭 Activity Area | Logické zoskupenie pozícií pre konkrétnu aktivitu | PICK-A |
| 🚪 Door / Staging Area | Nakladacia alebo vykladacia rampa a priestor prípravy | D01 / STG-01 |
| 👷 Resource | Zdroje vykonávajúce úlohy podľa konfigurácie | VZV-01 - vysokozdvižný vozík |
| 📦 Warehouse Product | Údaje produktu relevantné pre skladový proces | FG-100 v sklade E001 |
| 🧱 Handling Unit (HU) | Identifikovateľná manipulačná jednotka s obsahom a obalom | HU10001 - paleta 50 ks |
| 🧩 Quant | Evidovaná zásoba na pozícii podľa relevantných atribútov | FG-100, šarža T01, 40 ks |
| 📋 Warehouse Process Type (WPT) | Konfigurácia riadenia vykonania skladovej úlohy | ZP01 - testovacie uloženie |
| 👥 Business Partner | Relevantný obchodný partner, napríklad dodávateľ alebo odberateľ | T-DOD-01 |

### 🗃️ Produkt, zásoba a manipulačná jednotka

Materiálové kmeňové dáta ERP obsahujú údaje, ktoré potrebuje podnik pri nákupe, predaji a hospodárení so zásobami. V sklade EWM sa k produktu dopĺňajú relevantné skladové nastavenia, napríklad pravidlá umiestňovania alebo odoberania. Pri decentralizácii musí byť zabezpečený správny prenos potrebných kmeňových dát podľa architektúry.

Manipulačná jednotka predstavuje identifikovateľný fyzický obal spolu s jeho obsahom. Môže ísť o paletu, kartón alebo skladovú prepravku. Nie je synonymom materiálu, šarže ani warehouse task. Pri presune palety môže byť vhodné pracovať s celou HU, kým pri vychystávaní jednotlivých kusov treba rešpektovať množstvá a pravidlá ich balenia.

### 📍 Fyzické a logické členenie skladu

```mermaid
flowchart TD
    W["🏬 Sklad E001"] --> T1["🗂️ HIGH - regál"]
    W --> T2["🗂️ PICK - vychystávanie"]
    T1 --> S1["📍 Sekcia A1"]
    S1 --> B1["🏷️ A-01-03"]
    T2 --> B2["🏷️ P-01-01"]
    B1 --> H1["📦 HU10001 / FG-100"]
    A["🧭 Activity Area PICK-A"] -.-> B2
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef result fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class W,T1,T2,S1,B1,B2,A normal;
    class H1 result;
```

Aktivita nie je automaticky totožná so skladovým typom. Activity Area môže združovať pozície pre konkrétnu prácu a pomáha pri organizovaní úloh. Dôležité je správne navrhnúť fyzickú priechodnosť skladu a logické pravidlá, aby systém nenavrhoval neefektívne presuny.

## 🔄 Skladové procesy v EWM

### 📥 Príjem tovaru a zaskladnenie (Inbound / Putaway)

V typickom scenári vznikne v ERP príjmová dodávka vo väzbe na nákupnú objednávku. EWM spracuje relevantný skladový doklad a vytvára potrebné skladové úlohy. Pri príchode vozidla možno podľa nastavenia identifikovať manipulačné jednotky, vykonať vykládku a spracovať kontrolu množstva alebo kvality. Následne sa materiál fyzicky presunie na vhodnú pozíciu.

Pri modelovaní sledujte oddelene zaúčtovanie Goods Receipt (GR), vykonanie fyzického uloženia a potvrdenie warehouse task. V typickom procese môže byť príjem už zaúčtovaný, zatiaľ čo skladová úloha uloženia zostáva otvorená. Samotný príjem teda nepreukazuje, že tovar je fyzicky na finálnej skladovej pozícii. Presné poradie krokov závisí od skladovej konfigurácie.

### 📤 Vychystávanie a expedícia (Outbound / Picking)

Obchodná požiadavka môže vychádzať napríklad zo zákazníckej objednávky alebo presunu zásob do iného závodu. Na jej základe sa spracuje dodávka a v EWM príslušný outbound delivery order (ODO). Systém podľa nastavenej stratégie vyhľadá vhodné zásoby a vytvorí úlohy na vychystanie. Pracovníci presunú materiál do baliacej alebo expedičnej zóny. Po splnení požadovaných krokov sa vykoná Goods Issue (GI).

Pri niektorých procesoch sa pracuje s vlnami, ktoré združujú skladové požiadavky podľa vybraných kritérií. Vychystávanie sa potom organizuje napríklad podľa času odchodu vozidla, zóny alebo priority. Použitie vĺn však nie je nevyhnutnou podmienkou každého výdaja.

```mermaid
flowchart TD
    A["📥 ERP: Príjmová dodávka"] --> B["EWM: Príjem a kontrola"]
    B --> C["WT na zaskladnenie"]
    C --> D["✅ Potvrdenie uloženia"]
    D --> E["📦 Dostupná skladová zásoba"]
    F["🛒 ERP: Odchádzajúca dodávka"] --> G["EWM: Outbound Delivery Order"]
    E --> H["WT na vychystanie"]
    G --> H
    H --> I["📦 Balenie a staging"]
    I --> J["✅ Goods Issue / expedícia"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef result fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class A,B,C,F,G,H,I normal;
    class D,E,J result;
```

### 📋 Warehouse Task, Warehouse Order a Warehouse Process Type

Tieto tri pojmy sú dôležité pre každého EWM konzultanta. Warehouse Task (WT) je vykonateľná skladová úloha súvisiaca napríklad s presunom produktu alebo manipulačnej jednotky. Môže obsahovať zdrojovú a cieľovú pozíciu, množstvo alebo HU a procesný typ. Úlohy sa podľa pravidiel zoskupujú do Warehouse Orders (WO), ktoré predstavujú pracovné balíky určené na vykonanie.

Warehouse Process Type (WPT) definuje spôsob spracovania konkrétnej skladovej úlohy. Konzultant pomocou konfigurácie nastavuje, ako sa má úloha určiť a vykonať v kontexte konkrétneho dokumentu. Warehouse Order Creation Rules (WOCR) pomáhajú vytvárať vhodne veľké pracovné balíky. Ich úlohou nie je nahradiť samotný výber skladovej pozície, ale usporiadať úlohy podľa nastavených kritérií.

| Objekt | Otázka, na ktorú odpovedá |
|---|---|
| 📄 Warehouse Request | Čo sklad musí spracovať? |
| 📝 Warehouse Task | Ktorý konkrétny pohyb alebo skladovú činnosť treba vykonať? |
| 📋 Warehouse Order | Ktoré úlohy patria do pracovného balíka? |
| ⚙️ Warehouse Process Type | Podľa akých procesných pravidiel sa úloha vykoná? |
| ✅ Confirmation | Čo bolo skutočne vykonané a v akom rozsahu? |

### 🔄 Vnútroskladové operácie, dopĺňanie a inventúra

Vychystávacie pozície musia byť priebežne dopĺňané z rezervných pozícií. Presun v rámci skladu môže meniť fyzické umiestnenie, hoci súhrnná zásoba v ERP zostane rovnaká. Pri rozhodovaní o dopĺňaní sledujte reálnu disponibilitu, otvorené skladové úlohy a špecifické pravidlá pre materiál.

Fyzická inventúra porovnáva fyzický a evidovaný stav zásoby. Pri rozdieloch sa najprv preverí počítanie, šarža, jednotka množstva, manipulačná jednotka a prípadné rozpracované presuny. Až po validácii a podľa interného schvaľovania sa pristupuje k vyrovnaniu rozdielov. Inventúra nie je mechanizmus na zakrytie neukončeného procesu.

### 🧭 Storage control a rozšírená automatizácia

Process-Oriented Storage Control (POSC) umožňuje riadiť postupnosť skladových operácií podľa procesných požiadaviek, napríklad vykládku, kontrolu, dekonsolidáciu a finálne zaskladnenie. Layout-Oriented Storage Control (LOSC) zohľadňuje fyzické usporiadanie skladu a potrebné medzikroky presunu. Obe funkcionality majú odlišný dôvod použitia.

MFS umožňuje v príslušnom licenčnom a technickom rozsahu integrovať vybrané automatizované systémy pre fyzický pohyb tovaru. RF (Radio Frequency) používateľské rozhranie môže pracovníkom sprístupniť vykonávanie a potvrdzovanie skladových úloh na mobilných termináloch. Konzultant musí overiť podporované zariadenia, roly, postupy pri výpadku a bezpečnosť prevádzky.

## ⌨️ Tri typické transakcie SAP EWM

> [!NOTE]
> Nasledujúce kódy patria do SAP EWM a sú doložené oficiálnym SAP Help Portalom. Nie sú to kódy ECC LE-WM. Dostupnosť konkrétnej transakcie alebo jej funkcií závisí od release, edície a oprávnení používateľa.

| Transakcia | Účel | Kontrolný výstup |
|---|---|---|
| 🔵 `/SCWM/MON` | Warehouse Management Monitor - skladový monitor | Zásoby, pozície, stav skladových dokladov, úlohy a výnimky podľa vybraného uzla |
| 🟠 `/SCWM/PRDI` | Maintain Inbound Delivery - spracovanie a kontrola príjmovej dodávky v EWM | Príjmový doklad, položky, množstvá, stav príjmu a ďalšie údaje |
| 🟢 `/SCWM/PRDO` | Maintain Outbound Delivery Order - spracovanie a kontrola odchádzajúcej skladovej dodávky | Outbound delivery order, položky a stav procesu vrátane súvisiacich dokladov podľa konfigurácie |

📚 Overenie: [SAP Help - Warehouse Management Monitor](https://help.sap.com/docs/SAP_EXTENDED_WAREHOUSE_MANAGEMENT/3d97bec9bf1649099384bb8167df3cf2/51cdcb53ad377114e10000000a174cb4.html), [SAP Help - Supported SAP Transaction Codes](https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager), [SAP Help - Display EWM Outbound Delivery Order in SAP EWM](https://help.sap.com/docs/s4hana-cloud-best-practices/sap-ewm-integration-delivery-based-production-integration-2vm-au/display-ewm-outbound-delivery-order-in-sap-ewm).

### 🖥️ SAP GUI a SAP Fiori

V systéme SAP GUI s povoleným prístupom k EWM sa do príkazového poľa zadáva napríklad `/n/SCWM/MON`. Prefix `/n` je príkaz SAP GUI na otvorenie transakcie v aktuálnej relácii; samotný transakčný kód je `/SCWM/MON`. Pred opustením rozpracovanej relácie skontrolujte neuložené zmeny.

V prostredí SAP Fiori Launchpad sa skladové procesy môžu vykonávať prostredníctvom príslušných aplikácií podľa používateľských rolí. Nie každý klasický transakčný kód je podporovaný v každej edícii S/4HANA. Presný názov aplikácie, produktové vydanie, systémové požiadavky a role si overte cez [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/).

## 🖥️ Autentické snímky SAP EWM

Nasledujú verejne prístupné ukážky skutočného rozhrania z oficiálnych školení SAP Learning. Obrázky sa zobrazujú priamo z pôvodného zdroja SAP, nejde o vygenerované simulácie. Vzhľad a dostupnosť funkcií závisia od vydania, konfigurácie a oprávnení.

### 📦 SAP Business Client - Inbound Delivery

![SAP EWM Business Client - ponuka Delivery Processing a Inbound Delivery](https://learning.sap.com/service/media/topic/a3ad0c93-73f9-4386-a2db-8feb00fde68c/S48100_2509_en-US_media/S48100_2509_en-US_images/S48100_U1L1_BC_Navigation.png)

V skutočnej ponuke SAP EWM vidno navigáciu Extended Warehouse Management → Delivery Processing → Inbound Delivery. Obsahuje napríklad Maintain Inbound Delivery (`/SCWM/PRDI`) a Physical Goods Receipt (`/SCWM/GR`). Ukážka z kurzu pre **SAP S/4HANA Cloud Private Edition**, presné vydanie rozhrania nie je na snímke uvedené.

Zdroj: [SAP Learning - Using the Warehouse Management Monitor](https://learning.sap.com/courses/exploring-business-processes-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/using-the-warehouse-management-monitor), © SAP SE.

### 📊 SAP Fiori - Workload Duration Forecast

![SAP EWM Fiori - Workload Duration Forecast s prehľadom kapacít a činností](https://learning.sap.com/service/media/topic/b40201cd-d388-4623-b057-2a7d77582cad/S48450_2510_en-US_media/S48450_2510_en-US_images/S48450_2510_U4_L5_SCR_04.png)

Aplikácia ukazuje predikciu pracovného zaťaženia v sklade podľa dátumu a činností. Môže pomôcť pri plánovaní zdrojov pre vychystávanie a balenie. Podľa zdrojovej lekcie je podpora AI-assisted predictive labor demand planning dostupná od **SAP S/4HANA Cloud Private Edition 2023 FPS3**. Neznamená to dostupnosť funkcie v každej inštalácii EWM.

Zdroj: [SAP Learning - Performing AI-Assisted Predictive Labor Demand Planning](https://learning.sap.com/courses/configuring-labor-management-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/performing-ai-assisted-predictive-labor-demand-planning), © SAP SE.

### ⚙️ SAP GUI - Workload Forecast for Labor Demand Planning

![SAP EWM - výber parametrov reportu /SCWM/R_LDP_WORKLOAD_FORECAST](https://learning.sap.com/service/media/topic/b40201cd-d388-4623-b057-2a7d77582cad/S48450_2510_en-US_media/S48450_2510_en-US_images/S48450_2510_U4_L5_SCR_08.png)

Výberová obrazovka reportu `/SCWM/R_LDP_WORKLOAD_FORECAST` zobrazuje identifikátor skladu, parametre činností, časové obdobie predikcie a výber ukazovateľov. Snímka pochádza z lekcie pre **SAP S/4HANA Cloud Private Edition** k uvedenej funkcii. V školskom systéme vopred overte oprávnenia a zvolený režim Test Run.

Zdroj: [SAP Learning - Performing AI-Assisted Predictive Labor Demand Planning](https://learning.sap.com/courses/configuring-labor-management-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/performing-ai-assisted-predictive-labor-demand-planning), © SAP SE.

## 🔗 Integrácia s ďalšími modulmi

| Modul | Prepojenie a praktický význam |
|---|---|
| 📦 [SAP MM](../SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) | Nákupná objednávka, príjem materiálu, dodávateľ a zásoby |
| 🧮 [SAP MM-IM](../SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management.md) | Materiálové doklady, skladové miesto, zásoby a synchronizácia relevantných pohybov |
| 🛒 [SAP SD](../SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution.md) | Predajná objednávka, dodávka, vykonanie vychystania a výdaj |
| 🏭 [SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) | Zásobovanie výrobných pracovísk a príjem dokončených výrobkov podľa výrobnej integrácie |
| ✅ [SAP QM](../SAP_QM_Quality_Management/SAP_QM_Quality_Management.md) | Procesy kontroly kvality a dostupnosť zásob podľa relevantných stavov |
| 💰 [SAP FI](../SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting.md) a [SAP CO](../SAP_CO_Controlling/SAP_CO_Controlling.md) | Oceňované materiálové pohyby a súvisiace účtovné dopady podľa nastavenia; nie každý presun tvorí účtovný doklad |
| 🚛 SAP TM | Preprava, doprava, rampy a koordinácia zásielok podľa integračného scenára |
| ⚙️ [SAP Basis](../SAP_System_Basis_Administration/SAP_System_Basis_Administration.md) | Technický dohľad, oprávnenia, rozhrania a prevádzková dostupnosť |

## 👨‍💻 Kto je a čo robí SAP EWM konzultant

SAP EWM konzultant prekladá požiadavky reálneho skladu do konkrétnych procesov, dát a systémovej konfigurácie. Na začiatku projektu zisťuje, aké produkty sklad spracúva, ako je fyzicky usporiadaný, aké zariadenia používa a čo znamená správne ukončený príjem alebo výdaj. Následne navrhuje cieľový proces, vrátane pravidiel pre manipuláciu, dohľadu nad stavmi, a riešenia problémov.

| Fáza práce | Typická činnosť | Výstup |
|---|---|---|
| 🔍 Analýza | Pozorovanie a mapovanie skladu, požiadavky, odchýlky | Procesná mapa, zoznam požiadaviek |
| 📐 Návrh | Organizačné jednotky, skladové typy, pozície, integrácia | Návrh cieľového procesu a rozhodnutí |
| ⚙️ Konfigurácia | WPT, pravidlá uloženia a výdaja, WOCR, storage control | Schválená konfigurácia v testovacom systéme |
| 🔗 Integrácia | Nákup, predaj, výroba, QM, TM, zariadenia | Rozhrania, scenáre a pravidlá kontroly |
| 🧪 Testovanie | Pozitívne, chybové, hraničné a integračné scenáre | Testovacie protokoly a dôkazy |
| 🎓 Zavedenie | Školenie používateľov, postupy pri odchýlkach | Návody a akceptačné kritériá |
| 🛠️ Podpora | Riešenie incidentov, monitoring, analýza príčin | Dokumentované riešenia a preventívne opatrenia |

Dobrý konzultant dokáže vysvetliť rozdiel medzi chybnými kmeňovými dátami, nedostatočným oprávnením, chybnou konfiguráciou a nesprávnym fyzickým vykonaním. Pri riešení incidentu najprv určí dokument a skladovú jednotku, porovná evidenciu ERP s EWM a identifikuje miesto, kde sa proces zastavil. Nevykonáva automaticky manuálne potvrdenia alebo vyrovnanie rozdielu, ak nepozná skutočný fyzický stav.

## 🧪 Praktický SAP EWM Lab

Všetky nižšie uvedené hodnoty sú **testovacie údaje na výučbu**, nie skutočné dáta podniku. Úlohy sa dajú vyriešiť aj bez SAP prístupu v tabuľkovom procesore. Transakcie používajte iba v schválenom školskom alebo testovacom prostredí. Príklady nesľubujú automatickú dostupnosť uvedených kódov a možností v každej edícii.

### 📥 Cvičenie 1 - Príjem a zaskladnenie tovaru

| Príjmový doklad | Produkt | Očakávané množstvo | Fyzicky doručené |
|---|---|---:|---:|
| I-10001 | FG-100 | 100 ks | 100 ks |
| I-10001 | FG-120 | 40 ks | 38 ks |

**Zadanie:** identifikujte množstevný rozdiel, navrhnite postup kontroly a rozlíšte príjem tovaru od potvrdenia jeho fyzického uloženia. Ak školský systém povoľuje zobrazenie dokladu, vyhľadajte relevantnú príjmovú dodávku cez `/SCWM/PRDI` a skladové úlohy cez `/SCWM/MON`.

**Riešenie:** pri FG-120 vzniklo -2 ks (5 % z očakávaných 40 ks); FG-100 je bez rozdielu. Pred zaúčtovaním preveríme fyzické počítanie, jednotku, dodací list a prípadný čiastkový príjem. Zaskladnenie je samostatný krok. Potvrdenie musí zodpovedať tomu, čo sklad skutočne vykonal.

### 📦 Cvičenie 2 - Výber zásoby pre vychystanie

| Pozícia | Šarža | Množstvo | Status |
|---|---|---:|---|
| P-01-01 | B01 | 35 ks | Dostupná |
| P-01-02 | B02 | 25 ks | Dostupná |
| Q-01-01 | B03 | 50 ks | Čaká na kontrolu kvality |

**Zadanie:** zákazník objednal 50 ks. Pre model predpokladajte, že dostupné šarže možno kombinovať a pravidlo vychystávania uprednostňuje B01. Zostavte návrh WT, označte nedostupnú zásobu a určte zostávajúce množstvo.

**Riešenie:** vychystanie 35 ks z P-01-01 a 15 ks z P-01-02. Dostupná zásoba má po vykonaní 10 ks, ďalších 50 ks čaká na kontrolu. Skutočná vyberacia stratégia musí zohľadniť konfiguráciu, požiadavky zákazníka a šaržové obmedzenia. Pri požiadavke jednej šarže by bolo treba situáciu vyriešiť iným spôsobom.

### 📋 Cvičenie 3 - Warehouse Tasks a Warehouse Orders

| Úloha | Aktivita | Zóna | Čas na úlohu |
|---|---|---|---:|
| T01 | PICK | A | 6 min |
| T02 | PICK | A | 9 min |
| T03 | PICK | B | 8 min |
| T04 | PICK | B | 7 min |
| T05 | PACK | B | 12 min |

**Zadanie:** vytvorte testovací návrh pracovných balíkov podľa zóny a aktivity s maximálnou dĺžkou 15 minút. Vysvetlite rozdiel medzi WT a WO.

**Riešenie:** WO1 obsahuje T01 a T02 (15 min); WO2 obsahuje T03 a T04 (15 min); WO3 obsahuje T05 (12 min). Ide o zjednodušený model pravidla WOCR, nie výstup konkrétnej konfigurácie SAP. Dĺžku balíka môže reálne ovplyvniť aj presun, kapacita zdroja a priority.

### 🔄 Cvičenie 4 - Doplnenie vychystávacej pozície

Vychystávacia pozícia P-01-01 má 12 ks, požadovanú cieľovú zásobu 60 ks a spúšťač doplnenia pod 20 ks. Rezervná pozícia R-02-01 má 90 ks dostupného materiálu. Neuvažujte zatiaľ otvorené skladové úlohy; obal umožňuje presun jednotlivých kusov.

**Zadanie:** navrhnite doplnenie, očakávaný stav oboch pozícií a kontrolu po vykonaní.

**Riešenie:** potrebné doplnenie je 60 - 12 = 48 ks. Po potvrdenom presune má vychystávacia pozícia 60 ks a rezervná 42 ks. Súhrnná zásoba sa nemení (102 ks). Pred vytvorením úlohy v reálnom systéme overujeme otvorené doplnenia, kapacitu pozície, pravidlá balenia a dostupnosť zásoby.

### 📝 Cvičenie 5 - Fyzická inventúra a analýza rozdielu

V EWM sa na pozícii A-01-03 eviduje 80 ks FG-100, pri fyzickom počítaní sa zistilo 76 ks. Skladníci zároveň hlásia rozpracovaný presun 4 ks, ktorý ešte nie je potvrdený.

**Zadanie:** vypočítajte odchýlku, navrhnite analýzu príčiny a kontrolu výsledku.

**Riešenie:** odchýlka fyzického stavu oproti evidencii je -4 ks (5 %). Rozpracovaná úloha môže rozdiel vysvetliť, ale nie je dôkazom jeho príčiny. Treba identifikovať konkrétny WT, zdroj, cieľ, fyzický stav oboch pozícií a status. Ak je presun fyzicky vykonaný, riešime jeho správne potvrdenie podľa postupu; ak nie, preveríme inventúru. Nesmie vzniknúť dvojité vyrovnanie.

### 🚚 Cvičenie 6 - Neúplná odchádzajúca dodávka

ODO D-20001 očakáva 60 ks FG-100. Vo vychystávacej zóne bolo potvrdených 55 ks. Zásielka čaká na balenie a expedíciu. Dopravca má naplánovaný odchod o 14:30.

**Zadanie:** zostavte rozhodovací postup. Určte, čo skontrolujete v `/SCWM/PRDO` a `/SCWM/MON`, kým sa rozhodne o expedícii.

**Riešenie:** rozdiel je 5 ks. Zistíme stav vychystania jednotlivých položiek, otvorené alebo chybové skladové úlohy a dostupnú zásobu. Overíme pravidlá čiastkovej dodávky a zákaznícke podmienky. Ak možno bezpečne doplniť množstvo, pripravíme ďalšiu úlohu podľa platného postupu. Ak nie, situáciu eskalujeme a rozhodnutie o čiastkovej expedícii zdokumentujeme. Nepotvrdíme 60 ks, keď fyzicky máme iba 55.

### 🧭 Cvičenie 7 - Architektúra riešenia a migrácia

Sklad A už prevádzkuje ECC LE-WM, má manuálne skladové operácie, jednu integráciu na výrobu a jednoduché usporiadanie. Sklad B používa automatizované dopravníky, pracuje na zmeny, potrebuje vlny, RF terminály a obsluhuje viaceré systémy. V oboch prípadoch sa pripravuje migrácia ERP.

**Zadanie:** vytvorte rozhodovaciu maticu, ktorá posúdi Stock Room Management, embedded EWM a decentralizované EWM. Zahrňte funkčný rozsah, licenciu, integráciu, kontinuitu prevádzky, školenia a testy.

**Riešenie:** pre A treba zhodnotiť, či požiadavky pokryje Stock Room Management alebo základný EWM. Pre B je vhodné detailne posúdiť pokročilé EWM a potenciálne decentralizovaný variant. Konkrétne rozhodnutie musí vychádzať z fit-to-standard analýzy, podporovaných kombinácií systémov a ekonomiky riešenia. Výsledkom má byť rozhodovací protokol, nie automatické priradenie produktu podľa veľkosti skladu.

## ✅ Kontrolný zoznam

- [ ] Rozlišujem MM-IM, ECC LE-WM, Stock Room Management a SAP EWM.
- [ ] Poznám rozdiel medzi embedded a decentralizovaným EWM a preveril som konkrétnu edíciu.
- [ ] Viem nájsť warehouse number, skladový typ, pozíciu, HU, produkt a skladovú zásobu.
- [ ] Rozlišujem skladovú požiadavku, WT, WO, WPT a potvrdenie.
- [ ] Viem oddeliť zaúčtovanie príjmu alebo výdaja od fyzických pohybov.
- [ ] Používam skladový monitor a transakcie podľa dostupného vydania a oprávnení.
- [ ] Pri rozdieloch kontrolujem otvorené úlohy, jednotky množstva, šarže a fyzické počítanie.
- [ ] Pred zásahom overujem stav integrácie a v testovacom prostredí dokumentujem výstupy.
- [ ] Nepoužívam historické transakcie LE-WM ako domnelé transakcie EWM.
- [ ] Pri migrácii pracujem s overenou dokumentáciou, testovacími dátami a schváleným testovacím prostredím.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Differentiating the SAP Solutions for Warehouse Management](https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/differentiating-the-sap-solutions-for-warehouse-management)
2. [SAP Learning - Outlining the Basics of SAP EWM](https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/outlining-the-basics-of-sap-ewm)
3. [SAP Learning - Introducing SAP S/4HANA Extended Warehouse Management](https://learning.sap.com/courses/exploring-business-processes-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/introducing-sap-s4-hana-extended-warehouse-management)
4. [SAP Learning - Contextualizing Warehouse Management in S/4HANA Cloud Public Edition](https://learning.sap.com/courses/applying-sap-s-4hana-cloud-public-edition-warehouse-management/contextualizing-warehouse-management-in-s-4hana-cloud-public-edition_bd13ab0e-5798-44e8-b1bd-4cf3c892ed40)
5. [SAP Learning - Processing Goods Receipt](https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/processing-goods-receipt)
6. [SAP Learning - Processing Goods for Shipping](https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/processing-goods-for-shipping)
7. [SAP Learning - Applying Warehouse Process Types](https://learning.sap.com/courses/customizing-core-processes-in-sap-s-4hana-ewm/applying-warehouse-process-types_f492e29e-142c-4f5a-b807-f0693cac88d1)
8. [SAP Learning - Creating Warehouse Orders](https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/creating-warehouse-orders)
9. [SAP Learning - Applying Storage Control](https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/applying-storage-control)
10. [SAP Help - Warehouse Management Monitor (/SCWM/MON)](https://help.sap.com/docs/SAP_EXTENDED_WAREHOUSE_MANAGEMENT/3d97bec9bf1649099384bb8167df3cf2/51cdcb53ad377114e10000000a174cb4.html)
11. [SAP Help - Supported SAP Transaction Codes (/SCWM/PRDI)](https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager)
12. [SAP Help - Display EWM Outbound Delivery Order in SAP EWM (/SCWM/PRDO)](https://help.sap.com/docs/s4hana-cloud-best-practices/sap-ewm-integration-delivery-based-production-integration-2vm-au/display-ewm-outbound-delivery-order-in-sap-ewm)
13. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

## 📖 Odporúčaná odborná literatúra

1. [Warehouse Management with SAP EWM](https://www.sap-press.com/warehouse-management-with-sap-ewm_3914/) - príručka procesov, konfigurácie a integrácie skladového riadenia. Pri staršom vydaní treba porovnať postupy s dokumentáciou aktuálneho S/4HANA.
2. [Introducing Extended Warehouse Management with SAP S/4HANA](https://www.sap-press.com/introducing-extended-warehouse-management-with-sap-s4hana_5010/) - zoznámenie s embedded a decentralizovaným EWM.
3. [EWM with SAP S/4HANA: Architecture and Programming](https://www.sap-press.com/ewm-with-sap-s4hana-architecture-and-programming_5670/) - architektúra, rozšírenia a programovanie.
4. [Integrated TM and EWM in SAP S/4HANA](https://www.sap-press.com/integrated-tm-and-ewm-in-sap-s4hana_5315/) - integrácia skladových a dopravných procesov.
5. [Extended Warehouse Management with SAP S/4HANA Certification Guide](https://www.sap-press.com/extended-warehouse-management-with-sap-s4hana-certification-guide_5745/) - odborná príprava a prehľad kľúčových oblastí. Aktuálnu dostupnosť konkrétneho certifikačného programu si overte na SAP Learning.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
