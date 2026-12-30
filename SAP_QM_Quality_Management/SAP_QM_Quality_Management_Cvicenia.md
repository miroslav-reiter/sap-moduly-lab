# 🧪 SAP QM - Quality Management: Praktické cvičenia

Praktický pracovný zošit k modulu **SAP QM (Quality Management)** pre začiatočníkov aj študentov, ktorí si chcú precvičiť kontrolu kvality od príjmu materiálu až po rozhodnutie, reklamáciu a nápravné opatrenie. Nadväzuje na [hlavný materiál SAP QM](SAP_QM_Quality_Management.md) a ponúka praktické úlohy od orientácie po integrovaný podnikový prípad.

Podkladom je modul QM v SAP ERP (ECC) a SAP S/4HANA. Kontrolná dávka (Inspection Lot) eviduje konkrétnu kontrolu, šarža rozlišuje materiálové množstvo a rozhodnutie o použití (Usage Decision) uzatvára kvalitatívne posúdenie; prípadný pohyb zásob sa preveruje samostatne.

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
| Hotový výrobok / komponent | FG-100 (montážna súprava) / RM-210 (bočnica) |
| Sklad / pracovisko kontroly | RM01 / QC-LAB |
| Dodávateľ / šarža | SUP-Q01 / B-Q01 |
| Príjem RM-210 | 100 ks, 10 ks vzorka, testovacia dávka IL-Q01 |
| Rozmer bočnice | 20,00 mm, tolerancia 19,90 až 20,10 mm vrátane |
| Testovacie pravidlo | Každá nezhoda vyžaduje posúdenie inžiniera kvality; vzorka automaticky nerozhoduje o celej dávke |

Všetky identifikátory sú modelové. Varianty v jednotlivých úlohách sú samostatné, pokiaľ je výslovne uvedená nadväznosť.

## I. 🖥️ Orientácia a kmeňové dáta

### 🧭 Cvičenie 1 - Kde pracuje kvalita

**Cieľ:** Rozlíšiť režimy a roly v testovacom SAP.

**Predpoklady:** 🟢/🟠; [spoločná orientácia SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md), SAP GUI alebo schválená simulácia.

1. Skontrolujte verziu a mandant, nie prihlasovacie údaje.
2. Nájdite Quality Management a vysvetlite rolu plánovača, kontrolóra a inžiniera kvality.
3. Rozlíšte zobrazenie dávky v `QA03`, pracovný zoznam `QA32` a rozhodnutie `QA11`. V aplikácii Fiori identifikujte skutočne dostupný nástroj podľa svojej roly.

**Očakávaný výstup:** Prehľad troch rolí, prostredia a režimov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`QA03` je zobrazenie. `QA32` umožňuje spracovanie a nie je automaticky iba čítacia transakcia; `QA11` vykonáva rozhodnutie. Dostupnosť Fiori závisí od nasadenia.

</details>

### 📦 Cvičenie 2 - Organizačné údaje a identifikátory

**Cieľ:** Vysvetliť rozdiel medzi materiálom, šaržou a dávkou.

**Predpoklady:** 🟠; spoločné údaje 1100/RM01.

1. Vytvorte tabuľku s materiálom, závodom, skladom, šaržou a dávkou.
2. Pre druhú dodávku RM-210 navrhnite novú identifikáciu B-Q02 a IL-Q02.
3. Označte, ktoré údaje identifikujú druh materiálu, konkrétnu zásobu a konkrétny kontrolný proces.

**Očakávaný výstup:** Dva jednoznačné kontrolné riadky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

RM-210 môže byť rovnaký pri oboch príjmoch. B-Q01 a B-Q02 rozlišujú šarže; IL-Q01 a IL-Q02 kontroly. Závod 1100 je organizačná jednotka, dávka nie.

</details>

### 📋 Cvičenie 3 - Platnosť kontrolného plánu (QP03)

**Cieľ:** Skontrolovať podmienky výberu plánu.

**Predpoklady:** 🟢/🟠; lektorom pridelený plán alebo model A/B.

1. Model: plán A platí 1.1.-31.3. pre 1 až 100 ks; B od 1.4. pre 1 až 500 ks. Oba patria materiálu RM-210 a závodu 1100.
2. Vyberte plán pre 100 ks dňa 15.3., 120 ks dňa 15.3. a 120 ks dňa 15.4.
3. V `QP03`, ak je dostupná, skontrolujte platnosť, materiál, závod, operáciu, status a základné množstvo. Nič neprepisujte.

**Očakávaný výstup:** Tri kombinácie výberu a kontrolná tabuľka.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

15.3./100 ks: A; 15.3./120 ks: žiadny z modelových plánov; 15.4./120 ks: B. Ďalšie skutočné kritériá závisia od nastavenia.

</details>

### 📏 Cvičenie 4 - Kmeňová kontrolná charakteristika

**Cieľ:** Rozlíšiť kvantitatívnu a kvalitatívnu charakteristiku.

**Predpoklady:** 🟢/🟠; pridelená charakteristika alebo offline.

1. Definujte priemer 20,00 mm s hranicami 19,90 a 20,10 mm, potom vizuálny stav bez ryhy.
2. Ak máte pridelenú charakteristiku, zobrazte ju cez `QS23` a skontrolujte jednotku, typ a platnosť.
3. Navrhnite povolené hodnoty a výsledok meraní 19,90 mm, 20,10 mm a 20,11 mm.

**Očakávaný výstup:** Jedna číselná a jedna kvalitatívna špecifikácia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

19,90 a 20,10 vyhovujú, 20,11 nevyhovuje. Kvalitatívny stav sa hodnotí podľa vopred dohodnutého kritéria, neprevádza sa svojvoľne na mm.

</details>

### 🎯 Cvičenie 5 - Modelové vzorkovanie

**Cieľ:** Nediktiovať rozhodnutie o celej dávke zo vzorky bez pravidla.

**Predpoklady:** 🟠; 100 kusov, vzorka 10.

1. Zaznamenajte dôvod výberu vzorky 10 ks a odlíšte ju od množstva dávky.
2. Ak je chybný jeden z desiatich kusov, vypočítajte podiel nevyhovujúcich vo vzorke.
3. Podľa modelového pravidla uveďte ďalší krok a prečo sa nedá tvrdiť, koľko chýb je v celej stovke.

**Očakávaný výstup:** Záznam vzorky a rozhodovací návrh.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

1/10 = 10 % vo vzorke. Počet chybných v celej stovke nepoznáme. Potrebné je posúdenie inžiniera, prípadne ďalšia kontrola podľa interného pravidla.

</details>

## II. 🔬 Príjem, kontrola a rozhodnutie

### 🚚 Cvičenie 6 - Vznik kontrolnej dávky

**Cieľ:** Vysvetliť podmienený vznik dávky pri príjme.

**Predpoklady:** 🟢/🟠; testovací príjem 100 ks.

1. Nakreslite postup objednávka, príjem, očakávaná kontrolná dávka.
2. V pridelenom systéme otvorte existujúcu dávku `QA03`; zaznamenajte pôvod, množstvo, materiál a referenciu príjmu.
3. Ak dávka chýba, navrhnite kontrolu aktívneho typu kontroly, závodu, zdrojového dokladu a nastavenia. Nevytvárajte náhradnú dávku bez lektora.

**Očakávaný výstup:** Referenčný protokol príjmu alebo zoznam príčin chýbajúcej dávky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Typický kontrolný pôvod pri nákupe je 01. Vznik závisí od nastavenia a udalosti; príjem sám negarantuje dávku.

</details>

### 📝 Cvičenie 7 - Zoznam otvorených dávok (QA32)

**Cieľ:** Vybrať dávky na kontrolu bez zmeny ich stavov.

**Predpoklady:** 🟢/🟠; model Q1 100 ks čaká, Q2 50 ks uzavretá, Q3 40 ks čaká; Q4 20 ks iný závod.

1. Zvoľte závod 1100 a relevantné obdobie, v `QA32` pracujte iba so zoznamom.
2. Odfiltrujte uzavreté a cudzie dávky; zapíšte zostávajúce množstvo.
3. Ak je k dispozícii Fiori Manage Inspection Lots, porovnajte filter a detail dávky.

**Očakávaný výstup:** Zoznam otvorených dávok a množstvo.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Q1 a Q3, spolu 140 ks. Q2 a Q4 nepatria do zvoleného pracovného rozsahu.

</details>

### 🔬 Cvičenie 8 - Výsledky kvantitatívnej kontroly (QE51N)

**Cieľ:** Vyhodnotiť hranice, priemer a nezhody.

**Predpoklady:** 🟠/🔵; zápis iba po schválení lektorom.

1. Použite merania 19,94; 19,90; 20,00; 20,08; 20,11; 19,97; 20,06; 20,10; 20,02; 19,99 mm.
2. Vypočítajte minimum, maximum, aritmetický priemer a počet nezhôd.
3. V `QE51N` iba po povolení zapíšte schválené merania prideleného testu; inak vytvorte tabuľku s desiatimi výsledkami.

**Očakávaný výstup:** Kontrolný protokol s hodnotením každej položky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Minimum 19,90; maximum 20,11; súčet 200,17; priemer 20,017 mm; jeden kus nevyhovuje (10 %). Samotný priemer nepreukazuje, že všetky kusy vyhovujú.

</details>

### 🧐 Cvičenie 9 - Kvalitatívny výsledok a evidence

**Cieľ:** Odlišovať počet chybných kusov od počtu chýb.

**Predpoklady:** 🟠; päť kontrolovaných kusov.

1. Kus A má jednu ryhu, B bez chyby, C má ryhu a otlak, D a E bez chyby.
2. Zaznamenajte hodnotenie kusov a jednotlivé nezhody oddelene.
3. Vypočítajte podiel nevyhovujúcich a počet zistených chýb; nepoužívajte ich ako rovnaký čitateľ KPI.

**Očakávaný výstup:** Dve metriky s menovateľom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

2/5 = 40 % chybných kusov; tri chyby. Počet chýb na kus je 3/5 = 0,6; nejde o 60 % chybných kusov.

</details>

### ✅ Cvičenie 10 - Rozhodnutie o použití (QA11)

**Cieľ:** Nepočítať rozhodnutie automaticky zo vzorky.

**Predpoklady:** 🟠/🔵; dávka 100 ks a schválený model rozdelenia 85/10/5.

1. Preverte úplnosť výsledkov a schválenie rozhodnutia predtým, než otvoríte zápis.
2. Modelovo rozdeľte 85 ks na povolené použitie, 10 ks blokovať a 5 ks vrátiť.
3. Len po povolení v testovacom klientovi zadajte schválené rozhodnutie cez `QA11`; skontrolujte priradené pohyby zásob podľa scenára.

**Očakávaný výstup:** Rozdelenie množstva s vysvetlením právomoci.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

85+10+5=100 ks. Rozdelenie je samostatný lektorom určený model, nie záver z cvičenia 8. Ak pohyb neprebehne, overí sa stav a doklad, nie opakované uloženie.

</details>

### 📊 Cvičenie 11 - Kontrola po rozhodnutí

**Cieľ:** Zosúladiť stav zásob a dokumentáciu.

**Predpoklady:** 🟠/🟢; model 100 ks kontrolovaných, po rozhodnutí 85 voľné, 10 blokované, 5 vrátené; žiadne ďalšie pohyby.

1. Zostavte stav pred a po rozhodnutí v štyroch stĺpcoch (kontrolované, voľné, blokované, vrátené).
2. Zistite, ako sa zmení fyzická zásoba v závode.
3. Pri rozdiele 2 ks identifikujte referenčné doklady a otvorené účtovania; nič neopravujte bez povolenia.

**Očakávaný výstup:** Rekonciliačná tabuľka.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

V závode ostáva 95 ks (85+10). Kontrolované zásoby sú v tomto modeli 0; vrátených 5 ks už nie je v závode. Odchýlka sa vysvetľuje dokladmi.

</details>

### 🏭 Cvičenie 12 - Kontrola vo výrobe a pri príjme

**Cieľ:** Rozlíšiť dve kontrolné udalosti SAP PP/QM.

**Predpoklady:** 🟠; FG-100, výrobná zákazka na 50 ks.

1. Porovnajte kontrolu operácie počas výroby a samostatnú kontrolu pri príjme hotového výrobku.
2. V modelovom procese sú 48 prijatých a 2 určené na opravu; zapíšte, čo je fyzicky známe a čo ešte vyžaduje rozhodnutie.
3. Preskúmajte existujúcu dokumentáciu o pôvode 03 a 04, bez predpokladu, že každá dávka riadi zásoby.

**Očakávaný výstup:** Dvojica kontrolných krokov a bilancia 50 ks.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Pôvod 03 typicky počas výroby, 04 pri príjme z výroby. Pri modelových 48+2 je množstvo zosúladené, ale oprava ani uvoľnenie sa nepredpokladajú bez dokladu.

</details>

## III. 🧾 Nezhody, reporting a integrácia

### 🚨 Cvičenie 13 - Hlásenie kvality (QM01/QM03)

**Cieľ:** Odlíšiť prejav, potvrdenú príčinu a opatrenie.

**Predpoklady:** 🟢/🟠/🔵; model RM-210 s rozmerovou nezhodou.

1. V `QM03` zobrazte pridelené hlásenie alebo pripravte offline formulár.
2. Zapíšte materiál, šaržu, kontrolnú dávku, nameranú hodnotu 20,11 mm a toleranciu; ako príčinu zvoľte nepotvrdená.
3. Navrhnite zodpovednosť, termín overenia a kontrolu účinnosti. `QM01` použite iba v schválenom testovacom klientovi.

**Očakávaný výstup:** Hlásenie s referenciou a oddelenými poliami.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Rozmer mimo tolerancie je zistený prejav. Záznam nepreukazuje chybný stroj, dodávateľa alebo príčinu, kým diagnostika nie je doložená.

</details>

### 📈 Cvičenie 14 - Pareto nezhôd

**Cieľ:** Kvalifikovane určiť priority z dát.

**Predpoklady:** 🟠; 50 nezhôd: rozmer 20, povrch 15, montáž 10, ostatné 5.

1. Zoraďte kategórie podľa výskytu a vypočítajte percentá.
2. Zostavte kumulatívne percentá pre prvé dve a tri kategórie.
3. Navrhnite prioritu vyšetrovania a vysvetlite, prečo počet neznamená závažnosť.

**Očakávaný výstup:** Pareto tabuľka a návrh priority.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

40, 30, 20, 10 %; prvé dve 70 %, prvé tri 90 %. Najčastejší problém priorizujte s ohľadom na riziko, nie iba počet.

</details>

### 🧪 Cvičenie 15 - Účinnosť nápravného opatrenia

**Cieľ:** Porovnať KPI s rovnakou definíciou.

**Predpoklady:** 🟠; pred opatrením 12/200, po opatrení 3/150 chybných kusov.

1. Vypočítajte oba vážené ukazovatele a zmenu v percentuálnych bodoch.
2. Uveďte, či je zmena relatívna alebo absolútna.
3. Navrhnite kontrolu rovnakého materiálu, obdobia, metódy vzorkovania a závažnosti.

**Očakávaný výstup:** Porovnanie a plán retestu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

6 % a 2 %, pokles o 4 percentuálne body, relatívne o 66,7 %. Ide o pozorované dáta, nie automatické potvrdenie príčiny.

</details>

### 🔗 Cvičenie 16 - Integračný test QM, MM, PP a SD

**Cieľ:** Identifikovať očakávané procesy až po bezpečné uvoľnenie.

**Predpoklady:** 🟠; príjem RM-210 100 ks, schválené 80 ks; potreba PP 90 ks.

1. Pripravte testovacie kroky pre nákup/príjem, dávku, výsledky, rozhodnutie a overenie zásob.
2. Predpokladajte, že ostatné zásoby a príjmy sú 0; vypočítajte nedostatok PP.
3. Zaznamenajte očakávaný výstup a negatívny test: dodávka nemá byť schválená iba preto, že fakturácia alebo výrobný plán existujú.

**Očakávaný výstup:** Testovací protokol vrátane nedostatku.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

80 ks použiteľných, potreba 90 ks, chyba pokrytia 10 ks. Skutočná disponibilita závisí od stratégie a kategórie zásob. Každý integračný doklad sa preveruje.

</details>

### ☁️ Cvičenie 17 - Porovnanie ECC a Fiori

**Cieľ:** Navrhnúť dostupnú alternatívu bez garancie trialu.

**Predpoklady:** 🟠; SAP Learning, voliteľné povolené prostredie.

1. Vyhľadajte v referenčnej knižnici Fiori Manage Inspection Lots alebo Record Inspection Results; zaznamenajte edíciu a dostupnú rolu.
2. Porovnajte zobrazenie, filter, detail a stav s klasickým `QA03`/`QA32` a `QE51N`.
3. Ak aplikáciu nemáte, pripravte mapovanie na základe dokumentácie; odlíšte skutočné pozorovanie od štúdia.

**Očakávaný výstup:** Porovnávacia karta s dôkazom a obmedzením.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Fiori aplikácie nie sú zaručenou náhradou každej klasickej transakcie. Trial nezabezpečuje dostupnosť všetkých funkcií či konfigurácie.

</details>

## ✅ Kontrolný zoznam pred odovzdaním

- [ ] Overené identifikátory materiálu, závodu, šarže a dávky
- [ ] Overená platnosť plánu, charakteristika a jednotka
- [ ] Úplné výsledky, uvedené predpoklady vzorkovania
- [ ] Rozhodnutie len kvalifikovanou oprávnenou osobou; pohyb zásob overený
- [ ] Nezhoda nie je automaticky potvrdená koreňová príčina
- [ ] Zákazníkove dáta a produkčné zápisy nepoužité

## 📚 Oficiálne zdroje SAP

1. [SAP Help - QM in procurement, WM-QM Interface (QA03, QA11 a kontrolné dávky)](https://help.sap.com/docs/SUPPORT_CONTENT/erpscm/3362167919.html)
2. [SAP Help - klasické kontrolné plány QP03 a Manage Inspection Lots](https://help.sap.com/docs/s4hana-cloud-best-practices/from-planning-to-fulfillment-consumer-products-6aa-mx/overview-table?locale=en-US&state=PRODUCTION&version=2608)
3. [SAP Help - Master inspection characteristic (QS23)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/d3a3eb7caa1842858bf0372e17ad3909/46c04bc226024ef5ab8fe9f3ad19ef0c.html)
4. [SAP Help - QA32, QA33 (pracovné zoznamy dávok)](https://help.sap.com/docs/SAP_S4HANA_CLOUD/d1e58be39d884a0dbf75a7526a9acbf4/1346ba53422bb54ce10000000a174cb4.html)
5. [SAP Help - Record Inspection Results (QE51N, výrobná kontrola)](https://help.sap.com/docs/SAP_MANUFACTURING_EXECUTION/e1adc70af32241619335c8768a892edb/679653cdd8e64c918ff7674f03ab07be.html)
6. [SAP Help - Quality notifications QM01/QM03](https://help.sap.com/docs/SAP_ERP/930f133a36a843318dc3347afe00a9d6/c85454eeb30346288f56932ee1e0a2a0.html)
7. [SAP Help - Record Usage Decision QA11 (konkrétny cloudový scenár)](https://help.sap.com/docs/s4hana-cloud-best-practices/field-logistics-planning-and-execution-40g-kr/record-usage-decision-qm-active-optional)
8. [SAP Help - kontrola pri príjme z výroby, pôvod 04](https://help.sap.com/docs/s4hana-cloud-best-practices/from-planning-to-fulfillment-consumer-products-6aa-fi/record-inspection-results-hierarchical-worklist-42485bbbfe7a4357a78a42d351657c32?locale=en-US&state=PRODUCTION&version=2608)
9. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

*Samostatný vzdelávací materiál. Uvedené výsledky výpočtov sú modelové a boli skontrolované offline; nie sú potvrdením vykonania transakcií v živom SAP systéme.*

[⬅️ SAP Moduly Lab](../README.md) | [Hlavný materiál SAP QM](SAP_QM_Quality_Management.md)
