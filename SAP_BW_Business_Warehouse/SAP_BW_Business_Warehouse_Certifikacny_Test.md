# SAP BW/4HANA - Certifikačný test / Certification practice test

**Overená referencia SAP / Verified SAP reference:** [C_BW4H - BW/4HANA Data Engineer](https://learning.sap.com/certifications/sap-certified-associate-reporting-modelling-and-data-acquisition-with-sap-bw-4hana)

Aktuálny formát overený na stránke SAP: system-based assessment. Tento autorský test ho nesimuluje. / This practice does not reproduce the current SAP exam format.

**Neoficiálny originálny cvičný test / Unofficial original practice test.**

**Rozsah / Scope:** BW/4HANA Data Engineer.

Otázky sú pôvodné vzdelávacie scenáre pripravené podľa verejných vzdelávacích tém SAP. Nie sú prevzaté zo skúšok, neposkytujú skutočné skúškové otázky ani garanciu úspechu. Formát tu slúži na samostatnú prípravu, nie ako tvrdenie o aktuálnom formáte SAP skúšky. / These original learning scenarios are based on publicly available SAP learning topics. Not copied exam items, actual assessment questions, or a pass guarantee. This format is for self-study, not a claim about the current SAP exam format.

**Pokyny / Instructions:** Vyberte presný počet odpovedí pri každej otázke. Bod získate iba za úplne správny výber. / Select the exact number of answers stated. Award one point only for a completely correct selection.

**[Riešenia / Answer key](SAP_BW_Business_Warehouse_Certifikacny_Test_Riesenia.md)**

### 1. A retailer wants to persist daily source sales for reconciliation. / Predajca chce uchovať denné zdrojové predaje na odsúhlasenie.

**Vyberte 1 / Select 1**

- A. Advanced DataStore Object (aDSO) / pokročilý objekt DataStore
- B. BW Query only / iba BW dopyt
- C. Authorization variable / autorizačná premenná
- D. Workbook / zošit

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A**

- A. Advanced DataStore Object (aDSO) / pokročilý objekt DataStore

**Vysvetlenie / Explanation:** An aDSO stores data; a query consumes it. / aDSO uchováva dáta, dopyt ich využíva.

</details>

### 2. A report needs a virtual combination of two modeled data providers without duplicating their persisted data. / Report potrebuje virtuálne spojiť dva poskytovatele bez duplikácie uložených dát.

**Vyberte 1 / Select 1**

- A. Create another extraction process / vytvoriť ďalšiu extrakciu
- B. Use a planning calendar / použiť plánovací kalendár
- C. CompositeProvider / zložený poskytovateľ
- D. Change user language / zmeniť jazyk

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- C. CompositeProvider / zložený poskytovateľ

**Vysvetlenie / Explanation:** A CompositeProvider combines providers by supported union or join logic. / CompositeProvider kombinuje poskytovateľov pomocou podporovaného zjednotenia alebo spojenia.

</details>

### 3. The business needs currency conversion during a query. Which TWO inputs determine a valid conversion? / Podnik potrebuje prepočet meny v dopyte. Ktoré DVA vstupy určujú platný prepočet?

**Vyberte 2 / Select 2**

- A. Font size / veľkosť písma
- B. Source and target currency / zdrojová a cieľová mena
- C. Number of users / počet používateľov
- D. Exchange rate type and relevant date / typ kurzu a príslušný dátum

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B, D**

- B. Source and target currency / zdrojová a cieľová mena
- D. Exchange rate type and relevant date / typ kurzu a príslušný dátum

**Vysvetlenie / Explanation:** Currencies and exchange-rate context are essential to a meaningful conversion. / Meny a kontext výmenného kurzu sú nevyhnutné pre správny prepočet.

</details>

### 4. Only managers of a particular sales region may see region-level values. / Len manažéri konkrétneho regiónu smú vidieť jeho hodnoty.

**Vyberte 1 / Select 1**

- A. Hide the column in Excel / skryť stĺpec v Exceli
- B. Analysis authorizations / analytické oprávnenia
- C. Rename the query / premenovať dopyt
- D. Share administrator account / zdieľať účet správcu

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- B. Analysis authorizations / analytické oprávnenia

**Vysvetlenie / Explanation:** Analysis authorizations restrict access to authorization-relevant characteristics. / Analytické oprávnenia obmedzujú prístup k autorizačne relevantným charakteristikám.

</details>

### 5. A loading process receives source fields which must be mapped and transformed before persistence. / Načítanie prijíma zdrojové polia, ktoré treba mapovať a transformovať pred uložením.

**Vyberte 1 / Select 1**

- A. BW Query filter / filter BW dopytu
- B. Process chain alert / upozornenie procesného reťazca
- C. Transport request / transportná požiadavka
- D. Transformation / transformácia

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

- D. Transformation / transformácia

**Vysvetlenie / Explanation:** Transformations define mapping and conversion between source and target. / Transformácie definujú mapovanie a konverziu medzi zdrojom a cieľom.

</details>

### 6. A nightly transfer should execute extraction, activation and subsequent jobs in sequence. / Nočný prenos má spustiť extrakciu, aktiváciu a nadväzujúce úlohy v poradí.

**Vyberte 1 / Select 1**

- A. Process chain / procesný reťazec
- B. InfoObject text / text InfoObject
- C. Authorization group / skupina oprávnení
- D. Workbook formatting / formátovanie zošita

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A**

- A. Process chain / procesný reťazec

**Vysvetlenie / Explanation:** A process chain coordinates and monitors related data processing steps. / Procesný reťazec koordinuje a monitoruje nadväzujúce kroky spracovania.

</details>

### 7. Which TWO data quality checks help diagnose inflated measures after a join? / Ktoré DVE kontroly kvality pomôžu odhaliť nadhodnotené ukazovatele po spojení?

**Vyberte 2 / Select 2**

- A. Verify join cardinality / overiť kardinalitu spojenia
- B. Increase display decimals / zvýšiť počet desatinných miest
- C. Compare row counts and totals before and after the join / porovnať počet riadkov a súčty pred a po spojení
- D. Change label color / zmeniť farbu popisu

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, C**

- A. Verify join cardinality / overiť kardinalitu spojenia
- C. Compare row counts and totals before and after the join / porovnať počet riadkov a súčty pred a po spojení

**Vysvetlenie / Explanation:** Duplicate matches can multiply measures; reconciliation makes the distortion visible. / Duplicitné zhody môžu násobiť ukazovatele; odsúhlasenie odhalí skreslenie.

</details>

### 8. A characteristic needs reusable descriptions and attributes shared across models. / Charakteristika potrebuje opakovane využiteľné popisy a atribúty vo viacerých modeloch.

**Vyberte 1 / Select 1**

- A. Process chain / procesný reťazec
- B. InfoObject master data / kmeňové dáta InfoObject
- C. System log / systémový protokol
- D. Extraction filter only / iba extrakčný filter

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- B. InfoObject master data / kmeňové dáta InfoObject

**Vysvetlenie / Explanation:** A characteristic InfoObject can carry reusable master data, texts, and attributes. / Charakteristický InfoObject môže niesť opakovane využiteľné kmeňové dáta, texty a atribúty.

</details>

### 9. A transfer failed after source changes were queued. Which is the safest first action? / Prenos zlyhal po zaradení zdrojových zmien do frontu. Aký je najbezpečnejší prvý krok?

**Vyberte 1 / Select 1**

- A. Delete the source queue / vymazať front zdroja
- B. Reload all history without checks / nahrať celú históriu bez kontroly
- C. Delete the data model / vymazať dátový model
- D. Inspect DTP request and source delta status / preveriť požiadavku DTP a stav zdrojovej delty

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

- D. Inspect DTP request and source delta status / preveriť požiadavku DTP a stav zdrojovej delty

**Vysvetlenie / Explanation:** Investigate the failed data transfer process and delta state before any corrective reload. / Pred opravným načítaním treba preveriť zlyhaný DTP a stav delty.

</details>

### 10. A report must let users choose a reporting month during execution. / Report má umožniť používateľom vybrať mesiac pri spustení.

**Vyberte 1 / Select 1**

- A. Change source data / zmeniť zdrojové dáta
- B. Create a new system client / vytvoriť nový klient systému
- C. Query variable / premenná dopytu
- D. Delete master data / vymazať kmeňové dáta

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- C. Query variable / premenná dopytu

**Vysvetlenie / Explanation:** A query variable supplies a user selection to query processing. / Premenná dopytu poskytuje výber používateľa pri spracovaní.

</details>

### 11. Which TWO choices support controlled reporting logic? / Ktoré DVE možnosti podporujú riadenú logiku reportovania?

**Vyberte 2 / Select 2**

- A. Restricted key figure / obmedzený ukazovateľ
- B. Calculated key figure / vypočítaný ukazovateľ
- C. User password / heslo používateľa
- D. Transport number as revenue / číslo transportu ako tržba

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, B**

- A. Restricted key figure / obmedzený ukazovateľ
- B. Calculated key figure / vypočítaný ukazovateľ

**Vysvetlenie / Explanation:** Restricted key figures apply selections; calculated key figures derive values from expressions. / Obmedzené ukazovatele uplatňujú výber, vypočítané odvodzujú hodnotu zo vzorcov.

</details>

### 12. An analyst wants to verify that month totals reflect business definitions before distribution. / Analytik chce pred distribúciou overiť súlad mesačných súčtov s obchodnými definíciami.

**Vyberte 1 / Select 1**

- A. Remove filters randomly / náhodne odstrániť filtre
- B. Export only the largest figures / exportovať iba najvyššie údaje
- C. Compare query selections, currency and aggregate totals to a controlled source / porovnať výbery, menu a súčty s kontrolovaným zdrojom
- D. Disable audit logs / vypnúť auditné protokoly

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- C. Compare query selections, currency and aggregate totals to a controlled source / porovnať výbery, menu a súčty s kontrolovaným zdrojom

**Vysvetlenie / Explanation:** Reconciliation at equivalent grain and reporting context is essential. / Odsúhlasenie pri rovnakej granularite a kontexte reportovania je zásadné.

</details>

## Oficiálne verejné zdroje / Official public sources

1. [Official certification / Oficiálna certifikácia](https://learning.sap.com/certifications/sap-certified-associate-reporting-modelling-and-data-acquisition-with-sap-bw-4hana)
2. [Exploring SAP BW/4HANA](https://learning.sap.com/learning-journeys/exploring-sap-bw-4hana)
3. [Implementing a Data Warehouse](https://learning.sap.com/courses/implementing-a-data-warehouse-using-sap-bw-4hana)
