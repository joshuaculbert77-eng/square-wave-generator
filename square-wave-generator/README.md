# Square-wave generator

My first PCB. It's a little square-wave generator built around a TLC555 that goes from under 1 Hz up to a few hundred kHz. I wanted something simple I'd actually use on my bench, and something I could design, order and solder over winter break.

I did the schematic and layout in KiCad, had the boards made by JLCPCB, got the parts from DigiKey and soldered it myself. Then I tested it with my scope and an ESP32 I set up as a frequency counter.

Joshua Culbert, EE at Texas Tech

![The finished board](images/board-front.jpg)

## What it does

- Three ranges picked with a 2-position DIP switch, plus a knob for fine tuning:
  - both switches off: about 7 kHz to 500 kHz
  - switch 1 on: about 70 Hz to 7 kHz
  - switch 2 on: about 0.7 Hz to 70 Hz
- Runs on anything from 3 to 12 V. There's a Schottky diode on the input so plugging it in backwards doesn't kill it.
- 100 Ω in series with the output, so shorting it to ground is fine.
- Output on a 2-pin header and on red/black test loops that are easy to hook a scope probe onto.
- Green LED for power, yellow LED on the output (you can see it blink on the slow range).
- 60 × 45 mm, 2 layers, all through-hole.

## How it works

The normal 555 astable circuit can't get to 50% duty cycle, because the cap charges through two resistors but only discharges through one. I used the CMOS version (TLC555) and charged the timing cap straight from the output pin through one resistor instead. The output goes nearly rail to rail, so the cap charges and discharges through the same resistance and you get close to 50%.

The cap swings between the 555's two thresholds, ⅓V<sub>CC</sub> and ⅔V<sub>CC</sub>. Charging from ⅓ to ⅔ of the way toward V<sub>CC</sub> takes

$$
t_H = RC\,\ln\!\left(\frac{V_{CC}-\tfrac{1}{3}V_{CC}}{V_{CC}-\tfrac{2}{3}V_{CC}}\right) = RC\ln 2
$$

and discharging back down takes the same time, so

$$
f = \frac{1}{2RC\ln 2} \approx \frac{0.721}{RC}
$$

V<sub>CC</sub> drops out, which is why the frequency barely moves when the supply changes.

R is a 1 kΩ resistor plus the 100 kΩ pot, so 1 kΩ to 101 kΩ. The switch picks C: 1 nF on its own, 1 nF + 100 nF, or 1 nF + 10 µF. That's where the ranges come from. The very top of the fast range comes in under the 721 kHz the formula gives, because at 1 kΩ and 1 nF the chip's own switching delay starts to matter.

## Testing

Everything below is at 5 V with 10X probes on a FNIRSI 1014D, unless I say otherwise.

At 1 kHz on the middle range:

 <img width="800" height="480" alt="mid-1kHz" src="https://github.com/user-attachments/assets/6fe4db1b-bc71-4154-aeb1-36f76892225a" />


<img width="1600" height="960" alt="mid-1khz-measurements" src="https://github.com/user-attachments/assets/a114c76c-efbf-4232-bdbc-a20e22099615" />


| | |
|---|---|
| Frequency | 1.01 kHz |
| Period | 991 µs (523 µs high, 467 µs low) |
| Duty cycle | 52.8% |
| High level | 4.80 V |
| Low level | ~0 V, with a small dip to about −0.15 V right after each falling edge from the probe's ground lead |

This one shows the output (yellow) next to the voltage on the timing cap (blue), on the slow range. You can see the output flip every time the ramp hits the top or bottom:

<img width="800" height="480" alt="Thresholds" src="https://github.com/user-attachments/assets/57f3d11d-c1d1-41a2-866e-291d6dd17f24" />


The ramp averages 2.49 V with 1.68 V peak to peak, so it goes from 1.65 V to 3.33 V. The top should be exactly twice the bottom (⅔ vs ⅓), and I got 2.02. Ignore the CH2 frequency reading in that screenshot. The scope miscounts on the slow ramp, and the real frequency is the 3.84 Hz on CH1.

Still to do: measure the exact ends of each range and see how much the frequency moves between 3 V and 12 V.

### Why it's 52.8% and not 50%

This one surprised me. The math above assumes the output goes all the way up to V<sub>CC</sub>, but it only reaches 4.80 V. The same pin also drives the yellow LED, and that pulls it down a bit. So the cap charges toward a slightly lower voltage, charging takes longer than discharging, and the high time ends up longer.

You can work backward from the measured times. If the output reaches a fraction x of V<sub>CC</sub>,

$$
\frac{t_H}{t_L} = \frac{\ln\!\left(\frac{x-\tfrac{1}{3}}{x-\tfrac{2}{3}}\right)}{\ln 2}
$$

and plugging in $\frac{523\ \mu\text{s}}{467\ \mu\text{s}} = 1.12$ gives x ≈ 0.95. With a supply of about 5 V that's 
roughly 4.8 V, which is what the scope shows. The ESP32 measured 52.5% at 3.3 V, so it's not just a 5 V thing.

### FFT 

<img width="398" height="239" alt="fft" src="https://github.com/user-attachments/assets/6069d3f6-502b-4bbb-9494-9f490187c327" />


This is the scope's FFT of the output at about 1 kHz. Purple is the spectrum and yellow is the signal. The peaks are evenly spaced, one every 1 kHz, so each one is a harmonic of the fundamental.

A perfect 50% square wave only has odd harmonics (1, 3, 5 kHz and so on), and those are the tallest peaks here. The small peaks in between, at 2, 4 and 6 kHz, are even harmonics. They show up because my duty cycle is 52.8% instead of 50%. For a pulse wave with duty cycle D, the size of the nth harmonic goes like

$$
|c_n| \propto \frac{\left|\sin(n\pi D)\right|}{n}
$$

With D = 0.528 the 2nd harmonic comes out to about 9% of the fundamental, and at exactly 50% it would be zero. So the FFT shows the same LED loading problem as the duty cycle section, just from a different angle.

The tallest peaks run off the top of the display, so I can't read their exact heights from this capture.

## ESP32 frequency meter

`firmware/sqgen_meter` is an Arduino sketch that turns an ESP32 into a frequency and duty-cycle meter. It uses the hardware pulse counter for fast signals and times individual edges for slow ones, so it works across all three ranges. It also keeps track of min and max while you sweep the knob.

Wiring: ESP32 3V3 to J1+, GND to J1−, and J2's signal pin through a 2.2 kΩ resistor to D18. Run the board off the ESP32's 3.3 V when you do this, since the ESP32 pins can't take 5 V. Serial Monitor at 115200.

## Files

- `hardware/square_wave_gen/` KiCad project: open `square_wave_gen.kicad_pro`. The parts library (`sqgen.kicad_sym`, `sqgen.pretty/`) is in the same folder, so it opens without any setup
- `fabrication/` Gerbers I sent to JLCPCB and the parts list (`BOM.csv`)
- `firmware/` ESP32 sketch
- `docs/` schematic PDF
- `images/` photos and scope captures

## If you want to build one

Order the board from the Gerbers, buy the parts in the BOM, and solder the short stuff first (resistors, diode, socket, switch, small caps) and the tall stuff last (electrolytics, test loops, headers, pot). LEDs go short leg in the square pad, electrolytics long leg in the square pad. Put the chip in last with the notch matching the silkscreen. First time you power it, use a current limit of about 50 mA. It should only draw a few mA.

Here's the back after soldering. I put my name and the board rev on the silkscreen:

![Back of the board](images/board-back.jpg)

## What I'd change next time

- Drive the output LED with a transistor (or just use a much bigger resistor) so it doesn't load the timing pin and mess with the duty cycle.
- Clean the flux off right away with real isopropyl and a brush. I used a Q-tip and it left white streaks all over the back.

## License

MIT
