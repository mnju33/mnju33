![Minju Cho · Analog IC Design · Clock Generation](quadrature.svg)

I design and simulate high-frequency clock circuits. My projects explore how to keep two clock phases 90° apart and how to tune an LC oscillator across a wide frequency range.

### Selected designs

#### [01　Quadrature clock ↗](https://github.com/mnju33/QLL-Design)

**≈16 GHz simulated operating point** · TSMC 65 nm

I modeled a two-stage differential ring oscillator with injection locking and studied how the output buffer affects swing and delay. An XOR phase detector and charge pump feed the phase error back to the oscillator.

#### [02　LC-VCO tank ↗](https://github.com/mnju33/VCO-Design)

**8–10 GHz design target** · MIPI display interface

I used EMX to compare metal stacks and evaluated 597 capacitor bank layouts for an LC oscillator.

> [Three design questions ↗](https://github.com/mnju33/VCO-Design#three-design-questions)  
> What shapes phase noise, limits output swing, and changes tank Q from one tuning code to the next?
