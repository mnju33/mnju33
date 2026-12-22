![Minju Cho · Analog IC Design · Oscillators and clock generation](quadrature.svg)

I design **high-frequency clock circuits and oscillators**. My work spans circuit simulation, automated layout, and electromagnetic analysis. I use timing measurements and extracted device models to check how well a design meets its targets.

## Selected projects

[![01 · Quadrature clock · Simulation at approximately 16 GHz](clock.svg)](https://github.com/mnju33/mnju33/blob/main/projects/qll.md)

### [Quadrature clock design and phase analysis](https://github.com/mnju33/mnju33/blob/main/projects/qll.md)

At 16 GHz, two clock signals need to rise just **15.625 ps apart** to maintain a 90° phase difference. I designed an injection-locked ring oscillator, analyzed the conditions for synchronization, and calculated phase error from simulated waveforms.

[Explore the timing diagram and phase calculations →](https://github.com/mnju33/mnju33/blob/main/projects/qll.md)

---

[![02 · LC-VCO tank · 8–10 GHz design target](tuning.svg)](https://github.com/mnju33/mnju33/blob/main/projects/vco.md)

### [LC-VCO tank design for a MIPI display interface](https://github.com/mnju33/mnju33/blob/main/projects/vco.md)

I translated an **8–10 GHz tuning target** into a capacitance budget, compared device geometries, and checked 597 capacitor bank layouts. Post-layout simulations showed how routing could shift the tuning range even when the capacitance span stayed almost constant.

[Explore the tuning budget and layout verification →](https://github.com/mnju33/mnju33/blob/main/projects/vco.md)

## Tools and methods

| Area | What I do |
| --- | --- |
| Circuit simulation · **Spectre** | Analyze clock timing and compare device behavior across process corners. |
| Layout verification · **Calibre** | Check layout against schematic (LVS) and extract parasitic resistance and capacitance (PEX). |
| Electromagnetic simulation · **EMX** | Compare component losses and check how mesh resolution affects the results. |
