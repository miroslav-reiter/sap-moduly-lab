# SAP TM (Transportation Management) - Certifikačný cvičný test / Certification practice test

**Overená referencia SAP / Verified SAP reference:** [C_S4TM - Transportation Management](https://learning.sap.com/certifications/sap-certified-associate-transportation-management-in-sap-s-4hana)

Aktuálny formát overený na stránke SAP: scenario-based assessment. Tento autorský test ho nesimuluje. / This practice does not reproduce the current SAP exam format.

**Neoficiálny originálny cvičný test / Unofficial original practice test**

Autorské tréningové otázky, nie reálne skúškové otázky SAP ani záruka úspechu na skúške. / Original study questions, not real SAP exam questions or a guarantee of exam success.

Príbuzná aktuálna certifikácia SAP S/4HANA Cloud Private Edition, Transportation Management. Test je zameraný na TM, nie na staré LE-TRA. / Related current certification: SAP S/4HANA Cloud Private Edition, Transportation Management. This test focuses on TM, not legacy LE-TRA.

Dvanásť otázok. Pri každej vyberte uvedený počet odpovedí; 1 bod za presne správnu kombináciu. / Twelve questions. Select the specified number of answers; 1 point for an exactly correct combination.

[Riešenia / Answer key](SAP_TM_Transportation_Management_Certifikacny_Test_Riesenia.md)

## 1. Jedna odpoveď / Single answer

**SK:** Dodávka vyžaduje prepravu zo závodu k zákazníkovi. Ktorý objekt TM predstavuje prepravnú požiadavku na plánovanie?

**EN:** A delivery requires transport from a factory to a customer. Which TM object represents a transportable demand for planning?

- **A.** Warehouse quant / Skladový kvant
- **B.** Freight unit / Prepravná jednotka
- **C.** Service notification / Servisné hlásenie
- **D.** Payroll result / Výsledok miezd

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- **B.** Freight unit / Prepravná jednotka

Freight units represent demand to be planned. / Prepravné jednotky reprezentujú dopyt určený na plánovanie.

</details>

## 2. Jedna odpoveď / Single answer

**SK:** Plánovač spojí dve kompatibilné prepravné jednotky do jedného vozidla. Ktorý objekt predstavuje plánovanú realizáciu?

**EN:** A planner consolidates two compatible freight units onto one truck. Which object represents the planned execution?

- **A.** Purchase info record / Nákupný informačný záznam
- **B.** Material BOM / Kusovník materiálu
- **C.** Freight order / Prepravný príkaz
- **D.** Inventory document / Inventúrny doklad

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- **C.** Freight order / Prepravný príkaz

The freight order describes transportation execution and assigned demand. / Prepravný príkaz opisuje realizáciu prepravy a priradené požiadavky.

</details>

## 3. Jedna odpoveď / Single answer

**SK:** Zmluva s dopravcom určuje sadzby podľa vzdialenosti a hmotnosti. Ktorý objekt podporuje výpočet poplatkov?

**EN:** A carrier contract defines rates by distance and weight. Which object supports charge calculation?

- **A.** Equipment warranty / Záruka zariadenia
- **B.** Production routing / Výrobný postup
- **C.** Service notification / Servisné hlásenie
- **D.** Freight agreement with relevant rates / Prepravná zmluva s príslušnými sadzbami

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

- **D.** Freight agreement with relevant rates / Prepravná zmluva s príslušnými sadzbami

Freight agreements support applicable transport pricing. / Prepravné zmluvy podporujú stanovenie prepravných cien.

</details>

## 4. Dve odpovede / Two answers

**SK:** Ktoré dve obmedzenia sú relevantné pri rozhodovaní, či sa zásielky zmestia do vozidla?

**EN:** Which two constraints are relevant when deciding whether shipments fit on a truck?

- **A.** Volume capacity / Objemová kapacita
- **B.** Weight capacity / Nosnosť
- **C.** Employee payroll period / Mzdové obdobie zamestnanca
- **D.** Font size of customer name / Veľkosť písma mena zákazníka

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, B**

- **A.** Volume capacity / Objemová kapacita
- **B.** Weight capacity / Nosnosť

Weight and volume capacities constrain feasible loading. / Hmotnostná a objemová kapacita obmedzujú realizovateľnú nakládku.

</details>

## 5. Jedna odpoveď / Single answer

**SK:** Zásielka musí doraziť do 10:00. Ktoré plánovacie údaje treba skontrolovať?

**EN:** A shipment must arrive by 10:00. Which planning data should be checked?

- **A.** Cost centre description only / Iba opis nákladového strediska
- **B.** Time windows and travel time / Časové okná a jazdné časy
- **C.** Supplier tax number only / Iba daňové číslo dodávateľa
- **D.** Warehouse paint colour / Farbu náteru skladu

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- **B.** Time windows and travel time / Časové okná a jazdné časy

Scheduling must consider travel and pickup/delivery time constraints. / Plánovanie musí zohľadňovať jazdné časy a časové obmedzenia vyzdvihnutia a doručenia.

</details>

## 6. Jedna odpoveď / Single answer

**SK:** Dopravca odmietne ponúknutý prepravný príkaz. Čo má plánovač vykonať?

**EN:** A carrier refuses a freight order offered for execution. What should the planner do?

- **A.** Change unrelated product stock / Zmeniť nesúvisiacu zásobu produktu
- **B.** Record false carrier acceptance / Zaznamenať nepravdivé prijatie dopravcom
- **C.** Review tender response and select another eligible carrier / Skontrolovať odpoveď a vybrať iného vhodného dopravcu
- **D.** Delete all freight units / Zmazať všetky prepravné jednotky

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- **C.** Review tender response and select another eligible carrier / Skontrolovať odpoveď a vybrať iného vhodného dopravcu

Tendering records acceptance or rejection and supports carrier selection. / Dopytovanie eviduje prijatie alebo odmietnutie a podporuje výber dopravcu.

</details>

## 7. Jedna odpoveď / Single answer

**SK:** Vozidlo má počas jazdy meškanie. Ktoré údaje sú potrebné na riadenie realizácie?

**EN:** A truck is delayed on its journey. What data is needed to manage execution?

- **A.** Unrelated sales order from last year / Nesúvisiaca predajná objednávka z minulého roka
- **B.** Only annual payroll total / Iba ročná suma miezd
- **C.** Only material description / Iba opis materiálu
- **D.** Actual event and revised expected arrival / Skutočná udalosť a aktualizovaný očakávaný príchod

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

- **D.** Actual event and revised expected arrival / Skutočná udalosť a aktualizovaný očakávaný príchod

Actual events and updated estimates enable exception management. / Skutočné udalosti a aktualizované odhady umožňujú riadenie výnimiek.

</details>

## 8. Dve odpovede / Two answers

**SK:** Ktoré dva kmeňové údaje podporujú definovanie prepravnej siete?

**EN:** Which two master-data elements support defining a transportation network?

- **A.** Transportation lanes / Prepravné trasy
- **B.** General ledger chart entries only / Iba položky účtovej osnovy
- **C.** Locations / Lokality
- **D.** Payroll wage types / Mzdové druhy

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, C**

- **A.** Transportation lanes / Prepravné trasy
- **C.** Locations / Lokality

Locations and lanes describe network nodes and connections. / Lokality a prepravné trasy opisujú uzly a spojenia siete.

</details>

## 9. Jedna odpoveď / Single answer

**SK:** Plánovač potrebuje určiť náklady prepravy po jej realizácii. Ktorý proces je relevantný?

**EN:** A planner needs to determine transportation cost after execution. Which process is relevant?

- **A.** Production confirmation / Potvrdenie výroby
- **B.** Charge calculation and settlement / Výpočet poplatkov a vyúčtovanie
- **C.** Payroll clearing / Zúčtovanie miezd
- **D.** Inventory recount / Opakované prepočítanie zásob

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- **B.** Charge calculation and settlement / Výpočet poplatkov a vyúčtovanie

Charge calculation and settlement support the financial completion of freight services. / Výpočet poplatkov a vyúčtovanie podporujú finančné dokončenie prepravných služieb.

</details>

## 10. Jedna odpoveď / Single answer

**SK:** Výdajová dodávka sa nakladá na skladovej rampe. Ktorá integrácia je najviac relevantná?

**EN:** An outbound delivery is loaded at a warehouse dock. Which integration is most directly relevant?

- **A.** Financial year opening only / Iba otvorenie účtovného roka
- **B.** Human resources payroll only / Iba mzdy HR
- **C.** Warehouse execution and transportation execution / Skladová a prepravná realizácia
- **D.** Equipment depreciation only / Iba odpisovanie zariadenia

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- **C.** Warehouse execution and transportation execution / Skladová a prepravná realizácia

Warehouse and transport operations must coordinate loading and departure. / Skladové a prepravné operácie musia koordinovať nakládku a odchod.

</details>

## 11. Jedna odpoveď / Single answer

**SK:** Optimalizátor navrhne nerealizovateľnú trasu pre nedostupnú lokalitu. Čo treba opraviť?

**EN:** An optimizer proposes an infeasible route due to an inaccessible location. What should be corrected?

- **A.** Randomly increase stock / Náhodne zvýšiť zásobu
- **B.** Only the invoice date / Iba dátum faktúry
- **C.** Always accept the route / Vždy akceptovať trasu
- **D.** Master data and relevant constraints / Kmeňové údaje a relevantné obmedzenia

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

- **D.** Master data and relevant constraints / Kmeňové údaje a relevantné obmedzenia

Planning depends on valid network data and realistic constraints. / Plánovanie závisí od platných sieťových údajov a reálnych obmedzení.

</details>

## 12. Jedna odpoveď / Single answer

**SK:** Účastník pozná zásielky ECC LE-TRA. Ako sa má pripraviť na moderné SAP TM?

**EN:** A learner knows ECC LE-TRA shipments. How should they prepare for modern SAP TM?

- **A.** Learn freight units, freight orders, planning and settlement; verify edition / Naučiť sa prepravné jednotky, príkazy, plánovanie a vyúčtovanie; overiť edíciu
- **B.** Use only WM transfer orders / Použiť iba skladové príkazy WM
- **C.** Assume LE-TRA and TM documents are identical / Predpokladať identické doklady LE-TRA a TM
- **D.** Replace all TM processes with inventory counting / Nahradiť všetky procesy TM inventúrou

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A**

- **A.** Learn freight units, freight orders, planning and settlement; verify edition / Naučiť sa prepravné jednotky, príkazy, plánovanie a vyúčtovanie; overiť edíciu

Modern TM differs from classic shipment processing; verify the target solution. / Moderné TM sa líši od klasického spracovania zásielok; overte cieľové riešenie.

</details>

## Oficiálne zdroje / Official sources

1. [Transportation Management certification](https://learning.sap.com/certifications/sap-certified-associate-transportation-management-in-sap-s-4hana)
2. [Implementing Transportation Management learning journey](https://learning.sap.com/learning-journeys/implementing-transportation-management-in-sap-s-4hana-cloud)
3. [TM Business Processes](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management)
4. [Planning and Execution in TM](https://learning.sap.com/courses/planning-and-execution-in-sap-s-4hana-transportation-management)
