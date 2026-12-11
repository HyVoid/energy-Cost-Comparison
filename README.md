# Industrial Energy TCO Calculator & Fuel Cost Comparison Excel Template (Natural Gas vs. LPG vs. Electricity vs. Diesel)

<img width="2880" height="1228" alt="Industrial Energy TCO Calculator and Fuel Cost Comparison Dashboard Preview" src="https://github.com/user-attachments/assets/869c90a4-4548-491b-b4ae-65b7bca29c50" />

![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Format](https://img.shields.io/badge/Format-Excel%20Workbook%20(.xlsx)%20%2B%20Browser%20Trial-success)
![Use Case](https://img.shields.io/badge/Use%20Case-Boiler%20vs%20Heat%20Pump%20TCO%20%26%20Fuel%20Switching-orange)
![Focus](https://img.shields.io/badge/Focus-Useful%20Energy%20Cost%20(LCOH)%20%26%20CAPEX%20Recovery-informational)

An **Industrial Energy Total Cost of Ownership (TCO) Calculator and Fuel Cost Comparison Excel Template (`.xlsx`)** designed to compare **Natural Gas, LPG (Propane), Electricity (Heat Pumps / Electric Heating), and Diesel** on an apples-to-apples delivered useful energy basis (cost per Useful GJ, MMBtu, and kWh). Built for plant managers, mechanical and process engineers, procurement teams, and financial analysts, the workbook combines fuel heating values, boiler thermal efficiency or heat pump COP, upfront infrastructure CAPEX recovery, fixed monthly utility charges, and maintenance costs into a single economic ranking.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/energy-Cost-Comparison/) — Explore a representative fuel-cost comparison workflow in your browser to see how the decision logic works. This browser trial demonstrates the core problem-solving process; it does not include the full workbook structure, multi-layer parameter governance, or complete Excel analysis capabilities.

**Use the Excel workbench:** [Get the Industrial Energy TCO & Fuel Cost Comparison Excel Workbook (`.xlsx`)](https://www.theseusworkshop.com/l/wanpmw?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=industrial-energy-tco) — Run the full offline analysis on your own utility tariffs and vendor quotes, test sensitivity scenarios, and save unlimited project cases locally.

---

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience that walks through a representative fuel-comparison flow so you can see how useful energy normalization and TCO ranking work before committing to a spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete, local analysis tool containing all nine structured worksheets—including separated input, parameter, calculation, sensitivity, dashboard, and governance layers.

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) |
|---|:---:|:---:|
| **Best For** | Exploring the core TCO comparison concept and testing illustrative numbers | Running full facility fuel-switching, boiler replacement, and CAPEX approval analyses on real quotes |
| **Access & Format** | Free browser walkthrough (no installation or account required) | Local Microsoft Excel `.xlsx` file (available via [Theseus Workshop](https://www.theseusworkshop.com/l/wanpmw?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=industrial-energy-tco)) |
| **Privacy / Offline Use** | Runs in a web browser; use synthetic or non-confidential test values | Runs fully offline on your local computer; your utility bills and vendor quotes stay in your own files |
| **Save & Reuse Project Cases** | Session-based trial only; not designed for multi-project archiving | Save unlimited project copies, track revisions, and reuse as a standardized internal template |
| **Core Fuel & Efficiency Normalization** | Representative workflow for comparing Natural Gas, LPG, Electricity, and Diesel | Full dynamic calculation engine covering fuel calorific values, boiler efficiency (%), and heat pump COP |
| **Infrastructure CAPEX & CRF Amortization** | Basic demonstration of capital cost impact | Dedicated `Infrastructure Assumptions` sheet with automated Capital Recovery Factor (CRF) / `PMT()` amortization |
| **Fixed Utility Tariffs & Annual O&M** | Simplified summary view | Full tracking of monthly fixed demand/network charges and annual maintenance rates alongside variable fuel burn |
| **Multi-Scenario Sensitivity Analysis** | Limited to manual spot adjustments | Dedicated `Sensitivity` worksheet tracking economic ranking shifts across fuel price scenarios |
| **Executive Dashboard & Governance Sheets** | Basic visual output | Structured `Dashboard`, `Assumption Register`, `Home` navigation, and `User Guide` worksheets for auditability |
| **Formula Transparency & Customization** | Fixed web interface | Unlocked Excel formulas (`MAP`, `LAMBDA`, `BYROW`, `PMT`, `RANK.EQ`) you can inspect, audit, and adapt |

*Note: Exact pricing, delivery details, and commercial terms for the Excel workbook are listed on the [official product page](https://www.theseusworkshop.com/l/wanpmw?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=industrial-energy-tco).*

---

## What It Helps You Track

Comparing raw fuel prices from utility bills often leads to poor capital decisions because electricity is billed in kWh, natural gas in $\text{m}^3$ or Therms/MMBtu, and diesel or propane in liters, gallons, or kg. This workbook resolves the core analytical questions behind **boiler replacement**, **industrial fuel switching**, and **heat pump electrification**:

| User Question / Cost Pain Point | What the Workbook Handles | Result or Decision Supported |
|---|---|---|
| **How do I compare confusing fuel units (kWh vs. $\text{m}^3$ vs. Liters vs. MMBtu)?** | Standardizes physical billing units using fuel calorific values (Lower Heating Value), boiler thermal efficiency (%), and electric heat pump COP. | Outputs apples-to-apples **Cost per Delivered Useful Energy (Levelized Cost of Heat / LCOH per Useful GJ)** across all four fuels. |
| **Is an industrial heat pump actually cheaper to run than a gas boiler?** | Separates combustion efficiency loss from heat pump Coefficient of Performance (COP) while combining electricity tariffs, gas rates, and equipment CAPEX. | Reveals the exact **OPEX-vs.-CAPEX trade-off** and shows whether a higher COP offsets a higher per-unit electricity tariff. |
| **Should we pay upfront infrastructure CAPEX to switch fuels?** | Consolidates pipeline trenching, electrical transformer upgrades, pressure regulation, or LPG/diesel storage tanks and amortizes them via WACC and lifespan. | Converts one-time installation quotes into an **Equivalent Annualized CAPEX** that compares directly against yearly fuel savings. |
| **Are fixed utility fees and maintenance distorting our operating budget?** | Tracks variable fuel consumption alongside monthly fixed utility connection/demand charges and annual O&M maintenance budgets. | Produces a full-absorption **Annual Total Cost of Ownership (TCO)** rather than an incomplete fuel-only estimate. |
| **Will our chosen fuel stay cheapest if energy prices move?** | Links all downstream calculations to centralized parameter tables and runs scenario matrices in the `Sensitivity` sheet. | Identifies **break-even price thresholds** and tests whether the top-ranked option stays optimal under market volatility. |

At its core, the model answers one commercial question:

> **"Once we combine fuel prices, equipment conversion efficiency, upfront infrastructure CAPEX, fixed utility fees, and maintenance, which heating option actually costs the least per year to own and operate?"**

---

## Quick Start Workflow

The Excel workbook separates raw project inputs from engineering parameters, calculation formulas, and executive outputs so you can complete a structured fuel comparison in four steps:

### Step 1: Define Baseline Heating Demand & Financial Parameters (`Project Input`)
Enter four project-level assumptions from your facility records:
- **Annual Useful Heating Demand** (in Useful GJ/year or MWh/year, converted automatically)
- **Annual Plant Operating Hours** (hours/year)
- **Discount Rate / WACC (%)** (your cost of capital or hurdle rate)
- **Equipment Lifespan / Amortization Period** (e.g., 10, 15, or 20 years)

### Step 2: Enter Local Fuel Tariffs, Efficiency Ratings & Infrastructure Quotes (`Fuel Assumptions` & `Infrastructure Assumptions`)
Update the centralized parameter sheets with your local rates and vendor quotations:
- **Commercial Fuel Prices:** Natural gas rate, bulk LPG / propane price, industrial electricity tariff, and diesel price.
- **Equipment Performance:** Combustion boiler thermal efficiency (%) and electric heat pump COP.
- **Capital & Fixed Costs:** Upfront equipment and infrastructure CAPEX, monthly fixed utility connection/demand charges, and annual maintenance rates.

### Step 3: Review the Automated TCO Breakdown & LCOH Ranking (`Calculation Engine` & `Dashboard`)
Inspect the calculated outputs without manually rebuilding formulas:
- **Required Annual Physical Fuel Volume** (in billing units and standardized GJ)
- **Annualized CAPEX vs. Variable Fuel, Fixed Utility, and O&M OPEX Split**
- **Normalized Cost per Delivered Useful GJ (LCOH)**
- **Side-by-Side Economic Ranking** across Natural Gas, LPG, Electricity, and Diesel

### Step 4: Stress-Test Energy Price Scenarios & Document Assumptions (`Sensitivity` & `Assumption Register`)
Review how ranking positions shift when gas, electricity, diesel, or LPG tariffs move up or down, and record quote sources and engineering notes in the `Assumption Register` before sharing the `Dashboard` for CAPEX review.

> **Browser Demo vs. Full Excel Scope:** You can try Steps 1–3 with simplified representative inputs in the [Interactive Browser Trial Experience](https://hyvoid.github.io/energy-Cost-Comparison/). Complete infrastructure CAPEX modeling, multi-scenario sensitivity tables, assumption governance, and saved project workbooks require the [Excel Workbook (`.xlsx`)](https://www.theseusworkshop.com/l/wanpmw?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=industrial-energy-tco).

---

## The Business Logic & Methodology

### The Industry Logic Behind Industrial Heating TCO (and 4 Costly Blind Spots)

> **Core Principle:** A factory does not buy fuel for its own sake—it buys *delivered useful heat* over the life of an asset. Raw fuel quotes cannot rank heating technologies reliably until conversion efficiency, capital recovery, fixed utility charges, and price sensitivity are evaluated on a single lifecycle basis.

Most commercial heating budgets go off track because of four recurring analytical blind spots:

#### 1. The "Raw Fuel Price" Blind Spot
- **What happens in practice:** A procurement team compares quoted unit tariffs (electricity per kWh, gas per $\text{m}^3$, diesel per liter, LPG per kg) and shortlists the fuel that looks cheapest per unit.
- **Why the common approach fails:** Different fuels carry different heating values, and heating systems convert fuel at vastly different efficiencies. A combustion boiler running at $80\%$ thermal efficiency loses $20\%$ of purchased fuel energy as flue and thermal waste, whereas an industrial heat pump with a COP of $3.2$ delivers $3.2$ units of useful heat per $1$ unit of electricity consumed.
- **The consequence:** Inefficient options appear artificially cheap while high-COP electric options are dismissed prematurely, leading to suboptimal fuel selection and higher annual energy bills.
- **How this workbook addresses it:** The `Fuel Assumptions` and `Calculation Engine` sheets convert every option into **Cost per Delivered Useful Gigajoule** before any commercial ranking is calculated.

#### 2. The "Cheap Fuel, Expensive Pipe" Blind Spot
- **What happens in practice:** An engineering estimate compares annual fuel bills and selects piped natural gas or an electric heat pump while treating pipeline trenching, substation upgrades, or storage tank installation as separate one-off capital budgets.
- **Why the common approach fails:** Even when upfront CAPEX is considered, dividing CAPEX by a simple payback period or straight-line lifespan ignores the time value of money (corporate WACC or financing interest).
- **The consequence:** Capital-intensive fuel switches look artificially profitable in operational reviews and run into pushback during financial/CFO approval—or tie up capital that never earns back its hurdle rate.
- **How this workbook addresses it:** The workbook consolidates all technology-specific infrastructure quotes in `Infrastructure Assumptions` and applies the standard **Capital Recovery Factor (CRF)** via Excel's `PMT()` logic:

$$\text{Annualized CAPEX} = \text{CAPEX} \times \frac{r(1+r)^n}{(1+r)^n - 1}$$

where $r$ is the annual discount rate (WACC) and $n$ is the capital recovery period in years. This translates upfront CAPEX into an equivalent annual cost directly comparable to yearly OPEX.

#### 3. The "Hidden Utility Bill" Blind Spot
- **What happens in practice:** Budgets model only metered fuel burn ($P \times Q$) and omit monthly fixed grid/pipeline tariffs and equipment servicing.
- **Why the common approach fails:** Industrial energy contracts include recurring non-volumetric charges—such as electrical peak kW demand charges, natural gas capacity reservation fees, meter fees, and annual burner or compressor maintenance—that apply regardless of output swings.
- **The consequence:** Real-world annual operating expenditure exceeds the approved budget, eroding expected fuel-switching savings.
- **How this workbook addresses it:** The `Calculation Engine` combines **Annualized CAPEX + Variable Fuel Cost + Annual Fixed Utility Charges + Annual Maintenance (O&M)** into one consolidated **Annual TCO**.

#### 4. The "Single-Price Gamble" Blind Spot
- **What happens in practice:** A 15-year boiler or heat pump commitment is justified using a single snapshot of today's utility rates.
- **Why the common approach fails:** Electricity tariffs, natural gas contracts, LPG regional pricing, and diesel markets shift frequently, and carbon pricing can change relative spreads over an asset's lifetime.
- **The consequence:** An option that leads by a narrow margin today can fall to second or third place after a modest tariff shift.
- **How this workbook addresses it:** Because every downstream metric references centralized parameter tables, the `Sensitivity` sheet recalculates total cost and ranking stability across multiple price scenarios automatically.

---

### Why Understanding Useful-Energy TCO Is Easy — But Applying It Yourself Breaks Down

On paper, calculating $\text{TCO} = \text{Annualized CAPEX} + \text{Annual OPEX}$ sounds straightforward. In practice, building and maintaining a multi-fuel comparison model from scratch breaks down because several technical and financial variables must remain synchronized across four incompatible fuel systems:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
|---|---|---|
| **Mixed Physical Units & Heating Values** | Mixing kWh, $\text{m}^3$, liters, kg, MWh, and GJ across rows introduces silent unit-conversion errors or hard-coded constants that are hard to audit. | Centralizes unit conversion rules and Lower Heating Values in `Project Input` and `Fuel Assumptions`, normalizing all outputs to Useful GJ. |
| **Dual Conversion Logic (Boiler % vs. Heat Pump COP)** | Combustion systems divide demand by efficiency ($< 100\%$), while heat pumps divide demand by COP ($> 1.0$). Manual copy-paste formulas often invert or conflate the two regimes. | Uses dynamic `MAP()`, `LAMBDA()`, and `IF()` logic in `Fuel Assumptions` to apply the correct conversion formula automatically per technology type. |
| **Fragmented Infrastructure CAPEX Items** | Pipeline connections, electrical upgrades, pressure regulators, and tanks are often added as ad-hoc rows that get missed when summing CAPEX or recalculating amortization. | Aggregates technology-specific infrastructure line items dynamically via `BYROW()` and `SUM()` in `Infrastructure Assumptions` before feeding `PMT()`. |
| **Coupled CAPEX, Discount Rate & Lifespan** | Changing the WACC or depreciation period requires updating separate formulas across multiple tabs, often leaving stale numbers on summary charts. | Links `Project Input` named ranges directly to the `Calculation Engine`, updating annualized CAPEX, TCO, and LCOH across every fuel simultaneously. |
| **Invalid Inputs Causing Silent Errors** | Entering a $0\%$ efficiency, negative tariff, or blank COP can trigger `#DIV/0!` cascades or misleading zero-cost rankings that look valid at a glance. | Enforces explicit input validation rules across demand, hours, WACC, lifespan, prices, efficiencies, COP, CAPEX, and maintenance rates. |
| **Ranking Instability Across Price Scenarios** | Testing "what if gas rises or power drops?" typically forces users to duplicate sheets, breaking cross-sheet references and manual sort orders. | Uses dynamic arrays and `RANK.EQ()` in the `Sensitivity` layer to recalculate economic rankings cleanly without duplicating the model. |

---

### Everyday DIY Spreadsheets vs. This Workbook

An experienced engineer or analyst can build a custom TCO sheet from scratch given enough time. The difference is how consistently the model holds up when tariffs, quotes, and reviewers change:

| Real-World Challenge | Common DIY / Manual Approach | How This Workbook Handles It |
|---|---|---|
| **Initial Setup & Unit Conversion** | Researching calorific values, building conversion columns, and verifying unit math from scratch for each project. | Pre-structured `Fuel Assumptions` and `Calculation Engine` sheets standardize energy normalization immediately while keeping assumptions editable. |
| **Updating Vendor Quotes & Utility Rates** | Editing hard-coded cells across multiple calculation tabs and manually checking that charts and totals stayed linked. | Single-source parameter layers (`Project Input`, `Fuel Assumptions`, `Infrastructure Assumptions`) cascade updates automatically to the `Dashboard`. |
| **Evaluating Heat Pumps Alongside Boilers** | Maintaining separate workbooks or bespoke workarounds for combustion efficiency versus electric COP. | Evaluates Natural Gas, LPG, Electricity (Heat Pump/Electric), and Diesel side by side inside one consistent calculation engine. |
| **Sensitivity & Break-Even Checks** | Saving multiple file versions ("Gas_High_v2.xlsx") and manually copying outputs into a comparison table. | Built-in `Sensitivity` sheet runs structured scenario checks and displays ranking shifts automatically. |
| **Review, Auditability & Handover** | Formulas buried in unformatted grids with no record of where fuel prices or efficiency figures came from. | Separates presentation (`Dashboard`) from logic (`Calculation Engine`) and includes `Assumption Register` and `User Guide` sheets to support review—while leaving final assumptions and commercial judgment firmly under user control. |

---

## Who Uses It & Supported Scenarios

### Intended Users
- **Facility Managers, Plant Supervisors & Operations Leads:** Compare total annual heating costs when evaluating boiler replacement or switching away from Diesel or bulk LPG.
- **Mechanical, Process & Plant Engineers:** Translate thermal demand (GJ or MWh), boiler efficiency, and heat pump COP into standardized financial comparisons for capital requests.
- **Financial Analysts & CAPEX Controllers:** Audit engineering vendor proposals using consistent WACC discounting, CRF capital recovery, and full-absorption OPEX breakdowns.
- **Commercial HVAC, Boiler & Heat Pump Sales Engineers:** Walk prospective clients through lifecycle operating cost vs. upfront equipment trade-offs during feasibility discussions.
- **Industrial Energy Buyers & Procurement Specialists:** Normalize competing quotes from gas utilities, propane distributors, diesel suppliers, and electric utilities into a single Cost per Useful GJ benchmark.
- **Energy Auditors, Sustainability Advisors & EPC Bidding Teams:** Support Pre-FEED feasibility studies, industrial decarbonization business cases, and technical-commercial bid comparisons.

### Supported Decision Scenarios
- **Industrial Heat Pump vs. Natural Gas Boiler:** Test whether a high-COP electric heat pump offsets higher electricity tariffs and electrical upgrade CAPEX compared to a condensing or standard gas boiler.
- **Diesel or Bulk LPG to Piped Natural Gas Conversion:** Evaluate whether annual fuel savings justify upfront municipal gas pipeline connection and trenching CAPEX under your company's WACC and payback horizon.
- **Multi-Fuel Unit & Quote Normalization:** Convert quotes priced in kWh, $\text{m}^3$, liters, kg, MWh, and GJ into one comparable Cost per Delivered Useful GJ metric.
- **Tariff Volatility Stress-Testing:** Check whether a preferred fuel choice remains cost-effective if natural gas, electricity, or oil prices fluctuate.

### Scope Boundaries & Limitations
This workbook is designed for **steady-state annual thermal energy TCO screening, fuel switching evaluation, and conceptual/Pre-FEED capital comparison** across Natural Gas, LPG, Electricity, and Diesel. Out of the box, it is **not** intended as:
- A dynamic hourly/sub-hourly thermal load or weather-bin simulation model (e.g., seasonal COP curves or time-of-use hourly dispatch optimization).
- A mechanical equipment sizing or detailed thermodynamic process engineering tool.
- A full corporate tax, accelerated depreciation, or jurisdiction-specific carbon credit/subsidy accounting model (though users can adapt the unlocked workbook to add local tax or incentive lines).

---

## Technical Details

<details>
<summary><strong>Expand for workbook architecture, data flow, example scenario, formula reference, and validation rules</strong></summary>

### Workbook Architecture

The Excel workbook uses a layered architecture that separates user inputs, centralized engineering and financial assumptions, calculation logic, sensitivity testing, executive presentation, and governance. Every downstream calculation references upstream parameter sheets rather than hard-coded constants.

```text
                 Project Inputs
                        |
                        v
             Project Input Parameters
                        |
                        v
          Fuel & Infrastructure Assumptions
                        |
                        v
             Calculation Engine (TCO)
                        |
          +-------------+-------------+
          v                           v
Sensitivity Analysis          Executive Dashboard
          |                           |
          +-------------+-------------+
                        v
               Commercial Recommendation
```

| Layer | Primary Worksheets | Responsibility |
|---|---|---|
| Navigation | `Home` | User orientation and workflow navigation |
| Input Layer | `Project Input` | Facility-specific thermal demand, operating hours, WACC, and amortization period |
| Parameter Layer | `Fuel Assumptions`, `Infrastructure Assumptions` | Centralized fuel prices, heating values, efficiencies/COP, CAPEX, fixed charges, and O&M rates |
| Calculation Layer | `Calculation Engine` | Useful energy conversion, annual physical fuel consumption, annualized CAPEX, TCO, LCOH, and ranking |
| Analysis Layer | `Sensitivity` | Multi-scenario fuel price testing and economic ranking stability |
| Presentation Layer | `Dashboard` | Executive decision-support summary and visual breakdown |
| Governance Layer | `Assumption Register`, `User Guide` | Audit trail for input sources and operating instructions |

### Information Flow

```text
Project Inputs
      |
      v
Engineering Assumptions
      |
      v
Physical Energy Conversion
      |
      v
Annual Fuel Consumption
      |
      v
Operating Cost (Variable Fuel + Fixed Charges + O&M)
      |
      v
Infrastructure CAPEX & Annualized Capital Recovery
      |
      v
Annual Total Cost of Ownership (TCO)
      |
      v
Normalized Cost per Useful Energy (LCOH)
      |
      v
Economic Ranking & Sensitivity Stability
```

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/energy-Cost-Comparison/`) implements a simplified, client-side web walkthrough of the core fuel-normalization and TCO logic for interactive exploration. It does not replicate the nine-worksheet Excel architecture, `Infrastructure Assumptions` itemized aggregation, `Sensitivity` scenario matrix, `Assumption Register`, or local `.xlsx` saving/export workflows.

---

### Illustrative Example Scenario

*The following scenario is an illustrative example demonstrating how the workbook evaluates competing technologies under shared assumptions:*

A food manufacturing facility plans to replace its aging steam generation system and identifies four technically feasible options:
- Natural Gas Boiler
- LPG Boiler
- Electric Heat Pump
- Diesel Boiler

**Shared Project Inputs:**
- Annual Thermal Demand: **18,000 Useful GJ**
- Operating Hours: **5,200 hours/year**
- Discount Rate (WACC): **8%**
- Capital Recovery Period: **15 years**

Looking solely at unit fuel prices, the procurement team initially favors Natural Gas. Once all four options are evaluated inside the workbook, the `Calculation Engine` computes required physical fuel consumption after efficiency/COP, annual fuel expenditure, monthly fixed utility fees, required infrastructure CAPEX, annual maintenance, annualized CAPEX via `PMT()`, total annual TCO, normalized cost per Useful GJ, and overall economic ranking.

In this illustrative case, although the Electric Heat Pump purchases higher-priced energy per unit, its substantially higher COP reduces purchased energy volume enough to offset both electricity rates and higher upfront infrastructure CAPEX. Meanwhile, the Diesel option requires comparatively low upfront infrastructure CAPEX but ranks as the most expensive lifecycle option once annual fuel expenditure is included.

---

### Formula Reference

#### `Project Input` Sheet
| Formula / Feature | Purpose |
|---|---|
| `IF()` | Unit conversion between MWh and Useful GJ |
| Data Validation | Input integrity enforcement |
| Named Ranges | Centralized parameter referencing across downstream sheets |

#### `Fuel Assumptions` Sheet
| Formula / Feature | Purpose |
|---|---|
| `MAP()` | Dynamic evaluation across each fuel option |
| `LAMBDA()` | Consistent conversion logic applied across rows |
| `IF()` | Separates combustion efficiency (%) logic from Electric Heat Pump COP logic |

#### `Infrastructure Assumptions` Sheet
| Formula / Feature | Purpose |
|---|---|
| `BYROW()` | Aggregates infrastructure investment items by technology |
| `SUM()` | Consolidates total upfront CAPEX |
| Dynamic Arrays | Automatically expands aggregations when infrastructure items are added |

#### `Calculation Engine` Sheet
| Formula / Feature | Purpose |
|---|---|
| `MAP()` | Computes annual physical fuel consumption |
| `PMT()` | Calculates annualized infrastructure CAPEX using WACC and amortization period |
| Dynamic Arrays | Calculates variable fuel, fixed utility, and O&M operating costs |
| `RANK.EQ()` | Generates automatic economic ranking |
| Array Arithmetic | Computes Normalized Cost per Useful GJ (LCOH) |

#### `Sensitivity` Sheet
| Formula / Feature | Purpose |
|---|---|
| Dynamic Arrays | Generates multi-scenario price sensitivity matrices |
| Parameter References | Links directly to central parameter sheets |
| Ranking Functions | Tracks recommendation stability as energy prices change |

---

### Input Validation Rules

| Field | Validation Rule | Error Behavior |
|---|---|---|
| Annual Useful Energy | Must be $> 0$ | Calculation blocked |
| Operating Hours | Positive numeric value | Warning displayed |
| Discount Rate (WACC) | $0\%$ to $100\%$ | Invalid percentage rejected |
| Amortization Period | Positive integer | Annualization disabled until corrected |
| Fuel Price | Cannot be negative ($\ge 0$) | Cost calculations suspended |
| Equipment Efficiency | Between $0\%$ and $100\%$ | Validation warning |
| Heat Pump COP | Must be $> 0$ | Electricity calculations prevented |
| Infrastructure CAPEX | Cannot be negative ($\ge 0$) | Annualized CAPEX unavailable |
| Monthly Fixed Charge | Cannot be negative ($\ge 0$) | Annual TCO warning |
| Maintenance Rate | Between $0\%$ and $100\%$ | O&M calculation warning |

### Software Compatibility Note

Because the Excel workbook uses modern dynamic array and lambda functions (`MAP()`, `LAMBDA()`, `BYROW()`), **Microsoft 365** or **Excel 2021+** (with dynamic array and `LAMBDA` support) is recommended for full automated functionality.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** Use the **Report a bug** issue form under this repository's **Issues** tab (include your workbook version, affected worksheet or workflow step, expected vs. actual result, and reproducible steps).
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, utility bills, plant operating records, customer or facility identifiers, supplier tariffs under NDA, or confidential equipment quotations in public GitHub issues or discussions. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—check the current implementation before testing and use synthetic data whenever uncertain.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Industrial Energy TCO & Fuel Cost Comparison Excel Workbook](https://www.theseusworkshop.com/l/wanpmw?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=industrial-energy-tco)
- **Browse all toolkits:** [Theseus Workshop](https://www.theseusworkshop.com/)

### Companion Tools

If your energy evaluation is part of a broader industrial engineering or capital project workflow, these adjacent tools cover related decisions:

- **[DIN-743-Shaft-Calculations](https://github.com/HyVoid/DIN-743-Shaft-Calculations)** — Evaluates industrial shaft design strength and fatigue safety factors according to DIN 743 calculation standards.
- **[construction-estimating](https://github.com/HyVoid/construction-estimating)** — Standardizes capital project and facility construction tender estimating while building reusable cost libraries.
- **[aia-construction-cost-tracker-excel](https://github.com/HyVoid/aia-construction-cost-tracker-excel)** — Compares capital project estimates against actual tracked costs throughout execution using AIA-standard formats.
- **[construction-project-management-excel](https://github.com/HyVoid/construction-project-management-excel)** — Integrates capital project budgets, approved change orders, actual costs, progress billing, and cash flow into one control framework.

---

## License

The files in this repository are licensed under the **Apache License 2.0**.

You are free to use, modify, and adapt repository materials covered by this license for personal or commercial purposes in accordance with the terms of the Apache License 2.0. Please include a copy of the license with any redistribution or derivative work. If any packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your project planning clearer, smoother, and more rewarding.
