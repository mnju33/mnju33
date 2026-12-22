![Minju Cho · Analog IC Design · Oscillators and clock generation](quadrature.svg)

I design **high-frequency clock circuits and oscillators**. I use circuit simulations to analyze signal timing and study how component placement and routing affect circuit performance.

![01 · Quadrature clock · Simulation at approximately 16 GHz](clock.svg)

### Keeping two clock signals a quarter cycle apart

At 16 GHz, one clock cycle lasts 62.5 ps. To maintain a 90° phase difference, the rising edges of the two signals need to be **about 15.6 ps apart**.

- I designed a ring oscillator that locks to an external reference and analyzed how reference signal strength affects phase error.
- I measured the time between rising edges in simulated waveforms and calculated how far the phase difference deviated from 90°.

![02 · LC-VCO tank · 8–10 GHz design target](tuning.svg)

### Designing for an 8–10 GHz tuning range

For a MIPI display interface, I calculated the capacitance range needed to tune an LC oscillator from 8 to 10 GHz. I then compared component options to balance **tuning range and energy loss**.

- I varied the dimensions of voltage-controlled capacitors (varactors) and simulated how process variations affected their performance.
- I used EMX to compare losses across metal stacks and checked component placement and pin order in **597 capacitor bank layouts**.

---

**Tools**　`Spectre`　`EMX`　 **Verification**　`LVS`　`PEX`
