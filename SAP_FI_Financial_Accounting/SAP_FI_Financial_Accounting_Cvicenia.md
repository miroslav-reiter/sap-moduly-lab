# 🧪 SAP FI - Financial Accounting: Praktické cvičenia

Praktický pracovný zošit k modulu **SAP FI (Financial Accounting)**. Precvičíte si hlavnú knihu, saldokonto, dlhodobý majetok a finančný tok od nákupu po inkaso. Cieľom je kontrolovateľnosť dokladov a prepojenie SAP FI s logistikou a controllingom, nezávisle od konkrétnej edície. Nadväzuje na [hlavný materiál SAP FI](SAP_FI_Financial_Accounting.md) a používa výlučne testovací podnik **MODULY LAB**.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Všetky hodnoty, kódy a identifikátory sú testovacie. Nezapisujte nič do produkcie ani do cudzieho systému. V oprávnenom školskom klientovi vykonajte len činnosti povolené lektorom. Nespúšťajte skutočné platby, upomienky, bankové výstupy ani uzávierkové behy. Sumy sú bez DPH, kurzových rozdielov a ďalších úprav, ak sa výslovne neuvádza modelový predpoklad; nejde o vzor pre slovenské účtovníctvo či dane. Ak nemáte prístup alebo potrebnú rolu, splňte úlohu offline. Nevkladajte skutočné firemné, bankové, osobné ani mzdové údaje do výukových systémov, screenshotov alebo GitHubu. SAP účet ani samotné SAP GUI nezabezpečujú licenciu a prístup do ERP.

## 🧭 Ako pracovať s cvičeniami

| Režim | Čo robíte |
|---|---|
| 🟢 Zobrazenie | Prezeráte len pridelené a povolené testovacie objekty. |
| 🟠 Simulácia | Pracujete s testovacími hodnotami na papieri, v tabuľkovom procesore alebo vo výslovne povolenej neproduktívnej simulácii. |
| 🔵 Testovací zápis | Iba v izolovanom školskom klientovi, s vlastnými pridelenými údajmi a po výslovnom súhlase lektora. Inak iba offline návrh. |

**Odovzdanie:** pre každé cvičenie zaznamenajte režim, vstupy, hypotézu, výstup a odchýlku. Číslo dokladu alebo úspešnosť systému neuvádzajte, ak ste pracovali offline. V ECC a SAP S/4HANA On-Premise/Private Edition sú uvádzané klasické transakcie relevantné len pri dostupnej konfigurácii. Public Edition poskytuje uvoľnené Fiori aplikácie podľa edície, roly a rozsahu. Základnú orientáciu, prístup a navigáciu si precvičte podľa [SAP PP - Praktické cvičenia](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md), najmä úlohy 1 až 6. V SAP HCM/Payroll platia ďalšie obmedzenia samostatných produktov a lokalizácií.

## 📋 Spoločný testovací scenár

| Objekt | Testovacia hodnota |
|---|---|
| Mandant / účtovný okruh | 100 / 1000 |
| Závod | 1100 |
| Kniha a mena | 0L / EUR |
| Účtovná osnova | YCOA |
| Strediská | CC-PROD, CC-ADMIN |
| Dodávateľ / zákazník | T-SUP-01 / T-CUST-02 |
| Výrobok | FG-100, montážna súprava |

Používajte výlučne pridelené ekvivalenty. Názvy účtov v tabuľkách sú účely modelových účtov, nie povinné SAP čísla. Výpočty v samostatných cvičeniach sú nezávislé, okrem záverečného integrovaného modelu.

```mermaid
flowchart LR
    MM["Nákup a príjem MM"] --> AP["FI-AP"]
    SD["Fakturácia SD"] --> AR["FI-AR"]
    AP --> GL["Hlavná kniha FI-GL"]
    AR --> GL
    AA["Majetok FI-AA"] --> GL
    GL --> R["Kontrola a výkaz"]
    GL --> CO["CO - nákladový objekt"]
```



## I. 🔎 Orientácia a čítanie dát

### 🖥️ Cvičenie 1 - Orientácia v účtovníctve a prístup

**Cieľ:** Rozlíšiť účtovný okruh, knihu a účtovú osnovu.

**Predpoklady:** 🟢 Zobrazenie. Povolená ukážka alebo online dokumentácia.

1. Zaznamenajte edíciu a typ prístupu. V klasickom GUI vyhľadajte vetvu Accounting a Financial Accounting, ak ju rola zobrazuje.
2. Priraďte 1000, YCOA a 0L zo scenára k účelu: právna účtovná jednotka, zoznam účtov, účtovná kniha.
3. Overte, či máte povolené len zobrazenie alebo aj schválený tréning. Ako offline náhradu nakreslite tri objekty a ich väzby.

**Očakávaný výstup:** Schéma rozsahu účtovníctva s uvedenou edíciou.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

**1000** je účtovný okruh, **YCOA** je modelová účtová osnova, **0L** je modelová vedúca kniha. Mandant 100 nie je totožný s účtovným okruhom. Účet SAP.com nestačí na prístup k FI.

</details>

### ⌨️ Cvičenie 2 - Výber nástroja podľa účelu

**Cieľ:** Rozlíšiť navigáciu od vykonania zápisu a vybrať správny report.

**Predpoklady:** 🟠 Simulácia. Tabuľkový procesor alebo schôdzka s lektorom.

1. Priraďte `FB03`, `FBL3N`, `FBL1N`, `FBL5N`, `FB50`, `FB60`, `FB70` k úlohám: doklad, položky G/L, dodávateľ, zákazník, zápis GL, dodávateľská faktúra bez PO a priama zákaznícka faktúra.
2. Pridajte si do Favorites iba prvé štyri zobrazovacie transakcie, ak máte povolenú tréningovú reláciu.
3. V Fiori Apps Reference Library vyhľadajte Manage Customer Line Items a príslušný produkt. Nezamieňajte identický obchodný účel s doslovným prekladom obrazovky.

**Očakávaný výstup:** Mapa siedmich kódov a ich režimov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`FB03`, `FBL3N`, `FBL1N`, `FBL5N` sú zobrazovacie nástroje v príslušnom kontexte. `FB50`, `FB60`, `FB70` slúžia na zadávanie. Neskúšajte uložiť doklad bez schválenia. Manage Customer Line Items je príklad Fiori aplikácie pre analýzu položiek zákazníka (zdroj 7).

</details>

### 🔎 Cvičenie 3 - Identifikácia a dohľadanie dokladu (FB03)

**Cieľ:** Skontrolovať hlavičku a účtovné položky.

**Predpoklady:** 🟢 Zobrazenie. Lektorom pridelený doklad alebo model F-001.

1. Model F-001 je v okruhu 1000, rok 2027, dátum dokladu 12.1. a zaúčtovania 15.1. Suma MD servis 840 EUR a D prechodný účet 840 EUR.
2. Vo `FB03` zobrazte pridelený doklad pomocou okruhu, čísla a roka. Preverte menu, referenciu, dátumy a strany MD/D; offline vyplňte rovnaký protokol.
3. Rozlíšte dátum hospodárskej udalosti od účtovného obdobia podľa dátumu zaúčtovania.

**Očakávaný výstup:** Protokol s tromi identifikačnými údajmi a súčtom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

MD = D = **840 EUR**. Doklad nemožno spoľahlivo lokalizovať len podľa čísla. V zjednodušenom kalendárnom modeli je dátum zaúčtovania v januári; skutočné obdobie sa riadi variantom účtovného roka.

</details>

### 📒 Cvičenie 4 - Kmeňový účet, účel a položky (FBL3N)

**Cieľ:** Rozlíšiť účet hlavnej knihy od nákladového strediska.

**Predpoklady:** 🟢 Zobrazenie. Dve modelové nákladové položky alebo pridelený účet.

1. Zoberte servis 840 EUR na CC-PROD, servis 160 EUR na CC-ADMIN a storno 100 EUR na CC-PROD.
2. Ak je povolené, vo `FBL3N` vyberte pridelený účet, okruh 1000 a príslušné obdobie; zobrazte relevantné položky a overte znamienka/strany.
3. V offline tabuľke zrátajte čistý náklad podľa stredísk, nie iba počet dokladov.

**Očakávaný výstup:** Položkový prehľad a súčet podľa objektu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

CC-PROD: 840 - 100 = **740 EUR**; CC-ADMIN **160 EUR**; celkový náklad **900 EUR**. Účet určuje druh finančnej hodnoty, stredisko zodpovednosť za vznik nákladu.

</details>

## II. 🧮 Procesy a modelové výpočty

### 🧮 Cvičenie 5 - Vyvážený zápis hlavnej knihy (FB50)

**Cieľ:** Odvoliť správne účty podľa modelovej udalosti a preveriť rovnováhu.

**Predpoklady:** 🔵 Testovací zápis. Model: v januári prijatá interná služba 600 EUR, zvolený schválený prechodný účet, účtovanie bez dane.

1. Offline navrhnite dve položky: náklady služby a prechodný účet. Priraďte CC-PROD k nákladom a vyplňte referenciu TEST-GL-005.
2. Overte, či MD = D. Pripravte aj chybný variant s D 590 EUR; zistite rozdiel.
3. Vo `FB50` iba po súhlase lektora zadajte pridelené školské ekvivalenty. Najprv skontrolujte náhľad; bez jasného povolenia nič neukladajte. Po schválenom zápise použite `FB03`.

**Očakávaný výstup:** Tabuľka MD/D, referencia a protokol, nie vymyslené číslo dokladu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

MD náklady **600**, D prechodný účet **600**; rozdiel **0 EUR**. Chybný variant má rozdiel **10 EUR**. Platnosť účtu a strediska treba skontrolovať aj pri matematicky vyváženom doklade.

</details>

### 🧾 Cvičenie 6 - Dodávateľské položky a starnutie záväzkov (FBL1N)

**Cieľ:** Rozlíšiť splatnosť, otvorenosť a blokovanie.

**Predpoklady:** 🟢 Zobrazenie. Dátum kontroly 20.3.2027, položky T-A 850 EUR splatné 10.3., T-B 420 EUR splatné 25.3., T-C 310 EUR splatné 18.3. blokované, T-D 200 EUR uhradené.

1. Vypočítajte všetky otvorené položky a položky po splatnosti; blocovanú položku označte zvlášť.
2. V `FBL1N` v povolenom klientovi zvoľte prideleného dodávateľa a dátum; porovnajte filtrovanie otvorených a všetkých položiek, ak sú k dispozícii.
3. Navrhnite zoznam položiek pre kontrolu pred platbou. Platbu ani návrh v živom systéme nespúšťajte.

**Očakávaný výstup:** Súčet, zoznam výnimiek a vysvetlenie blokácie.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Otvorené **1 580 EUR**; po splatnosti **1 160 EUR**, z toho blokované **310 EUR**. Uhradených 200 EUR nezapočítajte do otvorených. Splatnosť sama nedáva povolenie na platbu.

</details>

### 📦 Cvičenie 7 - Nákup materiálu a vyrovnávací účet GR/IR

**Cieľ:** Rozlíšiť objednávku, príjem, faktúru a finančný záväzok.

**Predpoklady:** 🟠 Simulácia. Objednávka 120 ks po 8 EUR, prijatých 90 ks, faktúrovaných 80 ks po rovnakej cene; oceňovaný materiál, bez dane a odchýlky ceny.

1. Vyčíslite objednanú, prijatú a fakturovanú hodnotu.
2. Zostavte zjednodušené položky MD zásoby/D GR/IR pri príjme a MD GR/IR/D dodávateľ pri faktúre.
3. Navrhnite podklad na kontrolu zvyšných fakturovaných/prijatých množstiev; rozdiel nerozpúšťajte ručným zápisom.

**Očakávaný výstup:** Tri hodnoty a zostatok GR/IR s vysvetlením.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Objednávka **960 EUR** spravidla sama nevytvára finančný doklad. Príjem **720 EUR** (MD zásoby/D GR/IR); faktúra **640 EUR** (MD GR/IR/D dodávateľ). GR/IR zostáva kredit **80 EUR** za 10 prijatých a nefakturovaných ks. Ďalších 30 ks ešte nebolo prijatých.

</details>

### 💰 Cvičenie 8 - Dodávateľská faktúra bez objednávky (FB60)

**Cieľ:** Pripraviť model priamej FI faktúry a neobchádzať logistickú kontrolu.

**Predpoklady:** 🟠 Simulácia. Schválená servisná faktúra TEST-SERV-006 v sume 420 EUR bez PO, stredisko CC-ADMIN, prípad bez dane.

1. Porovnajte údaje s predchádzajúcim P2P scenárom a rozhodnite, či existuje referenčná objednávka.
2. Navrhnite dve položky otvoreného záväzku a nákladu, uveďte okruh, menu, dátumy a referenciu.
3. `FB60` iba identifikujte ako relevantnú transakciu; v tomto cvičení nič neukladajte. V modeli odlíšte odsúhlasovací účet od konkrétneho dodávateľa.

**Očakávaný výstup:** Vyvážený doklad a zdôvodnenie rozdielu FI/MM.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

MD servis **420 EUR** a D dodávateľ T-SUP-01 **420 EUR**. Pri záväzku sa účtuje na konkrétneho partnera; systém odvodí odsúhlasovací účet. Faktúru viazanú na objednávku nemožno zadať ako priamu len preto, aby sa obchádzala výnimka.

</details>

### 🤝 Cvičenie 9 - Zákaznícke pohľadávky a inkaso (FBL5N)

**Cieľ:** Kontrolovať referenciu a zostávajúce pohľadávky.

**Predpoklady:** 🟢 Zobrazenie. T-CUST-02: faktúry TEST-AR-01 1 200 EUR a TEST-AR-02 750 EUR, dve prijaté platby 1 200 a 300 EUR presne referencované.

1. Určte faktúru s plnou úhradou a čistý zostatok druhej.
2. Vo `FBL5N` alebo v dostupnej Fiori aplikácii Manage Customer Line Items zobrazte prideleného zákazníka; filtrujte porovnateľný stav a obdobie.
3. Vysvetlite rozdiel medzi čiastočnou úhradou a zostatkovou položkou; nespoliehajte sa len na počet riadkov.

**Očakávaný výstup:** Čistá zostávajúca hodnota a popis kontroly párovania.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

TEST-AR-01 čistá hodnota **0 EUR**; TEST-AR-02 **450 EUR**. Celková pôvodná fakturácia 1 950 EUR, príjmy 1 500 EUR. Počet otvorených položiek závisí od povoleného spôsobu zúčtovania; výnos sa platbou neopakuje.

</details>

### 🏗️ Cvičenie 10 - Majetková karta a Asset Explorer (AS03, AW01N)

**Cieľ:** Preveriť hodnotu majetku a odlíšiť model od odpisového plánu SAP.

**Predpoklady:** 🟢 Zobrazenie. Majetok T-AS-01 v obstarávacej hodnote 18 000 EUR, modelová životnosť 60 mesiacov, nulová zvyšková hodnota, rovnomerné úplné mesiace.

1. Vypočítajte mesačný odpis a hodnotu po deviatich celých mesiacoch, bez ďalších udalostí.
2. Zobrazte pridelenú kartu cez `AS03` a hodnoty v `AW01N`, ak sú dostupné. Zaznamenajte účtovný okruh, odpisovú oblasť, obdobie a rozdiel plánovanej/skutočnej hodnoty.
3. Ak sa hodnoty líšia, vysvetlite možné vplyvy dátumu kapitalizácie, pravidiel odpisov a zmien majetku.

**Očakávaný výstup:** Mesačná a čistá hodnota, kontrola správnej odpisovej oblasti.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

18 000 / 60 = **300 EUR/mesiac**, kumulované odpisy 9 × 300 = **2 700 EUR**; čistá hodnota **15 300 EUR**. Výpočet nie je zákonným odpisovým pravidlom; skutočný SAP používa nakonfigurované oblasti a parametre.

</details>

### 🌍 Cvičenie 11 - Cudzia mena a modelové ocenenie

**Cieľ:** Oddeliť transakčnú menu od lokálnej meny.

**Predpoklady:** 🟠 Simulácia. Nezúčtovaná pohľadávka 1 000 USD, modelové kurzy 0,90 EUR/USD pri vzniku a 0,94 EUR/USD k obdobiu; bez ďalších položiek.

1. Preveďte obe hodnoty do EUR v zadanom smere kurzu; zapíšte jednotky.
2. Vypočítajte rozdiel a vysvetlite, prečo by opačne zadaný kurz narušil výpočet.
3. Navrhnite kontrolu dátumu ocenenia, účtovnej knihy a otvorenosti. Skutočný oceňovací beh nespúšťajte.

**Očakávaný výstup:** Tabuľka cien 900/940 EUR a čistý rozdiel.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Pri pôvodnom kurze **900 EUR**, pri novom modelovom kurze **940 EUR**, rozdiel **+40 EUR** pre hodnotu pohľadávky. Účtovné spracovanie závisí od pravidiel ocenenia, knihy a konfigurácie. Toto je model, nie účtovný pokyn.

</details>

### 🏦 Cvičenie 12 - Odsúhlasenie bankového výpisu

**Cieľ:** Nájsť nevysvetlený rozdiel bez vykonania platby.

**Predpoklady:** 🟠 Simulácia. Počiatočný zostatok 4 200 EUR, potvrdený príjem 1 500 EUR a platba 640 EUR; výpis má koniec 4 980 EUR.

1. Vypočítajte očakávaný zostatok po dvoch známých pohyboch.
2. Porovnajte rozdiel s výpisom a navrhnite inventúru nepriradených položiek, poplatkov, referencií a dátumu zaúčtovania.
3. Platbu neodosielajte. Pripravte protokol, v ktorom nepovažujete nevysvetlený pohyb za potvrdený poplatok.

**Očakávaný výstup:** Rozdiel, možné vysvetlenia a ďalšie dôkazy.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

4 200 + 1 500 - 640 = **5 060 EUR**. Výpis **4 980 EUR**, rozdiel **-80 EUR**. Môže ísť o ďalší pohyb, ale bez zdrojového dokladu ho neúčtujte.

</details>

## III. 🧩 Integrovaný proces a kontrola výsledkov

### 📊 Cvičenie 13 - Model hlavnej knihy a skúška súčtov

**Cieľ:** Overiť podvojné účtovníctvo aj súvis s výsledovkou.

**Predpoklady:** 🟠 Simulácia. Nákup služby 420 EUR na záväzok, predaj služby 900 EUR na pohľadávku, uhradený záväzok 420 EUR z banky a inkaso 600 EUR.

1. Zostavte štyri dvojice účtovných položiek s nulovým súčtom MD a D na každom doklade.
2. Zrátajte zmenu nákladu, výnosu, pohľadávok, záväzku a banky.
3. Vysvetlite rozdiel medzi hospodárskym výsledkom a čistým pohybom na banke.

**Očakávaný výstup:** Súčet dokladov a prehľad ekonomických dôsledkov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Celkové MD = celkové D = **2 340 EUR**. Náklady 420, výnosy 900, výsledok **480 EUR**. Pohľadávky 300, záväzok 0, čistý bankový pohyb **+180 EUR**.

</details>

### ↩️ Cvičenie 14 - Storno dokladu a zachovanie auditnej stopy

**Cieľ:** Rozlíšiť korekciu dokladu od vymazania histórie.

**Predpoklady:** 🟠 Simulácia. Modelová zaúčtovaná nákladová položka 510 EUR, správna suma potvrdená 150 EUR.

1. Navrhnite opačný doklad k nesprávnej sume a samostatný správny doklad.
2. Vypočítajte čistý účinok pôvodného, opačného a správneho dokladu.
3. Rozlíšte `FB08` ako účtovnú reverzáciu a `FBRA` ako prácu so zúčtovaním; pri zúčtovanom doklade nechajte postup určiť oprávneným účtovníkom. Nespúšťajte ich.

**Očakávaný výstup:** Prepočítaná čistá hodnota a auditný reťazec.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

510 - 510 + 150 = **150 EUR**. Reverzácia spravidla vytvára zdokumentovaný opačný pohyb; nie je zmazanie pôvodného záznamu. Stav zúčtovania môže vyžadovať osobitný schválený postup.

</details>

### 🔗 Cvičenie 15 - Integrovaný proces FG-100 od nákupu po inkaso

**Cieľ:** Rozlíšiť finančné, logistické a manažérske hodnoty v jednom modeli.

**Predpoklady:** 🟠 Simulácia. Účtovný okruh 1000, závod 1100; nákup 50 ks po 8 EUR, celý príjem aj faktúra 400 EUR, výdaj 20 ks po 8 EUR, predaj 20 ks po 18 EUR, inkaso 300 EUR. Bez daní a odchýlok ocenenia.

1. Vypočítajte príjem, faktúru, náklady predaného tovaru, predaj, inkaso a zostatkové zásoby.
2. Zostavte päť dvojíc MD/D a označte pôvod v MM, SD alebo FI.
3. Skontrolujte zostatky GR/IR, pohľadávok a záväzkov. Vypočítajte maržu pred ďalšími nákladmi a hrubým percentom k tržbám.

**Očakávaný výstup:** Modelový reťazec dokladov a manažérska interpretácia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Príjem +400 zásoby/proti GR/IR; faktúra +400 záväzok/proti GR/IR; výdaj **160 EUR** náklad; tržba **360 EUR**/pohľadávka, inkaso **300 EUR**. Zásoby **240 EUR**, GR/IR 0, pohľadávka 60, záväzok 400, marža **200 EUR = 55,56 %** tržieb. Platba dodávateľovi nie je v modeli.

</details>

### 🔐 Cvičenie 16 - Rola, chyba dokladu a uzávierková kontrola

**Cieľ:** Navrhnúť pozitívne aj negatívne testy a zhodnotiť hranice oprávnenia.

**Predpoklady:** 🟠 Simulácia. Modelové roly R-GL-READ, R-AP-ENTRY, R-APPROVAL. Žiadne reálne prihlasovacie údaje.

1. Pripravte test pre zobrazenie prideleného dokladu a zamietnutie zápisu pre R-GL-READ; vytvorte aj test okruhu mimo povolenej roly.
2. Pre R-AP-ENTRY navrhnite kontrolu duplicity referencie a nevyváženého dokladu; platbu schvaľuje nezávislá rola.
3. Pred uzávierkou vyberte kontroly otvorených položiek, GR/IR, banky, majetku, vyváženosti a chýbajúcich dokladov. Nepoužívajte hromadný beh na obídenie kontroly.

**Očakávaný výstup:** Matica minimálne šiestich testov s očakávanými výsledkami.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Čítanie vlastného okruhu povolené, zápis GL čitateľovi zakázaný, iný okruh zamietnutý, duplicita na preverenie, nevyváženosť nepovolená, platba bez schválenia zastavená. Skutočné autorizačné výsledky zaznamenajte iba z prideleného testu; modelové očakávanie nie je doklad reálneho testu.

</details>

## ✅ Kontrolný zoznam pred odovzdaním

- [ ] Viem identifikovať doklad podľa účtovného okruhu, čísla a roka.
- [ ] Súčet strany MD sa rovná strane D.
- [ ] Rozlišujem otvorenú, čiastočne uhradenú a zúčtovanú položku.
- [ ] Odlíšil som príjem materiálu od faktúry a od úhrady.
- [ ] Rozumiem rozdielu medzi FI účet a CO priradenie.
- [ ] Nevykonal som neautorizovaný zápis ani nevložil dôverné údaje do verejného repozitára.
- [ ] Odlišujem modelový výpočet od skutočne overeného výsledku systému a odlíšil som edície.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Explaining the Basic Concepts of Postings and Documents](https://learning.sap.com/courses/explaining-general-concepts-of-postings/explaining-the-basic-concepts-of-postings-and-documents_af02b1a9-7fdb-4f1a-88c9-f3121d7624f1)
2. [SAP Help - SAP ERP FI release notes, FB03 a FB50](https://help.sap.com/doc/317acca206d84a5daeb2638c40275c2c/6.06.19/en-US/SAP_ERP_-_Chapter_03_-_FI_Financial_AccountingE.PDF#page=50)
3. [SAP Help - Line item display issues, FBL1N, FBL3N, FBL5N](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880329.html?locale=en-US)
4. [SAP Learning - Managing Master Data in the General Ledger](https://learning.sap.com/courses/applying-business-processes-in-accounting-and-financial-close/managing-master-data-in-the-general-ledger_b4ced568-b9e4-49da-926e-f22a909cc09a)
5. [SAP Learning - Mapping Integration Flows Across AP and AR](https://learning.sap.com/courses/applying-business-processes-in-payables-and-receivables-management/mapping-integration-flows-across-ap-and-ar_fced4fdd-a658-4c90-9d13-d3b2fec9b0a8)
6. [SAP Help - Roles for Transactions Utilized by Financial Shared Services](https://help.sap.com/docs/SAP_ERP/b1f00e6e67d64c4d9218c3247f57de23/f236d7531a4d444de10000000a174cb4.html)
7. [SAP Learning - Managing Customer Invoicing and Open Items](https://learning.sap.com/courses/applying-business-processes-in-payables-and-receivables-management/managing-customer-invoicing-and-open-items_f11b9f1e-87ea-4210-9438-8049bb25fc96)
8. [SAP Help - Asset Accounting Transaction Codes, AS03 a AW01N](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880826.html)
9. [SAP Help - SAP ERP Banking application help, FB60, FB70, F110](https://help.sap.com/doc/c32b8f5cd05f41bfa171ce423e1fe598/1.0/en-US/SAP_Corporate_Connectivity_for_Banking_Application_Help.pdf#page=11)
10. [SAP Help - FB08 a FBRA](https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880465.html)
11. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)
12. [SAP Learning - výukové systémy](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems)

SAP a SAP S/4HANA sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislý výukový materiál, nie oficiálne ani certifikačné stanovisko SAP. Vzory sú vlastné zjednodušené scenáre; nenahrádzajú schválené podnikové, účtovné ani právne postupy.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP FI](SAP_FI_Financial_Accounting.md) | [SAP Moduly Lab](../README.md)

