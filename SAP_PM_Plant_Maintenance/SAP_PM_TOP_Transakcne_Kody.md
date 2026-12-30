# SAP PM (Plant Maintenance) - TOP T-Code: IL03, IE03, IW23, IW33 a IP03 🔧

**Autor:** Miroslav Reiter | IT Academy

[Naspäť na SAP Moduly Lab](../README.md) | [SAP PM - cvičenia](SAP_PM_Plant_Maintenance_Cvicenia.md) | [SAP PM - certifikačný test](SAP_PM_Plant_Maintenance_Certifikacny_Test.md) | [SAP PP - TOP transakcie](../SAP_PP_Production_Planning/SAP_PP_TOP_Transakcne_Kody.md)

## Technické objekty v údržbe

| T-Code | Anglický názov | Účel |
|---|---|---|
| IL03 | Display Functional Location | Zobrazenie funkčného/technického miesta, teda pozície v technickej štruktúre. |
| IE03 | Display Equipment | Zobrazenie konkrétneho samostatne udržiavaného fyzického zariadenia. |
| IW23 | Display PM Notification | Zobrazenie individuálneho hlásenia údržby. |
| IW33 | Display Order | Zobrazenie existujúcej zákazky údržby. |
| IP03 | Display Maintenance Plan | Zobrazenie existujúceho plánu preventívnej údržby. |

Functional Location opisuje miesto alebo funkciu v technologickej hierarchii. Equipment opisuje fyzický objekt, napríklad konkrétne čerpadlo, motor či stroj. Zariadenie môže byť inštalované na funkčnom mieste, ale môže sa aj premiestniť. Jeho identita a história údržby zostávajú samostatne evidované. Materiál v SAP MM opisuje zásobovaný typ položky; záznam Equipment je konkrétny technický objekt. Nie každý materiál musí mať záznam Equipment.

Praktická väzba PM, PP a MM: porucha motora linky sa eviduje k zariadeniu, jeho technické miesto určí pozíciu, údržba potrebuje náhradný materiál z MM a výroba PP zohľadňuje odstávku podľa plánovania. Tento návod používa dodané snímky SAP ECC výukového rozhrania; zobrazené sú menu a vstupné obrazovky, nie konkrétny načítaný technický objekt či vykonaná údržba.

## IL03 - Display Functional Location (zobrazenie funkčného miesta)

![SAP Easy Access - IL03 Display](images/technical_objects/01_il03_menu.png)

**Cesta:** Logistics > Plant Maintenance > Management of Technical Objects > Functional Location > IL03 - Display.

| Položka | Význam |
|---|---|
| IL01 - Create | Založenie funkčného miesta. |
| IL02 - Change | Zmena funkčného miesta. |
| IL03 - Display | Zobrazenie existujúceho funkčného miesta. |
| List Editing | Funkcie zoznamového spracovania funkčných miest. |
| IH01 - Structural Display | Štrukturálne zobrazenie hierarchie funkčného miesta. |
| Labels | Funkcie označovania funkčných miest. |
| Reference Location | Referenčné miesto, vzor štruktúry alebo údajov. |
| Object Link | Väzby technických objektov. |
| Measurement Documents | Evidencia meraní, podľa dostupných funkcií. |

![IL03 - Display Functional Location: Initial screen](images/technical_objects/02_il03_initial.png)

### Zadanie technického miesta

| Prvok na snímke | Význam |
|---|---|
| Functional loc. | Identifikátor funkčného miesta. Je prázdny; vstupná nápoveda je dostupná cez ikonu pri poli. |
| Edit mask | Maska formátu identifikátora. Na snímke presne XXXX-XXX-AA-NN. |
| HierLevels | Čísla hierarchických úrovní 1, 2, 3, 4. |
| Labeling system | Systém označovania. Viditeľný kód A a opis IDES AG. |
| StrIndicator | Structure Indicator, kód A, opis Structure A. Určuje masku označenia a úrovne. |
| Ikona hierarchického stromu | Pomáha s výberom/zobrazením štruktúry, presnú funkciu overte nápovedou klienta. |

**Maska XXXX-XXX-AA-NN** predstavuje štyri segmenty, oddeľované spojovníkom. X môže podľa SAP pravidiel predstavovať písmeno, číslo a podporované špeciálne znaky; A písmeno; N číslicu. V uvedenom tvare ide o 4, 3, 2 a 2 znaky, pričom posledné dve pozície sú číselné. Príklad `PL01-L01-PM-01` je vymyslená pomôcka na pochopenie tvaru, **nie existujúci objekt z dodaného systému**. Význam jednotlivých segmentov (závod, hala, systém, pozícia) určuje podniková konvencia, nie samotný znak X alebo A. IDES je výukový/demonštračný model, nie názov identifikovaného reálneho zákazníka.

**Horná lišta:** Menu, Back, Exit, Cancel a System sú základná navigácia. **Refresh screen** obnoví obrazovku, **Object info...** poskytuje súvisiace informácie o technickom objekte, **Address** adresné údaje, **Partners** partnerské funkcie. Konkrétne hodnoty možno kontrolovať iba po načítaní existujúceho funkčného miesta.

### Praktický postup

V autorizovanom výukovom systéme otvorte IL03. Ak poznáte označenie, zadajte ho do Functional loc.; inak použite vstupnú nápovedu a overte príslušný identifikátor. Po otvorení skontrolujte opis, nadradené miesto, organizačný kontext a pridelené zariadenia podľa dostupných dát. Porovnajte štruktúru s reálnym umiestnením objektu. Z dodaného záberu nevidíme individuálne technické miesto ani potvrdenú hierarchickú väzbu.

## IE03 - Display Equipment (zobrazenie zariadenia)

![SAP Easy Access - IE03 Display](images/technical_objects/03_ie03_menu.png)

**Cesta:** Logistics > Plant Maintenance > Management of Technical Objects > Equipment > IE03 - Display.

| Položka | Význam |
|---|---|
| IE01 - Create (General) | Všeobecné založenie kmeňa zariadenia. |
| Create (Special) | Špecializované funkcie založenia. |
| IE02 - Change | Zmena kmeňa zariadenia. |
| IE03 - Display | Zobrazenie existujúceho zariadenia. |
| IE4N - Dismantling/Installation with Goods Movement | Demontáž/inštalácia zariadenia s pohybom materiálu, ak je príslušný proces nakonfigurovaný. |
| List Editing | Zoznamové spracovanie zariadení. |
| IH03 - Structural Display | Štrukturálne zobrazenie hierarchie zariadenia. |
| Object Link | Väzby technických objektov. |
| Measurement Documents | Meracie doklady. |

![IE03 - Display Equipment: Initial Screen s vyhľadávaním podľa technického ID](images/technical_objects/04_ie03_equipment_search.png)

### Vyhľadanie zariadenia

Na zábere je **Equipment** prázdne a otvorená nápoveda **Equipment Number (1)**. Vybraná kategória **Equipment by technical ID number** umožňuje hľadať podľa technického označenia.

| Pole | Význam |
|---|---|
| Category | Vyhľadávacia kategória; aktuálne Equipment by technical ID number. |
| Technical IdentNo. | Technické identifikačné číslo používané na označenie zariadenia podľa podnikovej praxe; môže byť externým označením. |
| Equipment | Interný identifikátor SAP zariadenia, odlišný od technického identifikačného čísla. |
| Equipment descript. | Textový opis zariadenia. |
| Language Key | Jazyk opisu; EN, symbol = na snímke označuje rovnosť. |
| Maximum No. of Hits | Horný limit počtu výsledkov vyhľadávania, 500. |
| Start Search | Spustenie vyhľadávania, nie vytvorenie ani zmenu objektu. |

Žlté šípky umožňujú viacnásobný výber. Ikona tlačiarne je tlačový nástroj; Menu, Back, Exit, Cancel a System na hlavnej obrazovke slúžia na navigáciu. Číslo zariadenia, technické číslo a opis sú prázdne, preto zo snímky nemožno určiť konkrétny stroj, výrobcu, sériové číslo ani miesto montáže.

### Čo kontrolovať po načítaní zariadenia

V závislosti od kategórie a konfigurácie sa môžu zobrazovať všeobecné údaje (opis, výrobca, model, technické identifikačné údaje), umiestnenie či nadradené zariadenie, organizačné údaje (plánovací závod, pracovisko údržby), nákladové stredisko, partneri alebo štrukturálne väzby. Pri správe individuálneho fyzického objektu je dôležité odlíšiť **Equipment Number**, **Technical IdentNo.**, **Serial Number** a prípadný **Material Number**. Nejde o vzájomne zameniteľné kódy.

Prakticky vyhľadajte autorizované výukové zariadenie, overte jeho identitu a funkčné miesto montáže. Porovnajte cez IL03, ktorá časť technickej štruktúry je evidovaná pod daným označením. Pri zámene motora sa môže zmeniť zariadenie inštalované na mieste, zatiaľ čo funkčné miesto ostáva. Skutočnú demontáž/inštaláciu ani pohyb materiálu v tomto zobrazovacom cvičení nevykonávajte.

## Praktické cvičenia SAP PM 🧩

1. Rozlíšte Functional Location a Equipment na príklade, keď sa motor premiestňuje medzi linkami.
2. Ktorá transakcia zobrazuje technické miesto, ktorá konkrétne zariadenie a ktorá mení zariadenie?
3. Koľko segmentov ukazuje XXXX-XXX-AA-NN a aký typ znakov je v poslednom segmente?
4. Čo predstavuje Structure Indicator A? Znamená A rovnaké organizačné údaje vo všetkých systémoch?
5. Prečo sa pri IE03 líši Equipment Number od Technical IdentNo. alebo Material Number?
6. Čo znamenajú EN a 500 v nápovede k zariadeniu?
7. Pri poruche výrobného zariadenia vysvetlite spoluprácu PM, PP a MM.
8. Dokazuje prázdna snímka IL03 alebo IE03, že konkrétne zariadenie či funkčné miesto je založené?

<details>

<summary>✅ Zobraziť správne odpovede / Show answers</summary>

1. Funkčné miesto opisuje pozíciu v technickej hierarchii, Equipment konkrétny motor; po presune môže mať motor iné funkčné miesto.
2. IL03, IE03, IE02.
3. Štyri segmenty; posledné dve pozície sú číslice.
4. Definuje masku a hierarchické úrovne podľa konfigurácie. Samotný kód A nehovorí, aké segmenty používa iný podnik.
5. Equipment Number identifikuje kmeň technického objektu v SAP; Technical IdentNo. môže byť externé technické označenie; Material Number identifikuje typ materiálu.
6. EN je filter jazyka opisu, 500 je maximálny počet výsledkov, nie počet zariadení.
7. PM eviduje poruchu a údržbu, PP rieši dopad na výrobu/kapacity, MM podporuje náhradné diely a materiálové pohyby.
8. Nie. Treba vyhľadať a načítať objekt v autorizovanom systéme.

</details>

## Oficiálne zdroje SAP

1. [SAP ERP - Transactions IE01/IE02/IE03, IL01/IL02/IL03](https://help.sap.com/docs/SAP_ERP/61f8c51bfee94fa78c8835db685249eb/bcd8c353b677b44ce10000000a174cb4.html)
2. [SAP ERP - Display Functional Location (IL03)](https://help.sap.com/docs/SAP_ERP/5252d489c1e54048a42440b5b4d7e551/58fe3b54fcdc42b6a6dc7054d4f25cdb.html)
3. [SAP Help - Structure Indicator](https://help.sap.com/docs/s4hana-best-practices/create-functional-location-5lm/structure-indicator)
4. [SAP Help - Creating Functional Location, Edit Mask](https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-user-guide-maintenance-persona/creating-functional-location)
5. [SAP Learning - Explaining Technical Asset Structures](https://learning.sap.com/courses/discovering-sap-enterprise-asset-management/explaining-technical-asset-structures_bcb5b28f-a3a4-4ad6-bd20-1510a79a0517)
6. [SAP Learning - Analyzing Functional Locations](https://learning.sap.com/courses/technical-object-management/analyzing-functional-locations_ae187bc0-b95d-4cbf-bb35-228d462925e4)
7. [SAP Learning - Analyzing Equipment](https://learning.sap.com/courses/technical-object-management/analyzing-equipment_bd036aaf-5c0f-4b74-8d40-8d2ab369f6c0)
8. [SAP Learning - Using Equipment and Serial Numbers](https://learning.sap.com/courses/exploring-business-processes-in-sap-s-4hana-asset-management/using-equipment-and-serial-numbers_edd6b2ef-0a26-4eb9-8e0b-b1f8ee03e41c)
9. [SAP ERP - Assigning a Superior Functional Location](https://help.sap.com/docs/SAP_ERP/f0e0dd7850e64947aa66a647f8d3af09/8e78bb53707db44ce10000000a174cb4.html)
10. [SAP Help - System Types, IDES model company](https://help.sap.com/docs/SAP_NETWEAVER_750/0643d547dfad4ce497bd7da1264fce77/4f03a5b08951537ce10000000a421937.html)

Snímky obrazovky: 13 originálnych dodaných tréningových záberov Miroslava Reitera, zachované bez úprav.

## IW23 - Display PM Notification (zobrazenie hlásenia údržby) 🛠️

Hlásenie údržby (Maintenance Notification) eviduje poruchu, servisnú požiadavku, zistenie alebo podnet na údržbu technického objektu. Zachytáva napríklad opis problému, miesto, zariadenie, prioritu a následné spracovanie. Nie je to automaticky vykonávacia zákazka; môže byť podkladom k jej založeniu.

![IW23 - menu Notification, Display](images/technical_objects/05_iw23_menu.png)

**Cesta:** Logistics > Plant Maintenance > Maintenance Processing > Notification > IW23 - Display.

| Položka | Význam |
|---|---|
| IW21 - Create (General) | Všeobecné založenie hlásenia údržby. |
| Create (Special) | Špecializované funkcie založenia. |
| IW22 - Change | Zmena existujúceho hlásenia. |
| IW23 - Display | Zobrazenie jedného existujúceho hlásenia. |

![IW23 - Display PM Notification: Initial Screen](images/technical_objects/07_iw23_initial.png)

Na vstupnej obrazovke **Notification** označuje číslo hlásenia. Tlačidlo **Notification** umožňuje pokračovať k zobrazeniu vybraného záznamu. Menu, Back, Exit, Cancel a System sú štandardné navigačné funkcie. V dodanej snímke pole nie je vyplnené; žiadne hlásenie ani stav poruchy neboli preukázané.

### Zoznam hlásení - Display Notifications: Selection of Notifications

![Výberový report Display Notifications - filtre a stavy](images/technical_objects/06_notification_list_selection.png)

Táto snímka zobrazuje **samostatnú výberovú obrazovku zoznamu hlásení**, nie individuálny vstup IW23. Presný T-Code zoznamu nie je v zábere viditeľný; preto ho nepriraďujeme bez ďalšieho dôkazu.

| Notification status | Význam |
|---|---|
| Outstanding | Otvorené/čakajúce hlásenia. Zaškrtnuté. |
| Postponed | Odložené hlásenia. Nezaškrtnuté. |
| In process | Rozpracované hlásenia. Zaškrtnuté. |
| Completed | Dokončené hlásenia. Nezaškrtnuté. |
| Sel.profil | Profil výberu, ktorým možno uplatniť definované kritériá. Na snímke prázdny. |
| Addr. | Súvisiace výberové funkcie adresy podľa konfigurácie; presný rozsah overte nápovedou klienta. |

| Notification selection | Význam |
|---|---|
| Notification / Notification type | Identifikátor konkrétneho hlásenia a druh hlásenia. |
| Functional location / Equipment | Funkčné miesto a konkrétne zariadenie. |
| Material / Serial number | Materiál a sériové číslo, ak sú zaznamenané. |
| Addit. device data | Doplňujúce údaje zariadenia ako výberové kritérium. |
| Order | Číslo súvisiacej zákazky. |
| Notification date | Dátum hlásenia, v ukážke interval 01.10.2026 až 30.12.2026. |
| Partners | Partnerská funkcia a identifikátor; prázdne. |
| Cls. | Skrátená funkcia výberu súvisiaca s klasifikáciou; konkrétne možnosti overte v rozhraní. |

| General Data/Administrative Data | Význam |
|---|---|
| Description | Textový opis hlásenia. |
| Created by / Created on | Používateľ, ktorý hlásenie vytvoril, a dátum vytvorenia. |
| Notification Time | Čas hlásenia; na zábere oba konce 00:00:00, bez potvrdenej interpretácie konkrétneho klienta ako filtrovania celého dňa. |
| Reference date | Referenčný dátum. |
| Coding / Coding Code | Skupina kódovania a konkrétny kód podľa katalógu. |
| Priority | Priorita spracovania. |
| Reported by | Oznamovateľ. |
| Changed by / Changed on | Používateľ a dátum zmeny hlásenia. |
| Status included / Status excluded | Ďalšie zahrnuté alebo vylúčené stavy. |
| Main work center / Plant for WorkCenter | Hlavné pracovisko a jeho závod. |
| Planning plant | Závod plánovania údržby. |

Polia s **to** umožňujú interval; žlté šípky otvárajú viacnásobný výber. **Execute** spustí report, **Save as Variant... / Get Variant...** uložia/načítajú kritériá, **Program Documentation** otvorí dokumentáciu reportu. Červená ikona X pri výberovom profile slúži na zrušenie súvisiaceho výberu podľa možností klienta; nevykonávajte neoverené funkcie.

Viditeľné filtre znamenajú zámer vyhľadať otvorené a rozpracované hlásenia z uvedeného obdobia. Nie je zobrazený výsledkový zoznam, takže nemožno povedať, koľko hlásení existuje ani či niektoré bolo dokončené. V autorizovanom systéme najprv obmedzte report na vhodný technický objekt a interval, potom vyberte jedno hlásenie a otvorte ho v IW23.

## IW33 - Display Maintenance Order (zobrazenie zákazky údržby) 🧰

Zákazka údržby (Maintenance Order) slúži na naplánovanie, vykonanie, evidenciu a nákladové vyhodnotenie údržby. Môže obsahovať operácie, pracoviská, náhradné diely, termíny, náklady a prepojenie s hlásením. Na rozdiel od hlásenia ide o doklad plánovania a vykonania práce; IW33 zobrazuje existujúcu zákazku.

![IW33 - menu Maintenance Processing, Order](images/technical_objects/08_iw33_menu.png)

**Cesta:** Logistics > Plant Maintenance > Maintenance Processing > Order > IW33 - Display.

| Položka | Význam |
|---|---|
| IW31 - Create (General) | Všeobecné založenie zákazky údržby. |
| Create (Special) | Špecializované možnosti založenia. |
| IW32 - Change | Zmena zákazky údržby. |
| IW33 - Display | Zobrazenie existujúcej zákazky údržby. |
| IW3D - Print | Tlač zákazky údržby. |

![IW33 - Display Order: Initial Screen](images/technical_objects/09_iw33_initial.png)

| Prvok | Význam |
|---|---|
| Order | Identifikátor zákazky údržby, nie číslo hlásenia ani zariadenia. |
| Header data | Hlavičkové údaje, napríklad opis, status, technický objekt a termíny. |
| Operations | Pracovné kroky a plánovanie zdrojov. |
| Components | Požadované materiály a náhradné diely. |
| Costs | Nákladové informácie podľa oprávnenia a spracovania zákazky. |

Pole Order je prázdne. Ikona vedľa poľa umožňuje vstupnú nápovedu; Menu, Back, Exit, Cancel a System slúžia na navigáciu.

![IW33 - Order Number (1), Orders using order type/controlling area](images/technical_objects/10_iw33_order_search.png)

| Výberové pole | Význam |
|---|---|
| Category | Zvolená kategória Orders using order type/controlling area. |
| Order Type | Druh zákazky, podľa konfigurácie riadi jej proces a nastavenia. |
| Controlling Area | Kontrolingový okruh, kontext nákladového účtovníctva. |
| Order | Konkrétne číslo zákazky. |
| Description | Textový opis zákazky. |
| Maximum No. of Hits | Limit počtu zobrazených výsledkov; na snímke 500. |
| Start Search | Spustí vyhľadávanie; samo osebe zákazku nezakladá ani neuvoľňuje. |

Vstupná nápoveda pri Order Type a žlté šípky umožňujú výber hodnôt či rozsahov. Žiadny konkrétny typ, okruh, zákazka ani opis nie sú zadané. Záber nepreukazuje výsledok, náklady ani dokončenie práce.

**Praktický postup:** ak je v existujúcom hlásení IW23 priradená zákazka, zistite jej číslo a vyhľadajte ju cez IW33. V Header data skontrolujte technický objekt a status; v Operations plánované kroky a pracovisko; v Components požadované diely; v Costs náklady, ak je zobrazenie povolené. Zmeny, potvrdenia alebo účtovanie v zobrazovacom cvičení nevykonávajte.

### Cvičenia k IW23 a IW33

1. Vysvetlite rozdiel hlásenia údržby a zákazky údržby.
2. Ktorá transakcia zobrazuje hlásenie a ktorá zákazku? Ktorá zákazku mení?
3. Ktoré stavy a dátumový interval sú na dodanej výberovej obrazovke zvolené?
4. Prečo nemožno výberový report automaticky označiť ako IW23?
5. Ktoré dva prehľady IW33 pomáhajú skontrolovať pracovné kroky a náhradné diely?
6. Čo znamená hodnota 500? Potvrdzuje počet zákaziek?
7. Ako PM využíva MM a CO pri oprave zariadenia?
8. Je z dodaných snímok možné zistiť skutočné náklady alebo dokončenie práce?

<details>

<summary>✅ Zobraziť správne odpovede / Show answers</summary>

1. Hlásenie eviduje podnet/problém, zákazka plánuje a riadi realizačnú údržbu a náklady.
2. IW23, IW33, IW32.
3. Outstanding a In process; Notification date od 01.10.2026 do 30.12.2026.
4. Výberový report obsahuje filtre a nevidíme jeho T-Code; individuálny IW23 má pole čísla konkrétneho hlásenia.
5. Operations a Components.
6. Horný limit výsledkov vyhľadávania, nie počet existujúcich zákaziek.
7. MM zabezpečuje materiály a náhradné diely; CO pomáha vyhodnotiť náklady zákazky.
8. Nie. Zobrazené sú iba menu, vstupné a výberové obrazovky bez konkrétnych výsledných dokladov.

</details>

### Oficiálne zdroje SAP k IW23 a IW33

1. [SAP ERP - Display Maintenance Notification (IW23)](https://help.sap.com/docs/SAP_ERP/89724bcd4ce94b8c886f27bee89f9953/e1d6b65334e6b54ce10000000a174cb4.html)
2. [SAP Help - Maintenance Notification](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/77c07c8d30664260a0b3ff864e6b5e78/78c09d53839cca11e10000000a44176d.html)
3. [SAP Help - Maintenance Order (IW31, IW32, IW33)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9a02a02d849d4b38a7320d94a71d2a22/b1b69953d1ddb27ae10000000a423f68.html)
4. [SAP Learning - Creating Orders](https://learning.sap.com/courses/exploring-business-processes-in-sap-s-4hana-asset-management/creating-orders_ed9d6206-5dcd-440a-a0d5-9252217d16d9)
5. [SAP Learning - Modeling Maintenance Processing](https://learning.sap.com/courses/exploring-business-processes-in-sap-s-4hana-asset-management/modelling-maintenance-processing_b8e0e043-315c-42e3-bc4f-7f0dfaa12325)
6. [SAP Learning - Managing Maintenance Orders](https://learning.sap.com/courses/discovering-business-processes-in-sap-intelligent-asset-management/managing-maintenance-orders)
7. [SAP Learning - Exploring Reactive Maintenance](https://learning.sap.com/courses/applying-business-processes-in-enterprise-asset-management-with-intelligent-asset-management/reporting-malfunctions-and-initiating-the-reactive-maintenance-process_e0e745e5-9b73-4e3f-83e4-609b2d9d3db0)

## IP03 - Display Maintenance Plan (zobrazenie plánu preventívnej údržby) 📅

Plán údržby (Maintenance Plan) určuje, aké pravidelné zásahy sa majú plánovať pre technické objekty a podľa akého cyklu alebo merania. IP03 zobrazuje existujúci plán; plánovací plán nie je jednou konkrétnou realizačnou zákazkou IW33 ani hlásením IW23.

![IP03 - menu Preventive Maintenance, Maintenance Plans](images/technical_objects/11_ip03_menu.png)

**Cesta:** Logistics > Plant Maintenance > Preventive Maintenance > Maintenance Planning > Maintenance Plans > IP03 - Display.

| Položka | Význam |
|---|---|
| Create | Priečinok možností založenia plánu. |
| IP02 - Change | Zmena existujúceho plánu. |
| IP03 - Display | Zobrazenie existujúceho plánu. |
| List Editing | Zoznamové spracovanie plánov. |
| Maintenance Items | Položky údržby priradené k plánom. |
| IP31 - Maintenance Plan Costing | Kalkulácia nákladov plánu. |
| IP25 - Set Deletion Flag | Nastavenie príznaku na vymazanie podľa pravidiel, nie okamžité fyzické odstránenie objektu. |

![IP03 - Display Maintenance Plan: Initial](images/technical_objects/12_ip03_initial.png)

Pole **MaintenancePlan** je identifikátor existujúceho plánu; na snímke prázdne. Menu, Back, Exit, Cancel a System sú základná navigácia. Po výbere platného plánu je možné zobraziť jeho cykly, plánovacie parametre, položky a plánované výzvy k údržbe podľa dostupnosti. Jednotlivé termíny a vykonané práce tu nie sú zobrazené.

### Display Maintenance Plan: Selection Criteria

![Výberový report Display Maintenance Plan: Selection Criteria](images/technical_objects/13_maintenance_plan_selection.png)

Táto samostatná výberová obrazovka slúži na prehľad plánov podľa kritérií. Presný T-Code zoznamu na snímke nie je uvedený; nerozširujeme preto identifikáciu IP03 na tento report bez dôkazu.

| Maint. plan selection | Význam |
|---|---|
| Maintenance Plan | Číslo plánu alebo interval čísel. |
| MaintPlanText | Opis plánu. |
| Maintenance strategy | Stratégia údržby, napríklad spoločné pravidlá intervalov balíkov údržby. |
| Maint. plan cat. | Kategória plánu, ktorá ovplyvňuje druh vyvolaných objektov, napríklad zákazku. |
| MaintPlan sort field | Pole triedenia/zoskupenia podľa podnikovej konvencie. |
| Measuring point | Merací bod, napríklad podklad pre výkonovo orientovanú údržbu. |
| AuthorizGroup | Skupina oprávnení evidovaná pri pláne, nie nastavenie vlastných oprávnení pri vyhľadávaní. |
| Status included / Status excluded | Zahrnuté a vylúčené stavy plánu. |
| Maintenance item assignments | Výber s položkami alebo bez nich: with or without (zvolené), with, without. |

| Scheduling parameters | Význam |
|---|---|
| Scheduling | Stav plánovania: initial or started (zvolené), initial alebo started. |
| Scheduling indicator | Typ pravidla časového alebo iného podporovaného plánovania podľa stratégie/konfigurácie. |
| Cycle ModificFactor | Faktor úpravy cyklu. Hodnota >1 cyklus predlžuje, <1 skracuje. |
| Call horizon | Pravidlo, kedy sa má pred plánovaným termínom vytvoriť výzva na údržbu, napríklad zákazka. |
| Scheduling period | Obdobie dopredu, na ktoré sa pri plánovaní generujú výzvy/termíny. |
| Shift Factor Late Compl. | Percentuálny faktor posunu nasledujúceho termínu pri oneskorenom dokončení mimo tolerancie. |
| Shift Factor Early Compl. | Percentuálny faktor posunu pri predčasnom dokončení mimo tolerancie. |

| Admin. data / Others | Význam |
|---|---|
| Created by / Created on | Kto a kedy plán vytvoril. |
| Changed by / Changed on | Kto a kedy ho naposledy zmenil. |
| Layout | Varianta zobrazenia výsledného zoznamu. |

Polia s **to** definujú hranice rozsahu, žltá šípka otvára viacnásobný výber. **Execute** spustí zobrazenie, **Save as Variant...** ukladá výberové kritériá, **Program Documentation** poskytuje nápovedu. Na snímke nie sú zadané konkrétne čísla, cykly, faktory ani výsledky.

**Ilustrácia:** pri cykle 30 dní a faktore 1,5 je zjednodušený nový interval 45 dní. Pri Call horizon 50 % by sa v jednoduchom časovom pláne výzva vytvorila približne po polovici intervalu pred ďalším plánovaným termínom; presný dátum závisí od kalendára, typu cyklu a parametrov. Toto sú ukážkové hodnoty, nie hodnoty zo záberu.

V autorizovanom systéme vyberte existujúci plán, skontrolujte technický objekt, cyklus, položky, termíny a prípadnú súvisiacu zákazku. Pri prehliadaní nespúšťajte plánovanie, zmenu stratégie ani vytváranie výzvy.

### Cvičenia k IP03

1. Kedy použijete IP03 a kedy IW33?
2. Ktorá transakcia mení plán údržby?
3. Ako zmení cyklus 30 dní faktor 1,5?
4. Rozlíšte Call horizon, Scheduling period a Shift Factor.
5. Prečo výsledkový filter Maintenance item assignments nie je úpravou priradenia položiek?
6. Dokazuje záber, že konkrétny plán bol spustený?

<details>

<summary>✅ Zobraziť správne odpovede / Show answers</summary>

1. IP03 zobrazuje opakovaný plán údržby; IW33 konkrétnu zákazku.
2. IP02.
3. Na 45 dní bez ďalších kalendárnych vplyvov.
4. Call horizon určuje predstih výzvy; Scheduling period dĺžku plánovania dopredu; Shift Factor mieru posunu budúceho termínu pri odchýlke mimo tolerancie.
5. Je to výberové kritérium zoznamu, nie zmena kmeňa plánu.
6. Nie, vybraný je všeobecný filter initial or started, ale konkrétny plán a jeho výsledky chýbajú.

</details>

### Oficiálne zdroje SAP k IP03

1. [SAP ERP - Display Maintenance Plan (IP03)](https://help.sap.com/docs/SAP_ERP/a42179879e964bed83862a727d6191bb/8224034e7152430d8a9179e5551bb54b-134.html)
2. [SAP S/4HANA - Display Maintenance Plan](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e72f747389b340229f7fa343975bfa57/edad675712808467e10000000a4450e5.html)
3. [SAP Help - Maintenance Strategy](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f7d969cde600466b96094e772632c3f3/8a99c2537d3ab74ce10000000a174cb4.html)
4. [SAP Help - Cycle Modification Factor](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f7d969cde600466b96094e772632c3f3/1fa8ce5314894208e10000000a174cb4.html)
5. [SAP Help - Shift Factor](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f7d969cde600466b96094e772632c3f3/18a8ce5314894208e10000000a174cb4.html)
6. [SAP Best Practices - Create Maintenance Plan, scheduling parameters](https://help.sap.com/docs/s4hana-cloud-best-practices/proactive-maintenance-4hi-de/create-maintenance-plan-8cf796ef4c7e46e38128e52beef074e6)
