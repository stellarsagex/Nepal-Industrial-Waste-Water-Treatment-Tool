# Nepal Industrial Wastewater Treatment Tool

**A techno-economic screening tool and digital twin that evaluates 138 treatment-train configurations and ranks the feasible ones against the Nepal Gazette industrial effluent discharge standards.**

> Status: working prototype. Screening-level estimates, not a substitute for detailed design or pilot testing.

---

## Why this exists

Industrial corridors in Nepal, such as the Birgunj–Pathlaiya belt (tanneries, electroplating, textile dyeing, metal processing), must meet national effluent discharge standards. Meeting them means choosing a treatment train: a sequence of physical, chemical and biological units, each with its own removal performance, land footprint, energy demand, chemical dosing, sludge production, capital cost and operating cost.

That choice is hard to make early, for three reasons:

1. **The design space is large.** Dozens of unit combinations can reach compliance on paper, and the cheapest, smallest or lowest-energy option is rarely obvious.
2. **Early estimates are slow and scattered.** Preliminary sizing and costing usually live in one-off spreadsheets or consultant reports, so comparing alternatives means redoing the work.
3. **Small and medium enterprises cannot afford trial and error.** For SMEs on tight margins, building the wrong plant is a wasted capital investment, and an undersized one still fails the discharge standard.

[For the readers: Please do search on the number of industries or industrial estates in scope, or a documented compliance gap in Nepal.]

## What this tool does

This project began as a quick techno-economic estimator for engineers. It grew into a digital twin of the treatment plant: for a given influent, it simulates every candidate train end to end and returns a ranked shortlist.

For each configuration, the framework:

- **Simulates** pollutant removal through each unit in sequence (e.g. COD, BOD, TSS, color).
- **Verifies chemical mass balances** across the train.
- **Sizes the assets** (reactor volume, land area) and estimates chemical dose, sludge production and energy demand.
- **Costs the plant** (CAPEX and OPEX) using centralized, editable pricing.
- **Checks compliance** against the Nepal Gazette Generic Industrial Effluent Discharge Standards.
- **Ranks feasible trains** across multiple objectives.

In total, **138 unique process configurations** are evaluated per run.

## Results


### Top-ranked trains by industry

I checked this model for a water treatment system for a medium scale woollen garment dyeing factory.

## How it works

```
Influent characteristics
        |
        v
optimizer/train_generator.py   -> builds candidate treatment trains (138 configurations)
        |
        v
simulator/process_simulator.py -> runs each train through the unit models (UNIT_REGISTRY)
        |                          mass balance, removals, sludge, energy, chemicals
        v
units/*.py + config/*.py       -> unit sizing models, design criteria, economics
        |
        v
Compliance check + ranking     -> Nepal Gazette discharge standards, multi-objective ranking
```

### Repository layout

| Path | Role |
|---|---|
| `units/` | One Python class per process unit, following a common interface (volume, land, removals, chemical dose, sludge, energy, CAPEX, OPEX) |
| `config/design_criteria.py` | Raw sizing and performance assumptions per unit |
| `config/economics.py` | Centralized chemical and equipment pricing |
| `simulator/process_simulator.py` | Runs a train and registers units in `UNIT_REGISTRY` |
| `optimizer/train_generator.py` | Generates candidate trains and enforces process-safety ordering rules |
| other miscellaneous folders  |

## Quick start

```bash
git clone https://github.com/stellarsagex/Nepal-Industrial-Waste-Water-Treatment-Tool.git
cd Nepal-Industrial-Waste-Water-Treatment-Tool
pip install -r requirements.txt     # [INSERT: confirm file name / dependencies]
python [INSERT entry-point script]  # [INSERT: how to choose an industry / influent]
```


## Extending the tool

New process units (for example, an advanced oxidation module using Fenton's reagent) plug in through five files.

## Assumptions and limitations

- **Screening level.** Outputs support early comparison of alternatives. They do not replace detailed design, pilot testing or site-specific costing.
- **Assumption-driven.** Removal efficiencies, sizing criteria and prices live in `config/` and come from. Review them before relying on any ranking.
- **Not yet validated against operating plants.**
- **Cost data.** Prices are from 2026 and should be updated for current conditions.
- **Built with AI assistance.** The digital twin was developed using AI tools, with engineering review of the structure and outputs. Mass-balance closure checks, hand calculations for selected units, were validated personally.

## Future prospects

1. **Validation with real plant data.** Calibrate removal and cost assumptions against measured influent/effluent data and as-built costs from Nepali plants.
2. **Uncertainty and sensitivity analysis.** Replace single-point estimates with ranges (e.g. Monte Carlo on removal efficiency and prices) so rankings state how confident they are.
3. **More units and reuse pathways.** Add advanced oxidation, heavy-metal polishing and reuse/zero-liquid-discharge options, plus resource recovery (e.g. chromium recovery for tanning and pigment use).
4. **Chemistry-aware modeling.** Couple the unit models to PHREEQC speciation for scaling, precipitation and sludge-chemistry predictions, building on related work in [Automated-Water-Treatment-RO-Dosage](https://github.com/stellarsagex/Automated-Water-Treatment-RO-Dosage).
5. **Live digital twin.** Connect the simulator to plant telemetry (MQTT / Node-RED) so the same model that designs a plant can monitor and tune it.
6. **Accessible interface.** A web front end so engineers and SME owners can enter influent data and get a ranked shortlist without running code.
7. **Regional adaptation.** Swap in other national discharge standards and cost tables so the framework can serve other countries.

## Author

**Saksham Shrestha**, Environmental Engineering, Kathmandu University.
GitHub: [stellarsagex](https://github.com/stellarsagex) | Email: sakshamdase@gmail.com
