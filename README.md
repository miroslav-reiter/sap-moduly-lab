# 🧪 SAP Moduly Lab

Praktické vzdelávacie laboratórium pre podnikové moduly **SAP ERP (SAP ECC) a SAP S/4HANA**. Obsahuje vysvetlenia podnikových procesov, prehľady kmeňových dát, transakcií a SAP Fiori aplikácií, úlohy konzultantov a modelové cvičenia s kontrolou výsledkov.

## 🧭 Čo je SAP a na čo sa používa?

SAP SE je spoločnosť vyvíjajúca podnikové informačné systémy. SAP ERP (Enterprise Resource Planning) je integrovaná softvérová platforma, pomocou ktorej firmy koordinujú svoje procesy a pracujú s navzájom prepojenými dátami. SAP nie je jeden samostatný program, ale ekosystém produktov, technológií a funkčných oblastí.

1. 🏭 Výrobné podniky plánujú výrobné zákazky, kapacity, materiál a realizáciu výroby (PP).
2. ✅ Riadenie kvality zahŕňa kontroly materiálov, výrobkov a vyhodnotenie výsledkov (QM).
3. 📦 Nákup a logistika sledujú materiálové zásoby, dodávateľov a obstarávanie (MM).
4. 🛒 Predaj spracúva objednávky zákazníkov a dodávky (SD).
5. 💰 Účtovníctvo a controlling sledujú účtovné doklady, náklady a hospodársky výsledok (FI, CO).
6. 💻 Vývojári rozširujú riešenia pomocou ABAP a moderných vývojových nástrojov.
7. 👥 HCM/HR a Payroll podporujú personálnu administratívu a mzdy.
8. 🏬 WM a MM-IM riadia skladové operácie a evidenciu zásob; PM spravuje údržbu a PS podnikové projekty.
9. 📈 SAP BW podporuje dátové sklady a analytiku; SAP Basis zabezpečuje technickú správu systému.
10. 🛠️ CS a S/4HANA Service podporujú servis zákazníkov, EWM rozšírené skladové procesy a TM dopravu.

SAP ECC (ERP Central Component) označuje jadro staršej generácie SAP ERP. SAP S/4HANA je novšia generácia ERP postavená na databáze SAP HANA. SAP GUI je klientské rozhranie a SAP Fiori je moderný používateľský zážitok založený na aplikáciách a rolách. Samotné nainštalovanie SAP GUI alebo ABAP Development Tools nezabezpečí prístup k ERP serveru.

[Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

## 🕰️ Rýchly prehľad kľúčových systémov a databáz SAP

| N | Systém alebo produkt | Typ | Charakteristika | Oficiálna dokumentácia |
|---:|---|---|---|---|
| 1 | SAP R/2 | Historický ERP | Integrované podnikové aplikácie pre centrálne počítače (mainframe). | [História SAP](https://www.sap.com/about/company/history/1981-1990.html) |
| 2 | SAP R/3 | Historický ERP | Od roku 1992 klient-server architektúra s prezentačnou, aplikačnou a databázovou vrstvou. | [História SAP ERP](https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-s-4hana/getting-an-overview-of-sap-s-4hana) |
| 3 | SAP ECC (ERP Central Component) | ERP | Jadro SAP ERP 6.0 s klasickými modulmi a transakciami v SAP GUI. | [SAP ERP](https://help.sap.com/docs/SAP_ERP) |
| 4 | SAP HANA (SAP HANA Platform) | Databáza | In-memory databáza pre transakcie a analytiku, prevádzkovaná napríklad na vlastnej serverovej infraštruktúre (on-premise). | [SAP HANA Platform](https://help.sap.com/docs/r/product/SAP_HANA_PLATFORM) |
| 5 | SAP S/4HANA | ERP | Novšia generácia ERP od roku 2015, postavená na databáze SAP HANA. | [SAP S/4HANA](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE) |
| 6 | SAP S/4HANA Cloud | Cloudové ERP | Public Edition alebo Private Edition; podnikové procesy v cloudovom prostredí s rozdielnym rozsahom konfigurácie. | [Public Edition](https://help.sap.com/docs/SAP_S4HANA_CLOUD) / [Private Edition](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE) |
| 7 | SAP HANA Cloud | Cloudová databáza | Spravovaná databázová služba SAP BTP pre SQL, dátové modely a analytické aplikácie. | [SAP HANA Cloud](https://help.sap.com/docs/hana-cloud/sap-hana-cloud-getting-started-guide/sap-hana-cloud-components) |

**Kľúčový rozdiel:** SAP R/2, R/3, ECC a S/4HANA sú generácie podnikových ERP systémov. SAP HANA a SAP HANA Cloud sú databázové produkty, nie samostatné ERP s modulmi PP, MM, PM a podobne. SAP GUI je klientské rozhranie na prístup k vhodnému aplikačnému serveru.

## 🗂️ Prehľad SAP modulov a kľúčových SAP transakcií

| N | Modul | Oblasť | Kľúčové SAP transakcie | Materiály |
|---:|---|---|---|---|
| 1 | 📈 **SAP BW** (Business Warehouse) | Dátový sklad a analytika (klasické BW 7.x) | <details><summary>Zobraziť (5)</summary><code>RSA1</code> - administrácia BW<br><code>RSPC</code> - procesné reťazce<br><code>RSRT</code> - monitor a test BW dopytov<br><code>RSA3</code> - kontrola dát extraktora<br><code>RSPCM</code> - monitor procesných reťazcov</details> | [SAP BW](SAP_BW_Business_Warehouse/SAP_BW_Business_Warehouse.md) |
| 2 | 📊 **SAP CO** (Controlling) | Náklady a controlling | <details><summary>Zobraziť (5)</summary><code>KS03</code> - zobrazenie nákladového strediska<br><code>KSB1</code> - prehľad skutočných položiek nákladového strediska<br><code>CK11N</code> - vytvorenie kalkulácie materiálu<br><code>KP06</code> - plánovanie nákladov strediska<br><code>KO01</code> - vytvorenie internej zákazky</details> | [SAP CO](SAP_CO_Controlling/SAP_CO_Controlling.md) |
| 3 | 🛠️ **SAP CS** (Customer Service) | Servis zákazníkov v klasickom ECC | <details><summary>Zobraziť (5)</summary><code>IW51</code> - vytvorenie servisného hlásenia<br><code>IW31</code> - vytvorenie PM/CS zákazky<br><code>IW33</code> - zobrazenie PM/CS zákazky<br><code>IW52</code> - zmena servisného hlásenia<br><code>IW41</code> - potvrdenie servisnej zákazky</details> | [SAP CS](SAP_CS_Customer_Service/SAP_CS_Customer_Service.md) |
| 4 | 📦 **SAP EWM** (Extended Warehouse Management) | Rozšírené riadenie skladu | <details><summary>Zobraziť (5)</summary><code>/SCWM/MON</code> - monitor EWM<br><code>/SCWM/PRDI</code> - správa prichádzajúcej dodávky<br><code>/SCWM/PRDO</code> - správa odchádzajúceho dodacieho príkazu<br><code>/SCWM/TO_CONF</code> - potvrdenie skladovej úlohy<br><code>/SCWM/WAVE</code> - správa expedičných vĺn</details> | [SAP EWM](SAP_EWM_Extended_Warehouse_Management/SAP_EWM_Extended_Warehouse_Management.md) |
| 5 | 💰 **SAP FI** (Financial Accounting) | Finančné účtovníctvo | <details><summary>Zobraziť (5)</summary><code>FB50</code> - zadanie účtovného dokladu hlavnej knihy<br><code>FB03</code> - zobrazenie účtovného dokladu<br><code>FBL3N</code> - prehľad položiek hlavnej knihy<br><code>FB60</code> - zadanie faktúry dodávateľa<br><code>FB70</code> - zadanie faktúry odberateľa</details> | [SAP FI](SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting.md) |
| 6 | 👥 **SAP HCM / HR** (Human Capital Management) | Personálny manažment | <details><summary>Zobraziť (5)</summary><code>PA20</code> - zobrazenie personálnych údajov<br><code>PA30</code> - správa personálnych údajov<br><code>PA40</code> - personálne udalosti<br><code>PPOME</code> - zmena organizačnej štruktúry<br><code>CAT2</code> - zadanie časového výkazu</details> | [SAP HCM](SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management.md) |
| 7 | 📦 **SAP MM** (Materials Management) | Nákup a materiálové hospodárstvo | <details><summary>Zobraziť (5)</summary><code>ME21N</code> - vytvorenie nákupnej objednávky<br><code>MIGO</code> - zaúčtovanie pohybu materiálu<br><code>MIRO</code> - zadanie dodávateľskej faktúry<br><code>MM03</code> - zobrazenie materiálu<br><code>ME51N</code> - vytvorenie nákupnej požiadavky</details> | [SAP MM](SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) |
| 8 | 📋 **SAP MM-IM** (Inventory Management) | Evidencia zásob, pohybov a fyzická inventúra | <details><summary>Zobraziť (5)</summary><code>MIGO</code> - pohyby materiálu<br><code>MMBE</code> - prehľad zásob<br><code>MB51</code> - zoznam materiálových dokladov<br><code>MB52</code> - zoznam skladových zásob<br><code>MI01</code> - vytvorenie inventúrneho dokladu</details> | [SAP MM-IM](SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management.md) |
| 9 | 🧾 **SAP Payroll** | Mzdové spracovanie (HCM/PY) | <details><summary>Zobraziť (5)</summary><code>PA03</code> - riadiaci záznam miezd<br><code>PC00_M31_CALC_SIMU</code> - simulácia miezd pre Slovensko<br><code>PC_PAYRESULT</code> - zobrazenie výsledku miezd<br><code>PC00_M31_CALC</code> - výpočet miezd pre Slovensko<br><code>PC00_M31_CEDT</code> - výplatná páska pre Slovensko</details> | [SAP Payroll](SAP_Payroll/SAP_Payroll.md) |
| 10 | 🔧 **SAP PM** (Plant Maintenance) | Údržba technického majetku | <details><summary>Zobraziť (5)</summary><code>IW21</code> - vytvorenie hlásenia údržby<br><code>IW31</code> - vytvorenie zákazky údržby<br><code>IW41</code> - potvrdenie vykonanej práce<br><code>IE03</code> - zobrazenie zariadenia<br><code>IP01</code> - vytvorenie plánu údržby</details> | [SAP PM](SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance.md) |
| 11 | 🏭 **SAP PP** (Production Planning) | Plánovanie a riadenie výroby | <details><summary>Zobraziť (5)</summary><code>MD01</code> - celkový beh MRP<br><code>MD04</code> - aktuálne zásoby a potreby<br><code>CO01</code> - vytvorenie výrobnej zákazky<br><code>CS03</code> - zobrazenie kusovníka materiálu<br><code>CA03</code> - zobrazenie výrobného postupu</details> | [SAP PP](SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) |
| 12 | 🗂️ **SAP PS** (Project System) | Plánovanie a riadenie projektov | <details><summary>Zobraziť (5)</summary><code>CJ20N</code> - Project Builder<br><code>CJ30</code> - zmena pôvodného rozpočtu<br><code>CJI3</code> - prehľad skutočných položiek nákladov a výnosov<br><code>CN41N</code> - prehľad štruktúry projektu<br><code>CJ88</code> - zúčtovanie projektov a sietí</details> | [SAP PS](SAP_PS_Project_System/SAP_PS_Project_System.md) |
| 13 | ✅ **SAP QM** (Quality Management) | Riadenie kvality | <details><summary>Zobraziť (5)</summary><code>QA32</code> - pracovný zoznam kontrolných dávok<br><code>QE51N</code> - záznam výsledkov kontroly<br><code>QA11</code> - záznam rozhodnutia o použití<br><code>QP01</code> - vytvorenie kontrolného plánu<br><code>QM01</code> - vytvorenie hlásenia kvality</details> | [SAP QM](SAP_QM_Quality_Management/SAP_QM_Quality_Management.md) |
| 14 | 🛒 **SAP SD** (Sales and Distribution) | Predaj a distribúcia | <details><summary>Zobraziť (5)</summary><code>VA01</code> - vytvorenie predajnej objednávky<br><code>VL01N</code> - vytvorenie odchádzajúcej dodávky<br><code>VF01</code> - vytvorenie fakturačného dokladu<br><code>VK11</code> - vytvorenie cenovej podmienky<br><code>VA05</code> - zoznam predajných objednávok</details> | [SAP SD](SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution.md) |
| 15 | ⚙️ **SAP System / Basis** (System Administration) | Technická prevádzka a správa SAP | <details><summary>Zobraziť (5)</summary><code>SM50</code> - prehľad pracovných procesov<br><code>SM37</code> - kontrola dávkových úloh<br><code>ST22</code> - analýza runtime chýb ABAP<br><code>SU01</code> - správa používateľov<br><code>STMS</code> - správa transportov</details> | [SAP System](SAP_System_Basis_Administration/SAP_System_Basis_Administration.md) |
| 16 | 🚚 **SAP TM** (Transportation Management) | Plánovanie a riadenie dopravy | <details><summary>Zobraziť (5)</summary><code>F3637</code> - Manage Freight Units (Fiori)<br><code>/SCMTMS/PLN</code> - Transportation Cockpit<br><code>F3635</code> - Manage Freight Orders (Fiori)<br><code>/SCMTMS/LOC3</code> - definovanie prepravných lokalít<br><code>/SCMTMS/AUDIT</code> - kontrolný report TM (S/4HANA 2022+)</details> | [SAP TM](SAP_TM_Transportation_Management/SAP_TM_Transportation_Management.md) |
| 17 | 🏬 **SAP WM** (Warehouse Management) | Fyzické riadenie skladu | <details><summary>Zobraziť (5)</summary><code>LT01</code> - vytvorenie príkazu na skladový presun<br><code>LT12</code> - potvrdenie príkazu na presun<br><code>LS24</code> - prehľad skladových quantov podľa materiálu<br><code>LT21</code> - zobrazenie skladového príkazu<br><code>LI11N</code> - zadanie výsledku inventúrneho počítania</details> | [SAP WM](SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management.md) |

> SAP Payroll a MM-IM sú špecializované oblasti HCM a MM; SAP System/Basis je technická administrácia, SAP BW samostatný analytický produkt. Kódy označujú typické transakcie alebo výslovne uvedené aplikácie SAP Fiori, nie štatistické poradie používania. EWM a TM majú vlastné nástroje; SAP TM Fiori ID nie sú klasické kódy ECC. Klasické CS a moderné SAP S/4HANA Service nie sú totožné. Dostupnosť závisí od verzie, lokalizácie, nasadenia a oprávnení.


## 🧩 Praktické cvičenia pre jednotlivé SAP moduly

Samostatné pracovné zošity nadväzujú na hlavné materiály. Obsahujú postupy, testovacie dáta, očakávané výstupy a rozbaľovacie kontrolné riešenia. K dispozícii je **273 praktických cvičení v 17 pracovných zošitoch** (21 cvičení SAP PP a 252 nových cvičení v ostatných oblastiach).

<details>
<summary>🧩 Zobraziť 17 pracovných zošitov (273 cvičení)</summary>

| N | Modul | Praktické cvičenia | Počet |
|---:|---|---|---:|
| 1 | SAP BW (Business Warehouse) | [Cvičenia](SAP_BW_Business_Warehouse/SAP_BW_Business_Warehouse_Cvicenia.md) | 15 |
| 2 | SAP CO (Controlling) | [Cvičenia](SAP_CO_Controlling/SAP_CO_Controlling_Cvicenia.md) | 16 |
| 3 | SAP CS (Customer Service) | [Cvičenia](SAP_CS_Customer_Service/SAP_CS_Customer_Service_Cvicenia.md) | 17 |
| 4 | SAP EWM (Extended Warehouse Management) | [Cvičenia](SAP_EWM_Extended_Warehouse_Management/SAP_EWM_Extended_Warehouse_Management_Cvicenia.md) | 15 |
| 5 | SAP FI (Financial Accounting) | [Cvičenia](SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting_Cvicenia.md) | 16 |
| 6 | SAP HCM / HR (Human Capital Management) | [Cvičenia](SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management_Cvicenia.md) | 16 |
| 7 | SAP MM (Materials Management) | [Cvičenia](SAP_MM_Materials_Management/SAP_MM_Materials_Management_Cvicenia.md) | 15 |
| 8 | SAP MM-IM (Inventory Management) | [Cvičenia](SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management_Cvicenia.md) | 15 |
| 9 | SAP Payroll | [Cvičenia](SAP_Payroll/SAP_Payroll_Cvicenia.md) | 16 |
| 10 | SAP PM (Plant Maintenance) | [Cvičenia](SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance_Cvicenia.md) | 17 |
| 11 | SAP PP (Production Planning) | [Cvičenia](SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md) | 21 |
| 12 | SAP PS (Project System) | [Cvičenia](SAP_PS_Project_System/SAP_PS_Project_System_Cvicenia.md) | 17 |
| 13 | SAP QM (Quality Management) | [Cvičenia](SAP_QM_Quality_Management/SAP_QM_Quality_Management_Cvicenia.md) | 17 |
| 14 | SAP SD (Sales and Distribution) | [Cvičenia](SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution_Cvicenia.md) | 15 |
| 15 | SAP System / Basis | [Cvičenia](SAP_System_Basis_Administration/SAP_System_Basis_Administration_Cvicenia.md) | 15 |
| 16 | SAP TM (Transportation Management) | [Cvičenia](SAP_TM_Transportation_Management/SAP_TM_Transportation_Management_Cvicenia.md) | 15 |
| 17 | SAP WM (Warehouse Management) | [Cvičenia](SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management_Cvicenia.md) | 15 |

</details>

Cvičenia používajú modelové testovacie údaje. Zobrazovacie kroky sú určené pre autorizované výukové prostredie; zmeny vykonávajte iba v schválenom neprodukčnom klientovi. Všetky výpočtové úlohy majú offline alternatívu. Dostupnosť transakcií a Fiori aplikácií závisí od nasadenia, verzie a oprávnení.

## 📝 Certifikačná príprava SAP (EN / SK) / Certification practice

**17 neoficiálnych autorských testov, 214 dvojjazyčných otázok a 17 samostatných kľúčov riešení.** / 17 original unofficial practice tests, 214 bilingual questions and 17 separate explained answer keys.

Pod každou otázkou je rozbaľovacia správna odpoveď s vysvetlením v slovenčine aj angličtine; predvolene je skrytá. / Each question includes a collapsed answer with an explanation in Slovak and English.

Otázky sú pôvodné vzdelávacie scenáre podľa verejných vzdelávacích tém SAP. Nejde o oficiálne skúškové zadania, prevzaté skúškové otázky, ani o garanciu úspechu. SAP dnes podľa konkrétnej certifikácie používa praktické systémové alebo scenárové hodnotenie. Testy dopĺňajú praktické cvičenia, nenahrádzajú oficiálnu prípravu. Zmeny v SAP vykonávajte iba v schválenom výukovom prostredí. / Original study scenarios only; actual formats and policies are determined by SAP.

- [Oficiálny katalóg SAP Certifications](https://learning.sap.com/certifications) · [Practical exam FAQ](https://learning.sap.com/helpcenter/certification-support/certification-practical-exam)
- [ERPGreat](https://www.erpgreat.com/) - doplnkový nezávislý historický a vzdelávací kontext, nie oficiálny zdroj certifikácie ani pôvod otázok.

<details>
<summary>📝 Zobraziť 17 certifikačných prípravných testov (214 otázok)</summary>

| N | Modul | Počet | Cvičný test / Practice test | Riešenia / Answer key | Overený oficiálny rozsah SAP |
|---:|---|---:|---|---|---|
| 1 | SAP BW | 12 | [Test EN/SK](SAP_BW_Business_Warehouse/SAP_BW_Business_Warehouse_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_BW_Business_Warehouse/SAP_BW_Business_Warehouse_Certifikacny_Test_Riesenia.md) | [C_BW4H - BW/4HANA Data Engineer](https://learning.sap.com/certifications/sap-certified-associate-reporting-modelling-and-data-acquisition-with-sap-bw-4hana) |
| 2 | SAP CO | 12 | [Test EN/SK](SAP_CO_Controlling/SAP_CO_Controlling_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_CO_Controlling/SAP_CO_Controlling_Certifikacny_Test_Riesenia.md) | [C_TS4CO - Management Accounting](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-for-management-accounting-associates) |
| 3 | SAP CS | 12 | [Test EN/SK](SAP_CS_Customer_Service/SAP_CS_Customer_Service_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_CS_Customer_Service/SAP_CS_Customer_Service_Certifikacny_Test_Riesenia.md) | [C_TS470 - S/4HANA Service (príbuzná, nie klasické CS)](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-cloud-private-edition-service) |
| 4 | SAP EWM | 12 | [Test EN/SK](SAP_EWM_Extended_Warehouse_Management/SAP_EWM_Extended_Warehouse_Management_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_EWM_Extended_Warehouse_Management/SAP_EWM_Extended_Warehouse_Management_Certifikacny_Test_Riesenia.md) | [C_S4EWM - Extended Warehouse Management](https://learning.sap.com/certifications/sap-certified-associate-extended-warehouse-management-in-sap-s-4hana) |
| 5 | SAP FI | 12 | [Test EN/SK](SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting_Certifikacny_Test_Riesenia.md) | [C_TS4FI - Financial Accounting](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-for-financial-accounting) |
| 6 | SAP HCM / HR | 12 | [Test EN/SK](SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management_Certifikacny_Test_Riesenia.md) | [C_THR81 - SuccessFactors Employee Central (príbuzná, nie klasické HCM)](https://learning.sap.com/certifications/sap-certified-associate-sap-successfactors-employee-central-core) |
| 7 | SAP MM | 12 | [Test EN/SK](SAP_MM_Materials_Management/SAP_MM_Materials_Management_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_MM_Materials_Management/SAP_MM_Materials_Management_Certifikacny_Test_Riesenia.md) | [C_TS452 - Sourcing and Procurement](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-sourcing-and-procurement) |
| 8 | SAP MM-IM | 12 | [Test EN/SK](SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management_Certifikacny_Test_Riesenia.md) | [C_TS452 - širší rozsah MM; bez potvrdenej samostatnej IM certifikácie](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-sourcing-and-procurement) |
| 9 | SAP Payroll | 12 | [Test EN/SK](SAP_Payroll/SAP_Payroll_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_Payroll/SAP_Payroll_Certifikacny_Test_Riesenia.md) | [C_HCMP - HCM Payroll for SAP S/4HANA](https://learning.sap.com/certifications/sap-certified-associate-sap-hcm-payroll-for-sap-s-4hana) |
| 10 | SAP PM | 14 | [Test EN/SK](SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance_Certifikacny_Test_Riesenia.md) | [C_S43 - Asset Management](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-asset-management) |
| 11 | SAP PP | 14 | [Test EN/SK](SAP_PP_Production_Planning/SAP_PP_Production_Planning_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_PP_Production_Planning/SAP_PP_Production_Planning_Certifikacny_Test_Riesenia.md) | [C_TS422 - Production Planning and Manufacturing](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-production-planning-and-manufacturing) |
| 12 | SAP PS | 14 | [Test EN/SK](SAP_PS_Project_System/SAP_PS_Project_System_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_PS_Project_System/SAP_PS_Project_System_Certifikacny_Test_Riesenia.md) | [Project System Learning Journey; A_TS412_2610 je obnova Stay Certified](https://learning.sap.com/learning-journeys/implementing-sap-s-4hana-eppm-project-system-ps) |
| 13 | SAP QM | 14 | [Test EN/SK](SAP_QM_Quality_Management/SAP_QM_Quality_Management_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_QM_Quality_Management/SAP_QM_Quality_Management_Certifikacny_Test_Riesenia.md) | [Quality Management Learning Journey; samostatná aktuálna skúška nepotvrdená](https://learning.sap.com/learning-journeys/implementing-sap-s-4hana-quality-management) |
| 14 | SAP SD | 14 | [Test EN/SK](SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution_Certifikacny_Test_Riesenia.md) | [C_TS462 - Sales](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-sales) |
| 15 | SAP System / Basis | 12 | [Test EN/SK](SAP_System_Basis_Administration/SAP_System_Basis_Administration_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_System_Basis_Administration/SAP_System_Basis_Administration_Certifikacny_Test_Riesenia.md) | [E_S4CON - Conversion and System Upgrade (príbuzná, nie všeobecná Basis)](https://learning.sap.com/certifications/sap-certified-specialist-sap-s-4hana-conversion-and-sap-system-upgrade) |
| 16 | SAP TM | 12 | [Test EN/SK](SAP_TM_Transportation_Management/SAP_TM_Transportation_Management_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_TM_Transportation_Management/SAP_TM_Transportation_Management_Certifikacny_Test_Riesenia.md) | [C_S4TM - Transportation Management](https://learning.sap.com/certifications/sap-certified-associate-transportation-management-in-sap-s-4hana) |
| 17 | SAP WM | 12 | [Test EN/SK](SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management_Certifikacny_Test.md) | [Riešenia EN/SK](SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management_Certifikacny_Test_Riesenia.md) | [C_S4EWM - príbuzná moderná EWM, nie klasické LE-WM](https://learning.sap.com/certifications/sap-certified-associate-extended-warehouse-management-in-sap-s-4hana) |

</details>

Overenie odkazov na certifikácie a vzdelávacie cesty: 30.12.2026. Aktuálne kódy a formát skúšky si overte pred registráciou. Pri CS, HCM, MM-IM, Basis a WM ide o príbuznú, nie samostatnú totožnú certifikáciu; pri PS a QM uvádzame vzdelávaciu cestu, pretože aktuálnu samostatnú vstupnú skúšku sme nepotvrdili.

## 📘 Podrobné návody k SAP transakciám

- [SAP MM - TOP T-Code MM03, MM19, MMD3, MMBE, ME53N, ME23N a MB51](SAP_MM_Materials_Management/SAP_MM_TOP_Transakcne_Kody.md) - kmeňové údaje, zásoby a nákupné doklady, 27 dodaných záberov a praktické cvičenia s riešeniami.
- [SAP PM - TOP T-Code IL03, IE03, IW23, IW33 a IP03](SAP_PM_Plant_Maintenance/SAP_PM_TOP_Transakcne_Kody.md) - technické objekty, hlásenia, zákazky a plány údržby, 13 dodaných záberov a praktické cvičenia s riešeniami.
- [SAP PP - TOP T-Code CS03, CA03, MD04, MD13 a CO03](SAP_PP_Production_Planning/SAP_PP_TOP_Transakcne_Kody.md) - kusovníky, výrobné postupy, plánovanie a výrobné zákazky, 10 dodaných záberov a praktické cvičenia s riešeniami.

## 🧾 Ťaháky SAP transakcií (T-Codes)

Stiahnite si farebné dvojjazyčné prehľady k jednotlivým modulom. Každý má dve strany a obsahuje kód transakcie alebo označené ID aplikácie, anglický názov a slovenský význam. Dvojstranové PDF je vhodné na tlač a dva samostatné PNG obrázky na zobrazenie alebo prezentovanie. Ide o výber kľúčových transakcií, nie štatistické poradie používania.

<details>
<summary>🧾 Zobraziť 17 dvojstranových ťahákov SAP (537 položiek)</summary>

| Modul | Počet položiek | PDF | Obrázky PNG |
|---|---:|---|---|
| SAP BW | 32 | [PDF (2 strany)](SAP_BW_Business_Warehouse/SAP_BW_Business_Warehouse_Transakcne_Kody.pdf) | [PNG 1](SAP_BW_Business_Warehouse/SAP_BW_Business_Warehouse_Transakcne_Kody.png) · [PNG 2](SAP_BW_Business_Warehouse/SAP_BW_Business_Warehouse_Transakcne_Kody_Strana_2.png) |
| SAP CO | 32 | [PDF (2 strany)](SAP_CO_Controlling/SAP_CO_Controlling_Transakcne_Kody.pdf) | [PNG 1](SAP_CO_Controlling/SAP_CO_Controlling_Transakcne_Kody.png) · [PNG 2](SAP_CO_Controlling/SAP_CO_Controlling_Transakcne_Kody_Strana_2.png) |
| SAP CS | 32 | [PDF (2 strany)](SAP_CS_Customer_Service/SAP_CS_Customer_Service_Transakcne_Kody.pdf) | [PNG 1](SAP_CS_Customer_Service/SAP_CS_Customer_Service_Transakcne_Kody.png) · [PNG 2](SAP_CS_Customer_Service/SAP_CS_Customer_Service_Transakcne_Kody_Strana_2.png) |
| SAP EWM | 32 | [PDF (2 strany)](SAP_EWM_Extended_Warehouse_Management/SAP_EWM_Extended_Warehouse_Management_Transakcne_Kody.pdf) | [PNG 1](SAP_EWM_Extended_Warehouse_Management/SAP_EWM_Extended_Warehouse_Management_Transakcne_Kody.png) · [PNG 2](SAP_EWM_Extended_Warehouse_Management/SAP_EWM_Extended_Warehouse_Management_Transakcne_Kody_Strana_2.png) |
| SAP FI | 32 | [PDF (2 strany)](SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting_Transakcne_Kody.pdf) | [PNG 1](SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting_Transakcne_Kody.png) · [PNG 2](SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting_Transakcne_Kody_Strana_2.png) |
| SAP HCM / HR | 32 | [PDF (2 strany)](SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management_Transakcne_Kody.pdf) | [PNG 1](SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management_Transakcne_Kody.png) · [PNG 2](SAP_HCM_Human_Capital_Management/SAP_HCM_Human_Capital_Management_Transakcne_Kody_Strana_2.png) |
| SAP MM | 32 | [PDF (2 strany)](SAP_MM_Materials_Management/SAP_MM_Materials_Management_Transakcne_Kody.pdf) | [PNG 1](SAP_MM_Materials_Management/SAP_MM_Materials_Management_Transakcne_Kody.png) · [PNG 2](SAP_MM_Materials_Management/SAP_MM_Materials_Management_Transakcne_Kody_Strana_2.png) |
| SAP MM-IM | 32 | [PDF (2 strany)](SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management_Transakcne_Kody.pdf) | [PNG 1](SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management_Transakcne_Kody.png) · [PNG 2](SAP_MM_IM_Inventory_Management/SAP_MM_IM_Inventory_Management_Transakcne_Kody_Strana_2.png) |
| SAP Payroll | 32 | [PDF (2 strany)](SAP_Payroll/SAP_Payroll_Transakcne_Kody.pdf) | [PNG 1](SAP_Payroll/SAP_Payroll_Transakcne_Kody.png) · [PNG 2](SAP_Payroll/SAP_Payroll_Transakcne_Kody_Strana_2.png) |
| SAP PM | 32 | [PDF (2 strany)](SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance_Transakcne_Kody.pdf) | [PNG 1](SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance_Transakcne_Kody.png) · [PNG 2](SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance_Transakcne_Kody_Strana_2.png) |
| SAP PP | 32 | [PDF (2 strany)](SAP_PP_Production_Planning/SAP_PP_Production_Planning_Transakcne_Kody.pdf) | [PNG 1](SAP_PP_Production_Planning/SAP_PP_Production_Planning_Transakcne_Kody.png) · [PNG 2](SAP_PP_Production_Planning/SAP_PP_Production_Planning_Transakcne_Kody_Strana_2.png) |
| SAP PS | 32 | [PDF (2 strany)](SAP_PS_Project_System/SAP_PS_Project_System_Transakcne_Kody.pdf) | [PNG 1](SAP_PS_Project_System/SAP_PS_Project_System_Transakcne_Kody.png) · [PNG 2](SAP_PS_Project_System/SAP_PS_Project_System_Transakcne_Kody_Strana_2.png) |
| SAP QM | 32 | [PDF (2 strany)](SAP_QM_Quality_Management/SAP_QM_Quality_Management_Transakcne_Kody.pdf) | [PNG 1](SAP_QM_Quality_Management/SAP_QM_Quality_Management_Transakcne_Kody.png) · [PNG 2](SAP_QM_Quality_Management/SAP_QM_Quality_Management_Transakcne_Kody_Strana_2.png) |
| SAP SD | 30 | [PDF (2 strany)](SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution_Transakcne_Kody.pdf) | [PNG 1](SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution_Transakcne_Kody.png) · [PNG 2](SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution_Transakcne_Kody_Strana_2.png) |
| SAP System | 31 | [PDF (2 strany)](SAP_System_Basis_Administration/SAP_System_Basis_Administration_Transakcne_Kody.pdf) | [PNG 1](SAP_System_Basis_Administration/SAP_System_Basis_Administration_Transakcne_Kody.png) · [PNG 2](SAP_System_Basis_Administration/SAP_System_Basis_Administration_Transakcne_Kody_Strana_2.png) |
| SAP TM | 28 | [PDF (2 strany)](SAP_TM_Transportation_Management/SAP_TM_Transportation_Management_Transakcne_Kody.pdf) | [PNG 1](SAP_TM_Transportation_Management/SAP_TM_Transportation_Management_Transakcne_Kody.png) · [PNG 2](SAP_TM_Transportation_Management/SAP_TM_Transportation_Management_Transakcne_Kody_Strana_2.png) |
| SAP WM | 32 | [PDF (2 strany)](SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management_Transakcne_Kody.pdf) | [PNG 1](SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management_Transakcne_Kody.png) · [PNG 2](SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management_Transakcne_Kody_Strana_2.png) |

</details>

**Spolu 537 položiek v 17 dvojstranových prehľadoch (34 strany).** Dostupnosť transakcií a aplikácií závisí od nasadenia (ECC / S/4HANA), verzie a oprávnení. Pri SAP TM sú Fiori App ID a klasické dopravné transakcie výslovne odlíšené.

<details>

<summary>📚 Oficiálne zdroje SAP a rozsah ťahákov</summary>

### PP (32 položiek)
- https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/what-is-sap-s-4hana-manufacturing_e287259e-1495-4384-a1cb-d77c107646d0
- https://help.sap.com/docs/SAP_ERP_SPV/85d3fce10e264972a0155c8b46ecf93b/f3a9ce5314894208e10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/af9ef57f504840d2b81be8667206d485/757db6535fe6b74ce10000000a174cb4.html
- https://help.sap.com/docs/SUPPORT_CONTENT/prodord/3138698382.html


- https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/overview-of-the-three-production-types_e8f8195a-a09b-484f-a606-30019bbdfc07
- https://learning.sap.com/courses/configuring-sap-s-4hana-cloud-public-edition-manufacturing-production-planning/analyzing-manufacturing-organizational-structure-and-master-data_e3818cf3-6696-45cf-a502-f6f221ed4d2d
- https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/master-data-as-the-foundation_f99f1ecc-3b91-44a2-9533-4ebd882f029e
- https://learning.sap.com/courses/manage-production-orders-in-sap-s-4hana-manufacturing/analyzing-master-data-selection
- https://learning.sap.com/courses/exploring-production-planning-in-sap-s-4hana/understanding-mrp-in-sap-s-4hana
- https://learning.sap.com/courses/exploring-the-capacity-planning-in-sap-s-4hana/outlining-sap-s-4hana-capacity-planning
- https://help.sap.com/docs/support_content/sapo/3354621462.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/af9ef57f504840d2b81be8667206d485/757db6535fe6b74ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/18ee18df146f46e9a7738186eebceaa7/5e641f76c48f43aea26fa0a1f698d689.html
- https://help.sap.com/docs/SAP_S4HANA_CLOUD/2bba750d1e124e1ea2a039bb1cd9b6c5/31c16f543e0de830e10000000a44538d.html
- https://learning.sap.com/courses/project-logistics-control-in-sap-s-4hana/processing-material-procurement

### MM (32 položiek)
- https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement
- https://help.sap.com/docs/SAP_ERP/6cfdc7caaef746cd9c7543e32e7e87c0/9906b753128eb44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_ERP/6cfdc7caaef746cd9c7543e32e7e87c0/9306b753128eb44ce10000000a174cb4.html
- https://help.sap.com/docs/SUPPORT_CONTENT/spmm/3362168095.html


- https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/identifying-the-organizational-units-in-procurement
- https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/maintaining-business-partner-master-data
- https://learning.sap.com/courses/purchasing-in-sap-s-4hana/working-with-purchasing-info-records-1
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/8b7b5fe73ef54063a2bfcfbe83cebd38.html
- https://help.sap.com/docs/IRPA_S4HANA/18862e3cddb74ce7ac751f49e568c1e0/a99a1bcb969f4939957469ea7d251e78.html
- https://learning.sap.com/courses/configuring-additional-settings-in-financial-accounting-in-sap-s-4hana/understanding-purchasing-mm-integration
- https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/entering-an-invoice
- https://help.sap.com/docs/SUPPORT_CONTENT/ldm/3363506423.html
- https://help.sap.com/docs/SUPPORT_CONTENT/spmm/3362168709.html
- https://help.sap.com/docs/SAP_ERP/967e1c2a6a8c4183b7e07d28e7574445/787db65334e6b54ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/8a57feade137489098f59374c06f1e0e/1407b753128eb44ce10000000a174cb4.html

### SD (30 položiek)
- https://learning.sap.com/courses/exploring-sap-s-4hana-sales-essentials
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9905622a5c1f49ba84e9076fc83a9c2c/028f6754e90d8c4ce10000000a4450e5.html
- https://help.sap.com/docs/sap_s4hana_cloud/a376cd9ea00d476b96f18dea1247e6a5/e4783f2a97134dfbbad89d9d8b46e296.html


- https://learning.sap.com/courses/executing-basic-erp-processes-with-sap-s-4hana/using-organizational-units-and-master-data-in-sap-s-4hana-sales
- https://learning.sap.com/courses/functions-innovations-in-sap-s-4hana-sales/working-with-business-partners_a6b68cce-1d88-41a5-b2c4-513775c98be6
- https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/using-master-data-in-sales_a0aa80d2-c28a-4159-95fb-e7669b21f282
- https://learning.sap.com/courses/applying-business-processes-in-sap-s-4hana-sales-execution-and-order-management/explaining-pricing-determination-and-the-availability-check_8b3d6a1f-4c9e-4b2d-8f5a-7c3e0d9b2a6f
- https://learning.sap.com/courses/configuring-additional-settings-in-financial-accounting-in-sap-s-4hana/understanding-sales-and-distribution-integration
- https://learning.sap.com/courses/applying-business-processes-in-sap-s-4hana-sales-execution-and-order-management/processing-delivery-goods-issue-and-billing-in-sell-from-stock_1f5c7b3d-8a2e-4c9f-9b4d-3e6a1f8c2d0b
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9905622a5c1f49ba84e9076fc83a9c2c/028f6754e90d8c4ce10000000a4450e5.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c7894a248ca14f74aca67f97528e5ad7/70f7e785318a4adcb5d7307d08c0ba11.html
- https://help.sap.com/docs/SUPPORT_CONTENT/varconf/3363506118.html
- https://learning.sap.com/courses/profitability-analysis-in-sap-s-4hana/analyzing-the-integration-with-sales-order-management
- https://help.sap.com/docs/s4hana-cloud-best-practices/sales-order-processing-for-sales-kits-31q-jp/overview-table?locale=en-US&state=PRODUCTION&version=2608

### FI (32 položiek)
- https://learning.sap.com/courses/executing-basic-erp-processes-with-sap-s-4hana/outlining-financial-and-management-accounting
- https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361878372.html?locale=ja-JP
- https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880826.html
- https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880465.html
- https://help.sap.com/docs/SAP_ERP/b1f00e6e67d64c4d9218c3247f57de23/f236d7531a4d444de10000000a174cb4.html


- https://learning.sap.com/courses/customizing-core-settings-in-financial-accounting-in-sap-s4hana/managing-organizational-units-in-financial-accounting-fi
- https://learning.sap.com/courses/exploring-cross-functional-customizing-in-sap-s-4hana-cloud-private-edition/defining-business-partner-settings_ac8473d2-c4ef-4c41-850c-206e6fad8476
- https://learning.sap.com/courses/explaining-general-concepts-of-postings/explaining-the-basic-concepts-of-postings-and-documents_af02b1a9-7fdb-4f1a-88c9-f3121d7624f1
- https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880695.html
- https://learning.sap.com/courses/applying-business-processes-in-accounting-and-financial-close/understanding-the-general-ledger-in-the-context-of-integrated-business-processes_c9463129-6cb7-4a7b-b592-81841ed1cc97
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/651d8af3ea974ad1a4d74449122c620e/6860d7531a4d424de10000000a174cb4.html
- https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880329.html
- https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361880465.html
- https://help.sap.com/docs/SAP_ERP/b1f00e6e67d64c4d9218c3247f57de23/f236d7531a4d444de10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/26c2d5e366bc44c1a98f2a9212a0c49d/ba2746582d6e0a02e10000000a44147b.html
- https://help.sap.com/docs/SUPPORT_CONTENT/fiaccounting/3361878372.html?locale=ja-JP

### CO (32 položiek)
- https://learning.sap.com/courses/outlining-cost-management-and-profitability-analysis/outlining-management-accounting-in-sap-s-4hana_b8c91e0e-e286-4c8d-a0c5-c3febb1abc6d
- https://help.sap.com/docs/SAP_ERP/b1f00e6e67d64c4d9218c3247f57de23/f236d7531a4d444de10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/ebc64252eaa43507e10000000a441470.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/6d5c8dacefc54f6b879285c366aec1b1/a4e7cc53a8b77214e10000000a174cb4.html


- https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-s-4hana/describing-the-components-of-management-accounting
- https://learning.sap.com/courses/configuring-cost-center-accounting/describing-the-organizational-units-on-which-cost-center-accounting-is-based_c2f992a3-b04f-4bf0-ad28-55c5fa7fdc3b
- https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-4hana/managing-master-data-2
- https://learning.sap.com/courses/applying-business-processes-in-management-accounting-and-profitability-analysis/explaining-profit-centers-in-financial-accounting-and-controlling_e5672ece-309d-446f-98b8-58818a83bf64
- https://learning.sap.com/courses/cost-center-and-internal-order-accounting-in-sap-s-4hana/using-overhead-orders
- https://help.sap.com/docs/SUPPORT_CONTENT/ficontrolling/3361880494.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMI-SE/af9ef57f504840d2b81be8667206d485/97f1d353ca9f4408e10000000a174cb4.html
- https://learning.sap.com/courses/applying-business-processes-in-management-accounting-and-profitability-analysis/describing-cost-object-controlling-and-material-ledger-valuation_cbcb6547-6601-496f-9714-acb7e6ff58c7
- https://learning.sap.com/courses/cost-object-controlling-in-sap-s-4hana/performing-settlement
- https://learning.sap.com/courses/cost-object-controlling-in-sap-s-4hana/performing-variance-calculation
- https://learning.sap.com/courses/profit-center-accounting-in-sap-4hana/outlining-profitability-and-sales-accounting-options

### QM (32 položiek)
- https://learning.sap.com/courses/applying-sap-s-4hana-quality-management
- https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/inspection-lots
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/2bc3ee8d1c83404e8cf62418640004f2/16c1b65334e6b54ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_CLOUD/d1e58be39d884a0dbf75a7526a9acbf4/1346ba53422bb54ce10000000a174cb4.html


- https://learning.sap.com/courses/implementing-sap-s-4hana-quality-management/creating-an-inspection-plan_ceaec3e7-4eca-4815-acf6-f52a0f0e4fbe
- https://learning.sap.com/courses/performing-quality-management-at-goods-receipt-and-during-goods-movement/explaining-the-lifecycle-of-an-inspection-lot_e2e9f870-6ec9-4fd9-883c-9faeb3fdadd5
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/21aead0c98bd4755abdacd91c99e3393/c505bf5362ebb44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_ERP/250374f0514e4e0f9057066374265eba/f673bd534f22b44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/2bc3ee8d1c83404e8cf62418640004f2/3714c453f57eb44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/2bc3ee8d1c83404e8cf62418640004f2/f96e02507e6b46c9a2b83cec20d5cc29.html
- https://help.sap.com/doc/b91453e4616243108894ba4583e7afee/2205/en-US/SSAMConfiguration_2205.pdf#page=12
- https://help.sap.com/docs/SUPPORT_CONTENT/sewm/3900058862.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/d3a3eb7caa1842858bf0372e17ad3909/46c04bc226024ef5ab8fe9f3ad19ef0c.html
- https://learning.sap.com/service/media/topic/e164fa64-29e9-41da-81d1-f137d17746c4/SCLO40_2612_en-US_media/SCLO40_2612_en-US_images/SCLO40%20-%20QMScreen2.png
- https://learning.sap.com/courses/applying-sap-s-4hana-cloud-public-edition-warehouse-management/contextualizing-and-configuring-qm-in-the-warehouse_da916b8f-b743-4693-a9f3-bfa1a0db5e6e

### HCM (32 položiek)
- https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana
- https://help.sap.com/docs/SUPPORT_CONTENT/erphcm/3562421042.html
- https://help.sap.com/docs/ERP_HCM/d3bc4479e3344626be836c03a5c6962f/ef95e0535e56424de10000000a174cb4.html
- https://help.sap.com/docs/SAP_NETWEAVER_AS_ABAP_752/121e5b11c7a54942bd1cbbc8ec242a53.html


- https://learning.sap.com/courses/time-management-in-sap-hcm-for-s-4hana/outlining-structures-in-hcm
- https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/enhancing-the-organizational-structure_d3c085d2-d04d-448f-987b-1d6e76d6f9c4
- https://learning.sap.com/courses/master-data-configuration-in-sap-hcm-for-s-4hana/evaluating-infotype-attributes_ce112f23-09ec-4cac-8538-45f5c0baec3d
- https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/evaluating-time-data_ef9c0484-51c4-4619-a600-aef9e465fb88
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/cc38e153a217424de10000000a174cb4.html?profile=20015312
- https://help.sap.com/docs/ERP_HCM/a2ea466742c4424a9d4063faedf19d93/d0d050d3c2e24a1e8fcb342dae94c6e5.html?locale=en-US&state=PRODUCTION&version=6.06.latest
- https://learning.sap.com/courses/master-data-configuration-in-sap-hcm-for-s-4hana/entering-new-employee-data_bfedb0cb-3ad1-4e8c-a90f-ae48a06cd415
- https://learning.sap.com/service/media/topic/fb0c2025-f1bf-4447-a00a-47b8411808e8/S4HR05_2605_en-US_media/S4HR05_2605_en-US_images/U2_Srch_Dtl_B_Dp_Flxbl_Scr.png
- https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/displaying-hr-master-data-pa20_aac1a6d3-26ba-4561-8935-656ae8939ab9
- https://learning.sap.com/service/media/topic/a3701771-f037-4f82-a657-2d06d7e3bd23/S4HR05_2605_en-US_media/S4HR05_2605_en-US_images/U2_HR_Mst_Dt_Mntn_Scr.png
- https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/maintaining-hr-master-data-pa30_dc88ec4d-4ff2-4a49-b27d-74cc86c85dd1
- https://help.sap.com/docs/nullSUPPORT_CONTENT/erphcm/3354684137.html
- https://help.sap.com/docs/SUPPORT_CONTENT/erphcm/3562421042.html

### WM (32 položiek)
- https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/differentiating-the-sap-solutions-for-warehouse-management
- https://help.sap.com/docs/sap_s4hana_on-premise/b2dee5e83e2446149294f9860a7c08f0/e15bbb536b13b44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/b2dee5e83e2446149294f9860a7c08f0/e8ccc2537d3ab74ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_Inventory_Manager/3f02d437a7d94ec88ecb2f1f5b1d687d/efe30c7e0b6f4cc69c8ed2d19c16ea91.html


- https://learning.sap.com/courses/exploring-business-processes-for-supply-chain-execution-in-sap-s-4hana-cloud-private-edition/positioning-warehouse-management
- https://help.sap.com/docs/SAP_Inventory_Manager/3f02d437a7d94ec88ecb2f1f5b1d687d/efe30c7e0b6f4cc69c8ed2d19c16ea91.html
- https://learning.sap.com/service/media/topic/f4bf0965-3f93-4be0-9dc1-72960efd504c/SCLO10_2611_en-US_media/SCLO10_2611_en-US_images/U4L2_PostingChangeScree.png
- https://learning.sap.com/courses/applying-business-processes-in-logistics-management/executing-posting-changes-and-goods-issues_adb46fb3-f60d-4814-bf40-bde576460491
- https://learning.sap.com/service/media/topic/fc4d33b6-2c55-43b2-9ee0-4a3e978fc6ba/SCLO10_2611_en-US_media/SCLO10_2611_en-US_images/U2L3_Stock.png
- https://learning.sap.com/courses/applying-business-processes-in-logistics-management/receiving-goods-and-putting-away-stock_e5d7b13e-1d4c-4193-828f-1b8f291291aa
- https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/outlining-the-basics-of-sap-ewm
- https://learning.sap.com/courses/applying-sap-s-4hana-cloud-public-edition-warehouse-management/contextualizing-warehouse-management-in-s-4hana-cloud-public-edition_bd13ab0e-5798-44e8-b1bd-4cf3c892ed40
- https://help.sap.com/docs/SUPPORT_CONTENT/erpscm/3362168388.html

### PM (32 položiek)
- https://learning.sap.com/courses/exploring-business-processes-in-sap-s-4hana-asset-management/modelling-maintenance-processing_b8e0e043-315c-42e3-bc4f-7f0dfaa12325
- https://help.sap.com/docs/SAP_ERP/11825b10747e4ee4b91ecc1dba612536/240a205cebe6470496d25e5689c636d7.html
- https://help.sap.com/docs/SAP_ERP_SPV/39615c43587c4405aba2de8ebf33cd66/abcf771eb50f407ab72593eaad3aaec3.html


- https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager
- https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-asset-management/introducing-the-phase-model_d67a4149-addc-47a6-a93e-6f8c34d54323
- https://learning.sap.com/service/media/topic/c950dbac-fc65-43a0-928d-fe68c9d734bb/IUT22_2501_en-US_media/IUT22_2501_en-US_images/U7_Maintenance_Planning2.png
- https://learning.sap.com/courses/configuring-device-management-in-sap-s-4hana-utilities/exploring-inspection-and-certification
- https://learning.sap.com/service/media/topic/c950dbac-fc65-43a0-928d-fe68c9d734bb/IUT22_2501_en-US_media/IUT22_2501_en-US_images/U7_Maintenance_Planning5.png
- https://learning.sap.com/courses/applying-business-processes-in-enterprise-asset-management-with-intelligent-asset-management/exploring-proactive-maintenance_f7aa1497-fd7e-441f-aa6c-44427516896f
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e72f747389b340229f7fa343975bfa57/78c09d53839cca11e10000000a44176d.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9a02a02d849d4b38a7320d94a71d2a22/b1b69953d1ddb27ae10000000a423f68.html

### PS (32 položiek)
- https://learning.sap.com/courses/exploring-logistics-projects-in-sap-s-4hana/describing-project-management-with-sap-s-4hana-project-system-2
- https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/2606b753128eb44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/f305b753128eb44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/ae05b753128eb44ce10000000a174cb4.html


- https://learning.sap.com/courses/project-financials-control-in-sap-s-4hana/creating-project-structures-1
- https://learning.sap.com/courses/discovering-the-basics-of-sap-s-4hana-project-system/outlining-networks_a7fd473d-5b9d-46da-b549-b6f12721be45
- https://help.sap.com/docs/SAP_ERP/344eeec6ef34438dbce0a2cb90701130/328fd153370e4608e10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/4dd8cb7b1c484b4b93af84d00f60fdb8/f711d553088f4308e10000000a174cb4.html
- https://help.sap.com/docs/SUPPORT_CONTENT/prosys/3363506264.html
- https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/ae05b753128eb44ce10000000a174cb4.html
- https://learning.sap.com/courses/applying-business-processes-in-management-accounting-and-profitability-analysis/describing-project-profiles-wbs-elements-and-financial-planning_d52049e3-0011-4de7-8aba-0e1583fac9d4
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/4dd8cb7b1c484b4b93af84d00f60fdb8/1448cfa991784030b1a4a39f425cfd1c.html
- https://learning.sap.com/service/media/topic/f0a51856-3236-404a-98d4-53722dea5c8b/S49200_20_en-US_media/S49200_20_en-US_images/ProjectBuilder_Image.png
- https://learning.sap.com/courses/project-logistics-control-in-sap-s-4hana/creating-project-structures
- https://learning.sap.com/service/media/topic/feca9453-6997-4b67-b9bc-e660c2405325/S49200_20_en-US_media/S49200_20_en-US_images/Project_Planning_Board_Image.png
- https://help.sap.com/docs/SUPPORT_CONTENT/prosys/3363505772.html

### Payroll (32 položiek)
- https://learning.sap.com/courses/business-processes-in-hcm-payroll-for-s-4-hana/introducing-sap-payroll_ebc101a3-d3ae-4764-a197-51f5490ba033
- https://help.sap.com/docs/ERP_HCM/59aa85fa242147d288c26a09d15d61b5/fe4ddd538636424de10000000a174cb4.html
- https://help.sap.com/docs/PRODUCT_ID/e2456ce1796a44e7bf55811e67a03792/89a1b153010b3543e10000000a44538d.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ba566f6093324c6b8acbd431787ca8ef/65f5ad538f21cd46e10000000a44538d.html
- https://help.sap.com/docs/ERP_HCM/e2456ce1796a44e7bf55811e67a03792/189cb153010b3543e10000000a44538d.html?locale=sk-SK&state=PRODUCTION&version=6.18.latest
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ba566f6093324c6b8acbd431787ca8ef/411faf532a422009e10000000a441470.html
- https://help.sap.com/docs/HR_RENEWAL_SPV/30a774850db543818d09f51c57eeff06/8148ac531a073543e10000000a44538d.html


- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ba566f6093324c6b8acbd431787ca8ef/4525a853f93edb72e10000000a4450e5.html
- https://help.sap.com/docs/HR_RENEWAL/30a774850db543818d09f51c57eeff06/c999d652293c0026e10000000a4450e5.html?language=en-US&version=2.5.latest
- https://learning.sap.com/courses/payroll-configuration-in-sap-hcm-for-s-4hana/processing-payroll_cef503b4-d61f-4c5b-be5a-4776fa114583
- https://learning.sap.com/courses/master-data-configuration-in-sap-hcm-for-s-4hana/identifying-additional-organization-assignments_c5621202-b09b-45ef-9834-1638ef71b7db
- https://learning.sap.com/courses/business-processes-in-hcm-payroll-for-s-4-hana/running-payroll-with-retroactive-accounting_d680d932-166d-47a6-a56e-cb759220a1e1
- https://help.sap.com/docs/PRODUCT_ID/e2456ce1796a44e7bf55811e67a03792/89a1b153010b3543e10000000a44538d.html
- https://help.sap.com/docs/ERP_HCM/59aa85fa242147d288c26a09d15d61b5/fe4ddd538636424de10000000a174cb4.html
- https://help.sap.com/docs/PRODUCT_ID/4946a4f5c2d7427c96d89242e1ff2d9a/a304dd5321e8424de10000000a174cb4.html
- https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/simulating-payroll_c5dd4313-1e56-4bc8-88f1-1fdfa6a88b49
- https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/processing-payroll-with-correction-run
- https://learning.sap.com/service/media/topic/af171222-5078-43e9-8f9b-ada5c9a33562/S4HR05_2605_en-US_media/S4HR05_2605_en-US_images/U6_Prl_Drv_Sltn_Scr_Sl_Pry_Scr.png
- https://help.sap.com/docs/ERP_HCM_SPV/e2456ce1796a44e7bf55811e67a03792/0bfeaa53eac60749e10000000a44176d.html
- https://help.sap.com/docs/ERP_HCM/e2456ce1796a44e7bf55811e67a03792/8148ac531a073543e10000000a44538d.html

### System (31 položiek)
- https://learning.sap.com/service/media/topic/b4422dc6-0c76-46fe-81d1-9fb051cc1ff9/TADM12_24_en-US_media/TADM12_24_en-US_images/Job_Selection.png
- https://help.sap.com/docs/SUPPORT_CONTENT/basis/3354611343.html
- https://help.sap.com/docs/SUPPORT_CONTENT/basis/3354611259.html
- https://help.sap.com/docs/SUPPORT_CONTENT/basis/3354611716.html
- https://help.sap.com/docs/SUPPORT_CONTENT/basis/3354611686.html


- https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/monitoring-background-processing-1
- https://learning.sap.com/service/media/topic/b4422dc6-0c76-46fe-81d1-9fb051cc1ff9/TADM12_24_en-US_media/TADM12_24_en-US_images/JobMonitoring.png
- https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite
- https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite
- https://help.sap.com/docs/SUPPORT_CONTENT/basis/3354611716.html
- https://help.sap.com/docs/ABAP_PLATFORM_NEW/e067931e0b0a4b2089f4db327879cd55/5540dc7e46f949f581ba02a0d928391c.html
- https://help.sap.com/docs/SAP_NETWEAVER_700/12abd3db6c531014b524bf646cdec6ed/eda9bb3f8e236d3fe10000000a114084.html?locale=en-US&state=PRODUCTION&version=7.0.41
- https://help.sap.com/docs/SUPPORT_CONTENT/basis/3354611259.html?locale=en-US
- https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/client-concept-1
- https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite/sap-system-landscape-1
- https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite/describing-software-logistics-for-as-abap-based-sap-systems

### BW (32 položiek)
- https://learning.sap.com/courses/getting-started-building-an-on-premise-data-warehouse-using-sap-bw-4hana/describing-how-sap-bw-4hana-supports-data-warehousing_f641e3d4-4c02-40f8-a56e-8080a2371567
- https://help.sap.com/docs/SUPPORT_CONTENT/bwdabc/3767023185.html
- https://help.sap.com/docs/SAP_BW4HANA/ee8f1a1acc9f46f39b7c79eef625ada2/7b5bce89037f4897a69b02ecda028517.html
- https://help.sap.com/docs/SUPPORT_CONTENT/bwplaolap/3361383677.html


- https://learning.sap.com/courses/analytics-with-sap-solutions/describing-the-sap-data-modeling-solutions_a5ad8da4-d20b-40d2-af29-026003c67ab1
- https://learning.sap.com/courses/analytics-with-sap-solutions/creating-data-models-using-sap-bw-4hana_a6cd9009-747a-40e4-809b-e1155f229406
- https://learning.sap.com/courses/upgrading-your-sap-bw-skills-to-sap-bw-4hana/working-with-compositeproviders_ce27d3fa-a3bb-4c25-9f1f-743088d7627c
- https://help.sap.com/docs/SUPPORT_CONTENT/bwdabc/3767023185.html
- https://help.sap.com/docs/SAP_NETWEAVER_731_BW_ABAP/2e90b26cf7484203a523bf0f4b1bc137/479e9290dac60985e10000000a42189c.html?version=7.31.25
- https://help.sap.com/docs/SAP_BPC_VERSION_BW4HANA/dd104a87ab9249968e6279e61378ff66/a02a183d30805c59e10000000a114084.html?version=11.0.3
- https://learning.sap.com/courses/implementing-a-data-warehouse-using-sap-bw-4hana/working-with-sap-bw-4hana-tools_b736999f-bc57-4a3e-afd0-b13264c4cdb1
- https://help.sap.com/docs/SAP_NETWEAVER_750/04030263a0d041309a039fa3ea586720/a02a183d30805c59e10000000a114084.html?locale=en-US&state=PRODUCTION&version=7.5.29
- https://learning.sap.com/service/media/topic/f8332688-1bd7-4b4f-9aa3-d4e7bbe9b664/DBW462_22_en-US_media/DBW462_22_en-US_images/BWMT%20SourceSystems_LJ.png
- https://learning.sap.com/courses/upgrading-your-sap-bw-skills-to-sap-bw-4hana/working-with-the-new-tools-of-sap-bw-4hana_e67dcf1a-a673-47a4-85fd-c8a8d47668c4
- https://learning.sap.com/service/media/topic/bce2eb99-69b0-46cd-8212-a0595f2eb587/DBW462_22_en-US_media/DBW462_22_en-US_images/BW4Cockpit2b_LJ.png

### MM-IM (32 položiek)
- https://learning.sap.com/service/media/topic/f0bbc2af-61de-49ca-b1cf-96e531caba64/S4510_26_en-US_media/S4510_26_en-US_images/S4510_U1_L02_005.png
- https://help.sap.com/docs/SAP_S4HANA_CLOUD/32da8359c8ee4e8b8e8c5e15cacba5aa/3961bd534f22b44ce10000000a174cb4.html


- https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/moving-goods-with-the-post-goods-movement-app
- https://learning.sap.com/service/media/topic/ac037eff-e7a7-4b3d-bc21-a933f148ecab/S4510_26_en-US_media/S4510_26_en-US_images/S4510_U3_L01_005.png
- https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/performing-transfer-postings
- https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/defining-inventory-management-and-physical-inventory-1
- https://learning.sap.com/courses/exploring-end-to-end-business-processes-in-sap/managing-goods-movements_d7cf8543-eb45-490b-810a-237bbd17485f
- https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/setting-up-movement-types-1
- https://help.sap.com/docs/SAP_ERP/486a00b003484f8e982245cb8d61a3bd/5863bd534f22b44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/4407b753128eb44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/9905622a5c1f49ba84e9076fc83a9c2c/b8fbc492055a4801b92456ff68a6d971.html

### CS (32 položiek)
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f340785101c548c9beeda9284efd18a0/1286c1536ca9b54ce10000000a174cb4.html
- https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/09d5264e467d4491a82a32335a52e45f/9bb499bb5d794b35b23d438eb28d7079.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/7b24a64d9d0941bda1afa753263d9e39/c656eb1b955f40dbaed55c9d46a46d51.html


- https://help.sap.com/docs/SAP_ERP/cfff13ea14f3430488af41bbc02dbb69/80e7c353b677b44ce10000000a174cb4.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/09d5264e467d4491a82a32335a52e45f/9bb499bb5d794b35b23d438eb28d7079.html
- https://help.sap.com/docs/SAP_ERP/7732262d25a44fa3bfc1b67cb7f2640e/28d6b65334e6b54ce10000000a174cb4.html
- https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager
- https://learning.sap.com/courses/implementing-additional-topics-for-service-processes-in-sap-s4hana-cloud-public-edition-service/explaining-the-integration-between-sap-s-4hana-cloud-public-edition-service-and-sap-field-service-management_dc38c915-6c25-4a8d-9b86-a5cbe0e2a100
- https://learning.sap.com/service/media/topic/e27c2382-1d05-4488-bc4a-a3d462d02925/S4C25_2608_en-US_media/S4C25_2608_en-US_images/S4C25_U3_L3_SCR_02.png
- https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-service-management/using-sap-fiori-apps-to-procure-material-for-service-orders_a975b4bb-ede4-4929-b802-b4b983165921
- https://learning.sap.com/service/media/topic/e27c2382-1d05-4488-bc4a-a3d462d02925/S4C25_2608_en-US_media/S4C25_2608_en-US_images/S4C25_U3_L3_SCR_08.png
- https://learning.sap.com/courses/discovering-sap-s-4hana-service/executing-a-service-management-process-using-sap-s-4hana-or-sap-s-4hana-cloud-private-edition_c3db79cc-cfbf-482a-a3e4-fffe49358ed9
- https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-service-management/introducing-service-order-management-and-monitoring_c75846f1-6c1c-4ae4-b1a7-12f560575119
- https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-service-management/creating-service-orders-and-service-confirmations_d9a942ce-e887-4c86-9c5b-b955255b15ba

### EWM (32 položiek)
- https://learning.sap.com/courses/exploring-business-processes-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/introducing-sap-s4-hana-extended-warehouse-management
- https://help.sap.com/docs/SUPPORT_CONTENT/sewm/3354623031.html?locale=pl-PL
- https://help.sap.com/docs/SUPPORT_CONTENT/sewm/3354622407.html
- https://help.sap.com/docs/sap_s4hana_on-premise/9832125c23154a179bfa1784cdc9577a/4fc7441636fe1b10e10000000a42189d.html
- https://help.sap.com/docs/s4hana-best-practices/create-warehouse-storage-bins-and-fixed-bin-assignments-3kr-0043ae83a80d31de8d7617ed8e26b8ea/overview-table?version=2502
- https://help.sap.com/docs/SAP_EXTENDED_WAREHOUSE_MANAGEMENT/3d97bec9bf1649099384bb8167df3cf2/224860538ca27e0de10000000a4450e5.html


- https://learning.sap.com/courses/processes-in-sap-s-4hana-ewm/differentiating-the-sap-solutions-for-warehouse-management
- https://help.sap.com/docs/SAP_EXTENDED_WAREHOUSE_MANAGEMENT/3d97bec9bf1649099384bb8167df3cf2/51cdcb53ad377114e10000000a174cb4.html
- https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager
- https://help.sap.com/docs/s4hana-cloud-best-practices/sap-ewm-integration-delivery-based-production-integration-2vm-au/display-ewm-outbound-delivery-order-in-sap-ewm
- https://learning.sap.com/service/media/topic/a3ad0c93-73f9-4386-a2db-8feb00fde68c/S48100_2509_en-US_media/S48100_2509_en-US_images/S48100_U1L1_BC_Navigation.png
- https://learning.sap.com/courses/exploring-business-processes-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/using-the-warehouse-management-monitor
- https://learning.sap.com/service/media/topic/b40201cd-d388-4623-b057-2a7d77582cad/S48450_2510_en-US_media/S48450_2510_en-US_images/S48450_2510_U4_L5_SCR_04.png
- https://learning.sap.com/courses/configuring-labor-management-in-sap-ewm-for-sap-s-4hana-cloud-private-edition/performing-ai-assisted-predictive-labor-demand-planning
- https://learning.sap.com/service/media/topic/b40201cd-d388-4623-b057-2a7d77582cad/S48450_2510_en-US_media/S48450_2510_en-US_images/S48450_2510_U4_L5_SCR_08.png
- https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/outlining-the-basics-of-sap-ewm
- https://learning.sap.com/courses/applying-sap-s-4hana-cloud-public-edition-warehouse-management/contextualizing-warehouse-management-in-s-4hana-cloud-public-edition_bd13ab0e-5798-44e8-b1bd-4cf3c892ed40
- https://help.sap.com/docs/SUPPORT_CONTENT/sewm/3354623031.html

### TM (28 položiek)
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/3dbac2009df0459da845e03e6802817f.html?locale=en-US
- https://help.sap.com/doc/ce01d82756b947a1a043a5d5a3204226/2408.07/en-US/WN_CE2408.2_EN.pdf#page=58
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e322becd165844e5868e590bc8efafaf/b69ff3818e7b4347891b89c4f81bc0fc.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/3b953243e1cb47b09cdf1676df007dd5.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/9705053a6d9048ca853f277fa213f37c.html
- https://help.sap.com/docs/SUPPORT_CONTENT/erpscm/3362167920.html
- https://help.sap.com/doc/1bbbbe4fcda442f783430c879e7e4f18/2510.000/en-US/SAP_S4HANA_MFG_LOGISTICS_PRODUCT_ASSISTANCE.pdf#page=74
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/53d66e42cf6f4da9a1e040c6e65eef85.html?locale=en-US&state=PRODUCTION&version=2025.002
- https://help.sap.com/docs/SAP_S4HANA_CLOUD/a376cd9ea00d476b96f18dea1247e6a5/865b5644c58a4dc295238f65db4effd9.html
- https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e322becd165844e5868e590bc8efafaf/0d57d9e96c404cb69d517cf0bcd9498d.html


- https://help.sap.com/docs/SAP_TRANSPORTATION_MANAGEMENT/54cf405c9d9e4c96bf091967ea29d6a7/04474a8485384e3fbfcb346d943b3217.html
- https://help.sap.com/doc/PRODUCTION/pdfa4322f56824ae221e10000000a4450e5/1511%20001/en-US/SIMPL_OP1511_FPS01.pdf#page=193
- https://help.sap.com/docs/r/61e246f4b34c4e1790d8b7651c0b40a8/latest/en-US/6486beeb38114fdc94261ef2829d5b03.html
- https://help.sap.com/docs/PRODUCT_ID/e3dc5400c1cc41d1bc0ae0e7fd9aa5a2/270c59919ff345d6935c770488f1c755.html
- https://help.sap.com/docs/sap_s4hana_cloud/61e246f4b34c4e1790d8b7651c0b40a8/5b2dd77075064051999b153603ad1f41.html
- https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/defining-transportation-documents_d7d89319-e8ad-44b3-9eb3-b77eb576bf4e
- https://learning.sap.com/courses/applying-planning-and-execution-in-sap-s-4hana-cloud-private-edition-transportation-management/analyzing-end-to-end-transportation-process_c89eaaf8-142a-4b94-be86-102623d96b48
- https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/settling-freight-charges_b7224029-6904-4611-a191-6e3d125abda0
- https://help.sap.com/docs/s4hana-cloud-best-practices/external-transportation-planning-6w1-jp/review-freight-unit-details?locale=en-US&state=PRODUCTION&version=2608
- https://help.sap.com/docs/s4hana-cloud-best-practices/manual-transportation-planning-6w2-au/perform-manual-transportation-planning-for-road-freight-order?locale=en-US&state=PRODUCTION&version=2608
- https://help.sap.com/docs/s4hana-cloud-best-practices/manual-transportation-planning-6w2-at/receive-freight-order-confirmation-delivery-stage-for-advanced-intercompany-business-processes?version=2608
- https://help.sap.com/docs/SUPPORT_CONTENT/erpscm/3362168030.html
- https://help.sap.com/docs/SAP_S4HANA_CLOUD/ee9ee0ca4c3942068ea584d2f929b5b1/83c4cd539f6443c3816971527fcb565f.html
- https://help.sap.com/docs/SAP_S4HANA_CLOUD/61e246f4b34c4e1790d8b7651c0b40a8/6486beeb38114fdc94261ef2829d5b03.html?q=cost

</details>

## 🔗 Prepojenie modulov v podniku

```mermaid
flowchart TB
    subgraph LOG["🏭 Obchod, výroba a logistika"]
        direction TB
        SD["🛒 SAP SD<br/>Predaj"]
        PP["🏭 SAP PP<br/>Výroba"]
        MM["📦 SAP MM<br/>Nákup"]
        IM["📋 SAP MM-IM<br/>Zásoby"]
        QM["✅ SAP QM<br/>Kvalita"]
        WM["🏬 SAP WM<br/>Klasický sklad"]
        EWM["📦 SAP EWM<br/>Rozšírený sklad"]
        TM["🚚 SAP TM<br/>Doprava"]
        SD --> PP --> MM --> IM
        PP --> QM
        QM -->|Uvoľnenie zásoby| IM
        IM --> WM
        IM --> EWM
        SD --> TM
    end

    subgraph SERVICE["🔧 Servis, majetok a projekty"]
        direction TB
        PM["🔧 SAP PM<br/>Údržba majetku"]
        CS["🛠️ SAP CS / Service<br/>Servis zákazníkov"]
        PS["🗂️ SAP PS<br/>Projekty"]
        CS ---|Technická realizácia| PM
    end

    subgraph PEOPLE["👥 Ľudské zdroje a mzdy"]
        direction TB
        HCM["👥 SAP HCM / HR<br/>Personálne procesy"]
        PAY["🧾 SAP Payroll<br/>Mzdy"]
        HCM --> PAY
    end

    subgraph FIN["💰 Financie a náklady"]
        direction LR
        FI["💰 SAP FI<br/>Účtovníctvo"]
        CO["📊 SAP CO<br/>Controlling"]
        FI --- CO
    end

    BW["📈 SAP BW<br/>Dátový sklad a analytika"]
    BASIS["⚙️ SAP System / Basis<br/>Technická prevádzka"]

    LOG -->|Doklady a náklady| FIN
    SERVICE -->|Servisné a projektové náklady| FIN
    SERVICE -.->|Materiály a služby| MM
    PAY -->|Mzdové účtovanie| FIN
    LOG -.->|Logistické dáta| BW
    FIN -.->|Finančné dáta| BW
    SERVICE -.->|Servisné dáta| BW
    PEOPLE -.->|Oprávnené HR dáta| BW
    BASIS -.-> LOG
    BASIS -.-> SERVICE
    BASIS -.-> PEOPLE
    BASIS -.-> FIN
    BASIS -.-> BW

    classDef module fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef finance fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef analytics fill:#fff3dc,stroke:#b7791f,color:#172033,stroke-width:2px;
    classDef admin fill:#f1e8ff,stroke:#805ad5,color:#172033,stroke-width:2px;
    class SD,PP,MM,IM,QM,WM,EWM,TM,PM,CS,PS,HCM,PAY module;
    class FI,CO finance;
    class BW analytics;
    class BASIS admin;
```

Diagram ukazuje typické väzby, nie povinné poradie všetkých činností. Predaj môže vyvolať výrobný alebo nákupný dopyt. MM-IM eviduje zásoby a pohyby; WM a EWM predstavujú rozdielne možnosti skladového riadenia podľa nasadenia (nie dva povinné po sebe idúce kroky). TM podporuje plánovanie a realizáciu dopravy. CS prepája servis zákazníka s technickou realizáciou, PM rieši údržbu majetku a PS projekty.

FI a CO využívajú finančné údaje a náklady z podnikových procesov. HCM a Payroll podporujú personálnu administratívu a mzdy. BW poskytuje analytiku aj z ďalších oblastí; prenos HR dát vyžaduje primerané oprávnenia a účel spracovania. SAP System/Basis tvorí technické zázemie, nie ďalší procesný krok. Presné prepojenia, účtovné zápisy a dostupnosť funkcií závisia od konkrétnej konfigurácie, produktu a verzie systému.


### 🏭 Základné prepojenie modulov SAP

Jednoduchý príklad výrobného podniku: od nákupu materiálu cez skladovanie, výrobu a kontrolu kvality až po predaj.

```mermaid
flowchart LR
    subgraph INPUT["📦 Materiál a prevádzka"]
        direction TB
        MM["📦 SAP MM<br/>Materiálové hospodárstvo"]
        WM["🏬 SAP WM<br/>Skladové hospodárstvo"]
        PM["🔧 SAP PM<br/>Údržba zariadení"]
        MM -->|Príjem materiálu| WM
        MM -->|Náhradné diely| PM
    end

    subgraph PROCESS["🏭 Výroba a predaj"]
        direction TB
        PP["🏭 SAP PP<br/>Plánovanie výroby"]
        QM["✅ SAP QM<br/>Riadenie kvality"]
        SD["🛒 SAP SD<br/>Predaj a distribúcia"]
        PP -->|Kontrola výrobkov| QM
        QM -->|Uvoľnené výrobky| SD
    end

    INPUT -->|"WM → PP: materiál<br/>PM → PP: dostupnosť zariadení"| PROCESS

    classDef materials fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:3px,font-weight:bold;
    classDef warehouse fill:#f1e8ff,stroke:#805ad5,color:#172033,stroke-width:2px;
    classDef production fill:#fff3dc,stroke:#b7791f,color:#172033,stroke-width:2px;
    classDef quality fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef maintenance fill:#ffebe9,stroke:#cf222e,color:#172033,stroke-width:2px;
    classDef sales fill:#ffe4f2,stroke:#bf3989,color:#172033,stroke-width:2px;
    class MM materials;
    class WM warehouse;
    class PP production;
    class QM quality;
    class PM maintenance;
    class SD sales;
```

SAP MM zabezpečuje materiálový vstup, SAP WM skladové pohyby, SAP PP výrobu, SAP PM dostupnosť zariadení, SAP QM kvalitu a SAP SD predaj a distribúciu.

Diagram je zámerne zjednodušený a začína materiálovým hospodárstvom. V praxi môže dopyt z predaja (SD) alebo plánovanie výroby (PP) vyvolať nákupnú požiadavku v MM.

## 🚀 Rýchly štart

📘 [Praktické cvičenia SAP PP](SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md) - orientácia v ECC a S/4HANA Trial, plánovanie výroby a kontrola výsledkov.

1. Otvorte [SAP PP](SAP_PP_Production_Planning/SAP_PP_Production_Planning.md) a prejdite výrobné scenáre.
2. Vyberte si cvičenie a oboznámte sa s modelovými vstupmi.
3. Najprv pracujte so zobrazením dát a výpočtami mimo systému.
4. Ak máte oprávnené výukové SAP prostredie s modulom PP, overte transakcie alebo Fiori aplikácie pre svoju verziu a rolu.
5. Porovnajte výsledky s kontrolným riešením.

> [!IMPORTANT]
> Repozitár neobsahuje SAP softvér, licencie, heslá ani prístupové údaje. Neposkytuje prístup do ERP. Všetky cvičenia používajú testovacie dáta a zmeny vykonávajte iba v schválenom výukovom prostredí.

## 🖥️ SAP GUI, Fiori a lokálne laboratórium

Klasické transakcie SAP GUI a moderné aplikácie SAP Fiori nenahrádzajú jedna druhú automaticky. Ich dostupnosť závisí od nasadenia (SAP ERP, SAP S/4HANA On-Premise, Private Edition alebo Public Edition), konkrétnej verzie a používateľskej roly.

Samostatný [SAP Lab](https://github.com/miroslav-reiter/sap-lab) sa venuje inštalácii SAP NetWeaver AS ABAP Developer Edition (MiniSAP). Ide o vývojové laboratórium, nie o plnohodnotné ERP prostredie s výrobnými modulmi.

## ⌨️ Najdôležitejšie klávesové skratky SAP GUI

Tieto skratky sú určené pre **SAP GUI for Windows** pri práci so SAP ECC aj SAP S/4HANA, pokiaľ je klasické rozhranie dostupné. Funkcia niektorých klávesov závisí od aktívnej obrazovky, transakcie, rozloženia klávesnice a nastavenia GUI. Nejde o univerzálne skratky webových aplikácií SAP Fiori.

| Klávesová skratka | Funkcia | Praktické použitie |
|---|---|---|
| `Enter` | Potvrdenie vstupu | Potvrďte zadaný transakčný kód alebo vstupné údaje. |
| `F1` | Pomoc k poľu | Zistite význam aktuálne označeného poľa. |
| `F4` | Pomoc pri zadávaní | Zobrazte ponuku alebo vyhľadávanie prípustných hodnôt, ak je k dispozícii. |
| `F3` | Späť | Vráťte sa o krok späť v transakcii. |
| `Shift + F3` | Ukončiť transakciu | Ukončite aktuálnu činnosť; skontrolujte neuložené zmeny. |
| `Esc` alebo `F12` | Zrušiť | Zrušte aktuálnu akciu alebo dialóg, pokiaľ je funkcia dostupná. |
| `Ctrl + S` alebo `F11` | Uložiť | Uložte upravené dáta; iba v oprávnenom prostredí a po kontrole údajov. |
| `F8` | Spustiť (Execute) | Spustite vybraný report alebo program, ak je kláves na danej obrazovke priradený tejto funkcii. |
| `Ctrl + F` | Nájsť | Vyhľadajte výraz alebo položku v podporovanom zobrazení. |
| `Ctrl + G` | Nájsť ďalšie | Prejdite na ďalší výskyt hľadaného výrazu. |
| `Ctrl + P` | Tlačiť | Otvorte tlačový postup, ak ho obrazovka podporuje. |
| `Ctrl + /` | Príkazové pole | Presuňte kurzor priamo do poľa na zadanie transakčného kódu; kombinácia závisí od klávesnice. |
| `F10` | Panel menu | Presuňte kurzor do hlavného menu. |
| `Ctrl + Page Up` / `Ctrl + Page Down` | Prvá / posledná strana | Prejdite na začiatok alebo koniec podporovaného stránkovaného výstupu. |

### Príkazy v príkazovom poli SAP GUI

Príkazy nie sú klávesové skratky. Napíšte ich do príkazového poľa a potvrďte klávesom Enter.

| Príkaz | Funkcia |
|---|---|
| `MD04` | Spustenie transakcie zo SAP Easy Access. |
| `/nMD04` | Ukončenie aktuálnej transakcie a otvorenie MD04 v rovnakom okne. Najprv skontrolujte neuložený rozpracovaný obsah. |
| `/oMD04` | Otvorenie MD04 v ďalšej SAP GUI relácii, ak to povoľuje systém a používateľské oprávnenia. |
| `/o` | Zobrazenie existujúcich SAP GUI relácií. |

**Oficiálne zdroje SAP:** [Štandardné funkčné klávesy SAP GUI](https://help.sap.com/saphelp_snc70/helpdata/en/46/23589d34f95a67e10000000a1553f7/content.htm), [Pomoc k poliam a pri zadávaní](https://help.sap.com/saphelp_gbt10/helpdata/EN/4a/44a89876f0044ee10000000a421937/content.htm), [Navigácia a príkazové pole SAP GUI](https://help.sap.com/saphelp_em92/helpdata/en/48/159c9888474c23e10000000a42189b/content.htm), [Otváranie transakcií a relácií](https://help.sap.com/docs/r/b1c834a22d05483b8a75710743b5ff26/7.40.20/en-US/f735dd776e724195b5562592a5e88b45.html), [Správa relácií](https://help.sap.com/docs/SUPPORT_CONTENT/abap/3353524280.html), [Príklad spustenia reportu klávesom F8](https://help.sap.com/doc/fd9cb7cb9d4143dfa918e0f5ed002800/3.0/en-US/DEPBusinessEssentialFunctionsServiceConfigurationGuide30.pdf#page=81). Pri webových aplikáciách Fiori sa riaďte ich samostatnými pokynmi a dostupnými skratkami.

## 💻 Kde získať a ako začať používať SAP

| Prostredie | Účel | Oficiálny prístup a obmedzenia |
|---|---|---|
| 🏢 SAP ERP / ECC | Klasické podnikové moduly a GUI transakcie | Licencované inštalačné médiá a dokumentácia cez SAP Software Download Center; účet S-user s potrebnými oprávneniami. Nie je to verejný bezplatný inštalátor. |
| 🏭 SAP S/4HANA | Moderné ERP a výrobné procesy vrátane SAP PP | Licencovaný produkt alebo oficiálne časovo obmedzené skúšobné prostredie. Nasadenie závisí od edície. |
| ☁️ SAP Cloud Appliance Library (CAL) | Predpripravené demo, sandbox a testovacie systémy | Cloudový účet poskytovateľa, oprávnené licencie alebo podmienky trialu; infraštruktúra môže byť spoplatnená. |
| 🎓 SAP Learning / Learning Hub | Kurzy, praktické cvičenia a riadené výukové systémy | Mnohé študijné materiály sú verejné. Vybrané živé practice systems vyžadujú platné predplatné alebo oprávnenie. |
| 🧑‍💻 SAP BTP ABAP Environment | Moderný vývoj ABAP Cloud | Postup cez SAP Developer Center a BTP trial podľa dostupnosti regiónu a služieb. Nie je to plnohodnotný systém SAP PP. |
| 🖥️ SAP NetWeaver AS ABAP Developer Edition | Historické lokálne MiniSAP na základné ABAP a administráciu | [SAP Lab](https://github.com/miroslav-reiter/sap-lab); staré inštalačné archívy a licencie nie sú automaticky dostupné. Pred začatím treba preveriť aktuálnu platnosť licencie a oficiálnu ponuku. |

### Inštalácia a prístup k SAP ECC

1. Overte v organizácii licenciu, presnú verziu (napr. ERP 6.0 a príslušný EHP), podporované platformy a oprávnenia S-user.
2. V [SAP Software Download Center](https://support.sap.com/en/my-support/software-downloads.html) zvoľte oprávnený produkt a inštalačné médiá.
3. Na [SAP Help Portal](https://help.sap.com/) vyhľadajte inštalačný návod pre konkrétnu verziu, operačný systém a databázu. Pri licencovanom on-premise nasadení patrí plánovanie a inštalácia do kompetencie SAP Basis administrátora.
4. Po autorizovanej inštalácii použite SAP GUI a parametre pripojenia od správcu. Pracujte v pridelenej klientovej a testovacej inštancii, nie v produkcii.

### Prístup k SAP S/4HANA a cvičenia PP

1. Zvoľte edíciu: On-Premise, Cloud Private Edition alebo Cloud Public Edition; dostupný rozsah PP, spôsob konfigurácie a používateľské rozhranie závisia od edície.
2. Na vyskúšanie prejdite na [oficiálnu ponuku SAP Trials](https://www.sap.com/products/free-trials.html). Pre oprávnených zákazníkov a partnerov je k dispozícii aj [SAP S/4HANA Advanced Trial](https://www.sap.com/products/s4hana-erp/on-prem-trial.html).
3. Ak máte potrebný účet a oprávnenia, [SAP CAL](https://cal.sap.com/) umožňuje nasadiť vhodný predpripravený systém. Pred nasadením si overte cenu infraštruktúry, trvanie trialu, licenčné podmienky a dostupnosť PP.
4. Na riadené PP cvičenia využite [SAP Learning Hub Practice Systems](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems) alebo oprávnené školské či firemné prostredie.
5. Ak nemáte prístup k systému, začnite modelovými úlohami v [SAP_PP_Production_Planning.md](SAP_PP_Production_Planning/SAP_PP_Production_Planning.md). Ich výpočtovú časť možno precvičiť aj bez ERP.

### ABAP - inštalácia a prvý vývojový projekt

1. Otvorte [SAP Developer Trials and Downloads](https://www.sap.com/developer/trials-downloads.html) a skontrolujte dostupnú edíciu; nevyužívajte neoverené zrkadlá starých obrazov.
2. Nainštalujte Eclipse a aktuálne [ABAP Development Tools](https://tools.hana.ondemand.com/#abap).
3. Vytvorte oprávnený BTP trial účet podľa [SAP návodu na ABAP Environment](https://developers.sap.com/tutorials/abap-environment-trial-onboarding) a vytvorte ABAP Cloud Project.
4. Prejdite [prvú ABAP konzolovú aplikáciu](https://developers.sap.com/tutorials/abap-environment-console-application). Pred prácou s firemnými dátami si overte oprávnenia a používajte výhradne schválené testovacie prostredie.
5. Historické lokálne MiniSAP prostredie je zdokumentované v [SAP Lab](https://github.com/miroslav-reiter/sap-lab); ak aktuálne platná licencia alebo archív už nie sú dostupné, zvoľte podporované cloudové vývojové prostredie. Nepoužívajte licenčné obchádzky.

### Oficiálne Portály a Možnosti Praktického Prístupu

#### ⭐ Dva základné oficiálne portály SAP pre praktické cvičenia

| Portál | Na čo slúži |
|---|---|
| ☁️ [SAP S/4HANA Cloud Public Edition - skúšobná verzia (SK)](https://www.sap.com/sk/products/erp/s4hana/trial.html) | Spustenie bezplatnej 30-dňovej skúšobnej verzie cloudového ERP priamo v prehliadači, s pripravenými ukážkovými dátami a vybranými scenármi (napr. nákup, výroba, predaj a financie). |
| 💻 [SAP Developer Trials and Downloads](https://www.sap.com/products/try-sap/trials-downloads.html) | Oficiálny katalóg skúšobných verzií a softvéru na stiahnutie. Nájdete tu napríklad položku **SAP GUI Family** (SAP GUI for Windows a SAP GUI for Java), SAP BTP, SAP HANA a vývojové nástroje. Dostupnosť konkrétnej aplikácie, edície a verzie závisí od aktuálnej ponuky a licencie. |

**🔑 Účet SAP:** Pred začatím registrácie skúšobnej verzie alebo sťahovania softvéru s požadovaným prihlásením si vytvorte vlastný SAP účet (SAP Universal ID) alebo sa prihláste existujúcim účtom. Niektoré licencované balíky môžu navyše vyžadovať oprávnenia S-user. Nainštalovaný SAP GUI je klient, nie samotný ERP systém; na prihlásenie je potrebný dostupný SAP server a pridelené oprávnenia.

SAP ERP, SAP S/4HANA, SAP BTP a SAP HANA Cloud sú rôzne produkty a prostredia. Na výučbu podnikových modulov potrebujete prístup k vhodnej funkčnej a nakonfigurovanej inštancii ERP; samotná databáza, vývojové prostredie ani inštalácia klienta nenahrádzajú celý ERP systém.

| Oficiálna služba | Čo získate | Podmienky a hranice |
|---|---|---|
| 🎓 [SAP Learning](https://learning.sap.com/) | Vzdelávacie kurzy a Learning Journeys | Mnohé výukové materiály sú bezplatné. Štúdium dokumentácie samo osebe neznamená prístup k živému ERP. |
| 🧪 [SAP Learning Hub - Hands-on Practice](https://learning.sap.com/practice-systems?page=1) | Predpripravené SAP systémy s testovacími dátami, cvičeniami a scenármi pre vybrané kurzy | Na bežný Learning Hub sa vyžaduje príslušné predplatné. Prihláste sa do svojho kurzu, zvoľte systém a použite pridelené identifikátory a dáta. Podrobnosti: [Practice Systems Support](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems). |
| 👩‍🎓 [SAP Learning Hub, Student Edition](https://learning.sap.com/free-student-edition) | Štúdium, vybrané výukové systémy a ďalšie vzdelávacie možnosti pre študentov a vysokoškolských pedagógov | Bezplatná edícia pre overených oprávnených záujemcov. Živé practice systems v tejto edícii zahŕňajú cloudové systémy, nie automaticky klasické ECC. Overte si [podmienky a FAQ](https://learning.sap.com/helpcenter/learninghub-student-edition). |
| 🏭 [SAP S/4HANA Cloud Public Edition - Basic Trial](https://www.sap.com/products/erp/s4hana/trial.html) | Bezplatná ukážka vybraných procesov moderného ERP s pripravenými testovacími dátami v zdieľanom prostredí | SAP aktuálne uvádza 30-dňové skúšobné obdobie s možnosťou opakovaného predĺženia; podľa FAQ sa staré dáta do novej skúšobnej inštancie neprenášajú. K dispozícii sú vybrané scenáre predaja, nákupu, výroby, projektového riadenia, financií a kontroly kvality; nie sú dostupné plné administrátorské práva, customizing, správa kmeňových dát ani integrácia s BTP. Nie všetky moduly alebo transakcie z tohto repozitára sú dostupné. |
| 🏢 [SAP S/4HANA Cloud Private Edition - Advanced Trial](https://www.sap.com/products/erp/cloud-erp-private/trial.html) a [SAP CAL](https://cal.sap.com/) | Predkonfigurovaná S/4HANA appliance, vhodná na rozsiahlejšie poznávanie ERP a testovanie podľa scenárov | SAP opisuje 30-dňové skúšobné obdobie, podmienky sa riadia aktuálnou ponukou. Potrebujete vlastné oprávnené konto a cloudovú infraštruktúru; za hosting, úložisko a sieť môžu vzniknúť náklady už počas skúšky. Overte si verziu, oprávnenia a spôsob ukončenia inštancie. [Oficiálny postup a náklady](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-private-edition/deploying-a-sandbox-system_a25d045d-9424-4c6a-a4e6-6a843272bfa6). |
| ☁️ [SAP Business Technology Platform - Trial](https://developers.sap.com/tutorials/cp-trial-quick-onboarding/) | Vývojové a integračné služby, Cloud Foundry, ABAP a Kyma podľa aktuálnej ponuky | Trial je časovo a kapacitne obmedzený; SAP uvádza celkovú dobu do 90 dní. Free Tier v zmluvnom účte je iný režim než trial. Overte [pravidlá Trial Accounts and Free Tier](https://help.sap.com/docs/btp/sap-business-technology-platform/trial-accounts-and-free-tier). |
| 🧑‍💻 [SAP BTP ABAP Environment - Trial](https://developers.sap.com/tutorials/abap-environment-trial-onboarding) | Moderný vývoj ABAP Cloud s ADT v Eclipse | Vhodné na ABAP, CDS a RAP; nejde o hotový ECC ani S/4HANA s aktivovanými podnikovými modulmi. Dostupnosť závisí od regiónu, kvót, účtu a služieb. |
| 🗄️ [SAP HANA Cloud](https://developers.sap.com/tutorials/hana-cloud-mission-trial-1?embed=full) | Cloudová databáza vhodná na SQL, dátové modely a analytické úlohy | Trial/free tier majú obmedzenia kapacity a funkcií. [Nasadenie SAP HANA Cloud](https://developers.sap.com/tutorials/hana-cloud-deploying) vyžaduje vytvorenie databázovej inštancie a oprávnenia v BTP. Nevytvorí ERP, moduly FI, MM, SD ani PP. |
| 🔑 [SAP Software Download Center](https://support.sap.com/en/my-support/software-downloads.html) | Oficiálne klienty a inštalačné médiá v rozsahu oprávnenia | Prístup k licencovanému softvéru sa riadi zmluvou, licenciou a právami účtu S-user. Bez oprávneného servera nie je klient SAP GUI samostatne použiteľným ERP. |

Skôr než získate prístup, vyberte si konkrétny modul, verziu produktu, typ rozhrania a potrebnú podnikateľskú rolu. Ak sa napríklad učíte klasické transakcie `ME21N` alebo `MD04`, overte ich dostupnosť v konkrétnej ECC alebo S/4HANA inštancii. Ak sa učíte súčasné Fiori aplikácie SAP S/4HANA Cloud Public Edition, hľadajte kurz a výukový systém pre túto edíciu. Na učenie HCM a miezd overte aj lokalizáciu.

### Ako sa Prihlásiť do SAP cez Mozilla Firefox a Ďalšie Prehliadače

| Rozhranie | Spôsob prístupu | Kedy je vhodné |
|---|---|---|
| 🖥️ SAP GUI for Windows | Desktopová aplikácia SAP Logon, následne pripojenie k serveru podľa údajov správcu | Klasické transakčné obrazovky ECC, aj vybrané S/4HANA scenáre; širšia podpora natívnych GUI funkcií. |
| 🌐 SAP GUI for HTML (WebGUI) | HTTPS adresa poskytnutá správcom, napríklad vo Firefox alebo inom podporovanom prehliadači | Práca s podporovanými klasickými transakciami cez webové rozhranie bez inštalácie SAP GUI for Windows. Rozsah sa môže líšiť. |
| 🧭 SAP Fiori Launchpad | Vlastná adresa launchpadu organizácie alebo tréningového poskytovateľa; prihlásenie v prehliadači | Moderné aplikácie usporiadané podľa roly; podľa konfigurácie môže launchpad sprístupniť aj klasické webové transakcie. |
| 🧰 SAP Business Client | Desktopové rozhranie kombinujúce SAP GUI a webové aplikácie | Organizácie používajúce obe používateľské rozhrania. |

1. Získajte od správcu, lektora alebo autorizovaného poskytovateľa adresu výukového systému, používateľský účet, prípadný mandant (SAP Client), prístupovú rolu a informáciu o VPN alebo jednotnom prihlásení (SSO).
2. V Mozilla Firefox otvorte presnú HTTPS adresu prideleného SAP GUI for HTML alebo SAP Fiori Launchpad. Ak je prístup chránený VPN či SSO, postupujte podľa pokynov organizácie.
3. Po prihlásení skontrolujte názov a verziu prostredia, mandant a to, či ste v schválenom tréningovom systéme. Pracujte iba s pridelenými testovacími dátami.
4. V SAP GUI for HTML použite podporovaný transakčný kód; vo Fiori vyhľadajte aplikáciu dostupnú pre vašu rolu. Ak transakciu alebo aplikáciu nevidíte, môže byť v danej edícii nedostupná, neaktivovaná alebo mimo pridelených oprávnení.
5. Pre kompatibilitu prehliadača a aplikácií sa riaďte dokumentáciou konkrétnej verzie a dokumentáciou platformovej kompatibility uvedenou nižšie. Nie všetky funkcie SAP GUI for Windows fungujú rovnako v SAP GUI for HTML.

Mozilla Firefox je iba používateľské rozhranie na prístup k serveru. Nemá v sebe SAP ERP, databázu ani potrebné licencie. Neexistuje jedna univerzálna verejná prihlasovacia adresa do všetkých SAP systémov. Administrátor musí pre WebGUI sprístupniť príslušnú službu na aplikačnom serveri; Fiori aplikácie vyžadujú správne nastavené služby a používateľské roly. Nepripájajte sa k cudzím serverom bez oprávnenia.

Oficiálne zdroje: [SAP Learning - ICF a SAP GUI for HTML](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite/using-the-internet-communication-framework-icf-), [SAP Help - Browser and Platform Support](https://help.sap.com/docs/SAPUI5/d625376e710e40cb9d40e43e1b02933b/74b59efa0eef48988d3b716bd0ecc933.html), [SAP Learning - Using SAP Fiori Launchpad](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite/using-sap-fiori-launchpad_a9103226-f903-4afb-b471-c07be29c59e3) a [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/).

### Externé Tréningové Systémy s Prístupom k SAP

Ak nemáte školský, firemný ani oficiálny výukový účet, existujú komerčné služby ponúkajúce časovo obmedzený vzdialený prístup k reálnym výukovým inštanciám. Ide o samostatných poskytovateľov, nie o bezplatné servery spravované SAP SE. Nasledujúce možnosti vychádzajú z aktuálnych verejných ponúk poskytovateľov overených 27. decembra 2026. Pred objednaním skontrolujte zmluvu, licenčný rozsah, verziu systému, práva, dostupnosť modulu a cenu; samotné uvedenie ponuky nie je zárukou nezávislého overenia licencie, technického stavu ani odporúčaním na nákup.

| Poskytovateľ | Deklarovaná ponuka | Overenie pred objednaním |
|---|---|---|
| 🌐 [Michael Management - SAP Sandbox Access](https://www.michaelmanagement.com/pages/sap-sandbox-access) | Platený prístup k SAP ECC 6.0 a S/4HANA, individuálne zdieľané účty, vyhradení mandanti a servery podľa plánu. | Presná verzia, modul a oprávnenia; GUI alebo webový prístup závisí od plánu. Vývoj, konfigurácia a administrácia môžu vyžadovať iný plán. |
| 🏢 [IDES24 - SAP Access for Individuals & Freelancers](https://www.ides24.de/en/individuals) | Deklaruje výukové prostredia SAP ECC 6.0 a S/4HANA pre jednotlivcov a konzultantov; uvádza viacero podnikových oblastí. | Potvrďte konkrétnu verziu, dostupnosť zamýšľaného modulu alebo Fiori aplikácie, typ účtu a dohodnutý rozsah použitia. |
| 📦 [Trellia - SAP System Access](https://trellia.com/sap-access) | Uvádza S/4HANA, ECC 6.0, BW/4HANA a BTP; podľa systému GUI, WebGUI alebo Fiori. | Overte edíciu, aktivované moduly, dostupné transakcie, trvanie prístupu, obmedzenia a oprávnenie na využitie pri školení. |

Pred zaplatením si nechajte **písomne potvrdiť** konkrétnu verziu SAP, aktivované moduly, dostupnosť konkrétnych transakcií a Fiori aplikácií, povolenia na zmeny, režim zdieľania testovacích dát, dobu platnosti účtu, licenčný rozsah, cenu a podmienky obnovenia/zrušenia. Ak ste lektor, overte pri výučbe aj to, či každý účastník potrebuje vlastný účet a či zmluva umožňuje využitie vo vašom vzdelávacom scenári. Neprihlasujte sa cez verejne zdieľané účty a nevkladajte do externého tréningového systému reálne zákaznícke, personálne ani účtovné údaje.

### Ktorú Možnosť si Vybrať

1. **Začiatočník bez prístupu:** bezplatné materiály SAP Learning a obmedzený S/4HANA Public Edition Basic Trial.
2. **Študent alebo vysokoškolský pedagóg:** najprv preveriť oprávnenie na SAP Learning Hub Student Edition a dostupnosť vhodného practice system.
3. **Konzultant alebo funkčný používateľ:** firemný sandbox alebo SAP Learning Hub practice system zodpovedajúci modulu a verzii; prípadne zmluvne overený externý tréningový systém.
4. **ABAP vývojár:** SAP BTP ABAP Environment a ADT; klasické ECC cvičenia vyžadujú osobitný oprávnený ABAP/ECC systém.
5. **Databázový špecialista:** SAP HANA Cloud Trial/Free Tier na databázové úlohy a Database Explorer; ERP scenáre potrebujú samostatné ERP prostredie.
6. **SAP Basis administrátor:** oprávnená firemná inštancia alebo individuálny sandbox/CAL s vhodnými administrátorskými právami a dohodnutými licenčnými podmienkami. Bežný zdieľaný tréningový účet obvykle nestačí na správu systému.

### 🖼️ Ukážky systémov SAP ECC a SAP HANA

Klasické rozhranie SAP GUI je typické pre pracovné postupy SAP ECC. SAP HANA Database Explorer je samostatný databázový nástroj, nie rozhranie modulu PP. Ukážky sú z oficiálnych verejných vzdelávacích zdrojov SAP, nie zo zákazníckeho systému.

- [SAP Help - MD04, Stock/Requirements List, SAP ERP 6.03 (ECC)](https://help.sap.com/docs/SAP_ERP/40951affb8ec4bd7acafbd19c2f23a23/16978eeb560e4ed4b8799f9c408244d4.html)
- [SAP Help - CO03, zobrazenie výrobnej zákazky, SAP ERP 6.0 EHP4 (ECC)](https://help.sap.com/docs/SAP_ERP_SPV/5366c1154ae5450eb1f6f63f3bf4abd2/5fcdb65334e6b54ce10000000a174cb4.html)
- [SAP Help - autentická snímka klasického SAP GUI MD04, strana 17 dokumentu](https://help.sap.com/doc/80c6ad471d2d42598c766e3ef5c1fac4/2020.1/en-US/ERM-EN-PUBLIC.pdf#page=17). Zdroj ukazuje klasické GUI; presné vydanie ERP na snímke nie je uvedené.

**SAP HANA Cloud - Database Explorer**

![Oficiálna snímka SAP HANA Cloud Database Explorer, dialóg verzie](https://raw.githubusercontent.com/sap-tutorials/Tutorials/master/tutorials/hana-dbx-overview/dbx-hana-cloud-version.png)

**SAP HANA - Database Explorer v on-premise prostredí**

![Oficiálna snímka SAP HANA Database Explorer on-premise, dialóg verzie](https://raw.githubusercontent.com/sap-tutorials/Tutorials/master/tutorials/hana-dbx-overview/dbx-on-premise-version.png)

Zdroj oboch neupravených obrázkov: [SAP Developers - SAP HANA Database Explorer Overview, krok 2](https://developers.sap.com/tutorials/hana-dbx-overview/), SAP SE alebo pridružená spoločnosť a prispievatelia projektu SAP Tutorials. [Licenčné označenie CC BY 4.0](https://github.com/sap-tutorials/Tutorials/blob/master/REUSE.toml), [text licencie](https://creativecommons.org/licenses/by/4.0/). Ide o snímky publikované v návode, nie o aktuálnu verziu vášho systému.

## 📚 Oficiálne zdroje

1. [SAP - What is SAP](https://www.sap.com/about/what-is-sap.html)
2. [SAP - What is ERP](https://www.sap.com/resources/what-is-erp)
3. [SAP - Software Downloads](https://support.sap.com/en/my-support/software-downloads.html)
4. [SAP - Software Trials](https://www.sap.com/products/free-trials.html)
5. [SAP - S/4HANA Advanced Trial](https://www.sap.com/products/s4hana-erp/on-prem-trial.html)
6. [SAP Cloud Appliance Library](https://cal.sap.com/)
7. [SAP Help Portal](https://help.sap.com/)
8. [SAP Learning - What is SAP S/4HANA Manufacturing](https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/what-is-sap-s-4hana-manufacturing_e287259e-1495-4384-a1cb-d77c107646d0)
9. [SAP Learning - Production Planning (SAP S/4HANA Cloud Public Edition)](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-manufacturing-production-planning)
10. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)
11. [SAP Learning - Practice systems support](https://learning.sap.com/helpcenter/learninghub-subscription/practice-systems)
12. [SAP Developer - Developer Trials and Downloads](https://www.sap.com/developer/trials-downloads.html)
13. [SAP Developer - BTP ABAP Environment Trial Onboarding](https://developers.sap.com/tutorials/abap-environment-trial-onboarding)

## 📖 Odporúčaná odborná literatúra

1. [Production Planning and Control with SAP ERP](https://www.sap-press.com/production-planning-and-control-with-sap-erp_4191/) - Jawad Akhtar, 2. aktualizované vydanie, 2016. SAP ECC: produkčné plánovanie, kmeňové dáta a klasické transakcie.
2. [Using SAP ERP: An Introduction for Beginners and Business Users](https://www.sap-press.com/using-sap-erp_4155/) - Olaf Schulz, 3. vydanie, 2017. Orientácia v klasickom SAP ERP a podnikových procesoch.
3. [SAP Transaction Codes: Your Quick Reference to Transactions in SAP ERP](https://www.sap-press.com/sap-transaction-codes_4070/) - Venki Krishnamoorthy, Martin Murray, Norman Reynolds, Peter Teesdale, 2. vydanie, 2016. Referenčná príručka transakčných kódov SAP ERP/ECC.
4. [Production Planning with SAP S/4HANA](https://www.sap-press.com/production-planning-with-sap-s4hana_6031/) - Jawad Akhtar, 3. aktualizované vydanie, 2025. Kmeňové dáta, plánovanie a realizácia výroby v S/4HANA.
5. [Material Requirements Planning with SAP S/4HANA](https://www.sap-press.com/material-requirements-planning-with-sap-s4hana_5861/) - Caetano Almeida, 2. aktualizované vydanie, 2024. MRP, konfigurácia plánovania a analýza materiálového pokrytia.
6. [PP/DS with SAP S/4HANA](https://www.sap-press.com/ppds-with-sap-s4hana_5651/) - Mahesh Babu MG, 2. aktualizované vydanie, 2023. Rozšírené plánovanie výroby a detailné rozvrhovanie.
7. [SAP S/4HANA: An Introduction](https://www.sap-press.com/sap-s4hana_5973/) - Devraj Bardhan a kolektív, 5. aktualizované vydanie, 2025. Architektúra, moduly a možnosti nasadenia S/4HANA.
8. [Using SAP S/4HANA: An Introduction for Business Users](https://www.sap-press.com/using-sap-s4hana_5065/) - Wolfgang Fitznar, Dennis Fitznar, 2022. Orientácia podnikových používateľov v S/4HANA a SAP Fiori.
9. [ABAP: An Introduction](https://www.sap-press.com/abap_4955/) - Brian O’Neill, Jelena Perfiljeva, 2. vydanie, 2020. Základný ABAP, práca s dátami a programovanie podnikových aplikácií.
10. [ABAP in the Cloud: Development and Operations with SAP BTP, ABAP Environment](https://www.sap-press.com/abap-in-the-cloud_5236/) - Gairik Acharya, Aleksandar Debelic, Shubhangi (Deshmukh) Joshi, Aayush Dhawan, 2021. Vývoj a prevádzka ABAP aplikácií v SAP BTP.
11. [ABAP RESTful Application Programming Model](https://www.sap-press.com/abap-restful-application-programming-model_6161/) - Lutz Baumbusch, Matthias Jäger, Michael Lensch, 2. vydanie, 2025. CDS, RAP, správanie a služby pre moderné aplikácie.
12. [SAP HANA 2.0 Administration](https://www.sap-press.com/sap-hana-20-administration_5287/) - Mark Mergaerts, Bert Vanstechelman, 2022. Správa databázy SAP HANA 2.0, monitoring, dostupnosť a prevádzka.

Odkazy vedú na stránky vydavateľstva SAP PRESS; ide o platené odborné knihy.
