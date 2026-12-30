# 🧪 SAP CS - Customer Service: Praktické cvičenia

Praktický pracovný zošit k modulu **SAP CS (Customer Service)** pre začiatočníkov aj študentov, ktorí si chcú precvičiť servisné požiadavky, zákaznícka podpora a spracovanie servisných zákaziek. Nadväzuje na [hlavný materiál SAP CS](SAP_CS_Customer_Service.md) a ponúka praktické úlohy od orientácie po integrovaný podnikový prípad.

Klasické SAP CS (Customer Service) v SAP ERP/ECC využíva servisné hlásenia a servisné zákazky. V prostredí SAP S/4HANA sa dostupnosť klasických funkcií líši podľa edície a verzie; SAP S/4HANA Service používa samostatné servisné objednávky a potvrdenia. SAP Service Cloud je riešenie CRM služieb, nie nový názov transakcie SAP CS. Cvičenia rozlišujú tieto prostredia a nepredpokladajú prístup k zapisovateľnému systému.

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/) | [⬅️ SAP Moduly Lab](../README.md)

> [!IMPORTANT]
> Všetky hodnoty sú testovacie. Prístup do ERP, transakcie, aplikácie a funkcie závisia od edície, verzie, konfigurácie a pridelených oprávnení. Zápisy vykonávajte iba v schválenom výučbovom systéme a s pridelenými údajmi a oprávneniami po súhlase lektora. Nikdy nie v produkcii. SAP účet sám o sebe nezabezpečuje prístup do ECC. Tento repozitár neposkytuje heslá, licencie ani ERP server.

## 🧭 Ako pracovať s cvičeniami

| Režim | Čo robíte |
|---|---|
| 🟢 Zobrazenie | Prezeráte existujúce povolené testovacie dáta bez zmien. |
| 🟠 Simulácia | Výpočet na papieri alebo v tabuľkovom procesore, cvičná obrazovka, SAP Tutor alebo riadená simulácia. |
| 🔵 Testovací zápis | Vykonáte zmenu len v pridelenom neprodukčnom klientovi po súhlase lektora; inak riešite scenár offline. |

**Odovzdanie:** Pri každej úlohe zaznamenajte transakciu alebo aplikáciu (ak je relevantná), testovacie vstupy, zistený výsledok a prípadnú odchýlku. Ak pracujete v simulácii, uveďte to. Snímky obrazovky nesmú obsahovať heslá, prihlasovacie údaje, zákaznícke dáta ani dôverné identifikátory. Nevykonávajte zápis len preto, aby ste dosiahli očakávaný výstup v príručke.

## 📋 Spoločné testovacie dáta

| Prvok | Testovacia hodnota |
| --- | --- |
| Zákazník / partner | TST-C01 |
| Servisované zariadenie | TST-E001, sériové číslo TST-S001 |
| Závod / sklad | 1100 / 1000 |
| Výrobok | FG-100 (bicykel, prepojenie s SAP PP) |
| Symptóm | Neúspešná funkčná kontrola po dodaní |
| Pracovné náklady | 40 €/h |
| Diel / náklad | TST-D01 / 45 € |
| Externá služba | 70 € |
| Kalkulačné ceny pre zákazníka | 70 €/h, 65 €/diel |
| Servisné hodiny | Pondelok až piatok 08:00-17:00, bez sviatkov v simulácii |

## I. 🧭 Orientácia a servisné údaje

### 🖥️ Cvičenie 1 - Orientácia v klasickom SAP CS a SAP S/4HANA Service

**Cieľ:** Rozlíšiť klasické zákazky CS od servisných objednávok S/4HANA.

**Predpoklady:** 🟢 Zobrazenie alebo 🟠 simulácia; základy SAP GUI podľa [SAP PP cvičení](../SAP_PP_Production_Planning/SAP_PP_Production_Planning_Cvicenia.md).

1. Rozlíšte SAP GUI a SAP Fiori podľa používaného systému.
2. V klasickom SAP vyhľadajte transakciu `IW33` (zobrazenie zákazky) a použite iba číslo poskytnuté lektorom.
3. V S/4HANA Service vyhľadajte funkciu správy servisných objednávok, ak ju oprávnenia a edícia ponúkajú.
4. V simulácii vypíšte rozdiely medzi zákazkami.

**Očakávaný výstup:** Zoznam dvoch odlišných procesov a správna voľba zobrazenia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

`IW33` zobrazuje zákazku klasického PM/CS; servisná objednávka S/4HANA Service je iný obchodný doklad. Absencia aplikácie neznamená chybnú registráciu.

</details>

### 👥 Cvičenie 2 - Partneri a identifikácia servisovaného objektu

**Cieľ:** Priradiť zákazníka, príjemcu služby, platiteľa a identifikátor objektu.

**Predpoklady:** 🟠 Simulácia; údaje z tabuľky.

1. Zapíšte zákazníka TST-C01, zariadenie TST-E001 a sériové číslo TST-S001.
2. Priraďte príjemcu služby TST-C02 a platiteľa TST-C03.
3. Určte, podľa čoho overíte, že zásah patrí k správnemu fyzickému objektu.

**Očakávaný výstup:** Jednoznačná identifikácia objektu a tri rozlíšené role.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Zákazník TST-C01 objednáva, príjemca TST-C02 prijíma službu, platiteľ TST-C03 hradí faktúru iba podľa platného nastavenia partnerov. Porovnajte zariadenie a sériové číslo, nie len názov.

</details>

### 📝 Cvičenie 3 - Servisné hlásenie od zákazníka

**Cieľ:** Oddeliť pozorovaný symptóm od neoverenej príčiny.

**Predpoklady:** 🟠 Simulácia; 🔵 zápis `IW51` len v autorizovanom výučbovom klientovi a s typom hlásenia určeným lektorom.

1. Pripravte predmet hlásenia: Neúspešná funkčná kontrola po dodaní.
2. Doplňte testovacieho zákazníka, objekt, kontakt, čas prijatia a opis prejavu.
3. Príčinu nechajte ako neoverenú, prioritu určte podľa dohodnutých kritérií.
4. V povolenom klientovi až po kontrole lektora môžete založiť hlásenie v `IW51`.

**Očakávaný výstup:** Vyplnený návrh servisného hlásenia bez vymyslenej diagnózy.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Správny záznam dokumentuje pozorovanie a jeho dopad. Kód príčiny sa doplní až po diagnostike. Číslo dokladu nevymýšľajte.

</details>

### ⏱️ Cvičenie 4 - Výpočet reakčného SLA

**Cieľ:** Vyhodnotiť reakčný čas v pracovnom kalendári.

**Predpoklady:** 🟠 Simulácia; bez sviatkov.

1. Požiadavka je prijatá v piatok o 15:30.
2. Prvá reakcia je v pondelok o 09:30.
3. Započítajte iba čas v servisných hodinách 08:00-17:00.
4. Porovnajte čas s limitom 3 pracovné hodiny.

**Očakávaný výstup:** Reakcia za 3 pracovné hodiny, limit splnený presne.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Piatok 1,5 h + pondelok 1,5 h = 3 h. Nezamieňajte reakčný čas s časom vyriešenia.

</details>

### 🛡️ Cvičenie 5 - Posúdenie záručného nároku

**Cieľ:** Overiť podmienky záruky pred cenovým rozhodnutím.

**Predpoklady:** 🟠 Simulácia; testovacia zmluva.

1. Zaznamenajte dátum začiatku záruky 15.1.2026 a koniec 14.1.2027.
2. Požiadavka prišla 20.12.2026.
3. Záruka kryje výrobnú chybu, nie bežné opotrebenie.
4. Určte výsledok podľa dátumu a chýbajúcich dôkazov.

**Očakávaný výstup:** Časová podmienka je splnená, vecná oprávnenosť zatiaľ nepotvrdená.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

20.12.2026 leží v období krytia. Najprv overte identitu objektu, doklad záruky a rozsah krytia. Záruka sa nesmie automaticky zameniť za bezplatný servis.

</details>

## II. 🔧 Plánovanie a realizácia servisnej zákazky

### 🧭 Cvičenie 6 - Klasifikácia servisnej požiadavky

**Cieľ:** Rozhodnúť o ďalšom postupe podľa dopadu a rozsahu.

**Predpoklady:** 🟠 Simulácia; žiadny fyzický zásah.

1. Roztrieďte tri prípady: otázka k návodu, nedostupnosť zariadenia, opakovaná reklamácia.
2. Určte, ktoré prípady sa dajú vyriešiť informovaním, ktoré vyžadujú technickú diagnostiku a ktoré eskaláciu.
3. Pri neistote nechajte technické rozhodnutie na kvalifikovanú osobu.

**Očakávaný výstup:** Tri kategórie a dôvod eskalácie.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Otázka k návodu smeruje na podporu; nedostupnosť na odbornú diagnostiku; opakovaná reklamácia vyžaduje analýzu histórie a eskaláciu. Nedávajte neoverené opravárenské pokyny.

</details>

### 📋 Cvičenie 7 - Plánovaná servisná zákazka

**Cieľ:** Zostaviť kalkuláciu práce a dielov.

**Predpoklady:** 🟠 Simulácia; 🔵 `IW31` len v autorizovanom klasickom CS/PM výučbovom klientovi s typom zákazky určeným lektorom.

1. Navrhnite tri hodiny práce po 40 €.
2. Pridajte dva diely po 45 € a externú službu za 70 €.
3. Vypočítajte plánovaný náklad.
4. Priraďte servisné hlásenie a zodpovednú rolu.

**Očakávaný výstup:** Plánovaný náklad 280 €.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

3 × 40 + 2 × 45 + 70 = 280 €. V klasickom SAP jedna transakcia môže slúžiť rôznym typom zákaziek PM/CS; typ závisí od konfigurácie.

</details>

### 🔎 Cvičenie 8 - Kontrola existujúcej servisnej zákazky

**Cieľ:** Skontrolovať údaje zákazky bez zmeny.

**Predpoklady:** 🟢 Zobrazenie `IW33`; 🟠 simulácia, ak nemáte vhodnú zákazku.

1. Otvorte lektorom pridelenú zákazku v `IW33`.
2. Skontrolujte typ, objekt, stav, plánované operácie, materiál a termín.
3. Porovnajte dostupné údaje s plánom 280 €.
4. Zaznamenajte len povolené anonymizované informácie.

**Očakávaný výstup:** Kontrolná tabuľka plánovaných operácií a nákladov.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Zobrazenie potvrdzuje evidované údaje, nie vykonanie zásahu. Chýbajúce polia označte ako nedostupné.

</details>

### 📅 Cvičenie 9 - Kapacita servisného technika

**Cieľ:** Naplánovať zákazky pri obmedzenej kapacite.

**Predpoklady:** 🟠 Simulácia; kapacita 6 h.

1. Tri zákazky vyžadujú 2 h, 3 h a 2 h.
2. Prvé dve majú vyššiu prioritu.
3. Vypočítajte celkový dopyt a zvyšok kapacity po prvej a druhej zákazke.
4. Navrhnite realistický presun tretej zákazky.

**Očakávaný výstup:** Dopyt 7 h, deficit 1 h; po prvých dvoch zákazkách ostáva 1 h.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

2 + 3 + 2 = 7 h. Celú tretiu zákazku presuňte alebo oprávnene rozdeľte podľa podmienok práce. Nie je prípustné automaticky sľúbiť termín.

</details>

### 📦 Cvičenie 10 - Dostupnosť náhradných dielov

**Cieľ:** Zohľadniť už rezervované množstvá.

**Predpoklady:** 🟠 Simulácia; prepojenie na SAP MM.

1. Sklad 1000 má 5 kusov TST-D01.
2. Iné rezervácie požadujú 4 kusy.
3. Servisná zákazka potrebuje 2 kusy.
4. Vypočítajte dostupné množstvo a deficit.

**Očakávaný výstup:** Dostupný je 1 kus, deficit je 1 kus.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

5 - 4 = 1; potreba 2 - 1 = 1. Hrubý fyzický stav nie je totožný s dostupnosťou; v SAP závisí kontrola dostupnosti od konfigurácie.

</details>

### 🧾 Cvičenie 11 - Potvrdenie výkonu a skutočný náklad

**Cieľ:** Vyhodnotiť odchýlku plánu a skutočnosti.

**Predpoklady:** 🟠 Simulácia.

1. Zaznamenajte štyri skutočné hodiny po 40 €, dva spotrebované diely po 45 € a externú službu 70 €.
2. Vypočítajte skutočný náklad, rozdiel od 280 € a percentuálnu odchýlku.
3. Určte pravdepodobný zdroj odchýlky z dostupných údajov.

**Očakávaný výstup:** Skutočné náklady 320 €, odchýlka +40 € a +14,29 %.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

4 × 40 + 2 × 45 + 70 = 320; 40 / 280 × 100 = 14,29 %. Rozdiel tvorí hodina práce navyše. Potvrdenie práce neznamená automaticky fakturáciu.

</details>

## III. 💶 Fakturácia, uzatvorenie a kontrola

### 💶 Cvičenie 12 - Fakturovateľný výkon a marža

**Cieľ:** Oddeliť náklady od sadzieb zákazníkovi.

**Predpoklady:** 🟠 Simulácia; testovacie ceny.

1. Zmluva účtuje štyri hodiny po 70 € a dva diely po 65 €.
2. Externý náklad sa podľa testovacej zmluvy samostatne zákazníkovi neúčtuje.
3. Porovnajte vypočítanú cenu bez DPH s pevnou cenou 350 € a nákladom 320 €.

**Očakávaný výstup:** Cena podľa výkonu 410 €, príspevok 90 €; pevná cena 350 €, príspevok 30 €.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

4 × 70 + 2 × 65 = 410; 410 - 320 = 90; 350 - 320 = 30. Ide o zjednodušený príspevok bez ďalších režijných nákladov a DPH, nie univerzálne účtovné pravidlo.

</details>

### 🛡️ Cvičenie 13 - Čiastočné záručné krytie

**Cieľ:** Určiť fakturovateľný zostatok podľa testovacej zmluvy.

**Predpoklady:** 🟠 Simulácia; potvrdený nárok iba pre prácu.

1. Dohodnuté záručné krytie znáša všetky štyri hodiny práce.
2. Dva diely sa účtujú zákazníkovi po 65 €; externá služba sa samostatne nefakturuje.
3. Vypočítajte výnos od zákazníka a skutočné interné náklady.
4. Vysvetlite, prečo oprávnenosť záruky musí byť doložená.

**Očakávaný výstup:** Výnos od zákazníka 130 €, interný náklad 320 €.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

2 × 65 = 130; náklad zostáva 320 €. Rozdiel -190 € je zjednodušený pohľad pred prípadnou kompenzáciou záruky a ďalšími účtovnými pravidlami.

</details>

### 🔗 Cvičenie 14 - Dokladový tok servisného prípadu

**Cieľ:** Zostaviť sled dokladov a stavy kontroly.

**Predpoklady:** 🟠 Simulácia.

1. Priraďte k hláseniu servisnú zákazku.
2. Doplňte plán/rezerváciu dielov, evidenciu ich výdaja, potvrdenie práce a príslušný fakturačný doklad, ak je fakturácia požadovaná.
3. Pri každom kroku zaznamenajte vlastníka a kontrolovateľný výstup.
4. Rozlíšte technické dokončenie a finančné vysporiadanie.

**Očakávaný výstup:** Jedna vysledovateľná reťaz dokladov a dve odlišné línie uzatvorenia.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

Hlásenie → zákazka → rezervácia/výdaj (ak sa použije) → potvrdenie → fakturačný proces podľa zmluvy. Technické uzatvorenie nie je automatickým finančným uzatvorením; konkrétny tok závisí od konfigurácie.

</details>

### 📊 Cvičenie 15 - Servisné KPI

**Cieľ:** Vypočítať úspešnosť prvého zásahu a splnenie SLA.

**Predpoklady:** 🟠 Simulácia.

1. Vyriešených bolo 10 prípadov; 7 bez ďalšieho zásahu.
2. Z 10 hodnotených prípadov splnilo reakčný SLA 8.
3. Vypočítajte oba ukazovatele a pomenujte obmedzenie malej vzorky.

**Očakávaný výstup:** First-time fix 70 %, reakčné SLA 80 %.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

7/10 × 100 = 70 %, 8/10 × 100 = 80 %. Porovnanie období vyžaduje jednotné pravidlá výpočtu a primeranú veľkosť vzorky.

</details>

### 🚲 Cvičenie 16 - Integrovaný prípad reklamácie výrobku FG-100

**Cieľ:** Prepojiť servisný prípad s výrobou, skladom a kvalitou.

**Predpoklady:** 🟠 Simulácia; testovacie dáta.

1. Zaevidujte symptóm pri FG-100 a identitu zákazníckeho objektu.
2. Priraďte servisné hlásenie, plán prác, potrebné diely a zodpovednosť.
3. Overte skladový deficit a odchýlku nákladov z predchádzajúcich cvičení.
4. Navrhnite odovzdanie potvrdenej výrobnej chyby kolegom z QM/PP; zákaznícky objekt nezamieňajte s výrobným strojom PM.

**Očakávaný výstup:** Reťaz CS, MM, QM, PP s výpočtami a jasnými rolami.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

CS eviduje zákaznícky servis; MM zabezpečuje diely; QM vyhodnotí nezhodu; PP posúdi výrobné nápravné opatrenie; PM rieši údržbu vlastného zariadenia, ak je potrebná. Nevytvárajte duplicitnú reklamáciu bez procesného dôvodu.

</details>

### 🧩 Cvičenie 17 - Porovnanie ECC CS, S/4HANA Service a SAP Service Cloud

**Cieľ:** Vybrať adekvátne rozhranie a nepoužívať klasické kódy naslepo.

**Predpoklady:** 🟠 Simulácia; oficiálne zdroje nižšie.

1. Priraďte klasické hlásenie `IW51` a zobrazenie zákazky `IW33` ku klasickému procesu CS/PM.
2. K servisnej objednávke S/4HANA Service priraďte servisnú objednávku, položky a potvrdenie služby.
3. K SAP Service Cloud priraďte zákaznícku podporu; presné prepojenie na ERP závisí od architektúry.
4. Vyhľadajte aplikáciu pre svoju edíciu v SAP Fiori Apps Reference Library.

**Očakávaný výstup:** Tri správne odlíšené prostredia a jedno rozhodnutie o postupe.

<details>
<summary>✅ Kontrolné otázky a riešenie</summary>

SAP Service Cloud nie je transakciou ani jednoduchou náhradou IW51. Názvy aplikácií a dostupnosť funkcií S/4HANA sa musia overiť pre konkrétnu edíciu, oprávnenia a release.

</details>

## ✅ Kontrolný zoznam pred odovzdaním

- [ ] Partneri a identita zariadenia sú jednoznačné; do zápisu vstupujú iba testovacie údaje.
- [ ] Symptóm nie je vydávaný za potvrdenú príčinu.
- [ ] SLA, plán, skutočný náklad, dostupnosť dielov a fakturovateľné položky majú správnu jednotku a výpočet.
- [ ] Záruka sa overuje podľa reálnych zmluvných podmienok; technické a finančné uzatvorenie sú odlíšené.
- [ ] Klasické transakcie a moderné servisné aplikácie sa nezamieňajú.

## 📚 Oficiálne zdroje SAP

1. [SAP ERP - Create Service Notification (IW51)](https://help.sap.com/docs/SAP_ERP/cfff13ea14f3430488af41bbc02dbb69/80e7c353b677b44ce10000000a174cb4.html)
2. [SAP S/4HANA - Customer Service and Plant Maintenance order types](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/09d5264e467d4491a82a32335a52e45f/9bb499bb5d794b35b23d438eb28d7079.html)
3. [SAP ERP - Display order (IW33)](https://help.sap.com/docs/SAP_ERP/7732262d25a44fa3bfc1b67cb7f2640e/28d6b65334e6b54ce10000000a174cb4.html)
4. [SAP ERP - Document Flow](https://help.sap.com/docs/SAP_ERP/8cf202ad62c04521b934c06b4a898efd/7f89b6531de6b64ce10000000a174cb4.html)
5. [SAP ERP - Resource-related billing](https://help.sap.com/docs/SAP_ERP/b4174aff4a234ed5be928a10c60997fb/4e18c353b677b44ce10000000a174cb4.html)
6. [SAP Learning - Service Management Process](https://learning.sap.com/courses/discovering-sap-s-4hana-service/executing-a-service-management-process-using-sap-s-4hana-or-sap-s-4hana-cloud-private-edition_c3db79cc-cfbf-482a-a3e4-fffe49358ed9)
7. [SAP Learning - Service Orders and Confirmations](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-service-management/creating-service-orders-and-service-confirmations_d9a942ce-e887-4c86-9c5b-b955255b15ba)
8. [SAP Service Cloud](https://www.sap.com/products/crm/service-cloud.html)
9. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

*Samostatný vzdelávací materiál. Uvedené výsledky výpočtov sú modelové a boli skontrolované offline; nie sú potvrdením vykonania transakcií v živom SAP systéme.*

[⬅️ SAP Moduly Lab](../README.md) | [Hlavný materiál SAP CS](SAP_CS_Customer_Service.md)
