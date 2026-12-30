# SAP System - Basis Administration - Certifikačný test / Certification practice test

**Overená referencia SAP / Verified SAP reference:** [E_S4CON - Conversion and System Upgrade (príbuzná, nie všeobecná Basis)](https://learning.sap.com/certifications/sap-certified-specialist-sap-s-4hana-conversion-and-sap-system-upgrade)

Ide o príbuznú oblasť, nie totožnú samostatnú certifikáciu modulu. / Related scope, not an equivalent standalone module certification.

**Neoficiálny originálny cvičný test / Unofficial original practice test.**

**Rozsah / Scope:** General SAP Basis and AS ABAP administration; related verified credential is system conversion/upgrade, not a generic Basis exam / všeobecná administrácia; overená príbuzná certifikácia zahŕňa konverziu a upgrade, nie všeobecnú skúšku Basis.

Otázky sú pôvodné vzdelávacie scenáre pripravené podľa verejných vzdelávacích tém SAP. Nie sú prevzaté zo skúšok, neposkytujú skutočné skúškové otázky ani garanciu úspechu. Formát tu slúži na samostatnú prípravu, nie ako tvrdenie o aktuálnom formáte SAP skúšky. / These original learning scenarios are based on publicly available SAP learning topics. Not copied exam items, actual assessment questions, or a pass guarantee. This format is for self-study, not a claim about the current SAP exam format.

**Pokyny / Instructions:** Vyberte presný počet odpovedí pri každej otázke. Bod získate iba za úplne správny výber. / Select the exact number of answers stated. Award one point only for a completely correct selection.

**[Riešenia / Answer key](SAP_System_Basis_Administration_Certifikacny_Test_Riesenia.md)**

### 1. A company separates development, quality assurance and production. Why? / Firma oddeľuje vývoj, kontrolu kvality a produkciu. Prečo?

**Vyberte 1 / Select 1**

- A. To duplicate HR data unnecessarily / zbytočne duplikovať HR dáta
- B. To develop and validate changes before controlled production import / vyvíjať a overovať zmeny pred riadeným produkčným importom
- C. To share admin credentials / zdieľať heslá správcu
- D. To avoid logging / vyhnúť sa logovaniu

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- B. To develop and validate changes before controlled production import / vyvíjať a overovať zmeny pred riadeným produkčným importom

**Vysvetlenie / Explanation:** A landscape separates stages and supports governed changes. / Systémová krajina oddeľuje etapy a podporuje riadené zmeny.

</details>

### 2. Which TWO checks should precede a controlled transport import? / Ktoré DVE kontroly majú predchádzať riadenému importu transportu?

**Vyberte 2 / Select 2**

- A. Confirm correct request and target system / potvrdiť správnu požiadavku a cieľový systém
- B. Ignore dependencies / ignorovať závislosti
- C. Delete import logs / vymazať importné protokoly
- D. Verify dependencies, approvals and relevant test evidence / overiť závislosti, schválenia a relevantné výsledky testovania

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, D**

- A. Confirm correct request and target system / potvrdiť správnu požiadavku a cieľový systém
- D. Verify dependencies, approvals and relevant test evidence / overiť závislosti, schválenia a relevantné výsledky testovania

**Vysvetlenie / Explanation:** Transport identity, dependencies and approval reduce deployment risk. / Identita transportu, závislosti a schválenie znižujú riziko nasadenia.

</details>

### 3. An ABAP user reports a short dump. Which tool is the appropriate classic first diagnostic? / Používateľ ABAP hlási short dump. Ktorý klasický nástroj je vhodný na prvotnú diagnostiku?

**Vyberte 1 / Select 1**

- A. ME21N
- B. MM03
- C. ST22
- D. VA01

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- C. ST22

**Vysvetlenie / Explanation:** ST22 is the ABAP dump analysis transaction. / ST22 je transakcia na analýzu výpisov ABAP po páde.

</details>

### 4. A background job fails overnight. Which classic tool shows job status and logs? / Dávková úloha v noci zlyhá. Ktorý klasický nástroj ukazuje stav a protokol úlohy?

**Vyberte 1 / Select 1**

- A. SM37
- B. SU01
- C. FB60
- D. MIGO

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A**

- A. SM37

**Vysvetlenie / Explanation:** SM37 is the background job monitoring transaction. / SM37 slúži na monitorovanie dávkových úloh.

</details>

### 5. Which TWO checks help investigate a suspected authorization failure in classic AS ABAP? / Ktoré DVE kontroly pomôžu pri podozrení na chybu oprávnenia v AS ABAP?

**Vyberte 2 / Select 2**

- A. Disable all roles / vypnúť všetky roly
- B. Review SU53 immediately after the failure / preveriť SU53 bezprostredne po chybe
- C. Review the relevant roles and authorized trace with security staff / preveriť roly a oprávnené trasovanie s bezpečnostným tímom
- D. Give SAP_ALL universally / prideliť SAP_ALL všetkým

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B, C**

- B. Review SU53 immediately after the failure / preveriť SU53 bezprostredne po chybe
- C. Review the relevant roles and authorized trace with security staff / preveriť roly a oprávnené trasovanie s bezpečnostným tímom

**Vysvetlenie / Explanation:** SU53 reports a failed authorization check; controlled tracing and role review help diagnose the problem. / SU53 zobrazuje nesplnenú kontrolu oprávnenia, riadené trasovanie a kontrola rolí pomáhajú diagnostike.

</details>

### 6. An approved new employee needs access to a classic ABAP system. Which tool is commonly used for user maintenance? / Schválený nový zamestnanec potrebuje prístup do klasického ABAP systému. Ktorý nástroj sa bežne používa na správu používateľa?

**Vyberte 1 / Select 1**

- A. ST22
- B. SM37
- C. SE16N
- D. SU01

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

- D. SU01

**Vysvetlenie / Explanation:** SU01 is user maintenance; necessary roles should follow an approved assignment. / SU01 slúži na správu používateľa; roly sa prideľujú podľa schválenia.

</details>

### 7. An application experiences slow response and high load. Which TWO actions are appropriate first? / Aplikácia má pomalú odozvu a vysoké zaťaženie. Ktoré DVE činnosti sú vhodným prvým krokom?

**Vyberte 2 / Select 2**

- A. Check workload and resource monitoring / preveriť monitorovanie záťaže a zdrojov
- B. Correlate affected periods, transactions, and logs / dať do súvisu obdobia, transakcie a protokoly
- C. Restart production without approval / reštartovať produkciu bez schválenia
- D. Erase system logs / vymazať systémové protokoly

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, B**

- A. Check workload and resource monitoring / preveriť monitorovanie záťaže a zdrojov
- B. Correlate affected periods, transactions, and logs / dať do súvisu obdobia, transakcie a protokoly

**Vysvetlenie / Explanation:** Evidence-based diagnosis precedes disruptive corrective actions. / Diagnostika založená na dôkazoch predchádza rušivým zásahom.

</details>

### 8. An authorized administrator needs to configure transport routes for an AS ABAP landscape. Which classic transaction is directly relevant? / Oprávnený správca potrebuje konfigurovať transportné trasy v krajine AS ABAP. Ktorá klasická transakcia je relevantná?

**Vyberte 1 / Select 1**

- A. SU53
- B. STMS
- C. MMBE
- D. PA30

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: B**

- B. STMS

**Vysvetlenie / Explanation:** STMS manages the Transport Management System. / STMS spravuje Transport Management System.

</details>

### 9. Which TWO purposes does an SAP system client concept serve? / Ktoré DVA účely plní koncept klienta SAP systému?

**Vyberte 2 / Select 2**

- A. Separate hardware by every user / oddeliť hardvér pre každého používateľa
- B. Automatically grant cross-client access / automaticky povoliť medziklientský prístup
- C. Logically separate client-specific application data / logicky oddeliť klientsky závislé aplikačné dáta
- D. Support separate client-specific configuration and users where applicable / podporiť klientsky závislú konfiguráciu a používateľov podľa potreby

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C, D**

- C. Logically separate client-specific application data / logicky oddeliť klientsky závislé aplikačné dáta
- D. Support separate client-specific configuration and users where applicable / podporiť klientsky závislú konfiguráciu a používateľov podľa potreby

**Vysvetlenie / Explanation:** Clients define logical boundaries; some repository and technical settings remain cross-client. / Klienty definujú logické hranice; niektoré objekty repozitára a technické nastavenia sú medziklientské.

</details>

### 10. A newly deployed Fiori app is unavailable to approved users. What should be checked first? / Nová aplikácia Fiori nie je dostupná schváleným používateľom. Čo preveriť najskôr?

**Vyberte 1 / Select 1**

- A. Change all employee passwords / zmeniť všetky heslá
- B. Disable TLS / vypnúť TLS
- C. Verify app activation, assigned launchpad content and relevant authorization / overiť aktiváciu, priradený obsah launchpadu a oprávnenia
- D. Delete application data / vymazať aplikačné dáta

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: C**

- C. Verify app activation, assigned launchpad content and relevant authorization / overiť aktiváciu, priradený obsah launchpadu a oprávnenia

**Vysvetlenie / Explanation:** Fiori availability depends on deployed services, assigned content, and backend authorizations. / Dostupnosť Fiori závisí od služieb, priradeného obsahu a oprávnení backendu.

</details>

### 11. Before a major S/4HANA upgrade, which TWO preparations reduce risk? / Pred významným upgrade S/4HANA, ktoré DVE prípravy znižujú riziko?

**Vyberte 2 / Select 2**

- A. Assess prerequisites and compatibility / posúdiť predpoklady a kompatibilitu
- B. Skip rollback planning / vynechať plán návratu
- C. Prepare verified backup, restoration and cutover plans / pripraviť overený plán zálohy, obnovy a prechodu
- D. Use production as first experiment / použiť produkciu ako prvý experiment

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: A, C**

- A. Assess prerequisites and compatibility / posúdiť predpoklady a kompatibilitu
- C. Prepare verified backup, restoration and cutover plans / pripraviť overený plán zálohy, obnovy a prechodu

**Vysvetlenie / Explanation:** Compatibility and validated recovery planning are fundamental to controlled upgrades. / Kompatibilita a overený plán obnovy sú základom riadeného upgrade.

</details>

### 12. A company moves from on-premise infrastructure to S/4HANA Cloud Public Edition. Which statement is accurate? / Firma prechádza z vlastnej infraštruktúry na S/4HANA Cloud Public Edition. Ktoré tvrdenie je presné?

**Vyberte 1 / Select 1**

- A. All OS-level administration remains identical / celá správa OS zostáva identická
- B. Every classic transaction is available unrestricted / každá klasická transakcia je neobmedzene dostupná
- C. The customer has no identity or business authorization tasks / zákazník nemá úlohy identity ani oprávnení
- D. The provider/customer responsibility boundary changes, and tenant administration remains relevant / mení sa hranica zodpovednosti poskytovateľa a zákazníka, správa tenantu zostáva relevantná

<details>

<summary>✅ Zobraziť správnu odpoveď / Show answer</summary>

**Správna odpoveď / Correct answer: D**

- D. The provider/customer responsibility boundary changes, and tenant administration remains relevant / mení sa hranica zodpovednosti poskytovateľa a zákazníka, správa tenantu zostáva relevantná

**Vysvetlenie / Explanation:** Public cloud administration differs from on-premise Basis; scope and tools depend on the service model. / Správa public cloud sa líši od on-premise Basis; rozsah a nástroje závisia od servisného modelu.

</details>

## Oficiálne verejné zdroje / Official public sources

1. [SAP System Administration](https://learning.sap.com/products/business-technology-platform/system-administration)
2. [Technical Implementation and Operation I](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite)
3. [Technical Implementation and Operation II](https://learning.sap.com/courses/technical-implementation-and-operation-ii-of-sap-s-4hana-and-sap-business-suite)
4. [Related certification: SAP S/4HANA Conversion and System Upgrade / príbuzná certifikácia](https://learning.sap.com/certifications/sap-certified-specialist-sap-s-4hana-conversion-and-sap-system-upgrade)
5. [SAP Fiori System Administration learning journey](https://learning.sap.com/learning-journeys/sap-fiori-system-administration)
