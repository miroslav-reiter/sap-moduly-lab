# SAP MM-IM (Inventory Management) - Certifikačný cvičný test / Certification practice test

**Overená referencia SAP / Verified SAP reference:** [C_TS452 - širší rozsah MM; bez potvrdenej samostatnej IM certifikácie](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-sourcing-and-procurement)

Ide o príbuznú oblasť, nie totožnú samostatnú certifikáciu modulu. / Related scope, not an equivalent standalone module certification.

**Neoficiálny originálny cvičný test / Unofficial original practice test**

Autorské tréningové otázky, nie reálne skúškové otázky SAP ani záruka úspechu na skúške. / Original study questions, not real SAP exam questions or a guarantee of exam success.

MM-IM je súčasťou oblasti Sourcing and Procurement; samostatnú aktuálnu certifikáciu MM-IM sa nepodarilo potvrdiť. / MM-IM is part of Sourcing and Procurement; no separate current MM-IM certification was confirmed.

Dvanásť otázok. Pri každej vyberte uvedený počet odpovedí; 1 bod za presne správnu kombináciu. / Twelve questions. Select the specified number of answers; 1 point for an exactly correct combination.

[Riešenia / Answer key](SAP_MM_IM_Inventory_Management_Certifikacny_Test_Riesenia.md)

## 1. Jedna odpoveď / Single answer

**SK:** Dodávateľ dodá 40 kusov voči štandardnej nákupnej objednávke. Ktorý bežný druh pohybu eviduje príjem?

**EN:** A supplier delivers 40 units against a standard purchase order. Which common movement type posts the receipt?

- **A.** 311 / 311
- **B.** 101 / 101
- **C.** 201 / 201
- **D.** 261 / 261

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- **B.** 101 / 101

101 is the standard goods receipt for a purchase order in the usual scenario. / 101 je štandardný príjem voči nákupnej objednávke v bežnom scenári.

</details>

## 2. Jedna odpoveď / Single answer

**SK:** Nákladové stredisko spotrebuje desať skrutiek. Ktorý bežný druh pohybu je vhodný?

**EN:** Ten bolts are consumed by a cost centre. Which common movement type is appropriate?

- **A.** 101 / 101
- **B.** 501 / 501
- **C.** 201 / 201
- **D.** 311 / 311

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- **C.** 201 / 201

201 is the standard goods issue to a cost centre. / 201 je štandardný výdaj na nákladové stredisko.

</details>

## 3. Jedna odpoveď / Single answer

**SK:** Materiál sa vydáva na výrobnú zákazku. Ktorý bežný druh pohybu sa uplatní?

**EN:** Material is issued to a production order. Which common movement type applies?

- **A.** 101 / 101
- **B.** 201 / 201
- **C.** 311 / 311
- **D.** 261 / 261

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

- **D.** 261 / 261

261 is the standard goods issue for an order. / 261 je štandardný výdaj materiálu na zákazku.

</details>

## 4. Jedna odpoveď / Single answer

**SK:** Zásoba sa presunie medzi dvoma skladovými miestami v jednom závode v jednom kroku. Ktorý bežný druh pohybu sa uplatní?

**EN:** Stock moves between two storage locations within one plant in one step. Which common movement type applies?

- **A.** 311 / 311
- **B.** 101 / 101
- **C.** 261 / 261
- **D.** 201 / 201

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A**

- **A.** 311 / 311

311 is a standard one-step storage-location transfer posting. / 311 je štandardný jednokrokový presun medzi skladovými miestami.

</details>

## 5. Jedna odpoveď / Single answer

**SK:** Príjem 20 kusov bol omylom zaúčtovaný. Čo zachová auditnú stopu?

**EN:** A receipt of 20 units was posted by mistake. What preserves the audit trail?

- **A.** Ignore the error / Ignorovať chybu
- **B.** Cancel or reverse the referenced material document with the appropriate movement / Stornovať referenčný materiálový doklad príslušným pohybom
- **C.** Edit the original database quantity directly / Priamo editovať pôvodné množstvo v databáze
- **D.** Delete the material master / Zmazať kmeňový záznam materiálu

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- **B.** Cancel or reverse the referenced material document with the appropriate movement / Stornovať referenčný materiálový doklad príslušným pohybom

A reversal records a corrective document instead of hiding the original posting. / Storno eviduje opravný doklad namiesto skrytia pôvodného účtovania.

</details>

## 6. Jedna odpoveď / Single answer

**SK:** Zásoba prijatá na kontrolu kvality nie je voľne použiteľná. Ktorý stav je relevantný?

**EN:** Stock received for quality checks is not available for unrestricted use. Which status is relevant?

- **A.** Purchase requisition / Požiadavka na nákup
- **B.** Freight unit / Prepravná jednotka
- **C.** Quality inspection stock / Zásoba v kontrole kvality
- **D.** Unrestricted-use stock / Voľne použiteľná zásoba

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- **C.** Quality inspection stock / Zásoba v kontrole kvality

Quality inspection stock is distinct from unrestricted-use stock. / Zásoba v kontrole kvality sa odlišuje od voľne použiteľnej zásoby.

</details>

## 7. Jedna odpoveď / Single answer

**SK:** Zistené množstvo je 97, účtovná zásoba 100. Ktorý postup je vhodný?

**EN:** A counted quantity is 97 while book stock is 100. Which sequence is suitable?

- **A.** Increase book stock to 103 / Zvýšiť účtovnú zásobu na 103
- **B.** Always ignore the difference / Vždy ignorovať rozdiel
- **C.** Overwrite the material description / Prepísať opis materiálu
- **D.** Record count, investigate and post approved difference / Zaznamenať počet, preveriť a zaúčtovať schválený rozdiel

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

- **D.** Record count, investigate and post approved difference / Zaznamenať počet, preveriť a zaúčtovať schválený rozdiel

A controlled inventory process records the count and justified adjustment. / Riadená inventúra eviduje počet a zdôvodnenú opravu.

</details>

## 8. Dve odpovede / Two answers

**SK:** Ktoré dve dimenzie bežne určujú umiestnenie zásoby v MM-IM?

**EN:** Which two dimensions normally identify inventory location in MM-IM?

- **A.** Storage location / Skladové miesto
- **B.** Plant / Závod
- **C.** Sales office only / Iba predajná kancelária
- **D.** Payroll area / Mzdová oblasť

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, B**

- **A.** Storage location / Skladové miesto
- **B.** Plant / Závod

A storage location belongs to a plant and identifies inventory at that level. / Skladové miesto patrí k závodu a identifikuje zásobu na tejto úrovni.

</details>

## 9. Jedna odpoveď / Single answer

**SK:** Sklad potrebuje rozlíšiť šarže s rôznymi dátumami exspirácie. Ktorá funkcia je relevantná?

**EN:** The warehouse needs to distinguish batches with different expiry dates. Which master/inventory feature is relevant?

- **A.** Customer quotation / Zákaznícka ponuka
- **B.** Batch management / Riadenie šarží
- **C.** Purchasing group only / Iba nákupná skupina
- **D.** Company code currency / Mena účtovného okruhu

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- **B.** Batch management / Riadenie šarží

Batch management tracks distinguishable lots of material. / Riadenie šarží eviduje rozlíšiteľné dávky materiálu.

</details>

## 10. Jedna odpoveď / Single answer

**SK:** Používateľ žiada auditnú stopu pohybu materiálu. Ktorý doklad ho zaznamená?

**EN:** A user asks for an audit trail of a goods movement. Which document records it?

- **A.** Service contract / Servisná zmluva
- **B.** Business partner role / Rola obchodného partnera
- **C.** Material document / Materiálový doklad
- **D.** Purchase info record / Nákupný informačný záznam

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- **C.** Material document / Materiálový doklad

A material document records inventory movement details. / Materiálový doklad zaznamenáva údaje o pohybe zásoby.

</details>

## 11. Dve odpovede / Two answers

**SK:** Ktoré dve tvrdenia správne charakterizujú rezerváciu?

**EN:** Which two statements describe a reservation correctly?

- **A.** It is necessarily a supplier invoice / Je nevyhnutne dodávateľskou faktúrou
- **B.** It represents a planned material requirement / Predstavuje plánovanú potrebu materiálu
- **C.** It is not by itself a posted goods issue / Sama osebe nie je zaúčtovaným výdajom
- **D.** It always transfers ownership immediately / Vždy ihneď prevádza vlastníctvo

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B, C**

- **B.** It represents a planned material requirement / Predstavuje plánovanú potrebu materiálu
- **C.** It is not by itself a posted goods issue / Sama osebe nie je zaúčtovaným výdajom

Reservations support planned withdrawals; execution is a separate posting. / Rezervácie podporujú plánované výdaje; realizácia je samostatné účtovanie.

</details>

## 12. Jedna odpoveď / Single answer

**SK:** Množstvový pohyb mení hodnotu zásoby. Aká ďalšia integrácia môže nastať?

**EN:** A quantity movement changes stock value. What additional integration may occur?

- **A.** Accounting document creation according to valuation and movement / Vytvorenie účtovného dokladu podľa ocenenia a pohybu
- **B.** Unconditional service notification / Bezpodmienečné servisné hlásenie
- **C.** Creation of a freight contract / Vytvorenie prepravnej zmluvy
- **D.** Mandatory payroll run / Povinný výpočet miezd

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A**

- **A.** Accounting document creation according to valuation and movement / Vytvorenie účtovného dokladu podľa ocenenia a pohybu

Value-relevant movements can create accounting entries depending on configuration. / Hodnotovo relevantné pohyby môžu vytvoriť účtovné zápisy podľa nastavenia.

</details>

## Oficiálne zdroje / Official sources

1. [Sourcing and Procurement certification](https://learning.sap.com/certifications/sap-certified-associate-sap-s-4hana-sourcing-and-procurement)
2. [Inventory Management and Physical Inventory](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana)
3. [Goods Movement Type](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/8b7b5fe73ef54063a2bfcfbe83cebd38.html)
4. [Setting Up Movement Types](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/setting-up-movement-types-1)
