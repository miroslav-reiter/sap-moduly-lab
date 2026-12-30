# 🛠️ SAP CS - Customer Service

**SAP CS (Customer Service)** je klasická funkčná oblasť SAP ERP (ECC) určená na riadenie technických služieb poskytovaných zákazníkom. Prepája evidenciu servisných požiadaviek, zariadení, zmluvných podmienok, plánovanie servisných zásahov, skutočné náklady a fakturáciu. Typickým príkladom je dodávateľ priemyselného čerpadla, ktorý po jeho predaji zabezpečuje inštaláciu, pravidelný servis, opravu aj dodávku náhradných dielov.

SAP CS úzko spolupracuje s modulmi **PM (Plant Maintenance), SD (Sales and Distribution), MM (Materials Management), FI (Financial Accounting) a CO (Controlling)**. V modernom SAP S/4HANA existujú samostatné servisné procesy v oblasti **SAP S/4HANA Service**. Pri prechode z ECC je preto potrebné zhodnotiť konkrétne existujúce procesy, edíciu, rozsah funkcií, licencie, integrácie a dostupnú cestu migrácie. Zhodný názov činnosti neznamená automaticky zhodný dokument ani rovnaký transakčný kód.

📚 [SAP Help - Service Notification](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f340785101c548c9beeda9284efd18a0/1286c1536ca9b54ce10000000a174cb4.html)

## 📌 Na čo sa používa SAP CS

- ☎️ Príjem servisných hlásení, požiadaviek na podporu a reklamácií
- ⚙️ Evidencia individuálnych zariadení, sériových čísel a ich histórie
- 📋 Plánovanie servisných zákaziek, operácií a zodpovedných pracovníkov
- 🧰 Plánovanie a výdaj náhradných dielov zo skladu
- 🤝 Kontrola servisných zmlúv, záruk a dohodnutých podmienok
- ⏱️ Evidencia vykonanej práce, času, materiálu a externých služieb
- 💰 Výpočet nákladov a príprava fakturačného procesu
- 📊 Vyhodnocovanie kvality servisu, reakčných časov a ziskovosti

SAP CS umožňuje poskytovateľovi sledovať životný cyklus služby od prvého kontaktu až po ukončenie. Ak zákazník oznámi poruchu, servisné oddelenie nemusí znovu ručne zisťovať všetky údaje o produkte. Ak existuje správne priradený technický objekt, pracovník môže nájsť identifikátor zariadenia a súvisiace servisné záznamy. Vďaka prepojeniu na logistiku a účtovníctvo môže pripraviť prácu aj následné obchodné spracovanie bez oddelených tabuliek.

## 🧭 Typické scenáre zákazníckeho servisu

| Scenár | Podstata | Praktický príklad |
|---|---|---|
| 🛠️ Oprava u zákazníka | Technik vykonáva službu v mieste prevádzky zákazníka | Oprava priemyselného čerpadla |
| 🏬 Dielenská oprava | Zákazník odovzdá zariadenie do servisného strediska | Oprava kontroléra alebo pohonu |
| 📅 Pravidelná servisná prehliadka | Opakovaná služba podľa dohodnutého plánu | Kontrola zariadenia každých šesť mesiacov |
| 🛡️ Záručná oprava | Posúdenie krytia a vykonanie oprávnených výkonov | Výmena dielu v rozsahu platnej záruky |
| 📄 Servisná zmluva | Dlhodobý obchodný vzťah a dohodnutý rozsah služieb | Ročný servisný program |
| 💡 Jednorazová odborná služba | Konkrétna objednávka práce bez dlhodobej zmluvy | Diagnostika riadiaceho systému |

Reklamácia neznamená, že nárok bol automaticky uznaný. Záruka sa posudzuje podľa konkrétneho zariadenia, dátumu, pokrytia, výnimiek a zmluvných podmienok. Zákazník môže mať rôzny rozsah služieb pre rôzne zariadenia, aj keď je obchodný partner rovnaký. Preto je dôležité nepoužívať iba všeobecný údaj na úrovni zákazníka.

## 🏢 Organizačná štruktúra a kmeňové dáta

| Objekt | Význam | Testovací príklad |
|---|---|---|
| 🏢 Company Code | Účtovná jednotka, v ktorej sa vedie finančné účtovníctvo | 1000 |
| 🏭 Plant | Závod, napríklad servisné stredisko alebo miesto zásob | 1100 |
| 📋 Maintenance Planning Plant | Závod zodpovedný za technické plánovanie | 1100 |
| 🛒 Sales Organization | Organizačná jednotka obchodného spracovania | 1000 |
| 🚚 Distribution Channel | Distribučný kanál | 10 |
| 🧩 Division | Produktová alebo obchodná oblasť | 00 |
| 🧑‍💼 Planner Group | Skupina plánovačov | S01 |
| 🧰 Work Center | Servisné pracovisko, kapacity a referenčné údaje výkonu | WC-SERV |
| 👤 Customer / Business Partner | Obchodný partner v príslušnej roli | TST-C001 |
| ⚙️ Equipment | Individuálny technický objekt s históriou | TST-E001 |
| 🔢 Serial Number | Sériový identifikátor konkrétneho kusu materiálu | SN-TST-001 |
| 🧱 Material | Náhradný diel alebo produkt | TST-SEAL |
| 📄 Service Contract | Dohoda o rozsahu a podmienkach poskytovania služieb | TST-SC01 |

Skutočné kódy a povinnosť jednotlivých polí závisia od organizačného modelu a nastavenia systému. Napríklad spoločnosť poskytujúca služby z jedného servisného strediska môže používať rovnaký závod na technické plánovanie aj zásoby, iná firma má oddelenú centrálnu plánovaciu jednotku. Obchodné a účtovné priradenie servisnej zákazky sa rovnako riadi použitým procesom. V modernom S/4HANA Service sa navyše pracuje s príslušnou servisnou organizáciou a servisným tímom podľa edície a nastavenia. Nejde o priamu univerzálnu náhradu maintenance planning plant.

### 🧱 Technické a obchodné dáta v praxi

Equipment slúži na individuálnu identifikáciu technického objektu a udržiavanie jeho histórie. Materiál identifikuje druh výrobku alebo dielu; sériové číslo rozlišuje jednotlivé kusy, pokiaľ je serializácia v danom procese nastavená. Funkčné miesto môže vyjadrovať umiestnenie alebo funkčnú pozíciu zariadenia. Záznam zariadenia dodaného zákazníkovi preto môže mať vzťah k materiálu, sériovému číslu a obchodnému partnerovi.

Obchodné roly partnerov treba rozlišovať. Objednávateľ služby nemusí byť osobou pri zariadení ani platiteľom faktúry. Pri servisnom zásahu je potrebné identifikovať osobu, ktorá môže dohodnúť termín, a subjekt, ktorý nesie náklady. Nesprávne priradený partner môže viesť k nesprávnej faktúre alebo sprístupneniu servisnej dokumentácie nevhodnej osobe.

```mermaid
flowchart TD
    C["👤 Zákazník / partner"] --> N["📝 Servisné hlásenie"]
    E["⚙️ Equipment"] --> N
    S["🔢 Sériové číslo"] --> E
    N --> O["📋 Servisná zákazka"]
    W["🧰 Pracovisko"] --> O
    M["📦 Materiál"] --> O
    A["📄 Zmluva / záruka"] -.-> O
    O --> P["💰 Náklady a fakturácia"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef action fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef result fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class C,E,S,W,M,A normal;
    class N,O action;
    class P result;
```

## 🔄 Klasický servisný proces v SAP ECC

### ☎️ Prijatie požiadavky

Servisné hlásenie (service notification) zachytáva opis požiadavky, zákazníka, referenčný technický objekt, dátum a ďalšie informácie, ktoré potrebuje servis. Zamestnanec má pri prijatí poruchy odlíšiť opis pozorovaného prejavu od potvrdenej koreňovej príčiny. Kódy príčin, činnosti a technické nálezy sa dopĺňajú podľa zistení. Hlásenie môže slúžiť na dokumentáciu a koordináciu aj v prípadoch, keď sa ešte nevytvára servisná zákazka.

### 📋 Plánovanie servisnej zákazky

Servisná zákazka (service order) v klasickom CS/PM kontexte je objekt realizácie. Obsahuje plánované operácie, zdroje, komponenty, termíny a nákladové údaje. Vzniká podľa schváleného servisného postupu, napríklad na základe hlásenia. Jedna požiadavka môže vyžadovať diagnostiku, viac pracovných operácií a opakovanú návštevu, prípadne ďalšiu zákazku podľa nastavených pravidiel.

Plánovač preverí dostupnosť technikov a dielov. Ak náhradný diel chýba, treba koordinovať nákup alebo zásobovanie. Zákazníkovi sa oznamuje realistický termín až po kontrole pripravenosti. Zvlášť sa preveruje možnosť vykonania služby, pracovné oprávnenia, obchodné podmienky a spôsob fakturácie.

### 🧑‍🔧 Realizácia a potvrdenie práce

Po vykonaní služby technik zaznamená vykonaný rozsah, skutočný čas, použité diely, zistenia a výsledok. Skutočná spotreba sa musí odlišovať od rezervácie. Rezervácia materiálu sama osebe nedokazuje výdaj; dôležitý je príslušný materiálový doklad. Potvrdenia práce, výdaj dielov a nákup externých služieb môžu vytvárať nákladové záznamy podľa konfigurácie.

Technická dokumentácia musí odrážať to, čo sa naozaj vykonalo. Neopodstatnené kopírovanie pôvodného pracovného plánu do záznamu skutočnej práce skresľuje náklady a komplikuje reklamácie. Ak zákazku nie je možné dokončiť, eviduje sa dôvod a ďalší krok namiesto neoprávneného označenia služby za ukončenú.

### 💶 Fakturačný proces a uzavretie

Obchodné spracovanie sa riadi zmluvou, typom zákazky, cenotvorbou a nastavením relevantných procesov. Klasické servisné scenáre môžu využívať zdrojovo orientovanú fakturáciu (resource-related billing) alebo iné schválené mechanizmy v prepojení so SD. Technické dokončenie servisnej zákazky, finančné vyúčtovanie a faktúra nie sú to isté; môžu prebehnúť v rôznych momentoch. Fakturačný doklad sa pripravuje podľa oprávnene fakturovateľného výkonu, nie mechanicky podľa všetkých vzniknutých interných nákladov.

```mermaid
flowchart TD
    A["☎️ Dopyt zákazníka"] --> B["📝 Servisné hlásenie"]
    B --> C{"Krytie a potreba zásahu?"}
    C -->|"Nie je potrebný zásah"| X["📝 Odpoveď a dokumentácia"]
    C -->|"Zásah"| D["📋 Servisná zákazka"]
    D --> E{"Diely, kapacita a oprávnenie?"}
    E -->|"Chýbajú"| F["📦 Doplnenie zdrojov"]
    F --> D
    E -->|"Pripravené"| G["🛠️ Realizácia a potvrdenia"]
    G --> H["✅ Kontrola výkonov"]
    H --> I["💶 Fakturácia podľa podmienok"]
    I --> J["📊 Finančná kontrola a uzavretie"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef warn fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class A,B,D,G normal;
    class C,E,F warn;
    class X,H,I,J success;
```

## ⌨️ Tri typické klasické transakcie SAP CS

> [!IMPORTANT]
> Ide o typické SAP GUI transakcie pre klasickú oblasť CS v SAP ERP/ECC, nie o štatistický rebríček. Ich použitie závisí od povoleného rozsahu, typu dokumentu, verzie, konfigurácie a oprávnení. Nie sú automaticky dostupné ako rovnaké transakcie v modernom SAP S/4HANA Service alebo v Public Edition.

| Transakcia | Účel | Kontrolný údaj |
|---|---|---|
| 🔵 `IW51` | Vytvorenie servisného hlásenia (Create Service Notification) | Číslo hlásenia, zákazník, referenčný objekt |
| 🔵 `IW31` | Vytvorenie zákazky PM/CS | Číslo zákazky, typ, operácie, termíny |
| 🔵 `IW33` | Zobrazenie zákazky PM/CS | Existujúce číslo, stav a uložené údaje zákazky |

Oficiálne overenie IW51: [SAP Help ERP - Trigger Warranty Claim Processing from Service Notification](https://help.sap.com/docs/SAP_ERP/cfff13ea14f3430488af41bbc02dbb69/80e7c353b677b44ce10000000a174cb4.html). IW31 a IW33: [SAP Help - Operation Account Assignment](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/09d5264e467d4491a82a32335a52e45f/9bb499bb5d794b35b23d438eb28d7079.html); zobrazenie klasickej údržbovej alebo servisnej zákazky potvrdzuje aj [SAP ERP - Display Maintenance Order - Transaction](https://help.sap.com/docs/SAP_ERP/7732262d25a44fa3bfc1b67cb7f2640e/28d6b65334e6b54ce10000000a174cb4.html).

Doplňujúce klasické transakcie sú `IW52` na zmenu servisného hlásenia, `IW53` na jeho zobrazenie a `IW32` na zmenu PM/CS zákazky; pozri [SAP Help - Supported SAP Transaction Codes](https://help.sap.com/docs/service-asset-manager/sap-service-and-asset-manager-configuration-guide/supported-sap-transaction-codes-for-sap-service-and-asset-manager). Vážne prevádzkové zmeny nevykonávajte bez povolenia. Pri učení začnite zobrazením dostupného školského dokumentu. 

## 🖥️ SAP ECC CS, S/4HANA Service a SAP Service Cloud

| Oblasť | Klasický SAP ECC CS | SAP S/4HANA Service | SAP Service Cloud |
|---|---|---|---|
| 🎯 Účel | Technické služby v ERP | Integrované moderné poskytovanie služieb v ERP | Front-office kontakt so zákazníkom a riadenie prípadov |
| 📝 Vstup | Servisné hlásenie | Servisná požiadavka alebo iný podporovaný vstup podľa procesu | Zákaznícky prípad a komunikačné kanály |
| 📋 Realizácia | Klasická PM/CS zákazka | Service order, confirmation a príslušné integračné dokumenty | Orchestrácia prípadu, prepojenie na servisné procesy |
| 🖥️ Rozhranie | SAP GUI | SAP Fiori a ďalšie podporované rozhrania | Cloudové pracovné prostredie zákazníckej podpory |
| 💰 Finančný proces | Podľa CS/SD/FI/CO | Podľa Service a obchodno-účtovnej integrácie | Integruje sa na ERP, nenahrádza jeho účtovníctvo |

### 🌐 Moderný proces SAP S/4HANA Service

SAP Learning v časti o On-Premise a Cloud Private Edition opisuje typický servis u zákazníka, ktorý môže zahŕňať servisnú požiadavku, cenovú ponuku, objednávku služby, potvrdenie výkonov a vyúčtovanie. Pri fakturácii sa podľa scenára využíva billing document request a následný fakturačný doklad. Nie každý dokument je povinný pre každý scenár. V Public Edition sa pre Service Order Management and Monitoring používa príslušný proces a roly, napríklad aplikácia **Manage Service Orders**. Dostupnosť ďalších aplikácií a funkcií podľa edície a verzie overte v SAP Fiori Apps Reference Library [6].

```mermaid
flowchart TD
    R["☎️ Service Request"] --> Q["📄 Service Quotation podľa potreby"]
    Q --> O["📋 Service Order"]
    R -.-> O
    O --> C["📝 Service Confirmation"]
    C --> B["💶 Billing Document Request"]
    B --> I["🧾 Billing Document"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class R,Q,O,C normal;
    class B,I success;
```

Zmluvné služby, interný servis, externé obstarávanie a zložité servisné projekty majú vlastné varianty. Napríklad pri pevnej cene sa interná spotreba práce môže odlišovať od množstva, ktoré bolo obchodne dohodnuté. V režime podľa skutočného času a materiálu sa význam potvrdených a účtovateľných údajov mení. Obe situácie preto potrebujú odlišné testy.

SAP Service Cloud je samostatné CRM riešenie z rodiny SAP Customer Experience, orientované na zákaznícku podporu, vybavovanie prípadov, vedomostnú základňu a integrácie. SAP Field Service Management je ďalšie súvisiace riešenie pre plánovanie a nasadzovanie pracovníkov v teréne. Ani jeden názov nie je synonymom klasického ECC CS, a samotný cloudový účet neznamená licenciu na všetky produkty. [SAP Service Cloud](https://www.sap.com/products/crm/service-cloud.html) a [SAP Learning - Integration with Field Service Management](https://learning.sap.com/courses/implementing-additional-topics-for-service-processes-in-sap-s4hana-cloud-public-edition-service/explaining-the-integration-between-sap-s-4hana-cloud-public-edition-service-and-sap-field-service-management_dc38c915-6c25-4a8d-9b86-a5cbe0e2a100).

## 🔗 Integrácia s ďalšími modulmi

| Modul | Čo poskytuje servisu | Riziko nesprávnej integrácie |
|---|---|---|
| 🔧 [SAP PM](../SAP_PM_Plant_Maintenance/SAP_PM_Plant_Maintenance.md) | Technické objekty, operácie a plánovanie práce v klasickom CS | Nesprávne zariadenie alebo chýbajúca história |
| 📦 [SAP MM](../SAP_MM_Materials_Management/SAP_MM_Materials_Management.md) | Nákup dielov, externých služieb a materiálové doklady | Neoprávnená alebo duplicitná spotreba |
| 🛒 [SAP SD](../SAP_SD_Sales_and_Distribution/SAP_SD_Sales_and_Distribution.md) | Obchodné spracovanie a fakturácia | Nesprávny partner, cena alebo rozsah služby |
| 💰 [SAP FI](../SAP_FI_Financial_Accounting/SAP_FI_Financial_Accounting.md) | Účtovné zápisy a pohľadávky podľa procesu | Chybný účtovný doklad |
| 📊 [SAP CO](../SAP_CO_Controlling/SAP_CO_Controlling.md) | Interné náklady, vyúčtovanie a odchýlky | Skreslená rentabilita zákazky |
| 🏬 [SAP WM](../SAP_WM_Warehouse_Management/SAP_WM_Warehouse_Management.md) | Fyzický pohyb a vychystanie materiálu podľa nasadenia | Rozdiel medzi evidovaným a fyzickým stavom |

Konzultant musí overiť proces ako celok. Napríklad úspešné uloženie potvrdenia práce ešte nepotvrdzuje, že sa správne zaúčtovali náklady, že faktúra odkazuje na správneho partnera alebo že skladové doklady odrážajú fyzický výdaj. Pri akceptačnom teste sa sledujú všetky relevantné dokumenty, ich stavy, priradenia a sumy.

## 👩‍💻 Kto je a čo robí SAP CS konzultant

SAP CS konzultant prepája potreby servisu, zákazníckej podpory, plánovačov, obchodníkov, účtovníkov, skladníkov a technikov. Nestačí ovládať iba transakcie: konzultant musí porozumieť tomu, kto je zodpovedný za jednotlivé rozhodnutia, ako sa odovzdávajú údaje a podľa čoho sa hodnotí úspech servisného procesu.

### 📝 Typické zodpovednosti

1. **Analýza:** mapovanie existujúcich postupov od hlásenia cez zákazku až po fakturáciu a uzavretie.
2. **Návrh procesu:** varianty pre záručné zásahy, jednorazové platené opravy a zmluvný servis.
3. **Konfigurácia:** druhy hlásení a zákaziek, partneri, statusy, nákladové a obchodné priradenia podľa konkrétnej edície.
4. **Kmeňové dáta:** kontrola kvality údajov o zákazníkoch, technických objektoch, dieloch, zárukách a zmluvách.
5. **Integrácie:** koordinácia s kolegami PM, SD, MM, FI a CO; určenie zodpovednosti za prenos údajov.
6. **Testovanie:** funkčné, negatívne a hraničné prípady, záznam očakávaného a skutočného výsledku.
7. **Migrácia:** mapovanie ECC objektov, posúdenie otvorených servisných prípadov a historických údajov.
8. **Školenie a podpora:** dokumentácia rolí, návody pre používateľov a riešenie incidentov po nasadení.

V projektoch S/4HANA konzultant posúdi dostupnosť moderných servisných funkcií, migračnú stratégiu a príslušné dokumenty. Pri konverzii nemožno vyhlásiť, že všetky staré funkcie automaticky existujú v novej edícii. Na identifikáciu relevantných zmien sa používajú oficiálne materiály SAP pre zvolený systém a konkrétne vydanie.

## 🧪 Praktický SAP CS lab

Nasledujú **testovacie dáta na výučbu**, nie skutočné zákaznícke údaje. Výpočty je možné precvičiť v tabuľkovom procesore. Ak máte autorizovaný školský SAP systém, overte existenciu objektov a dostupnosť transakcií pre svoju rolu. Nepoužívajte produkčné zákazky, zákaznícke dáta ani neodsúhlasené účtovné zápisy.

### ☎️ Cvičenie 1 - Servisné hlásenie a klasifikácia

| Pole | Testovací údaj |
|---|---|
| Partner | TST-C001 |
| Equipment | TST-E001 |
| Sériové číslo | SN-TST-001 |
| Dátum a čas prijatia | 9:15 |
| Prejav | Čerpadlo nepravidelne zastavuje |
| Dopad | Časť výrobného procesu je obmedzená |
| Príčina | Nepotvrdená |

**Zadanie:** pripravte podklady pre IW51. Odlíšte prejav, dopad a nepotvrdenú príčinu. Navrhnite ďalší krok podľa pravidiel priority.

**Kontrola výsledku:** hlásenie obsahuje jednoznačný technický objekt a partnera, čas, vecný opis a dopad. Neuvádza domnienku ako preukázanú príčinu. Hlásenie samo nepredstavuje vykonaný servis. Prioritu treba určiť podľa interných pravidiel, nie vymysleného kódu.

### 🧰 Cvičenie 2 - Plánovanie servisnej zákazky

| Položka | Množstvo | Jednotkový interný náklad |
|---|---:|---:|
| Diagnostika | 1,5 h | 40 €/h |
| Servisná práca | 2 h | 40 €/h |
| Tesnenie TST-SEAL | 1 ks | 55 € |
| Cestovanie | 1 | 25 € |

**Zadanie:** pripravte plán zákazky IW31 so samostatnými operáciami, potrebnými zdrojmi a plánovanými nákladmi. Zaznamenajte kontrolu dostupnosti náhradného dielu a servisného pracovníka.

**Kontrola výsledku:** plánovaný interný náklad je 60 + 80 + 55 + 25 = 220 €. Bez potvrdenia výkonu a príslušných dokladov nejde o skutočné náklady. Výpočet neobsahuje réžiu, DPH ani iné komponenty ocenenia.

### 🛡️ Cvičenie 3 - Posúdenie rozsahu záruky

| Služba | Náklad | Predbežný rozsah záruky podľa zadania |
|---|---:|---|
| Diagnostika | 60 € | Krytá |
| Oprava | 80 € | Krytá len pri uznanom nároku |
| Tesnenie | 55 € | Pokrytie treba preveriť |
| Cestovanie | 25 € | Nekryté |

**Zadanie:** vytvorte rozhodovaciu tabuľku, oddeľte interný náklad od sumy fakturovateľnej zákazníkovi a určite, aké podklady chýbajú k schváleniu.

**Kontrola výsledku:** interný náklad zostáva 220 € bez ohľadu na rozdelenie fakturovateľnej sumy. Pokiaľ nie je potvrdený nárok ani pokrytie tesnenia, nemožno určiť konečnú faktúru. Cestovanie môže byť fakturovateľné iba podľa platných obchodných podmienok, nie automaticky internou sadzbou.

### 💶 Cvičenie 4 - Plán, skutočnosť a obchodná cena

Skutočný výkon trval 4 h pri internom náklade 40 €/h. Použil sa jeden diel v internom ocenení 55 € a cestovanie 25 €. Dohodnutá predajná sadzba práce je 75 €/h, predajná cena dielu 90 € a schválená cena dopravy 40 €.

**Zadanie:** vypočítajte interné skutočné náklady, odchýlku oproti cvičeniu 2, tržbu pri plnej fakturovateľnosti a jednoduchú maržu pred réžiou a daňou.

**Kontrola výsledku:** náklad 4 × 40 + 55 + 25 = 240 €; odchýlka +20 €. Výnos 4 × 75 + 90 + 40 = 430 €. Rozdiel výnosu a modelového nákladu 190 €, približne 44,2 % z výnosu. Ak ide o pevne dohodnutú cenu 380 €, pri nezmenenom internom náklade je rozdiel 140 €. Nejde o výpočet všetkých účtovných pravidiel SAP.

### 📋 Cvičenie 5 - Kontrola existujúcej servisnej zákazky

| Údaj | Očakávaná hodnota |
|---|---|
| Zákazka | TST-SO01 |
| Referenčné hlásenie | TST-N01 |
| Equipment | TST-E001 |
| Plánovaný náklad | 220 € |
| Skutočný modelový náklad | 240 € |
| Stav | Zásah potvrdený, finančná kontrola prebieha |

**Zadanie:** navrhnite kontrolný postup pre zobrazenie zákazky IW33 v školskom systéme. Overte v rámci oprávnení objekt, väzbu na hlásenie, operácie a stav. Zaznamenajte, ktoré údaje treba verifikovať aj v samostatných dokladoch integrácie.

**Kontrola výsledku:** servisná zákazka môže byť technicky dokončená, pričom náklady alebo fakturačný proces ešte čakajú na spracovanie. Porovnajte stav operácií a materiálový doklad; osobitne overte faktúru a účtovný doklad v príslušnom procese. Neprideľujte stav uzavretia bez povolenia.

### ⏱️ Cvičenie 6 - SLA a odchýlky

Servisná zmluva v testovacom modeli stanovuje prvú reakciu do 2 pracovných hodín. Pracovné okno je pondelok až piatok od 08:00 do 16:00. Požiadavka prišla v piatok o 15:30; reakcia bola v pondelok o 09:00. Nepredpokladajte žiadny sviatok.

**Zadanie:** vypočítajte čas reakcie podľa pracovného kalendára. Uveďte, či bol limit splnený a čo treba zdokumentovať.

**Kontrola výsledku:** v piatok 30 minút, v pondelok 60 minút, spolu 90 minút. Limit dvoch pracovných hodín je splnený. Ak by zmluva počítala kalendárny čas, výsledok by bol odlišný. V skutočnom systéme treba overiť kalendár, časové pásmo a pravidlá počítania SLA.

### 🔁 Cvičenie 7 - Prechod z ECC na S/4HANA Service

Firma používa servisné hlásenia, klasické zákazky, potvrdenia práce, diely a väzbu na fakturáciu. Chce implementovať S/4HANA Service v novom schválenom prostredí.

**Zadanie:** zostavte mapu súčasných podnikových požiadaviek k moderným objektom, rozlíšte technické a obchodné údaje, navrhnite päť akceptačných testov a popíšte prístup k otvoreným dokladom.

**Kontrola výsledku:** mapovanie zahŕňa pôvod požiadavky, zákazku, potvrdenie, logistiku dielov, fakturáciu a finančnú kontrolu. Testy zahŕňajú štandardnú službu, chýbajúci diel, záruku, pevnú cenu a storno podľa podporovaného procesu. Konkrétne migračné nástroje a dostupnosť sa overujú pre vybranú edíciu a verziu. Nezamieňajte klasické transakcie IW51 a IW31 za univerzálne príkazy moderného Service.

## ✅ Kontrolný zoznam pred realizáciou

- [ ] Rozlišujem SAP ECC CS, SAP S/4HANA Service a SAP Service Cloud.
- [ ] Rozumiem rozdielu medzi hlásením a servisnou zákazkou.
- [ ] Overil som partnera, referenčný objekt, sériové číslo a servisné podmienky.
- [ ] Rozlišujem plánované a skutočné náklady, rezerváciu a výdaj materiálu.
- [ ] Poznám rozdiel medzi zárukou, pevnou cenou a fakturáciou času a materiálu.
- [ ] Viem nájsť relevantné transakcie a aplikácie podľa verzie a roly.
- [ ] Overujem funkčnosť integrácie pred uzatvorením servisného prípadu.
- [ ] Pracujem len so schváleným testovacím prostredím a testovacími údajmi.

## 🖼️ Autentické obrazovky SAP Fiori - súčasný SAP S/4HANA Service

Tieto snímky sú overené autentické obrazovky z oficiálnych verejných lekcií SAP Learning pre **SAP S/4HANA Cloud Public Edition, Service**. Nevydávame ich za obrazovky klasického SAP ECC CS alebo za náhradu konkrétnej ECC transakcie. Umožňujú porovnať súčasné servisné rozhranie s klasickým procesom popísaným v tomto dokumente. Snímky sú vložené z oficiálneho zdroja bez akejkoľvek úpravy na výlučne vzdelávacie účely.

### Manage Service Orders - Transaction History

![Manage Service Orders - Transaction History - autentická snímka zo SAP Learning](https://learning.sap.com/service/media/topic/e27c2382-1d05-4488-bc4a-a3d462d02925/S4C25_2608_en-US_media/S4C25_2608_en-US_images/S4C25_U3_L3_SCR_02.png)

Výuková snímka ukazuje históriu servisnej zákazky s nadväzujúcou požiadavkou na nákup, nákupnou objednávkou a materiálovým pohybom.

[Oficiálny zdroj SAP Learning - Using SAP Fiori Apps to Procure Materials for Service Orders](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-service-management/using-sap-fiori-apps-to-procure-material-for-service-orders_a975b4bb-ede4-4929-b802-b4b983165921), časť venovaná servisnej zákazke a nákupnému procesu.

### Service Confirmations - Price Details

![Service Confirmations - Price Details - autentická snímka zo SAP Learning](https://learning.sap.com/service/media/topic/e27c2382-1d05-4488-bc4a-a3d462d02925/S4C25_2608_en-US_media/S4C25_2608_en-US_images/S4C25_U3_L3_SCR_08.png)

Na obrazovke potvrdenia servisu je viditeľný detail cenovej podmienky a jej spracovanie v rámci servisnej položky.

[Oficiálny zdroj SAP Learning - Using SAP Fiori Apps to Procure Materials for Service Orders](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-service-management/using-sap-fiori-apps-to-procure-material-for-service-orders_a975b4bb-ede4-4929-b802-b4b983165921), časť **Integration with Service Order Confirmations**.

© 2026 SAP SE or an SAP affiliate company. All rights reserved. Snímky sú z oficiálnych vzdelávacích materiálov SAP Learning, komentár je nezávislý a nevyjadruje partnerstvo ani schválenie zo strany SAP. SAP, SAP ERP, SAP S/4HANA, SAP HANA, SAP Business Suite, SAP Fiori a SAP GUI sú označenia SAP SE alebo jeho pridružených spoločností.

[Podmienky použitia snímok a autorských materiálov SAP](https://www.sap.com/about/legal/copyright.html)

## 📚 Oficiálne zdroje

1. [SAP Help - Service Notification (klasické PM/CS)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f340785101c548c9beeda9284efd18a0/1286c1536ca9b54ce10000000a174cb4.html)
2. [SAP Help ERP - Trigger Warranty Claim Processing from Service Notification, IW51](https://help.sap.com/docs/SAP_ERP/cfff13ea14f3430488af41bbc02dbb69/80e7c353b677b44ce10000000a174cb4.html)
3. [SAP Help - Operation Account Assignment, IW31/IW32/IW33](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/09d5264e467d4491a82a32335a52e45f/9bb499bb5d794b35b23d438eb28d7079.html)
4. [SAP Help ERP - Display Maintenance Order - Transaction, IW33](https://help.sap.com/docs/SAP_ERP/7732262d25a44fa3bfc1b67cb7f2640e/28d6b65334e6b54ce10000000a174cb4.html)
5. [SAP Learning - Executing a Service Management Process Using SAP S/4HANA or SAP S/4HANA Cloud Private Edition](https://learning.sap.com/courses/discovering-sap-s-4hana-service/executing-a-service-management-process-using-sap-s-4hana-or-sap-s-4hana-cloud-private-edition_c3db79cc-cfbf-482a-a3e4-fffe49358ed9)
6. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)
7. [SAP Learning - Introducing Service Order Management and Monitoring (Public Edition)](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-service-management/introducing-service-order-management-and-monitoring_c75846f1-6c1c-4ae4-b1a7-12f560575119)
8. [SAP Learning - Creating Service Orders and Service Confirmations (Public Edition)](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-service-management/creating-service-orders-and-service-confirmations_d9a942ce-e887-4c86-9c5b-b955255b15ba)
9. [SAP Learning - Working with Service Requests](https://learning.sap.com/courses/identifying-business-processes-in-sap-s4hana-service/working-with-service-requests_c8ea658b-b282-458f-a6e6-6d6d7b868378)
10. [SAP Learning - Working with Service Orders](https://learning.sap.com/courses/identifying-business-processes-in-sap-s4hana-service/working-with-service-orders_ca01ad8a-bc6e-4b58-a10a-a937efdb2ed7)
11. [SAP - Service Cloud, prehľad produktu](https://www.sap.com/products/crm/service-cloud.html)
12. [SAP Learning - S/4HANA Service, integrácia so SAP Field Service Management](https://learning.sap.com/courses/implementing-additional-topics-for-service-processes-in-sap-s4hana-cloud-public-edition-service/explaining-the-integration-between-sap-s-4hana-cloud-public-edition-service-and-sap-field-service-management_dc38c915-6c25-4a8d-9b86-a5cbe0e2a100)

## 📖 Odporúčaná odborná literatúra

1. [Introducing SAP S/4HANA Service](https://www.sap-press.com/introducing-sap-s4hana-service_5332/) - Noboru Ota. Úvod do oblasti S/4HANA Service, kmeňových dát a procesov.
2. [SAP S/4HANA Service](https://www.sap-press.com/sap-s4hana-service_6324/) - Nicolai Geier, Martin Lenz, Yang Li, Noboru Ota, Gert Tackaert. Konfigurácia moderných servisných procesov, logistika a integrácie.
3. [Configuring Plant Maintenance in SAP S/4HANA](https://www.sap-press.com/configuring-plant-maintenance-in-sap-s4hana_5900/) - Karl Liebstückel. Súvisiace technické procesy a konfigurácia údržby; nejde o úplnú príručku klasického CS.
4. [SAP Transaction Codes: Your Quick Reference to Transactions in SAP ERP](https://www.sap-press.com/sap-transaction-codes_4070/) - Venki Krishnamoorthy, Martin Murray, Norman Reynolds, Peter Teesdale. Klasické transakčné kódy SAP ERP (ECC).
5. [Using SAP ERP: An Introduction for Beginners and Business Users](https://www.sap-press.com/using-sap-erp_4155/) - Olaf Schulz. Základy používania ERP a súvisiacich podnikových procesov.

Odkazy na literatúru vedú na stránky vydavateľstva SAP PRESS; ide o platené odborné knihy.

[Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [Naspäť na prehľad modulov](../README.md)

SAP a SAP S/4HANA sú označenia SAP SE. Tento materiál je nezávislý výukový podklad, nie oficiálny návod ani certifikačný materiál SAP. Cvičenia a výpočty používajú modelové testovacie dáta; nepredstavujú výstup živého SAP systému.
