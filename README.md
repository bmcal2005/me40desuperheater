# CO₂–Ammonia Cascade Freezer with Waste-Heat Recovery

<p align="center">
  <img src="figures/cycle_diagram.svg" alt="Two-loop CO2/NH3 cascade cycle" width="620">
</p>

A thermodynamic model of a **100 kW industrial blast freezer** (−20 °C) built as a CO₂/ammonia cascade, for a frozen-food plant in the East Bay. The project answers two questions:

1. **What handoff temperature between the two loops gives the best COP?**
2. **Can the hot ammonia leaving its compressor make the plant's 60 °C sanitation water,** which is currently heated with natural gas?

Final project for ME40 Thermodynamics, UC Berkeley, Fall 2026. Everything is in one Jupyter notebook using [CoolProp](http://www.coolprop.org/) for real-fluid properties.

## Results

| | |
|---|---|
| Optimal handoff (CO₂ condensing) | **−9 °C**, with NH₃ evaporating at −14 °C |
| Cascade COP | **2.04**, about 55% of the Carnot limit (3.74) |
| Compressor power | 48.9 kW: 13.8 kW for CO₂ + 35.1 kW for NH₃ |
| Mass flows | CO₂ 0.39 kg/s, NH₃ 0.105 kg/s |
| NH₃ compressor discharge | **142 °C** |
| Hot water recovered by the desuperheater | **19.5 kW**: 373 L/h heated from 15 to 60 °C |
| Natural gas avoided | about 4,700 therms/yr, or about 25 t CO₂/yr |

- **The optimum is flat.** A −5 °C first guess is only 0.3% worse, so the setpoint is forgiving.
- **Weather matters far more.** COP ranges from 3.06 (15 °C condensing) to 1.73 (45 °C).
- **The desuperheater doesn't change the refrigeration COP.** It only captures superheat the condenser would otherwise dump to the air.

![COP vs handoff temperature and compressor power split](figures/cop_vs_handoff.png)

![T-s diagrams for both loops](figures/Ts_diagrams.png)

## Why two loops

- **CO₂ for the cold side.** CO₂ can't condense above 31 °C, its critical point, so it can't reject heat to outdoor air in a normal cycle. It works well at freezer temperatures and is non-toxic near food.
- **Ammonia for the warm side.** Ammonia is efficient at moderate temperatures and stays in the machine room.
- **The handoff.** The two loops meet in a cascade heat exchanger, where CO₂ condenses and NH₃ evaporates.
  - **Too cold a handoff** overloads the NH₃ compressor.
  - **Too warm a handoff** overloads the CO₂ compressor.
  - **In between,** total power has a minimum.

## Model and assumptions

- Steady state. No pressure drops. Negligible changes in kinetic and potential energy.
- Saturated vapor at evaporator exits and saturated liquid at condenser exits.
- Isenthalpic expansion valves.
- Adiabatic compressors with 75% isentropic efficiency.
- Approaches:
  - 10 K in the freezer evaporator: CO₂ evaporates at −30 °C.
  - 5 K in the cascade heat exchanger.
  - NH₃ condenses at 35 °C: 25 °C design-day air plus a 10 K approach.
- Handoff swept from −25 to 10 °C in 0.25 K steps.
- Desuperheater:
  - Counterflow, with water heated from 15 to 60 °C.
  - 10 K pinch, so the NH₃ is cooled to 70 °C and stays superheated.
  - Replaces an 85%-efficient gas boiler, assuming 6,000 operating h/yr.

**Check:** heat in (100 kW) + compressor work (48.9 kW) = heat rejected by the NH₃ (148.9 kW). The energy balance closes.

The state table at the optimum is in [`data/state_table_optimum.csv`](data/state_table_optimum.csv).

![Desuperheater trade-off vs condensing temperature](figures/desuperheater_tradeoff.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook ME40_cascade_CO2_NH3_desuperheater.ipynb
```

## Limitations and next steps

- Heat-exchanger sizing (UA and cost), plus real pressure drops.
- Variable hot-water demand, which likely needs a storage tank.
- Compressor oil cooling. With an oil-injected screw compressor, much of the compression heat goes to the oil cooler instead.
- Cost and payback estimate.

## Team

Bhavya Mamnani, Miranda Flores, Janak Bhuta. ME40 Thermodynamics, UC Berkeley, Fall 2026.
