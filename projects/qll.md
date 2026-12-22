[← Minju Cho](https://github.com/mnju33)　 /　 **01**　 /　 [LC-VCO tank →](vco.md)

![Quadrature clock · Simulation near 16 GHz](../clock.svg)

# Keeping two clocks 90° apart

At 16 GHz, a timing shift of just one picosecond moves a clock edge by **5.76°**. I designed and simulated an injection-locked quadrature clock to study how accurately two signals can maintain a quarter-cycle separation.

## From time to phase

I used the interval between rising edges as my measure of phase alignment. At the nominal frequency, each cycle takes 62.5 ps. The second clock should rise 15.625 ps after the first.

![Ideal timing diagram showing two rising edges separated by 15.625 ps within a 62.5 ps cycle](timing.svg)

*Ideal timing at 16 GHz. The diagram illustrates the calculation.*

For each adjacent pair of phases, I divided the edge separation by the simulated period, multiplied by 360°, and subtracted 90°. Using the period from the waveform keeps the calculation valid when the frequency shifts slightly.

| Example at 16 GHz | Edge separation | Phase error |
| --- | ---: | ---: |
| Second edge arrives 0.25 ps early | 15.375 ps | −1.44° |
| Ideal alignment | 15.625 ps | 0° |
| Second edge arrives 0.25 ps late | 15.875 ps | +1.44° |

These examples show the timing sensitivity. I used the same calculation on simulated waveforms and tracked both the mean error and the largest absolute deviation. The mean can hide a pair of edges that shift in opposite directions.

## Separating frequency lock from phase accuracy

**Frequency lock.** I designed a differential ring oscillator and applied an external reference. With phase correction disabled, I swept the reference frequency to identify the interval over which the oscillator stayed synchronized. I also examined how the oscillator bias affected that interval.

**Phase accuracy.** Two clocks can run at the same frequency and still have the wrong spacing. I modeled how the oscillator’s free-running frequency and the strength of the injected signal affected the mean phase error. I then examined how the feedback path converted the phase detector response into a correction voltage.

## Design review

I checked the timing at the output because the path from the oscillator to the load can change the spacing between edges. I compared delay and signal swing as the number of buffer stages changed, then reviewed how process variation and mismatch in the correction loop could affect alignment.

The main design lesson was to report **locking range and phase error separately**. The first describes where the clock stays synchronized. The second describes how precisely the clock divides a cycle inside that range.

*Scope · Circuit simulation and timing calculations. No silicon measurements are reported.*

---

[← All projects](https://github.com/mnju33)　 ·　 [Next project · LC-VCO tank →](vco.md)
