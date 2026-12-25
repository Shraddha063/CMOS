# CMOS Device Characterisation and Inverter Robustness using ngspice + SKY130

This repository records my hands-on CMOS/SPICE work in the **Sky130 Circuit Design Workshop**. It documents the circuit setup, the model-file investigation, the SPICE decks and ngspice commands, the simulations, the plots, and the numerical observations.

The work is presented in the order in which the experiments were organised:

1. **Image 2 — NMOS output-characteristic simulation**
2. **Image 1 — NMOS transfer-characteristic simulation**
3. **Day 2 workshop reference — NMOS \(I_D\)-\(V_{DS}\) sweep**
4. **Day 4 — CMOS inverter voltage-transfer characteristic and noise margins**
5. **Day 5 — CMOS inverter supply scaling and device-strength variation**

The screenshots in `images/` are supporting evidence of the simulations and plots. They are not a substitute for the commands and netlist explanations below.

---

## 1. Environment and project location

The simulations were performed in an Ubuntu virtual machine using ngspice and the SKY130 device models.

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

Move to the working directory and inspect the available files:

```bash
cd ~/sky130CircuitDesignWorkshop/design
pwd
ls -lah
```

Check whether ngspice is installed:

```bash
ngspice --version
```

Locate the SKY130 model library:

```bash
find ~ -type f -name "sky130.lib.spice" 2>/dev/null
```

The model library is included in a SPICE deck with:

```spice
.lib "sky130_fd_pr/models/sky130.lib.spice" tt
```

This relative path works when the directory structure is available relative to the working directory. If the model file is elsewhere in the VM, use the full path returned by `find`.

---

## 2. Model-file issue and technology adaptation

The original NMOS task decks referred to the TSMC model file:

```text
tsmc_025um_model.mod
```

When the original deck was sourced in ngspice, the simulator reported that it could not find `tsmc_025um_model.mod`. The file was not present in the available environment. I checked for the missing model rather than assuming that the original TSMC simulation had run.

The available SKY130 model files were then located and used to continue the device-characterisation exercises.

Useful investigation commands:

```bash
find ~ -type f -name "tsmc_025um_model.mod" 2>/dev/null
find ~ -type f -name "sky130.lib.spice" 2>/dev/null
find ~ -type f -iname "*nfet*"
```

**Important distinction:** the NMOS results documented below are from the SKY130-adapted circuits. They are not TSMC simulation results. Changing the compact model changes the device characteristics; the two technology results should not be represented as equivalent.

---

# Part A — NMOS DC characteristics

## 3. Experiment 1 — Image 2: NMOS output characteristics

This experiment was documented first, as requested in the task sequence.

### 3.1 Purpose

The objective is to observe how the NMOS drain current changes with drain-to-source voltage for several fixed gate/input voltages.

- The drain supply `Vdd` is swept.
- The gate/input source `Vin` is stepped between successive sweeps.
- Each gate voltage produces one \(I_D\)-versus-\(V_{DS}\) curve.
- The resulting plot is a family of output-characteristic curves.

### 3.2 Device dimensions and sweep

| Parameter | SKY130-adapted experiment |
|---|---:|
| NMOS width | 0.375 µm |
| NMOS length | 0.25 µm |
| Drain sweep | 0 V to 1.8 V |
| Drain step | 0.1 V |
| Gate/input sweep | 0 V to 1.8 V |
| Gate/input step | 0.5 V |

The DC sweep command used was:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.5
```

This is a nested sweep. The drain sweep has 19 points and the gate sweep selects 4 values, giving:

\[
19 \times 4 = 76 \text{ DC points}
\]

### 3.3 How the result was plotted

The drain supply source current is used as the current observable. With the source orientation in this circuit, ngspice reports the source branch current with the opposite sign to the desired positive drain-current display. Therefore the plot uses:

```text
setplot dc1
plot -vdd#branch
```

The minus sign reverses the plotted current direction.

### 3.4 What I observed

- The output plot contains multiple curves because the gate voltage is stepped while the drain voltage is swept.
- At a higher gate voltage, the channel is stronger and the drain current is higher.
- At low drain voltage, current rises with drain voltage.
- At higher drain voltage, the curves become less steep as the transistor approaches saturation.
- An `Eta0` compact-model warning appeared in the run. It is recorded rather than hidden; the presence of a warning alone does not mean that the DC analysis failed.

### 3.5 Evidence

![Image 2 output-characteristic curves](images/01_image2_output_characteristics.png)

![Image 2 simulation and plot](images/02_image2_simulation_and_plot.png)

![Image 2 later run evidence](images/03_image2_later_run_evidence.png)

---

## 4. Experiment 2 — Image 1: NMOS transfer characteristic

This is the second assigned NMOS experiment. It uses a larger transistor and examines the gate-controlled current response.

### 4.1 Device dimensions

| Parameter | SKY130-adapted experiment |
|---|---:|
| NMOS width | 1.8 µm |
| NMOS length | 1.2 µm |
| Supply range | Adapted to the 1.8 V SKY130 operating range |
| Observable | Drain current versus gate/input voltage |

The corresponding circuit file names used during the work included:

```text
id-vg_W1.8u_L1.2u.cir
id-vg_W1.8u_L1.2u_sky130.cir
```

The SKY130-adapted run used the SKY130 NMOS model rather than the unavailable TSMC model. In the run setup, the device dimensions were entered as `w=1.8 l=1.2`; do not append another unit suffix unless the model's scale convention is checked first.

### 4.2 What the simulation shows

The gate voltage controls the channel formation:

- Below threshold, the drain current is very small.
- As the gate voltage increases past threshold, an inversion channel forms.
- The drain current increases with gate voltage under the selected drain bias.

The recorded result showed 19 gate/input sweep values. This experiment is interpreted as a transfer-characteristic plot, not as the multi-curve output sweep from Image 2.

### 4.3 Evidence

![Image 1 initial transfer plot](images/04_image1_initial_transfer_plot.png)

![Image 1 characteristic plot](images/05_image1_characteristic_plot.png)

![Image 1 simulation and plot](images/06_image1_simulation_and_plot.png)

---

## 5. Separate workshop reference — Day 2 `ID–VDS` experiment

This is a supporting workshop reference run. It is **not** Image 1 or Image 2.

Reference deck:

```text
day2_nfet_idvds_L015_W039.spice
```

### 5.1 Circuit and sweep settings

| Parameter | Value |
|---|---:|
| NMOS width | 0.39 µm |
| NMOS length | 0.15 µm |
| \(W/L\) | 2.6 |
| Drain sweep | 0 V to 1.8 V, 0.1 V step |
| Gate/input sweep | 0 V to 1.8 V, 0.2 V step |

The nested DC command is:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

There are 19 drain points for each of 10 gate settings:

\[
19 \times 10 = 190 \text{ DC points}
\]

### 5.2 Run and plot

From the design directory:

```bash
ngspice day2_nfet_idvds_L015_W039.spice
```

In the ngspice prompt:

```text
run
setplot dc1
display
plot -vdd#branch
```

The plot uses `-vdd#branch` to display the current with the positive sign for this source orientation.

A cursor reading of approximately **198.969 µA near 1.80323 V** was visible in the supplied workshop capture. This is reported as a reading from the screenshot, not as an independently re-measured value.

### 5.3 Evidence

![Day 2 reference simulation](images/07_reference_simulation.png)

![Day 2 reference output-characteristic plot](images/08_reference_output_characteristics.png)

---

# Part B — CMOS inverter: noise margin and robustness

The next two exercises move from an individual NMOS device to a CMOS inverter made from a PMOS and an NMOS. The inverter's voltage-transfer characteristic (VTC) is used to study logic levels, noise margins, supply scaling, and device-strength variation.

## 6. Day 4 — CMOS inverter VTC and noise margins

### 6.1 Objective

The purpose of Day 4 is to measure the inverter's:

- \(V_{OH}\): output-high voltage
- \(V_{OL}\): output-low voltage
- \(V_{IL}\): maximum input voltage still recognised as logic 0
- \(V_{IH}\): minimum input voltage recognised as logic 1
- \(NML\): low noise margin
- \(NMH\): high noise margin

The two input transition limits \(V_{IL}\) and \(V_{IH}\) are defined at the points where the VTC slope is \(-1\).

The noise margins are:

\[
NML = V_{IL}-V_{OL}
\]

\[
NMH = V_{OH}-V_{IH}
\]

A larger margin means the logic level can tolerate a larger unwanted voltage disturbance before it is interpreted incorrectly.

### 6.2 Day 4 SKY130 inverter netlist

The Day 4 circuit uses a PMOS and NMOS connected as a CMOS inverter, with a 50 fF output load.

File name from the task:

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

### 6.3 Run the Day 4 deck

From the workshop design directory:

```bash
cd ~/sky130CircuitDesignWorkshop/design
ngspice day4_inv_noisemargin_wp1_wn036.spice
```

Inside ngspice, inspect the DC plot and display the VTC:

```text
run
setplot dc1
display
plot out vs in
```

### 6.4 Calculate the VTC gain and locate \(V_{IL}\), \(V_{IH}\)

The VTC gain is the derivative of output voltage with respect to input voltage:

\[
gain = \frac{dV_{out}}{dV_{in}}
\]

In the ngspice prompt:

```text
let gain = deriv(v(out)) / deriv(v(in))
plot gain
meas dc VIL WHEN gain=-1 FALL=1
meas dc VIH WHEN gain=-1 RISE=1
```

`FALL=1` selects the first crossing of \(-1\) while the gain is falling. `RISE=1` selects the crossing on the other side of the transition.

Measure the output rails and calculate the noise margins:

```text
meas dc VOH MAX v(out)
meas dc VOL MIN v(out)
let NML = VIL - VOL
let NMH = VOH - VIH
print VOH VOL VIL VIH NML NMH
```

### 6.5 Day 4 measured values recorded in the workshop result

| Quantity | Recorded value |
|---|---:|
| \(V_{IL}\) | 0.7436 V |
| \(V_{IH}\) | 1.0036 V |
| \(V_{OH}\) | 1.8000 V |
| \(V_{OL}\) | \(6.16 \times 10^{-7}\) V (approximately 0 V) |
| \(NML\) | 0.7436 V |
| \(NMH\) | 0.7964 V |

These values satisfy the required ordering:

\[
V_{OL}<V_{IL}<V_{IH}<V_{OH}
\]

The undefined input region has a width of approximately:

\[
V_{IH}-V_{IL}=1.0036-0.7436=0.2600\text{ V}
\]

The gain is obtained numerically from a 0.01 V input step, so the crossing values have approximately that sweep resolution.

### 6.6 Interpretation

- The output reaches both supply rails: \(V_{OH}\approx V_{DD}\) and \(V_{OL}\approx0\).
- Both noise margins are positive and reasonably large.
- The high noise margin is slightly larger than the low noise margin for this sizing.
- \(V_{IL}\) and \(V_{IH}\) bound the undefined input region.
- The slope-\(-1\) points mark the boundary between regions where input noise is attenuated and where it can be amplified.

---

## 7. Day 5 — Robustness check 1: supply-voltage scaling

### 7.1 Objective

Day 5 checks whether the inverter continues to perform its inverting function when the supply voltage is reduced.

The test is a set of DC VTC simulations at different supply voltages. The resulting curves are overlaid and compared.

The supplied workshop example uses a 0.25 µm inverter with:

| Parameter | Workshop example |
|---|---:|
| PMOS width | 0.9375 µm |
| NMOS width | 0.375 µm |
| Channel length | 0.25 µm |
| PMOS/NMOS width ratio | 2.5 |
| Load capacitance | 10 fF |
| Example supply sequence | 2.5, 2.0, 1.5, 1.0, 0.5 V |

For the SKY130 run documented in this work, the supply sweep was adapted to the 1.8 V operating range and reduced from **1.8 V to 0.8 V in 0.2 V steps**. This is a SKY130-adapted supply-scaling run, not the original 2.5 V TSMC example.

### 7.2 How the ngspice control loop works

The Day 5 exercise uses ngspice's control language inside `.control ... .endc`:

- `let` creates or updates a control variable.
- `alter` changes an existing source value after the netlist has been read.
- `$&variable` substitutes the current numeric value of a control variable.
- `dowhile ... end` repeats the simulation commands.
- Each `dc` analysis is stored as a separate plot (`dc1`, `dc2`, and so on).

A supply-scaling control block for the 1.8 V to 0.8 V sequence is:

```spice
.control
let powerSupply = 1.8
let supplyStep = 0

dowhile supplyStep < 6
    alter Vdd = $&powerSupply
    dc Vin 0 $&powerSupply 0.01

    let powerSupply = powerSupply - 0.2
    let supplyStep = supplyStep + 1
end

plot dc1.v(out) vs dc1.v(in) \
     dc2.v(out) vs dc2.v(in) \
     dc3.v(out) vs dc3.v(in) \
     dc4.v(out) vs dc4.v(in) \
     dc5.v(out) vs dc5.v(in) \
     dc6.v(out) vs dc6.v(in)
.endc
```

Place this control block in the inverter netlist, after the source and transistor declarations. The source must be named `Vdd` and the input source `Vin` for these commands to match.

The input sweep is set to the current supply value in each pass (`dc Vin 0 $&powerSupply 0.01`). This avoids sweeping the gate above the supply during the lower-voltage runs.

### 7.3 Run and inspect

```bash
cd ~/sky130CircuitDesignWorkshop/design
ngspice <your_day5_supply_scaling_netlist>.spice
```

At the ngspice prompt, inspect the stored plots:

```text
display
```

The six DC runs correspond to:

| Plot | Supply |
|---|---:|
| `dc1` | 1.8 V |
| `dc2` | 1.6 V |
| `dc3` | 1.4 V |
| `dc4` | 1.2 V |
| `dc5` | 1.0 V |
| `dc6` | 0.8 V |

The VTC curves are compared to see whether the inverter still produces a high output for a low input and a low output for a high input.

### 7.4 Interpretation and trade-offs

The DC result tests static logic behaviour. It does not prove that the inverter can switch quickly enough at the reduced supply.

Lowering \(V_{DD}\) reduces ideal dynamic switching energy:

\[
E=\frac{1}{2}C_LV_{DD}^{2}
\]

Dynamic power is approximately:

\[
P=\alpha C_LV_{DD}^{2}f
\]

The energy ratio for two supply values is:

\[
\frac{E_2}{E_1}=\left(\frac{V_{DD2}}{V_{DD1}}\right)^2
\]

For example, reducing the supply from 1.8 V to 0.8 V gives:

\[
1-\left(\frac{0.8}{1.8}\right)^2 \approx 80.25\%
\]

less ideal capacitive switching energy.

The trade-off is that transistor overdrive becomes smaller as the supply approaches threshold. Drive current decreases and propagation delay can increase sharply. Absolute noise margins also become smaller with a lower supply. Therefore, a static VTC alone is not a timing-performance measurement.

---

## 8. Day 5 — Robustness check 2: device-strength variation

### 8.1 Objective

The second Day 5 test checks how changing PMOS and NMOS drive strengths affects the inverter switching threshold \(V_M\), the point where:

\[
V_{out}=V_{in}
\]

A wider transistor is generally stronger because its effective channel resistance is lower. Making the PMOS much wider than the NMOS tests an intentionally unbalanced inverter.

### 8.2 SKY130 netlist used for the strong-PMOS / weak-NMOS case

Task file name:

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

### 8.3 Run and measure the switching threshold

```bash
cd ~/sky130CircuitDesignWorkshop/design
ngspice day5_inv_devicevariation_wp7_wn042.spice
```

The switching threshold can be measured in the ngspice prompt with:

```text
run
setplot dc1
plot out vs in
meas dc VM WHEN v(out)=v(in) CROSS=1
```

### 8.4 Recorded result and interpretation

| Quantity | Value |
|---|---:|
| PMOS width \(W_p\) | 7 µm |
| NMOS width \(W_n\) | 0.42 µm |
| Both channel lengths | 0.15 µm |
| Width ratio \(W_p/W_n\) | 16.7 |
| Measured switching threshold \(V_M\) | 0.988 V |
| \(V_{DD}/2\) | 0.9 V |

The recorded ngspice measurement was:

```text
VM = 9.882076e-01
```

Thus, the switching threshold is approximately 0.988 V. The strong PMOS shifts the switching point upward, as expected. The task material compares this with a Day 3 switching point of approximately 0.877 V for a less extreme sizing ratio.

This experiment measures the switching threshold for the strong-PMOS/weak-NMOS case. It does not, by itself, measure the rise/fall delay or the noise margins for this altered sizing.

---

# Part C — Device theory and interpreting the plots

## 9. NMOS operating regions

An NMOS has gate, drain, source, and body terminals. The controlling voltages are:

\[
V_{GS}=V_G-V_S,\qquad V_{DS}=V_D-V_S
\]

For an enhancement-mode NMOS, a sufficiently positive \(V_{GS}\) forms an inversion channel.

Let:

\[
V_{OV}=V_{GS}-V_T
\]

| Region | Approximate condition | Behaviour |
|---|---|---|
| Cutoff | \(V_{GS}\leq V_T\) | No strong inversion channel; idealised current is approximately zero. |
| Linear/triode | \(V_{GS}>V_T\), \(V_{DS}<V_{OV}\) | Current increases with drain voltage. |
| Saturation | \(V_{GS}>V_T\), \(V_{DS}\geq V_{OV}\) | Channel pinches off near the drain; current becomes less dependent on drain voltage. |

For a long-channel teaching model:

\[
I_D=\mu_nC_{ox}\frac{W}{L}
\left[(V_{GS}-V_T)V_{DS}-\frac{V_{DS}^2}{2}\right]
\]

in the linear region, and:

\[
I_D=\frac{1}{2}\mu_nC_{ox}\frac{W}{L}(V_{GS}-V_T)^2
\]

in ideal saturation.

These equations explain the basic curve shapes. The actual SKY130 simulations use compact models and include additional device effects.

## 10. Velocity saturation

In short-channel devices, a high lateral electric field can cause carrier velocity to approach a limiting value. The long-channel square-law model then becomes less accurate. This is relevant when interpreting why real compact-model curves do not exactly follow the simple textbook equations.

![NMOS characteristic comparison](images/09_theory_device_characteristic_comparison.png)

![Velocity saturation curve](images/10_theory_velocity_saturation_curve.png)

![Velocity saturation explanation](images/11_theory_velocity_saturation_explanation.png)

---

## 11. Command reference — Linux and ngspice

### Linux navigation and file checks

```bash
cd ~/sky130CircuitDesignWorkshop/design
pwd
ls -lah
find . -maxdepth 2 -type f
```

### Locate model files

```bash
find ~ -type f -name "sky130.lib.spice" 2>/dev/null
find ~ -type f -name "tsmc_025um_model.mod" 2>/dev/null
```

### Run a SPICE deck

```bash
ngspice <netlist_name>.spice
```

or:

```bash
ngspice <netlist_name>.cir
```

### Common ngspice commands used in the experiments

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

For the Day 4 noise-margin calculation:

```text
let gain = deriv(v(out)) / deriv(v(in))
meas dc VIL WHEN gain=-1 FALL=1
meas dc VIH WHEN gain=-1 RISE=1
let NML = VIL - VOL
let NMH = VOH - VIH
print VOH VOL VIL VIH NML NMH
```

---

## 12. Troubleshooting encountered

### Missing TSMC model

**Message:** ngspice cannot find `tsmc_025um_model.mod`.

**Action:** checked for the file and confirmed it was not available in the environment. Located the SKY130 model library and adapted the circuits to the SKY130 NMOS/PMOS compact models. The resulting plots are labelled as SKY130 runs.

### SKY130 library path not found

Check the actual location:

```bash
find ~ -type f -name "sky130.lib.spice" 2>/dev/null
```

Then either run ngspice from a directory where the relative `.lib` path resolves or update the `.lib` line to the correct absolute path.

### Negative current in the plot

Voltage-source branch current follows ngspice's reference direction. If the source current is negative for the chosen source orientation, plot `-vdd#branch` to display the drain current with the positive sign.

### Multiple curves in a DC plot

A nested `.dc` sweep repeats the inner sweep for every value of the stepped source. Multiple curves are expected for an output-characteristic family; they are not duplicate simulations.

---

## 13. What the work demonstrates

- Located and used the available SKY130 compact-model library after the original TSMC model file was found to be missing.
- Adapted the NMOS DC-characterisation circuits to the SKY130 `nfet_01v8` model.
- Ran a nested drain/gate sweep for the Image 2 output-characteristic experiment and interpreted the resulting family of curves.
- Ran the larger-device Image 1 transfer-characteristic experiment and interpreted the gate-controlled current response.
- Kept the Day 2 workshop reference sweep separate from the two assigned NMOS experiments.
- Built and simulated a SKY130 CMOS inverter for the Day 4 VTC/noise-margin exercise.
- Used numerical differentiation of the VTC to locate the slope-\(-1\) points and calculate \(NML\) and \(NMH\).
- Used ngspice control-language constructs (`let`, `alter`, `$&variable`, and `dowhile`) for repeated supply-voltage simulations in Day 5.
- Evaluated the effect of a strong-PMOS/weak-NMOS sizing case on the inverter switching threshold.

## 14. Evidence and repository contents

All screenshots are stored together in one flat `images/` directory. The numeric prefixes indicate the order in which the images are referenced in this README.

```text
NMOS_Sky130_ngspice_Experiments/
├── README.md
└── images/
    ├── 01_image2_output_characteristics.png
    ├── 02_image2_simulation_and_plot.png
    ├── 03_image2_later_run_evidence.png
    ├── 04_image1_initial_transfer_plot.png
    ├── 05_image1_characteristic_plot.png
    ├── 06_image1_simulation_and_plot.png
    ├── 07_reference_simulation.png
    ├── 08_reference_output_characteristics.png
    ├── 09_theory_device_characteristic_comparison.png
    ├── 10_theory_velocity_saturation_curve.png
    └── 11_theory_velocity_saturation_explanation.png
```

The images are selected evidence, not every screenshot captured during the work. The commands and netlist examples are included in the relevant experiment sections so that the procedure can be followed without treating the screenshots as the only record.

**Source and attribution note:** The Day 4 and Day 5 exercise structure, parameter sets, and lab netlist examples follow the supplied CMOS and SPICE workshop task material. The repository distinguishes those task instructions/examples from the user's recorded SKY130 simulation observations. The original TSMC simulations are not claimed as completed.
