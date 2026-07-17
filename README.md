# 🔢 Comprehensive 4-Bit Synchronous Up/Down Counter with Multi-Stage Clock Division

> A robust, behavioral Verilog implementation of a 4-bit synchronous Up/Down counter driven by a low-frequency clock division network. This project demonstrates synchronous digital design practices, active-high controls, and hardware-targeted logic mapping optimized for development and verification within the Xilinx Vivado Design Suite.

**Course:** Digital Electronics
**Institute:** Indian Institute of Technology Gandhinagar (IITGN)  
**Author:** Rishit Verma (24110298)
---

## 🧠 How It Works

The entire digital design operates on a hierarchical synchronous state configuration, processing high-speed input frequencies through an internal step-down prescaler, before distributing control flags down to an isolated arithmetic register pipeline.

### 1. Clock Management Network (`slow_clock`)
Typical FPGA development boards feed the system logic with an incredibly fast master oscillator crystal (e.g., 100MHz). To visualize the counter changing states sequentially using onboard LEDs, a custom clock prescaler is built into the `design-file`:
* **Frequency Step-Down:** The logic instantiates a 32-bit internal register array that increments natively on the positive edge (`posedge`) of the high-speed system clock.
* **Telemetry Bit Selection:** By tapping into bit 26 (`counter[26]`) of this register array, the hardware safely down-samples the master clock down to a readable frequency, which acts as the localized heartbeat clock signal (`clk_1Hz`) for the counting module.

### 2. Core Control Subsystem (`counter`)
The primary execution module handles the arithmetic transformations. It evaluates controls simultaneously using a strict conditional priority hierarchy on every positive edge of the divided clock:
* **Priority 1 - Synchronous Reset (`rst`):** Has ultimate functional priority. If `rst` is driven high, the module bypasses all incoming streams to instantly sweep the active count output (`out`) to a clean `4'b0000`.
* **Priority 2 - Parallel Preset Override (`load`):** Evaluated if the reset line is idle. When full-text `load` is strobed high, standard sequential operation drops out, and the counter immediately latches the exact 4-bit configurations passing through the parallel input bus (`in`).
* **Priority 3 - Direction Optimization (`dir`):** Governs standard progression values:
  * When `dir = 1`, the block updates via a continuous incremental adder layer (`out <= out + 1'b1`).
  * When `dir = 0`, the block updates via a continuous decremental subtractor layer (`out <= out - 1'b1`).

### 3. Detailed Logic Paradigm & Synthesis Behavior

The core control unit avoids structural gate-level modeling in favor of **Behavioral Procedural Modeling**. While the Verilog source code is written using high-level arithmetic expressions (`+ 1'b1` and `- 1'b1`), the downstream Xilinx Vivado synthesis tool translates this behavioral code into specific hardware structures:

#### A. Multi-Plexing Priority Routing Logic
Because the `always` block utilizes nested `if-else` branches, Vivado's logic synthesis tool maps the design into a cascading tree of hardware multiplexers (MUXes). The priority is baked directly into the routing architecture:
1. **The Reset Layer MUX:** Checks the state of `rst`. If `rst == 1`, it routes a hardwired ground signal (`4'b0000`) directly into the D-inputs of the flip-flops, completely ignoring all other control lines.
2. **The Load Layer MUX:** Evaluated only if `rst == 0`. It checks the `load` wire. When active, it opens the parallel data bus lanes, bypassing the counter math hardware entirely to dynamically latch the raw input values `in[3:0]`.
3. **The Arithmetic Selector MUX:** Evaluated only when both higher controls are idle. It uses the `dir` signal line to choose between the outputs of an internal Up-Incrementer block or a Down-Decrementer block.

#### B. Look-Ahead Carry Arithmetic
Instead of building a slow, ripple-carry structure that could bottleneck timing at high clock frequencies, Vivado utilizes dedicated, high-speed **Look-Ahead Carry Chains (CARRY4 primitives)** native to the Artix-7 FPGA slices. 
* When `dir = 1`, the hardware sets the carry-in ($C_{in}$) to high, adding $0001_2$ to the current register contents using optimized Look-Ahead blocks.
* When `dir = 0`, the hardware performs synchronous 2's complement subtraction. It takes the output, performs a bitwise inversion, and computes the offset value natively to subtract exactly $0001_2$ cleanly on the clock edge.

#### C. Edge-Triggered Sequential Storage
The final calculated value is fed into an array of four physical D-type Flip-Flops (DFFs). Because the sensitivity list specifies `posedge clk`, the physical output pins `out[3:0]` are entirely immune to glitches or changes happening on `in`, `dir`, or `load` in the middle of a clock cycle. The circuit samples the inputs exactly at the voltage threshold crossing of the rising clock edge, ensuring pristine, synchronized digital operations across the global clock domain.

### System Flowchart

```
Start ──> Sample Master clk ──> Step Down Frequency via slow_clock
            │
            v
   Is Positive Edge of Divided Clock (clk_1Hz) Detected?
            ├── [YES] ──> Is Reset (rst) Active?
            │               ├── [YES] ──> Clear Output: out = 4'b0000 ──> Loop
            │               └── [NO]  ──> Is Load (load) Active?
            │                             ├── [YES] ──> Latch Data: out = in ──> Loop
            │                             └── [NO]  ──> Is dir == 1?
            │                                           ├── [YES] ──> out = out + 1'b1 ──> Loop
            │                                           └── [NO]  ──> out = out - 1'b1 ──> Loop
            └── [NO]  ──> Maintain Current Count State ────────────────────────> Loop
```
## 🔌 Signal Pin Connections

When translating this architectural model directly onto target Xilinx Artix-7 development hardware templates (like the Digilent Basys 3 layout), the signals line up with these physical board configurations:

| Design Signal Name | Target I/O Header Location | Hardware Interface Type |
|---|---|---|
| `clk` | Pin `W5` | 100MHz Internal Crystal Oscillator |
| `rst` | Pin `U18` | Center Push Button |
| `load` | Pin `T18` | Upper Push Button |
| `dir` | Pin `R2` | Onboard Slide Switch (SW15) |
| `in[3:0]` | Pins `W17`, `W16`, `V16`, `V17` | Standard Slide Switches (SW3 to SW0) |
| `out[3:0]` | Pins `V19`, `U19`, `E19`, `U16` | Onboard Board Monitoring LEDs (LD3 to LD0) |
| `clk_out` | Pin `L1` | Diagnostic Heartbeat Monitor LED (LD15) |

## 📊 Results & Structural Validation

* **Deterministic Reset Behavior:** Under active simulation loops, triggering `rst` forces an immediate zero state output on the next clock edge, wiping out any transient data.
* **Seamless Vector Latching:** Driving the full-text `load` strobe line instantly captures the switch configurations across the `in` bus (e.g., loading `4'b1010`), safely overriding standard logic tracks.
* **Implicit Rolling Security:** Thanks to standard 4-bit register overflow truncation, the value automatically transitions smoothly from `4'b1111` to `4'b0000` during up-counting sequences without breaking operations.

---

## 🔮 Future Enhancements

* **Dynamic Modular Scaling:** Incorporating SystemVerilog parameters to dynamically allow users to redefine the counter bit-width configuration (e.g., scaling effortlessly to 8-bit or 16-bit counts).
* **Glitch-Free Output Registers:** Routing the behavioral output vectors through an additional pipeline buffer stage to ensure completely glitch-free transitions during physical high-frequency operations.
* **Visual 7-Segment Multi-Plexing:** Adding a secondary BCD-to-7-segment decoder structural module to output numbers dynamically on multi-digit displays rather than basic LEDs.

---

## 🙏 Acknowledgements

Thanks to the hardware lab assistants and the digital design faculty at the **Indian Institute of Technology Gandhinagar (IITGN)** for providing development advice and access to the Xilinx Vivado software environments.

---

## 📚 References

1. [Xilinx Vivado Design Suite Integrated Simulation Documentation](https://www.xilinx.com/products/design-tools/vivado.html)
2. [IEEE Verilog Hardware Description Language Standard Guide (IEEE Std 1364)](https://ieeexplore.ieee.org/document/1620780)
