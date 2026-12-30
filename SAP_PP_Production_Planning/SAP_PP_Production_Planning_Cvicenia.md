# 🧪 SAP PP - Production Planning: Praktické cvičenia

Praktický pracovný zošit k modulu **SAP PP (Production Planning)** pre začiatočníkov aj študentov, ktorí si chcú precvičiť plánovanie a riadenie výroby v **SAP ERP (SAP ECC)** a porovnať ho so **SAP S/4HANA Cloud Public Edition**. Nadväzuje na [hlavný materiál SAP PP](SAP_PP_Production_Planning.md) a začína orientáciou v prostredí, potom prechádza od dopytu po plán a hotový výrobok.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Všetky hodnoty v úlohách sú testovacie. Zmeny kmeňových dát, plánovací beh MRP, tvorbu zákaziek, uvoľnenie, potvrdenie a účtovanie pohybov vykonávajte iba v schválenom výukovom systéme a s pridelenými údajmi a oprávneniami. Nikdy nie v produkcii. SAP účet sám o sebe nezabezpečuje prístup do ECC. Tento repozitár neposkytuje heslá, licencie ani ERP server.

## 🧭 Ako pracovať s cvičeniami

| Režim | Čo robíte |
|---|---|
| 🟢 Zobrazenie | Prezeráte existujúce povolené testovacie dáta bez zmien. |
| 🟠 Simulácia | Výpočet na papieri alebo v tabuľkovom procesore, cvičná obrazovka, SAP Tutor alebo riadená simulácia. |
| 🔵 Testovací zápis | Vykonáte zmenu len v pridelenom neprodukčnom klientovi po súhlase lektora; inak riešite scenár offline. |

**Odovzdanie:** pri každej úlohe zaznamenajte transakciu alebo aplikáciu, testovacie vstupy, zistený výsledok a prípadnú odchýlku. Ak pracujete v simulácii, uveďte to. Snímky obrazovky nesmú obsahovať heslá, prihlasovacie údaje, zákaznícke dáta ani dôverné identifikátory. Nevykonávajte zápis len preto, aby ste dosiahli očakávaný výstup v príručke.

## I. 🖥️ Práca so SAP, orientácia a simulácie

### 👤 Cvičenie 1 - SAP účet a Universal ID

**Cieľ:** Rozlíšiť účet SAP.com, licencované ERP prostredie a školský prístup.

**Predpoklady:** Webový prehliadač; registrácia je dobrovoľná.

1. Otvorte [SAP Slovensko](https://www.sap.com/sk/index.html) a prejdite k možnostiam prihlásenia.
2. Z oficiálnej stránky si overte [SAP Universal ID](https://www.sap.com/account/universal-id.html). Ak účet ešte nemáte a rozhodnete sa ho vytvoriť, použite [oficiálnu registráciu SAP](https://account.sap.com/registration/), prečítajte si podmienky a použite vlastné údaje. Existujúci účet použite len vy sami.
3. Na papieri vysvetlite rozdiel medzi univerzálnou identitou, zákazníckymi oprávneniami S-user a prideleným školským SAP klientom.
4. Nezapisujte žiadne prihlasovacie údaje do odovzdania.

**Očakávaný výstup:** Stručný prehľad troch typov prístupu. Úlohu splníte aj bez vytvorenia účtu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

- Je účet SAP.com automatickou licenciou na ECC? **Nie.**
- Prečo nepoužívať cudzí účet? **Identita, oprávnenia a zodpovednosť za vykonané zmeny sú individuálne.**
- Dá sa študovať bez účtu? **Áno, verejné materiály a offline výpočty; živé systémy môžu vyžadovať prístup.**

</details>

### 🏭 Cvičenie 2 - Ukážkové SAP IDES ECC v Mozilla Firefox

**Cieľ:** Rozpoznať klasické rozhranie SAP ERP a rozdiel medzi ukážkou a živým systémom.

**Predpoklady:** Prehliadač Mozilla Firefox; lektorom schválený prístup alebo ukážka.

1. Podľa lektorom overeného postupu otvorte **Mozilla Firefox** a začnite na [SAP Interface](http://www.sap-interface.com). Ak je dostupná, uprednostnite [HTTPS verziu](https://www.sap-interface.com).
2. V menu vyberte **Free Applications → SAP IDESS ECC6 (Free)**. Lektor potvrdil funkčný postup vo svojom Firefox prostredí.
3. Na ukážke označenej **Display Only for non Community Member** (pre nečlenov iba zobrazenie) použite navigáciu bez zápisu. Lektorom doplnený odkaz je [SAP IDES ECC 6 Free - Display Only](http://www.sap-interface.com/swf/live?p=Vmtaa2QyTnNRbEpRVkRBOQ==). Starší hlboký odkaz s ďalšou lomkou pred otáznikom pri nezávislej kontrole hlásil `Wrong URL ID or Session Expired !!`; preto začínajte na domovskej stránke a nepredpokladajte, že starý odkaz bude fungovať v inej relácii.
4. Toto nie je oficiálny SAP portál. Jeho prevádzkovateľa, licenciu a interaktivitu mimo lektorom potvrdenej relácie sa nepodarilo nezávisle overiť. Stránka môže načítavať HTTP rámec aj cez HTTPS (mixed content), samotné HTTP nie je šifrované: nevkladajte heslo ani osobné údaje do neoverených externých stránok, nesťahujte zásuvné moduly a neznižujte zabezpečenie prehliadača.
5. Pozorujte názov obrazovky, strom menu, príkazové pole, tlačidlá navigácie a stavový riadok. Nevytvárajte doklady, pre nečlenov je určené len zobrazenie.
6. Ak prístup nefunguje, použite lektorovu ukážku SAP GUI, autorizované IDES alebo [oficiálnu dokumentáciu SAP](https://help.sap.com/). Oficiálnou alternatívou je [SAP S/4HANA Cloud Public Edition Trial](https://www.sap.com/products/erp/s4hana/trial.html) v cvičení 6.

**Očakávaný výstup:** Päť pomenovaných prvkov rozhrania a označenie, či ste pracovali s ukážkou, simuláciou alebo živým školským klientom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

- Je SAP IDES názov univerzálneho verejného účtu SAP? **Nie, ide o modelové výukové prostredie; prístup musí zabezpečiť oprávnený poskytovateľ.**
- Čo robiť pri požiadavke na Flash alebo pri varovaní prehliadača? **Nepovoľovať zastarané technológie; zvoľte alternatívnu ukážku.**

</details>

### ⭐ Cvičenie 3 - SAP Easy Access, Favorites a navigácia do Production

**Cieľ:** Naučiť sa orientovať v klasickom SAP GUI a pripraviť vlastný pracovný zoznam transakcií.

**Predpoklady:** Povolené testovacie GUI alebo simulácia. Vlastné Favorites sú používateľská navigácia, nie zmeny výrobných dát.

1. V stromovom menu SAP Easy Access rozbaľte **Logistics → Production**. Identifikujte moduly MM, SD, QM a PM v príslušných vetvách menu Logistics. Vo výrobe nájdite Production Planning, Demand Management, Material Requirements Planning a Shop Floor Control, ak je menu vašej roly takto usporiadané.
2. Pre zobrazenie obľúbených transakcií použite menu **Favorites → Add Transaction** (v staršom GUI môže byť položka **Insert transaction**, podľa dokumentácie).
3. Nájdite príklady `MM03` (Display Material), `ME23N` (Display Purchase Order) a `MIGO` (Goods Movement). Posledný kód identifikujte iba podľa účelu, bez vykonania a uloženia. Pridajte do Favorites sedem zobrazovacích transakcií `MM03`, `CS03`, `CA03`, `CR03`, `MD04`, `CO03` a `COOIS`. Rozlíšte položky Display, Create a Change. `ME23N` môžete pridať ako voliteľný ôsmy zobrazovací nástroj.
4. Použite napríklad `/nMD04` na otvorenie inej transakcie v rovnakom okne. Pred použitím `/n` skontrolujte neuložené zmeny. `/oMD04` otvorí ďalšiu reláciu, ak je povolená.
5. Precvičte F1 (pomoc k poľu), F4 (vyhľadanie hodnôt), F3 (späť) a Enter (potvrdenie vstupu). Neskúšajte uloženie neoverených údajov.

**Očakávaný výstup:** Zoznam siedmich obľúbených transakcií a navigačná cesta k výrobným zákazkám. Navigácia sama nemení kmeňové výrobné dáta.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

- Čo robí `/nMD04`? **Ukončí aktuálnu transakciu a otvorí MD04 v rovnakom okne.**
- Čo zvolíte na vyhľadanie povoleného materiálu? **F4, ak je v danom poli dostupná pomoc pri zadávaní.**
- Prečo si pridávame najprv zobrazovacie transakcie? **Minimalizujeme riziko neúmyselnej zmeny dát.**

</details>

### ⌨️ Cvičenie 4 - Transakčné kódy a pracovné úlohy

**Cieľ:** Vybrať správny nástroj podľa účelu a rozlíšiť zobrazenie od zmeny.

**Predpoklady:** Tabuľka nižšie a SAP Help Portal. Úlohu možno vyriešiť bez živého SAP.

Priraďte transakcie k činnostiam: zobrazenie materiálu, kusovníka, postupu, pracoviska, zásob a potrieb, výrobnej zákazky, hromadný prehľad zákaziek, vytvorenie plánovanej nezávislej potreby a MRP plánovanie jedného výrobku. Najprv vyberte vhodné zobrazovacie nástroje; nenahrádzajte ich transakciami pre zmenu.

<details>
<summary>✅ Kontrolné riešenie - transakcie</summary>

| Transakcia | Účel | Režim |
|---|---|---|
| `MM03` | Zobrazenie materiálu | 🟢 |
| `CS03` | Zobrazenie materiálového kusovníka | 🟢 |
| `CA03` | Zobrazenie routingu | 🟢 |
| `CR03` | Zobrazenie pracoviska | 🟢 |
| `MD04` | Aktuálny prehľad zásob a potrieb | 🟢 |
| `MD63` | Zobrazenie plánovaných nezávislých potrieb | 🟢 |
| `CO03` | Zobrazenie výrobnej zákazky | 🟢 |
| `COOIS` | Informačný systém výrobných zákaziek | 🟢 |
| `CM01` | Vyhodnotenie zaťaženia pracoviska | 🟢 |
| `MD61` | Vytvorenie plánovanej nezávislej potreby (PIR) | 🔵 |
| `MD02` | Klasický MRP beh pre jeden materiál, viac úrovní | 🟠 |
| `MD01` | Klasický celkový MRP beh (širší rozsah, iba schválený test) | 🟠 |
| `CO01` | Vytvorenie výrobnej zákazky | 🔵 |
| `CO11N` | Časové potvrdenie operácie výrobnej zákazky | 🔵 |
| `MIGO` | Pohyby materiálu, napr. výdaj alebo príjem | 🔵 |

**Prečo nie MD02 priamo v produkcii?** MRP môže vytvoriť alebo zmeniť návrhy obstarania. Nie je to čítací report. Obdobný účel nemá vždy rovnaké ovládanie vo Fiori; MRP Live (`MD01N`) je dostupný v príslušných nasadeniach a verziách S/4HANA a v triale nemusí byť prístupný.

</details>

### 🎮 Cvičenie 5 - SAP Tutor: demonštrácia, interaktívny tréning a test

**Cieľ:** Precvičiť identický používateľský postup bez zásahu do ERP.

**Predpoklady:** Lektorom pridelený SAP Tutor alebo oficiálna vzdelávacia simulácia. Názvy režimov a tlačidiel sa líšia podľa verzie. Historický SAP Tutor môže vyžadovať staršie prostredie; nesťahujte neoverený prehrávač.

1. Otvorte schválenú simuláciu, napríklad zobrazenie materiálu, požiadaviek alebo výrobnej zákazky. V historickej ukážke SAP Tutor z prezentácie identifikujte štyri súbory `.sim`: **The Product Overview**, **The Product View**, **The Product Planning Table** a **Detailed Scheduling Plan**. Použite ich iba v dôveryhodnom, oprávnene nainštalovanom prostredí; dnešná kompatibilita nie je potvrdená. Nezamieňajte simuláciu s živým ERP.
2. Najprv použite demonštračný režim (Demo), ak existuje. Pozorujte, kde lektor alebo simulácia zadáva kód, závod a materiál.
3. Rovnaký postup zopakujte v interaktívnom alebo cvičnom režime (Interactive/Practice). Zapíšte si omyly, ktoré simulácia označí.
4. Prejdite do testovacieho alebo hodnotiaceho režimu (Test/Assessment), ak ho vaša simulácia ponúka. Postup vykonajte bez nápovedy.
5. Ak nemáte SAP Tutor, využite modernú SAP Learning simuláciu s režimami Demo, Practice a Test, ak sú pri konkrétnej lekcii dostupné. Zaznamenajte, čo ste skutočne použili.

**Očakávaný výstup:** Porovnanie záznamov z jednotlivých režimov: úspešnosť krokov, počet nápovied a chyby. Skóre nezadávajte, ak ho simulácia nezobrazuje. Pri každej zo štyroch simulácií odlíšte prehľad výrobkov, detail produktu, plánovaciu tabuľku a podrobný časový plán.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

- Ktorý režim je vhodný na prvé zoznámenie? **Demo.**
- Kedy má zmysel pracovať s nápovedou? **Pri interaktívnom precvičovaní.**
- Čo overuje test bez pomoci? **Samostatnosť postupu, nie oprávnenie meniť produkčné údaje.**

</details>

### ☁️ Cvičenie 6 - SAP S/4HANA Cloud Public Edition Trial

**Cieľ:** Samostatne porovnať moderné cloudové ERP so SAP ECC.

**Predpoklady:** Voliteľný SAP účet; iba zdieľané testovacie prostredie poskytovateľa.

1. Otvorte [oficiálny SAP S/4HANA Cloud Public Edition Trial](https://www.sap.com/products/erp/s4hana/trial.html).
2. Prečítajte si rozsah Basic Trial. SAP uvádza bezplatný 30-dňový prístup k vybraným scenárom so vzorovými údajmi v zdieľanom tenante. Nejde o kompletný licencovaný systém ani o plnohodnotnú správu kmeňových dát a konfigurácie.
3. Ak chcete trial použiť, vlastným účtom vyberte **Try now** a dokončite dobrovoľnú registráciu podľa pokynov SAP.
4. Prejdite uvítacou prehliadkou a nájdite dostupný výrobný scenár. Pomocou vyhľadávania aplikácií si zapíšte skutočne dostupný názov aplikácie a jej účel.
5. Preštudujte prednastavený výrobný postup, napríklad zobrazenie zákazky alebo stav výroby, ak je vo vašom triale dostupný. Nepoužívajte firemné údaje. Ak požadovaná aplikácia chýba, zaznamenajte obmedzenie a využite oficiálnu SAP Learning simuláciu.
6. Porovnajte aplikáciu Fiori s klasickou transakciou: kde je vyhľadávanie, filtre, tabuľka, detail a stav objektu?

**Očakávaný výstup:** Porovnanie piatich prvkov ECC a Fiori. Uveďte iba aplikácie, ktoré ste reálne videli, alebo ktoré dokumentácia jednoznačne uvádza.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

- Môže tento trial garantovať dostupnosť `MM03`, `MD02`, `CO01` či všetkých PP funkcií? **Nie.** Klasické ECC transakcie a cloudové Fiori aplikácie treba rozlišovať.
- Obsahuje trial produkčné údaje vašej firmy? **Nie.** Ponúka preddefinované scenáre a vzorové dáta.
- Je vhodné vkladať reálne výrobné kusovníky? **Nie.**

</details>

## II. 🏭 Praktické SAP PP od dopytu po hotový výrobok

### 📋 Spoločné testovacie dáta

Nasledujúci scenár rozvíja výrobok FG-100 z [hlavného SAP PP materiálu](SAP_PP_Production_Planning.md#-praktický-sap-pp-lab), aby študent mohol nadviazať na výpočty a preveriť ďalšie kroky. Kódy a hodnoty nie sú garantovanými údajmi konkrétneho IDES či trialu. V živom školskom systéme použite výlučne pridelené ekvivalenty od lektora.

| Objekt | Testovacia hodnota |
|---|---|
| Mandant / účtovný okruh | 100 / 1000 |
| Závod | 1100 |
| Sklad surovín / výrobkov | RM01 / FG01 |
| Výrobok | FG-100, montážna súprava, jednotka ks |
| Potreba výrobku | 100 ks, termín 15.1. |
| Disponibilná zásoba FG-100 | 20 ks |
| Potvrdený včasný príjem FG-100 | 30 ks |
| Bezpečnostná zásoba | 0 ks |
| Pracovisko | WC-ASM |
| Montáž | 20 min nastavovací čas na dávku + 6 min/kus |
| Kapacita | 240 min v pôvodnom termíne |

| Komponent | Na 1 FG-100 | Zásoba | Včasný príjem |
|---|---:|---:|---:|
| RM-210 Bočnica | 2 ks | 60 ks | 0 ks |
| RM-220 Skrutka | 4 ks | 120 ks | 60 ks |
| RM-230 Rozpera | 1 ks | 50 ks | 0 ks |

Pre zjednodušenie neuvažujeme okrem uvedeného iné potreby, lot-size zaokrúhľovanie, scrap faktor ani alternatívne komponenty. Pre každý výpočet uvádzame predpoklady aj výsledok. Skutočný SAP používa časové väzby, platnosť objektov, plánovacie parametre a ďalšie prvky.

```mermaid
flowchart LR
    A["Dopyt / PIR"] --> B["MRP"]
    B --> C["Plánovaná zákazka"]
    C --> D["Výrobná zákazka"]
    D --> E["Kontrola kapacity a materiálu"]
    E --> F["Uvoľnenie - test"]
    F --> G["Výdaj komponentov"]
    G --> H["Potvrdenie operácie"]
    H --> I["Príjem výrobku"]
    I --> J["Kontrola a odchýlky"]
```

### 📦 Cvičenie 7 - Materiál a plánovacie parametre (MM03)

**Cieľ:** Rozlíšiť materiál hotového výrobku a jeho komponentov.

**Predpoklady:** Povolený existujúci materiál, príslušný závod. 🟢

1. V `MM03` zadajte pridelený materiál FG alebo jeho ekvivalent.
2. Vyberte dostupné pohľady základných dát a MRP. Zadajte správny závod 1100 alebo pridelený závod.
3. Zaznamenajte základnú jednotku množstva, MRP type, procurement type, lot size, termíny a prípadnú bezpečnostnú zásobu. Overte, či ide o výrobu alebo externý nákup.
4. Rovnaké údaje porovnajte s komponentom RM. Upozornite na rozdiely.
5. Bez živého SAP navrhnite tabuľku údajov pre FG-100 a RM-210.

**Očakávaný výstup:** Dva vyplnené kontrolné riadky materiálu bez zmeny v SAP.

<details>
<summary>✅ Kontrolné otázky</summary>

- Stačí nájsť materiál bez správneho závodu? **Nie, plánovanie je závislé od organizačného rozsahu.**
- Čo spôsobí iný procurement type? **Môže zmeniť spôsob, akým MRP navrhuje pokrytie potreby.**
- Prečo zaznamenávať jednotky? **Zámena ks, balenia alebo iných jednotiek môže skresliť plán.**

</details>

### 🧱 Cvičenie 8 - Kontrola kusovníka (CS03)

**Cieľ:** Overiť platnosť, množstvá a správne rozloženie komponentov.

**Predpoklady:** Materiál a závod, BOM usage, relevantná platnosť a alternatíva od lektora. 🟢

1. Otvorte `CS03` a zadajte materiál, závod a použitie kusovníka. Ak je dostupná alternatíva alebo dátum platnosti, použite správnu hodnotu.
2. Overte základné množstvo BOM a identifikujte tri komponenty.
3. Pre plán 50 ks vypočítajte potrebu pomocou testovacieho modelu.
4. Zistite, ktorý komponent má najvyšší počet kusov na jeden výrobok; záznam neznamená automaticky najvyššiu hodnotu.

**Očakávaný výstup:** Tabuľka komponentov s požadovanými množstvami a platnosťou.

<details>
<summary>✅ Riešenie</summary>

- RM-210: 50 × 2 = **100 ks**.
- RM-220: 50 × 4 = **200 ks**.
- RM-230: 50 × 1 = **50 ks**.
- Ak by bolo základné množstvo BOM 10 ks, množstvá komponentov sa musia najprv prepočítať na jednotku výrobku. Samotné číslo na pozícii kusovníka nestačí.

</details>

### 🏗️ Cvičenie 9 - Výrobný postup a pracovisko (CA03, CR03)

**Cieľ:** Prepojiť operáciu s pracoviskom, časmi a kapacitnými údajmi.

**Predpoklady:** Existujúci routing a pracovisko. 🟢

1. V `CA03` zobrazte pridelený routing podľa materiálu, závodu a dátumu. Zapíšte číslo operácie, pracovisko, základné množstvo, riadiaci kľúč a plánované časy.
2. V `CR03` zobrazte rovnaké pracovisko v príslušnom závode. Preverte dostupnú kapacitu, kalendár alebo relevantné kapacitné parametre a jednotky.
3. Identifikujte, ktoré hodnoty slúžia na termínovanie a ktoré na kapacitné či nákladové výpočty.
4. Modelovo vypočítajte plánovaný čas WC-ASM pri 10 a 50 kusoch.

**Očakávaný výstup:** Vysvetlený vzťah materiál → routing → operácia → pracovisko.

<details>
<summary>✅ Riešenie</summary>

- 10 ks: 20 + 10 × 6 = **80 minút**.
- 50 ks: 20 + 50 × 6 = **320 minút**.
- Ide o zjednodušený jeden kapacitný zdroj; SAP výpočet môže využívať ďalšie vzorce a kategórie kapacity.
- Počet kusov nie je kapacita. Kapacita sa musí vyjadriť aj časom, kalendárom a dostupnosťou zdrojov.

</details>

### 🧩 Cvičenie 10 - Výrobná verzia a kontrola konzistencie

**Cieľ:** Nájsť konflikt medzi platnosťou výrobnej verzie a rozsahom dávky.

**Predpoklady:** Modelové dáta. 🟠

| Verzia | Platnosť | Rozsah dávky | BOM | Routing |
|---|---|---|---|---|
| 0001 | 1.1. až 31.12. | 1 až 40 ks | 01 | A |
| 0002 | od 1.2. | 41 až 200 ks | 02 | B |

1. Určte verziu pre 50 ks dňa 15.1.
2. Otestujte 40 ks, 41 ks a 50 ks pri termínoch 15.1. a 1.2.
3. Preskúmajte, či BOM, routing a pracovisko patria k rovnakému výrobku, závodu a dátumu. V ECC a S/4HANA sa pravidlá výberu líšia.
4. Ak máte iba zobrazovacie oprávnenia, nepoužívajte `C223` na zmenu; konzultujte oprávnený nástroj alebo lektora.

**Očakávaný výstup:** Testovacích šesť kombinácií a vysvetlenie, prečo nesmie konzultant len prepisovať dátumy.

<details>
<summary>✅ Riešenie</summary>

| Dávka | 15.1. | 1.2. |
|---:|---|---|
| 40 ks | 0001 | 0001 |
| 41 ks | Žiadna z uvedených | 0002 |
| 50 ks | Žiadna z uvedených | 0002 |

Predpokladáme, že ostatné kritériá výberu sú splnené. Chybné dáta sa riešia analýzou a schválenou nápravou, nie obchádzaním platnosti.

</details>

### 📈 Cvičenie 11 - Dopyt a plánovaná nezávislá potreba (MD61, MD63)

**Cieľ:** Rozlíšiť prognózovaný dopyt a skutočný výrobný doklad.

**Predpoklady:** Testovacia stratégia plánovania a lektorom pridelený materiál; offline alebo simulácia. 🟠/🔵

1. Začnite zobrazením existujúcich PIR v `MD63`, ak je prístupná.
2. Navrhnite novú potrebu 100 ks FG-100 pre 15.1. a zapíšte verziu/plánovacie obdobie podľa nastavenia.
3. V `MD61` vykonajte návrh výlučne v pridelenom výukovom klientovi a po potvrdení lektorom. Ak nemáte zápis, pracujte s tabuľkou.
4. Po autorizovanom zápise skontrolujte výsledok cez `MD63` alebo `MD04`. Bez potvrdenia nič neukladajte.
5. Vysvetlite rozdiel medzi PIR a výrobnou zákazkou.

**Očakávaný výstup:** Záznam potreby 100 ks a termínu bez zámeny za príkaz na výrobu.

<details>
<summary>✅ Riešenie</summary>

PIR udáva plánovaný dopyt. Nie je to výrobná zákazka ani doklad spotreby komponentov. Jeho využitie a prípadná spotreba predajnými potrebami závisia od stratégie plánovania.

</details>

### 🧮 Cvičenie 12 - MRP, zásoby a potreby (MD04, MD02)

**Cieľ:** Vypočítať čistú potrebu v čase, identifikovať kritický komponent a výsledok porovnať s plánom.

**Predpoklady:** Spoločné testovacie údaje. 🟢/🟠

1. Najprv zobrazte `MD04` pre pridelený materiál a závod. Zistite, ktoré príjmy sú včasné.
2. V offline modeli spočítajte čistú potrebu FG-100 a hrubé i čisté potreby komponentov.
3. `MD02` je klasický viacúrovňový plánovací beh jedného materiálu. Spustite ho iba na svojom testovacom materiáli, v schválenom výukovom prostredí a podľa parametrov lektora; nie je to čítací report. V S/4HANA môže byť vhodný MRP Live alebo Fiori aplikácia podľa edície.
4. Po schválenom bežnom plánovaní použite `MD04` na porovnanie stavu pred a po; zaznamenajte návrh obstarania, množstvo a dátum. Trial bez potrebnej funkcie nahradí modelový výpočet.
5. Skúste variant, keď sa potvrdený príjem 30 ks FG posunie až za termín potreby.

**Očakávaný výstup:** Tabuľka pokrytia a chýbajúcich množstiev.

<details>
<summary>✅ Riešenie</summary>

| Materiál | Hrubá potreba | Včasné pokrytie | Čistá potreba |
|---|---:|---:|---:|
| FG-100 | 100 | 20 + 30 = 50 | 50 |
| RM-210 | 50 × 2 = 100 | 60 | 40 |
| RM-220 | 50 × 4 = 200 | 120 + 60 = 180 | 20 |
| RM-230 | 50 × 1 = 50 | 50 | 0 |

Ak príjem 30 ks FG príde neskoro, pre termín 15.1. je pokrytie iba 20 a čistá potreba **80 ks**. Čisté potreby komponentov sa pri tejto dávke zmenia na 100, 140 a 30 ks. Skutočný návrh MRP môže byť odlišný podľa dávkovania, scrap faktora, termínov a platnosti dát.

</details>

### 🏭 Cvičenie 13 - Výrobná zákazka (CO03, CO01)

**Cieľ:** Rozlíšiť plánovanú a výrobnú zákazku a overiť jej základné údaje.

**Predpoklady:** Pridelená existujúca zákazka. 🟢/🔵

1. V `CO03` zobrazte existujúcu testovaciu zákazku. Skontrolujte materiál, závod, množstvo, základné termíny a stav.
2. Prejdite do operácií a komponentov; porovnajte ich s `CA03` a `CS03`. Rozdiely môžu vzniknúť napríklad historickou kópiou dát v zákazke.
3. Na modelovom formulári navrhnite zákazku na 50 ks FG-100. Uveďte plánovaný termín, verziu, typ zákazky z prideleného prostredia a údaje ku komponentom.
4. `CO01` použite na vytvorenie iba po vyriešení modelového konfliktu výrobnej verzie a po výslovnom súhlase lektora v testovacom systéme. Typ zákazky, číselný rad, uloženie a uvoľnenie nesmú byť hádané.
5. Ak máte iba simuláciu, odovzdajte modelový formulár; číslo dokladu si nevymýšľajte.

**Očakávaný výstup:** Kontrolný protokol zákazky s údajmi, nie vymyslený SAP doklad.

<details>
<summary>✅ Kontrolné otázky</summary>

- Aké údaje sú dôležité? **Materiál, závod, množstvo, termíny, operácie, komponenty a stavy.**
- Je plánovaná zákazka totožná s výrobnou? **Nie; plánovaný návrh sa musí podľa procesu previesť alebo vytvoriť samostatne.**
- Môže byť zákazka v stave CRTD zároveň už uvoľnená? **Pri uvoľnení sa stavové údaje menia; aktuálny stav skontrolujte v systéme, nepredpokladajte ho podľa názvu.**

</details>

### ⏱️ Cvičenie 14 - Kapacitný konflikt a termínovanie (CM01)

**Cieľ:** Skontrolovať realizovateľnosť plánu, nielen materiálové pokrytie.

**Predpoklady:** Testovacie pracovisko, dostupná kapacita 240 min. 🟢/🟠

1. Z routingových údajov vypočítajte požiadavku WC-ASM pre dávku 50 ks.
2. Zobrazte `CM01` (vyhodnotenie zaťaženia pracoviska) v povolenom klientovi; vyberte pracovisko, závod a relevantný interval podľa dostupnej obrazovky.
3. Porovnajte požiadavku a dostupnú kapacitu. Navrhnite variant rozdelenia dávky v dvoch zmenách po 25 ks.
4. Vysvetlite, prečo nesmieme bez overenia zmeniť pracovisko alebo výrobnú verziu.

**Očakávaný výstup:** Kapacitné rozhodnutie, výpočet preťaženia aj porovnanie variantu.

<details>
<summary>✅ Riešenie</summary>

Jedna dávka: 20 + 50 × 6 = **320 minút**, preťaženie **80 minút**. Dve dávky po 25 ks: 2 × (20 + 25 × 6) = **340 minút** spolu, 170 minút na zmenu. Rozdelenie pridáva 20 minút nastavovania, ale dve dostupné zmeny môžu konflikt vyriešiť. Pred rozhodnutím treba preveriť dostupnosť komponentov, termín a technologické obmedzenia.

</details>

### 📝 Cvičenie 15 - Potvrdenie operácie a nepodarky (CO11N)

**Cieľ:** Rozlíšiť plánované a skutočné množstvo, čas a kvalitu.

**Predpoklady:** Povolená testovacia zákazka; offline model. 🔵/🟠

1. Pred potvrdením skontrolujte `CO03`, či je zákazka uvoľnená a pripravená na operáciu.
2. Modelovo zadajte 50 plánovaných kusov, 48 vyhovujúcich, 2 nepodarky a skutočný čas operácie 330 minút.
3. V `CO11N` (časové potvrdenie operácie) spracujte postup iba v testovacom prostredí podľa pokynov lektora. Overte, či systém navrhuje automatický výdaj alebo príjem.
4. Porovnajte výsledok so zákazkou. Bez príslušného oprávnenia spracujte formulár offline.

**Očakávaný výstup:** Modelové potvrdenie s výpočtom podielu nepodarkov a časovej odchýlky.

<details>
<summary>✅ Riešenie</summary>

- Vyhovujúce množstvo: **48 ks**, otvorená potreba: **2 ks**.
- Nepodarky: 2 / 50 × 100 = **4 %**.
- Plánovaný čas 320 min, skutočný čas 330 min: **+10 min**, približne **+3,13 %**.
- Potvrdenie operácie a príjem výrobku nemusia byť jeden doklad. Stav CNF, PCNF alebo DLV overujeme podľa reálnych zápisov, nie iba podľa výpočtu.

</details>

### 📦 Cvičenie 16 - Výdaj komponentov a príjem výrobku (MIGO, MMBE)

**Cieľ:** Rozlíšiť pohyb 261 (výdaj do výrobnej zákazky) a 101 (príjem výrobku).

**Predpoklady:** Simulovaný proces s doplnenými chýbajúcimi komponentmi. 🟢/🔵

1. V `MMBE` zobrazte zásoby vstupov pred spracovaním. V `CO03` preverte rezervácie, množstvo a skutočné pohyby.
2. Pre 50 kusov navrhnite výdaj 100 ks RM-210, 200 ks RM-220 a 50 ks RM-230. Modelovo predpokladajte, že chýbajúce komponenty boli pred výrobou doplnené.
3. Z výrobnej dávky dostanete 48 vyhovujúcich výrobkov a 2 nepodarky. Určte ideálny príjem FG do FG01.
4. V `MIGO` zapíšte pohyb 261 a príslušný 101 iba v povolenom cvičnom klientovi, ak už neprebehol automatický backflush, prípadne automatický príjem. Nikdy neúčtujte rovnaký pohyb dvakrát.
5. Pri zistenej chybe zaznamenajte doklad a postupujte podľa lektora. Storná 262 alebo 102 sa nepoužívajú naslepo.

**Očakávaný výstup:** Výpočet množstiev, zoznam potrebných kontrol a prepojenie dokladu so zákazkou.

<details>
<summary>✅ Riešenie</summary>

| Pohyb | Materiál | Zmena množstva |
|---|---|---:|
| 261 | RM-210 | -100 ks |
| 261 | RM-220 | -200 ks |
| 261 | RM-230 | -50 ks |
| 101 | FG-100 | +48 ks |

V praxi množstvá, kategória zásoby a ďalšie kontroly závisia od konfigurácie, kvality a skutočnej spotreby. Automaticky zaúčtované doklady sa nezapisujú druhýkrát. Očakávaný výsledok je výučbový model, nie dôkaz zápisu v SAP.

</details>

### 📊 Cvičenie 17 - Vyhodnotenie výroby (COOIS, CO03, MMBE)

**Cieľ:** Zostaviť kontrolný report s odchýlkami na konci výrobného procesu.

**Predpoklady:** Zobrazovacie oprávnenia alebo model z predošlých úloh. 🟢

1. V `COOIS` vyberte iba pridelený závod, materiál a časové obdobie.
2. Podľa dostupného zoznamu vyberte hlavičky, operácie alebo komponenty a porovnajte konkrétnu zákazku cez `CO03`.
3. V `MMBE` overte aktuálne zásoby. Porovnajte plánované množstvo, potvrdené vyhovujúce množstvo, nepodarky, termín a stav dokladov.
4. Vypočítajte modelové náklady: RM-210 100 × 2,50 €, RM-220 200 × 0,15 €, RM-230 50 × 1 €, stroj 5 h × 42 €, práca 4 h × 18 €.
5. Zapíšte odchýlku voči cieľu 12 € na vyhovujúci kus.

**Očakávaný výstup:** Jednostránkový report s plánom, skutočnosťou, odchýlkou a návrhom ďalšej kontroly.

<details>
<summary>✅ Riešenie</summary>

Súčet = 250 + 30 + 50 + 210 + 72 = **612 €**. Na 48 vyhovujúcich kusov = **12,75 €/ks**. Odchýlka oproti cieľu je **+0,75 €/ks**. Tento zjednodušený výpočet nie je reálna cena SAP CO; neobsahuje réžiu, zúčtovanie a iné pravidlá oceňovania.

</details>

### 🚨 Cvičenie 18 - Incident výrobného plánovania a konzultantský test

**Cieľ:** Diagnostikovať výnimku bez zmeny produkčných dát.

**Predpoklady:** Rozpracovaný model FG-100, pôvodne chýbajúce komponenty, 80 minút kapacitného preťaženia. 🟢/🟠

1. Zákazník hlási, že zákazka nemôže byť uvoľnená. Zaznamenajte dochádzajúce komponenty, termíny a presné hlásenie, ak je dostupné.
2. Overte `MD04` (pokrytie), `CO03` (stav a operácie), `CM01` (kapacita) a `CS03` / `CA03` (platnosť).
3. Pre každú hypotézu uveďte dôkaz, dopad a bezpečný ďalší krok. Rozlíšte chýbajúci materiál, neplatnú verziu, preťaženie a nedostatočné oprávnenie.
4. Navrhnite akceptačný test s pôvodnými a opravenými údajmi. Neschvaľujte výrobu, kým chýbajúce vstupy a kapacita nie sú preukázateľne pokryté.

**Očakávaný výstup:** Tri až štyri testovacie prípady s podmienkami úspechu.

<details>
<summary>✅ Modelové riešenie</summary>

| Hypotéza | Očakávaný dôkaz | Bezpečné riešenie |
|---|---|---|
| Nedostatok zásob | MD04, otvorené množstvo RM-210 40 a RM-220 20 ks v pôvodnom modeli | Overiť skorší príjem, alternatívu schválenú vlastníkom alebo zmenu termínu. |
| Výrobná verzia | Dávka 50 ks k 15.1. nespĺňa rozsah/platnosť | Preveriť technológiu, dátumy a schváliť korekciu v testovacom systéme. |
| Kapacita | 320 min požiadavka vs 240 min dostupnosť | Navrhnúť dve zmeny alebo overenú alternatívu. |
| Oprávnenie | Konkrétne hlásenie pri práci so zákazkou | Neobchádzať oprávnenia; eskalovať správcovi. |

</details>

### 🚲 Cvičenie 19 - BIKE-100: od materiálu po viacúrovňový MRP

**Cieľ:** Rozpracovať ucelený scenár z prezentácie SAP PP na základe testovacieho bicykla.

**Predpoklady:** Modelové hodnoty nižšie; v ERP iba ekvivalentné povolené dáta lektora. 🟢/🟠/🔵

| Pole | Testovacia hodnota |
|---|---|
| Materiál | BIKE-100, hotový výrobok FERT |
| Závod | 1000 |
| Sklad surovín / výrobkov | RM01 / FG01 |
| Kusovník | Alternatíva 01 |
| Routing | 500001 |
| Výrobná verzia | 0001, dávka 1 až 100 ks |
| MRP type / Lot size / Procurement type | PD / EX / E |
| PIR / voľná zásoba | 100 ks / 30 ks |

| Komponent | Na 1 BIKE-100 | Zásoba |
|---|---:|---:|
| RÁM-100 | 1 | 50 |
| KOLESO-100 | 2 | 100 |
| REŤAZ-100 | 1 | 80 |
| SEDLO-100 | 1 | 65 |

1. Zobrazte materiál a BOM cez `MM03`, `CS03`, routing a pracovisko cez `CA03`, `CR03`. Preverujte údaje, ktoré reálne máte, nie vymyslené ID objektu.
2. Modelovo vytvorte požiadavku PIR 100 ks, zvoľte `MD61` iba v povolenom tréningovom systéme. Inak využite `MD63` alebo zadanie na papieri.
3. Zobrazte `MD04` pred plánovaním. Vypočítajte potrebu BIKE-100 a komponentov.
4. Ak je povolený cvičný beh MRP, podľa pokynov lektora vykonajte `MD02` pre pridelený materiál; `MD01` je širší plánovací beh a nepatrí do bežného zobrazenia. Následne skontrolujte `MD04` a plánovanú zákazku.
5. Porovnajte konkrétne množstvá s výsledkom, bez termínových posunov, ďalších potrieb, príjmov, scrap či zaokrúhľovania v modeli.

**Očakávaný výstup:** Materiálová potreba výrobnej dávky, pokrytie komponentov a zoznam otvorených potrieb.

<details>
<summary>✅ Riešenie</summary>

Čistá potreba BIKE-100 = 100 - 30 = **70 ks**. Dávka 70 je v rozsahu verzie 0001, ak sú dátumy a ostatné podmienky platné.

| Komponent | Hrubá potreba | Zásoba | Nedostatok |
|---|---:|---:|---:|
| RÁM-100 | 70 × 1 = 70 | 50 | **20** |
| KOLESO-100 | 70 × 2 = 140 | 100 | **40** |
| REŤAZ-100 | 70 × 1 = 70 | 80 | **0** |
| SEDLO-100 | 70 × 1 = 70 | 65 | **5** |

Pri predpokladanej stratégii, bez ďalších prvkov, model ukazuje 70 ks výroby. SAP plánovacie výsledky môžu ovplyvňovať ďalšie požiadavky, príjmy, termíny, veľkosť dávky a konfigurácia.

</details>

### 🏗️ Cvičenie 20 - BIKE-100: kapacita a prevod plánovanej zákazky

**Cieľ:** Posúdiť, či je návrh MRP uskutočniteľný a prejsť na výrobnú zákazku.

**Predpoklady:** Dávka 70 ks, pracovisko MONT-A, 8 min/kus, nastavovací čas 120 min a jedna zmena 480 min. 🟢/🟠/🔵

1. Vypočítajte kapacitnú potrebu a preťaženie. Porovnajte s `CM01`, ak je prístupná.
2. Navrhnite dve reálne alternatívy: napríklad inú zmenu alebo schválené alternatívne pracovisko. Pri rozdelení na dávky zahrňte ďalšie nastavenie.
3. Po doplnení komponentov a preverení kapacity v školskom systéme skontrolujte plánovanú zákazku a zobrazenie `MD04`. V povolenej simulácii alebo po výslovnom súhlase lektora vykonajte individuálny prevod cez `CO40` (alternatívne cez `MD04` podľa dostupnej cesty).
4. V `CO03` zobrazte vzniknutú testovaciu zákazku. `CO02` vykonáva zmenu; uvoľnenie je dovolené iba v autorizovanom testovacom klientovi po vyriešení výnimiek. `CO03` slúži na zobrazenie a kontrolu stavu.
5. Naplánujte kroky výdaj 261, potvrdenie `CO11N`, príjem 101 a kontrolu `COOIS` - bez duplicitného účtovania. Neočakávajte doklad, kým nebol skutočne vytvorený.

**Očakávaný výstup:** Rozhodnutie o kapacite a zdokumentovaná postupnosť stavov. Žiadny zásah do produkcie.

<details>
<summary>✅ Riešenie</summary>

70 × 8 + 120 = **680 minút**; oproti 480 minútam ide o preťaženie **200 minút**. Dvojdávkový variant 35 + 35 ks by potreboval 2 × (120 + 35 × 8) = 800 minút celkovo, po 400 minút na každej z dvoch samostatných zmien. Zvyšuje počet nastavení, preto nie je automaticky najlepšou voľbou.

MRP, kapacitná kontrola, skonvertovaná zákazka, uvoľnenie, výdaj, potvrdenie a príjem sú rozdielne kroky. Ak simulácia povoľuje iba prezeranie, tieto kroky riešte modelovo.

</details>

### 🔎 Cvičenie 21 - BIKE-100: prečo MRP navrhuje 60 kolies?

**Cieľ:** Diagnostikovať rozdiel medzi zjednodušeným výpočtom a skutočným návrhom systému.

**Predpoklady:** Model z prezentácie. Hrubá potreba 140 kolies, pôvodná zásoba 100, modelová čistá potreba 40; systém ukazuje návrh 60. 🟢/🟠

1. Najprv porovnajte rovnaký materiál, závod, obdobie a jednotky v `MD04`.
2. Overte disponibilnú zásobu k termínu, ďalšie potreby a rezervácie, očakávané príjmy, termíny, bezpečnostnú zásobu, MRP type a lot size.
3. V `CS03` overte platnú alternatívu BOM, základné množstvo a počet kolies. Preverte výrobnú verziu a relevantné dátumy.
4. Navrhnite dve hypotézy vysvetľujúce 60 kusov bez zásahu do dát. Odlíšte hypotézu od potvrdenej príčiny.
5. Zaznamenajte dôkaz a až následne návrh testu v autorizovanom tréningovom prostredí.

**Očakávaný výstup:** Dve vysvetlenia, zoznam kontrol a jasná hranica medzi očakávaným a potvrdeným výsledkom.

<details>
<summary>✅ Modelové riešenie</summary>

Návrh **60 kolies** nie je automaticky chyba. Napríklad včas dostupných môže byť len 80 ks (140 - 80 = 60), alebo vznikla ďalšia potreba 20 ks (140 + 20 - 100 = 60). Príčinu musí preukázať časový zoznam `MD04`, kusovník a nastavenia - sami si ju nevymýšľame.

</details>

## 🎯 Ďalšie precvičenie po základnom scenári

- Zmeňte termín potreby, nie iba množstvo. Porovnajte čisté potreby pred a po zmene príjmu.
- Vypočítajte kapacitný konflikt pre 75 a 100 ks.
- Modelujte chybnú jednotku BOM, napríklad základné množstvo 10 ks, a odlíšte ju od skutočnej spotreby.
- Rozlíšte `CO03` a `COOIS` pri kontrole jednej zákazky a väčšieho zoznamu.
- Porovnajte ECC a Fiori podľa konkrétnej dostupnej aplikácie v triale, nie podľa predpokladanej úplnej zhody.
- Pripravte test prípadu neplatnej výrobnej verzie, chýbajúcej kapacity a duplicitného pohybu 261.

## ✅ Záverečný kontrolný zoznam

- [ ] Viem bezpečne zvoliť prostredie a čítacie transakcie.
- [ ] Mám rozlíšený SAP účet, IDES ECC a S/4HANA Cloud Trial.
- [ ] Rozumiem rozdielu medzi kmeňom materiálu, BOM, routingom, pracoviskom a výrobnou verziou.
- [ ] Overil som dopyt, včasné pokrytie zásob a čistú potrebu.
- [ ] Viem vysvetliť rozdiel medzi MRP, plánovanou a výrobnou zákazkou.
- [ ] Prepočítal som kapacitu, skutočný výstup, nepodarky, príjem a výdaj.
- [ ] Viem dokumentovať odchýlku bez neautorizovaného zásahu do produkcie.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Slovensko](https://www.sap.com/sk/index.html)
2. [SAP Universal ID](https://www.sap.com/account/universal-id.html) a [registrácia SAP ID](https://account.sap.com/registration/)
3. [SAP S/4HANA Cloud Public Edition Trial - rozsah, trvanie a obmedzenia](https://www.sap.com/products/erp/s4hana/trial.html)
4. [SAP Help - Creating Favorites, SAP Easy Access](https://help.sap.com/saphelp_em900/helpdata/en/4d/66c25f643461bee10000000a42189b/content.htm)
5. [SAP Learning - moderné simulácie Demo, Practice, Test](https://learning.sap.com/courses/delivering-customized-learning-with-WalkMe-learning-arc/creating-simulations) (nejde o dokumentáciu historického SAP Tutor)
6. [SAP Help - Display Material, MM03 v ECC](https://help.sap.com/docs/SAP_ERP/5252d489c1e54048a42440b5b4d7e551/16a45fdd744c4ef8ad489e42e78f1ce3.html)
7. [SAP Help - zobrazenie kusovníka CS03](https://help.sap.com/docs/SUPPORT_CONTENT/abap/3353523627.html)
8. [SAP Help - Routing Display, CA03](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/69c3a05bb8d44f02bdd2abe5e822da8e/dd24bf53d25ab64ce10000000a174cb4.html)
9. [SAP Help - CR03 Display Work Center](https://help.sap.com/docs/SCMCSLMPC/d9bb3b5ddc0945d491068fad15060d5c/20fb1167ac1142eab9c3a73f70f092f5.html)
10. [SAP Help - Transakcie PP-MRP v SAP ERP 6.0 EHP8, MD02 a MD04](https://help.sap.com/docs/SAP_ERP_SPV/85d3fce10e264972a0155c8b46ecf93b/f3a9ce5314894208e10000000a174cb4.html)
11. [SAP Help - PIR Maintenance, MD61/MD62/MD63](https://help.sap.com/docs/SUPPORT_CONTENT/erpman/3138698206.html)
12. [SAP Help - Carrying Out MRP Live](https://help.sap.com/docs/PRODUCT_ID/fe39e10a9a864a8f8dc9537704f0fa13/fc978151e191e44fe10000000a44176d.html)
13. [SAP Learning - Kmeňové dáta pre tvorbu výrobných zákaziek](https://learning.sap.com/courses/manage-production-orders-in-sap-s-4hana-manufacturing/analyzing-the-master-data-relevant-to-create-production-orders)
14. [SAP Help - Order Information System v ERP, COOIS](https://help.sap.com/docs/SAP_ERP/698b19fa88b846359bc611f11184c810/e804b753128eb44ce10000000a174cb4.html)
15. [SAP Help - SAPMEINT How-To-Guide, CO01, CO02, CO03 a cesta menu](https://help.sap.com/doc/ef0a2d2ff87a4e1dbae203a25a29822b/15.1/en-US/sap_me_meint_how_to_guide_en.pdf#page=184)
16. [SAP Help - Kapacitné plánovanie, CM01](https://help.sap.com/docs/SUPPORT_CONTENT/erpman/3138697924.html)
17. [SAP Help - CO11N a MIGO](https://help.sap.com/docs/SAP_ERP/39d6d7a325d04826b95328b25fad91ab/86cec353b677b44ce10000000a174cb4.html)
18. [SAP Help - Podporované pohyby materiálu 101, 102, 261, 262](https://help.sap.com/docs/IRPA_S4HANA/18862e3cddb74ce7ac751f49e568c1e0/a99a1bcb969f4939957469ea7d251e78.html)
19. [SAP Learning - SAP S/4HANA Manufacturing, prehľad funkčných oblastí](https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/what-is-sap-s-4hana-manufacturing_e287259e-1495-4384-a1cb-d77c107646d0)
20. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)
21. [SAP Learning Hub - praktické výukové systémy](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems)
22. [SAP Help - SAP ERP Inventory Manager, ME23N a MIGO](https://help.sap.com/docs/SAP_Inventory_Manager/3f02d437a7d94ec88ecb2f1f5b1d687d/efe30c7e0b6f4cc69c8ed2d19c16ea91.html)
23. [SAP Help - Conversion of Planned Orders to Production Orders, CO40](https://help.sap.com/docs/SAP_ERP/349992fb60854a62a264d716ad5c8f54/e4756954b0a1043de10000000a441470.html)

SAP, SAP ERP, SAP S/4HANA, SAP Fiori a ďalšie názvy produktov sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislý vzdelávací materiál nie je sponzorovaný ani schválený SAP.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP PP - Production Planning](SAP_PP_Production_Planning.md) | [SAP Moduly Lab](../README.md)
