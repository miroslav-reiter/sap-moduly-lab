# 🧪 SAP PM - Plant Maintenance: Praktické cvičenia

Praktický pracovný zošit k modulu **SAP PM (Plant Maintenance)** pre začiatočníkov aj študentov, ktorí si chcú precvičiť evidenciu technických objektov, plánovanie a kontrolu nákladov na údržbu zariadení. Nadväzuje na [hlavný materiál SAP PM](SAP_PM_Plant_Maintenance.md) a ponúka praktické úlohy od orientácie po integrovaný podnikový prípad.

SAP PM v klasickom SAP ERP (ECC) podporuje údržbu technického majetku. V SAP S/4HANA patrí do oblasti Asset Management / EAM. Tieto úlohy precvičujú prácu s evidenciou a plánovaním, nie fyzickú opravu ani rozhodovanie o bezpečnosti zariadenia.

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
| Zariadenie / funkčné miesto | EQ-P01 / FL-ASM-PUMP |
| Výrobná linka / výrobok | WC-ASM / FG-100 |
| Pracovisko údržby / skupina plánovačov | WC-MNT / M01 |
| Náhradné diely | SP-100 (48 €/ks), potrebné 2 ks |
| Plánovaná práca | 3 h × 35 €/h |
| Externá služba | 120 € |
| Počítadlo prevádzkových hodín | 1 460 h, posledná údržba 1 200 h, interval 300 h |
| Nominálna dostupnosť technikov | 6 h na zmenu |

Hodnoty sú modelové bez DPH, réžie a ďalších účtovných pravidiel. Identifikátory nie sú prednastavené v živých systémoch. Každý variant je samostatný, pokiaľ je uvedená nadväznosť.

## I. 🖥️ Orientácia a evidencia objektov

### 🧭 Cvičenie 1 - Orientácia v údržbe a oprávnenia

**Cieľ:** Určiť prostredie a vhodnú pracovnú rolu.

**Predpoklady:** 🟢/🟠; [spoločná orientácia SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md).

1. Skontrolujte verziu, mandant a pridelené výukové oprávnenia.
2. Nájdite oblasť Plant Maintenance alebo Asset Management a označte roly technik, plánovač a schvaľovateľ.
3. Rozlíšte zobrazenie `IW33`, vytvorenie `IW21`, `IW31` a potvrdenie `IW41`.

**Očakávaný výstup:** Tabuľka rolí, prostredia a režimov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`IW33` zobrazuje zákazku; `IW21` vytvára hlásenie, `IW31` zákazku a `IW41` potvrdenie. Zobrazenie dát nenahrádza odborné posúdenie bezpečnosti.

</details>

### 📍 Cvičenie 2 - Technická hierarchia (IL03, IE03)

**Cieľ:** Rozlíšiť funkčné miesto a individuálne zariadenie.

**Predpoklady:** 🟢/🟠; spoločné údaje.

1. Nakreslite FL-ASM (linka), FL-ASM-PUMP (funkčná pozícia) a EQ-P01 (konkrétne zariadenie).
2. V pridelenom systéme zobrazte funkčné miesto v `IL03` a zariadenie v `IE03`; overte priradenie, závod a identifikáciu.
3. Predstavte si výmenu EQ-P01 za EQ-P02 a zaznamenajte, čo zostáva a čo sa mení.

**Očakávaný výstup:** Hierarchia a dva kontrolné riadky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

FL-ASM-PUMP opisuje pozíciu. História individuálneho EQ-P01 sa zachová a jeho náhrada je nový alebo iný objekt EQ-P02. Priradenie sa preveruje podľa dátumu.

</details>

### 🔍 Cvičenie 3 - Kvalita kmeňových údajov

**Cieľ:** Overiť, že sa hlásenie priradí správnemu objektu.

**Predpoklady:** 🟢/🟠; model dvoch zariadení EQ-P01 závod 1100 a EQ-P01X závod 1200.

1. Porovnajte údaje z `IE03` pre lektorom pridelený objekt a offline výpis.
2. Zaznamenajte závod, funkčné miesto, pracovisko, identifikáciu a stav.
3. Navrhnite postup pri zámene podobných identifikátorov. Nerozhodujte podľa názvu zariadenia.

**Očakávaný výstup:** Kontrolný zoznam dát a stop pravidlo.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Zhodný typ zariadenia nenahrádza jednoznačný identifikátor, závod ani účinné priradenie. Pri rozpore treba potvrdiť objekt s vlastníkom dát.

</details>

### 📟 Cvičenie 4 - Počítadlo a následný termín

**Cieľ:** Vypočítať zjednodušený odhad údržby.

**Predpoklady:** 🟠; model 1 200 h, interval 300 h, aktuálnych 1 460 h.

1. Vypočítajte cieľový stav počítadla a zostávajúce hodiny.
2. Pri využití 20 h/deň a 10 h/deň určte odhad do termínu.
3. Uveďte, prečo SAP plánovací interval môže vyžadovať ďalšie údaje, napríklad smerovanie počítadla a prognózu.

**Očakávaný výstup:** Dva scenáre termínu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Cieľ 1 500 h, zostáva 40 h. Variant 20 h/deň je 2 dni, 10 h/deň 4 dni. Nie je to záväzný termín ani pokyn na ďalšiu prevádzku.

</details>

### 📅 Cvičenie 5 - Zobrazenie plánu údržby (IP03)

**Cieľ:** Oddeliť preventívny plán od vykonanej práce.

**Predpoklady:** 🟢/🟠; lektorom pridelený plán alebo model posledný plánovaný termín 1.6., interval 30 kalendárnych dní.

1. V `IP03` zobrazte existujúci plán a zaznamenajte predmet, cyklus, termín a súvisiacu položku, pokiaľ sú dostupné.
2. V modelovom variante predpokladajte nulový posun: vypočítajte ďalší plánovaný dátum.
3. Porovnajte plánovaný termín so skutočným potvrdením zásahu; nevytvárajte nový plán bez schválenia.

**Očakávaný výstup:** Kontrolný list plánu a dátum.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Model 1.6. + 30 dní = 1.7. Skutočné termínovanie môže zohľadniť kalendár, toleranciu, parametre a potvrdenia. Záznam plánu nie je dôkaz realizácie.

</details>

## II. 🚨 Porucha, plánovanie, zákazka

### 🚨 Cvičenie 6 - Hlásenie poruchy (IW21)

**Cieľ:** Zdokumentovať pozorovanie bez domýšľania príčiny.

**Predpoklady:** 🟠/🔵; EQ-P01, testovací záznam hluku a zastavenia.

1. Pripravte formulár: objekt, čas zistenia, pozorovaný prejav, dopad na linku, stav príčiny a kontaktná rola.
2. Priraďte prioritu podľa lektorom schváleného modelu a označte, že odborné rozhodnutie o ďalšej prevádzke patrí zodpovednej osobe.
3. `IW21` použite iba v oprávnenom školskom klientovi; inak odovzdajte offline formulár.

**Očakávaný výstup:** Hlásenie s presnou identifikáciou a bez domnienky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Nepravidelné zastavenie je prejav; chyba ložiska by bola iba hypotéza bez overenia. Hlásenie nezakladá povolenie fyzického zásahu.

</details>

### 🧾 Cvičenie 7 - Triedenie hlásení a prioritizácia

**Cieľ:** Rozhodnúť o poradí evidencie podľa testovacieho pravidla.

**Predpoklady:** 🟠; model A odstávka, B obmedzenie, C kozmetická chyba, D neznáme riziko.

1. Zoraďte A-C podľa definovaného modelu 1 odstávka, 2 obmedzenie, 3 nízky dopad.
2. Pri D bez posúdenia rizika určte ďalší krok, nie vymyslenú prioritu.
3. Vytvorte stĺpce priorita, vlastník, požadované rozhodnutie a dôkazy.

**Očakávaný výstup:** Triediaca tabuľka.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A1, B2, C3. D eskalovať na kompetentného pracovníka, pretože neisté riziko nemožno svojvoľne označiť ako nízke.

</details>

### 📋 Cvičenie 8 - Plán zákazky údržby (IW31)

**Cieľ:** Oddeliť navrhnuté operácie, zdroje a náklady.

**Predpoklady:** 🟠/🔵; model spoločných údajov.

1. Navrhnite administratívnu zákazku s cieľom diagnostika a schválený technický zásah; operatívne metódy určí odborník.
2. Uveďte úlohu, potrebné 3 h technika, 2 diely a službu; vypočítajte náklady.
3. `IW31` použite iba po povolení, v správnom type zákazky podľa lektora, nič neuvoľňujte bez schválenia.

**Očakávaný výstup:** Plánovaný formulár a kalkulácia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

3×35 + 2×48 +120 = 321 €. Plán nie je skutočný výdaj ani účtovanie.

</details>

### 📦 Cvičenie 9 - Rezervácia oproti skutočnému výdaju

**Cieľ:** Vypočítať dostupnosť dielov bez druhého výdaja.

**Predpoklady:** 🟠; potrebné 2 SP-100, fyzická zásoba 5, iná schválená rezervácia 4, bez ďalších príjmov.

1. Zistite modelovo voľné množstvo po inej rezervácii.
2. Vypočítajte nedostatok pre svoju zákazku.
3. Navrhnite kontrolu zásob a obstarávania, odlíšte rezerváciu od materiálového dokladu.

**Očakávaný výstup:** Výpočet chýbajúceho komponentu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

5-4=1 ks, na 2 ks chýba 1. Účtovanie alebo rezervácia v SAP závisia od kategórie zásob a konfigurácie. Samotná rezervácia nepreukazuje spotrebu.

</details>

### ⏱️ Cvičenie 10 - Kapacitný konflikt a termín

**Cieľ:** Preveriť pracovnú kapacitu bez zmeny plánu výroby.

**Predpoklady:** 🟠; WC-MNT dostupných 6 h na zmenu, úlohy A 3h, B 2h, C 2h.

1. Vypočítajte potrebu a preťaženie.
2. Uvažujte, že C môže byť po schválení presunutá na ďalšiu zmenu. Vypočítajte nové využitie oboch zmien.
3. Zaznamenajte, ktoré obmedzenia overiť pred skutočným termínovaním.

**Očakávaný výstup:** Kapacitný prehľad a variant.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

7 h potreby, preťaženie 1 h; po presune C prvá zmena 5/6 = 83,3 %, ďalšia 2/6 = 33,3 %. Pred realizáciou preveriť zdroje, kvalifikáciu, dostupnosť a povolenia.

</details>

### 🗓️ Cvičenie 11 - Odstávka a väzba na SAP PP

**Cieľ:** Odhadnúť konflikt termínov bez fyzickej intervencie.

**Predpoklady:** 🟠; linka WC-ASM, plán 20 min príprava + 6 min/kus, kapacita 360 min, odstávka 90 min.

1. Vypočítajte maximálnu sériu pred odstávkou a po odpočte odstávky, predpokladajte jednu prípravu v dostupnom čase.
2. Zistite, či sa dávka 50 ks zmestí do skrátenej zmeny.
3. Navrhnite eskaláciu na plánovača PP; neprehlasujte bezpečnostné posúdenie údržby.

**Očakávaný výstup:** Dve kapacitné hodnoty a konflikt termínu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Pred odstávkou floor((360-20)/6)=56 ks; po odstávke floor((270-20)/6)=41 ks. Dávka 50 potrebuje 320 min, chýba 50 min. Zmena výrobného plánu je oddelené rozhodnutie.

</details>

### 📝 Cvičenie 12 - Zobrazenie zákazky (IW33)

**Cieľ:** Odlíšiť plánované a skutočné údaje a stavy.

**Predpoklady:** 🟢/🟠; existujúca pridelená zákazka.

1. Otvorte `IW33` s prideleným číslom, overte referenčný technický objekt a súvisiace hlásenie.
2. Zaznamenajte plánované operácie, termín, komponenty a dostupný stav/tieto údaje simulujte offline.
3. Označte, ktoré doklady preveríte, ak sa ukončenie práce alebo výdaj ešte nepreukázali.

**Očakávaný výstup:** Kontrolný záznam bez úpravy.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Číslo a plán zákazky nezaručujú realizáciu. Potvrdenia, materiálové pohyby a účtovné údaje treba preveriť samostatne.

</details>

## III. 📊 Potvrdenie, odchýlky a integrácia

### 🛠️ Cvičenie 13 - Potvrdenie práce a nákladová odchýlka (IW41)

**Cieľ:** Porovnať plán 3 h a skutočnosť 4 h.

**Predpoklady:** 🟠/🔵; 35 €/h, 2 diely po 48 €, služba 120 €.

1. Modelovo vypočítajte skutočné náklady a zmenu oproti cvičeniu 8.
2. Pripravte potvrdenie s reálne evidovaným časom, osobou/rolou, technickým nálezom a prípadnými dôvodmi zmeny.
3. `IW41` vykonajte len v pridelenom testovacom prostredí na schválených údajoch; neprepisujte skutočnú prácu plánom.

**Očakávaný výstup:** Výpočet a záznam odchýlky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

4×35+96+120=356 €, oproti 321 € o +35 €, približne 10,9 %. Skutočné účtovanie sa môže líšiť.

</details>

### 📈 Cvičenie 14 - Priemerná doba opravy

**Cieľ:** Vyhodnotiť ukazovateľ s jasnou definíciou.

**Predpoklady:** 🟠; ukončené poruchy, čisté doby obnovy 2, 5 a 3 h.

1. Vypočítajte priemer.
2. Variant: doby čakania 1, 2 a 0 hodín. Vypočítajte priemerné celkové trvanie pri zahrnutí čakania.
3. V reporte definujte, čo sa započítava; nedopočítavajte chýbajúce merania.

**Očakávaný výstup:** Dve porovnateľné metriky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

10/3=3,33 h; s čakaním 13/3=4,33 h. Zmenu nemožno interpretovať ako zhoršenie opravárenskej zručnosti bez toho, aby sa oddelilo čakanie.

</details>

### 📊 Cvičenie 15 - Dostupnosť zariadenia

**Cieľ:** Odhadnúť plánovanú vs. neplánovanú nedostupnosť.

**Predpoklady:** 🟠; sledovaných 100 prevádzkových h, 8 h neplánovaného výpadku, v tých 100h sa iné straty neuvažujú.

1. Vypočítajte podiel dostupných hodín.
2. Uveďte, ako by sa zmenila metrika pri odlišnom menovateli vrátane plánovaných odstávok.
3. Spíšte požiadavky na zdroj, kalendár, obdobie a stavy.

**Očakávaný výstup:** Metrika s definíciou.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

(100-8)/100 = 92 %. Iný menovateľ alebo zahrnutie plánovaných odstávok mení výsledok; treba popísať presnú metodiku.

</details>

### 🏁 Cvičenie 16 - Technické a finančné uzatvorenie

**Cieľ:** Preveriť stav pred ukončením zákazky.

**Predpoklady:** 🟠; technik nahlásil dokončenie, otvorená externá faktúra, skutočný výdaj dielov nepotvrdený.

1. Zapíšte tri kontrolné body: technický stav, logistické doklady a finančné doklady.
2. Zistite, čo ešte bráni definitívnemu finančnému uzavretiu.
3. Navrhnite roly, ktoré potvrdia technické dokončenie, náklady a vyúčtovanie podľa pravidiel.

**Očakávaný výstup:** Kontrolný zoznam s otvorenými bodmi.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Technické dokončenie nie je finančné uzavretie. Overiť faktúru, materiálové doklady aj pravidlo vyúčtovania; neoznačiť za ukončené iba podľa názvu stavu.

</details>

### ☁️ Cvičenie 17 - Integrovaný test a Fiori alternatíva

**Cieľ:** Prepojiť PM, MM, PP/CO a bezpečné režimy.

**Predpoklady:** 🟠; dostupná schválená dokumentácia alebo školský systém.

1. Vytvorte testovací scenár hlásenie, zákazka, kontrola kapacity/dielov, potvrdenie, náklady a uzavretie.
2. V referenčnej knižnici Fiori vyhľadajte aplikáciu pre údržbu podľa svojej edície a zaznamenajte rolu a dostupnosť.
3. Pre každý krok označte model, zobrazenie alebo lektorom schválený zápis a doklad, ktorý ho preukazuje.

**Očakávaný výstup:** Integračný kontrolný protokol.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Príklad zápisu: `IW21` hlásenie, `IW31` zákazka, `IW41` potvrdenie, `IW33` kontrola. Moderné aplikácie majú odlišné procesy a oprávnenia; Basic Trial nezaručuje dostupnosť EAM.

</details>

## ✅ Kontrolný zoznam pred odovzdaním

- [ ] Technický objekt a funkčné miesto overené
- [ ] Odlišujem evidenciu poruchy a potvrdenú príčinu
- [ ] Kapacita, plán a dostupnosť komponentov zdokumentované
- [ ] Plánované a skutočné náklady porovnané
- [ ] Technické ukončenie oddelené od finančného vyúčtovania
- [ ] Nevykonávam fyzické zásahy, produkčné ani neautorizované zápisy

## 📚 Oficiálne zdroje SAP

1. [SAP Service and Asset Manager - podporované transakcie (IW21, IW31, IW33, IW41, IL03, IE03)](https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager?locale=en-US&state=PRODUCTION&version=2511.1)
2. [SAP Help - Maintenance Order, IW31/IW32/IW33](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9a02a02d849d4b38a7320d94a71d2a22/b1b69953d1ddb27ae10000000a423f68.html)
3. [SAP Help - SAP Work Manager Configuration Guide, strana 8 (IW41)](https://help.sap.com/doc/1e75dc7e7ebd4c81aae4deb3c12b9fd7/6.4.0/en-US/loioec4475d464fd49b88b17c6caaec9fb5f.pdf#page=8)
4. [SAP Help - Display Maintenance Item, IL03/IE03](https://help.sap.com/docs/SAP_ERP/a42179879e964bed83862a727d6191bb/9755195b6e34400e85886b13220ea458.html?q=IK03)
5. [SAP Help - Display Maintenance Plan, IP03](https://help.sap.com/docs/SAP_ERP_SPV/89724bcd4ce94b8c886f27bee89f9953/cba0b9537cceb44ce10000000a174cb4.html)
6. [SAP Help - ECC Display Maintenance Order, IW33](https://help.sap.com/docs/SAP_ERP/7732262d25a44fa3bfc1b67cb7f2640e/28d6b65334e6b54ce10000000a174cb4.html)
7. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

*Samostatný vzdelávací materiál. Uvedené výsledky výpočtov sú modelové a boli skontrolované offline; nie sú potvrdením vykonania transakcií v živom SAP systéme.*

[⬅️ SAP Moduly Lab](../README.md) | [Hlavný materiál SAP PM](SAP_PM_Plant_Maintenance.md)
