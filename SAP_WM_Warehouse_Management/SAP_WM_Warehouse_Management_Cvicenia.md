# 🧪 SAP WM - Warehouse Management: Praktické cvičenia

Pracovný zošit k fyzickému riadeniu skladu v klasickom SAP ERP ECC LE-WM. V SAP S/4HANA porovnajte Stock Room Management a EWM podľa verzie. Cvičenia využívajú klasické transfer orders (TO), nie EWM warehouse tasks (WT), a ich väzbu na MM-IM. Nadväzuje na [hlavný materiál](SAP_WM_Warehouse_Management.md).

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Všetky údaje sú testovacie. Použite iba prístup pridelený lektorom. Doklady, schválenia, pohyby, storná a finančné zápisy vykonávajte len v schválenom neprodukčnom výukovom systéme s oprávneniami a po súhlase lektora. Bez prístupu vyriešte všetky úlohy offline. Repozitár neposkytuje heslá, licencie ani ERP server.

## 🧭 Ako pracovať s cvičeniami

| Režim | Čo robíte |
|---|---|
| 🟢 Zobrazenie | Prezeráte pridelené testovacie dáta bez zmien. |
| 🟠 Simulácia | Vypočítate a overíte model bez zápisu do systému. |
| 🔵 Testovací zápis | Iba po súhlase lektora a v pridelenom neprodukčnom klientovi; inak pracujte offline. |

**Odovzdanie:** pri každej úlohe uveďte režim, organizačné jednotky, testovacie vstupy, transakciu alebo aplikáciu, skutočný výsledok, porovnanie s modelom a vysvetlenie odchýlok. Pri simulácii nevymýšľajte čísla SAP dokladov. Nepoužívajte osobné ani skutočné zákaznícke či dodávateľské údaje, heslá alebo citlivé snímky.

**Spoločná orientácia:** Sap účet, výukový prístup, SAP GUI, Favorites, simulácie a S/4HANA Trial sú vysvetlené v [cvičeniach 1 až 6 SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md). V Public Edition vyhľadajte aplikácie podľa role, edície a verzie v [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/). Klasické kódy nemajú automaticky náhradu v každej edícii.

## 📋 Spoločné testovacie dáta

| Objekt | Testovacia hodnota |
|---|---|
| Mandant / účtovný okruh | 100 / 1000 |
| Závod / skladové miesto | 1100 / RM01 |
| Warehouse number | 001 |
| Skladový typ / sekcia | 001 / A (regál) |
| Typ / zóna pre príjem | 902 / RCV-01 (modelové priradenie) |
| Typ / zóna pre výdaj | modelový DST-01, určí lektor |
| Surovina / výrobok | RM-210 (bočnica) / FG-100 (montážna súprava), ks |
| Potreba pre výrobu | 50 ks FG-100 × 2 = 100 ks RM-210 |

| Bin | Materiál | Šarža | Voľné množstvo | Kapacita (model) |
|---|---|---|---:|---:|
| A-01-01 | RM-210 | T01 | 40 ks | 60 ks |
| A-01-02 | RM-210 | T02 | 20 ks | 50 ks |
| A-01-03 | RM-220 | T01 | 30 ks | 60 ks |
| C-01-01 | - | - | 0 ks | 40 ks |
| RCV-01 | - | - | 0 ks | dočasná zóna |

Kódy typov, binov, šarží, jednotiek a priradení sú výlučne modelové. Dočasné zóny môžu mať odlišné pravidlá podľa nastavenia. Pri výpočtoch sledujeme konkrétny rozsah a zásobový druh; nepredpokladáme automatické zmiešavanie materiálov ani šarží. Každé cvičenie má samostatný uvedený stav, ak nie je výslovne nadviazané.

## I. 🧭 Orientácia, sklad a quanty

### 🧭 Cvičenie 1 - Klasický WM, Stock Room Management a EWM

**Cieľ:** Identifikovať používané riešenie a vybrať správny pracovný nástroj.

**Predpoklady:** 🟢/🟠; pridelená výuková dokumentácia alebo prostredie.

1. Zistite, či lektor používa ECC LE-WM, S/4HANA Stock Room Management, EWM alebo Public Edition a zapíšte skutočnú verziu.
2. Porovnajte úroveň údajov v IM (závod/skladové miesto) a skladových riešeniach (bin).
3. Priraďte klasické TO a EWM WT/WO k správnemu riešeniu; neprenášajte klasické kódy do EWM bez overenia.

**Očakávaný výstup:** Tabuľka riešení a pracovných objektov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

LE-WM a vhodný Stock Room Management používajú klasický princíp transfer order; EWM používa warehouse task/order. Public Edition má vlastný dostupný rozsah, ktorý sa overuje podľa vydania a role. IM nepopisuje fyzický bin.

</details>

### 🏢 Cvičenie 2 - Organizačná štruktúra skladu

**Cieľ:** Zostaviť mapu závodu, skladu a fyzických pozícií.

**Predpoklady:** 🟠; spoločná tabuľka.

1. Nakreslite väzbu závod 1100 → RM01 → warehouse number 001 → skladový typ/sekcia → bin.
2. Priraďte A-01-01, A-01-02 a RCV-01 k modelovým oblastiam. Vysvetlite prepojenie s IM.
3. Variant: presun do skladu RM02, ktorý nie je priradený k warehouse number 001. Určte, čo treba preveriť.

**Očakávaný výstup:** Mapa skladu a kontrolné otázky pred pohybom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Závod a skladové miesto tvoria organizačnú väzbu IM-WM; konkrétny bin patrí do WM štruktúry. Pri RM02 nemusí byť rovnaká skladová konfigurácia. Presun skladového miesta nie je automaticky bin-to-bin transfer v jednom sklade.

</details>

### 🔎 Cvičenie 3 - Prehľad zásob podľa materiálu (LS24)

**Cieľ:** Rozlíšiť množstvo podľa binu, šarže a quantov.

**Predpoklady:** 🟢/🟠; pridelený materiál a sklad alebo spoločný model.

1. Otvorte LS24 v klasickom WM, ak je povolené, pre materiál RM-210 a sklad 001; zapíšte bin, šaržu, jednotku a množstvo.
2. Vypočítajte zásobu RM-210 a osobitne súčet T01 a T02.
3. Vysvetlite, prečo nesmiete zlúčiť quanty s rozdielnou šaržou alebo zásobovým druhom bez schváleného procesu.

**Očakávaný výstup:** Tabuľka binov, quantov a súčtov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

RM-210: 40 +20 = **60 ks**; T01 = 40, T02 = 20. RM-220 30 ks je iný materiál, nepripočítava sa. Quant nie je synonymom palety; má vlastnosti, napríklad materiál, šaržu a kategóriu.

</details>

### ⌨️ Cvičenie 4 - Bezpečné použitie transakcií LS24, LT01, LT12

**Cieľ:** Rozlíšiť zobrazenie, vytvorenie TO a jeho potvrdenie.

**Predpoklady:** 🟢/🟠; PP orientácia a klasický WM podľa dostupnosti.

1. Pridajte zobrazovaciu LS24 do Favorites alebo ju identifikujte v menu; ostatné kódy len priraďte k účelu.
2. Na modelovom toku označte, kedy sa vytvára požiadavka, TO a kedy potvrdzuje vykonaný presun.
3. Zdokumentujte, čo treba pred stlačením uloženia preveriť a koho osloviť pri chýbajúcej role.

**Očakávaný výstup:** Mapa troch transakcií a kontrola pred zápisom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

LS24 je prehľad skladových zásob podľa materiálu; LT01 vytvára TO bez referencie v povolenom procese; LT12 potvrdzuje TO. Kódy LT01/LT12 nie sú iba zobrazovacie a nepatria do EWM. Na živé zápisy je potrebný schválený klient.

</details>

## II. 📥 Uskladnenie, presuny a vychystanie

### 📥 Cvičenie 5 - Príjem a dočasná skladová zóna

**Cieľ:** Zobraziť rozpracované uskladnenie a odlíšiť ho od straty tovaru.

**Predpoklady:** 🟠; samostatný variant IM RM-210 60 ks + nový príjem 30 ks T03.

1. Modelujte príjem 30 ks T03 s referenciou na schválený nákupný príjem; podľa konfigurácie prechádza cez dočasnú zónu RCV-01.
2. Zmapujte vznik skladovej požiadavky či iného referenčného dokladu; zaznamenajte, čo konkrétne systém podporuje.
3. Prepočítajte súčet IM a WM pred uložením do regálu, vrátane zóny príjmu.

**Očakávaný výstup:** Súhrn IM, fyzických binov a rozpracovaného príjmu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

IM 90 ks; WM model 60 v regáloch + 30 v zóne RCV-01 = **90 ks**. Stav v dočasnom type nemusí znamenať stratu. Nevytvárajte ďalší príjem, ak prvý už existuje.

</details>

### 📍 Cvičenie 6 - Voľba cieľovej skladovej pozície

**Cieľ:** Posúdiť kapacitu, šaržu a vhodnosť uloženia.

**Predpoklady:** 🟠; prevzatých 30 ks T03 z cvičenia 5, kapacity v spoločnej tabuľke.

1. Vypočítajte voľné kapacity A-01-01, A-01-02, A-01-03 a C-01-01.
2. V modeli je zmiešavanie šarží a materiálov zakázané. Vyberte vhodnú jednu prázdnu pozíciu alebo rozdelenie, ak je povolené.
3. Zaznamenajte šaržu, typ, bin, jednotku a dôvod; neprepisujte pravidlá skladovacej stratégie.

**Očakávaný výstup:** Návrh uskladnenia 30 ks T03 s kontrolou kapacity.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Voľné kapacity 20,30,30,40 ks. Napriek voľným kapacitám prvých troch binov sú obsadené inými šaržami či materiálom; C-01-01 má 40 ks kapacity, preto v modeli uloženie 30 ks je možné (10 ks zostáva voľných). Skutočné určenie binu riadi stratégia.

</details>

### 🔄 Cvičenie 7 - Modelový bin-to-bin presun (LT01, LT12)

**Cieľ:** Rozlíšiť návrh TO a fyzicky potvrdený presun.

**Predpoklady:** 🟠/🔵; samostatný model A-01-01 má40 ks T01, C-01-01 prázdny.

1. Pripravte TO na 15 ks T01 zo zdroja A-01-01 do C-01-01; overte kapacitu a zhodu šarže.
2. V LT01 vytvorte len schválený testovací presun, ak proces umožňuje TO bez referencie; inak zakreslite jeho položky offline.
3. Po skutočnom fyzickom presune možno podľa schválenia potvrdiť v LT12. V LS24 porovnajte výsledné biny.

**Očakávaný výstup:** Dva biny, celková zásoba a stav TO.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Po potvrdenom presune zdroj 25 ks, cieľ 15 ks; T01 spolu **40 ks**. Otvorené TO nie je potvrdený presun. Zásoba IM v rovnakom skladovom mieste sa pri tomto modeli nemení.

</details>

### ⚠️ Cvičenie 8 - Rozdiel pri potvrdení transfer order

**Cieľ:** Evidovať fakticky presunuté množstvo a nevymýšľať potvrdenia.

**Predpoklady:** 🟠; plánovaný presun 15 ks, fyzicky presunutých len 12 ks.

1. Zaznamenajte plánované a skutočné množstvo a odchýlku 3 ks bez zmeny prvotného dokladu.
2. Identifikujte otázky pre skladníka: materiál, šarža, jednotka, zostávajúce množstvo a poškodenie; navrhnite príslušné schválenie.
3. Modelujte konečné pozície pri ponechaní nepresunutých 3 ks v zdroji, bez predpokladu automatického spôsobu evidencie rozdielu.

**Očakávaný výstup:** Protokol TO a fyzickej odchýlky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A-01-01 40 -12 = 28 ks, cieľ 12 ks, spolu 40 ks. Rozdiel **3 ks** od plánovaného TO. Skutočnú evidenciu rozdielu a dokončenie TO vykoná oprávnený používateľ podľa konfigurácie a potvrdenej fyzickej situácie.

</details>

### 📤 Cvičenie 9 - Vychystávanie podľa šarží pre výrobu

**Cieľ:** Zvoliť množstvo zo správnych pozícií a overiť požiadavku.

**Predpoklady:** 🟠; A-01-01 40 ks T01, A-01-02 20 ks T02, potreba vychystať50 ks RM-210.

1. Pripravte model pick listu s povoleným použitím viacerých šarží. Uveďte bin, šaržu a počet kusov.
2. Vypočítajte zostatky oboch pozícií.
3. Variant: výrobná požiadavka povolí výlučne jednu šaržu: vyhodnoťte, či máte dostatočnú jednu šaržu.

**Očakávaný výstup:** Pick list a kontrola alternatívy.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

T01 40 ks + T02 10 ks = **50 ks**, ostáva 10 ks T02. Pri požiadavke jednej šarže ani T01 40 ks, ani T02 20 ks samostatne nestačí. Nevymeňte šaržu bez schválenia.

</details>

### 🏭 Cvičenie 10 - Doplnenie materiálu na pracovisko

**Cieľ:** Prepojiť WM vychystanie s MM-IM a výrobou.

**Predpoklady:** 🟠; potreba 50 výrobkov ×2 bočnice =100 ks, 60 ks skladom a 40 ks schválene prijatých.

1. Rozdeľte stav na zásobu v regáloch, dočasnú zónu a pripravené množstvo pre výrobu.
2. Určte množstvo, ktoré treba ešte uskladniť alebo vychystať, aby pracovisko dostalo 100 ks.
3. Odlíšte potvrdenie TO od skutočného IM výdaja na výrobnú zákazku; sledujte referencie podľa autorizovanej konfigurácie.

**Očakávaný výstup:** Plán doplnenia a hranica zodpovednosti WM/MM.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

60 +40 = 100 ks hrubého pokrytia; bez iných obmedzení postačí pre 50 výrobkov. Potvrdené TO ešte nie je automaticky zaúčtovanie spotreby; skutočný výdaj a jeho doklad treba osobitne skontrolovať.

</details>

## III. 📝 Inventúra, integrácia a konzultantská prax

### 📝 Cvičenie 11 - Fyzická inventúra pozície a odchýlka

**Cieľ:** Skontrolovať fyzický stav bez neodôvodneného vyrovnania.

**Predpoklady:** 🟠; systém T02 A-01-02 =20 ks, na mieste napočítaných 19 ks.

1. Zaznamenajte dátum, bin, šaržu, jednotku a fyzický stav.
2. Vypočítajte odchýlku a percento, potom navrhnite opakované počítanie, kontrolu otvorených TO a susedných pozícií.
3. Vysvetlite, komu predložíte rozdiel a prečo ho nemožno automaticky účtovať v MM-IM.

**Očakávaný výstup:** Inventúrny protokol a návrh vyšetrovania.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

19 -20 = **-1 ks**, -5 %. Môže ísť o otvorený presun, zlú pozíciu či chybu počítania. Inventúrny postup WM a prípadné zosúladenie IM sa vykonávajú podľa miestnej konfigurácie a schválenia.

</details>

### 🔍 Cvičenie 12 - Zosúladenie WM a IM

**Cieľ:** Vysvetliť rozdiel medzi zostatkom skladového miesta a fyzickými pozíciami.

**Predpoklady:** 🟠; IM 90 ks RM-210, WM regály 60, príjem 30 ks v dočasnej zóne.

1. Najprv overte závod, skladové miesto, warehouse number, dátum a jednotku.
2. Spočítajte zásobu zo zodpovedajúcich WM pozícií vrátane procesu príjmu; odlíšte otvorený presun od inventúrnej straty.
3. Variant: v prehľade WM chýba 5 ks aj po započítaní dočasnej zóny. Zostavte postup kontroly bez účtovania vyrovnania.

**Očakávaný výstup:** Zosúladenie a evidované nevysvetlené rozdiely.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

60 +30 = **90 ks**, rozdiel 0. Vo variante sa uvádza nevysvetlených 5 ks, nie okamžitý mankový doklad. Znovu overte rozsah, otvorené TO, časovanie a fyzické počty; spolupracujte s IM.

</details>

### 📊 Cvičenie 13 - Výpočet obsadenosti a reorganizácie skladu

**Cieľ:** Posúdiť kapacitu a prípadný konflikt bez zmeny kmeňových údajov.

**Predpoklady:** 🟠; model kapacít A-01-01=60, A-01-02=50, C-01-01=40; množstvá 40,20,0 ks.

1. Vypočítajte percento obsadenosti vybraných troch regálových pozícií a celkový súčet.
2. Modelujte presun 15 ks T01 z A-01-01 do C-01-01 a prepočítajte obsadenosť.
3. Vysvetlite, prečo celková kapacita sama nepreukazuje vhodnosť uloženia z hľadiska šarže, hmotnosti alebo rozmerov.

**Očakávaný výstup:** Porovnanie obsadenosti pred a po presune.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Pred: 40/60=66,7 %, 20/50=40 %, 0/40=0 %; spolu 60/150=40 %. Po: 25/60=41,7 %, 20/50=40 %, 15/40=37,5 %; spolu opäť **40 %**. Ide o zjednodušené kusové kapacity; reálna stratégia používa konkrétne obmedzenia.

</details>

### 🧭 Cvičenie 14 - Rozhodnutie pri migrácii skladu

**Cieľ:** Vyhodnotiť potreby klasického skladu, Stock Room Management a EWM.

**Predpoklady:** 🟠; model malého manuálneho skladu A a automatizovaného skladu B.

1. Pripravte maticu požiadaviek: pozície, manuálne presuny, yard, wave management, automatizácia, integrácia a licencie.
2. Priraďte vhodných kandidátov A a B; overte oficiálny rozsah Stock Room Management podľa releasu.
3. Navrhnite tri akceptačné testy pre migráciu: príjem, výdaj a zosúladenie IM-WM. Neprepisujte existujúce procesy bez fit-to-standard analýzy.

**Očakávaný výstup:** Rozhodovacia matica a tri overiteľné testy.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A: jednoduchý manuálny sklad je kandidát pre Stock Room Management; B s pokročilými požiadavkami posúďte EWM. Funkcie wave management a yard nie sú súčasťou Stock Room Management podľa zdroja SAP. Definitívne rozhodnutie závisí od licencie a analýzy.

</details>

### 🏁 Cvičenie 15 - Integrovaný záverečný WM scenár

**Cieľ:** Overiť auditovateľné množstvá od príjmu po vychystanie pre výrobu.

**Predpoklady:** 🟠; začiatok 60 ks T01/T02 v regáloch, príjem40 ks T03 do dočasnej zóny, plán uskladnenia do prázdneho C-01-01 (kapacita 40), potreba výroby 100 ks.

1. Vytvorte model požiadavky na uskladnenie40 ks a overte cieľovú kapacitu, jednotku, šaržu a doklad.
2. Po schválenom modelovom potvrdení navrhnite vychystanie 40 ks T01, 20 ks T02 a 40 ks T03. Rozlíšte prípravu v zóne výdaja a IM výdaj k výrobe.
3. Pre každý krok uveďte stav binov, dočasných zón, celkový sklad a následný materiálový doklad; neopakujte zápis kvôli dosiahnutiu čísla v návode.

**Očakávaný výstup:** Integrovaná kontrolná tabuľka a vysvetlenie väzieb.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Začiatok60, príjem40 => celkom100; po uložení C-01-01=40 a regály100. Po vychystaní je 100 ks v modelovej cieľovej zóne, zdrojové biny 0; celkový stav ešte kontrolujte v príslušnom procese. Po skutočnom IM výdaji100 na výrobu ostáva v tomto modeli **0 ks** RM-210; treba zohľadniť časovanie, konfiguráciu a potvrdenia.

</details>

## ✅ Kontrolný zoznam

- [ ] Poznám rozdiel medzi závodom, skladovým miestom, warehouse number, typom, binom a quantom.
- [ ] Nezamieňam IM, LE-WM, Stock Room Management ani EWM.
- [ ] Kontrolujem kapacitu, jednotku, šaržu a kategóriu zásoby.
- [ ] Rozlišujem vytvorenie TO, jeho potvrdenie a skutočný IM pohyb.
- [ ] Inventúrne rozdiely najprv vyšetrujem, otvorené presuny preukazujem dokladom.
- [ ] Nevymýšľam identifikátory a zápisy robím iba po schválení v neprodukčnom výukovom prostredí.

## 📚 Oficiálne zdroje

1. [SAP Learning - Differentiating the SAP Solutions for Warehouse Management](https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/differentiating-the-sap-solutions-for-warehouse-management)
2. [SAP Learning - Positioning Warehouse Management](https://learning.sap.com/courses/exploring-business-processes-for-supply-chain-execution-in-sap-s-4hana-cloud-private-edition/positioning-warehouse-management)
3. [SAP Help - SAP ERP Transaction Codes for SAP Inventory Manager Components](https://help.sap.com/docs/SAP_Inventory_Manager/3f02d437a7d94ec88ecb2f1f5b1d687d/efe30c7e0b6f4cc69c8ed2d19c16ea91.html)
4. [SAP Help - Transfer Order](https://help.sap.com/docs/sap_s4hana_on-premise/b2dee5e83e2446149294f9860a7c08f0/e15bbb536b13b44ce10000000a174cb4.html)
5. [SAP Help - Documentary Batches in Warehouse Management (LT12)](https://help.sap.com/docs/SAP_ERP/3db8848948314edeabbea684714e1055/54ffb753128eb44ce10000000a174cb4.html)
6. [SAP Learning - Explaining Warehouse Processing](https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/explaining-warehouse-processing_ca153b10-96ad-4637-8845-8ad0e51a9091)
7. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

SAP, SAP ERP, SAP S/4HANA a SAP Fiori sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislý vzdelávací materiál nie je sponzorovaný ani schválený SAP.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ Hlavný modul](SAP_WM_Warehouse_Management.md) | [SAP Moduly Lab](../README.md)
