# 🧪 SAP PS - Project System: Praktické cvičenia

Praktický pracovný zošit k modulu **SAP PS (Project System)** pre začiatočníkov aj študentov, ktorí si chcú precvičiť štruktúrovanie podnikového projektu, časové závislosti, náklady, rozpočet, záväzky a kontrolu uzatvorenia. Nadväzuje na [hlavný materiál SAP PS](SAP_PS_Project_System.md) a ponúka praktické úlohy od orientácie po integrovaný podnikový prípad.

SAP PS pracuje s projektovou definíciou, prvkami WBS (Work Breakdown Structure), sieťami a aktivitami. Na praktickom modeli modernizácie výrobného pracoviska ukážeme, čo plánujeme, kto nesie zodpovednosť, ako sledujeme termíny a kde vznikajú účtovné objekty. Cloudové Enterprise Projects v S/4HANA Public Edition používajú odlišné aplikácie, scope a roly; nejde o bezpodmienečnú náhradu klasických transakcií.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Všetky hodnoty sú testovacie. Prístup do ERP, transakcie, aplikácie a funkcie závisia od edície, verzie, konfigurácie a pridelených oprávnení. Zápisy vykonávajte iba v schválenom výučbovom systéme a s pridelenými údajmi a oprávneniami po súhlase lektora. Nikdy nie v produkcii. SAP účet sám o sebe nezabezpečuje prístup do ECC. Tento repozitár neposkytuje heslá, licencie ani ERP server.

## 🧭 Ako pracovať s cvičeniami

| Režim | Čo robíte |
|---|---|
| 🟢 Zobrazenie | Prezeráte existujúce povolené testovacie dáta bez zmien. |
| 🟠 Simulácia | Výpočet na papieri alebo v tabuľkovom procesore, cvičná obrazovka, SAP Tutor alebo riadená simulácia. |
| 🔵 Testovací zápis | Vykonáte zmenu len v pridelenom neprodukčnom klientovi po súhlase lektora; inak riešite scenár offline. |

**Odovzdanie:** Pri každej úlohe zaznamenajte transakciu alebo aplikáciu (ak je relevantná), testovacie vstupy, zistený výsledok a prípadnú odchýlku. Ak pracujete v simulácii, uveďte to. Snímky obrazovky nesmú obsahovať heslá, prihlasovacie údaje, zákaznícke dáta ani dôverné identifikátory. Nevykonávajte zápis len preto, aby ste dosiahli očakávaný výstup v príručke.

## 📋 Spoločné testovacie dáta

| Objekt | Testovacia hodnota |
|---|---|
| Mandant / účtovný okruh / závod | 100 / 1000 / 1100 |
| Projekt | TST-MOD-1100: modernizácia WC-ASM pre FG-100 |
| WBS TST-MOD.01 | Analýza a návrh, plán 4 000 € |
| WBS TST-MOD.02 | Realizácia, plán 12 000 € |
| WBS TST-MOD.03 | Odovzdanie, plán 2 000 € |
| Celkový schválený modelový rozpočet | 18 000 € |
| Model kalendára | Rovnaké pracovné dni, nulové časové odstupy, bez sviatkov a kapacitných obmedzení, ak nie je uvedené inak |

Plán nákladov a schválený rozpočet sú rôzne pojmy, hoci majú v tomto modeli zhodnú výšku. Všetky sumy sú bez doplnkovej réžie a daní; účtovná politika a stav dokladov závisia od konkrétnej konfigurácie. Samostatné varianty sú výslovne označené.

## I. 🗂️ Štruktúra a zodpovednosť

### 🧭 Cvičenie 1 - Orientácia v klasickom PS a Fiori

**Cieľ:** Identifikovať organizačný rozsah, rolu a režim práce.

**Predpoklady:** 🟢/🟠; [spoločná orientácia SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md).

1. Skontrolujte verziu, mandant a pridelené oprávnenia.
2. Nájdite Project System a vysvetlite roly projektový manažér, plánovač a controller.
3. Rozlíšte `CJ20N` Project Builder (môže meniť), `CJ30` pôvodný rozpočet (spracovanie) a `CJI3` report skutočných položiek. Bez prístupu riešte offline.

**Očakávaný výstup:** Tri roly a vhodné nástroje.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`CJ20N` nie je automaticky iba čítacia transakcia. `CJ30` nie je report rozpočtu. `CJI3` slúži na prezeranie položiek skutočných nákladov a výnosov; dostupnosť závisí od nasadenia.

</details>

### 🧩 Cvičenie 2 - Projektová definícia a WBS (CJ20N)

**Cieľ:** Vytvoriť hierarchiu pracovných balíkov a kontrolný súčet.

**Predpoklady:** 🟠/🟢; spoločné údaje 1000/1100.

1. Nakreslite koreň TST-MOD-1100 a tri deti TST-MOD.01/02/03.
2. Priraďte zodpovednú rolu a plán nákladov každému listovému WBS.
3. V povolenom `CJ20N` zobrazte existujúcu štruktúru bez úpravy. Označte, ktoré údaje patria definícii projektu, WBS a aktivite.

**Očakávaný výstup:** Hierarchia a plán bez dvojitého započítania.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

4 000+12 000+2 000=18 000 €. Ak rodič zobrazuje tento súčet, nepripočítavajte ho ešte raz. Operatívne indikátory a povolenia na účtovanie závisia od profilu.

</details>

### 👥 Cvičenie 3 - Roly a zodpovednosť za WBS

**Cieľ:** Priradiť kontrolu výdavkov bez zmeny schvaľovania.

**Predpoklady:** 🟠; tri WBS zo spoločného modelu.

1. Pre .01 priraďte vedúceho analýzy, pre .02 vedúceho realizácie a pre .03 vlastníka odovzdania.
2. Vytvorte stĺpce žiadateľ, schvaľovateľ rozpočtu, príjemca výdavku a kontrolór nákladov.
3. Navrhnite postup pri požiadavke realizácie na čerpanie rozpočtu analýzy.

**Očakávaný výstup:** Jednoznačná matica zodpovedností.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Pracovný balík nie je oprávnením na ľubovoľné preúčtovanie. Účtovné priradenie a presun rozpočtu schvaľuje oprávnená osoba.

</details>

### 🔗 Cvičenie 4 - Sieť a aktivity

**Cieľ:** Oddeliť hierarchickú WBS od časovej siete.

**Predpoklady:** 🟠; A analýza 2 dni, B návrh 3 dni po A, C obstaranie 4 dni po A, D realizácia 5 dní po B+C.

1. Zostavte sieť A→B, A→C, B→D, C→D.
2. Priraďte B k .01, C/D k .02, A k .01; vysvetlite, prečo čas D nemožno odhadnúť iba zo súčtu WBS.
3. Zaznamenajte druh zdroja a trvanie každej aktivity bez zmeny SAP.

**Očakávaný výstup:** Sieť so zodpovednosťou a závislosťami.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

WBS opisuje hierarchiu výstupov/nákladov, sieť časové väzby. B a C môžu modelovo prebiehať súčasne; pri reálnych kapacitách to nemusí platiť.

</details>

### 📅 Cvičenie 5 - Kritická cesta a rezerva

**Cieľ:** Vypočítať najkratší termín v jednoduchom modeli.

**Predpoklady:** 🟠; cvičenie 4, nulové časové odstupy.

1. Zistite najskorší začiatok a koniec A,B,C,D pri začiatku v čase 0.
2. Identifikujte kritickú cestu a časovú rezervu B.
3. Posuňte C o 2 dni a vypočítajte nový modelový čas.

**Očakávaný výstup:** Tabuľka času a kritickej cesty.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A 0-2, B 2-5, C 2-6, D 6-11; cesta A-C-D, B má rezervu 1 deň. C dlhšie o 2 dni vedie ku koncu 13. deň. Ide o zjednodušený výpočet, nie živý výstup SAP.

</details>

## II. 💶 Rozpočet, kapacity a náklady

### 👷 Cvičenie 6 - Kapacitný konflikt v sieti

**Cieľ:** Rozlíšiť kalendár a dostupnosť personálu.

**Predpoklady:** 🟠; B vyžaduje 12 h, C 16 h, dostupný jeden zdroj 8 h/deň.

1. Vypočítajte minimálne hodiny práce B+C pri súčasnom štarte.
2. Ak jediný zdroj nemôže robiť obe úlohy súčasne, odôvodnite dolný odhad trvania podľa 8 h/deň.
3. Porovnajte s cvičením 5; uveďte, prečo nie je možné vyhlásiť, že celkový termín zostane bez zmeny.

**Očakávaný výstup:** Kapacitný model.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

28 h, najmenej 3,5 dňa dostupnosti jedného zdroja. Trvanie úloh 3 a 4 dni môže zahŕňať iné čakanie alebo zdroje, preto čas siete nemožno automaticky nahradiť 3,5 dňa.

</details>

### 🎯 Cvičenie 7 - Milník a akceptácia

**Cieľ:** Rozlíšiť stav termínu od akceptovaného výstupu.

**Predpoklady:** 🟠; predpoklad dokončenia D na konci 11. dňa.

1. Definujte míľnik odovzdania s podmienkami: schválený protokol, dokončené kontroly, zodpovedný vlastník.
2. Modelovo je plán deň 11 a skutočný akceptovaný termín deň 13; vypočítajte sklz.
3. Uveďte, čo zapísať, ak bol D technicky dokončený v deň 11, ale protokol chýba.

**Očakávaný výstup:** Míľnik, prijímací dôkaz, odchýlka.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Sklz akceptácie 2 dni. Akceptácia sa nedatuje podľa technického plánu bez dôkazu.

</details>

### 💰 Cvičenie 8 - Nákladový plán a rozpočtová kontrola (CJ30)

**Cieľ:** Rozlíšiť kalkuláciu od schváleného limitu.

**Predpoklady:** 🟠/🔵; WBS .02 plán 12 000 €, schválený modelový rozpočet 10 000 €.

1. Vypočítajte rozdiel plánu a rozpočtu.
2. Zostavte žiadosť o rozhodnutie vlastníka: upraviť plán, schváliť rozpočet alebo zmeniť rozsah.
3. `CJ30` použite iba v oprávnenom školskom prostredí a podľa schválených hodnôt lektora; inak pracujte s tabuľkou.

**Očakávaný výstup:** Rozdiel, varianty a schválenie.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Plán je vyšší o 2 000 €, teda 20 % rozpočtu. Rozpočtová kontrola sa nahrádzaním čísla v CJ30 bez schválenia nerieši.

</details>

### 🛑 Cvičenie 9 - Záväzky a dostupný rozpočet

**Cieľ:** Predvídať riziko nového nákupu.

**Predpoklady:** 🟠; WBS .02 rozpočet 12 000 €, skutočnosť 6 300 €, otvorený záväzok 4 200 €, nová požiadavka 2 100 €.

1. Vypočítajte voľný modelový rozpočet pred pridaním požiadavky.
2. Vypočítajte potenciálne prekročenie, ak sa schválená požiadavka stane ďalším záväzkom.
3. Spíšte, čo preveriť v reálnom Availability Control: relevantné priradené hodnoty, tolerancie a rozpočtový profil.

**Očakávaný výstup:** Dve hodnoty a rozhodovací návrh.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

12 000-6 300-4 200=1 500 €; po +2 100 € by bol nedostatok 600 €. Tento jednoduchý model negarantuje blokovanie SAP, ktoré závisí od konfigurácie.

</details>

### 📦 Cvičenie 10 - Obstarávanie na projekt

**Cieľ:** Vysvetliť vzťah požiadavka, objednávka, príjem a faktúra.

**Predpoklady:** 🟠; model .02 objednané 4 diely po 250 €, doručené 3, bez faktúry.

1. Vypočítajte hodnotu objednávky, doručenú hodnotu a zostávajúce množstvo.
2. Navrhnite prepojenie nákupného dokladu na schválený WBS a kontrolu ekvivalentných položiek v účtovníctve.
3. Rozlíšte fyzický príjem od konečnej faktúry a odhadnuteľného otvoreného záväzku.

**Očakávaný výstup:** Tabuľka 4/3/1 ks s hodnotami.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Objednávka 1 000 €, príjem 750 €, zostáva 250 € v množstevnom modeli. Finančný záväzok či účtovanie závisia od dokladov a pravidiel, nemožno ich potvrdiť iba výpočtom.

</details>

### 🔎 Cvičenie 11 - Skutočné položky projektu (CJI3)

**Cieľ:** Zoskupiť náklady a overiť obdobie.

**Predpoklady:** 🟢/🟠; samostatný model D1 .01 2 400 €, D2 .02 6 300 €, D3 .02 1 100 €, D4 .03 800 €.

1. V zobrazení `CJI3` prideleného projektu zvoľte správne obdobie; offline použite štyri uvedené položky.
2. Zoskupte podľa WBS a zaznamenajte referenčný doklad s obdobím.
3. Vypočítajte celok a porovnajte sumu rodiča s listovými prvkami.

**Očakávaný výstup:** Kontrolná tabuľka nákladov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

.01 2 400 €, .02 7 400 €, .03 800 €, celkom 10 600 €. Ide o samostatný model, nie náklady z cvičenia 9.

</details>

### 📊 Cvičenie 12 - Plán verzus skutočnosť

**Cieľ:** Vyhodnotiť percentá podľa správneho základu.

**Predpoklady:** 🟠; plán spoločných údajov a skutočnosť cvičenia 11.

1. Vypočítajte absolútnu odchýlku skutočnosť mínus plán po WBS.
2. Zistite percento čerpania plánu celkovo.
3. Vysvetlite, prečo zostávajúce záväzky a budúce práce nemožno považovať za úsporu.

**Očakávaný výstup:** Finančný report s odchýlkami.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

.01 -1 600 €, .02 -4 600 €, .03 -1 200 €, celkom -7 400 €, čerpanie 10 600/18 000 = 58,9 %. Skutočnosť zatiaľ neznamená finálnu cenu.

</details>

## III. 📈 Priebežná kontrola, zmeny a uzatvorenie

### ⏳ Cvičenie 13 - Odhad konečnej ceny a zmena rozsahu

**Cieľ:** Oddeliť reportovaný plán od budúceho odhadu.

**Predpoklady:** 🟠; skutočnosť 10 600 €, ďalšie nevyhnutné práce 8 000 €, plán 18 000 €.

1. Pre tento jednoduchý model predpokladajte, že 8 000 € už zahŕňa zostávajúce relevantné záväzky; nevykazujte ich druhýkrát.
2. Vypočítajte odhad konečných nákladov.
3. Zistite odchýlku oproti plánu a vyžiadajte schválenie zmeny rozsahu alebo rozpočtu.

**Očakávaný výstup:** Modelový odhad pri dokončení.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

10 600+8 000=18 600 €, +600 € oproti plánu, +3,33 %. Odlišujte skutočné doklady a odhad; toto nie je automatický SAP výstup.

</details>

### 🚧 Cvičenie 14 - Riadenie požiadavky na zmenu

**Cieľ:** Vysvetliť dopady zmeny na termín aj financie.

**Predpoklady:** 🟠; samostatný variant rozpočet/plan 18 000 €, zmena +1 500 €, termín +2 dni.

1. Zaznamenajte novú požiadavku bez prepisu pôvodného baseline.
2. Vypočítajte nový modelový cieľ až po predpokladanom schválení.
3. Navrhnite kontrolné dôkazy: kto schválil, dôvod, dátum účinnosti, WBS a dopady.

**Očakávaný výstup:** Porovnanie pôvodného a navrhovaného cieľa.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

19 500 €, nárast 1 500/18 000 = 8,33 %, termín +2 dni. Skutočná zmena ešte nie je realizovaná; pôvodný baseline ostáva dohľadateľný.

</details>

### 🏁 Cvičenie 15 - Odovzdanie a pravidlo vyúčtovania

**Cieľ:** Kontrolovať podmienky ukončenia projektu.

**Predpoklady:** 🟠; technické odovzdanie prebehlo, jedna otvorená faktúra a neoverené pravidlo vyúčtovania.

1. Zapíšte dôkazy o technickom odovzdaní a otvorené záväzky.
2. Skontrolujte, či je pravidlo vyúčtovania, príjemca a relevantné objekty schválené; prípadné vyúčtovanie len oprávnenou rolou.
3. Vysvetlite, prečo technický stav ešte nie je definitívne finančné uzatvorenie.

**Očakávaný výstup:** Kontrolná karta uzavretia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Projekt nemá byť finančne uzavretý, kým chýba faktúra, kontrola správneho príjemcu a dôkaz o vyúčtovaní. Vyúčtovanie bez schválenia nenahrádza chýbajúcu evidenciu.

</details>

### 🔗 Cvičenie 16 - Integračný test SAP PS a výroby FG-100

**Cieľ:** Prepojiť projekt, logistiku, náklady a termín.

**Predpoklady:** 🟠; projekt modernizácie WC-ASM, plán 18 000 €, zákazka PP 50 ks.

1. Navrhnite akceptačný test pre WBS, časový plán, nákup dielov a nákladový doklad.
2. Pre negatívny prípad s otvorenou požiadavkou z cvičenia 9 označte očakávanú eskaláciu; nepredpokladajte rovnaké tolerancie vo všetkých systémoch.
3. Zvoľte relevantný klasický nástroj alebo overenú Fiori aplikáciu podľa edície. Basic Trial môže obsahovať iba vybrané scenáre.

**Očakávaný výstup:** Integračný testovací protokol vrátane negatívneho prípadu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`CJ20N` štruktúra, `CJI3` skutočné položky, rozpočet podľa schválenia a `CJ30` iba s oprávnením. Chybnú referenciu nemožno opravovať zmenou rozpočtu. PP termíny a PS rozpočet sú rozdielne kontroly.

</details>

### ☁️ Cvičenie 17 - ECC Project System a Enterprise Projects

**Cieľ:** Porovnať proces bez neoverených mapovaní transakcií.

**Predpoklady:** 🟠; SAP Learning a Fiori Apps Reference Library.

1. Vyhľadajte postup tvorby projektovej štruktúry a plánovania rozpočtu vo vybranej edícii.
2. Zapíšte, kde pracuje WBS, kde plán nákladov a kde kontrola rozpočtu; porovnajte názvy a roly.
3. Ak prístup nemáte, uveďte, že ide o štúdium dokumentácie, nie reálny SAP test.

**Očakávaný výstup:** Porovnávacia karta s edíciou a dostupnosťou.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Klasické PS transakcie a cloudové Enterprise Projects sa líšia. Rozpočet a nákladový plán majú odlišný účel aj v modernom riešení; konkrétnu aplikáciu treba overiť podľa scope.

</details>

## ✅ Kontrolný zoznam pred odovzdaním

- [ ] WBS, projektová definícia a sieť odlíšené
- [ ] Kapacitné a kalendárne predpoklady zdokumentované
- [ ] Plán, rozpočet, záväzky a skutočnosť oddelené
- [ ] Položky sa nezapočítavajú dvakrát
- [ ] Zmeny baseline a rozpočtu majú schválenie
- [ ] Projekt uzavretý až po overení technických aj finančných podmienok

## 📚 Oficiálne zdroje SAP

1. [SAP Help - Maintaining and Displaying Project Structures, CJ20N](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/69c3a05bb8d44f02bdd2abe5e822da8e/2606b753128eb44ce10000000a174cb4.html)
2. [SAP Help - WBS element budget T-codes, CJ20N/CJ30/CJI3](https://help.sap.com/docs/SUPPORT_CONTENT/prosys/3363506264.html)
3. [SAP Help - Line Item Reports, CJI3](https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/ae05b753128eb44ce10000000a174cb4.html)
4. [SAP Help - Project Budgeting, CJ30](https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/db05b753128eb44ce10000000a174cb4.html?locale=en-US&state=PRODUCTION&version=6.17.latest)
5. [SAP Learning - Creating Project Structures, Project Builder](https://learning.sap.com/courses/project-logistics-control-in-sap-s-4hana/creating-project-structures)
6. [SAP Learning - Outlining Networks](https://learning.sap.com/courses/discovering-the-basics-of-sap-s-4hana-project-system/outlining-networks_a7fd473d-5b9d-46da-b549-b6f12721be45)
7. [SAP Learning - Identifying Requirements for Structures, WBS and network](https://learning.sap.com/courses/carrying-out-the-basic-configuration-of-sap-s-4hana-project-system/identifying-requirements-for-structures-in-the-sap-project-system-sap-ps-)
8. [SAP Learning - Project Profiles, WBS Elements and Financial Planning, Public Edition](https://learning.sap.com/courses/applying-business-processes-in-management-accounting-and-profitability-analysis/describing-project-profiles-wbs-elements-and-financial-planning_d52049e3-0011-4de7-8aba-0e1583fac9d4)
9. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

*Samostatný vzdelávací materiál. Uvedené výsledky výpočtov sú modelové a boli skontrolované offline; nie sú potvrdením vykonania transakcií v živom SAP systéme.*

[⬅️ SAP Moduly Lab](../README.md) | [Hlavný materiál SAP PS](SAP_PS_Project_System.md)
