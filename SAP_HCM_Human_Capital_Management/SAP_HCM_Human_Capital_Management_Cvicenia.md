# 🧪 SAP HCM - Human Capital Management (HR): Praktické cvičenia

Praktický pracovný zošit k modulu **SAP HCM (Human Capital Management (HR))**. Precvičíte si personálne kmeňové údaje, organizačnú štruktúru, účinnosť záznamov, evidenciu pracovného času a personálny reporting. SAP HCM pre SAP S/4HANA, tradičné SAP ERP HCM a cloudové SAP SuccessFactors majú odlišné funkcie a rozhrania. Nadväzuje na [hlavný materiál SAP HCM](SAP_HCM_Human_Capital_Management.md) a používa výlučne testovací podnik **MODULY LAB**.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Všetky hodnoty, kódy a identifikátory sú testovacie. Nezapisujte nič do produkcie ani do cudzieho systému. V oprávnenom školskom klientovi vykonajte len činnosti povolené lektorom. Nikam nevkladajte skutočné mená, adresy, dátumy narodenia, rodné čísla, bankové účty, mzdy, absencie ani údaje o zdravotnom stave. Používajte výlučne testovacie identifikátory. Žiadne osobné údaje nezaznamenávajte do screenshotov ani materiálov. Pred každou prípadnou zmenou v školskom systéme musí lektor potvrdiť oprávnenie aj pridelenie testovacieho objektu. Ak nemáte prístup alebo potrebnú rolu, splňte úlohu offline. Nevkladajte skutočné firemné, bankové, osobné ani mzdové údaje do výukových systémov, screenshotov alebo GitHubu. SAP účet ani samotné SAP GUI nezabezpečujú licenciu a prístup do ERP.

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
| Účtovný okruh / závod | 1000 / 1100 |
| Personálna oblasť | T100 |
| Organizačné jednotky | OU-PROD, OU-ADMIN |
| Pozície | POS-OP, POS-PLAN, POS-HR |
| Testovacie osoby | LAB-01, LAB-02, LAB-03 |
| Nákladové strediská | CC-PROD, CC-ADMIN |
| Plný pracovný týždeň | 40 h (model) |
| Modelové obdobie | 01.01. až 31.12. |

Identifikátory sú testovacie značky do pracovného listu, nie garantované SAP personálne čísla. Rok prispôsobte školskému klientovi.

## I. 🔎 Orientácia a čítanie dát

### 🧭 Cvičenie 1 - Orientácia v SAP HCM

**Cieľ:** Rozpoznať personálne a organizačné objekty.

**Predpoklady:** 🟢 Zobrazenie. SAP PP orientácia, pridelená školská rola alebo offline.

1. Overte, či máte ECC/HCM, SAP HCM for S/4HANA alebo SAP SuccessFactors.
2. Vytvorte mapu personálnej oblasti, účtovného okruhu, organizačnej jednotky a pracovnej pozície.
3. Nepoužívajte prihlasovanie do prostredia zamestnávateľa.

**Očakávaný výstup:** Mapa objektov a určenie vlastnej edície.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

T100 je modelová personálna oblasť, 1000 účtovný okruh, OU-PROD organizačná jednotka, POS-OP pozícia. SuccessFactors je samostatné cloudové riešenie; GUI kódy nemajú automaticky ekvivalent.

</details>

### 🔎 Cvičenie 2 - Transakcie PA20, PA30 a PA40

**Cieľ:** Rozpoznať zobrazenie, údržbu a personálne akcie.

**Predpoklady:** 🟢 Zobrazenie. Offline alebo schválený klient s testovacou osobou.

1. Priraďte PA20 ku zobrazeniu kmeňových dát, PA30 ku údržbe a PA40 ku personálnym akciám.
2. V prostredí s povolením použite iba PA20 a pridelené testovacie číslo.
3. Pri Fiori overte dostupné aplikácie podľa príslušnej produktovej edície a roly, nezadávajte odhadované ID.

**Očakávaný výstup:** Tri správne významy a iba čítanie dát.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

PA20 zobrazuje; PA30 udržiava záznamy; PA40 vykonáva personálne akcie. Nič neukladajte pri tejto úlohe.

</details>

### 🏢 Cvičenie 3 - Organizačná štruktúra

**Cieľ:** Rozlíšiť jednotku, pozíciu a obsadenie.

**Predpoklady:** 🟠 Simulácia. OU-PROD: POS-OP, POS-PLAN; OU-ADMIN: POS-HR.

1. Nakreslite dve organizačné jednotky, tri pozície a priraďte LAB-01 k POS-OP, LAB-02 k POS-PLAN, LAB-03 k POS-HR.
2. Doplňte hierarchiu a strediská.
3. Zamyslite sa, čo sa stane s pozíciou, keď ju osoba opustí.

**Očakávaný výstup:** Dve jednotky, tri obsadené pozície.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Pozícia môže existovať aj bez osoby. OU-PROD dva držitelia, OU-ADMIN jeden. Nákladové stredisko je finančný objekt.

</details>

### 📇 Cvičenie 4 - Infotypy a personálne údaje

**Cieľ:** Priradiť druh informácie k infotypu.

**Predpoklady:** 🟠 Simulácia. Čísla 0000, 0001, 0002, 0006, 0007, 0008, 0009.

1. Zostavte mapu infotypov akcie, organizačné priradenie, osobné údaje, adresy, plánovaný pracovný čas, základná mzda a bankové údaje.
2. Označte citlivosť jednotlivých typov; v offline liste nevytvárajte konkrétne bankové a osobné údaje.
3. Vyberte iba údaje nutné pre výpočet FTE.

**Očakávaný výstup:** Správne mapovanie a minimalizácia dát.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

0000 akcie; 0001 organizačné priradenie; 0002 osobné údaje; 0006 adresy; 0007 plánovaný pracovný čas; 0008 základná mzda; 0009 bankové údaje. Pre FTE postačí testovací identifikátor a plánovaný pracovný čas, prípadne status a obdobie.

</details>

## II. 🧮 Procesy a modelové výpočty

### 📅 Cvičenie 5 - Záznam platný k zvolenému dátumu

**Cieľ:** Čítať účinnosť dát bez zmeny.

**Predpoklady:** 🟢 Zobrazenie. LAB-01: CC-PROD 01.01.-30.06., CC-ADMIN 01.07.-31.12. (v pracovnom liste používajte formát s pomlčkou).

1. V PA20 skontrolujte platnosť iba povoleného testovacieho záznamu 0001, alebo použite modelové intervaly.
2. Určte stredisko k 15.06. a 15.07.
3. Vysvetlite prečo starší riadok nemá byť vymazaný len kvôli novšiemu.

**Očakávaný výstup:** Dva rôzne výsledky podľa dátumu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

15.06. CC-PROD, 15.07. CC-ADMIN. História umožňuje správne historické vyhodnotenie a nadväzné procesy.

</details>

### 🚦 Cvičenie 6 - Kontrola medzier a prekrytí

**Cieľ:** Odhaľovať nekonzistentné intervaly.

**Predpoklady:** 🟠 Simulácia. Tri nezávislé sady dátumov.

1. Sada A má 01.01.-30.04. a 01.05.-31.12.; B má 01.01.-30.04. a 03.05.-31.12.; C má 01.01.-30.04. a 29.04.-31.12.
2. V každej sade určte medzeru alebo prekrytie.
3. Posúďte, pri ktorých druhoch údajov môže byť viac súbežných záznamov legitímnych.

**Očakávaný výstup:** A spojitá; B 2 chýbajúce dni; C 2 dni prekrytia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

B chýba 01.05. a 02.05.; C sa prekrýva 29.04. a 30.04. Časové obmedzenia sa líšia podľa infotypu a nastavení; neukladajte automatické opravy.

</details>

### 👤 Cvičenie 7 - Návrh personálnej akcie prijatia

**Cieľ:** Pripraviť kroky PA40 bez zápisu reálneho prijatia.

**Predpoklady:** 🔵 Testovací zápis. Test LAB-04, dátum 01.07., POS-OP, CC-PROD.

1. Skontrolujte, či existuje pridelená voľná pozícia alebo offline hypotetická nová pozícia.
2. Pripravte personálnu akciu a zoznam nevyhnutných infotypov; skutočné citlivé polia ponechajte mimo pracovného listu.
3. Zápis len po výslovnom povolení lektora, v pridelenom neproduktívnom klientovi a s jeho testovacími hodnotami; inak vytvorte papierový návrh.

**Očakávaný výstup:** Kontrolný zoznam prijatia bez skutočnej osoby.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Po potvrdení prijatia je potrebný správny dátum, organizačné priradenie, pracovný plán a podľa konfigurácie ďalšie povinné údaje. Žiaden systémový identifikátor nevymýšľajte.

</details>

### ✏️ Cvičenie 8 - Oprava údajov verzus zmena od dátumu

**Cieľ:** Rozlíšiť opravu chyby a novú udalosť.

**Predpoklady:** 🟠 Simulácia. Modelový záznam 0001, zmena oddelenia 01.07.

1. Navrhnite postup pri chybnom označení strediska oproti skutočnej zmene od 01.07.
2. Vysvetlite, kedy zachováte pôvodný interval a kedy vznikne nový.
3. Pripravte kontrolný výstup pre PA30 bez uloženia.

**Očakávaný výstup:** Dva rôzne návrhy podľa povahy udalosti.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Chybný pôvodný údaj môže vyžadovať opravu po schválení; skutočná zmena typicky nový časovo platný záznam s delimitáciou. Závisí od infotypu a konfigurácie.

</details>

### 🔁 Cvičenie 9 - Presun osoby medzi strediskami

**Cieľ:** Zachytiť dopad priradenia na náklady.

**Predpoklady:** 🟠 Simulácia. LAB-01: do júna CC-PROD, od júla CC-ADMIN.

1. Nakreslite časovú os a správne priradenia po mesiacoch.
2. Pri predpokladanej modelovej alokácii 1 800 EUR mesačne vypočítajte sumu do každého strediska za celý rok.
3. Vysvetlite, čo by znamenal omyl s dátumom o jeden mesiac.

**Očakávaný výstup:** 10 800 EUR každému stredisku, presun chyby 1 800 EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

6 × 1 800 = 10 800 pre obe. Celok 21 600 je nemenný; nesprávny dátum skreslí rozdelenie.

</details>

### 🕒 Cvičenie 10 - Plánovaný pracovný čas a FTE

**Cieľ:** Vypočítať ekvivalent plného pracovného úväzku.

**Predpoklady:** 🟠 Simulácia. LAB-01 40 h, LAB-02 32 h, LAB-03 20 h; plný týždeň 40 h.

1. Vypočítajte FTE pre každú osobu.
2. Určte headcount a celkové FTE.
3. Skontrolujte, či 20 h znamená automaticky polovičný úväzok aj v inom plnom pracovnom režime.

**Očakávaný výstup:** Headcount 3, FTE 2,3.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

40/40=1; 32/40=0,8; 20/40=0,5. Súčet 2,3. Pri inom referenčnom plnom čase sa FTE mení.

</details>

### 📆 Cvičenie 11 - Dochádzka a kontrola časových údajov

**Cieľ:** Odsúhlasiť plánované a neprítomné hodiny.

**Predpoklady:** 🟠 Simulácia. Model 5 pracovných dní ×8 h; absencia 8 h, účasť 32 h.

1. Vypočítajte plánovaný fond a neodpracované hodiny.
2. Overte, že účasť + absencia sedí s fondom bez prekrytia.
3. Uveďte, prečo absencia nemá automaticky znamenať zníženie mzdy.

**Očakávaný výstup:** 40 hodín = 32 + 8, odchýlka nula.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Typ absencie, pracovný plán a mzdová konfigurácia určujú ďalšie spracovanie. Nie je to výpočet skutočnej mzdy.

</details>

### 📊 Cvičenie 12 - Obsadenosť pozícií a kapacita

**Cieľ:** Rozlíšiť počet pozícií a osôb.

**Predpoklady:** 🟠 Simulácia. 5 schválených pozícií; 3 obsadené po jednej osobe; FTE 2,3.

1. Vypočítajte voľné pozície a percento obsadenosti.
2. Porovnajte tento ukazovateľ s FTE/5 pri predpoklade 5 plných pozícií.
3. Uveďte, prečo headcount a FTE nie sú zameniteľné.

**Očakávaný výstup:** 2 voľné pozície, 60 % obsadenosť, 46 % modelová kapacita.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

3/5=60 %, 2,3/5=46 %. V skutočnosti sa môžu pozície obsadzovať viacerými osobami a kapacita závisí od konfigurácie.

</details>

## III. 🧩 Integrovaný proces a kontrola výsledkov

### 🔗 Cvičenie 13 - Údaje pre mzdový proces

**Cieľ:** Pripraviť kontrolu kvality pred spracovaním.

**Predpoklady:** 🟠 Simulácia. Modelové tri osoby, bez skutočných miezd.

1. Skontrolujte účinnosť 0001, 0007 a údajov relevantných pre mzdu; označte ich stav bez vypĺňania osobných údajov.
2. Pri LAB-02 chýba plán pracovného času od 01.07.; určte dopad a zodpovednú rolu.
3. Navrhnite odovzdanie opraveného schváleného vstupu mzdovému oddeleniu.

**Očakávaný výstup:** Výnimka LAB-02 zastavená pred mzdovým spracovaním.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Zodpovedná HR rola musí overiť pracovný plán a účinnosť. Mzdové oddelenie spracuje až schválený vstup; žiadny produktívny beh.

</details>

### 📊 Cvičenie 14 - Report headcountu k dátumu

**Cieľ:** Vyhnúť sa dvojitému počítaniu historických záznamov.

**Predpoklady:** 🟠 Simulácia. LAB-01 celý rok, LAB-02 od 01.04., LAB-03 končí 30.09.

1. Vypočítajte počty aktívnych osôb k 31.03., 30.06. a 31.12.
2. Predpokladajte, že LAB-01 a LAB-03 pracujú plným úväzkom, LAB-02 0,8.
3. Zostavte anonymný agregovaný report.

**Očakávaný výstup:** Headcount 2/3/2; FTE 2/2,8/1,8.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

V marci LAB-01 a LAB-03; v júni všetci; v decembri LAB-01 a LAB-02. Historické riadky nepočítajte duplicitne.

</details>

### 🧩 Cvičenie 15 - Integrovaný proces nástupu a presunu

**Cieľ:** Prepojiť organizačné riadenie, HR, čas a CO.

**Predpoklady:** 🟠 Simulácia. LAB-04 nástup 01.07., 32 h/týždeň, CC-PROD; presun 01.10. do CC-ADMIN.

1. Vytvorte fiktívny plán akcie, platnosti 0001, pracovného času a oprávnení.
2. Vypočítajte FTE 0,8 a modelový náklad 1 600 EUR mesačne; rozdeľte ho za júl až december.
3. Navrhnite kontrolu údajov pred odovzdaním mzdovému oddeleniu, bez reálnych miezd.

**Očakávaný výstup:** 0,8 FTE, 4 800 EUR CC-PROD a 4 800 EUR CC-ADMIN.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

3 mesiace × 1 600 pre každé stredisko, spolu 9 600. Výstup je papierový model; nejde o payroll ani skutočný personálny zápis.

</details>

### 🔐 Cvičenie 16 - Oprávnenia a odchod osoby

**Cieľ:** Zabezpečiť minimalizáciu prístupov a zachovanie potrebnej histórie.

**Predpoklady:** 🟠 Simulácia. Modelové roly HR administrátor, manažér, mzdový špecialista.

1. Navrhnite maticu, kto pripravuje organizačnú zmenu, kto schvaľuje a kto vidí agregovaný report.
2. Pri modelovom odchode 30.09. navrhnite ukončenie prístupov a kontrolu budúcich záznamov bez mazania historických dát.
3. Vyberte akceptovateľný anonymný výstup do školenia.

**Očakávaný výstup:** Matica minimálnych oprávnení a bez citlivého exportu.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Manažér vidí len nevyhnutné údaje; HR spravuje pridelené záznamy; payroll má prístup len na nevyhnutný rozsah. Odchod treba spracovať schváleným procesom, nie ručným vymazaním histórie.

</details>

## ✅ Kontrolný zoznam pred odovzdaním

- [ ] Nesprávny dátum účinnosti môže zmeniť analytiku aj ďalšie procesy. Záznamy hodnotíme k určitému dňu.
- [ ] Nezamieňajte organizačnú jednotku, pracovné miesto, pozíciu, osobu a nákladové stredisko.
- [ ] Nesčítavajte historické aj aktuálne riadky tej istej osoby do aktuálneho headcountu.
- [ ] SAP SuccessFactors nie je identické s transakciami SAP GUI; rozsah závisí od nasadenia.
- [ ] Pri HCM nikdy nespracúvajte skutočné citlivé údaje bez autorizovaného účelu.
- [ ] Nevykonal som neautorizovaný zápis ani nevložil dôverné údaje do verejného repozitára.
- [ ] Odlišujem modelový výpočet od skutočne overeného výsledku systému a odlíšil som edície.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Displaying HR Master Data (PA20)](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/displaying-hr-master-data-pa20_aac1a6d3-26ba-4561-8935-656ae8939ab9)
2. [SAP Learning - Maintaining HR Master Data (PA30)](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/maintaining-hr-master-data-pa30_dc88ec4d-4ff2-4a49-b27d-74cc86c85dd1)
3. [SAP Learning - Executing Personnel Actions](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/executing-personnel-actions_aaef2f8b-c53e-4243-b66e-542b4429c363)
4. [SAP Learning - Entering New Employee Data](https://learning.sap.com/courses/master-data-configuration-in-sap-hcm-for-s-4hana/entering-new-employee-data_bfedb0cb-3ad1-4e8c-a90f-ae48a06cd415)
5. [SAP Learning - Maintaining Organizational Management Infotypes](https://learning.sap.com/courses/organizational-management-in-sap-hcm-for-s-4hana/maintaining-organizational-management-infotypes_d9881e78-a593-41e8-95be-9358e5a79667)
6. [SAP Learning - Configuring Time Data](https://learning.sap.com/courses/time-management-in-sap-hcm-for-s-4hana/configuring-time-data_fb2fd2bd-7c91-4e88-bd6b-44a1587fd90f)
7. [SAP Learning - Business Processes in SAP HCM on S/4HANA](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana)
8. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)
9. [SAP Learning - výukové systémy](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems)

SAP a SAP S/4HANA sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislý výukový materiál, nie oficiálne ani certifikačné stanovisko SAP. Vzory sú vlastné zjednodušené scenáre; nenahrádzajú schválené podnikové, účtovné ani právne postupy.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP HCM](SAP_HCM_Human_Capital_Management.md) | [SAP Moduly Lab](../README.md)

