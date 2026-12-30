# 🧪 SAP SD - Sales and Distribution: Praktické cvičenia

Praktický pracovný zošit k predaju a distribúcii SAP SD v SAP ERP (ECC) a SAP S/4HANA. Sleduje Order-to-Cash (O2C) od objednávky zákazníka cez dodávku až po fakturáciu, platbu a prípadnú korekciu. Nadväzuje na [hlavný materiál](SAP_SD_Sales_and_Distribution.md).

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

**Spoločná orientácia:** SAP účet, výukový prístup, SAP GUI, Favorites, simulácie a S/4HANA Trial sú vysvetlené v [cvičeniach 1 až 6 SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md). V Public Edition vyhľadajte aplikácie podľa role, edície a verzie v [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/). Klasické kódy nemajú automaticky náhradu v každej edícii.

## 📋 Spoločné testovacie dáta

| Objekt | Testovacia hodnota |
|---|---|
| Mandant / účtovný okruh | 100 / 1000 |
| Predajná organizácia / kanál / divízia | 1000 / 10 / 00 |
| Dodávajúci závod / sklad | 1100 / FG01 |
| Expedičné miesto | SP01 |
| Materiál | FG-100, montážna súprava, ks |
| Sold-to / Ship-to / Bill-to / Payer | LAB-C01 / LAB-S01 / LAB-B01 / LAB-P01 |
| Objednávka | 100 ks, termín 15.1. |
| Voľná zásoba / potvrdený včasný príjem | 20 ks / 30 ks |
| Cena / zľava | 80 EUR/ks / 5 % |
| Plánovaná výrobná dávka | 50 ks na 20.1. |
| Testovacia skladová cena výrobku | 45 EUR/ks |

Ceny sú bez DPH, dopravy, kurzových rozdielov a ďalších podmienok. Pri modeli ATP neberieme do úvahy iné potreby ani bezpečnostnú zásobu, pokiaľ nie sú uvedené; v skutočnom SAP výsledok závisí od rozsahu kontroly, pravidiel, termínov a údajov. Každé cvičenie je nezávislé, ak nie je výslovne nadviazané.

## I. 🧭 Orientácia, organizácia a partneri

### 🧭 Cvičenie 1 - Základná navigácia SD a transakcie

**Cieľ:** Rozlíšiť zobrazovanie a tvorbu dokladu v predajnom reťazci.

**Predpoklady:** 🟢/🟠; pridelené výukové prostredie alebo offline.

1. V GUI vyhľadajte predajné menu podľa svojej roly, vo Fiori nájdite dostupnú predajnú aplikáciu.
2. Do vlastného zoznamu si pridajte bezpečné zobrazovacie transakcie VA03, VL03N, VF03 podľa dostupnosti.
3. Priraďte VA01, VL01N a VF01 k fáze procesu, bez vytvárania dokladu.

**Očakávaný výstup:** Mapa predajná objednávka → dodávka → faktúra.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

VA01 vytvára predajnú objednávku; VA03 ju zobrazuje. VL01N vytvára odchádzajúcu dodávku s referenciou na objednávku, VL03N ju zobrazuje. VF01 vytvára fakturačný doklad, VF03 ho zobrazuje. Prvé kódy sú zápisové, nie vhodné na náhodné vyskúšanie.

</details>

### 🏢 Cvičenie 2 - Predajná oblasť a organizačné údaje

**Cieľ:** Overiť zloženie Sales Area a dodávajúci závod.

**Predpoklady:** 🟠; testovacie organizačné jednotky.

1. Zapíšte predajnú oblasť z modelových údajov a odlíšte ju od účtovného okruhu.
2. Priraďte závod, sklad a expedičné miesto k logistickej časti objednávky.
3. V modelovej objednávke zmeňte distribučný kanál na 20, zistite, ktoré kmeňové a cenové údaje treba znovu overiť.

**Očakávaný výstup:** Nákres organizačných väzieb a zoznam rizík pri nesprávnom kanáli.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Sales Area je **1000/10/00**, nie 1100/10/00. Závod 1100 nie je predajná organizácia. Zmena kanála môže ovplyvniť predajné kmeňové údaje, cenové podmienky a priradenia. Konfigurácia nie je univerzálna.

</details>

### 👥 Cvičenie 3 - Partneri zákazníka a Business Partner

**Cieľ:** Identifikovať zodpovednosť jednotlivých partnerských funkcií.

**Predpoklady:** 🟢/🟠; pridelený zákazník alebo model.

1. V povolenej predajnej objednávke zobrazte v VA03 partnerov; pri práci s BP využite iba zobrazovací režim, ak je pridelený.
2. Priraďte štyrom modelovým identifikátorom objednávateľa, príjemcu tovaru, príjemcu faktúry a platiteľa.
3. Zaznamenajte, čo treba preveriť, ak je doručovacia adresa odlišná od fakturačnej, bez použitia reálnych adries.

**Očakávaný výstup:** Tabuľka štyroch partnerských funkcií.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

LAB-C01 = sold-to (objednáva), LAB-S01 = ship-to (preberá), LAB-B01 = bill-to (adresát faktúry), LAB-P01 = payer (platiteľ). Funkcie môžu byť obsadené rovnakou osobou alebo viacerými objektmi; nemajú sa svojvoľne prepisovať.

</details>

### 📦 Cvičenie 4 - Kmeň výrobku a predajné údaje (MM03)

**Cieľ:** Skontrolovať jednotku, predajnú oblasť a závod.

**Predpoklady:** 🟢/🟠; pridelený materiál FG-100.

1. Zobrazte FG-100 v MM03 a identifikujte jednotku a relevantné predajné pohľady, ak sú dostupné.
2. Porovnajte údaje predajnej oblasti a dodávajúceho závodu s modelom.
3. Ak je 1 predajné balenie = 5 ks, pripravte objednávku na 100 ks v oboch jednotkách.

**Očakávaný výstup:** Kontrolná karta materiálu a prepočet množstva.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

100/5 = **20 balení**. Predaj v inej jednotke nemení automaticky fyzické množstvo; treba overiť prepočet a platnú konverziu kmeňa.

</details>

## II. 🧾 Predajná objednávka a dostupnosť

### 🏷️ Cvičenie 5 - Cenotvorba a podmienky

**Cieľ:** Prepočítať zľavu a odlíšiť platnosť od percenta.

**Predpoklady:** 🟠; 100 ks, 80 EUR/ks, zľava 5 %; ďalší model 8 % len do 12.1.

1. Vypočítajte hrubú hodnotu, zľavu a netto objednávky.
2. Porovnajte modelový objednávkový dátum 15.1. s dátumom platnosti dodatočnej zľavy; v skutočnom systéme najprv skontrolujte relevantný dátum stanovenia ceny.
3. V existujúcej objednávke v VA03 preverte cenové podmienky bez zmeny.

**Očakávaný výstup:** Cenový kontrolný list.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

100 ×80 = 8 000 EUR; 5 % = 400 EUR; netto **7 600 EUR**, teda 76 EUR/ks. Ak podmienka 8 % platí iba do 12.1. a rozhodný dátum je 15.1., nepoužije sa; správne rozhodnutie závisí od cenového postupu.

</details>

### 🧾 Cvičenie 6 - Predajná objednávka (VA01, VA03)

**Cieľ:** Pripraviť konzistentný testovací predajný doklad.

**Predpoklady:** 🟠/🔵; pridelený typ dokladu, partneri a materiál, povolenie lektora.

1. Pripravte položku FG-100, 100 ks, dátum 15.1., predajnú oblasť a zákazníckych partnerov.
2. V autorizovanom klientovi vytvorte v VA01 iba po kontrole lektorom; inak vypracujte formulár. Nevymýšľajte číslo typu dokladu.
3. Po oprávnenom zápise v VA03 overte množstvo, jednotku, termín, cenu aj stav potvrdenia.

**Očakávaný výstup:** Objednávka alebo model s kontrolnými údajmi.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Netto 7 600 EUR v modeli. Objednaných 100 ks nie je automaticky potvrdených 100 ks. Číslo dokladu zapisujte iba po skutočnom testovacom zápise.

</details>

### 📊 Cvičenie 7 - Available-to-Promise a termíny

**Cieľ:** Odlíšiť fyzickú zásobu od časovo dostupného množstva.

**Predpoklady:** 🟠; 20 ks na sklade, včasný príjem 30 ks, výrobná dávka 50 ks až 20.1.

1. Vypočítajte modelové potvrdenie pre termín 15.1. a zvyšné potvrdenie na 20.1.
2. Variant: príjem 30 ks sa posunie za 15.1.; prepočítajte pokrytie termínu.
3. V existujúcej objednávke porovnajte skutočné potvrdené rozvrhové riadky v VA03 s modelom.

**Očakávaný výstup:** Tabuľka termínov a množstiev.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

15.1.: 20 + 30 = **50 ks**, zvyšných 50 ks až 20.1. (ak produkcia skutočne príde). Ak 30 ks mešká, do 15.1. možno pokryť iba 20 ks; chýba 80 ks. SAP ATP závisí od ďalších potrieb, rozsahu kontroly, kalendára a konfigurácie.

</details>

### 📅 Cvičenie 8 - Dohoda o čiastočnom plnení

**Cieľ:** Rozhodnúť o rozdelení dodávky bez nekontrolovaných zmien zákazky.

**Predpoklady:** 🟠; zákazník potrebuje 100 ks 15.1.; potvrdených 50 ks.

1. Navrhnite dve možnosti: dve čiastočné dodávky alebo čakanie na celú dávku.
2. Vypočítajte množstvo po prvom dodaní a zostávajúci dopyt.
3. Skontrolujte podmienky objednávky, čiastočné dodávky, bloky a komunikáciu so zákazníkom v modelovom protokole.

**Očakávaný výstup:** Porovnanie možností a zostatok objednávky.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Variant čiastočnej dodávky: 50 ks prvá, 50 ks druhá. Úplná dodávka až 20.1. podľa modelu. Nerozhodujte bez podmienok zákazníka, dostupnosti a schváleného procesu.

</details>

### 🚫 Cvičenie 9 - Blok objednávky a chyba kmeňových údajov

**Cieľ:** Analyzovať prekážku bez obchádzania kontrol.

**Predpoklady:** 🟢/🟠; existujúci testovací doklad alebo model.

1. Dostanete modelový incident: objednávka 100 ks má potvrdených 50 ks, ale nedá sa vytvoriť dodávka. Navrhnite poradie kontroly v VA03.
2. Rozlíšte potvrdenie, dátum expedície, expedičné miesto, incompletion log a dodávkový blok.
3. Zapíšte výsledok a eskaláciu; ak chýbajú oprávnenia, nepoužívajte iný účet.

**Očakávaný výstup:** Diagnostický protokol, ktorý odlišuje príčinu od príznaku.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Dostupných 50 ks nezaručuje realizáciu. Preverte termíny, status a bloky. Blok zložený z obchodných či kreditných pravidiel nesmie byť svojvoľne odstránený; nápravu schvaľuje zodpovedná rola.

</details>

## III. 🚚 Dodávka, fakturácia a reklamácia

### 🚚 Cvičenie 10 - Odchádzajúca dodávka (VL01N, VL03N)

**Cieľ:** Prepojiť dodávku s predajnou objednávkou a fyzickým množstvom.

**Predpoklady:** 🟠/🔵; testovacia objednávka 100 ks, prvé potvrdenie 50 ks.

1. Pripravte dodávku 50 ks na prvý dostupný termín a overte expedičné miesto SP01 alebo pridelený ekvivalent.
2. V VL01N vykonajte vytvorenie len po súhlase lektora; inak zakreslite predchádzajúci doklad a modelový formulár.
3. Vo VL03N porovnajte položky, termíny, množstvo a stav; skontrolujte, či ide o dodávku, nie faktúru.

**Očakávaný výstup:** Dodávkový kontrolný protokol.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Prvá dodávka 50 ks, z objednaných 100 ostáva 50 ks; vytvorenie dodávky samo neznamená zaúčtovaný fyzický výdaj ani fakturáciu.

</details>

### 📤 Cvičenie 11 - Vychystanie, výdaj 601 a zásoba

**Cieľ:** Rozlíšiť fyzické vychystanie, potvrdenie a účtovanie výdaja.

**Predpoklady:** 🟠; model pred výdajom má 50 ks voľných a dodávku 50 ks.

1. Rozdeľte postup na vychystanie a zaúčtovanie výdaja; kontrolujte stav vo VL03N.
2. V modelovej skladovej tabuľke odpočítajte 50 ks až pri výdaji k dodávke; v reálnom systéme vykoná oprávnený lektor výdaj podľa procesu.
3. Odvoďte hodnotu nákladu predaného tovaru pri 45 EUR/ks bez ďalších nákladov.

**Očakávaný výstup:** Zmena zásoby a modelový finančný účinok.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Zásoba 50 - 50 = **0 ks** po výdaji. Modelový náklad 50 ×45 = **2 250 EUR**. Typ pohybu 601 je štandardný príklad výdaja k dodávke; reálny účtovný dopad závisí od oceňovania a konfigurácie.

</details>

### 💳 Cvičenie 12 - Fakturácia s referenciou (VF01, VF03)

**Cieľ:** Overiť fakturovateľné plnenie a netto hodnotu.

**Predpoklady:** 🟠/🔵; štandardný model s dodávkou 50 ks a netto cenou 76 EUR/ks.

1. Porovnajte objednávku 100 ks, skutočný výdaj 50 ks a fakturované množstvo podľa modelu s fakturáciou k dodávke.
2. Pripravte model faktúry s referenciou; VF01 iba po povolení lektora a s vhodným testovacím procesom.
3. V VF03 po autorizovanom zápise odčítajte netto hodnotu, položky a stav prenosu do účtovníctva.

**Očakávaný výstup:** Kontrolný list faktúry.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

50 ×76 = **3 800 EUR** netto v našom modeli. Nesmie sa automaticky fakturovať celých 100 ks, ak je v danom procese fakturovateľné iba prvé plnenie. Podmienky fakturácie závisia od typu dokladu a konfigurácie.

</details>

### 🔁 Cvičenie 13 - Vrátenie tovaru a dobropis

**Cieľ:** Oddeliť návrat fyzickej zásoby od finančnej korekcie.

**Predpoklady:** 🟠; z 50 fakturovaných ks zákazník reklamuje 5 ks, všetky prevzaté a dobropisované po schválení.

1. V modelovom toku označte pôvodnú objednávku, dodávku, faktúru, dokument vrátenia a kredit.
2. Vypočítajte hodnotu dobropisu a netto predaja po korekcii.
3. Zaznamenajte kvalitu vráteného tovaru; nevkladajte automaticky do voľnej zásoby, ak čaká na kontrolu alebo je poškodený.

**Očakávaný výstup:** Kontrolný protokol návratu s oddeleným logistickým a finančným stavom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Dobropis 5 ×76 = **380 EUR**; netto po korekcii 3 800 - 380 = 3 420 EUR. Návrat tovaru nemusí znamenať voľnú zásobu; fyzické a finančné kroky sa schvaľujú a kontrolujú samostatne.

</details>

### 🔍 Cvičenie 14 - Tok dokladov a neúplné fakturovanie

**Cieľ:** Nájsť chýbajúcu väzbu medzi dodávkou a faktúrou.

**Predpoklady:** 🟢/🟠; model 100 ks objednaných, dodávka 50 ks, výdaj 50 ks, faktúra neexistuje.

1. V VA03 zobrazte tok dokladov prideleného testovacieho dokladu; podľa dostupnosti využite VL03N/VF03 na následné kontroly.
2. Zapíšte štyri stavy a množstvá. Prečo faktúra nemusí byť vytvorená napriek výdaju?
3. Vytvorte model eskalácie na fakturačnú rolu a identifikujte, čo treba schváliť.

**Očakávaný výstup:** Časová tabuľka dokladov a incident.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Model pre prvú dodávku: 50 ks vydaných, 0 ks fakturovaných, rozdiel 50 ks, nominálne 3 800 EUR netto pri schválenom modeli. Overte fakturačnú relevantnosť, termíny a bloky; nevytvárajte duplicitný doklad.

</details>

### 🏁 Cvičenie 15 - Integrovaný O2C scenár SD, PP, MM a FI/CO

**Cieľ:** Vypočítať výsledok predaja a zhodnotiť celý proces.

**Predpoklady:** 🟠; 100 ks po dvoch dodávkach po 50 ks, cena 76 EUR/ks, náklad 45 EUR/ks, všetko dodané bez ďalších korekcií.

1. Nadviažte na časovú tabuľku ATP, kontrolu potrebnej výroby a expedície.
2. Vypočítajte fakturované netto a modelový náklad po oboch dodávkach a jednotkový hrubý rozdiel.
3. Priraďte logistický výdaj k MM, doplnenie výroby k PP, pohľadávku k FI a analýzu výsledku k CO; overte, že úhrada nie je automaticky potvrdená fakturáciou.

**Očakávaný výstup:** Kompletný integrovaný model s dokladmi a kontrolnými súčtami.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Obrat 100 ×76 = 7 600 EUR; modelový náklad 100 ×45 = 4 500 EUR; rozdiel **3 100 EUR**, teda 31 EUR/ks. Ide o zjednodušený hrubý rozdiel, nie účtovný zisk. Úhrada sa overuje v samostatnom FI procese.

</details>

## ✅ Kontrolný zoznam

- [ ] Rozlíšil som predajnú oblasť, závod, expedičné miesto a sklad.
- [ ] Overil som partnerov, jednotky, cenu, zľavu, termín a dostupnosť.
- [ ] Rozlišujem predajné objednávky, dodávky, výdaj a faktúru.
- [ ] Neduplicitný tok dokladov a otvorené množstvá sú zdokumentované.
- [ ] Fyzický návrat neznamená automaticky dobropis ani voľnú zásobu.
- [ ] Zmeny iba schválené testovacím procesom; ERP čísla dokladov nevymýšľam.

## 📚 Oficiálne zdroje

1. [SAP Learning - Exploring SAP S/4HANA Sales Essentials](https://learning.sap.com/courses/exploring-sap-s-4hana-sales-essentials)
2. [SAP Learning - Using Master Data in Sales](https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/using-master-data-in-sales_a0aa80d2-c28a-4159-95fb-e7669b21f282)
3. [SAP Help - Create Sales Orders VA01](https://help.sap.com/docs/SAP_S4HANA_CLOUD/a376cd9ea00d476b96f18dea1247e6a5/f564b65334e6b54ce10000000a174cb4.html)
4. [SAP Help - Characteristic Values in Application Documents (VA, VL, VF)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9905622a5c1f49ba84e9076fc83a9c2c/0cc9ea57875cbd12e10000000a4450e5.html)
5. [SAP Help - Create Outbound Delivery with Order Reference VL01N](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c7894a248ca14f74aca67f97528e5ad7/70f7e785318a4adcb5d7307d08c0ba11.html)
6. [SAP Help - Create Billing Documents VF01](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/7b24a64d9d0941bda1afa753263d9e39/c49274578cdc6a2be10000000a441470.html)
7. [SAP Help - Goods Movement Type](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/8b7b5fe73ef54063a2bfcfbe83cebd38.html)
8. [SAP Learning - Understanding Sales and Distribution Integration](https://learning.sap.com/courses/configuring-additional-settings-in-financial-accounting-in-sap-s-4hana/understanding-sales-and-distribution-integration)
9. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

SAP, SAP ERP, SAP S/4HANA a SAP Fiori sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislý vzdelávací materiál nie je sponzorovaný ani schválený SAP.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ Hlavný modul](SAP_SD_Sales_and_Distribution.md) | [SAP Moduly Lab](../README.md)
