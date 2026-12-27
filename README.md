# 🧪 SAP Moduly Lab

Praktické vzdelávacie laboratórium pre podnikové moduly **SAP ERP a SAP S/4HANA**. Obsahuje vysvetlenia podnikových procesov, prehľady kmeňových dát, transakcií a SAP Fiori aplikácií, úlohy konzultantov a modelové cvičenia s kontrolou výsledkov.

## 🗂️ Moduly SAP

| Modul | Oblasť | Materiály |
|---|---|---|
| 🏭 **SAP PP** (Production Planning) | Plánovanie a riadenie výroby | [SAP PP - praktický sprievodca a cvičenia](SAP_PP.md) |
| 📦 **SAP MM** (Materials Management) | Nákup a materiálové hospodárstvo | Pripravuje sa |
| 🛒 **SAP SD** (Sales and Distribution) | Predaj a distribúcia | Pripravuje sa |
| 💰 **SAP FI** (Financial Accounting) | Finančné účtovníctvo | Pripravuje sa |
| 📊 **SAP CO** (Controlling) | Náklady a controlling | Pripravuje sa |
| ✅ **SAP QM** (Quality Management) | Riadenie kvality | Pripravuje sa |

## 🔗 Prepojenie modulov v podniku

```mermaid
flowchart TD
    SD["🛒 SD: Predajný dopyt"] --> PP["🏭 PP: Plán výroby"]
    PP --> MM["📦 MM: Komponenty a zásoby"]
    PP --> EX["⚙️ Realizácia výroby"]
    MM --> EX
    EX --> QM["✅ QM: Kontrola kvality"]
    EX --> CO["📊 CO: Náklady"]
    MM --> FI["💰 FI: Účtovné doklady"]
    EX --> FI
    QM --> OUT["📦 Hotový výrobok"]
    classDef module fill:#e7f2ff,stroke:#0969da,color:#172033,stroke-width:2px;
    classDef product fill:#e4f6ed,stroke:#087844,color:#172033,stroke-width:2px;
    class SD,PP,MM,EX,QM,CO,FI module;
    class OUT product;
```

Diagram je zjednodušený príklad výrobného podniku. Prepojenia, účtovné zápisy a kontrola kvality závisia od konkrétnej konfigurácie.

## 🚀 Rýchly štart

1. Otvorte [SAP PP](SAP_PP.md) a prejdite výrobné scenáre.
2. Vyberte si cvičenie a oboznámte sa s modelovými vstupmi.
3. Najprv pracujte so zobrazením dát a výpočtami mimo systému.
4. Ak máte oprávnené výukové SAP prostredie s modulom PP, overte transakcie alebo Fiori aplikácie pre svoju verziu a rolu.
5. Porovnajte výsledky s kontrolným riešením.

> [!IMPORTANT]
> Repozitár neobsahuje SAP softvér, licencie, heslá ani prístupové údaje. Neposkytuje prístup do ERP. Všetky cvičenia používajú fiktívne dáta a zmeny vykonávajte iba v schválenom výukovom prostredí.

## 🖥️ SAP GUI, Fiori a lokálne laboratórium

Klasické transakcie SAP GUI a moderné aplikácie SAP Fiori nenahrádzajú jedna druhú automaticky. Ich dostupnosť závisí od nasadenia (SAP ERP, SAP S/4HANA On-Premise, Private Edition alebo Public Edition), konkrétnej verzie a používateľskej roly.

Samostatný [SAP Lab](https://github.com/miroslav-reiter/sap-lab) sa venuje inštalácii SAP NetWeaver AS ABAP Developer Edition (MiniSAP). Ide o vývojové laboratórium, nie o plnohodnotné ERP prostredie s výrobnými modulmi.

## 📚 Oficiálne zdroje

- [SAP Learning - What is SAP S/4HANA Manufacturing](https://learning.sap.com/courses/applying-business-processes-in-production-planning-and-manufacturing-operations/what-is-sap-s-4hana-manufacturing_e287259e-1495-4384-a1cb-d77c107646d0)
- [SAP Learning - Production Planning (SAP S/4HANA Cloud Public Edition)](https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-public-edition-manufacturing-production-planning)
- [SAP Fiori Apps Reference Library](https://fioriappslibrary.hana.ondemand.com/)
- [SAP Help Portal](https://help.sap.com/)

SAP a SAP S/4HANA sú označenia spoločnosti SAP SE. Materiály sú nezávislé výukové podklady, nie oficiálna dokumentácia alebo certifikačný materiál spoločnosti SAP.
