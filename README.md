# CMOS Device Characterisation and Inverter Robustness using ngspice + SKY130

This repository documents my hands-on CMOS/SPICE work in the Sky130 Circuit Design Workshop. It records the environment setup, investigation of the unavailable TSMC model, SKY130 adaptation, netlist setup, Linux/ngspice commands, simulation observations and screenshots captured during the work.

The experiments are arranged in execution order. **Each experiment explains the setup and commands first; its screenshots appear only after the steps that produced them.**

## Work covered

1. **Image 2** — NMOS output characteristics (`ID` versus `VDS`)
2. **Image 1** — NMOS transfer characteristics (`ID` versus `VG`)
3. **Day 2 workshop reference** — separate NMOS `ID–VDS` run
4. **Day 4** — CMOS inverter VTC and noise-margin measurement
5. **Day 5, Exercise 1** — inverter VTC under supply-voltage scaling
6. **Day 5, Exercise 2** — switching-threshold shift with device-strength variation

> **Technology note:** The original NMOS task decks referred to `tsmc_025um_model.mod`. That model file was not available in my Ubuntu environment. I located the installed SKY130 model library and ran SKY130-adapted circuits. The NMOS plots in this repository are therefore SKY130 results, not TSMC results.

---

## 1. Environment setup

| Item | Environment |
|---|---|
| OS | Ubuntu running in VirtualBox |
| Working directory | `~/sky130CircuitDesignWorkshop/design` |
| Simulator | ngspice 27 |
| PDK | SKY130 |
| NMOS model | `sky130_fd_pr__nfet_01v8` |
| PMOS model | `sky130_fd_pr__pfet_01v8` |
| Model library | `sky130_fd_pr/models/sky130.lib.spice` |
| Process corner | `tt` |
| Temperature | 27 °C |

### 1.1 Navigate to the design directory and inspect the environment

```bash
cd ~/sky130CircuitDesignWorkshop/design
pwd
ls -lah
```

Check the installed simulator:

```bash
ngspice --version
```

Locate the model libraries:

```bash
find ~ -type f -name "sky130.lib.spice" 2>/dev/null
find ~ -type f -name "tsmc_025um_model.mod" 2>/dev/null
find ~ -type f -iname "*nfet*"
```

The first search locates the SKY130 library. The second checks whether the original TSMC model is present. The third helps locate the NMOS model files.

### 1.2 Investigate the missing TSMC model

The original task circuits referenced:

```text
tsmc_025um_model.mod
```

When I attempted to source the original circuit, ngspice reported that it could not find this model file. I checked the filesystem instead of assuming the TSMC simulation had run.

The available SKY130 library was:

```text
sky130_fd_pr/models/sky130.lib.spice
```

A SKY130 deck selects the typical corner with:

```spice
.lib "sky130_fd_pr/models/sky130.lib.spice" tt
```

The model library path must resolve from the directory where ngspice is launched. If it does not, use the full path returned by `find`.

**What changed:** the transistor compact model and the supply range were adapted to SKY130. This is a technology adaptation, not a conversion that makes TSMC and SKY130 device results identical.

---

# Part A — NMOS device characterisation

## 2. Experiment 1 — Image 2: NMOS output characteristics

### 2.1 What I wanted to observe

This experiment studies how the NMOS drain current changes as the drain-to-source voltage is swept at several gate-voltage settings.

- `Vdd` controls the drain voltage (`VDS`).
- `Vin` controls the gate voltage (`VGS`).
- The drain voltage is swept repeatedly for successive gate-voltage values.
- The result is a family of output-characteristic curves: `ID` versus `VDS`.

### 2.2 Circuit parameters used

| Parameter | SKY130-adapted run |
|---|---:|
| NMOS width, W | 0.375 µm |
| NMOS length, L | 0.25 µm |
| Drain sweep | 0 to 1.8 V |
| Drain step | 0.1 V |
| Gate/input sweep | 0 to 1.8 V |
| Gate/input step | 0.5 V |

The original task sweep extended to 2.5 V, but the SKY130-adapted simulation was limited to the 1.8 V operating range.

### 2.3 Netlist setup and DC command

The SKY130 device instance uses the four-terminal NMOS pin order: drain, gate, source, bulk. The source and bulk are connected to ground. The drain supply and gate-input source are named `Vdd` and `Vin`, respectively, because those names are used by the DC sweep.

The key SKY130 model/device and sweep statements are:

```spice
.param temp=27
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* NMOS: drain, gate, source, bulk
* W = 0.375 um, L = 0.25 um
XM1 Vdd in 0 0 sky130_fd_pr__nfet_01v8 w=0.375 l=0.25

Vdd Vdd 0 0
Vin in 0 0

.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.5
```

The nested sweep command is the important part of this experiment:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.5
```

ngspice sweeps `Vdd` from 0 to 1.8 V in 0.1 V increments. For each selected `Vin` value, it repeats the drain sweep. There are 19 drain points and 4 gate settings:

\[
19 \times 4 = 76\ \text{DC points}
\]

**Netlist note:** The block above documents the device, sources and DC analysis used for the SKY130-adapted sweep. It is not presented as a byte-for-byte copy of the unavailable original TSMC deck.

### 2.4 Run the simulation

From the design directory:

```bash
cd ~/sky130CircuitDesignWorkshop/design
ngspice <Image_2_SKY130_netlist_name>.cir
```

At the ngspice prompt, run the analysis and inspect the available plot:

```text
run
display
setplot dc1
```

Plot the drain current:

```text
plot -vdd#branch
```

ngspice reports current through an independent voltage source using its branch-current sign convention. The minus sign reverses the current so the displayed drain current is positive for this source orientation.

### 2.5 What the result means

- Multiple curves are expected: each curve corresponds to a different gate voltage.
- Increasing `VGS` strengthens the channel, so the drain current increases.
- At low `VDS`, current rises as the drain voltage rises.
- At higher `VDS`, the curves become less steep as the device approaches saturation.
- A negative `Eta0` compact-model warning appeared in the run. It is recorded as a warning; it is not by itself proof that the DC analysis failed.

### 2.6 Simulation evidence

The following screenshots show the simulation/plot evidence captured after running the experiment.

![Image 2 output-characteristic curves](images/01_image2_output_characteristics.png)

![Image 2 simulation and plot](images/02_image2_simulation_and_plot.png)

![Image 2 later run evidence](images/03_image2_later_run_evidence.png)

---

## 3. Experiment 2 — Image 1: NMOS transfer characteristics

### 3.1 What I wanted to observe

This experiment uses a larger NMOS and examines how drain current changes with gate/input voltage under the selected drain bias.

Unlike Image 2, which sweeps the drain voltage at several gate voltages, this is a transfer-characteristic experiment: the gate voltage is the variable of interest and the drain bias is held at the selected operating value.

### 3.2 Device and source files

The task files used during the work were:

```text
id-vg_W1.8u_L1.2u.cir
id-vg_W1.8u_L1.2u_sky130.cir
```

| Parameter | SKY130-adapted run |
|---|---:|
| NMOS width, W | 1.8 µm |
| NMOS length, L | 1.2 µm |
| Supply range | Adapted to 1.8 V |
| Observable | Drain current versus gate/input voltage |
| Recorded input sweep values | 19 |

The SKY130-adapted circuit uses `sky130_fd_pr__nfet_01v8`, not the unavailable TSMC model. In the recorded setup, the device dimensions were entered as `w=1.8 l=1.2`. The model's geometry convention must be respected; do not append another unit suffix without checking the model scale.

### 3.3 Run the SKY130-adapted deck

From the design directory:

```bash
cd ~/sky130CircuitDesignWorkshop/design
ls -l id-vg_W1.8u_L1.2u*
ngspice id-vg_W1.8u_L1.2u_sky130.cir
```

At the ngspice prompt:

```text
run
display
setplot dc1
```

The plotted observable is the drain-supply branch current with its sign reversed where required:

```text
plot -vdd#branch
```

The exact source deck is the file `id-vg_W1.8u_L1.2u_sky130.cir` used in the run. The task record available for this README identifies the file names, device dimensions and 19-point transfer sweep, but does not preserve the complete original contents of that file; therefore, I have not invented the missing source lines.

### 3.4 What the result means

- Below threshold, drain current is very small.
- As gate voltage rises beyond threshold, an inversion channel forms.
- Drain current increases with gate voltage under the selected drain bias.
- The result is interpreted as a transfer characteristic, not as the multi-curve output sweep from Image 2.

### 3.5 Simulation evidence

![Image 1 initial transfer plot](images/04_image1_initial_transfer_plot.png)

![Image 1 characteristic plot](images/05_image1_characteristic_plot.png)

![Image 1 simulation and plot](images/06_image1_simulation_and_plot.png)

---

## 4. Separate workshop reference — Day 2 NMOS `ID–VDS` experiment

This is a supporting workshop reference run. It is **not Image 1 or Image 2**. It is kept separate because its transistor dimensions and sweep settings differ from the two assigned experiments.

### 4.1 Reference circuit

File name:

```text
day2_nfet_idvds_L015_W039.spice
```

The reference deck uses a SKY130 NMOS with a 55 Ω resistor between the input source and gate node:

```spice
* Model Description
.param temp=27

* Including SKY130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* NMOS: drain, gate, source, bulk
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=0.39 l=0.15

* Gate resistor
R1 n1 in 55

* Supply sources
Vdd vdd 0 1.8V
Vin in 0 1.8V

* Operating point and nested DC sweep
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

### 4.2 Understand the sweep before running it

| Parameter | Value |
|---|---:|
| NMOS width, W | 0.39 µm |
| NMOS length, L | 0.15 µm |
| W/L | 2.6 |
| Drain sweep | 0 to 1.8 V, 0.1 V step |
| Gate/input sweep | 0 to 1.8 V, 0.2 V step |

There are 19 drain-voltage points and 10 input-voltage settings:

\[
19 \times 10 = 190\ \text{DC points}
\]

### 4.3 Run the reference simulation

```bash
cd ~/sky130CircuitDesignWorkshop/design
ngspice day2_nfet_idvds_L015_W039.spice
```

At the ngspice prompt:

```text
run
setplot dc1
display
plot -vdd#branch
```

A cursor reading of approximately **198.969 µA near 1.80323 V** was visible in the supplied workshop capture. This is a reading observed in the screenshot, not an independently re-measured value.

### 4.4 Reference simulation evidence

![Day 2 reference simulation](images/07_reference_simulation.png)

![Day 2 reference output-characteristic plot](images/08_reference_output_characteristics.png)

---

# Part B — CMOS inverter: noise margin and robustness

The next exercises move from a single NMOS device to a CMOS inverter made from a PMOS and an NMOS. The inverter voltage-transfer characteristic (VTC) is used to examine logic levels, noise margins, supply scaling and device-strength variation.

## 5. Day 4 — CMOS inverter VTC and noise margins

### 5.1 Objective

The Day 4 experiment measures:

- `VOH`: output-high voltage
- `VOL`: output-low voltage
- `VIL`: maximum input voltage still recognised as logic 0
- `VIH`: minimum input voltage recognised as logic 1
- `NML`: low noise margin
- `NMH`: high noise margin

`VIL` and `VIH` are identified at the two points where the VTC slope is −1.

\[
NML = V_{IL}-V_{OL}
\]

\[
NMH = V_{OH}-V_{IH}
\]

### 5.2 Create the Day 4 netlist

File name:

```text
day4_inv_noisemargin_wp1_wn036.spice
```

Netlist:

```spice
* Day 4: CMOS inverter noise-margin measurement
.param temp=27

* SKY130 typical-corner model
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* PMOS: drain, gate, source, bulk
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=1 l=0.15

* NMOS: drain, gate, source, bulk
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

* Output load
Cload out 0 50fF

* Supply and input
Vdd vdd 0 1.8V
Vin in 0 1.8V

.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
plot out vs in
.endc

.end
```

Save the contents in the design directory using the file name above.

### 5.3 Run the Day 4 simulation

```bash
cd ~/sky130CircuitDesignWorkshop/design
ngspice day4_inv_noisemargin_wp1_wn036.spice
```

At the ngspice prompt:

```text
run
setplot dc1
display
plot out vs in
```

This produces the inverter VTC: output voltage versus input voltage.

### 5.4 Calculate the VTC gain and find VIL / VIH

The VTC gain is:

\[
gain = \frac{dV_{out}}{dV_{in}}
\]

At the ngspice prompt:

```text
let gain = deriv(v(out)) / deriv(v(in))
plot gain
meas dc VIL WHEN gain=-1 FALL=1
meas dc VIH WHEN gain=-1 RISE=1
```

`FALL=1` selects the falling-side crossing of −1; `RISE=1` selects the crossing on the other side of the transition.

Measure the output rails and calculate the noise margins:

```text
meas dc VOH MAX v(out)
meas dc VOL MIN v(out)

let NML = VIL - VOL
let NMH = VOH - VIH

print VOH VOL VIL VIH NML NMH
```

### 5.5 Recorded values and interpretation

| Quantity | Recorded value |
|---|---:|
| VIL | 0.7436 V |
| VIH | 1.0036 V |
| VOH | 1.8000 V |
| VOL | \(6.16 \times 10^{-7}\) V (approximately 0 V) |
| NML | 0.7436 V |
| NMH | 0.7964 V |

The undefined input region is:

\[
V_{IH}-V_{IL}=1.0036-0.7436=0.2600\ \text{V}
\]

Both noise margins are positive. For this sizing, the high noise margin is slightly larger than the low noise margin. The input transition limits bound the undefined input region.

---

## 6. Day 5 — Exercise 1: inverter supply-voltage scaling

### 6.1 What the task investigates

The task asks whether a CMOS inverter continues to produce an inverting voltage-transfer characteristic (VTC) as its supply voltage is reduced. Five VTCs are overlaid, one for each supply value.

The workshop's original example is a **0.25 µm TSMC-model example**, not a SKY130 simulation:

| Parameter | Original workshop example |
|---|---:|
| PMOS width | 0.9375 µm |
| NMOS width | 0.375 µm |
| Channel length (both) | 0.25 µm |
| Load capacitor | 10 fF |
| Supply sequence | 2.5, 2.0, 1.5, 1.0, 0.5 V |
| Input sweep | 0 to 2.5 V, 0.01 V step |

The PMOS is 2.5 times wider than the NMOS. The original example references `tsmc_025um_model.mod`. Do not label a run using that model as SKY130.

### 6.2 Original workshop netlist and control script

The device-level portion of the workshop example is:

```spice
.LIB "tsmc_025um_model.mod" CMOS_MODELS

M1 out in vdd vdd pmos W=0.9375u L=0.25u
M2 out in 0   0   nmos W=0.375u  L=0.25u
Cload out 0 10f

Vdd vdd 0 2.5
Vin in  0 2.5
```

The ngspice control script supplied with the task is:

```spice
.control
let powerSupply = 2.5
let voltageSupplyVariation = 0

alter Vdd = $&powerSupply

dowhile voltageSupplyVariation < 5
    dc Vin 0 2.5 0.01
    let powerSupply = powerSupply - 0.5
    alter Vdd = $&powerSupply
    let voltageSupplyVariation = voltageSupplyVariation + 1
end

plot dc1.out vs in dc2.out vs in dc3.out vs in dc4.out vs in dc5.out vs in
.endc

.end
```

**Important:** this is the task's original TSMC example. The TSMC model file was not present in the Ubuntu environment described earlier. The script is included to document the assigned workflow; it must not be presented as a successfully executed SKY130 simulation.

### 6.3 How the loop works

1. `let powerSupply = 2.5` initialises the supply variable.
2. `let voltageSupplyVariation = 0` initialises the loop counter.
3. `alter Vdd = $&powerSupply` applies the current value to the voltage source.
4. `dowhile voltageSupplyVariation < 5` repeats the body five times.
5. `dc Vin 0 2.5 0.01` generates one VTC at the current supply.
6. The supply is reduced by 0.5 V and applied for the next pass.
7. Each DC analysis is stored as `dc1`, `dc2`, through `dc5`.
8. The final `plot` command overlays the five output-versus-input curves.

The expected plot-to-supply mapping is:

| Plot | VDD |
|---|---:|
| `dc1` | 2.5 V |
| `dc2` | 2.0 V |
| `dc3` | 1.5 V |
| `dc4` | 1.0 V |
| `dc5` | 0.5 V |

The supplied workshop notes also point out that the input sweep remains 0–2.5 V for every run. That means the input exceeds VDD in the lower-supply cases. A more physically constrained variant would use `dc Vin 0 $&powerSupply 0.01`, but that is a modification of the supplied script, not the original task line.

### 6.4 What to examine in the overlaid VTCs

Check that each curve still inverts: low input produces high output, and high input produces low output. The switching point should scale with VDD. This is a **DC/static** check; it does not prove that the inverter meets a timing requirement.

The task notes discuss these trade-offs:

- Lower VDD reduces capacitive switching energy, \(E=\frac{1}{2}C_LV_{DD}^{2}\).
- Dynamic power is approximately \(P=\alpha C_LV_{DD}^{2}f\).
- Drive current falls as the supply approaches the transistor thresholds, so delay can rise sharply.
- Absolute noise margins become smaller as VDD is reduced.
- Rise/fall symmetry can degrade because NMOS and PMOS devices do not respond identically near threshold.

For the task's stated \(C_L=50\,\mathrm{fF}\) energy comparison, reducing VDD from 1.8 V to 0.8 V changes the ideal stored load energy from 81 fJ to 16 fJ, an 80.25% reduction. This is an energy calculation, not a measured power result from the DC VTC.

### 6.5 Reproducibility status

The original TSMC deck depends on `tsmc_025um_model.mod`, which was missing from the environment. Therefore, the original five-curve TSMC example is documented as the task procedure, not claimed as a successful run. Only label a separate SKY130 adaptation as executed if its actual netlist and terminal/plot evidence are present in the repository.

---

## 7. Day 5 — Exercise 2: device-strength variation

### 7.1 Objective

This experiment checks how changing PMOS and NMOS drive strengths affects the inverter switching threshold \(V_M\), defined by:

\[
V_{out}=V_{in}
\]

A wider transistor is generally stronger because its effective channel resistance is lower. The documented case intentionally uses a strong PMOS and a weaker NMOS.

### 7.2 Create the netlist

File name:

```text
day5_inv_devicevariation_wp7_wn042.spice
```

Netlist:

```spice
* Day 5: strong PMOS and weak NMOS
.param temp=27

* SKY130 typical-corner model
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Strong PMOS
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=7 l=0.15

* Weaker NMOS
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.42 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
plot out vs in
meas dc VM WHEN v(out)=v(in) CROSS=1
.endc

.end
```

### 7.3 Run the simulation and measure VM

```bash
cd ~/sky130CircuitDesignWorkshop/design
ngspice day5_inv_devicevariation_wp7_wn042.spice
```

At the ngspice prompt:

```text
run
setplot dc1
plot out vs in
meas dc VM WHEN v(out)=v(in) CROSS=1
```

### 7.4 Recorded result

| Quantity | Value |
|---|---:|
| PMOS width, Wp | 7 µm |
| NMOS width, Wn | 0.42 µm |
| Both channel lengths | 0.15 µm |
| Width ratio, Wp/Wn | 16.7 |
| Switching threshold, VM | 0.988 V |
| VDD/2 | 0.9 V |

Recorded ngspice measurement:

```text
VM = 9.882076e-01
```

The strong PMOS shifts the switching point upward. The supplied task record compares this with a Day 3 switching point of approximately 0.877 V for a less extreme sizing ratio. This exercise measures the switching threshold; it does not, by itself, measure rise/fall delay or noise margins for this altered sizing.

---

## 8. Device theory used to interpret the plots

### 8.1 NMOS terminals and operating regions

An NMOS has gate, drain, source and body terminals. The controlling voltages are:

\[
V_{GS}=V_G-V_S,\qquad V_{DS}=V_D-V_S
\]

Define the gate overdrive:

\[
V_{OV}=V_{GS}-V_T
\]

| Region | Approximate condition | Behaviour |
|---|---|---|
| Cutoff | \(V_{GS}\leq V_T\) | No strong inversion channel; idealised current is approximately zero. |
| Linear/triode | \(V_{GS}>V_T,\ V_{DS}<V_{OV}\) | Current increases with drain voltage. |
| Saturation | \(V_{GS}>V_T,\ V_{DS}\geq V_{OV}\) | Channel pinches off near the drain; current becomes less dependent on drain voltage. |

For a long-channel teaching model:

\[
I_D=\mu_nC_{ox}\frac{W}{L}
\left[(V_{GS}-V_T)V_{DS}-\frac{V_{DS}^{2}}{2}\right]
\]

in the linear region, and:

\[
I_D=\frac{1}{2}\mu_nC_{ox}\frac{W}{L}(V_{GS}-V_T)^2
\]

in ideal saturation.

The equations explain the basic curve shapes. The SKY130 simulations use compact models and include additional device effects.

### 8.2 Velocity saturation

In short-channel devices, a high lateral electric field can cause carrier velocity to approach a limiting value. The long-channel square-law model then becomes less accurate. This helps explain why compact-model curves do not exactly follow ideal textbook equations.

![Device characteristic comparison](images/09_theory_device_characteristic_comparison.png)

![Velocity saturation curve](images/10_theory_velocity_saturation_curve.png)

![Velocity saturation explanation](images/11_theory_velocity_saturation_explanation.png)

---

## 9. Linux and ngspice command reference

### Navigate and inspect

```bash
cd ~/sky130CircuitDesignWorkshop/design
pwd
ls -lah
find . -maxdepth 2 -type f
```

### Locate models

```bash
find ~ -type f -name "sky130.lib.spice" 2>/dev/null
find ~ -type f -name "tsmc_025um_model.mod" 2>/dev/null
```

### Launch a deck

```bash
ngspice <netlist_name>.spice
```

or:

```bash
ngspice <netlist_name>.cir
```

### Common ngspice commands

```text
run
display
setplot dc1
plot out vs in
plot -vdd#branch
```

### Useful measurements

```text
meas dc VOH MAX v(out)
meas dc VOL MIN v(out)
meas dc VM WHEN v(out)=v(in) CROSS=1
```

For Day 4 noise margins:

```text
let gain = deriv(v(out)) / deriv(v(in))
meas dc VIL WHEN gain=-1 FALL=1
meas dc VIH WHEN gain=-1 RISE=1
let NML = VIL - VOL
let NMH = VOH - VIH
print VOH VOL VIL VIH NML NMH
```

---

## 10. Troubleshooting encountered

### Missing TSMC model

**Message:** ngspice could not find `tsmc_025um_model.mod`.

**What I did:** searched for the file, confirmed it was not available in the environment, located the SKY130 model library and adapted the circuits to the SKY130 NMOS/PMOS compact models. The resulting plots are labelled as SKY130 runs.

### SKY130 library path not found

Check the actual path:

```bash
find ~ -type f -name "sky130.lib.spice" 2>/dev/null
```

If the relative path in the deck does not resolve from the working directory, update the `.lib` statement to the actual path found.

### Multiple curves in an NMOS output plot

A nested `.dc` sweep repeats the drain sweep for each gate-voltage setting. Multiple curves are expected for an output-characteristic family. They are not duplicate plots.

---

## 11. What this work demonstrates

- Investigated a missing model-file dependency instead of assuming the original TSMC deck had run.
- Located and used the SKY130 typical-corner model library.
- Adapted NMOS device-characterisation runs to the SKY130 operating range.
- Used nested DC sweeps to obtain NMOS output-characteristic curves.
- Studied gate-controlled drain current through an NMOS transfer-characteristic run.
- Ran a separate workshop `ID–VDS` reference deck and kept its parameters distinct from Image 1 and Image 2.
- Characterised a CMOS inverter using its VTC and calculated `VIL`, `VIH`, `VOH`, `VOL`, `NML` and `NMH`.
- Used an ngspice control loop to compare inverter VTCs across six supply voltages.
- Measured the inverter switching threshold for a strong-PMOS/weak-NMOS sizing case.

---

## Evidence and reproducibility note

The screenshots in `images/` are original supporting captures from the work. They are placed after the relevant procedure in this README so the reader can follow the setup, code/commands, execution and resulting evidence in that order.

Where a complete original task deck was not preserved in the available project record, this README identifies that limitation instead of claiming that reconstructed code is the exact source used in the recorded run. The Day 2 reference, Day 4 and Day 5 netlists shown above are documented as complete decks; Image 1's original SKY130 file is identified by its actual filename and run commands.
