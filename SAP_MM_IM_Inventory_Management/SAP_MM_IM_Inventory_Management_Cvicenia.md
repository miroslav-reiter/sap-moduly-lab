# 🧪 SAP MM-IM - Inventory Management: Praktické cvičenia

Praktický pracovný zošit k evidencii zásob a fyzickej inventúre v SAP ERP (ECC) a SAP S/4HANA. Sleduje množstevný a podľa ocenenia aj hodnotový účinok materiálových pohybov, zásoby podľa druhu a auditovateľné doklady. Nadväzuje na [hlavný materiál](SAP_MM_IM_Inventory_Management.md).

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
| Závod | 1100 |
| Sklad surovín / výrobkov | RM01 / FG01 |
| Ďalšie skladové miesto | RM02 |
| Výrobok / komponent | FG-100 / RM-210, jednotka ks |
| Voľná zásoba RM-210 v RM01 | 60 ks |
| Kontrolovaná / blokovaná zásoba RM-210 RM01 | 10 ks / 5 ks (nezahrnuté vo voľnej zásobe) |
| Voľná zásoba RM-210 v RM02 | 20 ks |
| Nákupná objednávka | 40 ks RM-210 za 12 EUR/ks |
| Výroba | 50 ks FG-100 × 2 ks RM-210 |
| Modelová oceňovacia cena | 12 EUR/ks RM-210, 45 EUR/ks FG-100 |
| Počiatočná voľná zásoba FG-100 v FG01 | 20 ks |

Každé cvičenie začína vlastnými uvedenými údajmi, ak výslovne nenadväzuje na iné. Model neobsahuje DPH, iné pohyby, ďalšie rezervácie, rozdielne ocenenie či zaokrúhľovanie. Disponibilita uvedená v SAP môže zohľadňovať plánované potreby a pravidlá; fyzický stav nie je totožný s ATP. V živom systéme sa riaďte lokálnym schválením.

## I. 🧭 Orientácia, skladové dáta a pohyby

### 🧭 Cvičenie 1 - Orientácia v Inventory Management

**Cieľ:** Vysvetliť rozdiel medzi MM-IM, WM a EWM.

**Predpoklady:** 🟢/🟠; pridelený klient alebo hlavná dokumentácia.

1. Identifikujte vo výukovom prostredí material management a inventory management; vo Fiori vyhľadajte dostupnú aplikáciu pre zásoby podľa roly.
2. Priraďte MMBE, MB51 a MIGO k zobrazovaciemu prehľadu, zoznamu dokladov a spracovaniu pohybu.
3. Rozhodnite, ktorý druh evidencie zodpovedá množstvu na závode, konkrétnej pozícii a pokročilej skladovej úlohe.

**Očakávaný výstup:** Mapa evidencie a bezpečných nástrojov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

MM-IM eviduje závod/skladové miesto, WM klasický skladový bin, EWM pokročilé skladové objekty. MIGO môže účtovať pohyb, preto ho nepoužívajte ako náhradný read-only report.

</details>

### 🏢 Cvičenie 2 - Rozsah zásob a organizačné jednotky

**Cieľ:** Porovnávať iba ekvivalentné údaje rovnakého rozsahu.

**Predpoklady:** 🟠; tabuľka spoločných dát.

1. Zostavte prehľad mandantu, účtovného okruhu, závodu a skladových miest.
2. Vypočítajte voľnú zásobu RM-210 v RM01 a RM02 samostatne a spolu; pridajte kontrolovanú a blokovanú ako osobitné kategórie.
3. Vysvetlite, prečo porovnanie skladu RM01 s celým závodom nepreukazuje chybnú zásobu.

**Očakávaný výstup:** Tri riadky pre organizačný rozsah a zásobový druh.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Voľná RM01 60 ks, RM02 20 ks, spolu **80 ks**. Kontrolovaná 10 a blokovaná 5: evidované množstvo všetkých uvedených kategórií spolu 95 ks. Na výrobu bez ďalšieho schválenia nie je automaticky disponibilných 95 ks.

</details>

### 📦 Cvičenie 3 - Zásobový prehľad (MMBE) a jednotka (MM03)

**Cieľ:** Skontrolovať materiál, jednotku, lokalitu a druh zásoby.

**Predpoklady:** 🟢/🟠; existujúci testovací materiál a pridelený závod.

1. V MM03 overte základnú jednotku materiálu a rozsah závodu; v MMBE rozlíšte skladové miesta a druhy zásob.
2. Zapíšte voľnú, kontrolovanú a blokovanú kategóriu osobitne, bez agregácie rôznych šarží.
3. Ak obchodná jednotka je 10 ks/balenie, prepočítajte 60 ks na celé balenia.

**Očakávaný výstup:** Stavový zoznam s jednotkou a rozsahom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

60 ks = **6 balení** pri danej konverzii. Rozdiel medzi hodnotou MMBE a obchodným exportom môže vzniknúť jednotkou či filtrom. Nevytvárajte opravný pohyb.

</details>

### ⌨️ Cvičenie 4 - Druh pohybu a obchodný dôvod

**Cieľ:** Rozlíšiť typické štandardné pohyby a ich účel.

**Predpoklady:** 🟠; oficiálny prehľad pohybových typov SAP.

1. Priraďte kódy 101, 102, 261, 262, 311, 321 a 601 k modelovým situáciám.
2. Určte, ktoré menia súčet závodu a ktoré môžu meniť len skladové miesto alebo kategóriu zásoby.
3. Pri situácii s chybou pohybu zaznamenajte pôvodný doklad, jednotku, dátum a oprávnenie na korekciu.

**Očakávaný výstup:** Mapa pohybov s účelom a kontrolným výstupom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

101 príjem, 102 reverzácia 101; 261 výdaj na zákazku, 262 reverzácia; 311 presun voľnej zásoby medzi skladovými miestami; 321 z kontrolovanej do voľnej podľa procesu; 601 výdaj k dodávke. Pri rovnakom závode 311 spravidla nemení celkové množstvo; 321 mení kategóriu. Konfigurácia môže mať osobitné pravidlá.

</details>

## II. 📦 Zásoba, presun a spotreba

### 📥 Cvičenie 5 - Príjem na nákupnú objednávku (MIGO, ME23N)

**Cieľ:** Porovnať prijaté množstvo s referenčnou objednávkou.

**Predpoklady:** 🟠/🔵; PO 40 ks a voľná zásoba RM01 60 ks.

1. Modelujte príjem 30 ks k otvorenej PO, skontrolujte jednotku a kategóriu zásoby.
2. V MIGO s referenciou na PO vykonajte len autorizovaný testovací pohyb 101; bez prístupu spočítajte zásobu offline.
3. Porovnajte históriu PO v ME23N a zásobu v MMBE; zapíšte skutočný materiálový doklad len ak vznikol.

**Očakávaný výstup:** Očakávaná zásoba a zvyšok PO.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Pri príjme do voľnej zásoby 60 + 30 = **90 ks** v RM01, otvorená PO 10 ks. Hodnota modelového príjmu 360 EUR bez ďalších nákladov. V prípade príjmu do kvality sa voľná zásoba nemusí zvýšiť.

</details>

### ↩️ Cvičenie 6 - Reverzácia nesprávneho príjmu (102)

**Cieľ:** Vysvetliť opravný proces s pôvodným dokladom.

**Predpoklady:** 🟠; po príjme 30 ks sa zistí chybný prebytočný záznam 5 ks.

1. Porovnajte fyzické množstvo 25 ks s evidovaným 30 ks a zaznamenajte referenčný doklad.
2. V modeli odpočítajte 5 ks a prepočítajte PO. V živom systéme lektor najprv posúdi podporovaný spôsob reverzácie, obdobie a následné doklady.
3. Zapíšte stav pred a po a prečo je dôležitá väzba na pôvodný doklad.

**Očakávaný výstup:** Kontrola netto príjmu a otvoreného množstva.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Čistý príjem 25 ks, RM01 = 85 ks, PO otvorených 15 ks. Korekcia neznamená neodôvodnený opačný pohyb mimo referencie; preverujú sa následné doklady a účtovné obdobie.

</details>

### 🏭 Cvičenie 7 - Výdaj komponentov do výroby a storno (261/262)

**Cieľ:** Spracovať model spotreby komponentu na výrobnú zákazku.

**Predpoklady:** 🟠; samostatný variant RM01 =100 voľných ks, plán 50 ks FG-100, spotreba 80 ks.

1. Odvoďte plánovanú potrebu pri 2 ks na výrobok a porovnajte skutočný výdaj 80 ks.
2. Prepočítajte zostatok, potom modelujte oprávnené storno 6 ks z pôvodného výdaja ako 262.
3. V MB51 porovnajte referenčné doklady a čistý účinok pohybov.

**Očakávaný výstup:** Zostatok skladu a netto spotreba.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Po výdaji 80 ks zostáva 20 ks. Reverzácia 6 ks dáva netto výdaj **74 ks**, zostatok **26 ks**. Plánovaná potreba 100 ks, ďalšia potrebná spotreba podľa tohto modelu 26 ks. Reálny tok sa viaže na konkrétnu výrobnú zákazku.

</details>

### ↔️ Cvičenie 8 - Presun medzi skladovými miestami (311)

**Cieľ:** Zmeniť lokalitu zásoby bez zmeny celého závodu.

**Predpoklady:** 🟠/🔵; RM01=60 ks, RM02=20 ks, rovnaký závod a voľné kategórie.

1. Navrhnite presun 15 ks RM-210 do RM02; skontrolujte zdroj aj cieľ.
2. V oprávnenom školskom prostredí a podľa lektora použite vhodný presun 311 v MIGO; inak vytvorte modelovú tabuľku.
3. V MMBE porovnajte oba sklady pred a po a súčet voľných zásob.

**Očakávaný výstup:** Dva skladové stavy a zachovaný súčet závodu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

RM01 60 -15 = **45 ks**, RM02 20+15 = **35 ks**. Spolu 80 ks. Nezamieňajte presun medzi skladovými miestami s výdajom do spotreby.

</details>

### ✅ Cvičenie 9 - Zásoba v kvalite a uvoľnenie (321)

**Cieľ:** Nezamieňať prijatie, kontrolu kvality a voľnú zásobu.

**Predpoklady:** 🟠; RM01 voľná 60, kontrolovaná 10, blokovaná 5 ks.

1. Modelujte rozhodnutie o použití po úspešnej kontrole 8 ks, 2 ks ešte čakajú v kvalite.
2. Prepočítajte tri kategórie; zdokumentujte schvaľovaciu väzbu QM a kontrolu šarže.
3. Skontrolujte, či možno uvoľnené kusy použiť na výrobu podľa lokálneho procesu; nepoužívajte 321 na obídenie QM rozhodnutia.

**Očakávaný výstup:** Tri kategórie po schválenom uvoľnení.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Voľná 68, kontrolovaná 2, blokovaná 5 ks; spolu **75 ks** v RM01. Presun kategórie nemení celkový súčet. Oprávnené rozhodnutie QM a nastavenie určujú skutočný postup.

</details>

### 🚛 Cvičenie 10 - Výdaj pre zákazníka (601) a finančný účinok

**Cieľ:** Rozlíšiť vychystanie, skladový výdaj a fakturáciu.

**Predpoklady:** 🟠; samostatný variant FG01 50 ks FG-100, dodávka 30 ks.

1. Z modelovej väzby SD zistite pripravené množstvo a referenčný doklad.
2. Vypočítajte stav FG01 po výdaji 30 ks k dodávke a hodnotu pri 45 EUR/ks.
3. Zaznamenajte, prečo vytvorenie dodávky či faktúry samo nenahrádza materiálový výdaj.

**Očakávaný výstup:** Kontrola zásoby a modelový náklad.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

50 -30 = **20 ks**, modelová hodnota výdaja 30 ×45 = 1 350 EUR. Typický štandardný pohyb 601 sa viaže na výdaj k dodávke; účtovné účty a ocenenie sa riadia konfiguráciou.

</details>

## III. 📝 Fyzická inventúra a diagnostika

### 📋 Cvičenie 11 - Príprava inventúrneho dokladu (MI01)

**Cieľ:** Určiť predmet inventúry bez súčasného zaúčtovania rozdielu.

**Predpoklady:** 🟠/🔵; pridelené skladové miesto, sila oprávnení lektora.

1. Pripravte inventúru RM01 s jednou položkou RM-210; určte dátum, jednotku, prípadnú šaržu a druh zásoby.
2. V MI01 vytvorte testovací inventúrny doklad len po súhlase lektora; inak pripravte modelový počítací list.
3. V úlohe ohláste otvorené materiálové pohyby a navrhnite pravidlo pre stabilný okamih inventúry.

**Očakávaný výstup:** Kontrolný list inventúrneho dokladu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Doklad inventúry určuje, čo sa počíta, ale ešte nemení fyzický stav ani účty. Výsledok sa má viazať na správny rozsah a rozhodný dátum; číslo dokladu sa nevymýšľa.

</details>

### 🧮 Cvičenie 12 - Fyzické počítanie a rozdiel (MI04, MI07)

**Cieľ:** Rozlíšiť spočítaný stav od opravy účtovnej zásoby.

**Predpoklady:** 🟠; samostatný model evidovaných 60 ks, fyzicky 57 ks pri 12 EUR/ks.

1. Vypočítajte množstevný a percentuálny rozdiel; odhadnite modelový hodnotový dopad.
2. Pred akýmkoľvek zápisom posúďte opakované počítanie, šarže, jednotku, dátum a otvorené presuny. MI04 slúži na zápis počtu, nie automatické potvrdenie rozdielu.
3. MI07 uveďte ako kontrolu a spracovanie rozdielu iba po schválení v testovacom prostredí, inak navrhnite postup offline.

**Očakávaný výstup:** Doklad zisteného rozdielu a návrh vyšetrovania.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

57 -60 = **-3 ks**, -3/60 = -5 %, modelovo -36 EUR. Pri štandardnej voľnej zásobe typicky 702 pre záporný a 701 pre kladný rozdiel, podľa schváleného procesu. Nejde o pokyn vykonať vyrovnanie bez kontroly.

</details>

### 📊 Cvičenie 13 - Audit materiálových dokladov (MB51)

**Cieľ:** Zrekonštruovať stav z časovej rady pohybov.

**Predpoklady:** 🟢/🟠; počiatočných 60 ks, príjem +30, výrobný výdaj -20, storno +5, presun z RM01 -15.

1. Zostavte chronologický prehľad a prepočítajte zostatok RM01.
2. Porovnajte report, ktorý uvádza 55 ks, s vypočítaným stavom. Overte rovnaký závod, sklad, typ zásoby, jednotku a časový filter MB51.
3. Zapíšte možné príčiny odchýlky bez vykonania opravného pohybu.

**Očakávaný výstup:** Tabuľka pred/po pohyboch a porovnanie s reportom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Stavy 60 →90 →70 →75 →**60 ks**. Report 55 ks sa líši o 5 ks. Môže ísť o odlišný filter, ďalší doklad alebo storno mimo obdobia; stav je potrebné vysvetliť, nie prepisovať.

</details>

### 📍 Cvičenie 14 - Rozlíšenie IM a WM pri otvorenom presune

**Cieľ:** Zosúladiť skladový prehľad s konkrétnymi pozíciami.

**Predpoklady:** 🟠; IM 80 ks voľnej zásoby, WM 60 ks na regáloch a 20 ks v schválenej dočasnej zóne rovnakého rozsahu.

1. Porovnajte súčet IM a skladových pozícií, vrátane dočasnej zóny.
2. Identifikujte procesný doklad, ktorý môže vysvetliť ešte neuložené množstvo.
3. Navrhnite kontrolu otvoreného transfer order vo WM alebo warehouse task v EWM podľa nasadenia.

**Očakávaný výstup:** Zosúladenie a správny výber nástroja.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

60 +20 = **80 ks**; súčet sa zhoduje, umiestnenie časti zásoby je rozpracované. WM TO a EWM WT sú odlišné objekty. Nevytvárajte inventúrny rozdiel len preto, že kusy ešte nie sú uložené v regáli.

</details>

### 🏁 Cvičenie 15 - Integrovaný tok MM, QM, PP, SD a FI

**Cieľ:** Vypracovať viacmaterálové zosúladenie zásoby a audit.

**Predpoklady:** 🟠; začiatok RM01 60 voľných a 10 v kvalite, FG01 20 voľných; príjem RM-210 40 do voľnej, výdaj do výroby 100, príjem FG-100 50, výdaj predaja 30; kontrolovaných 10 RM ostáva.

1. Oddeľte dve materiálové karty a pre každú vypočítajte stav voľnej zásoby po jednotlivých pohyboch.
2. Určte kategóriu kontrolovanej zásoby a modelový stav FG po predajnom výdaji.
3. Prepojte referencie na PO, výrobnú zákazku, dodávku a príslušné dokumenty; vytvorte auditnú tabuľku bez fiktívnych čísel.

**Očakávaný výstup:** Integrovaný výsledok a zoznam kontrol.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

RM voľná: 60 +40 -100 = **0 ks**, kvalita 10 ostáva. FG: 20 +50 -30 = **40 ks**. Podľa modelu výdaj FG 30×45=1 350 EUR; nie je to netto predajná cena. Overujte aj ostatné komponenty, šarže a procesné doklady.

</details>

## ✅ Kontrolný zoznam

- [ ] Porovnávam rovnaký organizačný rozsah, jednotku a druh zásoby.
- [ ] Rozlíšil som príjem, spotrebu, presun, zmenu kategórie a storno.
- [ ] Záznam a fyzická zásoba majú správnu referenciu.
- [ ] Viem prepočítať inventúrny rozdiel a neúčtujem ho bez preverenia.
- [ ] Rozlišujem skladové miesto IM, bin WM a EWM skladovú úlohu.
- [ ] Oprávnenia a neprodukčné prostredie sú overené pred každým zápisom.

## 📚 Oficiálne zdroje

1. [SAP Learning - Defining Inventory Management and Physical Inventory](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/defining-inventory-management-and-physical-inventory-1)
2. [SAP Learning - Managing Goods Movements](https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/managing-goods-movements_d7cf8543-eb45-490b-810a-237bbd17485f)
3. [SAP Learning - Performing Transfer Postings](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/performing-transfer-postings)
4. [SAP Learning - Performing Stock Transfers Between Storage Locations](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/performing-stock-transfers-between-storage-locations)
5. [SAP Help - Goods Movement Type](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/8b7b5fe73ef54063a2bfcfbe83cebd38.html)
6. [SAP Help - Reporting in Inventory Management (MB51)](https://help.sap.com/docs/SAP_ERP/486a00b003484f8e982245cb8d61a3bd/5863bd534f22b44ce10000000a174cb4.html)
7. [SAP Help - Physical Inventory (MI01, MI07)](https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/4407b753128eb44ce10000000a174cb4.html)
8. [SAP Help - Carrying Out a Physical Inventory (MI04)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/8a57feade137489098f59374c06f1e0e/4707b753128eb44ce10000000a174cb4.html)
9. [SAP Help - Stock Overview MMBE](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9905622a5c1f49ba84e9076fc83a9c2c/b8fbc492055a4801b92456ff68a6d971.html)
10. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

SAP, SAP ERP, SAP S/4HANA a SAP Fiori sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislý vzdelávací materiál nie je sponzorovaný ani schválený SAP.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ Hlavný modul](SAP_MM_IM_Inventory_Management.md) | [SAP Moduly Lab](../README.md)
