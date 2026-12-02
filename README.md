# NxN Systolic Array: RTL to Chip Layout

A parameterized **systolic array for signed 8-bit matrix multiplication** (the core of a TPU-style ML accelerator). I designed it in SystemVerilog, verified it with self-checking testbenches, and took it through physical design to a routed 45 nm layout.

![4×4 array, routed layout in OpenROAD (Nangate45)](pd/ScreenShots/4x4%20closed%201.3ns%20FMAX824Mhz.png)

## Results at a Glance

| | |
|---|---|
| **4×4 array speed** (post-route, 45 nm) | **357 → 769 MHz** (2.2×) after I replaced the ripple-carry adders with my own Kogge-Stone adder |
| **Single PE speed** | **403 → 912 MHz** (2.3×) for 58% more area |
| **Verification** | **0 errors** over 65,536 multiplier pairs (exhaustive), 100,001 adder tests, and 1,001 random matrices under random stalls and backpressure |
| **Flow** | Yosys synthesis → OpenROAD place, clock tree, route → timing and power sign-off, with my own SDC constraints |
| **Custom datapath** | I designed the adders and the multiplier myself instead of using Verilog's `+` and `*` (apart from one `+ 1` for negation) |

## What I Built

- **N×N grid of processing elements.** Each one multiplies, accumulates, and passes its data to its neighbors. One parameter, `N`, sets the size.
- **Pipelined multiply-accumulate unit:** a signed 8-bit shift-and-add multiplier with a 3-level adder tree, feeding a 32-bit accumulator.
- **Kogge-Stone parallel-prefix adder,** parameterized by width. It computes every carry in log₂(n) levels instead of rippling through all n bits.
- **Valid/ready streaming interface** with a skid buffer, so the array keeps working correctly when the sender pauses or the reader isn't ready.

```
 b values flow down ↓
 a values →  [PE] → [PE] → [PE] → [PE]      Each PE: acc += a × b
 flow right   ↓      ↓      ↓      ↓        A full N×N multiply takes 3N − 1 cycles
             [PE] → [PE] → [PE] → [PE]      (one MAC alone would need N³)
              ...
```

## How I Used Physical Design to Find and Fix a Bottleneck

1. **Ran the flow.** The PE topped out at 403 MHz.
2. **Read the timing report.** The critical path was the 32-bit ripple-carry accumulator: 30 full-adder cells in series, about 2.2 ns of a 2.5 ns clock.
3. **Fixed it in RTL.** I designed a Kogge-Stone adder, swapped it in, and reran every testbench.
4. **Swept the clock** to find the new limits: 912 MHz for the PE and 769 MHz for the 4×4 array. The array's critical path moved to a real PE-to-PE path.

| Design | Adder | Clock met | Fmax | Area | Power |
|---|---|---|---|---|---|
| PE | Ripple-carry | 2.5 ns | 403 MHz | 1,064 µm² | 0.45 mW |
| PE | **Kogge-Stone** | 1.1 ns | **912 MHz** | 1,676 µm² | 1.63 mW |
| 4×4 array | Ripple-carry | 3.0 ns | 357 MHz | 17,360 µm² | 4.90 mW |
| 4×4 array | **Kogge-Stone** | 1.3 ns | **769 MHz** | 23,959 µm² | 12.1 mW |

*Post-route results on Nangate45 (45 nm), typical corner. Before physical design, restructuring and pipelining the MAC raised the FPGA (Artix-7) Fmax from 68.6 to 129.6 MHz.*

## Repository

| Path | What's there |
|---|---|
| `*.sv` | RTL: `kogge_stone`, `sig_mult_8bit`, `MAC`, `PE`, `NbyN_Systolic_Array`, `skid_buffer`, `array_top` |
| `*_tb.sv` | Testbenches: exhaustive, randomized, and stall/backpressure |
| [`pd/`](pd/) | OpenROAD configs, SDC constraints, saved reports, and layout screenshots ([`RESULTS.md`](pd/RESULTS.md)) |
| [`docs/DESIGN.md`](docs/DESIGN.md) | **Full write-up:** architecture, input scheduling, timing analysis, and verification details |

**Tools:** SystemVerilog · Vivado / XSim · Yosys · OpenROAD-flow-scripts · Docker · Linux

## Next

A mini-TPU built around this array (on-chip memories, tiling, a controller, and an MNIST demo), followed by a tape-out of a scaled-down version through Tiny Tapeout.
