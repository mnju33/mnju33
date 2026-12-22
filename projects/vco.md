[← Minju Cho](https://github.com/mnju33)　 /　 [Quadrature clock](qll.md)　 /　 **02**

![LC-VCO tank · 8–10 GHz design target](../tuning.svg)

# Designing an LC tank for an 8–10 GHz oscillator

I worked on the resonant tank of a voltage-controlled oscillator for a MIPI display interface. My goal was to cover the target frequency range while keeping energy loss low. I followed the design from an ideal capacitance calculation through layout generation, parasitic extraction, and electromagnetic simulation.

## Turning a frequency target into a capacitance budget

For a fixed inductance, the required tank capacitance varies with the inverse square of frequency. I used that relationship to estimate how much capacitance the tuning elements needed to provide.

![Ideal tank capacitance relative to 10 GHz. At 8 GHz the tank needs 1.56 times as much capacitance, and at 9 GHz it needs 1.23 times as much.](capacitance.svg)

The low end of the band needs about **56% more total capacitance** than the high end. That includes fixed capacitance from devices and routing. Every contribution that stays constant uses part of the budget at 10 GHz, where the total must be smallest.

## Comparing the schematic with the layout

I automated the layout of voltage-controlled capacitors, or varactors, and swept their dimensions. For each candidate, I checked that the layout matched the schematic and simulated its behavior across process corners and tuning voltages.

The reference cell showed why the endpoints matter. After extraction, both the minimum and maximum capacitance shifted upward by nearly the same amount. The difference between them barely changed, yet the tuning ratio fell. Routing losses also reduced the quality factor (Q), a measure of how efficiently the device stores energy.

| Design check | What I learned |
| --- | --- |
| Capacitance at both voltage limits | A similar tuning span can still move the oscillator away from its target band. |
| Quality factor across process corners | A high-Q device may provide too little capacitance for the required range. |
| Metal stack comparison in EMX | With geometry held constant, the tested stacks showed little difference near the operating band. |

## Checking 597 capacitor bank layouts

I screened individual capacitor geometries by capacitance and Q. I kept candidates that covered distinct capacitance values so that very similar devices would not dominate the comparison.

I then generated **597 bank layouts** and checked placement, spacing, and pin order. During review, I found that some labels did not correspond to physical pins. I rebuilt the layouts with explicit pins and checked their positions before comparing extraction results.

## What remains to verify

The extraction setup affected the apparent loss. I would first check that the simulation ports match the corrected layout, then refine the electromagnetic mesh until the results stabilize. The final step is to feed the extracted values back into the tuning budget and check coverage across process corners.

**8–10 GHz is the design target.** The results here describe component simulations and layout checks. Full-oscillator validation remains open.

---

[← Previous project · Quadrature clock](qll.md)　 ·　 [All projects](https://github.com/mnju33)
