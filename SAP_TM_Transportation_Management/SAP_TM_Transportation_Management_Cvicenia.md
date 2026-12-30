# 🧪 SAP TM - Transportation Management: Praktické cvičenia

Pracovný zošit k plánovaniu, realizácii a finančnému vyhodnoteniu dopravy SAP TM. Nadväzuje na procesy predaja, nákupu, skladu a výroby. SAP TM v S/4HANA má vlastný dokumentový model; klasický LE-TRA v SAP ECC nie je jeho totožným nástrojom. Moderné aplikácie, funkcie a integráciu treba overiť podľa edície, licencie a roly. Nadväzuje na [hlavný materiál](SAP_TM_Transportation_Management.md) a [spoločný úvod SAP PP](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md).

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> V živom školskom systéme možno len zobraziť pridelené testovacie Freight Units, Freight Orders či plánovacie pohľady. Tvorba, pridelenie, tenderovanie, zmena statusu, potvrdenie, odoslanie správ dopravcovi alebo finančné vysporiadanie sú v tomto zošite modelové a offline; iba explicitne schválený školský zápis je možný pod dohľadom. Neposielajte reálne zásielky, faktúry ani objednávky. Všetky hodnoty sú testovacie. Účet SAP neposkytuje automaticky prístup do ECC ani S/4HANA; tento repozitár neobsahuje licencie, heslá ani ERP server.

## 🧭 Ako pracovať s cvičeniami

| Režim | Čo robíte |
|---|---|
| 🟢 Zobrazenie | Prezeráte iba pridelené testovacie údaje a dodržiavate oprávnenia. |
| 🟠 Simulácia | Výpočet, modelová obrazovka, papier alebo tabuľka bez zásahu do ERP. |
| 🔵 Testovací zápis | Iba výslovne povolený zápis v pridelenom neprodukčnom systéme; inak simulácia. |

**Odovzdanie:** pri každej úlohe zaznamenajte prostredie a režim, vstupy, zvolený nástroj, výsledok a prípadnú odchýlku. Nezverejňujte interné identifikátory, osobné údaje, logy ani prihlasovacie údaje. Všetky kontrolné výsledky sú modelové, nie záznamy zo živého SAP.

## 📋 Spoločný testovací scenár

Modelová organizácia ITA-1100: výrobný závod 1100, FG-100 v ks (10 kg/kus netto). Všetky časy, lokality, vzdialenosti, ceny a zdroje sú fiktívne, nie navigačné pokyny alebo cenové ponuky. Plánovanie zjednodušujeme na cestnú dopravu. Hmotnosti v tabuľke sú brutto vrátane obalu.

| Prepravná jednotka | Miesto nákladu → vykládky | Počet kusov | Brutto | Objem | Okno vykládky |
|---|---|---:|---:|---:|---|
| FU-A | L1100 → L-A | 40 | 440 kg | 2,0 m³ | 11:00-11:30 |
| FU-B | L1100 → L-A | 30 | 330 kg | 1,5 m³ | 11:00-12:00 |
| FU-C | L1100 → L-B | 25 | 275 kg | 1,4 m³ | 13:00-14:00 |

| Vozidlo | Nosnosť | Objem | Cena modelovej jazdy |
|---|---:|---:|---:|
| V1 | 900 kg | 5 m³ | 70 EUR + 0,80 EUR/km |
| V2 | 1200 kg | 6 m³ | 100 EUR + 0,70 EUR/km |

Vzdialenosti L1100 → L-A 80 km, L1100 → L-B 120 km, L-A → L-B 60 km. Rovnaké vzdialenosti v opačnom smere. Priemerná modelová rýchlosť 60 km/h, príprava a nakládka 30 min, vykládka na každom mieste 20 min. Nejde o reálny optimizačný algoritmus; nezohľadňujeme premávku, prestávky vodiča, obmedzenia komunikácií, tarifnú konfiguráciu ani legislatívu.

## I. 🖥️ Orientácia a čítanie dát

### 🧭 Cvičenie 1 - Výukové prostredie a hranice TM

**Cieľ:** Rozlíšiť ECC LE-TRA a SAP TM, náklady a práva.

**Predpoklady:** Spoločný úvod SAP PP, hlavný TM materiál. 🟠

1. Porovnajte klasické dopravné doklady ECC LE-TRA a prepravné jednotky/doklady SAP TM.
2. V schválenom školskom prostredí overte edíciu, rolu a dostupnú aplikáciu; inak pracujte bez účtu s modelom.
3. Vyberte čítacie cvičenie, ktoré nevyžaduje tenderovanie alebo zmenu stavu.

**Očakávaný výstup:** Prehľad dvoch technológií a spôsobu štúdia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Historický ECC LE-TRA rieši vlastný model shipment dokladov, TM v S/4HANA pracuje s Freight Units a Freight Orders/Freight Bookings. Funkcie, rozsah trialu a oprávnenia sa líšia. Nesmie sa predpokladať dostupnosť všetkých aplikácií iba preto, že používateľ má SAP účet.

</details>

### ⌨️ Cvičenie 2 - Fiori aplikácie TM a ich identifikátory

**Cieľ:** Odlíšiť App ID od klasického transakčného kódu SAP GUI.

**Predpoklady:** SAP Help a Fiori Reference Library. 🟢/🟠

1. Priraďte tri nástroje k zoznamu prepravných jednotiek, plánovaciemu kokpitu a správe Freight Orders.
2. Overte v oficiálnej knižnici presnú edíciu, rolu a dostupnosť, prípadne zapíšte, že nie je dostupná.
3. V schválenom launchpade zobrazte pridelený doklad bez zmien; App ID nevpisujte automaticky do GUI.

**Očakávaný výstup:** Tri nástroje, ID a účel.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Manage Freight Units `F3637`, Transportation Cockpit `/SCMTMS/PLN` (identifikátor aplikácie v dokumentácii podporovaných edícií) a Manage Freight Orders `F3635`. ID nie je automaticky klasické GUI transakčné pole. Používajte čítací režim; aplikácie môžu umožňovať zápis.

</details>

### 🧩 Cvičenie 3 - Dopyt a prepravná jednotka

**Cieľ:** Rozlíšiť zdrojový doklad SD/MM od prepravného dopytu a Freight Unit.

**Predpoklady:** Modelová objednávka FG-100, množstvo 40 ks pre L-A. 🟠

1. Nakreslite objednávka/dodávka → transportation requirement → Freight Unit → plánovanie → Freight Order.
2. Zapíšte termín, lokalitu, hmotnosť, množstvo a referenciu z modelu FU-A.
3. Označte, ktoré údaje chýbajú pre konkrétne vozidlo a dopravcu.

**Očakávaný výstup:** Jedna prepravná jednotka s referenčným dokladom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

FU-A má 40 ks, 440 kg brutto, 2 m³, náklad L1100 a cieľ L-A s oknom 11:00-11:30. Freight Unit vyjadruje dopyt. Vozidlo a dopravný plán patria k plánovaniu kapacity a Freight Order, nie sú automaticky dané samotnou objednávkou.

</details>

### 📍 Cvičenie 4 - Kvalita údajov lokality a trasy

**Cieľ:** Posúdiť, ktoré údaje treba získať pred plánovaním.

**Predpoklady:** Lokality L1100, L-A, L-B, testovacie vzdialenosti. 🟠

1. Zostavte tabuľku miest s typom nakládky/vykládky a známymi časovými oknami.
2. Identifikujte vzdialenosti pre L-A → L-B a návrat L-B → L1100.
3. Vymenujte ďalšie prevádzkové obmedzenia bez ich domýšľania (napr. obmedzenia vjazdu alebo dostupnosť rampy).

**Očakávaný výstup:** Mapa zdroj/cieľ a zoznam neznámych obmedzení.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Modelové vzdialenosti 60 km a 120 km. Reálny návrh vyžaduje validované adresy, lokality, časové okná, jednotky a prevádzkové obmedzenia. Neznámy parameter sa označí na doplnenie, nie nahradí náhodným údajom.

</details>

### 📋 Cvičenie 5 - Kontrola Freight Unit F3637

**Cieľ:** Čítať stav a referencie bez vytvorenia nového dokladu.

**Predpoklady:** Povolená čítacia aplikácia Manage Freight Units alebo syntetické FU-A až FU-C. 🟢/🟠

1. Zobrazte existujúcu pridelenú Freight Unit, overte referenciu, stav, množstvo, hmotnosť a objem; bez prístupu použite tabuľku.
2. Vypočítajte celok množstiev, hmotností a objemov pre tri modelové jednotky.
3. Označte, či všetky jednotky majú rovnaký cieľ.

**Očakávaný výstup:** Súhrn troch požiadaviek.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Spolu **95 ks, 1045 kg, 4,9 m³**. FU-A a FU-B smerujú do L-A; FU-C do L-B. Samotné zobrazenie Freight Unit nenahrádza kontrolu termínov, čakania, kompatibility a plánovacieho stavu.

</details>

## II. 🧩 Praktické procesy a výpočty

### 🚛 Cvičenie 6 - Kapacita a konsolidácia

**Cieľ:** Vybrať vhodné vozidlo podľa hmotnosti aj objemu.

**Predpoklady:** Tri Freight Units a dve modelové vozidlá. 🟠

1. Otestujte spoločnú nakládku všetkých jednotiek na V1 a V2.
2. Otestujte spojenie FU-A + FU-B na V1.
3. Pre prípustné aj neprípustné varianty vypočítajte hmotnostné a objemové využitie.

**Očakávaný výstup:** Tabuľka prípustných kombinácií.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

V1 pre všetky: 1045/900=116,11 %, 4,9/5=98 % - **neprípustné hmotnosťou**. V2: 1045/1200=87,08 %, 4,9/6=81,67 % - kapacitne možné. FU-A+B na V1: 770/900=85,56 %, 3,5/5=70 %. Ďalšie obmedzenia môžu variant vylúčiť.

</details>

### 🧩 Cvičenie 7 - Freight Unit Building - modelové delenie

**Cieľ:** Pochopiť vplyv množstva a pravidiel na delenie prepravných jednotiek.

**Predpoklady:** Testovacia požiadavka 95 ks FG-100 do jednej lokality; výlučne modelový limit 40 ks/FU. 🟠

1. Rozdeľte požiadavku na najmenší počet FU bez porušenia limitu.
2. Spočítajte množstvo v poslednej jednotke.
3. Porovnajte s reálnym scenárom, kde sa destinácie, balenia a termíny líšia.

**Očakávaný výstup:** Modelový zoznam jednotiek.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

40 + 40 + 15 = 95 ks, teda **3 FU**, posledná 15. V skutočnom systéme pravidlá Freight Unit Building Rule zohľadňujú konfiguráciu, jednotky, produktové obmedzenia, termíny a lokality. Tento limit nie je predvolené SAP pravidlo.

</details>

### 🗺️ Cvičenie 8 - Porovnanie trás a nákladov

**Cieľ:** Vyhodnotiť konsolidovanú a samostatnú jazdu.

**Predpoklady:** Náklady modelu, všetky jazdy s návratom do skladu. 🟠

1. Pre V2 vypočítajte okružnú trasu L1100 → L-A → L-B → L1100.
2. Pre V1 vypočítajte dve samostatné spiatočné jazdy pre A+B a C.
3. Porovnajte cenu a vzdialenosť, ale ešte nerozhodujte bez kontroly termínov.

**Očakávaný výstup:** Dve trasy a ceny.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

V2: 80+60+120 = **260 km**, 100+260×0,70 = **282 EUR**. V1 dve jazdy: 160+240=400 km; 2×70+400×0,80 = **460 EUR**. Konsolidácia je modelovo lacnejšia o 178 EUR a kratšia o 140 km. Musí ešte splniť časové a ďalšie obmedzenia.

</details>

### ⏱️ Cvičenie 9 - Časové okná a modelová časová os

**Cieľ:** Skontrolovať uskutočniteľnosť konsolidovanej trasy.

**Predpoklady:** V2, modelový začiatok nakládky 09:00, rýchlosť 60 km/h, okná A/B. 🟠

1. Vypočítajte odchod po 30 min, príchod na L-A, začiatok a koniec vykládky po zohľadnení okna.
2. Vypočítajte príchod na L-B, čakanie a koniec vykládky.
3. Určte čas návratu do L1100. Predpokladáme spoločné okno na A od 11:00 pre obe jednotky.

**Očakávaný výstup:** Kompletná časová os.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Odchod 09:30; L-A príchod 10:50, vykládka 11:00-11:20. L-B príchod 12:20, vykládka 13:00-13:20. Návrat po 120 min = **15:20**. Model spĺňa okná; reálny plán musí zohľadniť časové obmedzenia vozidla, vodiča, rampa a prevádzku.

</details>

### 📋 Cvičenie 10 - Freight Order F3635 a kontrolný formulár

**Cieľ:** Navrhnúť prepravný doklad bez vytvorenia v systéme.

**Predpoklady:** Vybraná konsolidovaná trasa a tri modelové Freight Units. 🟢/🟠

1. V povolenom launchpade zobrazte pridelený Freight Order cez F3635, zaznačte referencie a stav; nepoužite akcie zmeny.
2. Offline vyplňte plán pre V2: zdroj, dve miesta vykládky, hmotnosť, objem a časové okná.
3. Rozlíšte plánované termíny od skutočne potvrdených časov a priraďte referencie FU-A/B/C.

**Očakávaný výstup:** Modelový formulár FO-110 s plánom.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

FO-110 predstavuje modelový kapacitný doklad V2, 1045 kg/4,9 m³, priradené tri FU, trasa 260 km s návratom, čas 09:30-15:20. Nejde o skutočný SAP doklad. Plánovaná hodnota nie je vykonaný status ani záväzok dopravcu.

</details>

### 💰 Cvičenie 11 - Rozdelenie nákladu medzi Freight Units

**Cieľ:** Priradiť modelové dopravné náklady podľa hmotnosti a skontrolovať sumu.

**Predpoklady:** Celkový náklad V2=282 EUR, FU-A 440 kg, FU-B 330 kg, FU-C 275 kg. 🟠

1. Rozdeľte náklady pomerom brutto hmotnosti.
2. Zaokrúhlite položky na centy a skontrolujte súčet proti celku.
3. Vysvetlite prečo nami použitý pomer nie je univerzálny algoritmus SAP.

**Očakávaný výstup:** Tri položky nákladov v EUR.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

A = 282×440/1045 = **118,74 EUR**; B = **89,05 EUR**, C = **74,21 EUR** po zaokrúhlení. Suma 282,00 EUR. Skutočná distribúcia závisí od zvoleného profilu, tarifných pravidiel, prípustného scenára, meny a integračných nastavení.

</details>

## III. 🧪 Integrované cvičenia a kontrola výsledkov

### 🕒 Cvičenie 12 - Odchýlka realizácie a včasnosť

**Cieľ:** Rozlíšiť plán, skutočný čas a stav doručenia.

**Predpoklady:** Model A plánovaný začiatok 11:00, skutočný príchod 11:25, vykládka do 11:45; B plán 13:00, príchod 14:10. 🟠

1. Porovnajte skutočné príchody so začiatkom plánovaného okna pre L-A a L-B.
2. Rozlíšte splnenie podmienky včasného príchodu od včasného dokončenia vykládky.
3. Vypočítajte podiel včasných zastavení podľa príchodu.

**Očakávaný výstup:** Protokol s dvoma časmi a definíciou KPI.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

L-A príchod 11:25 je v okne 11:00-11:30, ale dokončenie 11:45 je po ňom o 15 min. L-B príchod 14:10 je neskoro o 10 min. Podľa včasnosti príchodu 1 z 2 = **50 %**. Definícia výsledku pre každú SLA sa musí overiť.

</details>

### 🔗 Cvičenie 13 - Integrácia skladu EWM a dopravy TM

**Cieľ:** Kontrolovať pripravenosť tovaru a časové okno bez falošných potvrdení.

**Predpoklady:** Model: plánovaný odchod 09:30, sklad pripravený 09:20, požadovaná nakládka 30 min. 🟠

1. Vypočítajte reálny najskorší odchod.
2. Zistite, či ďalšia trasa stihne L-A po jazde 80 km pri 60 km/h.
3. Určte, kto preverí zmenu skladového stavu a kto aktualizuje dopravný plán v riadenom procese.

**Očakávaný výstup:** Integračný kontrolný riadok.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Odchod najskôr 09:50; jazda 80 min, príchod **11:10**, ešte v okne L-A, vykládka do 11:30. EWM rieši pripravenosť, nakládku a skladové úlohy, TM plánovanie a realizáciu dopravy. Integrácia ASR je len v podporovaných nasadeniach; neoznačujte plán za skutočnosť.

</details>

### 🧾 Cvičenie 14 - Freight settlement a kontrola faktúry

**Cieľ:** Odlišovať plánovanú cenu a doklad vysporiadania od faktúry dopravcu.

**Predpoklady:** Model náklad 282 EUR, fakturované 300 EUR, rozdielový limit modelovej kontroly 5 EUR. 🟠

1. Vypočítajte absolútnu a relatívnu odchýlku faktúry od plánu.
2. Porovnajte s limitom a určte kontrolné podklady: prepravná referencia, skutočný výkon, schválené sadzby, dôkaz dodatočného poplatku.
3. Navrhnite eskaláciu pre MM/FI/CO, neúčtujte ani automaticky neschvaľujte faktúru.

**Očakávaný výstup:** Kontrolný protokol.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Rozdiel **18 EUR**, relatívne 18/282×100 = **6,38 %**, nad modelovým limitom o 13 EUR. Odchýlka vyžaduje kontrolu; samotný plán nie je faktúra. Freight settlement a fakturačné overenie sa riadia konkrétnym integračným scenárom a oprávnením.

</details>

### ✅ Cvičenie 15 - Integrovaný scenár od objednávky po vysporiadanie

**Cieľ:** Vypracovať kontrolný protokol transparentného prepravného procesu.

**Predpoklady:** Spoločný scenár všetkých troch FU. 🟠

1. Nakreslite tok SD/MM → Freight Unit → Freight Order → koordinácia EWM → realizácia → náklady → podklad vysporiadania.
2. Porovnajte kapacity, vzdialenosti, náklady a časové okná V1 a V2, vyberte modelový variant.
3. Uveďte kontrolu 95 ks/1045 kg/4,9 m³, rozdelenie 282 EUR a neoverené obmedzenia. Zaznamenajte odchýlku faktúry a zakázané akcie.

**Očakávaný výstup:** Úplný modelový dokumentový a finančný tok s kontrolou súčtov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

V2 je v tomto zjednodušení kapacitne možný, s výukovým nákladom 282 EUR a trasou 260 km; časový model sa zmestí do okien. Náklad distribuovaný 118,74+89,05+74,21 = 282. Odchýlka faktúry +18 EUR sa eskaluje. Skutočné optimalizačné rozhodnutie musí overiť všetky obmedzenia a schválené obchodné pravidlá; nikdy nevytvárajte reálny doklad na cvičenie.

</details>

## ✅ Kontrolný zoznam

- [ ] Dopyt, prepravná jednotka, prepravný doklad a zdroj rozlíšené
- [ ] Jednotky množstva, hmotnosti, objemu, meny a vzdialenosti zladené
- [ ] Kapacitné aj časové obmedzenia vyhodnotené súčasne
- [ ] Plánované a skutočné udalosti/stavy oddelené
- [ ] Rozdelené náklady sa rovnajú celkovým nákladom
- [ ] Žiadny reálny tender, objednávka, potvrdenie ani vysporiadanie

## 📚 Oficiálne zdroje SAP

1. [SAP Learning - Defining Transportation Documents](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/defining-transportation-documents_d7d89319-e8ad-44b3-9eb3-b77eb576bf4e)
2. [SAP Learning - Creating Freight Units](https://learning.sap.com/courses/planning-and-execution-in-sap-s-4hana-transportation-management/creating-freight-units)
3. [SAP Learning - Defining Planning Processes](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/defining-planning-processes_c47bf785-22c2-4136-8ffd-83b8a22718d6)
4. [SAP Help - Review Freight Unit Details (F3637)](https://help.sap.com/docs/s4hana-cloud-best-practices/external-transportation-planning-6w1-jp/review-freight-unit-details?locale=en-US&state=PRODUCTION&version=2608)
5. [SAP Help - Manage Freight Orders (F3635)](https://help.sap.com/docs/s4hana-cloud-best-practices/manual-transportation-planning-6w2-ua/receive-freight-order-confirmation-delivery-stage-for-advanced-intercompany-business-processes?locale=en-US&state=PRODUCTION&version=2608)
6. [SAP Help - KPIs in Transportation Cockpit (/SCMTMS/PLN)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f5d3e1005efd4e86acf9a65abf428082/d898093219c243508311f907ee934a57.html?version=2025.000)
7. [SAP Help - Freight Order Management](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/ff8bbbea9bd0421b9f833793d8d52b3d.html?locale=en-US&state=PRODUCTION&version=2025.002)
8. [SAP Learning - Configuring Logistics Integration](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-transportation-management/configuring-logistics-integration_f3cb2e37-ebf3-4939-bb52-4d001e2e13e3)
9. [SAP Learning - Distributing Freight Costs](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/distributing-freight-costs_b4aa3a98-2f13-4cc3-96ed-ce27cc38227c)
10. [SAP Learning - Analyzing End-to-End Transportation Process](https://learning.sap.com/courses/applying-planning-and-execution-in-sap-s-4hana-cloud-private-edition-transportation-management/analyzing-end-to-end-transportation-process_c89eaaf8-142a-4b94-be86-102623d96b48)
11. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

SAP, SAP ERP, SAP S/4HANA a SAP Fiori sú označenia SAP SE alebo jeho pridružených spoločností. Nezávislé výukové podklady, nie oficiálny certifikačný materiál.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ Hlavný materiál](SAP_TM_Transportation_Management.md) | [SAP Moduly Lab](../README.md)
