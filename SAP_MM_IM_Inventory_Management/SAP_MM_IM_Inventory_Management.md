# 📦 SAP MM-IM - Inventory Management

[← SAP Moduly Lab](../README.md) | [SAP MM](../SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) | [SAP WM](../SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management.md)

## 🧭 Čo je SAP Inventory Management

Inventory Management (MM-IM) je funkčná oblasť modulu SAP Materials Management. Eviduje zásoby podľa množstva a podľa potreby hodnoty, dokumentuje pohyby materiálu a podporuje fyzickú inventúru. Nákupná objednávka sama osebe ešte nie je fyzickou zásobou. Zásoba sa zmení až príslušným pohybom materiálu, ktorý SAP zaznamená v materiálovom doklade.

MM-IM poskytuje prehľad zásob podľa závodu a skladového miesta, druhu zásoby, prípadne šarže alebo osobitnej zásoby. Pomáha odpovedať na otázky, koľko kusov máme práve dostupných, prečo sa zmenili zásoby, či prijaté množstvo zodpovedá objednávke a komu bol materiál vydaný.

> [!IMPORTANT]
> MM-IM nie je druhý samostatný ERP modul mimo SAP MM. Ide o jeho špecializovanú oblasť. SAP WM/EWM riadi fyzické skladové operácie a skladové pozície; MM-IM zachytáva evidenciu zásob a pohybov na príslušnej organizačnej úrovni. Dostupnosť transakcií a následné účtovné zápisy závisia od vydania systému, konfigurácie a oprávnení.

## 🏢 Organizačné jednotky a kmeňové dáta

| Pojem | Význam | Príklad |
|---|---|---|
| 🏢 Company Code | Účtovná jednotka | 1000 |
| 🏭 Plant | Závod, kde sa materiál používa alebo skladuje | 1100 |
| 📦 Storage Location | Skladové miesto v závode | 0001 Suroviny |
| 🗃️ Warehouse Number | Organizačná jednotka pre WM/EWM | W01 |
| 🧾 Material | Identifikátor položky v kmeňových dátach | MAT-100 |
| 📏 Base Unit of Measure | Základná merná jednotka | KS |
| 🏷️ Batch | Šarža identifikujúca skupinu materiálu | B-TEST-01 |
| 🔢 Serial Number | Sériové číslo konkrétneho kusa | TEST-0001 |
| 💰 Valuation Area | Oblasť oceňovania zásob | Podľa konfigurácie |
| 🛡️ Stock Type | Druh zásoby | Voľne použiteľná / kvalita / blokovaná |

Kmeňové dáta ovplyvňujú dostupnosť materiálu, merné jednotky, ocenenie, riadenie šarží, väzby na výrobu a ďalšie procesy. Závod a skladové miesto musia zodpovedať skutočnému pohybu; výber nesprávnej jednotky môže vytvoriť vážnu nezrovnalosť v evidencii aj v účtovníctve.

### Druhy zásob a dostupnosť

| Druh | Typické použitie | Pozor na |
|---|---|---|
| ✅ Unrestricted-use stock | Zásoba bez obmedzenia použitia | Rezervácie a disponibilita sa posudzujú osobitne |
| 🔬 Quality inspection stock | Materiál čaká na kontrolu kvality | Rozhodnutie o použití a pravidlá QM |
| ⛔ Blocked stock | Materiál s obmedzeným použitím | Nie je automaticky dostupný pre výrobu |
| 🚚 Stock in transit | Materiál medzi organizačnými jednotkami | Stav odoslania a príjmu, typ presunu |
| 🤝 Special stock | Zásoba s osobitným vlastníctvom alebo účelom | Napríklad konsignácia či zákazková zásoba |

Fyzické umiestnenie položky a informácia o jej použiteľnosti sú rozdielne. Aj presun bez opustenia skladu môže zmeniť kategóriu zásoby. Pri riadení zásob konzultant skúma dôvod pohybu, referenčný doklad a dôsledok pre MRP, výrobu a účtovníctvo.

## 🔄 Proces od nákupu po spotrebu a inventúru

```mermaid
flowchart TD
    A["Nákupná objednávka"] --> B["Príjem materiálu"]
    B --> C["Materiálový doklad"]
    C --> D{"Druh zásoby"}
    D --> E["Voľne použiteľná"]
    D --> F["Kontrola kvality"]
    D --> G["Blokovaná"]
    F --> E
    E --> H["Výdaj / presun"]
    G --> I["Kontrola a rozhodnutie"]
    H --> J["Prehľad a fyzická inventúra"]
    C --> K["Účtovný doklad, ak je pohyb relevantný pre hodnotu"]
```

Pri prijatí tovaru podľa objednávky skladník porovná referenciu, materiál, množstvo, jednotku a cieľové skladové miesto. SAP vytvorí materiálový doklad a pri hodnotovo relevantnom pohybe aj účtovný doklad. Pri výdaji do výroby sa kontroluje referencia na výrobnú zákazku a potrebné množstvo. Oprava omylu sa realizuje štandardným postupom storna, nie prepisovaním pôvodnej histórie.

### Pohyby materiálu v klasickom ERP

| Kód pohybu | Typický význam | Príklad |
|---|---|---|
| `101` | Príjem podľa nákupnej alebo výrobnej objednávky | Príjem 100 KS |
| `102` | Storno príjmu 101 | Oprava chybného prijatia |
| `201` | Výdaj na nákladové stredisko | Spotrebný materiál pre oddelenie |
| `261` | Výdaj na výrobnú zákazku | Komponenty použité vo výrobe |
| `262` | Storno výdaja 261 | Návrat nesprávne vydaného materiálu |
| `311` | Jednokrokový presun medzi skladovými miestami v závode | Zo skladu 0001 do 0002 |
| `321` | Presun z kontroly kvality do voľne použiteľnej zásoby | Po schválení príslušného procesu |
| `601` | Výdaj k odchádzajúcej dodávke | Expedícia zákazníkovi |

Tabuľka ilustruje typické štandardné použitie. Pri konkrétnej konfigurácii sa môžu líšiť povinné polia, druh zásoby, účet, referenčný doklad a autorizácia. Šaržovo a sériovo riadené materiály vyžadujú ďalšie kontroly. Pri práci v QM a WM/EWM nepoužívajte alternatívnu transakciu na obídenie procesného kroku.

## ⌨️ SAP transakcie

### Najdôležitejšie SAP transakcie MM-IM

| Transakcia | Anglický názov | Účel | Typ operácie |
|---|---|---|---|
| `MIGO` | Goods Movement | Spracovanie príjmov, výdajov, presunov a storna | Zápis alebo zobrazenie |
| `MMBE` | Stock Overview | Prehľad zásoby materiálu podľa organizačných úrovní | Zobrazenie |
| `MB51` | Material Document List | Vyhľadanie a kontrola materiálových dokladov | Zobrazenie |

### Fyzická inventúra a ďalšie prehľady

| Transakcia | Účel | Praktická poznámka |
|---|---|---|
| `MI01` | Vytvorenie dokladu fyzickej inventúry | Iba do testovacieho prostredia |
| `MI03` | Zobrazenie dokladu fyzickej inventúry | Overenie stavu dokladu |
| `MI04` | Zadanie skutočne spočítaného množstva | Kontrola jednotky, šarže a dátumu |
| `MI07` | Spracovanie rozdielov fyzickej inventúry | Po odsúhlasení a v oprávnenom prostredí |
| `MB52` | Zobrazenie skladových zásob | Prehľad vybraných materiálov a skladových miest |
| `ME23N` | Zobrazenie nákupnej objednávky | Kontrola referencie a histórie príjmov |
| `MM03` | Zobrazenie kmeňových dát materiálu | Kontrola jednotky a kategórie |

Transakčný kód zadajte do príkazového poľa SAP GUI. Ak sa po spustení zobrazuje hlásenie o chýbajúcom oprávnení, obráťte sa na správcu a nepoužívajte náhradný účet ani nepovoľujte širšie oprávnenie svojpomocne. V SAP S/4HANA sa pre rovnaké podnikové činnosti môžu používať aj aplikácie SAP Fiori, napríklad Post Goods Movement a Manage Physical Inventory Count. Vyhľadajte konkrétnu aplikáciu v SAP Fiori Apps Reference Library podľa edície a verzie.

## 📋 Porovnanie Inventory Management, WM a EWM

| Oblasť | MM-IM | SAP WM | SAP EWM |
|---|---|---|---|
| Evidencia množstva a hodnoty | Áno, podľa konfigurácie | Nadväzuje na MM-IM | Nadväzuje na ERP integráciu |
| Skladová pozícia | Nie je hlavnou úrovňou riadenia | Áno | Áno |
| Skladové úlohy | Nie hlavný účel | Skladové pohyby cez klasické WM objekty | Warehouse tasks a orders |
| Príjem/výdaj materiálu | Materiálový doklad | Koordinácia fyzického procesu | Pokročilé skladové procesy |
| Fyzická inventúra | Evidencia a rozdiely | Skladová inventúra | Rozšírené fyzické a procesné kontroly |

SAP ECC využíva klasické MM-IM a často LE-WM. Pri SAP S/4HANA treba zohľadniť rozsah Stock Room Management alebo EWM, verziu a konkrétne integračné nastavenie. Neexistuje univerzálny prevod všetkých ECC transakcií na jednu modernú aplikáciu.

## 👩‍💼 Čo robí SAP MM-IM konzultant

1. Analyzuje príjem, presuny, výdaje, vratky a inventúry v reálnom procese.
2. Identifikuje kmeňové dáta, organizačné úrovne a pravidlá ocenenia.
3. Navrhuje procesné varianty vrátane kontroly kvality a skladového riadenia.
4. Spolupracuje s FI pri účtovných väzbách a s PP pri spotrebe komponentov.
5. Navrhuje testovacie scenáre vrátane chýb, storna a inventúrnych rozdielov.
6. Dokumentuje výsledky, používateľské návody a školenia.
7. Pri incidentoch overuje referenčné doklady a históriu materiálu; nevykonáva neautorizované opravy.

## 🧩 Praktické cvičenia s testovacími dátami

Všetky vstupy sú testovacie a určené na výpočty bez systému alebo na schválené laboratórne prostredie. Pracujte najprv iba so zobrazením. Pri reálnom zápise použite výlučne testovací klient, pridelené uzamknuté obdobie a schválené dáta.

### Cvičenie 1 - Kontrola príjmu z nákupu

Objednávka má 120 KS MAT-100 za 5 EUR/KS; fyzicky prišlo 100 KS. Počiatočná zásoba je 25 KS. Zadajte, aké množstvo treba prijať, aký bude stav zásoby a koľko kusov ostáva dodať.

**Riešenie:** Prijatie 100 KS pohybom podľa objednávky (typicky 101), nový stav 125 KS, otvorené množstvo 20 KS. Modelová hodnota príjmu je 500 EUR bez daní a odchýlok ocenenia. V SAP preskúmajte históriu objednávky v ME23N a zásobu v MMBE. Neprijmite automaticky celé objednané množstvo.

### Cvičenie 2 - Výdaj do výroby a storno

Zásoba je 125 KS. Výrobná zákazka má potrebu 30 KS. Omylom bol evidovaný výdaj 35 KS. Aká je správna konečná zásoba?

**Riešenie:** Pri chybnom výdaji je stav 90 KS. Po autorizovanom storne chybného množstva a správnej evidencii výdaja 30 KS je stav 95 KS. Zvolené opravné doklady musia zachovať auditovateľnú históriu. V MB51 sa kontroluje pôvodný doklad a väzba na storno.

### Cvičenie 3 - Presun medzi skladovými miestami

MAT-200, závod 1100, sklad 0001 má 250 KS a sklad 0002 má 40 KS. Presuňte 70 KS z 0001 do 0002.

**Riešenie:** 0001 = 180 KS, 0002 = 110 KS, celková zásoba závodu 290 KS zostáva. Typicky ide o pohyb 311 pre jednokrokový presun v tom istom závode. Pri aktivovanom WM/EWM skontrolujte aj príslušnú skladovú úlohu.

### Cvičenie 4 - Zásoba v kvalite

Materiál MAT-300 má 70 KS voľne použiteľných, 40 KS v kvalite a 20 KS blokovaných. Výroba žiada 90 KS.

**Riešenie:** Súčet evidovaných zásob je 130 KS, no voľne použiteľná zásoba 70 KS. Chýba 20 KS pred zohľadnením iných rezervácií. Po rozhodnutí kontroly možno napríklad uvoľniť 25 KS z kvality; vznikne 95 KS voľne použiteľných. Zásobu nepresúvajte iba pre splnenie požiadavky bez kontroly QM.

### Cvičenie 5 - Fyzická inventúra

Účtovne evidovaná zásoba MAT-400 je 200 KS pri modelovej jednotkovej hodnote 18 EUR. Skutočne spočítané množstvo je 197 KS. Výsledok musí najprv schváliť zodpovedná osoba.

**Riešenie:** Rozdiel = -3 KS a modelová hodnota -54 EUR. Pred zaúčtovaním preveriť pohyby počas inventúry, otvorené doklady, jednotku, šaržu, prípadný prepočet a schválenie. Cvične použite MI01, MI04 a MI07 iba v schválenom testovacom prostredí. Skutočné účtovanie závisí od ocenenia a nastavenia účtov.

### Cvičenie 6 - Analýza nezrovnalosti z exportu

| Čas | Pohyb | Množstvo (KS) | Stav (KS) |
|---|---|---:|---:|
| Začiatok | Otvárací stav | 150 | 150 |
| 08:00 | Príjem | +80 | 230 |
| 10:00 | Výdaj | -25 | 205 |
| 11:15 | Storno výdaja | +5 | 210 |
| 14:00 | Výdaj | -30 | 180 |

Skladový report uvádza 175 KS. Identifikujte rozdiel a navrhnite kontrolu.

**Riešenie:** Očakávaný stav je 180 KS; report sa líši o 5 KS. Overte rovnaký materiál, jednotku, závod, skladové miesto, druh zásoby, šaržu a rozhodný dátum. V MB51 vyhľadajte materiálové doklady; skontrolujte prípadné ďalšie pohyby a storno. Nevytvárajte vyrovnávací pohyb bez zistenia príčiny.

## ✅ Kontrolný zoznam

- [ ] Správny klient, závod a skladové miesto
- [ ] Materiál, jednotka a prípadná šarža
- [ ] Druh zásoby a referenčný doklad
- [ ] Množstvo zodpovedá skutočnosti a schválenému pohybu
- [ ] Vplyv na zásobu, plánovanie a účtovný doklad
- [ ] Pri rozdiele je identifikovaná príčina, nie iba následok
- [ ] Doklady a schválenia zachovávajú auditovateľnosť

## 🖼️ Autentické obrazovky SAP GUI a SAP Fiori - Inventory Management

Nasledujúce príklady sú skutočné snímky používateľského rozhrania z verejných lekcií SAP Learning. Snímky sú vložené z oficiálneho zdroja bez akejkoľvek úpravy na výlučne vzdelávacie účely. Rozhranie sa môže líšiť podľa vydania, konfigurácie a oprávnení.

### MIGO - Goods Receipt Purchase Order (klasické SAP GUI)

![MIGO - Goods Receipt Purchase Order (klasické SAP GUI) - autentická snímka zo SAP Learning](https://learning.sap.com/service/media/topic/f0bbc2af-61de-49ca-b1cf-96e531caba64/S4510_26_en-US_media/S4510_26_en-US_images/S4510_U1_L02_005.png)

Na snímke vidíte prijatie tovaru podľa nákupnej objednávky, hlavičku dokladu, dodávateľa a položky s množstvami. Ide o autentické klasické GUI transakcie MIGO z výukového kurzu pre SAP S/4HANA; snímku neoznačujeme ako konkrétne vydanie ECC.

[Oficiálny zdroj SAP Learning - Moving Goods with the Post Goods Movement App](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/moving-goods-with-the-post-goods-movement-app), časť **SAP GUI Transaction for Goods Movements (MIGO)**.

### Transfer Stock - In-Plant (SAP Fiori)

![Transfer Stock - In-Plant (SAP Fiori) - autentická snímka zo SAP Learning](https://learning.sap.com/service/media/topic/ac037eff-e7a7-4b3d-bc21-a933f148ecab/S4510_26_en-US_media/S4510_26_en-US_images/S4510_U3_L01_005.png)

Obrazovka moderného SAP S/4HANA ukazuje zásoby na skladových miestach a dialóg presunu s údajmi o množstve, dátume a druhu zásoby. Porovnajte s klasickým spracovaním pohybu materiálu v MIGO.

[Oficiálny zdroj SAP Learning - Performing Transfer Postings](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/performing-transfer-postings), časť **SAP Fiori App Transfer Stock - In-Plant**.

© 2026 SAP SE or an SAP affiliate company. All rights reserved. Snímky sú z oficiálnych vzdelávacích materiálov SAP Learning, komentár je nezávislý a nevyjadruje partnerstvo ani schválenie zo strany SAP. SAP, SAP ERP, SAP S/4HANA, SAP HANA, SAP Business Suite, SAP Fiori a SAP GUI sú označenia SAP SE alebo jeho pridružených spoločností.

[Podmienky použitia snímok a autorských materiálov SAP](https://www.sap.com/about/legal/copyright.html)

## 📚 Oficiálne zdroje

1. [SAP Learning - Defining Inventory Management and Physical Inventory](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/defining-inventory-management-and-physical-inventory-1)
2. [SAP Learning - Managing Goods Movements](https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/managing-goods-movements_d7cf8543-eb45-490b-810a-237bbd17485f)
3. [SAP Learning - Moving Goods with the Post Goods Movement App](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/moving-goods-with-the-post-goods-movement-app)
4. [SAP Learning - Setting Up Movement Types](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/setting-up-movement-types-1)
5. [SAP ERP Help - Reporting in Inventory Management](https://help.sap.com/docs/SAP_ERP/486a00b003484f8e982245cb8d61a3bd/5863bd534f22b44ce10000000a174cb4.html)
6. [SAP ERP Help - Physical Inventory](https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/4407b753128eb44ce10000000a174cb4.html)
7. [SAP S/4HANA Help - Stock Overview MMBE](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9905622a5c1f49ba84e9076fc83a9c2c/b8fbc492055a4801b92456ff68a6d971.html)
8. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

## 📖 Odporúčaná literatúra

1. [SAP Transaction Codes](https://www.sap-press.com/sap-transaction-codes_4070/)
2. [Using SAP ERP](https://www.sap-press.com/using-sap-erp_4155/)
3. [Using SAP S/4HANA](https://www.sap-press.com/using-sap-s4hana_5065/)

[Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)
