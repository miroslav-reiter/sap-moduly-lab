# 📦 SAP WM - Warehouse Management

**SAP WM (Warehouse Management)** je klasická skladová funkčná oblasť SAP ERP (ECC), súčasť Logistics Execution (LE-WM). Jej účelom je spravovať fyzické uloženie materiálu, presuny, príjem, výdaj a inventúru na úrovni skladových pozícií. V SAP S/4HANA treba odlíšiť **Stock Room Management** a **Extended Warehouse Management (EWM)** od pôvodného LE-WM.

📚 [SAP Learning - Rozlíšenie skladových riešení SAP](https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/differentiating-the-sap-solutions-for-warehouse-management)

## 📌 Na čo sa používa SAP WM

- 📥 Príjem materiálu a jeho uloženie na vhodnú pozíciu
- 📤 Vychystávanie materiálu na dodávku alebo výrobu
- 🔄 Vnútroskladové presuny, dopĺňanie zásob a reorganizácia
- 🔎 Kontrola zásob podľa materiálu, šarže, kategórie zásoby a skladovej pozície
- 📝 Evidencia fyzickej inventúry a odchýlok
- 📊 Kontrola otvorených skladových dokladov a súladu s Inventory Management (IM)

## 🧭 Rozdiely medzi skladovými riešeniami

| Riešenie | Úroveň riadenia | Typický scenár |
|---|---|---|
| 📦 MM-IM | Závod a skladové miesto | Súhrnné množstvo materiálu, materiálové doklady |
| 🏬 ECC LE-WM | Skladová pozícia | Klasický sklad s transfer orders (TO) |
| 🏪 S/4HANA Stock Room Management | Skladová pozícia | Základný sklad s menšou zložitosťou, pokračovanie vhodných procesov LE-WM |
| 🚚 SAP EWM | Skladová pozícia, warehouse tasks/orders | Rozsiahle procesy, pokročilé vychystávanie, automatizácia podľa konfigurácie |
| ☁️ S/4HANA Cloud Public Edition Warehouse Management | Cloudová skladová funkcionalita | Štandardizované cloudové procesy a Fiori aplikácie |

Stock Room Management bol zavedený v S/4HANA 1909. Nie je totožný s celým ECC LE-WM. Funkcie ako historické LE-WM Cross-Docking, Yard Management, Wave Management či decentralizované WM nepatria do jeho rozsahu. EWM má vlastné procesné objekty a nástroje; nesmie sa prezentovať ako premenované LE-WM. V EWM sa používa **warehouse task (WT)** a **warehouse order (WO)**, nie klasický transfer order. Rozsah licencie, variant nasadenia (embedded alebo decentralizovaný), edíciu a konkrétny release treba preveriť.

📚 [SAP Learning - Positioning Warehouse Management](https://learning.sap.com/courses/exploring-business-processes-for-supply-chain-execution-in-sap-s-4hana-cloud-private-edition/positioning-warehouse-management)

## 🏢 Organizačná štruktúra a kmeňové dáta

| Objekt | Význam | Testovací príklad |
|---|---|---|
| 🌐 Client | Mandant | 100 |
| 🏭 Plant | Závod | 1100 |
| 📦 Storage Location | Skladové miesto MM-IM | RM01 |
| 🏬 Warehouse Number | Identifikátor skladového komplexu | 001 |
| 🗂️ Storage Type | Typ skladovej oblasti | 001 regál, 902 príjem (podľa nastavenia) |
| 📍 Storage Section | Členenie skladového typu | A |
| 🏷️ Storage Bin | Konkrétna skladová pozícia | A-01-01 |
| 🧩 Quant | Evidovaná zásoba s rovnakými relevantnými vlastnosťami na pozícii | 40 ks RM-100, šarža T01 |
| 📦 Material Master | Kmeňové dáta materiálu, základná jednotka a skladové parametre | RM-100 |

Priradenie závodu a skladového miesta k warehouse number vytvára väzbu IM-WM. Číselné označenia skladových typov a štruktúra pozícií sú konfigurovateľné. Quant nie je synonymum jednej palety: charakterizuje zásobu na pozícii podľa vlastností, napríklad materiálu, šarže alebo kategórie zásoby.

```mermaid
flowchart TD
    P["🏭 Závod 1100"] --> S["📦 Skladové miesto RM01"]
    S --> W["🏬 Sklad 001"]
    W --> T["🗂️ Typ 001"]
    T --> B["📍 Pozícia A-01-01"]
    B --> Q["🧩 Quant RM-100"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef result fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class P,S,W,T,B normal;
    class Q result;
```

## 🔄 Proces skladovej logistiky

### 📥 Príjem a uloženie

Príjem v IM zaznamenáva pohyb materiálu. Vo WM-riadenom sklade podľa typu pohybu a konfigurácie vzniká skladová požiadavka alebo iný referenčný doklad. Transfer order určuje zdroj, cieľ, materiál a množstvo. Potvrdením skladník eviduje realizovaný presun. Zásoba v dočasnom skladovom type môže predstavovať rozpracovaný proces, nie fyzickú stratu.

```mermaid
flowchart TD
    A["📥 Príjem IM"] --> B["📝 Skladová požiadavka"]
    B --> C["📋 Transfer order"]
    C --> D["📍 Fyzické uloženie"]
    D --> E{"Súhlasí množstvo?"}
    E -->|"Áno"| F["✅ Potvrdenie TO"]
    E -->|"Nie"| G["⚠️ Evidencia rozdielu"]
    G --> H["🔎 Kontrola a schválenie"]
    F --> I["📊 Kontrola zásoby"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef warn fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class A,B,C,D,I normal;
    class F success;
    class E,G,H warn;
```

### 📤 Výdaj a vychystávanie

Výdaj často vychádza z dodávky alebo výrobnej požiadavky. Podľa stratégie odoberania systém vyhľadá skladové pozície. Skladník overí materiál, množstvo, šaržu, jednotku a cieľovú zónu. Potvrdenie TO samo osebe nie je vždy zaúčtovaním výdaja materiálu v IM. Poradie závisí od procesu a integrácie.

### 🔄 Vnútroskladové presuny a inventúra

Presun medzi dvoma binmi v rovnakom sklade nemusí zmeniť celkovú zásobu skladového miesta. Inventúra porovnáva fyzický stav so systémovým. Pred úpravou rozdielu overte otvorené presuny, jednotky, šarže a fyzické počítanie. Vyrovnanie rozdielu má schválený postup, nie manuálne prepisovanie zásoby.

## ⌨️ Tri typické transakcie SAP WM

> [!IMPORTANT]
> Ide o klasické SAP GUI transakcie SAP ERP ECC LE-WM. Dostupnosť a funkčný rozsah Stock Room Management treba overiť pre konkrétny systém. Nejde o EWM transakcie.

| Transakcia | Účel | Kontrolný výstup |
|---|---|---|
| 🔵 `LT01` | Vytvorenie transfer order bez referenčného dokladu, ak proces umožňuje | Číslo TO, zdroj, cieľ, množstvo |
| 🟠 `LT12` | Potvrdenie transfer order po fyzickom presune | Stav potvrdenia, presunuté množstvo a prípadný rozdiel |
| 🟢 `LS24` | Prehľad WM zásoby podľa materiálu a quantov | Pozície, zásoba a relevantné atribúty |

📚 [SAP Help - SAP ERP Transaction Codes for SAP Inventory Manager](https://help.sap.com/docs/SAP_Inventory_Manager/3f02d437a7d94ec88ecb2f1f5b1d687d/efe30c7e0b6f4cc69c8ed2d19c16ea91.html)

### 🖥️ SAP GUI a SAP Fiori

Klasická transakcia nie je priamou náhradou EWM. V EWM sledujte warehouse monitor a funkcie tvorby/potvrdenia warehouse task podľa nasadenia. V Public Edition vyberajte aplikácie podľa role, aktivovaného rozsahu a konkrétneho vydania. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/) umožňuje overiť názov, systémové požiadavky a dostupnosť.

## 🖼️ Autentické ukážky skladového rozhrania SAP

Nasledujúce snímky sú priamo z verejných výukových materiálov SAP Learning pre SAP S/4HANA Cloud Public Edition, warehouse management. Ide o novšie skladové riešenie; **nie sú to obrazovky klasického SAP ECC LE-WM ani transakcií LS24, LT01 či LT12.** Umožňujú porovnať moderné spracovanie skladových operácií s princípmi klasického WM. Obrázky zostávajú na serveri pôvodného zdroja.

### 🔄 Create Posting Change - zmena typu zásoby

![SAP S/4HANA Cloud - Create Posting Change, výber typu a množstva zásoby](https://learning.sap.com/service/media/topic/f4bf0965-3f93-4be0-9dc1-72960efd504c/SCLO10_2611_en-US_media/SCLO10_2611_en-US_images/U4L2_PostingChangeScree.png)

Zdroj a obrazové práva: [SAP Learning - Executing Posting Changes and Goods Issues](https://learning.sap.com/courses/applying-business-processes-in-logistics-management/executing-posting-changes-and-goods-issues_adb46fb3-f60d-4814-bf40-bde576460491). Na obrazovke Create Posting Change sa vyberá existujúca skladová zásoba a cieľový typ zásoby, množstvo a prípadný skladový presun. Zobrazené rozhranie patrí k SAP S/4HANA Cloud Public Edition WM.

### 📦 Physical Stock a Stock Overview - porovnanie skladovej zásoby

![SAP S/4HANA Cloud - Physical Stock na úrovni skladových miest a Stock Overview na úrovni organizačnej štruktúry](https://learning.sap.com/service/media/topic/fc4d33b6-2c55-43b2-9ee0-4a3e978fc6ba/SCLO10_2611_en-US_media/SCLO10_2611_en-US_images/U2L3_Stock.png)

Zdroj a obrazové práva: [SAP Learning - Receiving Goods and Putting Away Stock](https://learning.sap.com/courses/applying-business-processes-in-logistics-management/receiving-goods-and-putting-away-stock_e5d7b13e-1d4c-4193-828f-1b8f291291aa). Dve pôvodné obrazovky v jednom výukovom obrázku ukazujú fyzické množstvá podľa skladových miest a súhrnný pohľad Inventory Management. Zvýraznená hodnota 538 kusov predstavuje porovnanie rovnakého rozsahu skladu, nie zásoby celého závodu.

## 🔗 Integrácia s ďalšími modulmi

| Modul | Význam |
|---|---|
| 📦 MM | Príjem, výdaj, zásoby a materiálové doklady |
| 🛒 SD | Dodávky a vychystávanie pre zákazníka |
| 🏭 PP | Zásobovanie pracovísk a príjem výrobkov |
| ✅ QM | Kontrola kvality a kategórie zásob |
| 💰 FI/CO | Oceňované materiálové pohyby a náklady, nie každý vnútroskladový presun |
| 🚚 EWM/TM | Pokročilé skladové a prepravné procesy podľa integrácie |

## 👨‍💻 Kto je a čo robí SAP WM konzultant

Analyzuje fyzický pohyb tovaru, mapuje skladové pozície, navrhuje stratégie ukladania a vychystávania, preveruje integráciu IM-WM, testuje skladové doklady a rieši odchýlky. Pri migrácii na S/4HANA zdokumentuje používané funkcie LE-WM, posúdi ich pokrytie Stock Room Management alebo EWM, kvalitu dát, integračné závislosti a testy prechodu.

## 🧪 Praktický SAP WM lab

Všetky nižšie uvedené hodnoty sú **testovacie údaje na výučbu**, nie skutočné dáta podniku. Zápisy vykonávajte iba v autorizovanom školskom prostredí; úlohy možno vyriešiť aj v tabuľkovom procesore.

### 📍 Cvičenie 1 - Rozdelenie skladu

| Pozícia | Materiál | Šarža | Zásoba |
|---|---|---|---:|
| A-01-01 | RM-100 | T01 | 40 ks |
| A-01-02 | RM-100 | T02 | 25 ks |
| B-01-01 | RM-200 | T01 | 10 ks |

**Zadanie:** vypočítajte zásobu RM-100 a vysvetlite, prečo nesmiete zlúčiť šarže bez kontroly. V školskom ECC WM zobrazte obdobný materiál pomocou LS24.

**Kontrola výsledku:** RM-100 má 65 ks, ale dve oddelené šarže. Samotný súčet nepreukazuje, že všetky kusy majú rovnaký status alebo sú dostupné na výdaj.

### 🔄 Cvičenie 2 - Modelový presun

Presuňte v testovacom modeli 15 ks RM-100 T01 z A-01-01 na C-01-01. Ak je v školskom systéme povolené, použite LT01 a LT12 podľa miestneho procesu.

**Kontrola výsledku:** zdroj 25 ks, cieľ 15 ks, celková zásoba T01 na uvedených pozíciách 40 ks. Dokumentujte číslo testovacieho TO a potvrdenie, nie iba vytvorenie.

### 📤 Cvičenie 3 - Vychystanie podľa šarží

Požiadavka 50 ks RM-100; testovací model povoľuje odobrať 40 ks T01 a 25 ks T02. Pripravte odber T01 40 ks a T02 10 ks, ak požiadavka dovoľuje viac šarží. Pri požiadavke jednej šarže ani jedna samostatne nestačí.

**Kontrola výsledku:** 50 ks vychystaných a 15 ks zostávajúcich. Výber šarže závisí od požiadavky a pravidiel, nie iba od najbližšej pozície.

### 🧮 Cvičenie 4 - Inventúrny rozdiel

Systém uvádza 25 ks na pozícii A-01-02. Fyzicky sa napočítalo 23 ks. Zaznamenajte odchýlku, overte opakované počítanie, otvorené presuny a jednotku. Záznam rozdielu nie je oprávnenie na jeho okamžité zaúčtovanie.

**Kontrola výsledku:** odchýlka -2 ks (8 % evidovaného množstva), dôvod ešte neznámy. Navrhnite schválený postup vyšetrenia.

### 🧭 Cvičenie 5 - Voľba riešenia pri migrácii

Sklad A používa jednoduché manuálne presuny a pozície. Sklad B používa komplexné automatizované toky, riadenie zdrojov a pokročilé vlny.

**Zadanie:** zostavte rozhodovaciu maticu podľa požiadaviek, integrácií, licencie a budúcich plánov.

**Kontrola výsledku:** pre A posúďte Stock Room Management, pre B posúďte EWM. Nejde o automatické rozhodnutie bez fit-to-standard analýzy.

## ✅ Kontrolný zoznam

- [ ] Rozlišujem IM, LE-WM, Stock Room Management a EWM.
- [ ] Overil som sklad, pozície, materiál, jednotku, šaržu a status zásoby.
- [ ] Rozlišujem požiadavku, vytvorenie TO a jeho potvrdenie.
- [ ] Skontroloval som otvorené presuny a integráciu IM-WM.
- [ ] Rozdiely riešim cez schválený proces.
- [ ] Doklady a zmeny testujem výhradne v povolenom prostredí.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Differentiating the SAP Solutions for Warehouse Management](https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/differentiating-the-sap-solutions-for-warehouse-management)
2. [SAP Learning - Positioning Warehouse Management](https://learning.sap.com/courses/exploring-business-processes-for-supply-chain-execution-in-sap-s-4hana-cloud-private-edition/positioning-warehouse-management)
3. [SAP Learning - Outlining the Basics of SAP EWM](https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/outlining-the-basics-of-sap-ewm)
4. [SAP Learning - Warehouse Management in Cloud Public Edition](https://learning.sap.com/courses/applying-sap-s-4hana-cloud-public-edition-warehouse-management/contextualizing-warehouse-management-in-s-4hana-cloud-public-edition_bd13ab0e-5798-44e8-b1bd-4cf3c892ed40)
5. [SAP Help - SAP ERP Transaction Codes](https://help.sap.com/docs/SAP_Inventory_Manager/3f02d437a7d94ec88ecb2f1f5b1d687d/efe30c7e0b6f4cc69c8ed2d19c16ea91.html)
6. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
