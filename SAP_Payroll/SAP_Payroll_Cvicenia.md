# 🧪 SAP Payroll - Payroll (Mzdové účtovníctvo): Praktické cvičenia

Praktický pracovný zošit k modulu **SAP Payroll (Payroll (Mzdové účtovníctvo))**. Pracovný zošit k SAP Payroll vysvetľuje mzdové vstupy, hypotetickú simuláciu, výsledky, spätný prepočet a prenos súm do FI. Vychádza z tradičného SAP HCM Payroll pre príslušnú krajinu a rozlišuje samostatné riešenie SAP SuccessFactors Employee Central Payroll. Nadväzuje na [hlavný materiál SAP Payroll](SAP_Payroll.md) a používa výlučne testovací podnik **MODULY LAB**.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Všetky hodnoty, kódy a identifikátory sú testovacie. Nezapisujte nič do produkcie ani do cudzieho systému. V oprávnenom školskom klientovi vykonajte len činnosti povolené lektorom. Všetky sumy a zrážky sú účelovo vymyslené absolútne hodnoty, nie miery daní, odvodov či právne správny výpočet. Nepoužívajte pravé osobné údaje, bankové účty, mzdy, kódy mzdových druhov ani údaje o zdravotnom stave. Nikdy nespúšťajte skutočný mzdový beh, tvorbu platobného súboru, uvoľnenie či zaúčtovanie miezd alebo odoslanie výkazov. SAP ECC/HCM, HCM for S/4HANA, Employee Central Payroll a lokalizácie majú odlišný rozsah, oprávnenia a implementáciu. Ak nemáte potvrdené neproduktívne testovacie prostredie, všetky úlohy riešte offline. Ak nemáte prístup alebo potrebnú rolu, splňte úlohu offline. Nevkladajte skutočné firemné, bankové, osobné ani mzdové údaje do výukových systémov, screenshotov alebo GitHubu. SAP účet ani samotné SAP GUI nezabezpečujú licenciu a prístup do ERP.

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
| Účtovný okruh | 1000 |
| Mzdová oblasť | T1 (model) |
| Obdobie | 01 (model) |
| Testovacie osoby | LAB-01, LAB-02 |
| Mena | EUR |
| Modelové vstupy LAB-01 | základ 1 800; bonus 200; príplatok 100; zrážky spolu 480 |
| Modelový dodatočný náklad zamestnávateľa | 350 EUR |

Identifikátory a sumy použite iba v offline pracovnom liste. Pri práci v povolenej simulácii používajte výhradne lektorom pridelené osobné číslo a hodnoty; neupravujte konfiguráciu mzdových druhov.

## I. 🔎 Orientácia a čítanie dát

### 🧭 Cvičenie 1 - Mzdová oblasť a mzdová lokalizácia

**Cieľ:** Rozpoznať okruh, obdobie a špecifiká nasadenia.

**Predpoklady:** 🟢 Zobrazenie. Orientácia SAP PP/HCM; len autorizovaná testovacia rola alebo offline.

1. Určte produkt a krajinu školského Payroll prostredia; nepredpokladajte, že SAP GUI znamená všetky lokalizácie.
2. V PA03 iba zobrazte pridelený kontrolný záznam, ak máte explicitnú možnosť čítania; nepreklápajte jeho stav.
3. Offline načrtnite T1, obdobie 01, účtovný okruh 1000.

**Očakávaný výstup:** Záznam produktu, lokalizácie, obdobia a režimu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

PA03 sa používa pre kontrolný záznam miezd; úloha povoľuje iba zobrazenie. T1 je modelový kód, nie garantovaný reálny objekt. Lokalizácia ovplyvňuje pravidlá aj transakcie.

</details>

### 🔎 Cvičenie 2 - Mapa simulácie a mzdového výsledku

**Cieľ:** Odlíšiť simulačné zobrazenie od uloženého výsledku.

**Predpoklady:** 🟢 Zobrazenie. SAP Help pre Slovensko; výukové prostredie alebo offline.

1. Nájdite dokumentovaný slovenský kód PC00_M31_CALC_SIMU pre simuláciu; zobrazenie obrazovky nie je reálny beh.
2. PC_PAYRESULT priraďte k zobrazeniu dostupného uloženého výsledku prideleného testu; žiadne cudzie výsledky.
3. V Fiori alebo Payroll Control Center overujte len aplikácie relevantné pre dané nasadenie.

**Očakávaný výstup:** Správna mapa PA03, simulácia a PC_PAYRESULT.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

PA03 je kontrolný záznam; PC00_M31_CALC_SIMU je špecifická slovenská simulácia v dokumentovanom prostredí; PC_PAYRESULT zobrazuje payroll výsledky. Produktívny kód PC00_M31_CALC nespúšťajte.

</details>

### 📇 Cvičenie 3 - Vstupy a personálne kmeňové údaje

**Cieľ:** Skontrolovať časovú platnosť bez osobných dát.

**Predpoklady:** 🟠 Simulácia. Modelové infotypy 0001, 0007, 0008.

1. Zoznam vstupov: organizačné priradenie, pracovný plán a základná mzda; priraďte im infotypy.
2. Pre LAB-02 označte chýbajúci pracovný plán od 01.01.
3. Stanovte postup schválenia pred ďalším spracovaním.

**Očakávaný výstup:** Výnimka LAB-02 zastavená; správne priradenie vstupov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

0001 organizačné priradenie, 0007 plánovaný pracovný čas, 0008 základná mzda. Bez schváleného chýbajúceho vstupu sa model nemá posunúť ďalej.

</details>

### 💶 Cvičenie 4 - Hrubá a čistá modelová suma

**Cieľ:** Vypočítať základné vzťahy pri vymyslených zrážkach.

**Predpoklady:** 🟠 Simulácia. LAB-01: 1 800 + 200 + 100 EUR; absolútne zrážky 480 EUR.

1. Spočítajte základ, bonus a príplatok.
2. Odpočítajte zadané absolútne zrážky, bez výpočtu daňových sadzieb.
3. Zapíšte kontrolnú rovnicu.

**Očakávaný výstup:** Hrubá 2 100, modelová čistá 1 620 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

1 800 + 200 + 100 = 2 100; -480 = 1 620. 1 620 + 480 = 2 100. Zrážky sú hypotetický vstup.

</details>

## II. 🧮 Procesy a modelové výpočty

### 📋 Cvičenie 5 - Mzdové druhy a klasifikácia vstupov

**Cieľ:** Odlíšiť pridávacie a odpočtové zložky.

**Predpoklady:** 🟠 Simulácia. FIKT-ZAK 1 800, FIKT-BON 200, FIKT-PRI 100, FIKT-ZR 480.

1. Zostavte papierový register štyroch symbolických zložiek, ktoré nie sú reálne SAP kódy.
2. Označte smer každej položky a vypočítajte súčty kategórií.
3. Pridajte kontrolu duplicitného bonusu 200 EUR.

**Očakávaný výstup:** Prídavky 2 100, zrážky 480, duplicitný bonus by zvýšil hrubú sumu na 2 300 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Model netto 1 620; pri duplicite a rovnakej hypotetickej zrážke 1 820. V skutočnom payroll by sa mohli zmeniť zrážky, preto nezjednodušujte reálny výpočet.

</details>

### 📅 Cvičenie 6 - Účinnosť bonusu

**Cieľ:** Zaradiť modelovú položku do správneho obdobia.

**Predpoklady:** 🟠 Simulácia. Bonus 200 EUR schválený pre obdobie 02; plánované spracovanie obdobia 01.

1. Rozlíšte dátum rozhodnutia o bonuse od obdobia jeho účinnosti.
2. V modeli obdobia 01 odstráňte bonus z hrubej sumy, zrážku ponechajte fixnú iba ako zadanie.
3. Opíšte postup po uzávierke, ak je potrebná oprava.

**Očakávaný výstup:** Hrubá 1 900, model netto 1 420 EUR (pri zadanej rovnakej zrážke).

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

2 100 - 200 = 1 900; -480=1 420. V reálnom modeli sa zrážky môžu zmeniť; chybné obdobie sa rieši schváleným postupom.

</details>

### 🕒 Cvičenie 7 - Časové vstupy

**Cieľ:** Odsúhlasiť fond práce a doplnkové hodiny.

**Predpoklady:** 🟠 Simulácia. Fond 160 h, 152 h účasť, 8 h absencia, 6 h schválený nadčas; hypotetická odmena 15 EUR/h.

1. Skontrolujte 152+8 proti fondu; nadčas evidujte oddelene.
2. Na 6 h aplikujte výlučne modelovú jednotkovú hodnotu 15 EUR/h.
3. Vysvetlite, prečo typ absencie a pravidlá nadčasov vyžadujú lokalizáciu a konfiguráciu.

**Očakávaný výstup:** Fond sedí; modelový prídavok 90 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

6 × 15 = 90 EUR. Nie je to zákonná sadzba ani nárok; kontrola času pred mzdami vyžaduje schválené vstupy.

</details>

### 🧪 Cvičenie 8 - Simulácia slovenského Payroll

**Cieľ:** Rozpoznať vstupné parametre a log bez vyvolania platby.

**Predpoklady:** 🟠 Simulácia. Iba výslovne povolený izolovaný klient a testovacie číslo; inak úloha papierová.

1. V dokumentácii skontrolujte PC00_M31_CALC_SIMU a jeho určenie pre Slovensko; nepredpokladajte dostupnosť v inej krajine.
2. Ak lektor výslovne schválil cvičnú simuláciu, zadajte iba pridelené testovacie parametre a skontrolujte, že ide o simuláciu. Nepoužívajte produktívny beh.
3. Offline vytvorte hypotetický protokol: vstupy, zrážky ako absolútne predpoklady, výsledok a upozornenia.

**Očakávaný výstup:** Protokol s výsledkom a označením simulácia alebo offline.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Podľa úlohy 4 je výstup 2 100/480/1 620 EUR. Skutočný simulačný výstup môže byť odlišný; nevymýšľajte číslo ani status systému.

</details>

### 🚦 Cvičenie 9 - Vyhodnotenie simulačného logu

**Cieľ:** Určiť závažnosť a vlastník chyby.

**Predpoklady:** 🟠 Simulácia. Tri vymyslené hlásenia: chýba organizácia, duplicitný bonus, nepovinná poznámka.

1. Zoraďte chýbajúci povinný údaj a duplicitný vstup medzi blokujúce problémy.
2. Odlíšte nepovinnú informatívnu poznámku od chyby.
3. Priraďte vlastníka HR alebo payroll a navrhnite opätovnú kontrolu.

**Očakávaný výstup:** Dve modelové výnimky, jedna informácia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

HR overí organizáciu, payroll overí bonus a jeho zdroj. Nepoužívajte zobrazené modelové texty ako autentické SAP hlásenia.

</details>

### 🔁 Cvičenie 10 - Spätný prepočet (retroactive accounting)

**Cieľ:** Rozlíšiť nový celok a rozdiel k minulému obdobiu.

**Predpoklady:** 🟠 Simulácia. Pôvodne hrubá 1 800, zrážky 400, netto 1 400; nová modelová suma 1 950, zrážky 430.

1. Spočítajte prepočítané netto a rozdiel medzi čistými sumami.
2. Overte rozdiel hrubej a zrážok.
3. Vysvetlite, prečo sa do ďalšieho modelového obdobia prenáša rozdiel, nie celý predchádzajúci príjem.

**Očakávaný výstup:** Nové netto 1 520; rozdiel +120 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Hrubý rozdiel +150, zrážky +30, netto +120. -/+ zúčtovanie v SAP závisí od pravidiel a model nepredstavuje výplatný postup.

</details>

### 🧾 Cvičenie 11 - Kontrola výsledku PC_PAYRESULT

**Cieľ:** Odlíšiť uložený a simulovaný mzdový výsledok.

**Predpoklady:** 🟢 Zobrazenie. Len pridelené testovacie dáta; offline tabuľka 2 100 / 480 / 1 620.

1. V PC_PAYRESULT iba prezrite existujúci povolený testovací výsledok a obdobie, ak je dostupný.
2. Označte hrubú, čistú sumu alebo zodpovedajúce zložky len podľa reálneho testu; anonymizujte výstup.
3. Offline použite modelové súčty a skontrolujte rovnováhu.

**Očakávaný výstup:** Odsúhlasený výsledok alebo označený offline list.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

2 100-480-1 620=0. Výsledok simulácie nemá automaticky uložený mzdový výsledok; ich rovnosť sa nepredpokladá bez kontroly.

</details>

### 📚 Cvičenie 12 - Modelový prenos Payroll do FI

**Cieľ:** Zostaviť vyrovnaný účtovný návrh bez zaúčtovania.

**Predpoklady:** 🟠 Simulácia. Hrubá suma 2 100; netto 1 620; záväzky zo zrážok 480 EUR.

1. Na MD zobrazte modelový mzdový náklad 2 100.
2. Na D zobrazte záväzky 1 620 a 480.
3. Overte rovnováhu a vysvetlite, prečo nejde o schválený účtovný rozvrh.

**Očakávaný výstup:** MD = D = 2 100 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

D súčet 1 620+480=2 100. Skutočný prenos používa nakonfigurované symbolické účty, účtovné priradenia a schválené procesy.

</details>

## III. 🧩 Integrovaný proces a kontrola výsledkov

### 🏢 Cvičenie 13 - Dodatočný náklad zamestnávateľa

**Cieľ:** Rozlíšiť celkový mzdový náklad a čistý príjem.

**Predpoklady:** 🟠 Simulácia. Hrubá 2 100, modelový dodatočný náklad 350 EUR.

1. Vypočítajte celkový náklad podľa hypotetického modelu.
2. Pridajte v návrhu MD dodatočný náklad a D zodpovedajúci záväzok.
3. Porovnajte celkové náklady s čistým príjmom 1 620.

**Očakávaný výstup:** Náklad 2 450 EUR; rozdiel oproti netto 830 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

2 100+350=2 450, 2 450-1 620=830; 480+350=830. Nejde o výpočet zákonného odvodu.

</details>

### 🏦 Cvičenie 14 - Odsúhlasenie modelových platieb

**Cieľ:** Porovnať schválené súčty bez vytvárania bankových súborov.

**Predpoklady:** 🟠 Simulácia. Model: záväzok k osobe 1 620, exportný súčet hypoteticky 1 600 EUR.

1. Vypočítajte kontrolný rozdiel.
2. Zastavte fiktívny platobný návrh a určte kontrolné otázky (zaokrúhlenie, rozsah, chyba vstupu).
3. Výstup označte iba ako papierovú kontrolu; nevkladajte IBAN ani neexportujte platby.

**Očakávaný výstup:** 20 EUR nesúlad, návrh zastavený.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

1 620-1 600=20. Neodosielať platbu, kým zodpovedný tím nevysvetlí a neschváli skutočný rozdiel.

</details>

### 🧩 Cvičenie 15 - Integrovaná kontrola dvoch osôb

**Cieľ:** Prepojiť vstupy HCM, výpočet, FI a report.

**Predpoklady:** 🟠 Simulácia. LAB-01: hrubá 2 100, zrážky 480, dodatočný náklad 350. LAB-02: hrubá 1 500, zrážky 300, dodatočný náklad 250 EUR (po hypoteticky schválenom vyriešení úlohy 3).

1. Vypočítajte netto každej osoby, agregované súčty a celkový náklad.
2. Nakreslite model MD/D vrátane zamestnaneckých záväzkov, zrážok a dodatočných záväzkov.
3. Porovnajte anonymný report s účtovným modelom; neuskutočnite platbu, účtovanie ani reálny beh.

**Očakávaný výstup:** Netto 2 820; zrážky 780; hrubá 3 600; dodatočné náklady 600; celkové náklady 4 200 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

1 620+1 200=2 820; 480+300=780; 2 820+780+600=4 200. MD náklady 4 200, D modelové záväzky 4 200.

</details>

### 🔐 Cvičenie 16 - Oddelenie rolí a finálna kontrola

**Cieľ:** Navrhnúť bezpečné spracovanie a audit.

**Predpoklady:** 🟠 Simulácia. HR rola, payroll špecialista, finančný schvaľovateľ.

1. Navrhnite oddelenie prípravy vstupov, oprávneného spracovania, schválenia a platby.
2. Zostavte checklist období, práv, ochrany dát, logov, kontrolných súčtov a výnimiek.
3. Vysvetlite, čo sa smie uložiť do GitHub pracovného zošita.

**Očakávaný výstup:** Kontrolná matica, anonymné agregáty, žiadna produkčná operácia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Do materiálov patria iba modelové výpočty a anonymné testovacie identifikátory. Nikto počas cvičenia nesmie používať skutočné mzdové dáta alebo spúšťať platby.

</details>

## ✅ Kontrolný zoznam pred odovzdaním

- [ ] Hrubá suma, zrážky, čistá suma a dodatočný náklad zamestnávateľa sú rozdielne veličiny.
- [ ] Dátum účinnosti a mzdové obdobie musia byť v súlade; retroaktívny rozdiel nie je nový celý hrubý príjem.
- [ ] Simulačný výsledok nie je potvrdený výsledok uloženého mzdového behu.
- [ ] Všetky mzdové druhy a localizované kódy overujte pre konkrétnu krajinu, verziu a oprávnenia.
- [ ] Modely nepredstavujú mzdové poradenstvo, zákonné sadzby ani schválený platobný pokyn.
- [ ] Nevykonal som neautorizovaný zápis ani nevložil dôverné údaje do verejného repozitára.
- [ ] Odlišujem modelový výpočet od skutočne overeného výsledku systému a odlíšil som edície.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Help - Slovensko: Payroll Simulation](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ba566f6093324c6b8acbd431787ca8ef/4525a853f93edb72e10000000a4450e5.html)
2. [SAP Learning - Simulating Payroll](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/simulating-payroll_c5dd4313-1e56-4bc8-88f1-1fdfa6a88b49)
3. [SAP Learning - Running and Validating Continuous Payroll with PCC](https://learning.sap.com/courses/sap-successfactors-payroll-control-center/running-and-validating-continuous-payroll-with-pcc_ced6e46e-bf44-4e81-869f-a937986e8890)
4. [SAP Learning - Running Payroll with Retroactive Accounting](https://learning.sap.com/courses/business-processes-in-hcm-payroll-for-s-4-hana/running-payroll-with-retroactive-accounting_d680d932-166d-47a6-a56e-cb759220a1e1)
5. [SAP Learning - Processing Payroll and Posting Payroll Results to Finance](https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/processing-payroll-and-posting-payroll-results-to-finance_ba921e50-9775-43d5-9032-70498c0f33a0)
6. [SAP Learning - Creating Payroll-Relevant Employee Master Data](https://learning.sap.com/courses/sap-hcm-payroll-with-sap-hcm-on-s-4hana/creating-payroll-relevant-employee-master-data_a7553e9c-6ef6-40f2-9414-1d43507eadec)
7. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)
8. [SAP Learning - výukové systémy](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems)

SAP a SAP S/4HANA sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislý výukový materiál, nie oficiálne ani certifikačné stanovisko SAP. Vzory sú vlastné zjednodušené scenáre; nenahrádzajú schválené podnikové, účtovné ani právne postupy.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Payroll](SAP_Payroll.md) | [SAP Moduly Lab](../README.md)

