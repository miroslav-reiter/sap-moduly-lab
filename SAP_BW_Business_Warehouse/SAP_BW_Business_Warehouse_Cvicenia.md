# 🧪 SAP BW - Business Warehouse: Praktické cvičenia

Pracovný zošit k podnikovému dátovému skladu SAP BW, s rozlíšením klasického BW 7.x a SAP BW/4HANA. Naučíte sa modelovať tok dát, kontrolovať kvalitu, spracovať zmeny, vyhodnotiť analytický dopyt a diagnostikovať načítanie. Nejde o transakčný ERP modul ani samotnú databázu HANA. Nadväzuje na [hlavný materiál](SAP_BW_Business_Warehouse.md) a [spoločný úvod SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md).

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> V SAP používajte iba pridelené školské dáta, čítacie zobrazenia a autorizované dopyty v primeranom rozsahu. Modelovanie, načítavanie, aktivácia a spúšťanie procesných reťazcov sa v tomto zošite riešia offline. Nepoužívajte produkčné dáta ani neexportujte zákaznícke, finančné alebo personálne záznamy. Všetky hodnoty sú testovacie. Účet SAP neposkytuje automaticky prístup do ECC ani S/4HANA; tento repozitár neobsahuje licencie, heslá ani ERP server.

## 🧭 Ako pracovať s cvičeniami

| Režim | Čo robíte |
|---|---|
| 🟢 Zobrazenie | Prezeráte iba pridelené testovacie údaje a dodržiavate oprávnenia. |
| 🟠 Simulácia | Výpočet, modelová obrazovka, papier alebo tabuľka bez zásahu do ERP. |
| 🔵 Testovací zápis | Iba výslovne povolený zápis v pridelenom neprodukčnom systéme; inak simulácia. |

**Odovzdanie:** pri každej úlohe zaznamenajte prostredie a režim, vstupy, zvolený nástroj, výsledok a prípadnú odchýlku. Nezverejňujte interné identifikátory, osobné údaje, logy ani prihlasovacie údaje. Všetky kontrolné výsledky sú modelové, nie záznamy zo živého SAP.

## 📋 Spoločný testovací scenár

Modelový sklad údajov pre výrobný závod 1100, výrobok FG-100 a druhý výrobok FG-200. Zjednodušené údaje sú položky predaja, nie faktúry ani výsledok účtovníctva. Čiastky v jednom zdroji sú už v EUR; množstvá v ks. Identifikátor položky je jedinečný iba v rámci zdrojového systému.

| Zdroj | Doklad/pol. | Mesiac | Závod | Výrobok | Ks | Tržba EUR | Náklad EUR |
|---|---|---|---|---|---:|---:|---:|
| ERP-A | 100/10 | 2026-01 | 1100 | FG-100 | 10 | 500 | 300 |
| ERP-A | 100/20 | 2026-01 | 1100 | FG-200 | 4 | 320 | 200 |
| ERP-A | 101/10 | 2026-02 | 1100 | FG-100 | 8 | 400 | 240 |
| ERP-A | 102/10 | 2026-02 | 1200 | FG-100 | 6 | 300 | 180 |
| ERP-B | 100/10 | 2026-02 | 1100 | FG-100 | 2 | 100 | 65 |
| ERP-B | 103/10 | 2026-02 | 1100 | FG-200 | 5 | 400 | 250 |

Súhrnný model má zrno zdroj + číslo dokladu + položka. Neuvažuje dane, vratky, ani časovo závislé atribúty bez výslovného zadania.

## I. 🖥️ Orientácia a čítanie dát

### 🧭 Cvičenie 1 - Výber výukového systému

**Cieľ:** Odlíšiť SAP ECC, SAP HANA, SAP BW 7.x a BW/4HANA.

**Predpoklady:** Spoločný úvod SAP PP a hlavný BW materiál. 🟠

1. Porovnajte ERP, databázu a dátový sklad podľa úloh: vytvoriť predajnú objednávku, vykonať databázový výpočet, zobraziť súhrn tržieb podľa mesiaca.
2. Zapíšte možnosti modelovania v klasickom BW a BW/4HANA.
3. Ak nemáte pridelený BW systém, rozhodnite, ktoré úlohy v tomto zošite vyriešite offline.

**Očakávaný výstup:** Tabuľka produktov a režimov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Predajná objednávka patrí do ERP. HANA je databáza. BW a BW/4HANA umožňujú integrovať a analyzovať údaje. V BW/4HANA sú bežné moderné BW Modeling Tools a Cockpit podľa verzie. Samotné SAP GUI, HANA Cloud ani Public Edition ERP Trial nezaručujú BW prístup.

</details>

### ⌨️ Cvičenie 2 - Výber transakcie v klasickom BW

**Cieľ:** Mapovať RSA1, RSPC a RSRT na správne čítacie úlohy.

**Predpoklady:** SAP BW 7.x s pridelenou rolou alebo oficiálna dokumentácia. 🟢/🟠

1. Priraďte zobrazenie klasického toku dát, kontrolu protokolu procesného reťazca a test existujúceho schváleného dopytu.
2. V povolenom klientovi identifikujte pridelené objekty bez zmeny alebo spustenia reťazca.
3. Pre BW/4HANA si podľa oficiálneho kurzu zaznačte moderný modelovací a monitorovací nástroj.

**Očakávaný výstup:** Tri cesty k informáciám.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`RSA1` je klasický Data Warehousing Workbench, `RSPC` údržba a protokoly procesných reťazcov, `RSRT` Query Monitor. RSPC používajte iba na zobrazenie. RSRT má aj technické funkcie, nepoužívajte regeneráciu. V BW/4HANA si overte moderné nástroje podľa verzie a roly.

</details>

### 📐 Cvičenie 3 - Zrno faktov a jednoznačný kľúč

**Cieľ:** Predísť prepísaniu položiek pri kombinácii ERP-A a ERP-B.

**Predpoklady:** Šesť riadkov spoločného scenára. 🟠

1. Identifikujte najpodrobnejšiu jednotku reportovania.
2. Spočítajte rozdielne kľúče bez zdroja a so zdrojom.
3. Vysvetlite prečo mesiac, výrobok alebo závod nie sú primárnym kľúčom.

**Očakávaný výstup:** Schéma kľúča a riziko kolízie.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Na zrne doklad/položka bez zdroja vznikne kolízia 100/10 a len **5** jedinečných kombinácií. So zdrojom získame **6**. Zrno je zdroj + doklad + položka; mesiac, závod a výrobok sú analytické charakteristiky, nie samy o sebe kľúč.

</details>

### 🧱 Cvičenie 4 - Charakteristiky, ukazovatele a jednotky

**Cieľ:** Rozlíšiť opisné dimenzie a numerické metriky.

**Predpoklady:** Spoločný scenár. 🟠

1. Rozdeľte stĺpce na identifikátory, charakteristiky a ukazovatele.
2. Priraďte jednotku k množstvu a menu k peňažným hodnotám.
3. Zistite, ktoré ukazovatele možno sčítať za mesiac pri spoločnej mene a jednotke.

**Očakávaný výstup:** Slovník dát.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Zdroj/doklad/položka identifikujú fakty; mesiac, závod a výrobok slúžia na analýzu. Ks, tržba EUR a náklad EUR sú sčítateľné v tomto modeli. Percentuálna marža sa nesčítava; počíta sa z agregovanej tržby a nákladu.

</details>

### 🔗 Cvičenie 5 - Model toku dát

**Cieľ:** Prepojiť DataSource, Transformation, Data Transfer Process a cieľ.

**Predpoklady:** Modelový BW/4HANA tok. 🟠

1. Nakreslite zdroje, DataSource, pravidlá Transformation, DTP, DataStore Object (advanced), CompositeProvider a BW Query.
2. Priraďte funkcie mapovania stĺpcov, vykonania prenosu, ukladania a čítania.
3. Vysvetlite, prečo analytický dopyt nie je pôvodný predajný doklad.

**Očakávaný výstup:** Procesná mapa a popis uzlov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

DataSource poskytuje rozhranie a polia zdroja; Transformation definuje prepočet/mapovanie do cieľa; DTP určuje a vykonáva prenos; aDSO uchováva fakty podľa zvoleného typu; CompositeProvider kombinuje poskytovateľov; BW Query slúži analytickému pohľadu. Nemeníte konfiguráciu živého systému.

</details>

## II. 🧩 Praktické procesy a výpočty

### 🧮 Cvičenie 6 - Agregácia predaja podľa mesiaca

**Cieľ:** Vypočítať počet položiek, kusy a sumy predaja v jednotnej mene.

**Predpoklady:** Šesť riadkov. 🟠

1. Spočítajte január a február za všetky závody.
2. Spočítajte celok bez dvojitého započítania.
3. Skontrolujte výsledok na zrne pôvodných položiek.

**Očakávaný výstup:** Mesačná výsledková tabuľka.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Január: **2 položky, 14 ks, 820 EUR tržba, 500 EUR náklad**. Február: **4 položky, 21 ks, 1200 EUR tržba, 735 EUR náklad**. Celok 6 položiek, 35 ks, 2020 EUR tržba a 1235 EUR náklad. Prípadné odchýlky preverte vo filtroch a kľúči.

</details>

### 📊 Cvičenie 7 - Marža, filtre a agregovanie percent

**Cieľ:** Odvodiť absolútnu a relatívnu maržu bez priemerovania percent položiek.

**Predpoklady:** Spoločný scenár. 🟠

1. Vyfiltrujte závod 1100 a výrobok FG-100.
2. Spočítajte tržbu, náklad a maržu v EUR.
3. Vypočítajte maržu ako percento tržby a vysvetlite správanie pri nulovej tržbe.

**Očakávaný výstup:** Jedna kontrolná metrika za vybrané zrno.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Tržba 500+400+100 = **1000 EUR**, náklad 300+240+65 = **605 EUR**, marža **395 EUR**, marža/tržba = **39,5 %**. Percentá jednotlivých položiek jednoduchým priemerom neagregujte. Pri nulovej tržbe percento označte ako nedefinované podľa reportovej politiky.

</details>

### ⚖️ Cvičenie 8 - Transformácia meny a jednotiek

**Cieľ:** Normalizovať odlišné meracie jednotky pred výpočtom.

**Predpoklady:** Modelový nový zdroj: 3 balenia, 4 ks/balenie, 150 USD; testovací kurz 1 USD = 0,90 EUR. Nie je to skutočný výmenný kurz. 🟠

1. Prepočítajte balenia na kusy a sumu na EUR.
2. Vysvetlite, ktoré metadáta transformácia musí zaznamenať.
3. Navrhnite pravidlo pre chýbajúci kurz alebo jednotku.

**Očakávaný výstup:** Prepočítané hodnoty a pravidlo kvality.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

3×4 = **12 ks**, 150×0,90 = **135 EUR**. Zaznamenajte zdrojovú menu, dátum a typ kurzu, jednotku a prevodný faktor. Chýbajúci faktor nesmie znamenať tichú nulu ani automaticky 1; riadok evidujte pre opravu podľa pravidiel.

</details>

### 🧹 Cvičenie 9 - Kontrola kvality a bilancia načítania

**Cieľ:** Overiť, že počet kandidátov sa rovná prijatým a odmietnutým riadkom.

**Predpoklady:** Model dávky 10 riadkov: 6 platných unikátov, 2 opakované kľúče, 1 chýbajúca mena, 1 chýbajúce množstvo. 🟠

1. Navrhnite pravidlo duplicít (iba potvrdený rovnaký kľúč a obsah), chýbajúcej meny a množstva.
2. Vypočítajte počet platných riadkov a podiel odmietnutých.
3. Určte informácie, ktoré sa odovzdajú na opravu.

**Očakávaný výstup:** Bilancia dávky a kategórie chýb.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Platných **6**, odmietnutých/odložených **4**, teda **40 %**. Odlišný obsah pri rovnakom kľúči môže byť korekcia a vyžaduje identifikáciu, nie automatické odstránenie. Každý odmietnutý riadok má dôvod a stav ďalšej kontroly.

</details>

### 🔄 Cvičenie 10 - Full load, delta a korekcia hodnoty

**Cieľ:** Rozlíšiť nový riadok, korekciu a opakovaný import.

**Predpoklady:** Základná tržba 2020 EUR; delta: nová tržba 150 EUR, korekcia pôvodného riadku 400 na 420 EUR (after-image); opakované doručenie tej istej dávky. 🟠

1. Vypočítajte výsledok po korekcii a vložení.
2. Ukážte chybu, ak korekčnú hodnotu 420 pripočítate ako ďalší nezávislý fakt.
3. Popíšte kontrolu identifikátora dávky a semantiky zmien, aby replay neduplikoval údaje.

**Očakávaný výstup:** Správny súčet a chybový variant.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

2020 + 150 + (420 - 400) = **2190 EUR**. Nesprávne pripočítanie 420 dá 2590 EUR, chyba 400 EUR. Rovnaký replay nesmie vytvoriť ďalšie fakty. Reálny delta mechanizmus sa riadi typom zdroja, režimom extrakcie a cieľovým objektom.

</details>

### 🧩 Cvičenie 11 - CompositeProvider - spojenie vs. zjednotenie

**Cieľ:** Nájsť riziko násobenia riadkov pri join a union.

**Predpoklady:** Model: fakty ERP-A 4 riadky, ERP-B 2; popisy FG-100 dva platné záznamy bez jedinečného kľúča; FG-200 jeden. 🟠

1. Vyberte union pre fakty rovnakého zrna a vysvetlite podmienku zladených stĺpcov.
2. Predstavte si join štyroch faktov FG-100 na dva súčasne platné popisy; spočítajte výsledný počet.
3. Navrhnite kontrolu jedinečnosti referenčných dát.

**Očakávaný výstup:** Počty a návrh opravy.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Union deklarovaných faktov má **6** riadkov, ak nejde o duplicity. Chybný join vytvorí 4×2 + 2×1 = **10** riadkov, čo môže nadhodnotiť tržbu. Opravte platnosť/jedinečnosť popisu na základe obchodného pravidla, nie náhodným výberom.

</details>

## III. 🧪 Integrované cvičenia a kontrola výsledkov

### 📈 Cvičenie 12 - Kontrola existujúceho dopytu RSRT

**Cieľ:** Porovnať modelový výsledok s autorizovaným analytickým reportom.

**Predpoklady:** Schválený malý BW dopyt pridelený lektorom alebo offline súhrn. 🟢/🟠

1. V povolenom BW použite `RSRT` na test už existujúceho prideleného dopytu s úzkymi filtrami a rozsahom. Nespúšťajte regeneráciu, nemeníte nastavenia či cache.
2. V offline modeli nastavte február, závod 1100, výrobok FG-100.
3. Zapíšte filtre, výsledok a prípadnú odchýlku.

**Očakávaný výstup:** Kontrolný riadok dopytu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Vybrané sú ERP-A 101/10 a ERP-B 100/10. Výstup **10 ks, 500 EUR tržba, 305 EUR náklad**, marža 195 EUR. Ak sa školský výsledok líši, použite jeho pridelené údaje; nepovažujte zadané modelové hodnoty za reálnu databázu.

</details>

### ⚙️ Cvičenie 13 - RSPC - protokol reťazca bez spustenia

**Cieľ:** Diagnostikovať prerušený dátový tok a blokované kroky.

**Predpoklady:** Model: extrakcia úspešná 15 min, transformácia neúspešná po 4 min, načítanie čaká, report sa neobnovil. 🟢/🟠

1. V cvičnej obrazovke `RSPC` iba čítajte stav a dostupný čas/protokol; neštartujte a nereštartujte reťazec.
2. Nakreslite závislosti a nájdite prvý neúspešný krok.
3. Opíšte, čo treba skontrolovať pred rozhodnutím o opakovaní povereným správcom.

**Očakávaný výstup:** Mapa stavov, príčina zatiaľ neoverená.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Prvý neúspešný krok je transformácia; následné kroky čakajú. Na základe modelu nepoznáme dôvod zlyhania. Správca overí chybovú skupinu, identifikáciu dávky, úplnosť predchádzajúcich krokov a ochranu pred duplicitou; potom riadenú nápravu.

</details>

### 🔐 Cvičenie 14 - Analytické oprávnenia a agregácie

**Cieľ:** Zohľadniť rozsah zobrazenia reportu bez úniku údajov.

**Predpoklady:** Modelová rola smie vidieť závod 1100, nie 1200. 🟠

1. Vypočítajte report iba za povolený závod.
2. Určte rozdiel oproti celku zo zadania.
3. Navrhnite test, ktorý overí neprístupnosť nepovoleného závodu bez pokusu obísť oprávnenia.

**Očakávaný výstup:** Autorizovaný súhrn a test.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Za 1100: 29 ks, **1720 EUR tržba**, **1055 EUR náklad**. Rozdiel 6 ks a 300/180 EUR je v závode 1200. Test v schválenom prostredí overí povolený rozsah a kontrolované odmietnutie, nie cielené vyhľadávanie nepovolených dát. Výsledok nesmie prezrádzať skryté hodnoty.

</details>

### ✅ Cvičenie 15 - Integrovaná kontrola reportu FG-100

**Cieľ:** Dokončiť model od zdroja až po výsledný analytický protokol.

**Predpoklady:** Spoločný scenár, hypotéza že report pre závod 1100 vykazuje 1500 EUR tržbu. 🟠

1. Zostavte kontrolné súčty zdrojových riadkov podľa výrobku v závode 1100.
2. Preverte kontrolované hypotézy: filter na zdroj, vynechaný riadok, duplicitný join, menu a výber mesiaca.
3. Vytvorte protokol so správnym výsledkom, rozdielom a plánom porovnania krokov.

**Očakávaný výstup:** Dve výsledkové skupiny a rozdiel.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

FG-100: 20 ks, 1000 EUR tržba, 605 EUR náklad. FG-200: 9 ks, 720 EUR tržba, 450 EUR náklad. Celok **1720 EUR**, report 1500 zaostáva o **220 EUR**. Z rozdielu samotného nemožno určiť konkrétnu chybu; porovnajte jednotlivé kroky, kľúče, filtre a údaje.

</details>

## ✅ Kontrolný zoznam

- [ ] Jednoznačné zrno a kľúč zahŕňajúci zdroj
- [ ] Zladené jednotky a meny pred agregovaním
- [ ] Rozlíšené full/delta a korekcie bez dvojitého započítania
- [ ] Zaznamenané zdrojové a cieľové počty, chyby a odmietnuté riadky
- [ ] Oprávnenia a filtre podľa závodu, žiadny export chránených dát
- [ ] Porovnaný očakávaný výpočet a zobrazený analytický výsledok

## 📚 Oficiálne zdroje SAP

1. [SAP Help - Business Warehouse Transaction Codes (RSA1, RSRT, RSPC)](https://help.sap.com/docs/SUPPORT_CONTENT/bwdabc/3767023185.html)
2. [SAP Help - Query Monitor (RSRT)](https://help.sap.com/saphelp_snc700_ehp04/helpdata/en/a0/2a183d30805c59e10000000a114084/content.htm)
3. [SAP Learning - How SAP BW/4HANA Supports Data Warehousing](https://learning.sap.com/courses/getting-started-building-an-on-premise-data-warehouse-using-sap-bw-4hana/describing-how-sap-bw-4hana-supports-data-warehousing_f641e3d4-4c02-40f8-a56e-8080a2371567)
4. [SAP Learning - Creating Data Models using SAP BW/4HANA](https://learning.sap.com/courses/analytics-with-sap-solutions/creating-data-models-using-sap-bw-4hana_a6cd9009-747a-40e4-809b-e1155f229406)
5. [SAP Learning - Loading Data into the Corporate Memory Layer](https://learning.sap.com/courses/getting-started-building-an-on-premise-data-warehouse-using-sap-bw-4hana/loading-data-into-the-corporate-memory-layer_e31b1a1c-9aa1-4a93-9258-0b79d4178941)
6. [SAP Learning - Loading Data into the Data Warehouse Layer](https://learning.sap.com/courses/getting-started-building-an-on-premise-data-warehouse-using-sap-bw-4hana/loading-data-into-the-data-warehouse-layer_cf76d13e-4858-4d7e-a47f-500a69e96b86)
7. [SAP Learning - Introducing CompositeProviders](https://learning.sap.com/courses/implementing-a-data-warehouse-using-sap-bw-4hana/introducing-compositeproviders_ddb52eb5-86c0-42ca-97f0-9aca6b3ddfd4)
8. [SAP Learning - BW/4HANA Source Systems and Use Cases](https://learning.sap.com/courses/implementing-data-provisioning-in-sap-bw-4hana/identifying-sap-bw-4hana-source-systems-and-their-use-cases)

SAP, SAP ERP, SAP S/4HANA a SAP Fiori sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislé výukové podklady, nie oficiálny certifikačný materiál.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ Hlavný materiál](SAP_BW_Business_Warehouse.md) | [SAP Moduly Lab](../README.md)
