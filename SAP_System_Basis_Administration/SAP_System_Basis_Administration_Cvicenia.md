# 🧪 SAP System / Basis - System Administration: Praktické cvičenia

Pracovný zošit pre technickú správu a prevádzku systémov SAP. Naučíte sa čítať monitorovacie údaje AS ABAP, rozlišovať vrstvy, triediť incidenty a pripraviť podklady na eskaláciu. Basis nie je funkčný ERP modul ani synonymum ABAP vývoja alebo správy SAP HANA. Nadväzuje na [hlavný materiál](SAP_System_Basis_Administration.md) a [spoločný úvod SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md).

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Úlohy sú výhradne čítacie a modelové, v izolovanom cvičnom prostredí s oprávneniami na zobrazenie. Nespúšťajte ani nerušte dávky, nemeňte používateľské roly, zámky, parametre, transporty, neimportujete, neaktualizujete a nereštartujete systémy. Nikdy neexperimentujte v produkcii. Modrá kategória je vysvetlená len na odlíšenie; žiadne z týchto cvičení nevyžaduje zápis do SAP. Všetky hodnoty sú testovacie. Účet SAP neposkytuje automaticky prístup do ECC ani S/4HANA; tento repozitár neobsahuje licencie, heslá ani ERP server.

## 🧭 Ako pracovať s cvičeniami

| Režim | Čo robíte |
|---|---|
| 🟢 Zobrazenie | Prezeráte iba pridelené testovacie údaje a dodržiavate oprávnenia. |
| 🟠 Simulácia | Výpočet, modelová obrazovka, papier alebo tabuľka bez zásahu do ERP. |
| 🔵 Testovací zápis | Iba výslovne povolený zápis v pridelenom neprodukčnom systéme; inak simulácia. |

**Odovzdanie:** pri každej úlohe zaznamenajte prostredie a režim, vstupy, zvolený nástroj, výsledok a prípadnú odchýlku. Nezverejňujte interné identifikátory, osobné údaje, logy ani prihlasovacie údaje. Všetky kontrolné výsledky sú modelové, nie záznamy zo živého SAP.

## 📋 Spoločný testovací scenár

Modelová organizácia spravuje SAP ERP pre závod 1100, kde sa plánuje výrobok FG-100. Všetky údaje sú anonymizované syntetické, nie živé logy.

| Systém | Mandant | Úloha |
|---|---:|---|
| LAB | 200 | Cvičný AS ABAP; dve inštancie A01 a A02 |
| DEV | 100 | Modelová vývojová krajina |
| QAS | 200 | Modelové integračné testovanie |
| PRD | 300 | Modelová produkcia, bez prístupu v cvičeniach |

| Ukazovateľ v LAB | A01 | A02 |
|---|---:|---:|
| DIA procesy | 8 | 12 |
| Aktívne DIA v čase 10:15 | 6 | 3 |
| Priemerná odozva (modelový interval) | 800 ms | 400 ms |
| Počet požiadaviek v intervale | 1200 | 800 |

Hodnoty sa používajú len v kontrolných výpočtoch. Každý reálny systém má inú konfiguráciu a atribúty monitorovania.

## I. 🖥️ Orientácia a čítanie dát

### 🆔 Cvičenie 1 - Systém, klient a zodpovednosť

**Cieľ:** Rozlíšiť SID, mandant, aplikačnú inštanciu a SAP Universal ID.

**Predpoklady:** Modelová tabuľka alebo pridelený čítací LAB. 🟢/🟠

1. Prejdite orientačným úvodom v pracovnom zošite SAP PP, ale neprihlasujte sa na neoverené servery.
2. Porovnajte zadanie pre LAB/200 a požiadavku na PRD/300. Ktorá patrí do cvičenia?
3. V povolenom LAB overte identifikačné údaje systému v stavových informáciách. Bez prístupu napíšte kontrolný formulár.

**Očakávaný výstup:** Formulár so SID, mandantom, inštanciou, účelom, rolou a režimom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Výukový rozsah je LAB/200, A01 alebo A02. PRD/300 do cvičenia nepatrí. Mandant je logická jednotka dát, SID identifikuje systém; ani jeden údaj sám osebe nenahrádza schválenie. Universal ID nie je oprávnenie na administráciu ERP.

</details>

### 🖥️ Cvičenie 2 - Architektúra AS ABAP

**Cieľ:** Zmapovať cestu dialógovej požiadavky od rozhrania po databázu.

**Predpoklady:** Diagram v hlavnom materiáli, modelové dáta. 🟠

1. Nakreslite používateľa, SAP GUI/Fiori, aplikačnú inštanciu, dispatcher, DIA proces, centrálne služby a databázu.
2. Označte miesto rozdelenia požiadaviek a miesto trvalého uloženia dát.
3. Pri probléme s prihlásením odlíšte klient, sieť/prístup, aplikáciu a databázu.

**Očakávaný výstup:** Schéma so štyrmi kontrolnými hranicami.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Dispatcher organizuje požiadavky pre pracovné procesy; dáta trvalo ukladá databáza. Centrálne služby zabezpečujú koordináciu. Pomalá obrazovka sama osebe nedokazuje databázový problém: najprv čas, rozsah a monitorovacie dôkazy.

</details>

### ⌨️ Cvičenie 3 - Výber nástroja podľa problému

**Cieľ:** Vybrať čítací monitor bez použitia administračných zásahov.

**Predpoklady:** SAP Learning a tabuľka hlavného materiálu. 🟠

1. Priraďte pomalú požiadavku aktuálnej inštancie, zrušenú dávku, chybu ABAP, systémovú udalosť, zlyhanú autorizáciu a transportné protokoly k vhodnému nástroju.
2. Pri každom napíšte, čo budete čítať, a čo nesmiete spustiť.
3. Rozlíšte klasický SAP GUI od Public Edition, kde nemáte automaticky prístup ku klasickým transakciám.

**Očakávaný výstup:** Mapa šiestich incidentov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`SM50` - pracovné procesy; `SM37` - stav a protokol dávky; `ST22` - short dump; `SM21` - systémové udalosti; `SU53` - posledná neúspešná autorizačná kontrola používateľa; `STMS` - zobrazenie transportného prostredia/protokolov. Nemeniť stav, údaje, role ani importné fronty.

</details>

### ⚙️ Cvičenie 4 - Snapshot pracovných procesov SM50

**Cieľ:** Vypočítať obsadenosť a vyhodnotiť jednorazovú snímku.

**Predpoklady:** Modelová tabuľka; povolený LAB len zobrazenie. 🟢/🟠

1. V `SM50` zistite typy a stavy procesov aktuálnej inštancie, ak je pridelená táto rola. Inak použite testovací riadok.
2. Vypočítajte podiel aktívnych DIA procesov A01 a A02.
3. Jeden aktívny proces trvá 90 s, ostatné do 2 s. Opíšte, aké ďalšie merania potrebujete.

**Očakávaný výstup:** Dva percentuálne podiely a návrh ďalšej čítacej kontroly.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A01: 6/8 = **75 %**. A02: 3/12 = **25 %**. Spolu 9/20 = **45 %** aktívnych procesov; to nie je priemer percent 50 %. Samotných 90 s nedokazuje zaseknutie. Potrebný je trend, typ požiadavky, čakanie a dopad. Proces nerušte.

</details>

### 📊 Cvičenie 5 - Odozva a vážený priemer

**Cieľ:** Správne vyhodnotiť interval s nerovnakým počtom požiadaviek.

**Predpoklady:** Spoločný modelový interval. 🟠

1. Vypočítajte priemer odozvy celého intervalu vážený počtom požiadaviek.
2. Porovnajte ho s jednoduchým priemerom inštancií.
3. Určte, či priemer sám preukazuje dostupnosť a maximálnu odozvu.

**Očakávaný výstup:** Vážená odozva a vysvetlenie obmedzení.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

(1200 × 800 + 800 × 400)/2000 = **640 ms**. Jednoduchý priemer je 600 ms, nesprávny pre tento súhrn. Priemer neukazuje maximá ani percentily, nenahrádza meranie dostupnosti. Porovnajte rovnaké intervaly a typ požiadaviek.

</details>

## II. 🧩 Praktické procesy a výpočty

### 🧭 Cvičenie 6 - Klasifikácia pracovných procesov

**Cieľ:** Priradiť DIA, BTC, UPD, SPO k typickej práci.

**Predpoklady:** Modelové úlohy, čítacia orientácia na povolenom monitore. 🟢/🟠

1. Priraďte interaktívny report, nočný export, databázovú aktualizáciu spracovanú aktualizačným procesom a tlač.
2. Rozlíšte dlhý bežiaci proces a dôkaz chyby.
3. Vysvetlite prepojenie požiadaviek s aplikačnými a funkčnými tímami.

**Očakávaný výstup:** Štyri priradenia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Interaktívna požiadavka typicky DIA; dávka BTC; aktualizácia UPD/UP2 podľa konfigurácie; tlač SPO. Typ procesu neznamená automaticky konkrétnu príčinu problému. Stav si vyžaduje kontext.

</details>

### ⏱️ Cvičenie 7 - Monitoring dávky SM37

**Cieľ:** Rozlíšiť plán, začiatok, ukončenie a dôvod zrušenia.

**Predpoklady:** Syntetický rozpis: MRP 04:00-04:14 Finished; REPORT 04:30-04:32 Cancelled; EXPORT plán 05:00 Released. 🟢/🟠

1. V schválenom LAB iba zobrazte existujúcu dávku cez `SM37` a dostupný log. Bez prístupu použite rozpis.
2. Vypočítajte skutočné dĺžky ukončených úloh.
3. Označte problém a vysvetlite, prečo export v čase 04:45 nie je automaticky chybný.

**Očakávaný výstup:** Dĺžky a poradie kontrol.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

MRP **14 min** a REPORT **2 min**; zrušený REPORT vyžaduje prvú kontrolu protokolu a závislostí. EXPORT čaká pred plánovaným časom. Nevytvárajte, neopakujte, nerušte ani neupravujte žiadnu dávku.

</details>

### 🧩 Cvičenie 8 - Závislosti dávok a oneskorenie

**Cieľ:** Vyhodnotiť kritickú cestu bez manuálneho spúšťania.

**Predpoklady:** Model: A=12 min od 04:00; B=8 min po A; C=15 min po A; D=5 min po B aj C; deadline 04:35. 🟠

1. Nakreslite graf A → B/C → D.
2. Vypočítajte najskorší koniec a časovú rezervu.
3. Simulujte predĺženie C na 22 min a posúďte deadline.

**Očakávaný výstup:** Dve časové osi.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A končí 04:12; B 04:20, C 04:27, D 04:32. Rezerva **3 min**. Pri C=22 min D končí 04:39, teda **4 min neskoro**. Ide o modelový výpočet; v systéme kontrolujte skutočné podmienky a čakanie.

</details>

### 🚨 Cvičenie 9 - ST22 a korelácia chyby

**Cieľ:** Nájsť relevantný výpis bez kopírovania citlivých logov.

**Predpoklady:** Modelový incident 10:17, LAB/200, programu TEST_MM_REPORT; výpisy 10:17/200, 10:16/100, 10:19/200 iný program. 🟢/🟠

1. V `ST22` iba zobrazte pridelený cvičný výpis; použite čas a mandant z incidentu.
2. Vyberte správne súvisiaci riadok v modelovej tabuľke.
3. Vytvorte anonymizované zhrnutie pre ABAP tím, bez obsahu pamäte alebo údajov používateľa.

**Očakávaný výstup:** Krátky incident s relevantným časom, kontextom a typom chyby.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Kandidát je 10:17/200/TEST_MM_REPORT. Ostatné záznamy nie sú automaticky súvisiace. Typ runtime chyby overte z prideleného záznamu, ak nie je k dispozícii, označte ho ako neznámy. Nevyvodzujte koreňovú príčinu z podobného času.

</details>

### 📋 Cvičenie 10 - SM21 a časová korelácia udalostí

**Cieľ:** Zostaviť časovú os systémových udalostí.

**Predpoklady:** Model: A01 hlásenie 10:10; A01 chyba služby 10:14; A02 bežná správa 10:16; incident 10:13-10:20. 🟢/🟠

1. V povolenom LAB vyhľadajte relevantné systémové udalosti cez `SM21`, bez otvárania nepovolených detailov.
2. Zoraďte modelové udalosti podľa času, pridajte inštanciu.
3. Rozlíšte koreláciu od kauzality; vyberte jednu ďalšiu čítaciu kontrolu.

**Očakávaný výstup:** Časová os a hypotézy.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Udalosť A01 10:14 spadá do intervalu a súvislosť treba preveriť; bežná správa A02 nie je dôkaz príčiny. Správa z 10:10 môže byť predchodcom, nie potvrdenou chybou. Porovnajte stav pracovných procesov, rozsah a službu.

</details>

### 🔐 Cvičenie 11 - SU53 a minimálne oprávnenia

**Cieľ:** Bezpečne zaznamenať vlastnú neúspešnú autorizačnú kontrolu.

**Predpoklady:** Modelové hlásenie o nedostatočnom oprávnení, povolený čítací LAB. 🟢/🟠

1. Ak ste v cvičnom systéme dostali neúspešné autorizačné overenie pri povolenej činnosti, využite `SU53`; nevytvárajte úmyselne nepovolené akcie.
2. Zaznamenajte anonymizovaný kontext a požadovanú funkciu, nie detailné údaje iných používateľov.
3. Modelovo navrhnite žiadosť o presne vymedzený rozsah zobrazenia.

**Očakávaný výstup:** Žiadosť s účelom, časom, systémom a rozsahom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`SU53` pomáha analyzovať posledné neúspešné overenie. Správca oprávnení preverí nevyhnutný rozsah, segregáciu činností a schválenie; nežiadajte širokú administrátorskú rolu ani neobchádzajte kontroly.

</details>

## III. 🧪 Integrované cvičenia a kontrola výsledkov

### 🔗 Cvičenie 12 - STMS, závislosti a poradie zmien

**Cieľ:** Vyhodnotiť modelové transporty bez importu.

**Predpoklady:** Tri modelové zmeny: T1 dátový prvok; T2 objekt závislý od T1; T3 report závislý od T2. QAS: T1 OK, T2 neúspešný test, T3 zatiaľ netestovaný. 🟠

1. Nakreslite závislosť T1 → T2 → T3.
2. V povolenej čítacej ukážke `STMS` identifikujte frontu a protokol, nič neimportujte.
3. Navrhnite podmienky funkčného schválenia pred produkciou.

**Očakávaný výstup:** Rozhodovací protokol.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

T2 a T3 nie sú pripravené na produkciu, úspech T1 nestačí. Oprava T2 v DEV, schválená opakovaná kontrola v QAS a test T3 sú podmienky. Samotný technický protokol nenahrádza funkčný test. Nedotýkajte sa importnej fronty.

</details>

### 📉 Cvičenie 13 - Dostupnosť služby a SLA

**Cieľ:** Počítať modelovú dostupnosť a rozlíšiť plánované odstávky.

**Predpoklady:** Model: 30 × 24 × 60 min, neplánované výpadky 18 a 42 min; SLA hypoteticky 99,9 % bez výnimiek. 🟠

1. Spočítajte celkový čas a neplánované výpadky.
2. Vypočítajte dostupnosť na dve desatinné miesta a maximálny výpadok podľa modelového SLA.
3. Označte rozdiel medzi touto definíciou a dostupnosťou konkrétnej aplikácie.

**Očakávaný výstup:** Percentuálny ukazovateľ, limit, vyhodnotenie.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Celkom 43 200 min; výpadky 60 min. Dostupnosť = (43 200 - 60)/43 200 × 100 = **99,86 %**. Limit 0,1 % × 43 200 = 43,2 min; prekročený o 16,8 min. Reálna definícia SLA môže vylučovať plánovanú údržbu a odlišne počítať dopad.

</details>

### 🧯 Cvičenie 14 - Rozdelenie zodpovedností pri incidente

**Cieľ:** Pripraviť bezpečné eskalácie bez neoverených zásahov.

**Predpoklady:** LAB/200; používatelia PP hlásia dlhé odozvy pri prehľade FG-100; druhá inštancia bez problému. 🟠

1. Identifikujte zasiahnutý proces PP a technický rozsah.
2. Priraďte úlohy Basis, funkčnému PP konzultantovi, ABAP a databázovému tímu.
3. Uveďte, aké dôkazy vyžiadate od každého, bez návrhu reštartu alebo zmeny dát.

**Očakávaný výstup:** Eskalácia so štyrmi vlastníkmi.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Basis: inštancia, čas a stav procesov; PP: obchodný proces a testovacie vstupy; ABAP: relevantný výpis alebo aplikačná analýza; DB tím: oprávnené metriky databázy. Hypotézy ostávajú hypotézami, kým ich dôkazy nepotvrdia.

</details>

### 🧪 Cvičenie 15 - Integrovaná analýza a kontrola výsledku

**Cieľ:** Pripraviť kompletný incident a overiť výstup po schválenej náprave.

**Predpoklady:** Model: incident 11:10-11:28, 12 požiadaviek z 60 nad limit 2 s; po oprave vlastníkom 3 zo 60 nad limit. 🟠

1. Vypočítajte podiel problémových požiadaviek pred a po.
2. Vytvorte protokol so zhrnutím rozsahu, nameranými faktami, chýbajúcimi dôkazmi a schválenou eskaláciou.
3. Navrhnite ďalší porovnateľný interval čítacieho monitorovania; nevyhlasujte odstránenie chyby len z jedného vzorkovania.

**Očakávaný výstup:** Protokol s dvoma výpočtami a kritériom akceptácie.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Pred: 12/60 = **20 %**; po: 3/60 = **5 %**, pokles o **15 percentuálnych bodov** (relatívne 75 %). Zlepšenie nie je dôkaz úplnej nápravy. Overte rovnaký typ požiadaviek, čas, rozsah, metriky a funkčný výstup; doplňte vlastníka a ďalšie meranie.

</details>

## ✅ Kontrolný zoznam

- [ ] Overený systém, mandant, časové pásmo a rola
- [ ] Zaznamenané len povolené monitorovacie údaje
- [ ] Rozlíšený stav, trend, dôkaz a hypotéza
- [ ] Žiadny reštart, zrušenie procesu, zmena roly ani import
- [ ] Eskalácia zodpovednému vlastníkovi a dokumentovaný dopad

## 📚 Oficiálne zdroje SAP

1. [SAP Learning - Describing AS ABAP](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite/describing-as-abap)
2. [SAP Learning - Monitoring Background Processing (SM37)](https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/monitoring-background-processing-1)
3. [SAP Help - ABAP Dump Analysis ST22](https://help.sap.com/docs/ABAP_PLATFORM_BW4HANA/ba879a6e2ea04d9bb94c7ccd7cdac446/ad36c646429e4fd0b1176150b0b5e124.html)
4. [SAP Help - Log and Traces Transactions (SM21, ST22)](https://help.sap.com/docs/SUPPORT_CONTENT/basis/3354611259.html?locale=en-US)
5. [SAP Help - Analyzing Authorization Checks (SU53)](https://help.sap.com/docs/SAP_NETWEAVER_AS_ABAP_FOR_SOH_740/c6e6d078ab99452db94ed7b3b7bbcccf/526716b3439b11d1896f0000e8322d00.html?version=7.40.22)
6. [SAP Learning - Imports Using TMS (STMS)](https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/imports-using-tms-1)
7. [SAP Learning - Technical Implementation and Operation I](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite)
8. [SAP Learning - Practice systems](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems)

SAP, SAP ERP, SAP S/4HANA a SAP Fiori sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislé výukové podklady, nie oficiálny certifikačný materiál.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ Hlavný materiál](SAP_System_Basis_Administration.md) | [SAP Moduly Lab](../README.md)
