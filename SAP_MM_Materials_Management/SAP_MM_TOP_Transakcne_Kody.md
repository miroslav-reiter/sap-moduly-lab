# SAP MM (Materials Management) - TOP T-Code: MM03, MM19, MMD3, MMBE, ME53N, ME23N a MB51 📦

**Autor:** Miroslav Reiter | IT Academy

**Transakcie:** `MM03` - Display Current, `MM19` - Display at Key Date, `MMD3` - Display MRP Profile, `MMBE` - Stock Overview, `ME53N` - Display Purchase Requisition, `ME23N` - Display Purchase Order, `MB51` - Material Document List.

[Naspäť na SAP Moduly Lab](../README.md) | [SAP MM - certifikačný test](SAP_MM_Materials_Management_Certifikacny_Test.md)

## Prehľad a rozdiely transakcií

| T-Code | Anglický názov | Čo zobrazí |
|---|---|---|
| `MM03` | Display Current | Aktuálne kmeňové údaje konkrétneho materiálu |
| `MM19` | Display at Key Date | Kmeňové údaje materiálu s prihliadnutím na plánované zmeny k zvolenému dátumu |
| `MMD3` | Display MRP Profile | Definíciu existujúceho profilu plánovania materiálových potrieb |
| `MMBE` | Stock Overview | Aktuálne evidované zásoby konkrétneho materiálu podľa organizačných úrovní a typov zásob |
| `ME53N` | Display Purchase Requisition | Interná nákupná požiadavka |
| `ME23N` | Display Purchase Order | Nákupná objednávka |
| `MB51` | Material Document List | Zaúčtované materiálové pohyby podľa kritérií |

## Na čo slúži MM03?

MM03 je klasická transakcia SAP GUI na zobrazenie už existujúceho kmeňového záznamu materiálu (*Material Master Record*). Materiál má vlastný identifikátor; jednotlivé oddelenia používajú jeho spoločné a organizačne špecifické údaje. Nákupca napríklad kontroluje nákupné údaje, plánovač výrobné a MRP parametre a účtovník oceňovanie. MM03 slúži na prehliadanie, nie na vytváranie alebo úpravu kmeňa.

| T-Code | Anglický názov | Použitie |
|---|---|---|
| `MM01` | Create Material | Založenie alebo rozšírenie materiálu o chýbajúce pohľady či organizačné úrovne |
| `MM02` | Change Material | Zmena existujúcich údajov materiálu |
| `MM03` | Display Material | Zobrazenie existujúcich údajov bez ich úpravy |

Pri práci v tréningovom systéme začnite s MM03. Pri reálnom nasadení dostupnosť pohľadov, vyhľadávacích kategórií aj vzhľad klienta závisia od edície SAP, konfigurácie a pridelených oprávnení. Tento postup vychádza z dodaných záberov klasického rozhrania; nejde o dokumentáciu konkrétnej aplikácie SAP Fiori ani o vykonaný živý test.

## Spustenie MM03

V SAP Easy Access zadajte do príkazového poľa `MM03` a potvrďte Enter. Štandardná navigácia podľa SAP Learning je:

**Logistics > Materials Management > Material Master > Material > Display > Display Current (MM03)**

Ak ste v inej transakcii, príkaz `/nMM03` prejde do MM03 v aktuálnej relácii. Uistite sa, že nemáte neuložené zmeny v predchádzajúcej transakcii. V závislosti od klienta môže byť štandardná ponuka skrytá alebo odlišná.

## Úvodná obrazovka - Display Material (Initial Screen) 🖥️

![MM03 - úvodná obrazovka s poľom Material](images/mm03/01_initial_screen.png)

| Prvok | Čo znamená a ako ho použiť |
|---|---|
| Material | Jedinečný kód materiálu v danom SAP systéme. Ak ho poznáte, zadajte ho priamo. Nerozhodujte len podľa názvu; dva materiály môžu mať rovnaký opis. |
| Ikona pri poli Material | Vstupná nápoveda (*Input Help*, typicky F4) otvorí vyhľadávanie prípustných hodnôt. |
| Menu | Ponuka aktuálnej transakcie. Rozsah príkazov závisí od rozhrania. |
| Back | Návrat na predchádzajúcu obrazovku. |
| Exit | Ukončenie aktuálnej funkcie. |
| Cancel | Zrušenie aktuálnej akcie alebo dialógu. |
| System | Systémová ponuka SAP; nepatrí ku kmeňovým údajom materiálu. |
| Select View(s) | Výber pohľadov (sád údajov pre konkrétne oddelenie). |
| Org. Levels | Výber organizačného kontextu, napríklad závodu, ak ho vyžaduje zvolený pohľad. |
| Data | Prístup k dátovým obrazovkám po zadaní potrebných údajov. |

Na snímke je pole Material prázdne. Na výber existujú dva postupy: známy identifikátor zadáte priamo; neznámy vyhľadáte pomocou F4 alebo ikony pri poli.

## Vstupná nápoveda - Material Number (1) 🔎

![MM03 - dialóg Material Number so Search Criteria](images/mm03/02_search_criteria.png)

Po otvorení vstupnej nápovedy sa zobrazí dialóg Material Number (1). Rozbalená časť **Search Criteria** je panel kritérií vyhľadávania.

| Prvok | Význam |
|---|---|
| Category | Určuje druh vyhľadávania. Na záberoch je vybraná možnosť Material transferred from CAD system, teda materiály prenesené z CAD systému. |
| Material description | Textový opis materiálu, napríklad ADJUSTING NUT.IPT z výsledného zoznamu. Prázdne pole znamená, že opis nie je explicitne zadaný ako filter. |
| Language Key | Jazyk opisu materiálu. Hodnota EN znamená angličtinu; symbol = označuje rovnosť. Nejde o prepnutie jazyka celého SAP klienta. |
| Material | Identifikátor materiálu, podľa ktorého možno vyhľadávanie zúžiť. |
| Maximum No. of Hits | Horný limit počtu vyhľadávacích výsledkov. Hodnota 500 na snímke nie je počet evidovaných materiálov. |
| Start Search | Spustí vyhľadávanie s nastavenými kritériami. |
| Žltá šípka pri poli | Otvorí Multiple Selection, teda zadanie viacerých hodnôt alebo rozsahov pre dané pole. |
| Ikona tlačiarne | Ovládanie tlače; záber nepotvrdzuje nastavenia výstupu ani dostupnú tlačiareň. |
| X v záhlaví | Zatvorenie dialógu. |

Začnite úzkym vyhľadávaním. Ak výsledky chýbajú, preskúmajte najmä Category a Language Key: materiál môže existovať, ale nemusí byť evidovaný v danej kategórii alebo mať opis v zvolenom jazyku.

## Kategórie vyhľadávania - Category 🗂️

![MM03 - rozbalená ponuka Category](images/mm03/03_search_categories.png)

V rozbaľovacom zozname sú presne tieto možnosti:

| Anglický názov na obrazovke | Slovenský význam | Kedy je užitočný |
|---|---|---|
| Material Number/Material Description | Číslo alebo opis materiálu | Bežné vyhľadanie podľa interného kódu či názvu. |
| Material by old material number | Materiál podľa starého čísla materiálu | Pri migrácii alebo zmene číslovania, ak je predchádzajúci identifikátor evidovaný. |
| Material by bill of material | Materiál podľa kusovníka (BOM) | Hľadanie cez väzbu na štruktúru komponentov výrobku. |
| Material transferred from CAD system | Materiál prenesený z CAD systému | Hľadanie záznamov prepojených s počítačovým konštruovaním. |
| Competitive product by competitor | Konkurenčný výrobok podľa konkurenta | Vyhľadanie konkurenčných produktov, ak sa takéto údaje evidujú. |
| Production Resources/Tools by Description/PRT Grouping | Výrobné pomôcky a nástroje podľa opisu alebo skupiny PRT | Hľadanie prostriedkov a nástrojov používaných vo výrobe či údržbe. |
| Sales material by general product hierarchy | Predajný materiál podľa všeobecnej hierarchie produktov | Hľadanie predajných materiálov usporiadaných do produktových skupín. |
| Material by vendor's material number | Materiál podľa čísla materiálu dodávateľa | Keď poznáte dodávateľský identifikátor, nie interné číslo SAP. |

**BOM** (*Bill of Material*) je štruktúrovaný zoznam komponentov výrobku a ich množstiev. **CAD** (*Computer-Aided Design*) označuje počítačom podporované konštruovanie. **PRT** (*Production Resources/Tools*) sú prenosné výrobné prostriedky alebo nástroje, napríklad meradlá. Výber kategórie mení spôsob hľadania, nie kmeňový záznam materiálu. Ostatné polia konkrétnej kategórie sa môžu líšiť.

## Multiple Selection - Material description

![MM03 - viacnásobný výber opisu materiálu](images/mm03/04_multiple_description.png)

Pri poli Material description kliknite na žltú šípku. V zobrazenom dialógu sú:

| Anglický názov | Význam |
|---|---|
| Single Value Material description | Zoznam samostatných textových hodnôt. Každý riadok obsahuje jednu podmienku. |
| Range Material description | Interval textových hodnôt. Ľavé pole je dolná a pravé horná hranica podľa porovnávania v systéme; nejde o rozsah dĺžky opisu. |
| Rozbaľovacie pole vľavo pri riadku | Nastavenie dostupnej podmienky výberu, napríklad rovnosti alebo intervalu. Konkrétne voľby overte po otvorení ponuky. |

Na spodnom paneli je zelená fajka (potvrdenie výberu), ikona dokumentu s farebnými pruhmi, kôš (odstránenie výberových hodnôt), červené X (zrušenie). Presný názov neoznačenej ikony dokumentu z obrázka nevieme určiť; použite nápovedu kurzorom v konkrétnom klientovi. Kôš v tomto dialógu upravuje kritériá, nie kmeňové údaje.

**Príklad:** V zobrazenom zozname existujú opisy ADJUSTING NUT.IPT a ADJUSTING SCREW.IPT. Ak vyhľadávacia kategória podporuje oba ako samostatné hodnoty, môžete zadať každý do vlastného riadka. Potvrďte výber zelenou fajkou a spustite Start Search. Dva samostatné opisy sú alternatívne kritériá v tom istom poli; jazykové kritérium je ďalším obmedzením.

## Multiple Selection - Language Key 🌐

![MM03 - viacnásobný výber Language Key](images/mm03/05_multiple_language.png)

| Anglický názov | Význam |
|---|---|
| Single Value Language Key | Jednotlivé jazykové kľúče. Na snímke je EN s operátorom =. |
| Range Language Key | Dolná a horná hranica intervalu jazykových kľúčov; ide o technické porovnanie kódov, nie o geografické rozdelenie jazykov. |

Pre anglické materiálové opisy ponechajte EN. Ak cieľom nie je výlučne anglický opis, je možné vybrať iný alebo viac jazykových kľúčov, ak ich systém poskytuje. Konkrétny počet textov závisí od existujúcich opisov materiálu. Jeden materiál môže mať rôzne jazykové opisy, pričom jeho identifikátor ostáva rovnaký. Na snímke sa nepreukazuje, že ďalší jazykový opis existuje.

## Multiple Selection - Material 🔢

![MM03 - viacnásobný výber identifikátora Material](images/mm03/06_multiple_material.png)

| Anglický názov | Význam |
|---|---|
| Single Value Material | Jednotlivé identifikátory materiálov, napríklad dva konkrétne kódy na porovnanie. |
| Range Material | Dolná a horná hranica rozsahu identifikátorov. Identifikátory môžu byť alfanumerické, preto rozsah nemusí zodpovedať obyčajnému číselnému intervalu. |

V praxi je zoznam presných kódov často bezpečnejší ako široký rozsah. Zobrazené výsledky obsahujú číselné aj alfanumerické materiálové kódy. Pred výberom si overte, že záznam predstavuje správny výrobok, komponent alebo variant. Kritériá potvrďte; samotný výber nič nevytvára ani nemení.

## Výsledky vyhľadávania - Material Number (1)

![MM03 - výsledky vyhľadávania: 22 Entries found](images/mm03/07_search_results.png)

| Prvok | Interpretácia |
|---|---|
| Search Criteria (zbalené) | Rozkliknutím sa vrátite k filtrom; nemusíte znovu otvárať celú transakciu. |
| Find... | Pole na dohľadávanie textu v zobrazenom zozname. Nezamieňajte ho s pôvodným vyhľadávaním všetkých materiálov. |
| Material description | Textový názov položky, nemusí byť jedinečný. |
| Langua... | Skrátená hlavička stĺpca jazyka. V zobrazených riadkoch je EN. |
| Material | Jedinečný identifikátor materiálu. |
| Oranžový riadok | Aktuálne označený výsledok; na snímke ide o ADJUSTABLE BRACKET.IAM, materiál 637. |
| Malé šípky pri hlavičke | Ovládanie zoradenia zoznamu podľa možností klienta. |
| Zelená fajka | Potvrdenie označeného výsledku a prenos vybranej hodnoty do poľa Material. |
| Ikona s otáznikom | Nápoveda; presnú funkciu ďalších ikon bez textu overte v rozhraní pomocou tooltipu. |
| Ikona tlačiarne | Tlač výsledného zoznamu podľa možností klienta. |
| 22 Entries found | V zachytenom vyhľadávaní bolo nájdených 22 záznamov. Toto číslo nie je globálny počet materiálov v SAP. |

Pri výbere si všímajte najmä rovnaké opisy, ale odlišné kódy. Na zábere je COVER PLATE uvedený trikrát. Ide o tri výsledky s rôznymi materiálovými identifikátormi; z názvu samotného nemožno určiť, ktorý je správny. Skontrolujte ďalšie údaje alebo zdroj identifikátora, potom potvrďte presný riadok.

### Druhý dodaný záber výsledkov

![MM03 - druhý dodaný zhodný záber výsledkov](images/mm03/08_search_results_repeat.png)

Ôsmy dodaný záber je obsahovo a binárne totožný so siedmym; ponechávame ho v dokumentácii, aby boli zachované všetky dodané podklady. Nepredstavuje ďalší procesný krok či nový výsledok vyhľadávania.

## Výber pohľadov a organizačných úrovní po vyhľadaní

Nasledujúca časť vysvetľuje štandardný postup SAP podľa oficiálnej dokumentácie. Prvých osem dodaných snímok MM03 končí zoznamom výsledkov, preto samotné dátové pohľady MM03 nie sú zachytené.

1. Označte zodpovedajúci materiál a potvrďte jeho výber. Kód sa vráti do poľa Material.
2. Vyberte **Select View(s)** a požadované pohľady.
3. Ak zvolený pohľad potrebuje konkrétnu organizačnú úroveň, zadajte ju v **Org. Levels**.
4. Potvrďte vstup a zobrazte údaje pomocou **Data** alebo pokračovaním podľa klienta.
5. Prečítajte hodnoty a porovnajte ich s účelom vašej úlohy. Pri nesprávnej organizačnej úrovni vyberte správnu; nemeníte samotný kmeň.

| Príklad pohľadu (môže závisieť od konfigurácie) | Typ údajov a organizačná úroveň |
|---|---|
| Basic Data | Spoločný opis, základná merná jednotka, skupina materiálu; všeobecné údaje na úrovni klienta. |
| Purchasing | Nákupný proces, nákupná skupina a nákupné parametre; časť údajov sa viaže na závod. |
| MRP | Plánovanie potrieb materiálu, plánovacie parametre na relevantnej úrovni. |
| Accounting | Oceňovanie materiálu podľa oblasti ocenenia. |
| Sales | Predajné údaje podľa predajnej organizácie a distribučného kanála, prípadne ďalšieho kontextu. |
| Plant / Storage | Údaje súvisiace so závodom alebo skladovým miestom podľa zvoleného pohľadu. |

## SAP Easy Access - kmeň materiálu a príbuzné funkcie

![SAP Easy Access - Material Master a Create (General)](images/mm03/09_material_master_menu.png)

Zobrazená hierarchia umožňuje vybrať správny druh práce s kmeňovým záznamom. Šípky pri priečinkoch rozbaľujú kategórie; položky s kódom otvárajú transakciu.

| Viditeľný názov | Vysvetlenie |
|---|---|
| Material Master > Material | Kmeň materiálu a funkcie pre založenie, zmenu, zobrazenie či správu. |
| Create (Special) | Založenie cez špecializované vstupné funkcie. |
| Create (General) | Všeobecné založenie materiálu. |
| MM01 - Immediately | Okamžité založenie alebo rozšírenie materiálu. |
| MM11 - Schedule | Naplánovanie založenia k dátumu platnosti; nejde o zobrazenie. |
| Change | Funkcie na zmenu materiálu. |
| Flag for Deletion | Označenie materiálu na vymazanie podľa pravidiel, nie okamžité fyzické odstránenie všetkých záznamov. |
| Display | Funkcie na zobrazenie, vrátane MM03 a MM19. |
| Display Changes | Funkcie pre zobrazenie záznamov zmien. |
| MM17 - Mass Maintenance | Hromadná údržba viacerých materiálov. |
| MMAM - Change Material Type | Zmena druhu materiálu za príslušných podmienok. |
| Profile | Správa šablón profilov (napríklad MRP Profile). |
| Batch | Správa šarží. |
| Special Stock | Špeciálne zásoby. |
| Other | Ďalšie funkcie kmeňa materiálu. |
| Environment | Súvisiace funkcie a údaje. |
| Product Catalog | Katalóg produktov. |

V hornej lište **Menu** otvára ponuku; **Log off** slúži na ukončenie relácie; **System** obsahuje systémové príkazy. **User menu** zobrazuje používateľskú ponuku a **SAP menu** štandardný strom. **SAP Business Workplace** poskytuje pracovné komunikačné funkcie. **Add to Favorites**, **Delete Favorites**, **Change Favorites**, **Move Favorites down/up** spravujú obľúbené odkazy (nie kmeňové údaje). Na snímke sú niektoré tlačidlá neaktívne.

V nadradenej časti Materials Management sú viditeľné aj priečinky: **Purchasing** (nákup), **Inventory Management** (skladové hospodárstvo), **Excise Duty** (spotrebné dane), **Logistics Invoice Verification** (kontrola dodávateľských faktúr), **Physical Inventory** (fyzická inventúra), **Valuation** (oceňovanie), **Material Requirements Planning (MRP)** (plánovanie potrieb), **Service Entry Sheet** (doklad vykonaných služieb), **Service Master** (kmeň služieb), **Foreign Trade/Customs** (zahraničný obchod a clo). Nejde o zobrazené dátové pohľady MM03, ale o samostatné skupiny funkcií v ponuke.

## MM19 - Display Material at Key Date 📅

![SAP Easy Access - MM03 Display Current a MM19 Display at Key Date](images/mm03/11_display_menu.png)

**Cesta v SAP menu:** Logistics > Materials Management > Material Master > Material > Display > MM19 - Display at Key Date.

MM03 zobrazuje aktuálne údaje, MM19 umožňuje zadať rozhodný dátum. SAP pri naplánovaných zmenách materiálu spravuje hodnoty budúcich zmien a ich aktiváciu. MM19 simuluje stav k zvolenému budúcemu dátumu na základe plánovaných zmien medzi aktuálnym a zadaným dátumom. Nie všetky údaje sa simulujú: napríklad dlhé texty, zásoby, dokumenty, výrobné verzie či prognózy zostávajú v aktuálnom stave podľa dokumentácie SAP. Nejde o spätnú rekonštrukciu úplnej histórie ľubovoľných zmenených polí ani historický stav zásob, výrobných zákaziek či účtovných dokladov. Ak potrebujete audit zmien, využite príslušné záznamy zmien.

![MM19 - Display Material at Key Date (Initial Screen)](images/mm03/10_mm19_initial.png)

| Prvok | Význam |
|---|---|
| Material | Identifikátor existujúceho materiálu; vstupná nápoveda umožňuje dohľadať ho. |
| For Key Date | Rozhodný dátum, ku ktorému sa požaduje zobrazenie. Na snímke 31.12.2026. |
| Select View(s) | Výber potrebných pohľadov materiálu. |
| Org. Levels | Zadanie relevantného závodu, skladového miesta či inej úrovne podľa výberu. |
| Data | Prístup k dátovým obrazovkám. |
| Menu, Back, Exit, Cancel, System | Rovnaké základné ovládanie ako pri MM03. |

**Praktický postup:** Otvorte MM19, zadajte kód materiálu a dátum zobrazenia, vyberte rovnaký pohľad a organizačnú úroveň ako pri MM03. Porovnajte publikované údaje z aktuálneho zobrazenia s hodnotami k rozhodnému dátumu. Ak neexistuje relevantná plánovaná zmena, rozdiel sa nemusí prejaviť. Na dodanej snímke nie je vybratý materiál, preto nemôžeme tvrdiť, že sa údaje k 31.12.2026 naozaj odlišujú.

## MMD3 - Display MRP Profile ⚙️

![SAP Easy Access - Profile, MRP Profile a MMD3 Display](images/mm03/14_mrp_profile_menu.png)

**Cesta v SAP menu:** Logistics > Materials Management > Material Master > Profile > MRP Profile > MMD3 - Display.

MRP (*Material Requirements Planning*) plánuje množstvá a termíny potrebných materiálov. MRP profil je opakovane použiteľná definícia vybraných poľných nastavení pre kmeňové plánovacie údaje. Podľa konfigurácie môžu byť hodnoty navrhované alebo pevné; profil uľahčuje jednotné zadávanie. MMD3 zobrazuje existujúci profil, nie výsledok plánovacieho behu, aktuálnu zásobu materiálu ani kmeň jedného konkrétneho materiálu.

| T-Code z ponuky | Anglický názov | Účel |
|---|---|---|
| MMD1 | Create | Založenie MRP profilu. |
| MMD2 | Change | Zmena MRP profilu. |
| MMD6 | Delete | Odstránenie profilu, podľa systémových podmienok. |
| MMD3 | Display | Zobrazenie definície existujúceho profilu. |

Všetky cvičenia v tomto návode zostávajú v režime zobrazenia.

![MMD3 - Display MRP Profile: Initial Screen](images/mm03/12_mmd3_initial.png)

| Prvok | Význam |
|---|---|
| MRP profile | Identifikátor profilu, nie číslo materiálu. Ak ho nepoznáte, použite ikonu vstupnej nápovedy (F4). |
| Selection screen | Po výbere profilu otvorí obrazovku jeho definovaných položiek na zobrazenie. |
| Menu, Back, Exit, System | Základná navigácia ako pri MM03. |

![MMD3 - Material: MRP profile (1), 15 Entries found](images/mm03/13_mrp_profile_results.png)

Zobrazený dialóg **Material: MRP profile (1)** obsahuje zbalený panel Search Criteria, Find..., zoznam kódov a Description. Zelená fajka preberie vybraný profil; tlačiareň označuje funkciu tlače a ikona s otáznikom nápovedu. Neoznačené ikony sa môžu líšiť, preto ich presný názov overte tooltipom.

| Viditeľný profil | Opis na snímke a vysvetlenie |
|---|---|
| AM-H | MRP profile automotive semi-fin. product - profil pre automobilový polotovar; je práve označený. |
| BUR1 | Repetitive Manufacturing of Bulbs - opakovaná výroba žiaroviek. |
| DAD1 | PD01 MRP Profile for PP - opis profilu pre PP; kód je DAD1. |
| DAH1 | Heydt profile - označenie profilu; bez jeho definície nemožno určiť nastavenia. |
| PCR1 | PC Manufacture, Repetitive, Profile No.1 - opakovaná výroba počítačov, profil č. 1. |
| PD01 | PD01 MRP Profile for PP - profil pre plánovanie výroby. |
| PL01 | Opis je prázdny. |
| PS30 | Materials for Project Example 3.0 - materiály pre projektový príklad. |
| SMI1 | Opis je prázdny. |
| VB01 | Manual reorder point - ručne stanovená objednávacia hladina. |
| VM01 | Automatic reorder point - automaticky určovaná objednávacia hladina. |
| VM02 | vm02 - samotný opis neprezrádza definované parametre. |
| VV01 | Forecast based planning - plánovanie podľa prognózy. |
| ZVB1 | Opis je prázdny. |
| ZVB2 | Opis je prázdny. |

**15 Entries found** znamená 15 záznamov v tomto výsledku vyhľadávania, nie všeobecný počet profilov SAP. Rovnaký opis DAD1 a PD01 neznamená nevyhnutne rovnaké nastavenia. Kódy a opisy sú príklady z dodaného systému, nie garancia existencie v inom prostredí.

**Praktický postup:** Otvorte MMD3, vyberte profil dostupný vo výukovom prostredí, napríklad VB01, a pokračujte cez Selection screen. Preskúmajte, ktoré polia sú definované a ktoré hodnoty sú navrhované či pevné. Porovnajte s existujúcim iným profilom bez zmeny. Názov profilu nepreukazuje skutočné hodnoty. SAP uvádza, že v režime zobrazenia sú dostupné len polia definované v konkrétnom profile; dodané snímky však neobsahujú následnú definíciu profilu.

## Kontrolné cvičenia 🧩

1. **Známy identifikátor:** V autorizovanom výukovom systéme otvorte MM03 a vyhľadajte konkrétny kód z ukážky, ak je dostupný. Zaznamenajte kód a opis.
2. **Rozdiel medzi opisom a kódom:** Na dodanom zábere nájdite tri riadky COVER PLATE. Vysvetlite, prečo by ste na identifikáciu nepoužili iba opis.
3. **Jazyk:** Vysvetlite, čo znamená EN. Čo môže spôsobiť prázdny zoznam pri filtrovaní podľa jazyka?
4. **Limity:** Ak Maximum No. of Hits je 500 a výsledok ukazuje 22 Entries found, čo viete a čo neviete o počte materiálov?
5. **Rozsah:** Porovnajte výber niekoľkých presných materiálových kódov s intervalom; vysvetlite riziko alfanumerických čísel.
6. **Kmeňové údaje:** Ktorá transakcia je vhodná, ak chcete iba vidieť údaje? Ktorá umožňuje zmenu? Čo urobíte, ak potrebný pohľad nie je dostupný?
7. **Dátum:** Čo umožňuje MM19 pri plánovaných zmenách a prečo nejde o historický stav zásob?
8. **MRP profil:** Porovnajte MM03 a MMD3. Prečo nestačí opis VB01 alebo VM01 na potvrdenie skutočnej konfigurácie?
9. **Zhodné opisy:** Ktoré dva profily majú na snímke rovnaký opis, ale odlišné kódy?

<details>

<summary>✅ Zobraziť riešenia / Show answers</summary>

1. Na zachytenej obrazovke je označený ADJUSTABLE BRACKET.IAM, materiál 637. Dostupnosť tohto kódu v inom systéme nemožno predpokladať.
2. Rôzne kódy rozlišujú samostatné záznamy aj pri rovnakom opise; ďalšie kmeňové údaje pomáhajú určiť správny materiál.
3. EN je jazyk opisu, nie jazyk celého SAP. Pri chýbajúcom opise v angličtine môže výsledok absentovať.
4. 500 je maximálny počet vrátených výsledkov; 22 je počet nájdený pri zachytených kritériách. Celkový počet materiálov v databáze z toho nevieme.
5. Presné kódy zúžia výber na známe záznamy, rozsah môže zahŕňať ďalšie identifikátory podľa interného porovnávania.
6. MM03 zobrazuje; MM02 mení. Overte správny materiál, organizačnú úroveň a dostupnosť pohľadu; prípadné rozšírenie alebo zmeny rieši správca kmeňových dát podľa schváleného postupu.
7. MM19 zobrazuje materiál k rozhodnému dátumu s ohľadom na naplánované zmeny. Nie je skladovou inventúrou ani úplným auditom histórie.
8. MM03 je zobrazenie jednotlivého materiálu; MMD3 je zobrazenie existujúcej definície profilu. Skutočné parametre možno overiť až otvorením profilu.
9. DAD1 a PD01 majú opis PD01 MRP Profile for PP. Ich hodnoty nemožno z názvu považovať za identické.

</details>

## Oficiálne zdroje SAP

1. [SAP Learning - Creating Material Master Records for Purchasing (vrátane MM03 a navigácie)](https://learning.sap.com/courses/purchasing-in-sap-s4hana/creating-material-master-records-for-purchasing)
2. [SAP ERP Help - Displaying a Material Master Record](https://help.sap.com/docs/SAP_ERP_SPV/cb7b96d71e9c486e897c8fb57d5669a8/2f15c453f57eb44ce10000000a174cb4.html)
3. [SAP Learning - Maintaining Material Master Data](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/maintaining-material-master-data)
4. [SAP Help - Field Help, Input Help, and Dropdown Boxes](https://help.sap.com/docs/ABAP_PLATFORM_NEW/f68e489816e043f1add91d69a6842931/4a44a89876f0044ee10000000a421937.html)
5. [SAP NetWeaver Help - Using Selection options and Multiple Selection](https://help.sap.com/docs/SAP_NETWEAVER_AS_ABAP_FOR_SOH_740/b1c834a22d05483b8a75710743b5ff26/67bac6f956184ecdba2f9bc3cf718b84.html)
6. [SAP ERP Help - Material Descriptions](https://help.sap.com/docs/SAP_ERP/cb7b96d71e9c486e897c8fb57d5669a8/7515c453f57eb44ce10000000a174cb4.html)
7. [SAP S/4HANA Help - Bills of Material in Production Planning](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/ff04c453f57eb44ce10000000a174cb4.html)
8. [SAP ERP Help - Production Resources/Tools (PRT)](https://help.sap.com/docs/SAP_ERP_SPV/250374f0514e4e0f9057066374265eba/4881bd534f22b44ce10000000a174cb4.html)
9. [SAP S/4HANA Help - Screen Sequence and Field Selection](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f7fddfe4caca43dd967ac4c9ce6a70e4/dc14c453f57eb44ce10000000a174cb4.html)

10. [SAP Help - Planned change in material master (MM11, MM19 a plánované zmeny)](https://help.sap.com/docs/SUPPORT_CONTENT/ldm/3363506297.html)
11. [SAP Help - Displaying a Profile](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/bc6b9325fedd4344a84412b2195064fa/d014c453f57eb44ce10000000a174cb4.html)
12. [SAP Learning - Creating a Material, MRP and forecast profiles](https://learning.sap.com/courses/exploring-basic-data-for-manufacturing-and-product-management-in-sap-s-4hana/creating-a-material_a2aa4f6d-2026-4014-883e-c0d157d18d93)
13. [SAP Learning - Understanding MRP in SAP S/4HANA](https://learning.sap.com/courses/exploring-production-planning-in-sap-s-4hana/understanding-mrp-in-sap-s-4hana)
14. [SAP ERP Help - Displaying the Material Master Record at a Key Date](https://help.sap.com/docs/SAP_ERP/cb7b96d71e9c486e897c8fb57d5669a8/2c15c453f57eb44ce10000000a174cb4.html)
15. [SAP ERP Help - MRP and Forecast Profiles](https://help.sap.com/docs/SAP_ERP/66326f67e0e1416d83c0fdfa4060189d/766db6531de6b64ce10000000a174cb4.html)

Snímky obrazovky: dodané tréningové podklady Miroslava Reitera, zachované bez úprav. Textové interpretácie zodpovedajú viditeľným názvom na snímkach; presný vzhľad a dostupnosť funkcií iného systému sa môžu líšiť.

## MMBE - Stock Overview (prehľad zásob) 📦

Transakcia `MMBE` slúži na zobrazenie aktuálne evidovaných zásob konkrétneho materiálu podľa organizačných úrovní, druhov a prípadne špeciálnych zásob. Pomáha pri kontrole dostupných množstiev, ich umiestnenia a stavu. Na rozdiel od MM03 nečíta iba definíciu kmeňa materiálu; ukazuje údaje o zásobách. MMBE nevytvára pohyby materiálu a samotné zobrazenie nemení stav skladu.

### Navigácia v SAP Easy Access

![SAP Easy Access - MMBE Stock Overview](images/mmbe/01_easy_access_stock_menu.png)

**Overená cesta na snímke:** Logistics > Materials Management > Inventory Management > Environment > Stock > MMBE - Stock Overview.

Alternatívou je zadať `MMBE` do príkazového poľa SAP GUI. Snímka potvrdzuje aj ďalšie transakcie skupiny Stock:

| T-Code | Anglický názov | Slovenský význam |
|---|---|---|
| MMBE | Stock Overview | Prehľad aktuálnych zásob jedného materiálu. |
| MD04 | Stock/Requirements List | Dynamický zoznam zásob a potrieb (plánovacie prvky). |
| MB53 | Plant Stock Availability | Dostupnosť zásob na úrovni závodu. |
| CO09 | Availability Overview | Prehľad dostupnosti materiálu podľa pravidiel kontroly dostupnosti. |
| MB52 | Warehouse Stock | Zoznam skladových zásob materiálov. |
| MB5M | Expiration Date List | Zoznam dátumov exspirácie. |
| MB5B | Stock for Posting Date | Zásoby k účtovnému dátumu; vhodnejšie pre otázky o minulom stave než MMBE. |
| MB5T | Stock in Transit | Zásoby na ceste. |
| MBBS | Valuated Special Stock | Oceňované špeciálne zásoby. |
| MBLB | Stock with Subcontractor | Zásoby u subdodávateľa. |
| J3RFLVMOBVED | Stock Overview (Russia) | Lokalizovaný prehľad zásob pre Rusko; jeho dostupnosť závisí od nasadenia. |

Nadradené priečinky **Goods Movement**, **Material Document**, **Reservation**, **Periodic Processing** a **Environment** zoskupujú pohyby materiálu, materiálové doklady, rezervácie, periodické spracovanie a súvisiace prehľady. Pod Environment sú tiež **List Displays**, **Information**, **Balances Display**, **Consignment**, **Batch Where-Used List**, **Batch Search Strategy** a **Inventory Controlling**. Ide o navigačné skupiny, nie aktuálny skladový stav.

### Vstupná obrazovka - Stock Overview: Company Code/Plant/Storage Location/Batch

![MMBE - výberová obrazovka](images/mmbe/02_initial_selection.png)

Výberová obrazovka rozlišuje štyri oblasti: **Database selections**, **Stock Type Selection**, **List Display** a **Additional Selection Criteria**. V dodanom zábere nie je vybratý materiál, závod, skladové miesto ani šarža. Preto z neho nemožno vyčítať žiadne výsledné množstvo zásob.

#### Database selections - výber údajov

| Anglický názov | Čo znamená |
|---|---|
| Material | Kód jedného materiálu. Zelený symbol = predstavuje rovnosť; ikona vstupnej nápovedy umožňuje hľadať platný kód. |
| Plant | Závod. Zadanie presnej hodnoty alebo dolnej a hornej hranice obmedzí výsledky na príslušné závody. |
| Storage location | Skladové miesto v rámci závodu, napríklad samostatná skladová zóna evidovaná v MM-IM. Rovnaký kód v dvoch závodoch nemusí predstavovať totožné miesto. |
| Batch | Šarža, teda samostatne identifikovaná dávka materiálu spravovaného po šaržiach. |
| to | Horná hranica rozsahu. Prvé pole je dolná hranica a druhé horná. |
| Žltá šípka | Otvorenie Multiple Selection pre Plant, Storage location alebo Batch. |

Pri vyhľadávaní začnite konkrétnym materiálom; závod a skladové miesto doplňte podľa otázky. Ak ich ponecháte prázdne, rozsah zobrazenia sa riadi dostupnými záznamami, ostatnými filtrami a oprávneniami.

#### Stock Type Selection - typy zásob

| Anglický názov | Čo znamená |
|---|---|
| Also Select Special Stocks | Zahrnie špeciálne zásoby, ktoré sa evidujú oddelene podľa ich typu alebo vlastníctva/priradenia. Na snímke zaškrtnuté. |
| Also Select Stock Commitments | Zahrnie relevantné záväzné alebo priradené množstvá zásob (napríklad rezervované množstvá v zobrazovanej konfigurácii). Na snímke zaškrtnuté. Viditeľné stĺpce závisia od Display version a konfigurácie. |

**Dôležité:** zásoba evidovaná v sklade nemusí byť celá použiteľná na konkrétny predajný či výrobný dopyt. Pri dostupnosti do konkrétneho termínu overujte tiež rezervácie, plánované príjmy, potreby a pravidlá ATP (*Available-to-Promise*). Na to môže slúžiť MD04 alebo CO09 podľa účelu.

#### List Display - nastavenie zobrazenia

| Anglický názov | Čo znamená |
|---|---|
| Special Stock Indicator | Indikátor špeciálnej zásoby, ktorým možno vybrané kategórie filtrovať. Hodnoty vyberajte pomocou dostupnej nápovedy. |
| Display version | Varianta zobrazenia typov zásob a poradia stĺpcov, definovaná konfiguráciou. Na snímke má hodnotu 1; nepredstavuje verziu SAP. |
| Display Unit of Measure | Merná jednotka pre zobrazenie množstva. Ak zvolíte alternatívnu jednotku, musí existovať platný prepočet. Na snímke je pole prázdne. |
| No Zero Stock Lines | Potlačenie riadkov s nulovou zásobou. Na snímke zaškrtnuté; pri hľadaní nulových miest môže byť užitočné voľbu vypnúť. |
| Decimal Place as per Unit | Zohľadní počet desatinných miest podľa jednotky. Na snímke nezaškrtnuté. |

#### Selection of Display Levels - hierarchia zobrazenia

| Anglický názov | Slovenský význam |
|---|---|
| Company Code | Účtovný okruh, organizačná jednotka finančného účtovníctva. |
| Plant | Závod, napríklad výrobný alebo logistický areál. |
| Storage Location | Skladové miesto v závode. |
| Batch | Šarža, ak je materiál spravovaný po šaržiach. |
| Special Stock | Samostatná vetva špeciálnych zásob podľa typu a priradenia. |

Všetkých päť volieb je na dodanom zábere zaškrtnutých. V reálnom výsledku možno údaje rozbaliť v hierarchii; súhrnné riadky nepočítajte ako nové zásoby navyše k ich podriadeným riadkom. Nie každá kategória sa eviduje na najnižšej úrovni, napríklad zásoba u subdodávateľa sa eviduje na príslušnej úrovni odlišne od vlastného skladového miesta.

#### Additional Selection Criteria

**MRP Area** je plánovacia oblasť materiálových potrieb v rámci organizačného plánovania. Môže pomôcť zúžiť pohľad podľa priradenia zásob k plánovacím oblastiam, ak sú používané. Na snímke je možné zadať interval alebo otvoriť viacnásobný výber. Výber MRP Area nevyvolá MRP plánovací beh.

**Horná lišta:** Menu (ponuka), Save as Variant... (uloženie kritérií ako variantu zobrazenia/výberu), Back (späť), Exit (ukončenie), Cancel (zrušenie), System (systémová ponuka), Execute (vykonanie prehľadu), Get Variant... (načítanie uloženej varianty). Výberová varianta uloží kritériá, nie fyzickú zásobu; jej uloženie treba odlíšiť od zobrazenia.

### Vyhľadanie materiálu cez F4 🔎

![MMBE - vstupná nápoveda Material Number](images/mmbe/03_material_search.png)

Ide o rovnaký typ vstupnej nápovedy ako pri MM03. Viditeľná **Category** je Material transferred from CAD system, **Language Key** EN, **Maximum No. of Hits** 500. **Material description** a **Material** sú prázdne; **Start Search** spustí hľadanie. Hodnota 500 opäť označuje limit výsledkov vyhľadania materiálu, nie zásobu ani počet nájdených materiálov. Vyberte správne číslo materiálu, až potom Execute spustí report MMBE.

### Multiple Selection for Plant - výber závodov 🏭

![MMBE - Plant Select Single Values](images/mmbe/04_plant_single_values.png)

**Select Single Values** zahŕňa jednotlivé hodnoty (accept/include). Do stĺpca **Single value** zadajte každý požadovaný závod zvlášť. **Options pushbutton** umožňuje nastaviť podmienku výberu, napríklad rovnosť, podľa možností klienta.

![MMBE - Plant Select Ranges](images/mmbe/05_plant_select_ranges.png)

**Select Ranges** zahŕňa interval hodnoty medzi **Lower limit** (dolná hranica) a **Upper limit** (horná hranica). Rozsah vyberá kódy podľa systémového porovnania a nemusí znamenať súvislý zoznam geograficky blízkych závodov.

![MMBE - Plant Exclude Single Values](images/mmbe/06_plant_exclude_single.png)

**Exclude Single Values** vylúči konkrétne hodnoty, napríklad jeden závod z širšieho výberu. Záložka **Exclude Ranges** vylúči interval. Hoci je na všetkých troch snímkach viditeľná, obsah tejto poslednej záložky nie je v dodaných záberoch otvorený.

| Záložka | Význam podmienky |
|---|---|
| Select Single Values | Zahrnúť presné hodnoty. |
| Select Ranges | Zahrnúť intervaly. |
| Exclude Single Values | Vylúčiť presné hodnoty. |
| Exclude Ranges | Vylúčiť intervaly. |

V bežnej viacnásobnej selekcii sa zahrnuté skupiny kombinujú a vylúčené hodnoty odoberajú zo zvoleného rozsahu; ak je výber iba vylučujúci, výsledok môže byť široký. MMBE ním obmedzuje report, nie práva používateľa. Na dodaných obrázkoch nie sú vyplnené konkrétne kódy závodov. Zelená fajka potvrdzuje výber, červené X ruší dialóg, kôš maže výberové riadky. Pri neoznačených ikonách použite tooltip konkrétneho klienta.

### Multiple Selection for Batch - výber šarží

![MMBE - Batch Select Single Values](images/mmbe/07_batch_single_values.png)

Dialóg pre Batch má rovnaké štyri záložky, ale **Single value** obsahuje kódy šarží, nie závodov. Týmto spôsobom sa dá porovnať viac výrobných dávok vybraného materiálu alebo niektoré dávky z prehľadu vylúčiť. Samotný filter nemení šaržu, dátum exspirácie ani blokovanie zásoby. Vyberte iba existujúce hodnoty vo výukovom systéme; dodaná snímka neobsahuje žiadny vyplnený kód.

### Ako interpretovať výsledok MMBE

Nasledujúci výklad vychádza z oficiálnej dokumentácie SAP; **dodané snímky neobsahujú vyplnený výsledkový prehľad, množstvá ani jednotky konkrétneho materiálu**. Nasledujúce typy zásob sa môžu objaviť ako stĺpce alebo samostatné vetvy podľa konfigurácie.

| Anglický typ zásoby | Čo znamená |
|---|---|
| Unrestricted-use stock | Zásoba bez obmedzenia používania z hľadiska typu zásoby. Jej disponibilita na konkrétny účel môže závisieť aj od záväzkov či kontroly dostupnosti. |
| Quality inspection stock | Zásoba čakajúca na vyhodnotenie kvality. Nemožno automaticky predpokladať, že je voľne použiteľná. |
| Blocked stock | Blokovaná zásoba, ktorá sa nemá bežne vydať ako neobmedzená, kým neprebehne príslušná schválená akcia. |
| Restricted-use stock | Zásoba s obmedzeným používaním; typicky relevantná pri aktívnej správe statusu šarží. |
| Stock in transfer / Stock in transit | Množstvá v procese presunu alebo na ceste; nemajú sa automaticky počítať ako voľná zásoba cieľového skladu. |
| Special stock | Zásoby evidované oddelene, napríklad konsignačné zásoby dodávateľa, zásoba pre predajnú zákazku, projekt či subdodávateľa. Typ závisí od obchodného procesu. |

Pri posudzovaní výsledku vždy čítajte organizačnú úroveň, typ zásoby a mernú jednotku spolu. Zásobu rôznych jednotiek nesčítavajte bez riadneho prepočtu. Nepočítajte súčet závodu a jeho skladových miest dvakrát. MMBE je obraz súčasných evidovaných množstiev, nie dôkaz fyzickej inventúry či garancia dostupnosti na termín.

### Praktické cvičenia k MMBE 🧩

1. **Výber transakcie:** Potrebujete skontrolovať aktuálny skladový stav materiálu. Kedy použijete MMBE a kedy MM03?
2. **Organizačný výber:** Vysvetlite rozdiel medzi Plant, Storage location a Batch. Ak chcete zobraziť viac presných závodov, ktorú záložku použijete?
3. **Vylúčenie:** Ako vylúčite jeden presný závod zo širšieho rozsahu?
4. **Nulové riadky:** Prečo nemusí byť skladové miesto viditeľné pri zapnutom No Zero Stock Lines?
5. **Typ zásoby:** Prečo zásoba v Quality inspection stock nemusí byť dostupná pre okamžité vydanie? Líši sa to od rezervovaného množstva?
6. **Dátum:** Ktorá transakcia zo zachyteného menu je určená na prehľad zásoby k účtovnému dátumu?
7. **Interpretácia záberu:** Vieš z dodaných obrázkov zistiť výsledné množstvo konkrétneho materiálu? Čo chýba?

<details>

<summary>✅ Zobraziť správne odpovede / Show answers</summary>

1. MMBE zobrazuje stav zásob, MM03 aktuálne kmeňové údaje materiálu.
2. Plant je závod, Storage location je skladové miesto v závode a Batch je konkrétna šarža. Viaceré presné závody patria do Select Single Values.
3. Použite Exclude Single Values. Pri vylúčení intervalu slúži Exclude Ranges.
4. Zapnuté No Zero Stock Lines skrýva riadky bez zásoby, preto absencia riadka nemusí znamenať, že skladové miesto neexistuje.
5. O použití zásoby čakajúcej na kontrolu kvality rozhoduje príslušný kvalitatívny proces. Rezervácia či iný záväzok je priradenie množstva k potrebe, nie rovnaký typ zásoby.
6. MB5B - Stock for Posting Date.
7. Nie. Zábery ukazujú menu, kritériá a výberové dialógy, nie výslednú tabuľku so zásobami, jednotkami a organizačnými údajmi.

</details>

### Oficiálne zdroje SAP k MMBE

1. [SAP Help - Stock Overview: Company Code/Plant/Storage Location/Batch (MMBE)](https://help.sap.com/docs/PRODUCT_ID/9905622a5c1f49ba84e9076fc83a9c2c/b8fbc492055a4801b92456ff68a6d971.html)
2. [SAP Learning - Using the Advanced Transaction for Goods Receipt (Stock Overview)](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/using-the-advanced-transaction-for-goods-receipt)
3. [SAP Learning - Performing the Process of Vendor Consignment (MMBE menu)](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/performing-the-process-of-vendor-consignment)
4. [SAP Help - Stocks in the Material Master Record](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/91b21005dded4984bcccf4a69ae1300c/fc62bd534f22b44ce10000000a174cb4.html)
5. [SAP Help - Inventory Management: Stock Overview Display Versions](https://help.sap.com/docs/SAP_ERP/75c4b203fca64320b998cc04e2eb1468/899bc7536e8e2a4be10000000a174cb4.html)
6. [SAP Help - Using Selection options and Multiple Selection](https://help.sap.com/docs/SAP_NETWEAVER_AS_ABAP_FOR_SOH_740/b1c834a22d05483b8a75710743b5ff26/67bac6f956184ecdba2f9bc3cf718b84.html)
7. [SAP Help - Batch Handling](https://help.sap.com/docs/SAP_ERP/072e1e902dfa4546970c7966a47c42da/3506b853ff98b44ce10000000a174cb4.html)
8. [SAP Learning - Using Classic Stock Lists and Document Lists](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/using-classic-stock-lists-and-document-lists)
9. [SAP Help - Reporting in Inventory Management](https://help.sap.com/docs/SAP_ERP/486a00b003484f8e982245cb8d61a3bd/5863bd534f22b44ce10000000a174cb4.html)

## ME53N - Display Purchase Requisition (zobrazenie nákupnej požiadavky) 📝

Nákupná požiadavka (Purchase Requisition, PR) je interná požiadavka na obstaranie materiálu alebo služby. Môže vzniknúť ručne alebo z plánovania MRP; sama osebe ešte nie je záväznou objednávkou odoslanou dodávateľovi. ME53N slúži na prehliadanie jej údajov.

![ME53N - menu Purchase Requisition](images/purchasing/01_me53n_menu.png)

**Cesta:** Logistics > Materials Management > Purchasing > Purchase Requisition > ME53N - Display.

| Položka | Účel |
|---|---|
| ME51N - Create | Založenie novej požiadavky. |
| ME52N - Change | Zmena existujúcej požiadavky. |
| ME53N - Display | Zobrazenie existujúcej požiadavky. |
| MEMASSRQ - Mass Maintenance | Hromadná údržba nákupných požiadaviek. |
| Release | Schvaľovanie alebo uvoľnenie podľa platného procesu. |
| List Displays | Prehľady a zoznamy. |
| Follow-On Functions | Nadväzujúce funkcie, napríklad spracovanie požiadavky. |

![ME53N - Display Purchase Req. - prázdna obrazovka](images/purchasing/02_me53n_display.png)

### Záhlavie a položky PR

Obrazovka **Display Purchase Req.** pozostáva z hlavičky, prehľadu položiek a detailu položky. Na zábere je **Texts** otvorené a **Header note** označené. Textové pole je prázdne, rozbaľovací režim **Continuous-tex...** predstavuje formát zobrazovaného textu. Stĺpec **Any te...** je vizuálne skrátený; bez nápovedy neurčujeme jeho plný názov. V spodnej časti je **Item Detail** zbalený.

| Viditeľný stĺpec | Význam |
|---|---|
| Stat... | Stav položky alebo indikátor hlásenia; presný plný názov prípadne overte tooltipom. |
| Item | Číslo položky požiadavky. |
| A | Account Assignment Category, kategória účtovného priradenia. |
| I | Item Category, typ položky (napr. materiál alebo služba podľa konfigurácie). |
| Material | Interné číslo materiálu. |
| Short Text | Stručný opis požadovaného materiálu alebo služby. |
| Quantity / Un | Požadované množstvo a merná jednotka. |
| C | Skrátená hlavička; môže označovať kategóriu dátumu dodania. V konkrétnom klientovi overte nápovedou, nespoliehajte sa len na písmeno. |
| Deliv.Date | Požadovaný dátum dodania. |
| Matl Group | Skupina materiálu alebo služby. |
| Plant / Stor. Loc. | Závod a skladové miesto. |
| PGr | Purchasing Group, nákupná skupina. |
| Requisnr. | Requisitioner, zadávateľ požiadavky. |
| TrackingNo | Identifikátor na interné sledovanie požiadavky. |
| Des.Vendor | Desired Vendor, požadovaný dodávateľ. |
| Fix. Vend. | Fixed Vendor, pevne určený dodávateľ. |

**Horná lišta:** Menu, Back, Exit, Cancel a System slúžia na navigáciu; **Document Overview On** otvára prehľad dokladov, **Create** prechádza k založeniu, **Display/Change** prepína režim, **Other Purchase Requisition** umožňuje vybrať iný konkrétny doklad, **Help** otvára nápovedu, **Personal Setting** používateľské nastavenia. **Default Values** nastavuje navrhované hodnoty pri relevantnom spracovaní. Ikony bez textových popisov identifikujte tooltipom, najmä pred použitím funkcií, ktoré môžu upravovať dokument.

Pre čisto zobrazovacie cvičenie zvoľte **Other Purchase Requisition**, vyberte existujúcu autorizovanú požiadavku a rozbaľte Item Detail. Porovnajte požadované množstvo, termín, závod a zdroj obstarania. Dodaná snímka nemá načítaný doklad, preto neobsahuje číslo, množstvo ani dodávateľa.

## ME23N - Display Purchase Order (zobrazenie nákupnej objednávky) 🛒

Nákupná objednávka (Purchase Order, PO) je doklad obstarania pre dodávateľa s konkrétnymi podmienkami, položkami, množstvami a termínmi. Môže vzniknúť s odkazom na PR, zmluvu či iný zdroj alebo bez predchádzajúceho dokladu podľa schváleného procesu. ME23N zobrazuje existujúcu objednávku; nejde o vytvorenie ani odoslanie objednávky.

![ME23N - menu Purchase Order](images/purchasing/03_me23n_menu.png)

**Cesta:** Logistics > Materials Management > Purchasing > Purchase Order > ME23N - Display.

| Prvok | Význam |
|---|---|
| Create | Priečinok funkcií vytvorenia PO; štandardná transakcia ME21N. |
| ME22N - Change | Zmena PO. |
| ME23N - Display | Zobrazenie PO. |
| ME24 - Maintain Supplement | Údržba doplňujúcich údajov nákupnej objednávky. |
| MEMASSPO - Mass Maintenance | Hromadná údržba PO. |
| Release | Schvaľovanie/uvolnenie objednávky. |
| List Displays / Reporting | Prehľady a reporty. |
| Inbound Delivery | Príjmové dodávky. |
| Follow-On Functions / Messages | Nadväzujúce funkcie a výstupné správy. |

![ME23N - Display Purchase Order, otvorená Communication](images/purchasing/04_me23n_communication.png)

### Hlavička objednávky a komunikácia

Na snímke je karta **Communication** otvorená, doklad nie je načítaný. Pole **Vendor** identifikuje dodávateľa a **Doc. date** dokladový dátum; oba sú prázdne.

| Anglická karta | Čo sa v nej zvyčajne kontroluje |
|---|---|
| Delivery/Invoice | Dodacie a fakturačné podmienky hlavičky. |
| Conditions | Cenové podmienky. |
| Texts | Texty objednávky. |
| Address | Adresné údaje relevantné pre hlavičku dokladu. |
| Communication | Komunikačné údaje a referencie. |
| Partners | Partnerské funkcie. |
| Additional Data | Doplňujúce údaje. |
| Org. Data | Nákupná organizácia, skupina, účtovný okruh podľa dokladu. |
| Status | Stav spracovania. |
| Payment Processing | Údaje súvisiace so spracovaním platby podľa konfigurácie. |

| Pole otvorenej karty Communication | Význam |
|---|---|
| Salesperson | Kontaktná osoba predaja dodávateľa. |
| Telephone | Telefónne číslo kontaktu. |
| Dial | Pokus o vytočenie cez podporovanú integráciu klienta; v cvičení ho nepoužívame. |
| Language | Jazyk komunikácie. |
| Your Reference | Referencia obchodného partnera. |
| Our Reference | Vlastná referencia. |

### Prehľad položiek PO

| Viditeľný stĺpec | Význam |
|---|---|
| Sta... / Itm | Stav a číslo položky. |
| A / I | Kategória účtovného priradenia / typ položky. |
| Material / Short Text | Identifikátor materiálu a stručný opis. |
| PO Quantity / OUn | Objednané množstvo a objednávková jednotka. |
| C / Deliv. Date | Skrátená kategória (overte tooltip), dátum dodania. |
| Net Price / Curren... | Čistá cena a mena. |
| Per / OPU | Cenové množstvo a objednávková cenová jednotka. Cena sa interpretuje spolu s jednotkou a hodnotou Per, nie automaticky ako cena jedného kusa. |
| Matl Group / Plnt | Skupina materiálu / závod. |
| Stor. Location / Batc... | Skladové miesto / šarža, ak je relevantná. |

Na hornej lište **Other Purchase Order** vyberá existujúci doklad, **Document Overview On** zobrazí prehľad, **Print Preview** náhľad tlačového výstupu, **Messages** výstupné správy, **Help** nápovedu, **Personal Setting** používateľské nastavenia. **Create** a **Display/Change** môžu prejsť do iného režimu, preto ich pri zobrazení nepoužívajte. Dolná časť **Item Detail** rozbaľuje detail označenej položky, **Addl Planning** je na snímke neaktívne.

Prakticky porovnajte PR a nadväzujúcu PO v schválenom výukovom systéme. Overte dodávateľa, objednané množstvo, termín, cenu a jednotku. Záznam o príjme tovaru a faktúre overte v relevantných detailoch dokladu, ak existujú. Dodané snímky však nepreukazujú žiadnu konkrétnu objednávku, cenu ani dodávateľa.

## MB51 - Material Document List (zoznam materiálových dokladov) 📋

MB51 poskytuje prehľad zaúčtovaných pohybov materiálu podľa kritérií. Na rozdiel od MMBE, ktoré zobrazuje stav zásob, MB51 pomáha vysvetliť, akými dokladmi sa zásoby menili.

![MB51 - menu Material Documents](images/purchasing/05_mb51_menu.png)

**Cesta:** Logistics > Materials Management > Inventory Management > Environment > List Displays > MB51 - Material Documents.

| Viditeľná transakcia | Význam |
|---|---|
| MB51 - Material Documents | Zoznam materiálových dokladov. |
| MR51 - Accounting Document for Material | Súvisiace účtovné doklady materiálu. |
| MBAL - Archived Material Documents | Archivované materiálové doklady. |
| MBSM - Cancelled Material Documents | Stornované materiálové doklady. |
| MBGR - Reason for Movement | Prehľad podľa dôvodu pohybu. |

![MB51 - Material Document List, výberová obrazovka](images/purchasing/06_mb51_initial.png)

### Item Data

| Pole | Význam |
|---|---|
| Material | Číslo materiálu; využite vstupnú nápovedu alebo špecifikujte interval. |
| Plant / Storage Location | Závod a skladové miesto. |
| Batch | Šarža. |
| Vendor / Customer | Identifikátor dodávateľa / odberateľa v kontexte pohybu. |
| Movement Type | Druh pohybu materiálu, ktorý určuje charakter zaúčtovania. |
| Special Stock | Indikátor špeciálnej zásoby. |

### Header Data, Display Options a Data Source

| Pole | Význam |
|---|---|
| Posting Date | Účtovný dátum pohybu, nie nutne dátum fyzického príjmu či zadania dokladu. |
| User Name | Používateľ, ktorý pohyb zaúčtoval; v ukážke je prázdny. |
| Trans./Event Type | Typ transakcie alebo udalosti materiálového dokladu. |
| Reference | Referenčné číslo alebo externá referencia z hlavičky, ak existujú. |
| Layout | Varianta rozloženia zoznamu; nemá význam pohybu. |
| Database | Vyhľadanie v databáze; na snímke zaškrtnuté. |
| Short Documents | Zobrazenie skrátených záznamov dostupných pre archivované materiálové doklady, ak sú udržiavané. |
| Reread Short Docs In Archive | Opätovné čítanie archivovaných dokladov podľa dostupnosti archívu. |
| Archive Infostruct. | Informačná štruktúra archívu používaná pri relevantnom vyhľadávaní. |

Polia s **to** umožňujú interval; žltá šípka otvorí Multiple Selection. Horná lišta obsahuje obvyklé navigačné funkcie, **Save as Variant...**, **Get Variant...**, **Execute** a **Program Documentation** (nápoveda k reportu). Na snímke nie je vyplnený žiadny doklad ani filter, preto nemáme výsledné pohyby.

**Praktický postup:** v autorizovanom výukovom systéme vyberte existujúci materiál, závod a úzky interval Posting Date. Spustite Execute a čítajte typ pohybu, množstvo s mernou jednotkou a dokladové číslo. Príklady bežných štandardných pohybov podľa SAP dokumentácie sú 101 (príjem tovaru s odkazom na objednávku) a 102 (storno príslušného príjmu); ide o všeobecnú ilustráciu, nie o hodnoty z dodaného zobrazenia. Pri analytike nezapočítajte storná ako ďalšie nezávislé príjmy.

### Cvičenia k nákupným a materiálovým dokladom 🧩

1. Ktorá transakcia zobrazuje internú požiadavku a ktorá objednávku?
2. Ktoré tri hlavné oblasti rozhrania PR alebo PO kontrolujete?
3. Prečo pri Net Price kontrolujete aj Currency, Per a objednávkovú cenovú jednotku?
4. Ak chcete zistiť, prečo sa zmenila skladová zásoba, kedy použijete MB51 namiesto MMBE?
5. Ako sa líši Posting Date a Doc. date?
6. Dokazujú prázdne snímky, že konkrétna objednávka alebo pohyb existuje?

<details>

<summary>✅ Zobraziť správne odpovede / Show answers</summary>

1. ME53N zobrazuje PR; ME23N zobrazuje PO.
2. Hlavičku, prehľad položiek a detail vybratej položky.
3. Cena sa môže vzťahovať na viac jednotiek, inú cenovú jednotku a konkrétnu menu, preto bez kontextu nie je jednotková cena jednoznačná.
4. MMBE ukazuje stav; MB51 prehľad zaúčtovaných materiálových pohybov, teda doklady, ktorými sa stav mohol meniť.
5. Posting Date určuje účtovný dátum pohybu; Doc. date je dátum dokladu. Môžu sa líšiť.
6. Nie. Treba načítať existujúci doklad alebo vyhodnotiť report v schválenom systéme.

</details>

### Oficiálne zdroje SAP k ME53N, ME23N a MB51

1. [Creating, Changing, and Displaying a Purchase Requisition (ME51N, ME52N, ME53N)](https://help.sap.com/docs/SAP_ERP_SPV/967e1c2a6a8c4183b7e07d28e7574445/c680b65334e6b54ce10000000a174cb4.html)
2. [SAP Learning - Creating a Purchase Requisition with Source Determination](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/creating-a-purchase-requisition-with-source-determination)
3. [General Display Functions in Purchasing (MM-PUR)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/8a57feade137489098f59374c06f1e0e/a806b753128eb44ce10000000a174cb4.html)
4. [Purchasing Applications in Single-Screen Transactions](https://help.sap.com/docs/SAP_ERP_SPV/967e1c2a6a8c4183b7e07d28e7574445/787db65334e6b54ce10000000a174cb4.html)
5. [SAP Learning - Using Advanced Transaction for Purchase Order Creation](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/using-advanced-transaction-for-purchase-order-creation)
6. [SAP Learning - Posting a Goods Receipt with Reference](https://learning.sap.com/courses/inventory-management-and-physical-inventory-in-sap-s-4hana/posting-a-goods-receipt-with-reference)
7. [Reporting in Inventory Management (MB51)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/91b21005dded4984bcccf4a69ae1300c/5863bd534f22b44ce10000000a174cb4.html)
8. [Display Function for Archived Material Documents (MM-IM)](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/af9ef57f504840d2b81be8667206d485/3981c1536ca9b54ce10000000a174cb4.html)
9. [Material Document - posting date and movement type](https://help.sap.com/docs/SAP_SUS_SDI/b15a1be1941c44d4be60ba206536283d/4330561ee32b46e8b2f45a0acd6d4570.html)

**Súvisiaci modul:** [SAP PP - TOP T-Code CS03, CA03, MD04, MD13 a CO03](../SAP_PP_Production_Planning/SAP_PP_TOP_Transakcne_Kody.md) vysvetľuje nadväzujúce výrobné a plánovacie transakcie.
