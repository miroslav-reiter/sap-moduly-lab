# 🧪 SAP MM - Materials Management: Praktické cvičenia

Pracovný zošit k materiálovému hospodárstvu a nákupu v SAP ERP (ECC) a SAP S/4HANA. Sleduje praktický proces Procure-to-Pay (P2P), od potreby komponentov po dodávku, faktúru a kontrolu záväzku. Nadväzuje na [hlavný materiál](SAP_MM_Materials_Management.md).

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
| Závod / sklad surovín | 1100 / RM01 |
| Nákupná organizácia / skupina | P100 / 010 |
| Hotový výrobok / komponent | FG-100 (montážna súprava) / RM-210 (bočnica) |
| Potreba výroby | 50 ks FG-100 × 2 ks RM-210 = 100 ks |
| Voľná zásoba RM-210 | 60 ks |
| Objednávka na doplnenie RM-210 | 40 ks, 12 EUR/ks, termín 15.1. |
| Dodávatelia | LAB-SUP-A, LAB-SUP-B (modelové identifikátory) |
| Dátum výpočtu | 10.1., ceny bez DPH |

| Ponuka | Cena / ks | Doprava spolu | Termín |
|---|---:|---:|---|
| LAB-SUP-A | 12 EUR | 20 EUR | 14.1. |
| LAB-SUP-B | 11 EUR | 30 EUR | 19.1. |

Každé cvičenie začína uvedeným stavom, pokiaľ výslovne nenadväzuje na predchádzajúce. Pre výpočty nepoužívame DPH, inú spotrebu, cenové zaokrúhľovanie, ďalšie náklady ani automatickú toleranciu, ak nie je uvedená. Identifikátory nie sú garantované v IDES ani triale. Pri živom cvičení použite pridelené ekvivalenty.

## I. 🧭 Orientácia a kmeňové dáta

### 🧭 Cvičenie 1 - Výukové prostredie a navigácia

**Cieľ:** Nájsť nákupný a skladový proces bez neúmyselného zápisu.

**Predpoklady:** 🟢 alebo 🟠; pridelené GUI, Fiori alebo hlavný materiál.

1. Zaznamenajte verziu prostredia, mandant a pridelenú rolu; v GUI vyhľadajte Materials Management a Purchasing.
2. Rozdeľte agendu na kmeň materiálu, požiadavky, objednávky, príjem a faktúry; vyberte len povolený nástroj.
3. Vysvetlite, prečo nákupné doklady a finančné údaje potrebujú odlišné oprávnenia.

**Očakávaný výstup:** Mapa procesných oblastí a uvedený typ výukového prostredia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Materiál MM03, požiadavka ME53N, objednávka ME23N, faktúra MIR4 slúžia na kontrolu zodpovedajúcich objektov. Bez prístupu postačuje mapa; účet SAP.com sám neprideľuje ERP rolu.

</details>

### 🏢 Cvičenie 2 - Organizačné jednotky pri nákupe

**Cieľ:** Rozlíšiť účtovný okruh, závod, sklad a zodpovednosť nákupcu.

**Predpoklady:** 🟠; model 100/1000/1100/RM01/P100/010.

1. Zostavte tabuľku rolí jednotlivých jednotiek.
2. V modelovej požiadavke omylom vymeňte závod 1100 za 1200. Zaznamenajte, čo treba pred objednaním skontrolovať.
3. Určte organizačný rozsah ceny dodávateľa a kto preverí zmenu.

**Očakávaný výstup:** Rozhodnutie o správnom rozsahu objednávky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

1000 je účtovný okruh; 1100 logistický závod; RM01 skladové miesto, P100 nákupná organizácia, 010 skupina. Pri závode 1200 nemožno predpokladať rovnaké dáta materiálu, zásoby ani nákupné priradenie. Opravte model, nie produkčné nastavenie.

</details>

### 📦 Cvičenie 3 - Zobrazenie materiálu (MM03)

**Cieľ:** Skontrolovať jednotku, závodové a nákupné údaje komponentu.

**Predpoklady:** 🟢; existujúci testovací materiál a závod, alebo offline kartička.

1. Zobrazte materiál RM-210 alebo pridelený ekvivalent v MM03 a vyberte dostupné relevantné pohľady.
2. Zapíšte základnú a prípadnú objednávaciu jednotku, nákupnú skupinu, zásobovacie údaje a dodaciu dobu.
3. Ak dodávateľ balí po 10 ks, spočítajte, koľko celých balení treba na 40 ks.

**Očakávaný výstup:** Kontrolná karta s jednotkami a závodom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

40 / 10 = **4 balenia**. Ak je v SAP už objednávacia jednotka balenie, nepíšte 40 balení; overte konverziu kmeňa.

</details>

### 🤝 Cvičenie 4 - Dodávateľ a Business Partner

**Cieľ:** Identifikovať všeobecné, nákupné a finančné údaje dodávateľa.

**Predpoklady:** 🟢 zobrazovací režim alebo 🟠 offline.

1. Porovnajte údaje LAB-SUP-A pre závod 1100 a nákupnú organizáciu P100.
2. V ECC pracujte s prideleným zobrazením dodávateľa; v S/4HANA použite BP len v režime zobrazenia, ak je povolený.
3. Navrhnite kontrolu platnosti dodávateľa, meny, platobnej podmienky a prípadného bloku.

**Očakávaný výstup:** Kontrolný zoznam pred vystavením PO bez osobných alebo bankových údajov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

FLVN00 predstavuje finančnú dodávateľskú rolu, FLVN01 nákupnú v S/4HANA. Dodávateľ evidovaný len všeobecne nemusí mať potrebný rozsah údajov; nákupca nesmie rušiť blok bez schválenia.

</details>

### 🏷️ Cvičenie 5 - Nákupný informačný záznam (ME13)

**Cieľ:** Rozlíšiť cenu dodávateľa, platnosť a cenovú jednotku.

**Predpoklady:** 🟢/🟠; model cenníka a pridelený informačný záznam.

1. Zobrazte v ME13 existujúce spojenie materiálu a dodávateľa pre relevantný rozsah.
2. Preverte, či ponuka 120 EUR znamená 120 EUR/ks alebo 120 EUR/10 ks.
3. Vypočítajte cenu 40 ks pri platnej cene 120 EUR / 10 ks a porovnajte ju s ponukou A.

**Očakávaný výstup:** Kontrolný výpočet ceny a jednotky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

120 / 10 = 12 EUR/ks; 40 × 12 = **480 EUR**. Platnosť, mena, cenová jednotka a nákupné podmienky majú význam; zobrazenie info record neznamená automatické schválenie objednávky.

</details>

## II. 🛒 Nákupná požiadavka a objednávka

### 🧮 Cvičenie 6 - Potreba z plánovania a nákupná požiadavka

**Cieľ:** Odvodiť čistú potrebu komponentu a rozlíšiť ju od záväzku.

**Predpoklady:** 🟠; spoločný model, príjmy v termíne 0 ks.

1. Vypočítajte hrubú potrebu RM-210 pre 50 ks výrobku.
2. Odpočítajte voľnú zásobu 60 ks; variant: 10 ks je blokovaných a nie je v 60 ks voľnej zásoby.
3. V existujúcej testovacej požiadavke si v ME53N overte materiál, množstvo, termín a závod.

**Očakávaný výstup:** Tabuľka hrubej a čistej potreby a vysvetlenie PR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Hrubá potreba 50 × 2 = 100 ks; čistá potreba **40 ks**. Blokovanú zásobu nepripočítavajte k voľnej. Nákupná požiadavka je interný návrh; nie je potvrdená objednávka ani fyzický príjem.

</details>

### 🔍 Cvičenie 7 - Porovnanie zdrojov obstarania

**Cieľ:** Prijať rozhodnutie podľa celkových nákladov a termínu.

**Predpoklady:** 🟠; dve testovacie ponuky z tabuľky.

1. Pre obe ponuky vypočítajte cenu 40 ks vrátane dopravy.
2. Porovnajte termín 15.1. s dostupnými dodacími termínmi; identifikujte lacnejšiu ponuku a termínovo vyhovujúcu.
3. Zdokumentujte návrh, alternatívu a informácie, ktoré musí schváliť nákupca.

**Očakávaný výstup:** Porovnanie ceny a rizika oneskorenia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A: 40 × 12 + 20 = 500 EUR; B: 40 × 11 + 30 = 470 EUR. B je o 30 EUR lacnejšia, ale mešká o 4 dni voči potrebe; A spĺňa termín. Doprava je v modeli analytický údaj, nie automaticky konkrétna podmienka PO.

</details>

### 📝 Cvičenie 8 - Nákupná požiadavka (ME51N, ME53N)

**Cieľ:** Pripraviť konzistentný návrh potreby bez náhodných zmien.

**Predpoklady:** 🟠/🔵; pridelený materiál, typ dokladu a oprávnenie lektora.

1. Pripravte položku 40 ks RM-210, závod 1100, termín 15.1. a nákupnú skupinu 010.
2. Ak je povolený testovací zápis, po kontrole lektorom vytvorte požiadavku v ME51N; inak vyplňte modelový formulár.
3. Po autorizovanom zápise zobrazte požiadavku v ME53N a porovnajte údaje; overte, či termín a množstvo sú správne.

**Očakávaný výstup:** Modelový alebo reálny testovací záznam PR s označením režimu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Požiadavka má 40 ks a termín 15.1. Nesmie sa zamieňať s PO; konkrétny typ požiadavky a schvaľovanie závisia od systému. Číslo dokladu uveďte len po skutočnom zápise.

</details>

### 🛒 Cvičenie 9 - Objednávka s referenciou (ME21N, ME23N)

**Cieľ:** Naviazať potvrdenú potrebu na dodávateľa a sledovanie plnenia.

**Predpoklady:** 🟠/🔵; schválený testovací nákupný scenár.

1. Pripravte objednávku na dodávateľa A, 40 ks za 12 EUR, dodanie 14.1. a P100/1100.
2. Preverte základ položky, cenovú jednotku a referenciu na požiadavku; typ dokladu a schválenie určí lektor. V ME21N vytvorte iba autorizovaný testovací doklad.
3. Otvorte ME23N po autorizovanom zápise, prípadne skontrolujte modelovú kartu PO a stav otvoreného množstva.

**Očakávaný výstup:** Objednávka a jej kontrola pred príjmom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Hodnota položky 40 × 12 = **480 EUR**, otvorených je 40 ks. Doprava 20 EUR sa započíta len podľa zadaných podmienok; pri cvičení príjmu a faktúry ju ďalej neuvažujeme.

</details>

### ⚖️ Cvičenie 10 - Nákup na sklad alebo do spotreby

**Cieľ:** Zvoliť správny účel a finančnú zodpovednosť.

**Predpoklady:** 🟠; model nákupu bočníc a servisnej činnosti.

1. Rozdeľte 40 ks komponentu RM-210 a servis stroja za 300 EUR podľa účelu.
2. Pri servise navrhnite pridelené nákladové stredisko, nie fiktívny G/L účet; preverujte, ako je evidované plnenie.
3. Zostavte kontrolné otázky pred vystavením dvoch položiek PO.

**Očakávaný výstup:** Rozhodnutie sklad/spotreba a potrebné kontrolné údaje.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Komponent na sklad je 480 EUR v modeli; služba má hodnotu 300 EUR a typicky smeruje k nákladovému objektu podľa nastavenia. Službu nepovažujte za bežnú skladovú zásobu. Konkrétne priradenie určí účtovná konfigurácia.

</details>

## III. 📦 Príjem, faktúra a kontrola

### 📥 Cvičenie 11 - Čiastočný príjem na objednávku (MIGO, ME23N)

**Cieľ:** Zosúladiť skutočne prijaté množstvo s referenčnou PO.

**Predpoklady:** 🟠/🔵; testovacia PO 40 ks, voľná zásoba 60 ks, prvý príjem 25 ks.

1. Overte PO a jej otvorených 40 ks; pred zápisom skontrolujte jednotku a dodací list.
2. V MIGO modelujte príjem 101 s referenciou na PO len v povolenom klientovi; inak spočítajte zmenu zásoby offline.
3. Zaznamenajte skutočný typ zásoby, materiálový doklad a históriu PO; predpokladajte voľnú zásobu len v našom modeli.

**Očakávaný výstup:** Zostatok zásoby a otvorená objednávka.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

60 + 25 = **85 ks**; otvorených 40 - 25 = **15 ks**. Čiastočný príjem nepotvrdzuje celé dodanie. Pri vstupe do kvality sa voľná zásoba nezvýši rovnakým spôsobom.

</details>

### ↩️ Cvičenie 12 - Reverzácia nesprávneho príjmu

**Cieľ:** Porozumieť storno dokladu bez manuálneho opravovania skladu.

**Predpoklady:** 🟠; po prvom príjme 25 ks sa zistí omyl 5 ks; model, nie pokyn na produkčné storno.

1. Zaznamenajte, že fyzicky prišlo iba 20 ks.
2. Vytvorte model korekcie -5 ks s referenciou na správny pôvodný doklad (101/102); v živom prostredí spôsob korekcie schváli lektor.
3. Prepočítajte čistý príjem, zásobu a otvorené množstvo.

**Očakávaný výstup:** Kontrolná tabuľka pred a po korekcii.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Čistý príjem 20 ks, voľná zásoba 80 ks, otvorené množstvo 20 ks. Konkrétny SAP spôsob čiastočnej korekcie závisí od dokladu, ďalších väzieb a účtovného obdobia; neúčtujte samostatný náhradný pohyb.

</details>

### 🧾 Cvičenie 13 - Three-way match a odchýlka faktúry (MIRO, MIR4)

**Cieľ:** Porovnať objednávku, príjem a faktúru podľa množstva a ceny.

**Predpoklady:** 🟠; samostatný scenár 40 ks PO ×12, prvý príjem25 ks, faktúra40 ks ×13.

1. Prepočítajte PO, hodnotu potvrdeného príjmu a faktúru; rozlíšte cenovú a množstevnú odchýlku.
2. Zaznamenajte, ktoré údaje by ste preverovali v ME23N a MIR4; MIRO iba v oprávnenom režime a podľa pokynov lektora.
3. Navrhnite kontaktovanie vlastníka PO a preverenie ďalšieho príjmu; nevytvárajte fiktívne potvrdenie.

**Očakávaný výstup:** Protokol troch dokladov a identifikované odchýlky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

PO 480 EUR, GR 25 ×12 = 300 EUR, faktúra 40 ×13 = 520 EUR. Oproti PO je cenový rozdiel 40 EUR; oproti potvrdenému GR je 15 ks nepokrytých a nominálny rozdiel 220 EUR. Blokovanie platby závisí od nastavenia tolerancií a spôsobu overovania.

</details>

### 💰 Cvičenie 14 - GR/IR a otvorené množstvo

**Cieľ:** Vysvetliť prechodný účet bez vymýšľania čísel účtov.

**Predpoklady:** 🟠; samostatný variant 40 ks celkom prijatých ×12, faktúra len 25 ks ×12.

1. Vypočítajte hodnotu všetkých príjmov, faktúry a ešte nevyfakturovaného množstva.
2. Zostavte model MD/D pre príjem a faktúru bez DPH a bez cenových odchýlok.
3. Porovnajte s históriou PO a odôvodnite, prečo GR/IR nie je bankový účet.

**Očakávaný výstup:** Zosúladenie hodnoty príjmu a faktúr.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

GR 480 EUR, faktúra 300 EUR, zostáva 180 EUR (15 ks). Model: príjem MD zásoby / Dal GR/IR; faktúra MD GR/IR / Dal dodávateľ. Skutočné účty, dane a ocenenie určuje konfigurácia; ide o zjednodušený výsledok.

</details>

### 🏭 Cvičenie 15 - Integrovaný záverečný scenár MM, PP, QM a FI

**Cieľ:** Overiť celý proces a doložiť auditovateľné rozhodnutie.

**Predpoklady:** 🟠; spoločný model s 60 ks voľnými a PO 40 ks, z toho 30 voľných a 10 čaká v kvalite.

1. Vypočítajte dostupnosť pre výrobu 50 kusov; nezapočítajte kontrolovanú zásobu do voľných 90 ks.
2. Určte, aká časť výroby môže byť materiálovo pokrytá, ak na kus treba 2 RM-210. Preverte správny postup s QM; neskôr modelujte uvoľnených všetkých 10 ks len po úspešnej kontrole.
3. Zaznamenajte v modelovom toku požiadavku, PO, GR, kontrolu kvality, potrebu výroby a finančné overenie; v oprávnenom systéme doložte iba reálne zobrazené referencie.

**Očakávaný výstup:** P2P kontrolný protokol s jasným rozhodnutím o pokrytí.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Pred uvoľnením 60+30=90 ks, teda **45 výrobkov**; pre plán 50 chýba 10 ks RM-210. Po oprávnenom uvoľnení 10 ks je 100 ks a materiálovo pokrytých 50 kusov. To ešte nezaručuje dostupnosť ostatných komponentov, kapacity ani celého výrobného termínu.

</details>

## ✅ Kontrolný zoznam

- [ ] Rozlíšil som požiadavku, PO, príjem a faktúru.
- [ ] Overil som materiál, jednotku, závod, sklad, zdroj, cenu a termín.
- [ ] Preveril som množstvo po čiastočnom príjme a referenciu pri reverzácii.
- [ ] Nezamieňam voľnú, kontrolovanú a blokovanú zásobu.
- [ ] Viem vypočítať odchýlku faktúry a GR/IR.
- [ ] Zápisy len v autorizovanom testovacom prostredí; žiadne vymyslené čísla dokladov.

## 📚 Oficiálne zdroje

1. [SAP Learning - Outlining a General Procurement Process](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-and-procurement/outlining-a-general-procurement-process_dfbc33f8-72f1-4d30-a4cd-bd63d48d7a70)
2. [SAP Learning - Delineating Procurement Processes](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/delineating-procurement-processes)
3. [SAP Help - General Display Functions in Purchasing (ME13, ME53N, ME23N)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/8a57feade137489098f59374c06f1e0e/a806b753128eb44ce10000000a174cb4.html)
4. [SAP Help - Single-Screen Purchasing Transactions](https://help.sap.com/docs/SAP_ERP_SPV/967e1c2a6a8c4183b7e07d28e7574445/787db65334e6b54ce10000000a174cb4.html)
5. [SAP Help - Material Master Transactions](https://help.sap.com/docs/SUPPORT_CONTENT/ldm/3363506423.html)
6. [SAP Help - Online Invoice Verification (MIRO, MIR4)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/8a57feade137489098f59374c06f1e0e/1407b753128eb44ce10000000a174cb4.html)
7. [SAP Learning - Maintaining Business Partner Master Data](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/maintaining-business-partner-master-data)
8. [SAP Help - Goods Movement Type](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/8b7b5fe73ef54063a2bfcfbe83cebd38.html)
9. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

SAP, SAP ERP, SAP S/4HANA a SAP Fiori sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislý vzdelávací materiál nie je sponzorovaný ani schválený SAP.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ Hlavný modul](SAP_MM_Materials_Management.md) | [SAP Moduly Lab](../README.md)
