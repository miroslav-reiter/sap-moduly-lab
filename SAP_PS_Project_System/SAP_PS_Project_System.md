# 🏗️ SAP PS - Project System

**SAP PS (Project System)** je funkčná oblasť SAP ERP (ECC) a SAP S/4HANA, ktorá slúži na štruktúrovanie, plánovanie, riadenie a vyhodnocovanie projektov prepojených s podnikovou logistikou a financiami. V SAP S/4HANA je Project System súčasťou širšej oblasti **Enterprise Portfolio and Project Management (EPPM)**.

📚 [SAP Learning - Project Management with SAP S/4HANA Project System](https://learning.sap.com/courses/exploring-logistics-projects-in-sap-s-4hana/describing-project-management-with-sap-s-4hana-project-system-2)

## 📌 Na čo sa používa SAP PS

- 🗂️ Hierarchická štruktúra projektu (Work Breakdown Structure, WBS)
- 📅 Plánovanie činností, termínov, závislostí a míľnikov
- 👷 Plánovanie zdrojov, kapacít a materiálov
- 💰 Plánovanie nákladov, rozpočtu, záväzkov a skutočných nákladov
- 📦 Integrácia obstarávania a výroby s projektom
- 📈 Sledovanie priebehu, odchýlok a čerpania rozpočtu
- 🧾 Vyúčtovanie projektových nákladov podľa schválených pravidiel

## 🧭 Typické projektové scenáre

| Scenár | Účel | Príklad |
|---|---|---|
| 🏗️ Investičný projekt | Vytvorenie alebo modernizácia aktíva | Nová výrobná linka |
| 🛒 Zákaznícky projekt | Realizácia záväzkov zákazníkovi | Výroba na objednávku |
| 🏢 Interný projekt | Sledovanie a riadenie interných nákladov | Zavedenie nového systému |
| 🧑‍🔬 Vývojový projekt | Riadenie pracovných balíkov a zdrojov | Vývoj prototypu |

Druhy projektov majú rôzne finančné a účtovné pravidlá. Pri investičnom projekte sa vyhodnocuje napríklad kapitalizácia a majetok v obstaraní podľa účtovných pravidiel. Nie každý náklad projektu sa smie kapitalizovať.

## 🏢 Organizačná štruktúra a projektové objekty

| Objekt | Význam | Testovací príklad |
|---|---|---|
| 🏢 Company Code | Účtovná jednotka | 1000 |
| 📊 Controlling Area | Oblasť controllingu | A100 |
| 🏭 Plant | Logistická jednotka projektu | 1100 |
| 🧭 Project Profile | Prednastavenie pravidiel spracovania projektu | TST-PROF |
| 📁 Project Definition | Identifikačné a spoločné údaje projektu | TST-PRJ |
| 🗂️ WBS Element | Hierarchický riadiaci a controllingový objekt | TST-PRJ.02 |
| 🔗 Network | Sieť vzájomne závislých činností | TST-NET |
| ⚙️ Activity | Operácia siete s trvaním, zdrojmi a nákladmi | 0010 Analýza |
| 🏁 Milestone | Kontrolný bod projektu | Schválený návrh |

WBS odpovedá na otázku, **z akých pracovných balíkov alebo častí sa projekt skladá**. Network odpovedá na otázku, **v akom poradí a s akými závislosťami sa činnosti vykonajú**. Projekt môže byť podľa potreby štruktúrovaný iba pomocou WBS, siete alebo kombinácie oboch. Priradenie činností k WBS umožňuje zoskupovať relevantné náklady a termíny.

```mermaid
flowchart TD
    A["📁 TST-PRJ"] --> B["🗂️ 01 Návrh"]
    A --> C["🗂️ 02 Realizácia"]
    A --> D["🗂️ 03 Odovzdanie"]
    B -.-> E["⚙️ 0010 Analýza"]
    C -.-> F["⚙️ 0020 Implementácia"]
    D -.-> G["⚙️ 0030 Kontrola"]
    E --> F
    F --> G
    G --> M["🏁 Odovzdanie"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef tasks fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    classDef done fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class A,B,C,D normal;
    class E,F,G tasks;
    class M done;
```

📚 [SAP Learning - Project Structures](https://learning.sap.com/courses/project-financials-control-in-sap-s-4hana/creating-project-structures-1), [SAP Learning - Outlining Networks](https://learning.sap.com/courses/discovering-the-basics-of-sap-s-4hana-project-system/outlining-networks_a7fd473d-5b9d-46da-b549-b6f12721be45)

## 🔄 Projektový proces

### 📋 Inicializácia a štruktúrovanie

Projektová definícia identifikuje projekt, profil a relevantné organizačné údaje. WBS rozčleňuje rozsah a zodpovednosti. Operatívne indikátory WBS, napríklad možnosť účtovania, sú dôležité pre povolené transakcie. Štruktúru treba overiť pred prvými nákladmi.

### 📅 Časové plánovanie

Sieť definuje činnosti, trvania a časové vzťahy. V jednoduchom modeli finish-to-start musí následná činnosť čakať na ukončenie predchodcu. Kritická cesta určuje termín dokončenia podľa siete a kalendára. Neznamená automaticky, že konkrétni ľudia alebo stroje sú voľní.

### 💰 Nákladové plánovanie a rozpočet

| Pojem | Význam |
|---|---|
| 📊 Plánované náklady | Odhad zdrojov a očakávaných nákladov |
| 💰 Rozpočet | Schválená finančná hranica podľa podnikových pravidiel |
| 🧾 Záväzky | Očakávané výdavky z relevantných nákupných dokladov podľa nastavenia |
| 💶 Skutočné náklady | Zaúčtované náklady a príslušné doklady |
| 🚦 Availability Control | Kontrola dostupných finančných prostriedkov podľa nastavenia, tolerancií a relevantných položiek |

Rozpočet a nákladový plán nie sú synonymá. Rozpočtová kontrola nemusí vychádzať len zo súčtu skutočných nákladov a všetkých záväzkov; SAP využíva konfigurované assigned values a pravidlá ich aktualizácie.

📚 [SAP Help - Budget Management for Projects](https://help.sap.com/docs/SAP_ERP/344eeec6ef34438dbce0a2cb90701130/328fd153370e4608e10000000a174cb4.html), [SAP Help - Assigned Values for Projects](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/4dd8cb7b1c484b4b93af84d00f60fdb8/f711d553088f4308e10000000a174cb4.html)

### 🏁 Realizácia, kontrola a vyúčtovanie

Po schválení projektu sa realizujú činnosti, obstarávanie, výroba alebo vykazovanie práce podľa pravidiel. Kontrolujú sa odchýlky, míľniky, stav záväzkov a skutočné náklady. Vyúčtovanie (settlement) prenáša náklady na príslušných príjemcov podľa pravidiel a typu projektu. Technické dokončenie, vyúčtovanie nákladov a definitívne uzavretie sú samostatné kroky.

```mermaid
flowchart TD
    A["🎯 Cieľ projektu"] --> B["🗂️ WBS a sieť"]
    B --> C["📅 Termíny a zdroje"]
    C --> D["💰 Nákladový plán a rozpočet"]
    D --> E{"Schválené?"}
    E -->|"Nie"| H["⚠️ Revizia plánu"]
    H --> C
    E -->|"Áno"| F["✅ Uvoľnenie podľa procesu"]
    F --> G["⚙️ Realizácia"]
    G --> I["📊 Náklady a postup"]
    I --> J["🏁 Odovzdanie"]
    J --> K["🧾 Vyúčtovanie a uzavretie"]
    classDef normal fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef success fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    classDef warn fill:#fff0d6,stroke:#a64b00,color:#172033,stroke-width:2px;
    class A,B,C,D,G,I normal;
    class F,J,K success;
    class E,H warn;
```

## ⌨️ Tri typické transakcie SAP PS

> [!IMPORTANT]
> Prehľad sa vzťahuje na klasické SAP GUI v ECC a príslušné dostupné funkcie SAP S/4HANA On-Premise alebo Private Edition. Nejde o univerzálne transakcie Public Edition.

| Transakcia | Účel | Kontrolný výstup |
|---|---|---|
| 🟠 `CJ20N` | Project Builder: tvorba, údržba a zobrazenie projektových štruktúr podľa oprávnení | Definícia projektu, WBS, siete a činnosti |
| 🟠 `CJ30` | Zmena pôvodného projektového rozpočtu | Rozpočtové hodnoty schválené podľa pravidiel |
| 🟢 `CJI3` | Zobrazenie skutočných nákladov/výnosov po položkách | Relevantné položky, obdobia, zdrojové doklady |

📚 [SAP Help - WBS Element Budget T-codes](https://help.sap.com/docs/SUPPORT_CONTENT/prosys/3363506264.html) a [SAP Help - Line Item Reports](https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/ae05b753128eb44ce10000000a174cb4.html).

### 🖥️ ECC a S/4HANA

| Oblasť | ECC | S/4HANA |
|---|---|---|
| 🗂️ Štruktúry | Klasický Project System | PS v rámci EPPM, podľa edície |
| 🖥️ Rozhranie | SAP GUI | Fiori a podľa edície SAP GUI |
| 📊 Kontrola nákladov | Klasické reporty | Klasické reporty a integrovaná analytika podľa nasadenia |
| ☁️ Public Edition | Nepoužíva sa | Enterprise Projects s WBS, projektovými profilmi a príslušnými aplikáciami |

SAP Project System nemožno zamieňať s odlišnými aplikáciami SAP Project Management alebo Portfolio Management. PS je dôležitý najmä pri logistickej a finančnej integrácii. V Public Edition sa vyberajú predkonfigurované projektové typy, profily a role. Rozsah sieťových funkcií a klasických transakcií sa nesmie predpokladať ako identický.

📚 [SAP Learning - Project Profiles, WBS Elements and Financial Planning](https://learning.sap.com/courses/applying-business-processes-in-management-accounting-and-profitability-analysis/describing-project-profiles-wbs-elements-and-financial-planning_d52049e3-0011-4de7-8aba-0e1583fac9d4), [SAP Help - Project Cost Overview](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/4dd8cb7b1c484b4b93af84d00f60fdb8/1448cfa991784030b1a4a39f425cfd1c.html).

## 🖼️ Autentické ukážky používateľského rozhrania SAP PS

Nasledujúce dve snímky sú originálne anotované výukové obrazovky zo SAP Learning pre Project System v SAP S/4HANA. Ide o rozhranie reálneho systému s výukovými dátami, nie o generované makety. Ovládanie alebo vzhľad klasického SAP ECC sa môže líšiť. Obrázky zostávajú na serveri pôvodného zdroja.

### 🗂️ Project Builder - projektová štruktúra a WBS

![SAP Project Builder - WBS hierarchia, zoznam šablón a detail vybraného projektového objektu](https://learning.sap.com/service/media/topic/f0a51856-3236-404a-98d4-53722dea5c8b/S49200_20_en-US_media/S49200_20_en-US_images/ProjectBuilder_Image.png)

Zdroj a obrazové práva: [SAP Learning - Creating Project Structures](https://learning.sap.com/courses/project-logistics-control-in-sap-s-4hana/creating-project-structures). Project Builder (typicky transakcia CJ20N) umožňuje pracovať s hierarchiou projektu, prvkami WBS, sieťami a detailnými údajmi vybraného objektu. Na snímke je výukový projekt Custom Forklift, jeho štruktúra vľavo a základné údaje vybraného WBS prvku vpravo.

### 📅 Project Planning Board - termíny, náklady a kapacity

![SAP Project Planning Board - tabuľková časť, časový plán Gantt a kapacitný prehľad](https://learning.sap.com/service/media/topic/feca9453-6997-4b67-b9bc-e660c2405325/S49200_20_en-US_media/S49200_20_en-US_images/Project_Planning_Board_Image.png)

Zdroj a obrazové práva: [SAP Learning - Creating Project Structures](https://learning.sap.com/courses/project-logistics-control-in-sap-s-4hana/creating-project-structures). Plánovacia tabuľa spája zoznam projektových prvkov s grafickým kalendárom a zobrazením kapacít. Konzultant alebo projektový plánovač môže sledovať časové väzby, termíny a vyťaženie zdrojov v kontexte projektu.

## 🔗 Integrácia s ďalšími modulmi

| Modul | Význam |
|---|---|
| 📦 MM | Nákup materiálu a služieb, záväzky a účtovanie na projekt |
| 🏭 PP | Výroba projektových komponentov a logistické požiadavky |
| 🛒 SD | Integrácia zákazníckych projektov a obchodných dokladov |
| 💰 FI/CO | Účtovanie, controlling, vyúčtovanie a reporty |
| 🏗️ FI-AA | Investičné projekty a majetok podľa účtovných pravidiel |
| 🔧 PM | Údržbové a modernizačné zákazky podľa priradenia |

## 👨‍💻 Kto je a čo robí SAP PS konzultant

Spája projektové riadenie s finančnými a logistickými požiadavkami. Navrhuje projektové štruktúry, profily, plánovanie a rozpočtovú kontrolu, mapuje nákupné doklady a účtovanie, pripravuje testy a podporuje používateľov. Pomáha pri kontrole kvality migrovaných štruktúr, otvorených záväzkov a finančného vyúčtovania. Zmenu rozpočtu alebo účtovnej politiky nesmie schváliť namiesto oprávnenej osoby.

## 🧪 Praktický SAP PS lab

Nasledujú **testovacie údaje na výučbu**. Úlohy sa dajú vyriešiť aj v tabuľkovom procesore. Zápisy vykonávajte iba v autorizovanom školskom SAP systéme.

### 🗂️ Cvičenie 1 - Štruktúra projektu

| WBS | Názov balíka | Plán |
|---|---|---:|
| TST-PRJ.01 | Analýza a návrh | 4 000 € |
| TST-PRJ.02 | Realizácia | 12 000 € |
| TST-PRJ.03 | Odovzdanie | 2 000 € |

**Zadanie:** navrhnite hierarchiu v Project Builder CJ20N. Uveďte zodpovednosti za pracovné balíky a identifikujte, ktoré WBS by prijímali náklady.

**Kontrola výsledku:** hierarchický plán 18 000 € bez dvojitého započítania súčtov nadradených položiek. Operatívne indikátory a profil musí overiť údajový vlastník.

### 📅 Cvičenie 2 - Časové závislosti

| Činnosť | Trvanie | Predchodca |
|---|---:|---|
| A Analýza | 2 dni | - |
| B Návrh | 3 dni | A |
| C Obstaranie | 4 dni | A |
| D Realizácia | 5 dní | B, C |

**Zadanie:** vypočítajte najkratšie trvanie pri neobmedzených zdrojoch, nulovom časovom odstupe a rovnakom kalendári.

**Kontrola výsledku:** A + max(B,C) + D = 2 + 4 + 5 = 11 dní. Kritická cesta A-C-D. Pri posune C o dva dni bude trvanie 13 dní, pokiaľ ostatné predpoklady ostanú.

### 💶 Cvičenie 3 - Rozpočet a záväzky

| Údaj pre jeden testovací WBS | Hodnota |
|---|---:|
| Schválený rozpočet | 12 000 € |
| Skutočné náklady | 6 300 € |
| Relevantné otvorené záväzky | 4 200 € |
| Nová požiadavka | 2 100 € |

**Zadanie:** v zjednodušenom modeli bez ďalších položiek vypočítajte dostupný rozpočet a dopad novej požiadavky. Preskúmajte, prečo samotná zmena CJ30 nie je vhodnou nápravou bez schválenia.

**Kontrola výsledku:** 1 500 € pred požiadavkou, po nej prekročenie 600 €. Skutočný Availability Control závisí od tolerance, rozpočtového profilu, assigned values a konfigurácie. Eskalujte na vlastníka rozpočtu.

### 🔎 Cvičenie 4 - Analýza skutočných nákladov

| Doklad | WBS | Hodnota |
|---|---|---:|
| TST-D01 | TST-PRJ.01 | 2 400 € |
| TST-D02 | TST-PRJ.02 | 6 300 € |
| TST-D03 | TST-PRJ.02 | 1 100 € |
| TST-D04 | TST-PRJ.03 | 800 € |

**Zadanie:** vypočítajte náklady podľa WBS a celkovú hodnotu. V školskom SAP zobrazte existujúce povolené údaje cez CJI3 alebo príslušný report bez zmien.

**Kontrola výsledku:** 2 400 €, 7 400 €, 800 €, celkom 10 600 €. Uvedené hodnoty sú samostatný testovací scenár, nie pokračovanie cvičenia 3.

### 🏁 Cvičenie 5 - Odovzdanie a vyúčtovanie

Testovací investičný projekt je technicky dokončený, ale ešte existuje otvorená faktúra dodávateľa a neoverené pravidlo vyúčtovania.

**Zadanie:** zostavte kontrolný postup pred finančným uzavretím, odlíšte technické dokončenie, účtovné spracovanie, vyúčtovanie a definitívne uzavretie.

**Kontrola výsledku:** najprv preveriť záväzky, stav dokladov, oprávnené náklady a schváleného príjemcu vyúčtovania. Projekt neoznačiť za finančne uzavretý, kým neexistuje doložený výsledok.

### 📊 Cvičenie 6 - Priebežná kontrola projektu

Projekt s plánom 18 000 € má overené skutočné náklady 10 600 € a 70 % fyzickej rozpracovanosti podľa schválenej metódy. Nie sú známe zostávajúce záväzky ani odhad nákladov na dokončenie.

**Zadanie:** vypočítajte percento čerpania plánu, zostavte manažérske zhrnutie a vyznačte chýbajúce údaje potrebné pre odhad koncovej ceny.

**Kontrola výsledku:** približne 58,9 % finančného plánu je čerpaných. Fyzický postup a finančné čerpanie nie sú totožné; bez zostávajúcich záväzkov a nákladového odhadu nemožno potvrdiť, že projekt skončí pod rozpočtom.

## ✅ Kontrolný zoznam pred realizáciou

- [ ] Rozlišujem Project Definition, WBS, Network a Activity.
- [ ] Overil som profil, organizačné údaje, roly a zodpovednosti.
- [ ] Termínovanie zohľadňuje závislosti, kalendár aj kapacity.
- [ ] Rozlišujem nákladový plán, rozpočet, záväzky a skutočné náklady.
- [ ] Odchýlky sledujem podľa dokladov a obdobia.
- [ ] Schválenie rozpočtu a vyúčtovanie rešpektujú podnikové pravidlá.
- [ ] Zmeny robím iba v povolenom testovacom prostredí.

## 📚 Oficiálne zdroje a ďalšie štúdium

1. [SAP Learning - Project Management with SAP S/4HANA Project System](https://learning.sap.com/courses/exploring-logistics-projects-in-sap-s-4hana/describing-project-management-with-sap-s-4hana-project-system-2)
2. [SAP Learning - Creating Project Structures](https://learning.sap.com/courses/project-financials-control-in-sap-s-4hana/creating-project-structures-1)
3. [SAP Learning - Outlining Networks](https://learning.sap.com/courses/discovering-the-basics-of-sap-s-4hana-project-system/outlining-networks_a7fd473d-5b9d-46da-b549-b6f12721be45)
4. [SAP Help - Budget Management for Projects](https://help.sap.com/docs/SAP_ERP/344eeec6ef34438dbce0a2cb90701130/328fd153370e4608e10000000a174cb4.html)
5. [SAP Help - WBS Element Budget T-codes](https://help.sap.com/docs/SUPPORT_CONTENT/prosys/3363506264.html)
6. [SAP Help - Line Item Reports](https://help.sap.com/docs/SAP_ERP/666b7ae6edfe4c05a90ac0150637f964/ae05b753128eb44ce10000000a174cb4.html)
7. [SAP Learning - Enterprise Portfolio and Project Management](https://learning.sap.com/products/supply-chain-management/enterprise-portfolio-and-project-management)
8. [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)

[🎓 Online kurzy SAP na VITA.sk](https://www.vita.sk/online-kurzy-sap/)

[⬅️ Späť na SAP Moduly Lab](../README.md)
