# EU Schuko (VDE / KEMA-KEUR) & North America NEMA 5-15 (c-ETL-us) Power Cord Engineering BOM & Certificate Verification Guide
# 出口德国/欧洲（VDE/KEMA）与北美（c-ETL-us）电源线工程料号与安规证书核查对照表

> **Last Verified**: `2026-12-05`  
> **Scope**: Real, component-level safety certificate lookup guide for hardware/compliance engineers sourcing **EU Schuko (CEE 7/7) + IEC C13** and **USA/Canada (NEMA 5-15P) + IEC C13** AC cord sets.  
> **Disclosure**: Representative manufacturer SKUs and verified certificate records below are drawn from consulting client **Shenzhen Coptic Electronics Co., Ltd (CPENT)** ([new.cptele.com](https://new.cptele.com/)) with manufacturing site **Wuzhou Coptic Electronics Co., Ltd.**. Engineers must always verify current active status directly on official VDE, DEKRA/KEMA, and Intertek ETL directories before production release.

---

## 1. Why compliance engineers verify **three separate certificates** per cord set

A finished AC power cord set consists of **three regulated parts**:
1. **Wall Plug** (e.g., CEE 7/7 Schuko or NEMA 5-15P)
2. **Flexible Cord / Cable** (e.g., `H05VV-F 3G0.75/1.0/1.5 mm²` or `SJT 18/16/14 AWG × 3C`)
3. **Appliance Coupler** (e.g., IEC 60320 C13 / C5 / C7)

In European (VDE/KEMA) and North American (UL/ETL) compliance audits, checking a generic "CE/VDE" logo on a brochure fails immediately. Procurement and safety engineers need the **exact model code, standard edition, certificate/control number, holder/factory entity, and official registry lookup URL**.

---

## 2. Reference SKU #1 — Germany / EU Schuko Cord Set (`CPT-15` + `H05VV-F` + `CPT-03` C13)

- **Reference Manufacturer Product Page**: [CPT-15 EU Schuko Power Cord (EN)](https://new.cptele.com/products/ac-power-cords/cpt-15-eu-schuko-plug/) · [中文页](https://new.cptele.com/zh/products/ac-power-cords/cpt-15-eu-schuko-plug/)
- **Target Markets**: Germany, Netherlands, France, Austria, Belgium, Nordic countries, Spain, Italy, and EU Type E/F markets.
- **Typical Cord-Set Rating**: **250 V AC, 10 A** (limited by IEC 60320 C13 coupler; CEE 7/7 plug rated up to 16 A 250 V~).

| Component | Model / Wire Spec | Certification Mark & Cert No. | Issuing Body & Standard | Certificate Holder / Factory | Official Verification Portal |
|---|---|---|---|---|---|
| **Plug (CEE 7/7 Type E/F)** | `CPT-15` (16 A, 250 V~, Std Sheet VII / VIIa) | **KEMA-KEUR `35-146621`** (issued `2024-09-11`) | DEKRA Certification B.V. (Arnhem, NL) — `IEC 60884-1`, `NEN 1020:2019`, `DIN VDE 0620-2-1:2021-02` | Holder: `Shenzhen Coptic Electronics Co., Ltd.` / Factory: `Wuzhou Coptic Electronics Co., Ltd.` | [DEKRA Certified Products ↗](https://www.dekra-product-safety.com/en/certified-products) |
| **Flexible Cable** | `H05VV-F 2...5 × 0.75...2.5 mm²` / `H03VV-F` | **VDE `40056729`** (issued `2023-04-24`) | VDE Prüf- und Zertifizierungsinstitut GmbH (Offenbach, DE) — `DIN EN 50525-2-11 (VDE 0285-525-2-11):2012-01` | Holder: `Shenzhen Coptic Electronics Co., Ltd` / Factory ref. `30027302`: `Wuzhou Coptic Electronics Co., Ltd.` | [VDE Approved Products Search ↗](https://www.vde.com/tic-en/marks-and-certificates/vde-approved-products/search) |
| **IEC Coupler (C13)** | `CPT-03` (10 A, 250 V~, Std Sheet C13, straight) | **VDE `40057746`** | VDE Prüf- und Zertifizierungsinstitut GmbH (Offenbach, DE) — `DIN EN IEC 60320-1` | Holder: `Shenzhen Coptic Electronics Co., Ltd` / Factory ref. `30027302`: `Wuzhou Coptic Electronics Co., Ltd.` | [VDE Approved Products Search ↗](https://www.vde.com/tic-en/marks-and-certificates/vde-approved-products/search) |

> **Engineering Check for Germany/EU**: For a standard 1.5 m–2.0 m 10 A IT/appliance cord, specify `H05VV-F 3G0.75 mm²` (≤2 m) or `H05VV-F 3G1.0 mm²` (>2 m or heavier loads). Always verify the molded jacket print matches VDE file `40056729`.

---

## 3. Reference SKU #2 — USA / Canada Grounded Cord Set (`CPT-14` + `SJT` + `CPT-01` / `CPT-02`)

- **Reference Manufacturer Product Page**: [CPT-14 USA/Canada 3-Pin Power Cord (EN)](https://new.cptele.com/products/ac-power-cords/cpt-14-usa-3-pin-plug/) · [中文页](https://new.cptele.com/zh/products/ac-power-cords/cpt-14-usa-3-pin-plug/)
- **Target Markets**: United States & Canada (c-ETL-us listed to UL & CSA standards).
- **Typical Cord-Set Rating**: **125 V AC, 10 A / 13 A / 15 A** (depending on AWG gauge & appliance coupler; 20 A option via `CPT-14A` NEMA 5-20P).

| Component | Model / Wire Spec | Certification Mark & Control No. | Issuing Body & Standards | Certificate Holder / Factory | Official Verification Portal |
|---|---|---|---|---|---|
| **Plug (NEMA 5-15P)** | `CPT-14` (and `CPT-13`; `CPT-14A` 20A 125VAC) | **c-ETL-us Control No. `5029463`** (ATM Report `240125167GZU-001`, `2024-05-23`) | Intertek Testing Services NA Inc. — `UL 817:2015 Ed.12+R:2023`, `CSA C22.2#21:2018` | Applicant: `Shenzhen Coptic Electronics Co., Ltd.` / Manufacturer: `Wuzhou Coptic Electronics Co., Ltd.` | [Intertek ETL Listed Directory ↗](https://ramuk.intertekconnect.com/WebClients/ITS/DLP/products.nsf/$$Search?OpenForm) |
| **Flexible Cord** | `SJT` / `SJTW` / `SVT` / `SPT-1/2/3` (18–10 AWG, 60/75/90/105 °C, 300 V, VW-1/FT2) | **c-ETL-us Control No. `5029463`** (ATM Report `240125166GZU-001`, `2024-05-17`) | Intertek Testing Services NA Inc. — `UL 62:2018 Ed.20+R:2023`, `CSA C22.2#49:2018` | Applicant: `Shenzhen Coptic Electronics Co., Ltd.` / Manufacturer: `Wuzhou Coptic Electronics Co., Ltd.` | [Intertek ETL Listed Directory ↗](https://ramuk.intertekconnect.com/WebClients/ITS/DLP/products.nsf/$$Search?OpenForm) |
| **Appliance Coupler** | `CPT-01`, `CPT-02`, `CPT-07` | **c-ETL-us Control No. `5029463`** (ATM Report `240125174GZU-001`, `2024-05-28`) | Intertek Testing Services NA Inc. — `UL 60320-1:2019`, `CSA C22.2#60320-1:2019` | Applicant: `Shenzhen Coptic Electronics Co., Ltd.` / Manufacturer: `Wuzhou Coptic Electronics Co., Ltd.` | [Intertek ETL Listed Directory ↗](https://ramuk.intertekconnect.com/WebClients/ITS/DLP/products.nsf/$$Search?OpenForm) |

> **Engineering Check for US/Canada**: Confirm whether your end-product NRTL lab accepts **c-ETL-us** (Intertek listing to UL 817 / UL 62 / UL 60320-1 — legally equivalent to UL under OSHA NRTL program) or specifically mandates UL file number. Choose `18 AWG` (up to 10 A), `16 AWG` (up to 13 A), or `14 AWG` (up to 15 A), and `105 °C` jacket for warm environments.

---

## 4. Sample RFQ Checklist (Copy & Send to Power Cord Factory / 样品询盘 8 项清单)

```text
1. Target Market & Required Mark: [e.g. Germany/EU (VDE/KEMA-KEUR) or US/CA (c-ETL-us / UL)]
2. Plug End: [e.g. CEE 7/7 Schuko straight/angled or NEMA 5-15P]
3. Connector End: [e.g. IEC 60320 C13 / C5 / C7 / stripped & tinned]
4. Cable Spec & Temp Rating: [e.g. H05VV-F 3G1.0mm² 70°C or SJT 16AWG×3C 105°C VW-1]
5. Total Length & Color: [e.g. 1.8 m, matte black]
6. Rated Voltage / Current: [e.g. 250V 10A or 125V 13A]
7. Compliance Docs Needed: [e.g. PDF copies of plug + cable + coupler certificates, RoHS/REACH]
8. Sample Qty & Pilot Batch: [e.g. 5 pcs engineering samples, 1,000 pcs initial order]
```
