# IEC 60320 Connector Reference (EN / 中文)

Quick engineering reference for common **IEC 60320** appliance couplers (`C5/C6`, `C7/C8`, `C13/C14`, `C15/C16`, `C19/C20`, `C21/C22`): current/voltage ratings, maximum pin temperatures, standard sheet references, and typical applications.

**Maintained by:** [CPENT Electronics (Global English Site)](https://new.cptele.com/) · [科普特电子中文站](https://www.cptele.com/) (AC power cord, IEC 60320 connector & custom cable harness manufacturer in Shenzhen, China).
*Disclaimer: Compiled from public IEC 60320 standard summaries for quick reference. Always verify final design selections against the official IEC 60320-1:2021 / IEC 60320-3 standard text and manufacturer datasheets.*

**License:** CC BY 4.0

---

## Quick Comparison Table (IEC 60320-1 / IEC 60320-3)

| Connector (Cord) | Inlet (Equipment) | IEC Rating | Max Pin Temp | Standard Sheet (IEC 60320-3) | Typical Applications |
|---|---|---|---|---|---|
| **C5** | **C6** | 2.5 A / 250 V~ | 70 °C | Sheet C5 / C6 | Laptop power bricks ("cloverleaf / Mickey Mouse"), small appliances |
| **C7** | **C8** | 2.5 A / 250 V~ | 70 °C | Sheet C7 / C8 | Class II power adapters, audio/video gear ("figure-8") |
| **C13** | **C14** | 10 A / 250 V~ | 70 °C | Sheet C13 / C14 | Desktop PCs, monitors, servers, UPS, office equipment |
| **C15** | **C16** | 10 A / 250 V~ | **120 °C** | Sheet C15 / C16 | Electric kettles, PoE network switches, high-temp equipment |
| **C19** | **C20** | 16 A / 250 V~ | 70 °C | Sheet C19 / C20 | High-power servers, data center PDUs, heavy UPS |
| **C21** | **C22** | 16 A / 250 V~ | **155 °C** | Sheet C21 / C22 | Very high-temperature / high-power appliances |

> **Key engineering note:** **C13 and C15** share nearly identical outer dimensions, except C15 has a notch and is rated to **120 °C** (a C15 cord fits a C14 inlet, while a C13 cord cannot fit a C16 high-temp inlet). **C19/C20** is for **16 A** loads.

## 4-Step Selection Checklist

1. **Identify the equipment inlet** (`C6` / `C8` / `C14` / `C16` / `C20` / `C22`).
2. **Match current & voltage rating** (connector rated current must be ≥ equipment rated current; check UL vs. IEC current ratings for North America vs. EU/Asia).
3. **Verify pin temperature class** (`70 °C` cold vs. `120 °C` hot `C15/C16` vs. `155 °C` very hot `C21/C22`).
4. **Pair with the destination market AC plug & certification** (e.g., Schuko CEE 7/7 + VDE for Germany/EU, BS 1363 for UK, NEMA 5-15P + UL/ETL for US/Canada, JIS + PSE for Japan, AS/NZS + SAA for Australia).

## Machine-Readable Data

- [`data/connectors.csv`](data/connectors.csv) — structured CSV for scripts and BOM verification.

## Primary Standards

- **IEC 60320-1:2021** — Appliance couplers for household and similar general purposes — Part 1: General requirements
- **IEC 60320-2-2** — Interconnection couplers for household and similar equipment
- **IEC 60320-3** — Standard sheets and gauges

---

## 中文速查（IEC 60320 常用连接器）

- **C5/C6（2.5A / 70°C）**：俗称“梅花口 / 米老鼠口”，常见于笔记本电源适配器；
- **C7/C8（2.5A / 70°C）**：俗称“八字口”，常见于两芯不接地电源适配器与小型家电；
- **C13/C14（10A / 70°C）**：俗称“品字口”，常见于台式机、显示器、服务器与 UPS；
- **C15/C16（10A / 120°C）**：耐高温品字口（带防呆凹槽），常见于电水壶与高发热网络交换机；
- **C19/C20（16A / 70°C）**：俗称“大方口”，常见于大功率服务器与机房 PDU；
- **C21/C22（16A / 155°C）**：超高温大功率设备。

> 维护方：[科普特电子 CPENT（全球英文站）](https://new.cptele.com/) · [中文官网](https://www.cptele.com/)。本表用于工程师与采购快速核对，不替代标准原文与具体料号规格书。

## Engineering BOM & Safety Certificate Lookup · 安规工程料号核查

- **[EU Schuko (VDE / KEMA-KEUR) & US NEMA 5-15 (c-ETL-us) Engineering BOM & Certificate Verification Guide](./docs/eu-schuko-vde-and-us-nema-etl-bom-guide.md)** — Component-level cert numbers (`VDE 40056729`, `VDE 40057746`, `KEMA-KEUR 35-146621`, `c-ETL-us 5029463`), official lookup portals, and copy-ready sample RFQ checklist.
