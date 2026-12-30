# 🧪 SAP CO - Controlling: Praktické cvičenia

Praktický pracovný zošit k modulu **SAP CO (Controlling)**. Precvičíte si riadenie nákladov, strediská, interné zákazky, kalkuláciu výrobku a príspevok na krytie. Pracovné úlohy používajú model výrobného podniku a rozlišujú náklady, alokácie, plány, záväzky a skutočnosť. Nadväzuje na [hlavný materiál SAP CO](SAP_CO_Controlling.md) a používa výlučne testovací podnik **MODULY LAB**.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Všetky hodnoty, kódy a identifikátory sú testovacie. Nezapisujte nič do produkcie ani do cudzieho systému. V oprávnenom školskom klientovi vykonajte len činnosti povolené lektorom. Nespúšťajte skutočné alokačné, kalkulačné ani zúčtovacie behy. Všetky sumy sú modelové, bez DPH. Alokačné sadzby, režijné prirážky a objekty nepredstavujú odporúčanú produkčnú konfiguráciu. V S/4HANA sú primárne i sekundárne nákladové druhy integrované do účtov hlavnej knihy. Ak nemáte prístup alebo potrebnú rolu, splňte úlohu offline. Nevkladajte skutočné firemné, bankové, osobné ani mzdové údaje do výukových systémov, screenshotov alebo GitHubu. SAP účet ani samotné SAP GUI nezabezpečujú licenciu a prístup do ERP.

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
| Mandant / controllingový okruh | 100 / A000 |
| Účtovný okruh / závod | 1000 / 1100 |
| Mena | EUR |
| Strediská | CC-PROD, CC-ADMIN, CC-SERVICE |
| Výkon | MACH-H (strojová hodina) |
| Výrobok | FG-100 (bicykel) |
| Zákazka | IO-100, interný projekt opravy |
| Obdobie | 01 v modelovom roku |

Všetky objekty sú tréningové označenia. Ak v systéme neexistujú, vypracujte výpočet offline.

## I. 🔎 Orientácia a čítanie dát

### 🧭 Cvičenie 1 - Controllingový okruh a organizačné jednotky

**Cieľ:** Rozlíšiť controllingový a účtovný okruh a závod.

**Predpoklady:** 🟢 Zobrazenie. Spoločná orientácia zo SAP PP; prístup len na zobrazenie.

1. V učebnom klientovi KS03 otvorte pridelené stredisko, nie vymyslený kód.
2. Poznačte okruh, platnosť a účtovný okruh. Offline použite CC-PROD, A000, 1000, 1100.
3. Vysvetlite prepojenie nákladov FI a CO.

**Očakávaný výstup:** Mapa organizačných jednotiek.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A000 je controllingový okruh, 1000 účtovný okruh, 1100 závod. CC-PROD je nákladové stredisko; FI zachytáva finančný doklad, CO jeho manažérske priradenie.

</details>

### 🔎 Cvičenie 2 - Mapa transakcií a Fiori rozhrania

**Cieľ:** Vybrať bezpečný spôsob kontroly nákladov.

**Predpoklady:** 🟢 Zobrazenie. SAP GUI alebo Fiori, prípadne offline karta.

1. Priraďte KS03 ku kmeňovým dátam, KSB1 ku skutočným položkám a CK13N ku kalkulácii.
2. V Fiori Apps Reference Library overte vhodné názvy aplikácií podľa svojej edície a roly, napríklad pre náklady strediska; nepredpokladajte zhodný kód.
3. Zapíšte pre každú možnosť, či ide o zobrazenie alebo zmenu.

**Očakávaný výstup:** Tri správne klasické transakcie a záznam dostupnosti alebo offline.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

KS03 je zobrazenie strediska; KSB1 skutočné položky strediska; CK13N zobrazenie kalkulácie materiálu. V Public Edition vyberte sprístupnenú Fiori aplikáciu podľa rozsahu.

</details>

### 📑 Cvičenie 3 - Skutočné položky strediska

**Cieľ:** Odsúhlasiť podkladové položky.

**Predpoklady:** 🟢 Zobrazenie. Pridelené údaje KSB1 alebo offline tabuľka.

1. Vyberte obdobie 01 a CC-PROD.
2. Modelové doklady: materiál 420, servis 250, energia 130 a dobropis -50 EUR.
3. Zoskupte kladné náklady a dobropis; vyhľadajte doklady, len ak máte oprávnenie.

**Očakávaný výstup:** Súčet 750 EUR a identifikované dobropisy.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

420 + 250 + 130 - 50 = 750 EUR. Kladné náklady 800, zníženie 50. Dobropis neodpočítavajte druhý raz.

</details>

### 🧾 Cvičenie 4 - Priradenie nákladov k objektom

**Cieľ:** Rozlíšiť nákladový druh a nákladový objekt.

**Predpoklady:** 🟠 Simulácia. Modelové doklady 500, 300, 180 EUR.

1. Servis stroja 500 priraďte CC-PROD; výdavok na kanceláriu 300 CC-ADMIN; opravu 180 IO-100.
2. Určte, čo vyjadruje účet nákladu a čo objekt priradenia.
3. Zoraďte sumy podľa objektu; skontrolujte celok.

**Očakávaný výstup:** 980 EUR, bez zamieňania objektu s účtom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

500 + 300 + 180 = 980 EUR. Účet vysvetľuje povahu nákladu, objekt organizačnú/procesnú zodpovednosť; interná zákazka sa podľa nastavení môže zúčtovať ďalej.

</details>

## II. 🧮 Procesy a modelové výpočty

### 📊 Cvičenie 5 - Plán verzus skutočnosť

**Cieľ:** Vyčísliť odchýlku a interpretovať ju.

**Predpoklady:** 🟠 Simulácia. Rozpočet modelu 12 000 EUR, skutočné náklady 13 200 EUR.

1. Vypočítajte rozdiel a percento vzhľadom na plán.
2. Označte nákladovú odchýlku ako priaznivú/nepriaznivú.
3. Navrhnite dve otázky pre analýzu ceny, množstva a rozsahu.

**Očakávaný výstup:** 1 200 EUR, 10 % nad plánom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

13 200 - 12 000 = 1 200; 1 200 / 12 000 = 10 %. Vyššie náklady treba skúmať pri rovnakom rozsahu, nie automaticky odsúdiť.

</details>

### ⏱️ Cvičenie 6 - Sadzba strojovej hodiny

**Cieľ:** Prepočítať náklady na jednotku výkonu.

**Predpoklady:** 🟠 Simulácia. Plán 7 200 EUR/240 h, skutočnosť 7 480 EUR/220 h.

1. Vypočítajte plánovanú a modelovú skutočnú jednotkovú cenu.
2. Porovnajte ich v EUR a percentách.
3. Uveďte, prečo nižšie využitie kapacity môže zvýšiť sadzbu.

**Očakávaný výstup:** 30 EUR/h oproti 34 EUR/h.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

7 200 / 240 = 30; 7 480 / 220 = 34. Rozdiel +4 EUR/h, +13,33 %. Ide o modelový výpočet, nie automaticky systémovú cenu.

</details>

### 🔁 Cvičenie 7 - Priama alokácia výkonu

**Cieľ:** Prepojiť servisný výkon a prijímateľa.

**Predpoklady:** 🟠 Simulácia. 12 h MACH-H, plánovaná sadzba 30 EUR/h.

1. Určte odosielateľa CC-SERVICE a prijímateľa IO-100.
2. Vynásobte hodiny sadzbou; načrtnite záporný a kladný riadok.
3. Overte nulovú zmenu celku podniku.

**Očakávaný výstup:** 360 EUR alokovaných na internú zákazku.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

12 × 30 = 360; odosielateľ -360, prijímateľ +360, netto 0. Pôvodný náklad nezapočítajte druhý raz.

</details>

### 🧮 Cvičenie 8 - Rozdelenie spoločného nákladu

**Cieľ:** Rozvrhnúť náklad podľa podielov.

**Predpoklady:** 🟠 Simulácia. 1 500 EUR spoločných nákladov; 60 % a 40 %.

1. Zvoľte CC-ADMIN ako odosielateľa a dve prijímajúce strediská.
2. Vypočítajte prevody 60/40 %; zachovajte pôvodnú povahu nákladu v modeli rozdelenia.
3. Porovnajte súčet prijímateľov a zostatok odosielateľa.

**Očakávaný výstup:** 900 + 600 = 1 500 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

1 500 × 0,6 = 900 a ×0,4 = 600. V modeli bez zvyšných položiek je zostatok odosielateľa nula.

</details>

### 🏢 Cvičenie 9 - Zúčtovanie režijnej energie podľa plochy

**Cieľ:** Rozlíšiť alokáciu režijných nákladov od rozdelenia podľa pôvodného účtu.

**Predpoklady:** 🟠 Simulácia. Energia 2 400 EUR; 1 000, 500 a 500 m².

1. Určte celkovú plochu a tri podiely.
2. Priraďte sumy podľa m² a zobrazte ich samostatne ako model posúdenia (assessment).
3. Vysvetlite rozdiel oproti predchádzajúcemu rozdeleniu: druhotný alokačný účet verzus pôvodný účet.

**Očakávaný výstup:** 1 200, 600, 600 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

2 000 m², sadzba 1,20 EUR/m². Súčet 2 400 EUR. S/4HANA pracuje s typmi účtov hlavnej knihy vrátane druhotných nákladov.

</details>

### 🏭 Cvičenie 10 - Fixné režijné náklady na výrobok

**Cieľ:** Vyčísliť vplyv objemu výroby.

**Predpoklady:** 🟠 Simulácia. Fixná modelová réžia 1 200 EUR; 60 kusov, alternatíva 40.

1. Vypočítajte režijnú sadzbu na kus pri 60 a 40 kusoch.
2. Porovnajte rozdiel.
3. Objasnite, prečo výsledok neznamená automaticky zmenu skutočných celkových fixných nákladov.

**Očakávaný výstup:** 20 EUR/kus a 30 EUR/kus.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

1 200 / 60 = 20; /40 = 30. Fixný modelový celok ostáva 1 200.

</details>

### 💰 Cvičenie 11 - Rozpočet internej zákazky

**Cieľ:** Rozlíšiť čerpanie a záväzky.

**Predpoklady:** 🟠 Simulácia. IO-100: rozpočet 5 000, skutočnosť 3 100, záväzky 1 000 EUR.

1. Spočítajte modelovo už využitý rozpočet vrátane otvorených záväzkov.
2. Vypočítajte voľný rozpočet.
3. Zvážte nový záväzok 1 200 EUR bez uloženia v systéme.

**Očakávaný výstup:** 900 EUR k dispozícii; nový záväzok presahuje o 300 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

5 000 - 3 100 - 1 000 = 900. Kontrola dostupnosti závisí od nastavení, tolerancií a relevantných záväzkov.

</details>

### 🚲 Cvičenie 12 - Zobrazenie a výpočet kalkulácie výrobku

**Cieľ:** Spojiť komponenty a výrobný postup.

**Predpoklady:** 🟢 Zobrazenie. FG-100, CK13N ak existuje; offline dávka 50 ks.

1. Modelový kusovník: 2 × 12 + 4 × 0,50 + 1 × 4 EUR. Vypočítajte materiál.
2. Výroba: 20 min príprava dávky + 6 min/kus, 30 EUR/h; režijná prirážka 10 % modelovej práce.
3. V CK13N len porovnajte dostupnú testovaciu kalkuláciu, bez zmeny alebo uvoľnenia ceny.

**Očakávaný výstup:** Kalkulácia 1 676 EUR/dávka, 33,52 EUR/kus.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Materiál 30 × 50=1 500; čas 320 min = 5,333 h; práca 160; réžia 16; celkom 1 676, na kus 33,52.

</details>

## III. 🧩 Integrovaný proces a kontrola výsledkov

### 📉 Cvičenie 13 - Odchýlka výrobnej kalkulácie

**Cieľ:** Správne porovnať náklady na rovnakom objeme.

**Predpoklady:** 🟠 Simulácia. 50 ks, plán 1 676, skutočnosť 1 800 EUR.

1. Porovnajte súčet a jednotkovú cenu.
2. Vypočítajte odchýlku v EUR a percentách.
3. Uveďte možné príčiny (napr. vyšší čas alebo spotreba).

**Očakávaný výstup:** 124 EUR, približne 7,40 % nad plánom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

1 800-1 676=124; 124/1 676=7,3986 %. Skutočnosť 36 EUR/kus oproti 33,52. Bez ďalších dát neurčíte presnú príčinu.

</details>

### 📈 Cvičenie 14 - Príspevok na krytie

**Cieľ:** Vyhodnotiť variabilný náklad a fixné náklady.

**Predpoklady:** 🟠 Simulácia. 50 ks × 55 EUR; variabilný náklad 30/kus; fixný náklad 500 EUR.

1. Vypočítajte tržby, variabilné náklady a príspevok.
2. Vyjadrite mieru príspevku k tržbám.
3. Odpočítajte fixné náklady a odlíšte výsledok modelu od účtovného zisku.

**Očakávaný výstup:** Tržby 2 750, príspevok 1 250 (45,45 %), zostatok 750 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

2 750 - 1 500 = 1 250; /2 750 = 45,45 %; -500 = 750. Nejde o kompletný výsledok hospodárenia.

</details>

### 🧩 Cvičenie 15 - Integrovaná kontrola zúčtovania zákazky

**Cieľ:** Nakresliť tok FI, CO, PP bez spustenia reálneho zúčtovania.

**Predpoklady:** 🟠 Simulácia. IO-100 4 200 EUR; model 60/40 %.

1. Navrhnite dve hypotetické prijímacie strediská a pravidlo 60/40.
2. Odsúhlaste 4 200 EUR so zdrojovými FI položkami, potom simulujte rozdelenie.
3. Zostavte kontrolu nulového zostatku pri plnom zúčtovaní v papierovom modeli; nevykonávajte reálny beh.

**Očakávaný výstup:** 2 520 a 1 680 EUR, zostatok 0 podľa predpokladov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

4 200 × 0,6 = 2 520; ×0,4 = 1 680. Súčet 4 200. V skutočnom systéme zúčtovanie závisí od profilu, pravidla, obdobia a typu objektu.

</details>

### ✅ Cvičenie 16 - Kontrola výsledkov a oprávnení

**Cieľ:** Auditovať model bez neplánovaných zásahov.

**Predpoklady:** 🟠 Simulácia. Výstupy úloh 3 až 15.

1. Zostavte checklist období, meny, alokácií, záväzkov a zdrojových dokladov.
2. Rozlíšte účtovníka, controllera a správcu; kto smie prezerať, navrhovať a schvaľovať?
3. Vypočítajte kontrolný rozdiel alokácie 4 200 - (2 520 + 1 680), potom popíšte reakciu na nenulový rozdiel.

**Očakávaný výstup:** Nulová odchýlka v modeli, kontrolná matica, žiadna produkčná operácia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Rozdiel 0. Pri odchýlke overte zaokrúhľovanie, obdobie, neúplné položky a pravidlá; nikdy neopravujte produkciu počas cvičenia.

</details>

## ✅ Kontrolný zoznam pred odovzdaním

- [ ] Nesčítavajte plán so skutočnosťou; porovnajte rovnaké obdobie, menu a rozsah.
- [ ] Alokácie musia zachovať celkovú sumu a nesmú zdvojiť pôvodné náklady.
- [ ] Rozlišujte náklad, záväzok, rozpočet, variabilný náklad a predajnú cenu.
- [ ] Nepreukazujte fiktívny systémový zápis; výsledok offline označte ako model.
- [ ] Nevykonal som neautorizovaný zápis ani nevložil dôverné údaje do verejného repozitára.
- [ ] Odlišujem modelový výpočet od skutočne overeného výsledku systému a odlíšil som edície.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Help - Cost Center Actual Line Items (KSB1, KSB1N)](https://help.sap.com/docs/SAP_ERP/b42281c1645049a4b07c0ab25ec8b899/393d0af19a65491db36b6465494dd068.html)
2. [SAP Help - Display Cost Center (KS03)](https://help.sap.com/saphelp_ssb/helpdata/en/07/7e69525f086e2de10000000a44176d/content.htm?no_cache=true)
3. [SAP Help - Display Material Cost Estimate (CK13N)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/c896d7531a4d414de10000000a174cb4.html)
4. [SAP Learning - Cost Center and Internal Order Accounting, Managing Master Data](https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-s-4hana/managing-master-data-2)
5. [SAP Learning - Cost Center and Internal Order Accounting](https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-s-4hana)
6. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)
7. [SAP Learning - výukové systémy](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems)

SAP a SAP S/4HANA sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislý výukový materiál, nie oficiálne ani certifikačné stanovisko SAP. Vzory sú vlastné zjednodušené scenáre; nenahrádzajú schválené podnikové, účtovné ani právne postupy.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP CO](SAP_CO_Controlling.md) | [SAP Moduly Lab](../README.md)

