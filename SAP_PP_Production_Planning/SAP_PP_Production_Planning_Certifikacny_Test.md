# SAP PP (Production Planning) - certifikačný tréning / Certification practice

**Overená referencia SAP / Verified SAP reference:** [C_TS422 - Production Planning and Manufacturing](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-production-planning-and-manufacturing)

Aktuálny formát overený na stránke SAP: system-based assessment. Tento autorský test ho nesimuluje. / This practice does not reproduce the current SAP exam format.

**Neoficiálny autorský tréning, nie oficiálny test SAP ani otázky zo skutočnej skúšky.** / **Original unofficial practice, not an actual or official SAP examination.**

**Certifikačná referencia / Certification reference:** C_TS422 - SAP Certified - SAP S/4HANA Cloud Private Edition, Production Planning and Manufacturing

Aktívna systémová certifikácia pre private edition/on-premise; test pokrýva kmeňové dáta, plánovanie a realizáciu výroby, nie plnú skúšku. / Active system-based certification; this test covers master data, planning and execution, not the full assessment.

Tento test je určený na samostatné precvičovanie vedomostí. Aktuálne SAP certifikácie môžu používať praktické systémové alebo scenárové hodnotenie; otázky s výberom odpovedí nenahrádzajú prácu v autorizovanom výukovom systéme. / This practice checks knowledge; current SAP certification may use practical system-based or scenario-based assessment. Multiple-choice practice is not a substitute for hands-on training.

**Zdrojové stránky SAP / Official SAP references:**
- [SAP practical certification exam FAQ](https://learning.sap.com/helpcenter/certification-support/certification-practical-exam)
- [Current SAP certification C_TS422](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-production-planning-and-manufacturing)
- [Implementing Manufacturing](https://learning.sap.com/learning-journeys/implementing-manufacturing-in-sap-s-4hana-cloud-private-edition)
- [Business processes in manufacturing](https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations)

## Test / Practice test

Počet otázok: 14. Odporúčaný čas: 25 minút (len pedagogické odporúčanie). Každá otázka má 1 bod; pri viacerých odpovediach označte presne uvedený počet. / 14 questions. Suggested time: 25 minutes (practice only). One point per item; select the stated number of choices.

[Riešenia / Answer key](SAP_PP_Production_Planning_Certifikacny_Test_Riesenia.md)

### 1.
**EN:** A bicycle requires two wheels and one frame. Which master data defines the quantity structure of these components?
**SK:** Bicykel potrebuje dve kolesá a jeden rám. Ktoré kmeňové údaje definujú množstvá komponentov?
**Select 1 / Vyberte 1.**

- A. Inspection characteristic / Kontrolný znak
- B. Sales area / Predajná oblasť
- C. Bill of material (BOM) / Kusovník
- D. Work centre / Pracovisko

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

EN: BOM records components and quantities for the produced material.

SK: Kusovník eviduje komponenty a množstvá vyrábaného materiálu.

</details>

### 2.
**EN:** Which object defines the sequence of manufacturing operations and their work centres?
**SK:** Ktorý objekt definuje poradie výrobných operácií a ich pracoviská?
**Select 1 / Vyberte 1.**

- A. Customer master / Kmeň odberateľa
- B. Purchase requisition / Nákupná požiadavka
- C. Physical inventory document / Inventúrny doklad
- D. Routing / Výrobný postup

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

EN: The routing describes how production is performed.

SK: Výrobný postup opisuje, ako sa výroba vykonáva.

</details>

### 3.
**EN:** Which two master-data objects are commonly linked by a production version?
**SK:** Ktoré dva objekty kmeňových dát bežne prepája výrobná verzia?
**Select 2 / Vyberte 2.**

- A. Bank account / Bankový účet
- B. Routing or recipe / Výrobný postup alebo receptúra
- C. Customer quotation / Cenová ponuka odberateľa
- D. Alternative BOM / Alternatívny kusovník

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B, D**

EN: A production version selects a valid quantity structure and process for production.

SK: Výrobná verzia vyberá platnú množstvovú štruktúru a proces výroby.

</details>

### 4.
**EN:** A material has demand for 100 units and usable stock of 35 units, with no receipts or other requirements. What is the simplified net shortage?
**SK:** Materiál má dopyt 100 ks, použiteľné zásoby 35 ks, bez príjmov či iných požiadaviek. Aký je zjednodušený čistý nedostatok?
**Select 1 / Vyberte 1.**

- A. 35 units / 35 ks
- B. 100 units / 100 ks
- C. 135 units / 135 ks
- D. 65 units / 65 ks

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

EN: Demand minus available stock equals 65 under the stated assumptions.

SK: Dopyt mínus dostupné zásoby je pri stanovených predpokladoch 65.

</details>

### 5.
**EN:** Which two outputs may MRP generate according to procurement configuration?
**SK:** Ktoré dva výstupy môže MRP vytvoriť podľa konfigurácie obstarávania?
**Select 2 / Vyberte 2.**

- A. Payroll run / Mzdový beh
- B. Purchase requisition / Nákupná požiadavka
- C. Customer invoice / Faktúra odberateľa
- D. Planned order / Plánovaná zákazka

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B, D**

EN: MRP proposes procurement or production replenishment depending on settings.

SK: MRP navrhuje doplnenie zásob nákupom alebo výrobou podľa nastavení.

</details>

### 6.
**EN:** A planner wants to inspect the current stock/requirements situation for one material in classic SAP GUI. Which transaction?
**SK:** Plánovač chce pozrieť aktuálny stav zásob a potrieb jedného materiálu v klasickom SAP GUI. Ktorá transakcia?
**Select 1 / Vyberte 1.**

- A. VF01 / VF01
- B. MD04 / MD04
- C. PA20 / PA20
- D. FB70 / FB70

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

EN: MD04 is the stock/requirements list in classic SAP GUI.

SK: MD04 je aktuálny zoznam zásob a potrieb v klasickom SAP GUI.

</details>

### 7.
**EN:** A planned order is converted to a production order. What changes?
**SK:** Plánovaná zákazka sa konvertuje na výrobnú zákazku. Čo sa mení?
**Select 1 / Vyberte 1.**

- A. A bill is directly issued to the customer. / Priamo sa vystaví faktúra odberateľovi.
- B. A physical inventory count is posted. / Zaúčtuje sa inventúrne počítanie.
- C. A planning proposal becomes an executable production order. / Plánovací návrh sa mení na realizovateľnú výrobnú zákazku.
- D. The material master is deleted. / Kmeň materiálu sa zmaže.

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

EN: Production orders support scheduling, release, material movements and confirmations.

SK: Výrobné zákazky podporujú plánovanie termínov, uvoľnenie, pohyby materiálu a potvrdenia.

</details>

### 8.
**EN:** Which two actions are typical production order execution steps?
**SK:** Ktoré dva kroky sú typické pri realizácii výrobnej zákazky?
**Select 2 / Vyberte 2.**

- A. Confirm operation quantities and times / Potvrdiť množstvá a časy operácií
- B. Create customer master / Vytvoriť kmeň odberateľa
- C. Post employee salary / Zaúčtovať mzdu zamestnanca
- D. Issue components / Vydať komponenty

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, D**

EN: Component consumption and confirmations are part of manufacturing execution.

SK: Spotreba komponentov a potvrdenia patria do realizácie výroby.

</details>

### 9.
**EN:** The actual component consumption exceeds the planned amount. What should the planner investigate first?
**SK:** Skutočná spotreba komponentu prevyšuje plán. Čo má plánovač preveriť najskôr?
**Select 1 / Vyberte 1.**

- A. Bank reconciliation / Bankové odsúhlasenie
- B. Tax jurisdiction only / Iba daňovú jurisdikciu
- C. Actual goods issues, scrap and BOM quantities / Skutočné výdaje, odpad a množstvá kusovníka
- D. Customer email only / Iba email odberateľa

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

EN: Comparing actual consumption against planned quantities helps explain a variance.

SK: Porovnanie skutočnej spotreby s plánovanými množstvami pomáha vysvetliť odchýlku.

</details>

### 10.
**EN:** For 20 finished units with exactly 3 components per unit and no scrap, how many components are planned?
**SK:** Pre 20 hotových kusov s presne 3 komponentmi na kus a bez odpadu, koľko komponentov sa plánuje?
**Select 1 / Vyberte 1.**

- A. 20 / 20
- B. 23 / 23
- C. 17 / 17
- D. 60 / 60

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

EN: 20 × 3 = 60 under the simplified assumptions.

SK: 20 × 3 = 60 pri zjednodušených predpokladoch.

</details>

### 11.
**EN:** What does a planned work centre capacity shortage indicate?
**SK:** Čo naznačuje plánovaný nedostatok kapacity pracoviska?
**Select 1 / Vyberte 1.**

- A. Material procurement is always complete. / Obstaranie materiálu je vždy dokončené.
- B. The invoice price is wrong. / Cena faktúry je nesprávna.
- C. Operation requirements exceed available capacity in the relevant period. / Požiadavky operácií prevyšujú dostupnú kapacitu v danom období.
- D. All quality checks passed. / Všetky kontroly kvality prešli.

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

EN: Capacity evaluation compares operation workload with available capacity.

SK: Vyhodnotenie kapacity porovnáva zaťaženie operácií s dostupnou kapacitou.

</details>

### 12.
**EN:** Finished goods receipt against a production order normally affects which two areas?
**SK:** Príjem hotových výrobkov z výrobnej zákazky bežne ovplyvní ktoré dve oblasti?
**Select 2 / Vyberte 2.**

- A. Order-related inventory and accounting postings where relevant / Súvisiace skladové a účtovné zápisy podľa nastavenia
- B. Finished product stock / Zásoby hotového výrobku
- C. Customer master address / Adresa odberateľa
- D. Payroll tax bracket / Mzdové daňové pásmo

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, B**

EN: Goods receipt records completed yield and the corresponding inventory posting.

SK: Príjem eviduje dokončené množstvo a príslušný zápis zásob.

</details>

### 13.
**EN:** Which object is important for defining an operation's scheduling data and capacity?
**SK:** Ktorý objekt je dôležitý pre definovanie plánovania termínov a kapacity operácie?
**Select 1 / Vyberte 1.**

- A. Quotation / Cenová ponuka
- B. Customer account group / Skupina účtov odberateľa
- C. Work centre / Pracovisko
- D. Dunning procedure / Upomienkový postup

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

EN: Work centres support scheduling and capacity information.

SK: Pracoviská podporujú údaje termínového plánovania a kapacity.

</details>

### 14.
**EN:** A production order is technically complete. Which action remains a distinct period-end accounting procedure?
**SK:** Výrobná zákazka je technicky ukončená. Ktorý krok zostáva samostatným účtovným procesom na konci obdobia?
**Select 1 / Vyberte 1.**

- A. Customer credit check / Kontrola kreditu odberateľa
- B. Routing display / Zobrazenie výrobného postupu
- C. Settlement / Zúčtovanie
- D. Create inspection characteristic / Vytvorenie kontrolného znaku

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

EN: Settlement is distinct from technical completion and transfers costs according to rules.

SK: Zúčtovanie je odlišné od technického ukončenia a prenáša náklady podľa pravidiel.

</details>

