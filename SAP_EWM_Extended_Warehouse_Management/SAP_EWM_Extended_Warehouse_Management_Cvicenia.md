# 🧪 SAP EWM - Extended Warehouse Management: Praktické cvičenia

Pracovný zošit k rozšírenému riadeniu skladu SAP EWM. Precvičíte dokumentový tok príjmu, interného presunu a expedície, skladové úlohy a objednávky, manipulačné jednotky, kontrolu dostupnosti aj integračné odchýlky. Klasický WM, EWM (embedded alebo decentralizovaný) a skladové funkcie SAP S/4HANA Public Edition nepovažujte za totožné. Nadväzuje na [hlavný materiál](SAP_EWM_Extended_Warehouse_Management.md) a [spoločný úvod SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md).

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Skladové úlohy, pohyby, inventúrne korekcie a správy dodávok, ktoré menia stav, vykonajte len v pridelenom neprodukčnom klientovi po výslovnom schválení lektora; tento zošit ponúka pri každej takej úlohe plnohodnotnú offline simuláciu. Monitor aj transakcie správy dodávok umožňujú zápis, preto pri čítacích úlohách nepoužívajte tlačidlá zmien ani potvrdení. Všetky hodnoty sú testovacie. Účet SAP neposkytuje automaticky prístup do ECC ani S/4HANA; tento repozitár neobsahuje licencie, heslá ani ERP server.

## 🧭 Ako pracovať s cvičeniami

| Režim | Čo robíte |
|---|---|
| 🟢 Zobrazenie | Prezeráte iba pridelené testovacie údaje a dodržiavate oprávnenia. |
| 🟠 Simulácia | Výpočet, modelová obrazovka, papier alebo tabuľka bez zásahu do ERP. |
| 🔵 Testovací zápis | Iba výslovne povolený zápis v pridelenom neprodukčnom systéme; inak simulácia. |

**Odovzdanie:** pri každej úlohe zaznamenajte prostredie a režim, vstupy, zvolený nástroj, výsledok a prípadnú odchýlku. Nezverejňujte interné identifikátory, osobné údaje, logy ani prihlasovacie údaje. Všetky kontrolné výsledky sú modelové, nie záznamy zo živého SAP.

## 📋 Spoločný testovací scenár

Modelový sklad EWM W110, závod 1100, sklad hotových výrobkov FG01, testovací výrobok FG-100 v ks, hmotnosť 10 kg/ks. Fiktívne pozície GR-01 (príjem), A-01 a A-02 (sklad), ST-01 (expedícia). Nie sú garantovanými údajmi žiadneho IDES.

| Pozícia | Počiatočný stav FG-100 | Maximálna zásoba v tomto príklade |
|---|---:|---:|
| A-01 | 40 ks | 80 ks |
| A-02 | 20 ks | 60 ks |
| GR-01 | 0 ks | 100 ks |
| ST-01 | 0 ks | 70 ks |

| Doklad | Modelové množstvo |
|---|---:|
| Prichádzajúca dodávka IN-110 | 70 ks; dorazilo 65 ks |
| Odchádzajúca požiadavka OUT-110 | 55 ks |
| Bezpečnostná rezerva | 10 ks vo voľnej zásobe |

Predpoklad modelu: žiadne ďalšie pohyby, prijaté kusy sú po kontrole voľné pre výdaj, rezervu vyhodnocujeme oddelene od zásoby kvality. Skutočné EWM stratégie a skladové kapacity závisia od typu zásob, produktu, HU, obmedzení a konfigurácie.

## I. 🖥️ Orientácia a čítanie dát

### 🧭 Cvičenie 1 - Výber výukového skladu a verzie

**Cieľ:** Odlíšiť WM, EWM a MM-IM; zvoliť vhodný školský systém.

**Predpoklady:** Úvod SAP PP a hlavný EWM materiál. 🟠

1. Navrhnite systém na sledovanie množstva v sklade FG01 a systém na riadenie konkrétnej pozície A-01.
2. Zaznamenajte, či je školská inštancia embedded EWM, decentralizovaný EWM alebo iné skladové riešenie.
3. Vysvetlite prečo Public Edition Trial nemusí poskytovať všetky klasické `SCWM` funkcie.

**Očakávaný výstup:** Rozhodovacia tabuľka.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

MM-IM eviduje zásoby/pohyby na skladovej a organizačnej úrovni. EWM riadi fyzické skladové procesy; klasické WM používa odlišnú architektúru a doklady. Dostupnosť transakcií sa overí podľa nasadenia a roly, nie podľa samotného prístupu k SAP.

</details>

### ⌨️ Cvičenie 2 - Transakcie a procesy v sklade

**Cieľ:** Rozlíšiť monitor, inbound a outbound spracovanie.

**Predpoklady:** Oficiálna dokumentácia alebo povolený LAB. 🟢/🟠

1. Priraďte zobrazenie skladových úloh a pozícií, kontrolu príjmovej dodávky a kontrolu odchádzajúcej skladovej dodávky.
2. V povolenom klientovi identifikujte pridelené obrazovky. Mená položiek sa líšia podľa verzie; použite iba čítacie kroky.
3. Nakreslite nástroje do procesu príjem → uskladnenie → vychystanie → expedícia.

**Očakávaný výstup:** Tri nástroje a procesná mapa.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`/SCWM/MON` Warehouse Management Monitor; `/SCWM/PRDI` Maintain Inbound Delivery; `/SCWM/PRDO` Maintain Outbound Delivery Order. Všetky môžu poskytovať aj akcie; pri orientácii iba zobrazujte. Fiori aplikácia nie je automaticky ten istý kód.

</details>

### 🏬 Cvičenie 3 - Organizačné úrovne a pozície

**Cieľ:** Rozlíšiť závod, skladovú jednotku, EWM warehouse a konkrétnu pozíciu.

**Predpoklady:** Model W110, FG01 a A-01/A-02. 🟠

1. Nakreslite priečinky závod 1100, FG01 a warehouse W110 v príslušnom mapovaní, potom pozície.
2. Rozhodnite, či údaj 60 ks na úrovni FG01 stačí na vychystanie z A-01.
3. Určte množstvo a hmotnosť na jednotlivých pozíciách pred príjmom.

**Očakávaný výstup:** Mapa organizačných úrovní a súčet.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A-01 má 40 ks = 400 kg; A-02 má 20 ks = 200 kg, spolu 60 ks = **600 kg**. Celkový údaj sám nenahrádza informáciu o fyzickej pozícii, type zásoby ani rezerváciách. Skutočné mapovanie FG01 na EWM sa overuje podľa konfigurácie.

</details>

### 📦 Cvičenie 4 - Monitor zásob a stavov /SCWM/MON

**Cieľ:** Kontrolovať skladové zásoby bez potvrdenia alebo presunu.

**Predpoklady:** Povolený monitor s prideleným skladom, inak spoločný scenár. 🟢/🟠

1. Zobrazte existujúci testovací produkt a zistite pozície a druhy zásob.
2. Zostavte kontrolnú tabuľku množstiev počiatočného stavu a označte voľné miesto.
3. Vysvetlite prečo nie je každá zásoba automaticky vychystateľná.

**Očakávaný výstup:** Dve skladové pozície, súčty a obmedzenia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Voľná kapacita A-01 = 80-40 = 40 ks; A-02 = 60-20 = 40 ks, spolu **80 ks**. Číslo je model pre rovnaký FG-100; pri reálnom sklade závisí kapacita aj od typu zásoby, obalu, rozmerov, blokovania a pravidiel.

</details>

### 📄 Cvičenie 5 - Kontrola prichádzajúcej dodávky /SCWM/PRDI

**Cieľ:** Rozpoznať objednané a skutočne prijaté množstvo.

**Predpoklady:** IN-110 plán 70 ks, fyzicky 65. 🟢/🟠

1. V povolenom EWM zobrazte existujúcu inbound delivery a zaznačte pridelenú referenciu, stav a množstvo. Bez systému použite IN-110.
2. Vypočítajte rozdiel a plnenie v percentách.
3. Označte, či ide o potvrdený nedostatok, alebo zatiaľ len fyzické zistenie.

**Očakávaný výstup:** Porovnanie plánu a príjmu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Rozdiel **-5 ks**, plnenie 65/70 ×100 = **92,86 %**. Rozdiel sa rieši kontrolou, schváleným postupom a príslušnými výnimkami, nie automatickým prepisom. Dokladový stav a fyzické zistenie sú rôzne informácie.

</details>

## II. 🧩 Praktické procesy a výpočty

### 🏗️ Cvičenie 6 - Uskladnenie a kapacitné obmedzenia

**Cieľ:** Rozmiestniť prijaté množstvo bez prekročenia pozícií.

**Predpoklady:** Prijatých 65 ks modelovo umiestnených na GR-01. 🟠

1. Navrhnite rozdelenie 65 ks z GR-01 na A-01 a A-02, najskôr s plným využitím A-01.
2. Vypočítajte výsledné množstvá a zostávajúcu kapacitu.
3. Navrhnite variant pre neskorší príjem 16 ks.

**Očakávaný výstup:** Dve úlohy uskladnenia a bilancia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A-01: presun 40, výsledok **80 ks**. A-02: presun 25, výsledok **45 ks**; ostáva 15 ks kapacity. GR-01 je 0 po ukončení. Ďalších 16 ks sa nezmestí o 1 ks, potrebný alternatívny povolený bin alebo iné rozhodnutie. Celkovo 125 ks, fyzický presun množstvo nemení.

</details>

### 🧩 Cvičenie 7 - Warehouse Task a Warehouse Order

**Cieľ:** Rozlíšiť jednotlivú skladovú úlohu a skupinu práce.

**Predpoklady:** Dve navrhnuté úlohy z predošlého cvičenia; čas 15 a 12 min. 🟠

1. Navrhnite tabuľku WT-01 (40 ks) a WT-02 (25 ks) so zdrojom a cieľom.
2. Zoskupte ich do modelovej WO-01 a vypočítajte jej čas.
3. Posúďte, či sa objednávka práce zmestí do 30 min vyhradeného zdroja.

**Očakávaný výstup:** Dva modelové WT a jeden WO.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

WT opisuje konkrétnu skladovú činnosť, WO zoskupuje úlohy do pracovného balíka. **15+12=27 min**, rezerva 3 min. V živom EWM závisí zoskupenie od pravidiel, typu úlohy, zdroja a konfigurácie.

</details>

### 📦 Cvičenie 8 - Handling Unit a hmotnosť

**Cieľ:** Vypočítať počet manipulačných jednotiek pri balení.

**Predpoklady:** Model: HU max. 15 ks FG-100, netto 10 kg/ks, obal 12 kg/HU, jedna plná HU povoľuje 170 kg brutto. 🟠

1. Rozdeľte 65 ks do najmenšieho počtu HU.
2. Vypočítajte netto na všetkých kusoch, brutto vrátane obalov a kontrolu limitu plnej HU.
3. Zapíšte poslednú čiastočne naplnenú HU, bez použitia reálnych štítkov.

**Očakávaný výstup:** Počet HU, rozdelenie množstiev a hmotnosť.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Päť HU: 15+15+15+15+5 = 65. Netto 650 kg, obaly 5×12=60 kg, brutto **710 kg**. Plná HU = 150+12 = 162 kg, pod limitom 170. Skutočné balenie má aj rozmery, špecifikáciu, pravidlá manipulácie, bezpečnostný limit a identifikáciu.

</details>

### 📋 Cvičenie 9 - Plánovanie vychystania /SCWM/PRDO

**Cieľ:** Vytvoriť model výdaja z dostupných pozícií a rezervy.

**Predpoklady:** OUT-110 55 ks, stav A-01=80, A-02=45 po uskladnení. 🟢/🟠

1. V povolenom EWM zobrazte pridelený outbound delivery order a jeho stav cez `/SCWM/PRDO`; nespúšťajte vytváranie alebo účtovanie.
2. Vyberte offline zdroj vychystania 55 ks z A-01 a prepočítajte pozície.
3. Overte zostávajúcu voľnú zásobu po odchode tovaru a rezervu 10 ks.

**Očakávaný výstup:** Zoznam modelových presunov a kontrola rezervy.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Presun 55 A-01 → ST-01: A-01=25, A-02=45, ST-01=55. Celkovo stále 125 ks. Po modelovom výdaji ST-01=0, sklad celkom **70 ks**, nad rezervou o 60 ks. Vyhodnoťte reálne stratégie a typ zásob, nie ľubovoľné pravidlo FIFO bez konfigurácie.

</details>

### 🔍 Cvičenie 10 - Výnimka pri vychystaní

**Cieľ:** Rozlíšiť plánovanú a skutočne vychystanú položku.

**Predpoklady:** Model: výdajných 55 ks, operátor fyzicky našiel 52, rozdiel 3. 🟠

1. Spočítajte nesplnené množstvo a percentuálne vychystanie.
2. Navrhnite kontrolu pozície, typu zásoby, evidencie a prideleného dokladu.
3. Navrhnite dve schválené možnosti pracovného postupu, bez simulácie účtovania rozdielu v SAP.

**Očakávaný výstup:** Výnimkový protokol.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Rozdiel 3 ks, vychystaných **94,55 %**. Najprv kontrola a nahlásenie, potom podľa rozhodnutia povolené doplnenie z inej pozície alebo schválená úprava dodávky. Nikdy automaticky nepotvrďte 55, ak fyzicky evidujete 52.

</details>

### ⏱️ Cvičenie 11 - Monitoring výkonu skladu

**Cieľ:** Počítať podiel otvorených úloh a porovnať objem a čas.

**Predpoklady:** Model: 25 WT, uzavretých 20, otvorených 5; z otvorených 2 po termíne. 🟢/🟠

1. V čítacom `/SCWM/MON` vyhľadajte pridelené WT alebo použite modelové počty.
2. Vypočítajte percento dokončenia a podiel oneskorených z otvorených.
3. Rozlíšte, prečo samotný počet úloh neudáva spracované kusy.

**Očakávaný výstup:** Ukazovatele a definície.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Dokončených 20/25 = **80 %**. Z otvorených oneskorených 2/5 = **40 %**; zo všetkých 2/25 = 8 %. Vždy uveďte menovateľ. Úlohy môžu mať odlišné množstvá, časy a typy práce.

</details>

## III. 🧪 Integrované cvičenia a kontrola výsledkov

### 🧮 Cvičenie 12 - Fyzická inventúra a rozdiel

**Cieľ:** Vypočítať rozdiel skladovej pozície, navrhnúť schválený postup.

**Predpoklady:** Po modelovom výdaji stav A-01=25 ks, A-02=45 ks; fyzicky A-01=24, A-02=45. 🟠

1. Zostavte inventúrny list pre dve pozície.
2. Vypočítajte rozdiel podľa pozície aj celku.
3. Pripravte návrh dvojitej kontroly a eskalácie pred prípadnou korekciou.

**Očakávaný výstup:** Inventúrne rozdiely.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A-01 **-1 ks**, A-02 0, fyzicky 69 namiesto 70, súhrnný rozdiel -1. Pred schválením zaúčtovania preveriť správnu pozíciu/typ zásoby, otvorené presuny, časový rez a opakované počítanie. Žiadne cvičenie nevyžaduje zmenu údajov.

</details>

### 🔄 Cvičenie 13 - Zladenie EWM a ERP MM-IM

**Cieľ:** Zistiť rozdiel medzi fyzickým stavom a systémovým množstvom.

**Predpoklady:** Model: EWM dostupná fyzická zásoba 70 ks po výdaji, ERP vykazuje 125 ks; odchod OUT-110 55 ks, stav integrácie neznámy. 🟠

1. Vypočítajte rozdiel oboch systémov.
2. Identifikujte relevantný outbound doklad a časový rez, ktorý treba porovnať.
3. Vysvetlite, prečo si nemôžete z rozdielu domyslieť koreňovú príčinu ani zaúčtovať pohyb druhýkrát.

**Očakávaný výstup:** Protokol reconciliácie.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

125-70 = **55 ks**, rovná sa modelovej expedícii. Mohlo dôjsť k odlišným časom, neukončenému dokladu alebo oneskorenej integrácii; príčina nie je potvrdená. Overte stav dokladov a integračný tok s vlastníkmi. Neopakujte účtovanie naslepo.

</details>

### 🚚 Cvičenie 14 - Koordinácia EWM a TM pri nakládke

**Cieľ:** Prepojiť vychystanie, staging a časové okno vozidla.

**Predpoklady:** Model: nakládka 55 ks, priemer 2,5 min/10 ks po pripravení, navyše 8 min príprava; okno 10:00-10:30. 🟠

1. Vypočítajte čas nakládky lineárnym modelom bez zaokrúhľovania dávok.
2. Označte rezervu v okne a zmenu pri 10 min oneskorenej pripravenosti.
3. Vysvetlite rolu EWM a TM bez tvrdenia, že každé nasadenie má ASR.

**Očakávaný výstup:** Dve možné časové osi.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

55/10×2,5 = 13,75 min práce + 8 = **21,75 min**. Rezerva v okne 8,25 min; pri oneskorení 10 min koniec 10:31:45, teda 1,75 min po okne. EWM rieši skladové spracovanie, TM dopravu; integrácia a Advanced Shipping and Receiving závisia od konfigurácie.

</details>

### ✅ Cvičenie 15 - Integrovaný proces od príjmu po výdaj

**Cieľ:** Preukázať konzistentný dokumentový a množstevný tok.

**Predpoklady:** Celý spoločný scenár. 🟠

1. Nakreslite dokumentový tok inbound → uskladnenie WT/WO → outbound → vychystanie/staging → výdaj.
2. Spočítajte zásobu po každom fyzickom kroku a množstvo v jednotlivých pozíciách.
3. Identifikujte odchýlky príjmu, dostupnosť pre výdaj a hranice riešenia pri nesúlade integrácie.

**Očakávaný výstup:** Jedna kontrolná tabuľka s výsledkom a výnimkami.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Začiatok 60 ks. Fyzicky dorazilo 65, po modelovom prijatí 125; uskladnenie a vychystanie len presúvajú; výdaj 55 znižuje celok na **70 ks**. Plán príjmu 70 vs 65 = -5; rezerva 10 splnená pri voľnej zásobe. Dokladový stav, potvrdenie a ERP evidencia musia byť samostatne overené. Nevymýšľajte čísla skutočných SAP dokladov.

</details>

## ✅ Kontrolný zoznam

- [ ] Overený sklad, produkt, pozícia, jednotky a režim
- [ ] Inbound a outbound dokumenty sledované oddelene
- [ ] Rozlíšené Warehouse Task, Warehouse Order a Handling Unit
- [ ] Bilancia kusov a hmotnosti sedí; interný presun nemení celkový stav
- [ ] Skontrolované fyzické množstvo aj dokladové stavy a výnimky
- [ ] Žiadny zápis mimo schváleného školského rozsahu

## 📚 Oficiálne zdroje SAP

1. [SAP Learning - Introducing SAP S/4HANA Extended Warehouse Management](https://learning.sap.com/courses/exploring-business-processes-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/introducing-sap-s4-hana-extended-warehouse-management)
2. [SAP Learning - Using the Warehouse Management Monitor](https://learning.sap.com/courses/exploring-business-processes-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/using-the-warehouse-management-monitor)
3. [SAP Learning - Using Monitoring and Analytical Functions (/SCWM/MON)](https://learning.sap.com/courses/advanced-customizing-in-sap-s-4hana-ewm/using-monitoring-and-analytical-functions)
4. [SAP Help - EWM Common Expressions (/SCWM/PRDI, /SCWM/PRDO)](https://help.sap.com/docs/SUPPORT_CONTENT/sewm/3354622407.html?locale=en-US)
5. [SAP Help - Display EWM Outbound Delivery Order (/SCWM/PRDO)](https://help.sap.com/docs/s4hana-cloud-best-practices/sap-ewm-integration-delivery-based-production-integration-2vm-au/display-ewm-outbound-delivery-order-in-sap-ewm?locale=en-US&state=PRODUCTION&version=2608)
6. [SAP Learning - Processing Goods Receipt](https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/processing-goods-receipt)
7. [SAP Learning - Outlining the Basics of SAP EWM](https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/outlining-the-basics-of-sap-ewm)
8. [SAP Learning - Creating Warehouse Tasks for Putaway](https://learning.sap.com/courses/exploring-business-processes-for-supply-chain-execution-in-sap-s-4hana-cloud-private-edition/creating-warehouse-tasks-for-putaway)
9. [SAP Learning - Picking Outbound Deliveries with EWM](https://learning.sap.com/courses/configuring-delivery-processing-in-sap-s-4hana-sales/picking-outbound-deliveries-with-ewm_c0acdf26-66cc-4d3e-ac87-36f6e90bf1d8)
10. [SAP Learning - Analyzing S/4HANA Cloud Public Edition Warehouse Management](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-warehouse-management/understanding-sap-s-4hana-cloud-public-edition-warehouse-management_ff02ecf3-9fe0-499d-b96d-8cc0f7f66900)
11. [SAP Learning - Performing Ad Hoc Movements and Replenishment](https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/performing-ad-hoc-movements-and-replenishment)

SAP, SAP ERP, SAP S/4HANA a SAP Fiori sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislé výukové podklady, nie oficiálny certifikačný materiál.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ Hlavný materiál](SAP_EWM_Extended_Warehouse_Management.md) | [SAP Moduly Lab](../README.md)
