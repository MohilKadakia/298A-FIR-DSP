# TinyFIR

## Description

TinyFIR is a 16-tap finite impulse response (FIR) filter. A host loads in 16 coefficients over SPI, then sends signed 8-bit samples on the `ui_in` pins and raises a strobe signal on its own pin so the chip captures each one. Each sample goes through the ALU MAC, which multiplies the samples with the coefficients and adds them up. The filtered result then comes out on `uo_out`.

```text
A[n] = C[0]·x[n] + C[1]·x[n-1] + ... + C[15]·x[n-15]
y[n] = clamp(floor(A[n] / 128), -128, 127)
```

Coefficients are integers from -128 to +128, so each tap weight runs from -1.0 to +1.0 in steps of 1/128. The chip can act as a low-pass, high-pass, band-pass or other filter depending on what coefficients are loaded into the registers. It is built to run at 10 MHz, and designed with a target sample rate of 500 ksps.

## Block diagram

![TinyFIR block diagram](images/block_diagram.png)

Everything in the dashed box is in `fir_core.v`.
The wrapper `project.v` adds the reset synchronizer and maps the pins.

## Pin assignments

| Pin | Direction | Signal | Use |
| --- | --- | --- | --- |
| `ui[7:0]` | in | `sample_in` | signed sample, read only on the capture edge |
| `uo[7:0]` | out | `sample_out` | signed result, held until the next one |
| `uio[0]` | in | `spi_sclk` | |
| `uio[1]` | in | `spi_mosi` | |
| `uio[2]` | out | `spi_miso` | high-Z while CS_n is high |
| `uio[3]` | in | `spi_cs_n` | |
| `uio[4]` | in | `sample_strobe` | asks the chip to capture `ui_in` |
| `uio[5]` | out | `ready` | high when a sample can be sent |
| `uio[6]` | out | `output_valid` | one-clock pulse per result |
| `uio[7]` | out | `saturated` | the last result was clamped |

`uio[7:5]` are always outputs and `uio[2]` is only an output while CS_n is low, so `uio_oe` is `0xE4` during an SPI frame and `0xE0` the rest of the time.

## Modules

### Sample input and control

`strobe_sync` passes `sample_strobe` through a 2-flop synchronizer and turns its rising edge into a one-clock pulse. Its flip-flops reset to 1. This way a strobe that is held high through a reset doesn't count as a strobe request.

`fir_controller` is a one-hot state machine with a 3-bit tap counter.

| State | Code | What happens |
| --- | --- | --- |
| INIT | 000 | after reset, waits until the strobe gets set to low |
| IDLE | 001 | `ready` is high. A strobe edge captures the sample and starts the MAC state |
| MAC | 010 | 8 clock cycles. The tap counter goes from 0 to 7, and two taps get multiplied and added each clock |
| PUBLISH | 100 | 1 clock cycle, loads the output registers with the output, then back to IDLE |

`ready` is bit 0 of the state register, so it is only high if the state machine is in the proper IDLE state and can't be glitched. The FSM is marked to ensure the synthesis keeps this encoding. Any strobe request that arrives when the FSM isn't in the IDLE state is dropped and sets the overrun flag. That way nothing is queued and nothing breaks halfway through a MAC state. Only the rising edge of the strobe counts, so if the strobe is still held high after the MAC finishes, it won't be picked up as a new request.

`sample_history` is a 128-bit shift register holding the last 16 samples, with the newest sample in the low byte. Two 8:1 muxes pick x[n-k] and x[n-k-8] for the current tap slot k. The history can be cleared with a CONTROL write, and if the clear and a capture happen on the same edge, the new sample is kept.

`ui_in` is asynchronous but has no synchronizer. It is only sampled on the capture edge, 2 to 3 clocks after the strobe rises. The host keeps it stable from 1 clock before the strobe until ready falls, so it can't change while it's sampled. Synchronizing the 8 bits separately could tear the word.

`reset_sync` asserts reset right away and releases it on the second clock edge, so every flop leaves reset on the same edge. If a reset happens in the middle of a calculation, the result is thrown away and the coefficients go back to 8. SPI still works while the FSM is waiting in the INIT state.

### ALU

`fir_mac` has two 8x9 signed multipliers feeding into a 20-bit accumulator register. In tap slot k the low multiplier computes x[n-k]\*C[k] and the high one computes x[n-k-8]\*C[k+8]. The two are calculated at the same time, and the two products are added together and then placed into the accumulator. This way 16 taps only takes 8 clocks. The accumulator clears on the capture edge, and if clear and enable are both high, clear wins.

| Value | Bits | Range |
| --- | --- | --- |
| sample x | 8 | -128 to 127 |
| coefficient C | 9 | -128 to +128 |
| one product | 17 | ±16384 |
| sum of the two products | 18 | ±32768 |
| accumulator A | 20 | ±262144 |
| A[19:7] | 13 | ±2048 |
| output y | 8 | -128 to 127 |

Coefficients need 9 bits because +128 (a weight of exactly 1.0) doesn't fit in 8. Sixteen worst-case products add up to exactly 2^18, which needs all 20 accumulator bits. Adding more taps or using wider inputs would mean the accumulator has to get wider too.

`output_stage` takes A[19:7], which is equal to floor(A/128). If bits 19 to 14 of A aren't all equal the value doesn't fit in 8 bits, so the output clamps to 127 or -128 and `saturated` goes high. Dropping the low 7 bits rounds toward minus infinity, which leaves the output 0.5 LSB low on average. For example, A = -1 gives -1 but A = +1 gives 0.

**Boundary cases**

| A | Example | y | saturated |
| --- | --- | --- | --- |
| 16256 | C0 = 128, x = 127 | 127 | 0 |
| 16384 | C0 = -128, x = -128 | 127 | 1 |
| -16384 | C0 = 128, x = -128 | -128 | 0 |
| -16385 | first value that clips on the negative side | -128 | 1 |
| ±262144 | all taps ±128, all samples -128 | 127 or -128 | 1 |

-128 times -128 is the only product that can clip all on its own, since +16384 is just past the top of the output range.

### SPI and coefficient registers

`spi_interface` is an SPI mode 0 slave. SCLK, MOSI and CS_n each go through their own 2-flop synchronizer, and the SCLK edges are detected using the system clock. This way SCLK is never used as a clock for any flops, and the whole chip uses the same 10 MHz clock. A single 16-bit shift register takes in both the command and the data. On a read, the shift register gets loaded with the register value on the 8th SCLK edge and then shifted out on MISO. Every SPI frame is exactly 24 bits long, and the bit counter stops counting at 25. This way a frame that is too long can't wrap back around to 24 and look valid. The MISO output enable is driven straight from the CS_n pin, so MISO lets go of the pin as soon as CS_n goes high.

`coef_regs` holds the 16 coefficients, each 9 bits wide. They all reset to 8 (128/16), which makes the chip a 16-point moving average when reset. It has three read ports, two for the MAC and one for SPI, so reading a coefficient over SPI never gets in the way of a calculation. The registers will store any 9-bit value, and the range check is done in `spi_interface` before the write.

A write only takes effect when CS_n rises, and only if all of these are true.

- The frame had exactly 24 SCLK cycles.
- The reserved bits are 0.
- The address is a COEF register or CONTROL. STATUS, ACC_LO and ACC_HI are read-only.
- A coefficient value is between -128 and +128, or a CONTROL value only uses bits 1 and 0.
- No calculation is running. `calc_active` is high for the 9 clocks of the MAC and PUBLISH states.

If any of these fail, nothing gets written and the write-rejected flag gets set. The flag stays high until the host clears it with a CONTROL write. Since writes and history clears are blocked while `calc_active` is high, a coefficient can never change in the middle of a calculation.

### Reference model, filters and flow

`model/fir_model.py` is a bit-exact Python model of the arithmetic. Each test compares the chip's output against it instead of using hard-coded values. `model/design_filters.py` designs the demo filters with `scipy.signal.remez`, rounds the coefficients to steps of 1/128 and then writes them to `model/filter_coeffs.json`, which is where the demo tests read them from.

## Sample timing

![One sample, recorded from the RTL](images/sample_timing.png)

This is one sample going through the demo low-pass filter, recorded from the RTL simulation. The host raises the strobe at 400 ns, and the sample gets captured on edge A0. Over the next 8 clocks the accumulator goes through 8 partial sums and ends up at 2395. floor(2395/128) = 18, which shows up on `uo_out` at A9 at the same time as `output_valid`. As soon as `ready` falls the host flips `ui_in` to the inverse of the sample. The result is still correct, which shows the sample was captured at A0 and not later.

**Host rules**

For the chip to capture every sample correctly, the host has to follow these rules.

1. Put the sample on `ui_in` at least 1 clock before raising `sample_strobe`.
2. Only raise the strobe while `ready` is high, and keep it high for at least 3 clocks.
3. Keep `ui_in` the same until `ready` falls.
4. Keep the strobe low for at least 3 clocks before sending the next sample.
5. Read `uo_out` when `output_valid` pulses. The value stays there until the next result comes out.

| Interval | Clocks at 10 MHz |
| --- | --- |
| strobe rise to capture | 2 to 3 |
| capture to `output_valid` | 9 |
| strobe rise to `output_valid` | 11 to 12 |
| `ready` low | 9 |
| reset release to `ready` | 6 |
| fastest rate tested while following the rules | 13 per sample (about 769 ksps) |

For comparison, the proposal allowed up to 16 clocks of latency and asked for 500 ksps, which is 20 clocks per sample. Both are met with room to spare.

## SPI

![SPI write and read-back](images/spi_frames.png)

Here COEF15 is written to -128 and then read back at 1 MHz, recorded from the RTL simulation. Every frame is 24 SCLK cycles long, with a command byte first and then a 16-bit data word, sent MSB first. During a write MISO stays low, and between frames it is high-Z. During a read, whatever is on MOSI in the data bytes gets ignored.

The command byte says whether the frame is a read or a write, and which register it is for.

| Command bit | Meaning |
| --- | --- |
| 7 | 1 for read, 0 for write |
| 6 to 5 | reserved, must be 0 |
| 4 to 0 | register address |

| Address | Name | Access | Contents |
| --- | --- | --- | --- |
| 0x00 to 0x0F | COEF0 to COEF15 | R/W | coefficient, -128 to +128, sign-extended to 16 bits |
| 0x10 | STATUS | R | bit 3 overrun, bit 2 write rejected, bit 1 saturated, bit 0 ready |
| 0x11 | CONTROL | W | bit 1 clears the status flags, bit 0 clears the sample history |
| 0x12 | ACC_LO | R | accumulator bits 15 to 0 |
| 0x13 | ACC_HI | R | accumulator bits 19 to 16, sign-extended |
| 0x14 to 0x1F | unused | | writes rejected, reads return 0 |

COEF[k] is multiplied with x[n-k], so COEF[0] goes with the newest sample. The overrun and write-rejected flags are sticky, so they stay set until the host writes CONTROL with bit 1 set. The saturated and ready bits are just copies of their pins. Reading CONTROL always gives 0.

**Examples**

| Operation | MOSI bytes | MISO data |
| --- | --- | --- |
| COEF3 = -5 | `03 FF FB` | |
| COEF0 = +128 | `00 00 80` | |
| COEF15 = -128 | `0F FF 80` | |
| read COEF15 | `8F 00 00` | `FF 80` |
| read STATUS | `90 00 00` | `00 0s` |
| read ACC_LO, A = -260096 | `92 00 00` | `08 00` |
| read ACC_HI, A = -260096 | `93 00 00` | `FF FC` |
| clear history | `11 00 01` | |
| clear flags | `11 00 02` | |

SCLK has to be clk/10 or slower, which is 1 MHz. This is because SCLK goes through the synchronizer, so MISO only changes 2 to 3 system clocks after SCLK falls. At 1 MHz that still leaves the host about 2 clocks of setup time. clk/8 also passes in simulation, but with less margin.

ACC_LO and ACC_HI let the host read the full 20-bit sum. This includes the 7 low bits that the output drops, and the real value of a result that got clipped. The full value is `A = (int16(ACC_HI) << 16) | ACC_LO`, where ACC_LO is treated as unsigned. If `saturated` is low then A fits in 16 bits, so reading ACC_LO as a signed number is enough by itself.

The accumulator holds its value from `output_valid` until the next capture, so the host has to read it before raising the next strobe. A read in the middle of a calculation gives back a partial sum, and there's no way to tell from the value. Reading the accumulator after every sample slows things down a lot. At 1 MHz SCLK the sample rate drops to about 35 ksps with ACC_LO only, or 18 ksps with both halves.

## Design iterations

### Iteration 1, proposal (Sep 27 to Oct 29)

The proposal was for an 8-tap filter with one shared multiplier, so each sample took 8 MAC clocks. Coefficients came in over SPI, samples came in with a strobe handshake, and it used a 20-bit accumulator with floor rounding. The register layout, SPI commands, and inputs and outputs were being defined at this point.

### Iteration 2, first RTL (Nov 5 to 20)

The initial chip was being made, with the ALU MAC, the SPI receiver, the registers, and the testing scripts. Each module was written on its own and got its own unit test before being connected together.

The ALU MAC used one shared multiplier. The controller FSM stepped through the 8 taps one per clock, and each product was added into the 20-bit accumulator. This way each sample took 8 MAC clocks, and the result showed up on `uo_out` 9 clocks after the sample was captured. The output stage then divided the sum by 128 with floor rounding and clamped it to -128 to 127.

The SPI receiver took mode 0 frames of exactly 24 clocks, with one command byte and two data bytes. The address was 4 bits wide, with COEF0 to COEF7 at 0x0 to 0x7, STATUS at 0x8 and CONTROL at 0x9. SPI writes were changed to commit on the rising edge of CS_n, so a frame that gets cut short doesn't write any corrupt data to the registers. A write with the wrong length, a bad address or a coefficient outside -128 to +128 changes nothing and sets the write-rejected flag.

The SPI registers and the MAC both use the coefficients, so they needed a handshake between them. The controller drives `calc_active` high for the 9 clocks of the MAC and PUBLISH states. While it's high, every SPI write and history clear gets rejected. That way a coefficient can never change in the middle of a calculation and give a result that mixes old and new values. On the sample side, a strobe request that arrives while the controller is busy is dropped and sets the overrun flag, so the host can tell that a sample was missed.

The testing was built around a bit-exact Python model of the arithmetic, so every test compared the chip's output against the model instead of hard-coded values. Low-pass, high-pass and band-pass demo filters were designed with scipy, and their coefficients were rounded to steps of 1/128. The demo tests sent tones through each filter and checked that the pass tone came through and the stop tone got cut down.

By the end of this iteration the 8-tap filter passed every system test, used 44% of the tile and had 38.1 ns of setup slack.

### Iteration 3, 16 taps (Nov 22 to 23)

With that much free area left over, there was room to add more features. We decided to double the number of taps. The issue is that doing 16 taps on one multiplier would have taken 17 clocks per result. That is over the 16-clock budget from input to output and leaves no margin at 500 ksps. To fix this we added a second multiplier, ensuring that the MAC step stays at 8 clocks, so none of the cycle counts had to change.

The SPI address went from 4 to 5 bits to fit 16 coefficients plus the other registers, so STATUS moved from 0x8 to 0x10 and CONTROL moved from 0x9 to 0x11. The coefficient reset value went from 16 (1/8) to 8 (1/16), so the filter out of reset still has a DC gain of 1. The accumulator stayed at 20 bits, which is now exactly wide enough for 16 taps.

The demo filters were redesigned for 16 taps, and the low-pass filter's stop tone improved from -8.5 dB to -38.2 dB. Cell area utilization went up from 44% to 77%.

![8 taps vs 16 taps layout](images/layout_8v16.png)

These are the routed layouts from CI, with every standard cell coloured by the block it belongs to. The tap-select muxes that feed the ALU are counted as part of the ALU. Most of the growth comes from the second multiplier and the doubled registers.

Doubling the taps allows us to run more complicated filters on the chip, such as testing how well it can remove noise from images, or cutting certain frequencies out of audio more sharply.

## Verification

Both test suites are written in cocotb and run on Icarus Verilog, and each result is checked against the Python model.

| Suite | Tests | What it drives | In CI |
| --- | --- | --- | --- |
| `test/test.py` | 30 | the chip pins only, so it also runs on the gate-level netlist | yes |
| `test/unit/` | 16 | one module at a time, internal ports included | no |

**System tests**

The system tests use a host driver, `test/tinyfir_host.py`, that sends SPI frames and does the sample handshake the same way a real host would. A monitor runs alongside it, records every result and checks that `output_valid` is only one clock wide.

| Area | Covered |
| --- | --- |
| Reset | async reset, default coefficients, reset in the middle of a calculation, strobe held high through reset |
| SPI | write and readback of every coefficient, value range, bad commands, short and long frames, jittered SCLK, MISO direction |
| Arithmetic | impulse responses, all 256 inputs passed through unchanged, 10,240 random samples, overflow and sign boundaries, accumulator readback against the model including ±2^18 |
| Timing | latency, rates from 10 ksps to 769 ksps, busy and overrun, writes and clears at 32 offsets around a calculation, accumulator reads at every clock of a calculation |
| Demos | low-pass, high-pass and band-pass filters measured against the tone gains in `filter_coeffs.json` |

Every strobe and SPI edge is placed at a random point in the clock cycle. Some of the checks are exact cycle counts, so a change to the timing can't slip through. Latency has to be exactly 9 clocks. A second strobe up to 6 clocks after a capture has to be dropped, and one at 7 clocks or later has to be accepted. Out of 32 write offsets around a calculation, exactly 9 have to be rejected.

**Unit tests**

The unit tests put each module on its own and drive its ports directly.

| Module | Check |
| --- | --- |
| `fir_mac` | all 256 x 257 products on both multipliers |
| `output_stage` | all 8192 values of A[19:7] |
| `spi_interface` | all 65,536 data words and all 256 command bytes |
| `sample_history` | 400 random clear and capture cycles against a shadow model |
| `coef_regs` | 300 random writes with all three read ports checked |
| `strobe_sync` | one pulse per rising edge, 2-edge latency |
| `fir_controller` | the exact INIT, IDLE, 8 MAC, PUBLISH sequence and overrun |

The first three go through every possible input value.

### Results

| Suite | Result |
| --- | --- |
| system tests on RTL | 30 of 30 pass |
| unit tests | 16 of 16 pass |
| gate-level system tests in CI | pass on the Nov 30 build, before ACC readback was added |

### Writes during a calculation

![A coefficient write rejected during a calculation](images/write_rejected.png)

The same write to COEF6 is done twice here, recorded from the RTL. On the left, CS_n rises while the MAC is running, so the commit lands on tap slot 6. The write gets rejected, COEF6 keeps its old value and STATUS bit 2 gets set. On the right, the same write happens while the chip is idle, so `coef_write_en` fires and the new value is written.

The test moves the CS_n rise across 32 clock offsets around one sample. Out of those, 9 writes get rejected, 15 are early enough that the sample uses the new value, and 8 only get used by the next sample. None of them gave a result with a mix of old and new coefficients.

### Demo filters

![Demo filters on the RTL](images/demo_filters.png)

Each filter is fed a test signal made of 2 or 3 tones at 500 ksps. The plots on the left show the frequency response of the rounded coefficients, and the dots are the gains measured from the chip's output. The green dashed line is the pass limit and the red one is the stop limit. The plots on the right show the input and the chip's output, which matches the model bit for bit.

| Filter | Coefficients | Pass tone | Stop tones |
| --- | --- | --- | --- |
| low-pass | `-1 -2 -3 -1 4 14 24 29 29 24 14 4 -1 -3 -2 -1` | 25 kHz, -0.05 dB | 100 kHz, -38.2 dB |
| high-pass | `2 -1 -5 2 11 -2 -40 66 -40 -2 11 2 -5 -1 2 0` | 200 kHz, -0.15 dB | 85 kHz, -46.0 dB |
| band-pass | `0 3 0 6 0 -34 0 52 0 -34 0 6 0 3 0 0` | 125 kHz, -0.17 dB | 35 and 215 kHz, -40.1 dB |

To pass, the pass tone has to be at least -2 dB, and the stop tones have to be at most -30 dB for the low-pass or -35 dB for the high-pass and band-pass. Each stop tone is placed right on the edge of its stopband.

### Image filtering experiment

![Stop sign filtered by the RTL](images/stop_sign.png)

The chip only filters a 1-D stream, but running it over the rows of each colour plane and then over the columns turns it into a 2-D filter. A 90x90 stop sign was run through the RTL in six passes, 57,240 samples in total at 13 clocks per sample, and every output matched the model. For salt and pepper noise a 3x3 median filter in software still does better, with a PSNR of 23.8 dB against 21.3 dB. That is because a linear filter spreads each impulse out instead of removing it. The moving average the chip starts with after reset blurs the sign down to 13.6 dB, so the coefficients have to be picked to suit the signal.
