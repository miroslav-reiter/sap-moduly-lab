# SAP PP (Production Planning) - TOP T-Code: CS03, CA03, MD04, MD13 a CO03 🏭

**Autor:** Miroslav Reiter | IT Academy

[Naspäť na SAP Moduly Lab](../README.md) | [SAP PP - cvičenia](SAP_PP_Production_Planning_Cvicenia.md) | [SAP PP - certifikačný test](SAP_PP_Production_Planning_Certifikacny_Test.md) | [SAP MM - TOP transakcie](../SAP_MM_Materials_Management/SAP_MM_TOP_Transakcne_Kody.md)

## Súvislosti výroby a plánovania

| T-Code | Anglický názov | Čo zobrazuje |
|---|---|---|
| CS03 | Display Material BOM | Kusovník materiálu, teda štruktúru komponentov výrobku. |
| CA03 | Display Routing | Výrobný postup, teda poradie operácií a pracoviská. |
| MD04 | Stock/Requirements List | Aktuálnu dynamickú situáciu zásob, príjmov a potrieb materiálu. |
| MD13 | Display Planned Order | Detail jednej plánovanej zákazky, interného návrhu na pokrytie potreby. |
| CO03 | Display Production Order | Detail existujúcej výrobnej zákazky. |

BOM (Bill of Material) odpovedá na otázku **z čoho a koľko vyrábame**, routing na otázku **ako, kde a v akom poradí vyrábame**. Production Version (výrobná verzia) prepája vhodnú alternatívu BOM a výrobný postup/receptúru pre relevantné podmienky. MRP (Material Requirements Planning) vyhodnocuje potreby a navrhuje doplnenie. MD04 kontroluje aktuálny stav plánovacích prvkov, MD13 zobrazuje detail návrhu. Nákupná požiadavka je následný dokument obstarávania (SAP MM), nie to isté ako plánovaná zákazka.

Všetky nižšie uvedené snímky sú autentické dodané podklady. Neobsahujú vyplnený kusovník, routing ani výsledné plánovacie dáta; preto za skutočne overené považujeme iba zobrazené menu, vstupné polia, nápovedu a chybové hlásenie. Dostupnosť transakcií a oprávnenia sa líšia podľa edície, konfigurácie a výukového účtu.

## CS03 - Display Material BOM (zobrazenie kusovníka) 🧩

![SAP Easy Access - CS03 Display pod Material BOM](images/production/01_cs03_menu.png)

**Cesta na snímke:** Logistics > Production > Master Data > Bills of Material > Bill of Material > Material BOM > CS03 - Display.

| Položka | Význam |
|---|---|
| CS01 - Create | Založenie kusovníka. |
| CS02 - Change | Zmena kusovníka. |
| CS03 - Display | Zobrazenie existujúceho kusovníka materiálu. |
| Plant Assignment | Priradenie kusovníka k závodom. |
| Assignment of Configurable Material | Priradenia týkajúce sa konfigurovateľného materiálu. |
| BOM Group | Funkcie skupiny kusovníkov. |
| Multilevel | Viacúrovňová štruktúra kusovníka. |
| Document Structure | Štruktúry dokumentov. |
| Equipment BOM | Kusovník zariadenia. |
| Functional Location BOM | Kusovník technického miesta. |
| Order BOM | Kusovník zákazky. |
| WBS BOM | Kusovník priradený k WBS prvku projektu. |

Ostatné viditeľné položky Master Data: **CMXSV - Standard XStep Repository**, repozitár štandardných execution steps; **Material Master**, kmeň materiálu; **C223 - Production Versions**, výrobné verzie; **Work Centers**, pracoviská; **Extras**, doplnkové funkcie; **Reporting**, reporty; **Environment**, súvisiace funkcie.

![SAP Easy Access - druhý dodaný záber CS03](images/production/02_cs03_menu_repeat.png)

Druhý dodaný záber CS03 je binárne zhodný s prvým. Je zachovaný ako samostatný podklad, nie nový krok.

### Použitie a interpretácia kusovníka

Pri reálnom zobrazení CS03 podľa štandardnej dokumentácie SAP vyberiete **Material** (výrobok alebo zostavu), **Plant** (závod, ak je relevantný), **BOM Usage** (účel kusovníka), prípadne alternatívu a platnosť. Na obrazovke kusovníka kontrolujte množstvo základnej zostavy a položky komponentov s ich množstvami a jednotkami. Konkrétne vstupné polia a dostupné varianty sa môžu líšiť; na dodaných záberoch vidíme iba menu.

**Ilustračný príklad (nie dáta zo snímky):** bicykel má základné množstvo 1 ks, kusovník obsahuje rám 1 ks, kolesá 2 ks a reťaz 1 ks. Pre 5 bicyklov je teoretická potreba 5 rámov, 10 kolies, 5 reťazí bez uvažovania strát či zaokrúhľovania. Reálne MRP zohľadňuje platnú štruktúru, zásoby a plánovacie parametre.

## CA03 - Display Routing (zobrazenie výrobného postupu) ⚙️

![CA03 Display - menu a autentické hlásenie o chýbajúcom oprávnení](images/production/03_ca03_not_authorized.png)

**Cesta na snímke:** Logistics > Production > Master Data > Routings > Routings > Standard Routings > CA03 - Display.

| Položka | Význam |
|---|---|
| CA01 - Create | Založenie štandardného výrobného postupu. |
| CA02 - Change | Zmena výrobného postupu. |
| CA03 - Display | Zobrazenie výrobného postupu. |
| Reference Operation Sets | Referenčné súbory opakovane využiteľných operácií. |
| Rate Routings | Výrobné postupy založené na produkčných rýchlostiach. |
| Reference Rate Routing | Referenčný postup pre produkčné rýchlosti. |
| Line Design | Návrh výrobnej linky. |
| Rough-Cut Planning Profiles | Profily hrubého plánovania kapacít. |
| Production Resources and Tools | Výrobné prostriedky a nástroje (PRT). |
| CAPP Standard Values | Štandardné hodnoty pre počítačom podporované plánovanie procesu. |
| Standard Trigger Points | Štandardné spúšťacie body pre definované procesné funkcie. |
| Engineering Change Management | Riadenie technických zmien. |

**Dôležitá skutočnosť zo snímky:** stavový riadok obsahuje presné hlásenie **You are not authorized to use transaction CA03**. V tomto výukovom prihlásení sa transakciu nepodarilo otvoriť. Viditeľná položka v menu sama osebe nedokazuje prístup. Nepokúšajte sa obmedzenie obísť cez inú transakciu alebo program; na cvičenie využite prístup s riadne prideleným oprávnením.

### Čo by sme kontrolovali v autorizovanom CA03

Podľa štandardného SAP routingu možno kontrolovať skupinu a počítadlo výrobného postupu, väzbu na materiál/závod, platnosť, operácie, pracoviská, control key (riadiaci kľúč), základné množstvo a štandardné časy (príprava, strojový alebo pracovný čas, podľa nastavenia pracoviska). Pracovisko (**Work Center**) je zdroj vykonania operácie a pomáha pri termínovom plánovaní, kapacitách a kalkulácii. Tieto obrazovky nie sú zachytené v dodaných podkladoch.

Ilustračný príklad výroby bicykla: montáž rámu, montáž kolies, kontrola a balenie. Kusovník v CS03 opisuje komponenty, zatiaľ čo routing opisuje ich spracovanie a poradie operácií. Na kontrolu reálneho výrobného postupu potrebujete platné dáta a dostupný zobrazovací prístup.

## MD04 - Stock/Requirements List (zoznam zásob a potrieb) 📊

MD04 zobrazuje dynamický obraz aktuálnych zásob, plánovaných a existujúcich príjmov a rôznych potrieb. Pri opätovnom otvorení alebo obnovení načíta aktuálne prvky; MD05 je klasický MRP List zachytávajúci situáciu pri poslednom relevantnom plánovacom behu, ak bol zoznam vytvorený. MD04 nie je samotný MRP plánovací beh ani automatické spustenie objednávok.

![SAP Easy Access - Production MRP Evaluations MD04](images/production/04_md04_menu.png)

**Cesta:** Logistics > Production > MRP > Evaluations > MD04 - Stock/Requirements List.

| Kód / názov v menu | Význam |
|---|---|
| MD05 - MRP List | MRP zoznam z plánovania (ak existuje). |
| MD06 - MRP List - Collective Display | Hromadný prístup k MRP zoznamom. |
| MDLD - Print MRP List | Tlač MRP zoznamu. |
| MD04 - Stock/Requirements List | Aktuálna situácia zásob a potrieb jedného materiálu. |
| MD07 - Stock/Requirements List: Collective Display | Kolektívne zobrazenie aktuálnej plánovacej situácie viacerých materiálov. |
| MD45 / MD46 - Planning Result / Collective Display | Výsledok plánovania a kolektívne zobrazenie. |
| MD44 - Planning Situation: Material | Plánovacia situácia materiálu. |
| MD47 - Planning Situation: Product Group | Plánovacia situácia produktovej skupiny. |
| MD48 - Planning Situation: All Plants | Plánovacia situácia všetkých závodov podľa možností reportu. |
| MD4C - Order Report | Prehľad zákazky. |
| CO46 - Order Progress | Priebeh zákazky. |
| MD09 - Pegged Requirements | Nadviazanie potrieb na zdroje, ktorými sú vyvolané. |

V nadradenom menu Production sú **Master Data**, **SOP** (Sales and Operations Planning), **DRP** (Distribution Requirements Planning), **Production Planning** a **MRP**. V MRP sú **Planning** (plánovanie), **Planned Order** (plánované zákazky), **Evaluations** (vyhodnotenia).

![MD04 - Stock/Requirements List: Initial Screen](images/production/05_md04_initial.png)

| Prvok | Význam |
|---|---|
| Individual access | Individuálny prístup; zvolená karta na snímke. |
| Collective access | Kolektívny prístup k viacerým položkám podľa podporovaných kritérií. |
| Material | Identifikátor materiálu; ikona vstupnej nápovedy umožňuje vyhľadať kód. |
| MRP Area | Oblasť plánovania potrieb materiálu. |
| Plant | Závod. Vyberá sa relevantný organizačný kontext plánovania. |
| With filter | Použitie filtra pri vytvorení alebo zobrazení zoznamu; na snímke nezaškrtnuté. |
| Save / Back / Exit / Cancel / System / Menu | Funkcie klienta. Save pri úvodnej obrazovke nesmie byť zamieňané za potvrdenie výrobnej zákazky. |

Žiadna hodnota Material, MRP Area ani Plant na záberoch nie je vyplnená. Pri cvičení zadajte platný materiál z výukového systému a príslušný plánovací kontext. Otvorte zoznam a sledujte dátum, typ MRP prvku, príjem/potrebu a dostupné množstvo. Porovnajte s MMBE podľa rovnakého materiálu a závodu: MMBE ukazuje zásoby podľa typu a miesta, MD04 časovo usporiadanú situáciu vrátane potrieb a očakávaných príjmov. Niektoré následné funkcie MD04 môžu meniť plánovacie prvky, pri tréningovom prehliadaní ich nespúšťajte.

**Ilustračný výpočet:** Ak je za zjednodušených predpokladov použiteľných 20 ks, zajtra potreba 30 ks a príjem 15 ks až pozajtra, zajtra chýba 10 ks, hoci po neskoršom príjme bude bilancia +5 ks. Toto nie je výsledok z dodaného systému.

## MD13 - Display Planned Order (zobrazenie plánovanej zákazky) 🗓️

Plánovaná zákazka (Planned Order) je nezáväzný interný návrh pokrytia potreby, ktorý môže vzniknúť plánovaním alebo ručne. Sama osebe nespúšťa výrobu ani obstaranie. Podľa typu a obstarávacej stratégie ju možno konvertovať na výrobnú zákazku, procesnú zákazku alebo nákupnú požiadavku.

![SAP Easy Access - Planned Order MD13 Individual Display](images/production/06_md13_menu.png)

**Cesta:** Logistics > Production > MRP > Planned Order > Display > MD13 - Individual Display.

| Položka | Význam |
|---|---|
| MD11 - Create | Založenie plánovanej zákazky. |
| MD12 - Change | Zmena plánovanej zákazky. |
| MD13 - Individual Display | Zobrazenie jednej plánovanej zákazky. |
| MD16 - Collective Display | Hromadné zobrazenie plánovaných zákaziek. |
| Convert to Purchase Requisition | Konverzia na nákupnú požiadavku. |
| Convert to Production Order | Konverzia na výrobnú zákazku. |
| Convert to Process Order | Konverzia na procesnú zákazku. |
| MDVP - Collective Availability Check | Kolektívna kontrola dostupnosti plánovaných zákaziek. |
| MDAC - Execute Action | Vykonanie akcie pre plánované zákazky podľa dostupných možností. |
| Evaluations / Master Data / Environment | Vyhodnotenia, kmeňové údaje a súvisiace funkcie. |
| Shop Floor Control / Capacity Planning / Repetitive Manufacturing | Riadenie dielenskej výroby, plánovanie kapacít a opakovaná výroba. |

![MD13 - Display planned order: Initial screen s Performance Assistant](images/production/07_md13_f1_help.png)

**Planned order** je pole čísla plánovanej zákazky, nie čísla materiálu. Na snímke je otvorený **Performance Assistant**, teda kontextová F1 nápoveda. Nadpis **Planned order number** vysvetľuje, že ide o číslo, ktoré konkrétne identifikuje plánovanú zákazku pre materiál. Nezobrazuje sa žiadne číslo zákazky ani jej detail. V hornej lište samotnej transakcie sú Menu, Back, Exit, Cancel a System. V okne nápovedy sú navigačné ikony a tlač; presné funkcie neoznačených ikon identifikujte tooltipom.

**Praktický postup:** v MD04 nájdite plánovaciu položku typu Planned Order, ak existuje. Otvorte MD13 pre jej konkrétne číslo a v autorizovanom prostredí overte zobrazené množstvo, termíny, materiál, závod a typ obstarania. Následne odlíšte plánovací návrh od výrobnej zákazky a od nákupnej požiadavky. Dodané snímky zobrazujú iba vstup a nápovedu, preto nepreukazujú konkrétny plánovací návrh ani konverziu.

## Praktické cvičenia SAP PP 🧩

1. **BOM a routing:** vysvetlite rozdiel CS03 a CA03.
2. **Oprávnenie:** čo preukazuje hlásenie na zachytenej obrazovke CA03? Aký je správny postup?
3. **Výpočet:** pri ilustračnom kusovníku 2 kolesá na bicykel, koľko kolies treba na 5 bicyklov bez strát?
4. **Dynamické plánovanie:** vysvetlite rozdiel MD04 a MD05.
5. **Kontext:** ktoré polia vyplníte v štandardnom MD04, aby ste čítali relevantný materiál?
6. **Plánovaný nedostatok:** čo znamená negatívna dostupnosť v budúcom termíne, ak je stav MMBE dnes kladný?
7. **Číslo dokladu:** prečo v MD13 nemáte zadávať číslo materiálu?
8. **Konverzia:** aký je rozdiel medzi plánovanou a výrobnou zákazkou? V akom prípade môže plánovaná zákazka viesť k PR?
9. **Dôkazy:** ktoré informácie sú na dodaných snímkach reálne dostupné a ktoré vyžadujú prístup do výukového systému?

<details>

<summary>✅ Zobraziť správne odpovede / Show answers</summary>

1. Kusovník = komponenty a množstvá; routing = poradie operácií, pracoviská a štandardné hodnoty.
2. Prístup do CA03 bol zamietnutý. Požiadajte správcu o riadne zobrazovacie oprávnenie; neobchádzajte kontrolu.
3. 10 kolies.
4. MD04 je dynamický aktuálny zoznam, MD05 zachytáva plánovaciu situáciu z relevantného MRP behu, ak bol zoznam vytvorený.
5. Material a relevantný Plant alebo MRP Area; filter podľa potreby.
6. Dnešná skladová zásoba nemusí stačiť na budúce termínované potreby. MD04 zahŕňa očakávané príjmy a potreby, MMBE aktuálny stav.
7. MD13 identifikuje jednu plánovanú zákazku jej číslom, nie všetky zákazky jedného materiálu.
8. Plánovaná zákazka je návrh, výrobná zákazka je realizačný doklad. Pri externom obstarávaní môže vzniknúť PR podľa konfigurácie.
9. Vidíme cesty v menu, vstupné labely MD04/MD13, nápovedu a chybu oprávnenia CA03. Konkrétne komponenty, operácie, termíny, množstvá a čísla zákaziek nie sú zobrazené.

</details>

## Oficiálne zdroje SAP

1. [Displaying a Material BOM - CS03](https://help.sap.com/docs/SAP_ERP/349992fb60854a62a264d716ad5c8f54/e28e5b549fb50e4ee10000000a423f68.html)
2. [SAP Help - Routings, CA01/CA02/CA03](https://help.sap.com/docs/SCMCSCMM/58debfd9c4834be0969d2e976905525e/ce1bf0c7730c10148a1a860de869fac8.html)
3. [SAP Learning - Analyzing the Master Data Relevant to Create Production Orders](https://learning.sap.com/courses/manage-production-orders-in-sap-s4hana-manufacturing/analyzing-the-master-data-relevant-to-create-production-orders)
4. [SAP Learning - Explaining Master Data in Supply Chain Planning](https://learning.sap.com/courses/exploring-advanced-production-planning-with-sap-s-4hana-pp-ds/explaining-master-data-in-supply-chain-planning-1)
5. [SAP ERP - Transaction Codes for MRP (PP-MRP)](https://help.sap.com/docs/SAP_ERP_SPV/85d3fce10e264972a0155c8b46ecf93b/f3a9ce5314894208e10000000a174cb4.html)
6. [Monitor Stock / Requirements List (MD04)](https://help.sap.com/docs/SAP_S4HANA_CLOUD/2bba750d1e124e1ea2a039bb1cd9b6c5/daf35d93b67542c0b1f6a18807e9f6e9.html)
7. [Display Planned Order (MD13)](https://help.sap.com/docs/SAP_S4HANA_CLOUD/2bba750d1e124e1ea2a039bb1cd9b6c5/d4d22ff7d54e4db7b24d707c13b212f2.html)
8. [Conversion of Planned Orders](https://help.sap.com/docs/SAP_S4HANA_ON-PREMI-SE/af9ef57f504840d2b81be8667206d485/c498b6535fe6b74ce10000000a174cb4.html)
9. [SAP Learning - Understanding MRP in SAP S/4HANA](https://learning.sap.com/courses/exploring-production-planning-in-sap-s-4hana/understanding-mrp-in-sap-s-4hana)

Snímky obrazovky: dodané tréningové podklady Miroslava Reitera, zachované bez úprav. Obsahuje 10 snímok (9 unikátnych).

## CO03 - Display Production Order (zobrazenie výrobnej zákazky) 🏭

Výrobná zákazka označuje vykonateľný výrobný doklad s materiálom, množstvom, termínmi, operáciami a komponentmi. Vzniká napríklad konverziou plánovanej zákazky alebo priamym založením. Zobrazenie CO03 umožňuje kontrolu zákazky bez zmeny jej údajov; nie je to transakcia na potvrdzovanie vykonanej práce ani na zaúčtovanie spotreby.

![CO03 - menu Shop Floor Control, Order, Display](images/production/10_co03_menu.png)

**Cesta:** Logistics > Production > Shop Floor Control > Order > CO03 - Display.

| Položka | Účel |
|---|---|
| Create | Priečinok možností založenia výrobnej zákazky (napríklad CO01). |
| CO02 - Change | Zmena existujúcej výrobnej zákazky. |
| CO03 - Display | Zobrazenie výrobnej zákazky. |
| Simulation Order | Funkcie simulačnej zákazky; nejde o štandardnú realizačnú zákazku. |

![CO03 - Production Order Display: Initial Screen](images/production/08_co03_initial.png)

| Prvok | Význam |
|---|---|
| Order | Číslo výrobnej zákazky, nie číslo materiálu ani plánovanej zákazky. Ikona vedľa poľa otvorí vstupnú nápovedu. |
| Order Header | Hlavička vybranej zákazky, napríklad materiál, množstvo, termíny a stav. |
| Operation Overview | Prehľad výrobných operácií a pracovísk. |
| Component Overview | Prehľad komponentov požadovaných na výrobu. |
| Document Overview | Súvisiace dokumenty podľa dostupnosti. |
| Sequence Overview | Prehľad sekvencií operácií. |
| Menu, Back, Exit, Cancel, System | Štandardné navigačné funkcie. |

**Selection for Collective Orders** umožňuje rozlíšiť rozsah zobrazenia pri hierarchii prepojených výrobných zákaziek (collective order), napríklad pre výrobu nadradeného výrobku a jeho komponentov v priamych výrobných väzbách.

| Voľba | Význam |
|---|---|
| Order entered | Iba zadaná zákazka. |
| Order sub-tree | Vetva od zadanej zákazky vrátane súvisiacich podriadených zákaziek. |
| Collective order | Celá súvisiaca kolektívna štruktúra. |
| Display overview | Prehľad kolektívnej štruktúry; na snímke zvolený. |

Na úvodnej snímke nie je vyplnené číslo Order. Nejde teda o doklad, ktorý bol úspešne zobrazený.

![CO03 - Order Number (1), Production Orders per Controlling Area](images/production/09_co03_order_search.png)

### Order Number (1) - vstupná nápoveda

| Pole | Význam |
|---|---|
| Category | Typ vyhľadávania, na snímke Production Orders per Controlling Area. |
| Controlling Area | Kontrolingový okruh, organizačná jednotka nákladového účtovníctva. |
| Processing group | Skupina spracovania použitá ako kritérium, podľa konfigurácie; tento záber neukazuje hodnotu. |
| Order Type | Druh výrobnej zákazky (riadi povolené procesy a nastavenia podľa konfigurácie). |
| Order | Konkrétny identifikátor zákazky. |
| Description | Textový opis zákazky. |
| Maximum No. of Hits | Limit počtu výsledkov vyhľadávania, na snímke 500. |
| Start Search | Spustenie vyhľadávania; neznamená založenie ani uvoľnenie zákazky. |

Žlté šípky otvárajú viacnásobný výber; ikona vstupnej nápovedy pri Controlling Area pomáha vyhľadať platnú hodnotu. Ikona tlačiarne poskytuje tlač podľa klienta. Všetky výberové polia dokladu sú prázdne. Záber nepreukazuje žiadne výsledné číslo zákazky.

**Praktický postup:** vo výukovom systéme s oprávnením vyhľadajte existujúce číslo zákazky. Zobrazte hlavičku a overte status, materiál, množstvo a termín; porovnajte Operation Overview s platným routingom a Component Overview s kusovníkom. Výrobná zákazka môže obsahovať zmenené alebo špecifické dáta, preto nie je zaručená bezvýhradná zhoda s aktuálnym kmeňom. Ak porovnávate s MD13, použite súvisiaci plánovací prvok a overte skutočný stav konverzie.

### Cvičenia CO03

1. Ktorá transakcia zobrazuje výrobnú zákazku a ktorá plánovanú?
2. Ktorý prehľad použijete na kontrolu komponentov a ktorý na operácie?
3. Čo znamená hodnota 500 v nápovede?
4. Rozlíšte Order entered, Order sub-tree a Collective order.
5. Prečo nestačí z prázdnej obrazovky potvrdiť realizáciu výroby?

<details>

<summary>✅ Zobraziť správne odpovede / Show answers</summary>

1. CO03 zobrazuje výrobnú zákazku, MD13 plánovanú.
2. Component Overview pre komponenty, Operation Overview pre operácie.
3. Maximálny počet vyhľadávacích výsledkov.
4. Prvá voľba iba konkrétnu zákazku, druhá príslušnú vetvu a tretia celú kolektívnu štruktúru.
5. Chýba identifikátor a načítaný doklad so stavom, množstvami a potvrdeniami.

</details>

### Oficiálne zdroje SAP k CO03

1. [SAP Help - Display Production Order (CO03)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/fe39e10a9a864a8f8dc9537704f0fa13/e8021fefc094432eb038bcd7f3ea98fc.html)
2. [SAP ERP - Maintaining Collective Orders](https://help.sap.com/docs/SAP_ERP_SPV/bfece09273bd474d82fdd97bae070c25/c704b753128eb44ce10000000a174cb4.html)
3. [SAP Learning - Analyzing the Master Data Relevant to Create Production Orders](https://learning.sap.com/courses/manage-production-orders-in-sap-s4hana-manufacturing/analyzing-the-master-data-relevant-to-create-production-orders)
