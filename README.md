# NMOS DC Characteristics with ngspice and the SKY130 PDK

This repository documents two NMOS simulation tasks supplied as **Image 1** and **Image 2**, their original TSMC-model netlists, the corresponding SKY130-adapted simulations, and a separate workshop reference experiment.

The order is intentional:

1. **Image 2** — first task and its SKY130-adapted run.
2. **Image 1** — second task and its SKY130-adapted run.
3. **Workshop reference** — `day2_nfet_idvds_L015_W039.spice`, kept separate from the two image-based tasks.

> **Technology-model distinction:** The original task circuits refer to a TSMC model file (`tsmc_025um_model.mod`) that was not present in the working environment. Those original TSMC simulations therefore could not be run. The plots and numerical observations documented here are from the separately adapted SKY130 circuits, not from TSMC simulations.

---

## 1. Project overview

The experiments use ngspice to study the DC behaviour of an enhancement-mode NMOS transistor. The drain current is observed while the gate voltage and/or drain voltage are swept.

The two main families of characteristics are:

- **Transfer characteristic, \(I_D\)–\(V_{GS}\):** drain current versus gate-to-source voltage, with drain-to-source voltage held at a selected value.
- **Output characteristic, \(I_D\)–\(V_{DS}\):** drain current versus drain-to-source voltage, for several gate-to-source voltage values.

The supplied task netlists use a resistor between the input source and the gate node. Since the MOS gate draws negligible DC current in the ideal DC analysis, the gate voltage is approximately the input-source voltage.

### Repository contents

```text
NMOS_Sky130_ngspice_Experiments/
├── README.md
├── images/
│   ├── image_2/                 # Image 2 simulation evidence
│   ├── image_1/                 # Image 1 simulation evidence
│   ├── workshop_reference/     # Separate Day 2 reference run
│   ├── theory_from_zip/        # Slide/diagram images extracted from supplied ZIP
│   └── task_screenshots/       # Separately uploaded task and supplementary screenshots
├── netlists/
│   ├── original_tsmc/           # Place the unmodified task netlists here
│   └── sky130_adapted/          # Place the SKY130-adapted netlists here
└── results/                    # Optional exported plots / raw data
```

The `theory_from_zip` directory contains the 32 image files extracted from the supplied image ZIP. The large ZIP containing `screen-20261218-162614.mp4` is a screen recording rather than an image collection; the video is not duplicated in this repository.

---

## 2. Background theory

### 2.1 Four-terminal NMOS device

An NMOS transistor has four terminals:

- **Gate (G):** controls formation of the conducting channel.
- **Drain (D):** terminal through which conventional drain current enters the NMOS in the usual positive-\(V_{DS}\) test setup.
- **Source (S):** reference terminal for \(V_{GS}\) and \(V_{DS}\).
- **Body (B):** semiconductor substrate terminal; body bias can affect threshold voltage.

The important terminal voltages are:

\[
V_{GS}=V_G-V_S,\qquad V_{DS}=V_D-V_S,\qquad V_{SB}=V_S-V_B
\]

For the grounded-source and grounded-body test circuit used here, \(V_S=V_B=0\), so \(V_{GS}\) is set by the gate input and \(V_{DS}\) is set by the drain supply.

### 2.2 Threshold voltage and channel formation

For an enhancement-mode NMOS, a sufficiently positive gate-to-source voltage attracts electrons to the silicon surface under the gate. When \(V_{GS}\) reaches the threshold voltage \(V_T\), an inversion channel forms between source and drain.

Define the gate overdrive:

\[
V_{GT}=V_{GS}-V_T
\]

- If \(V_{GS}\leq V_T\), the device is in **cutoff** in the simplified long-channel model.
- If \(V_{GS}>V_T\), a channel is formed and drain current can flow when \(V_{DS}>0\).

A positive source-to-body voltage can raise the threshold voltage (body effect). The task circuits tie source and body to ground, so no intentional body bias is applied.

### 2.3 Long-channel operating regions

For an enhancement-mode NMOS, the simplified long-channel model identifies three regions.

| Region | Condition | Physical interpretation |
|---|---|---|
| Cutoff | \(V_{GS}\leq V_T\) | No strong inversion channel; idealized drain current is approximately zero. |
| Linear / triode | \(V_{GS}>V_T\), \(0\leq V_{DS}<V_{GS}-V_T\) | Channel exists along the device; it behaves approximately as a voltage-controlled resistance. |
| Saturation | \(V_{GS}>V_T\), \(V_{DS}\geq V_{GS}-V_T\) | The channel pinches off near the drain; ideal long-channel current is approximately independent of \(V_{DS}\). |

The boundary between the linear and saturation regions is:

\[
V_{DS,\mathrm{sat}}=V_{GS}-V_T=V_{GT}
\]

### 2.4 Drain-current equations

Let

\[
k_n=\mu_n C_{ox}\frac{W}{L}
\]

where \(\mu_n\) is electron mobility, \(C_{ox}\) is gate-oxide capacitance per unit area, and \(W/L\) is the transistor width-to-length ratio.

For the simplified long-channel model:

**Linear region**

\[
I_D=k_n\left[(V_{GS}-V_T)V_{DS}-\frac{V_{DS}^2}{2}\right]
\]

At small \(V_{DS}\), this is approximately:

\[
I_D\approx k_n(V_{GS}-V_T)V_{DS}
\]

**Saturation region**

\[
I_D=\frac{k_n}{2}(V_{GS}-V_T)^2
\]

A first-order channel-length-modulation correction is:

\[
I_D=\frac{k_n}{2}(V_{GS}-V_T)^2(1+\lambda V_{DS})
\]

Here, \(\lambda\) is the channel-length-modulation parameter. It explains why a practical saturation curve can have a small positive slope rather than being perfectly flat.

> These equations are teaching-model equations for understanding the curves. The SKY130 transistor is simulated with its process compact model, which includes effects beyond the simplified square-law equations.

### 2.5 Reading the two characteristic plots

**Output characteristic — \(I_D\) versus \(V_{DS}\)**

For a set of fixed \(V_{GS}\) values, sweep \(V_{DS}\). Each gate voltage produces one curve. At low \(V_{DS}\), the current rises; after the saturation boundary, the curve becomes flatter. Increasing \(V_{GS}\) raises the current and produces a higher curve.

**Transfer characteristic — \(I_D\) versus \(V_{GS}\)**

Hold \(V_{DS}\) at a selected value and sweep \(V_{GS}\). Below threshold, current is very small. Above threshold, current increases with gate voltage. In long-channel saturation, the ideal square-law model predicts a quadratic dependence on gate overdrive.

### 2.6 Short-channel behaviour and velocity saturation

The supplied Day 2 reference material also compares a longer-channel device with a shorter-channel device. The long-channel square-law model assumes carrier velocity increases proportionally with the electric field. In a short channel, the electric field can become large and carrier velocity approaches a saturation value \(v_{sat}\).

Consequences described in the reference material:

- The short-channel device can depart from the ideal square-law relationship.
- At higher gate overdrive, \(I_D\) versus \(V_{GS}\) can become more nearly linear.
- A smaller absolute device width can reduce current even when the \(W/L\) ratios are similar.
- The exact behaviour depends on the process and compact model.

The Day 2 teaching model expresses the saturation voltage as:

\[
V_{DSAT}=\frac{V_{GT}}{1+V_{GT}/(E_cL)}
\]

and defines:

\[
V_{min}=\min(V_{GT},V_{DS},V_{DSAT})
\]

\[
I_D=k_n\left[V_{GT}V_{min}-\frac{V_{min}^2}{2}\right](1+\lambda V_{DS})
\]

This is a simplified unified model used to explain the transition between operating regions. It is not a replacement for the SKY130 compact model used by ngspice.


### 2.7 Visual explanations from the supplied workshop ZIP

The following figures are **actual slide/video-frame images extracted from the ZIP you supplied**. They are placed here as part of the theory—not merely stored in an image folder. They complement the equations above and show the physical/graphical behaviour discussed in the Day 2 workshop. Image filenames are retained so each figure can be traced to the extracted source.

#### A. Output characteristics and velocity-saturation effect

The first plots compare drain-current characteristics for different device dimensions. The following frames introduce the observed curve behaviour and the velocity-saturation concept. In an output-characteristic plot, the horizontal axis is \(V_{DS}\), the vertical axis is \(I_D\), and separate curves correspond to different \(V_{GS}\) values.

![Workshop comparison of NMOS output characteristics](images/theory_from_zip/01_Screenshot_20261217-134059.Chrome.png)

![Workshop simulation/code context for the characteristic plots](images/theory_from_zip/02_Screenshot_20261217-134454.Chrome.png)

![Comparison of output-characteristic curves](images/theory_from_zip/03_Screenshot_20261217-150752.Chrome.png)

![Velocity-saturation concept: drain current versus drain voltage](images/theory_from_zip/04_Screenshot_20261217-153240.Chrome.png)

The next frames explain the effect of velocity saturation on the shape of the curve. In a short-channel device, carrier velocity does not keep increasing linearly with electric field; it approaches a limiting value. Therefore, the long-channel square-law prediction becomes less accurate.

![Velocity saturation explanation](images/theory_from_zip/05_Screenshot_20261217-153636.Chrome.png)

![Velocity-saturation derivation and annotated equation](images/theory_from_zip/06_Screenshot_20261217-154056.Chrome.png)

![Velocity-saturation equation continuation](images/theory_from_zip/07_Screenshot_20261217-154059.Chrome.png)

![Workshop slide with velocity-saturation observations](images/theory_from_zip/08_Screenshot_20261217-154333.Chrome.png)

![Workshop slide highlighting the velocity-saturation result](images/theory_from_zip/09_Screenshot_20261217-155007.Chrome.png)

#### B. CMOS inverter: transistor arrangement and switching

These figures move from the NMOS-only characteristics to a CMOS inverter. The inverter uses a PMOS pull-up device and an NMOS pull-down device. When the input is LOW, the PMOS charges the output towards \(V_{DD}\); when the input is HIGH, the NMOS discharges the output towards ground.

![CMOS inverter transistor arrangement](images/theory_from_zip/10_Screenshot_20261218-125126.Chrome.png)

![CMOS inverter circuit and transistor-level view](images/theory_from_zip/11_Screenshot_20261218-125416.Chrome.png)

![CMOS inverter circuit with device connections](images/theory_from_zip/12_Screenshot_20261218-125510.Chrome.png)

![CMOS inverter device and circuit explanation](images/theory_from_zip/13_Screenshot_20261218-125756.Chrome.png)

![CMOS inverter switching configuration](images/theory_from_zip/14_Screenshot_20261218-130116.Chrome.png)

#### C. Relating transistor characteristics to inverter operation

The NMOS and PMOS characteristics can be combined to understand the inverter output. At a DC operating point, the series devices carry the same magnitude of current. The intersection of the corresponding device curves determines the output voltage for a selected input voltage.

![NMOS and PMOS characteristic curves](images/theory_from_zip/15_Screenshot_20261218-130732.Chrome.png)

![Combined transistor characteristics](images/theory_from_zip/16_Screenshot_20261218-130834.Chrome.png)

![Inverter characteristic construction](images/theory_from_zip/17_Screenshot_20261218-131705.Chrome.png)

![Inverter load-line and characteristic explanation](images/theory_from_zip/18_Screenshot_20261218-131744.Chrome.png)

![Combined characteristics with operating-point illustration](images/theory_from_zip/19_Screenshot_20261218-131844.Chrome.png)

![Graphical construction of inverter transfer behaviour](images/theory_from_zip/20_Screenshot_20261218-132414.Chrome.png)

![NMOS and PMOS curves used to determine the operating point](images/theory_from_zip/21_Screenshot_20261218-133408.Chrome.png)

#### D. SPICE netlists and circuit interpretation

The following images are frames of the workshop SPICE deck and its circuit. They are included as visual reference material; they are not the Image 1 or Image 2 task netlists.

![Workshop SPICE deck and NMOS circuit](images/theory_from_zip/22_Screenshot_20261218-134125.Chrome.png)

![Workshop SPICE deck continuation](images/theory_from_zip/23_Screenshot_20261218-134416.Chrome.png)

#### E. Voltage-transfer characteristic (VTC)

The voltage-transfer characteristic plots inverter output voltage \(V_{out}\) against input voltage \(V_{in}\). It shows the transition from a HIGH output at LOW input to a LOW output at HIGH input. The steep transition region is where the inverter has high voltage gain.

![CMOS inverter voltage-transfer characteristic](images/theory_from_zip/24_Screenshot_20261218-153046.Chrome.png)

![VTC with operating regions and annotations](images/theory_from_zip/25_Screenshot_20261218-153336.Chrome.png)

![Inverter switching and transition explanation](images/theory_from_zip/26_Screenshot_20261218-153603.Chrome.png)

![VTC construction and supporting explanation](images/theory_from_zip/27_Screenshot_20261218-153922.Chrome.png)

![VTC comparison plot](images/theory_from_zip/28_Screenshot_20261218-160514.Chrome.png)

#### F. Additional workshop observations and circuit diagrams

These remaining frames preserve the additional observations, comparison tables, and circuit-level illustrations included in the supplied ZIP. They are retained as supporting workshop material; they should not be interpreted as measured results from the two task-specific SKY130 netlists unless explicitly identified in the task sections above.

![Workshop observation and comparison table](images/theory_from_zip/29_Screenshot_20261218-163432.Chrome.png)

![Workshop circuit illustration](images/theory_from_zip/30_Screenshot_20261218-163443.Chrome.png)

![Workshop circuit and equation illustration](images/theory_from_zip/31_Screenshot_20261218-163636.Chrome.png)

![Additional NMOS characteristic comparison](images/theory_from_zip/32_Screenshot_20261220-140224.Chrome.png)


---

## 3. Software and model setup

### Environment used

- Operating system: Ubuntu 18.04 running in VirtualBox
- Simulator: ngspice 27
- Process model: SKY130 (`sky130_fd_pr`)
- Device used in the SKY130 netlists: `sky130_fd_pr__nfet_01v8`
- Typical process corner: `tt` (as selected by the `.lib` statement)

### Required model files

The SKY130 model library used by the experiments is:

```text
sky130_fd_pr/models/sky130.lib.spice
```

The model library includes the process-specific device models and their corner selections. The netlist selects the typical corner with:

```spice
.lib "sky130_fd_pr/models/sky130.lib.spice" tt
```

The relative path above works when ngspice is launched from a directory in which that relative path resolves. Otherwise, use the correct absolute path to the installed SKY130 PDK.

### Run a netlist

From the directory containing the netlist:

```bash
ngspice <netlist_name>.cir
```

At the ngspice prompt, common commands are:

```text
run
display
setplot dc1
```

To plot the current through the drain supply source, the workshop netlists use:

```text
plot -vdd#branch
```

ngspice reports the current through an independent voltage source using its branch-current sign convention. The minus sign is used here to display the NMOS drain current as a positive quantity.

---

## 4. Image 2 — NMOS task (first)

### 4.1 Original task circuit

The original Image 2 task is the smaller-device circuit:

| Parameter | Original task value |
|---|---:|
| NMOS width \(W\) | 0.375 µm |
| NMOS length \(L\) | 0.25 µm |
| Original drain-supply sweep | 0 to 2.5 V, 0.1 V step |
| Original input sweep | 0 to 2.5 V, 0.5 V step |
| Original model dependency | `tsmc_025um_model.mod` |

The original TSMC model file was not available in the Ubuntu environment. Therefore, the original TSMC netlist is retained as the task reference, but its simulation is not reported as successful.

### 4.2 SKY130-adapted circuit

The adapted simulation uses the SKY130 `nfet_01v8` device and a 1.8 V supply range.

| Parameter | SKY130-adapted run |
|---|---:|
| NMOS width \(W\) | 0.375 µm |
| NMOS length \(L\) | 0.25 µm |
| Drain supply \(V_{DD}\) | 0 to 1.8 V |
| Drain-supply step | 0.1 V |
| Input \(V_{IN}\) | 0 to 1.8 V |
| Input step | 0.5 V |
| DC data points reported | 76 |

The SKY130-adapted nested sweep used:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.5
```

This is a **nested DC sweep**. ngspice sweeps the first source and repeats that sweep for each value of the second source. It therefore produces a family of curves, not one single curve.

### 4.3 What the plot represents

The drain supply controls \(V_{DS}\), while the input controls \(V_{GS}\). The plot is an output-characteristic family: drain current versus drain voltage for several gate-voltage settings.

The recorded run generated 76 DC data points (19 drain-supply values for each of 4 input-voltage values). The run also printed a negative `Eta0` model warning. The warning was observed in the simulation output; it was not treated as proof that the run had failed.

### 4.4 Evidence

The following images are the separately uploaded terminal and plot screenshots associated with this experiment. They are retained as evidence rather than recreated or redrawn.

![Image 2 output-characteristic simulation](images/image_2/Screenshot_2026-12-17_162632.webp)

![Image 2 simulation output](images/image_2/Screenshot_2026-12-17_163135.webp)

![Image 2 later plot evidence](images/image_2/Screenshot_2026-12-18_105040.webp)

![Image 2 terminal and plot evidence](images/image_2/Screenshot_2026-12-18_115837.webp)

![Image 2 DC plot evidence](images/image_2/Screenshot_2026-12-18_123015.webp)

![Image 2 additional plot capture](images/image_2/image(20261217-111817).webp)

---

## 5. Image 1 — NMOS task (second)

### 5.1 Original task circuit

The original Image 1 task uses the larger transistor dimensions:

| Parameter | Original task value |
|---|---:|
| NMOS width \(W\) | 1.8 µm |
| NMOS length \(L\) | 1.2 µm |
| Original input sweep | 0 to 2.5 V, 0.1 V step |
| Original drain-supply sweep | 0 to 2.5 V, as specified in the supplied task netlist |
| Original model dependency | `tsmc_025um_model.mod` |

As with Image 2, the TSMC model file was missing, so the original TSMC simulation could not be completed in this environment.

### 5.2 SKY130-adapted circuit

The SKY130-adapted run uses the same physical dimensions expressed in micrometres in the netlist/model convention used during the run:

| Parameter | SKY130-adapted run |
|---|---:|
| NMOS width \(W\) | 1.8 µm |
| NMOS length \(L\) | 1.2 µm |
| Model | `sky130_fd_pr__nfet_01v8` |
| Supply range | SKY130-compatible 0 to 1.8 V range |
| Gate/input sweep | 19 sweep values were visible in the recorded DC result |

The device dimensions were changed from suffix-style values such as `1.8u` and `1.2u` to numeric values `1.8` and `1.2` for the SKY130 model setup used in this experiment. This was done because the PDK model setup applies its own scale convention; do not append another `u` suffix without checking the model's scale setting.

The recorded plot is the transfer-characteristic view: drain current against the gate/input sweep at the selected drain-supply condition. The plotted current is obtained from the drain supply source branch current with the sign reversed where needed.

### 5.3 Evidence

![Image 1 plot evidence](images/image_1/Screenshot_2026-12-17_144656.webp)

![Image 1 transfer plot](images/image_1/Screenshot_2026-12-17_144918.webp)

![Image 1 terminal and plot](images/image_1/Screenshot_2026-12-17_150337.webp)

![Image 1 later simulation screenshot](images/image_1/Screenshot_2026-12-18_110504.webp)

![Image 1 terminal output and plot](images/image_1/Screenshot_2026-12-18_122833.webp)

![Image 1 plot screenshot](images/image_1/Screenshot_2026-12-18_123921.webp)

![Image 1 additional plot screenshot](images/image_1/Screenshot_2026-12-18_124417.webp)

---

## 6. Separate workshop reference — Day 2 `ID–VDS` experiment

This experiment is **not Image 1 or Image 2**. It is included as a supporting run from the workshop material:

```text
day2_nfet_idvds_L015_W039.spice
```

### 6.1 Device and sweep setup

| Parameter | Value |
|---|---:|
| NMOS width \(W\) | 0.39 µm |
| NMOS length \(L\) | 0.15 µm |
| \(W/L\) | 2.6 |
| \(V_{DD}\) sweep | 0 to 1.8 V, 0.1 V step |
| \(V_{IN}\) sweep | 0 to 1.8 V, 0.2 V step |
| DC data points reported | 190 |

The reference netlist uses the SKY130 model and a nested sweep:

```spice
* Model Description
.param temp=27

* Including SKY130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=0.39 l=0.15
R1 n1 in 55

Vdd vdd 0 1.8V
Vin in 0 1.8V

* Simulation commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

### 6.2 Understanding the nested sweep

The first source (`Vdd`) is swept from 0 to 1.8 V in 0.1 V steps. For each value of the second source (`Vin`), the first sweep is repeated. This creates a family of \(I_D\)-versus-\(V_{DS}\) curves, one for each input/gate-voltage setting.

There are 19 drain-voltage points and 10 input-voltage settings:

\[
19\times10=190\text{ data points}
\]

At the ngspice prompt, select the DC plot and plot the positive drain current:

```text
setplot dc1
plot -vdd#branch
```

The captured cursor reading in the workshop run was approximately 198.969 µA near 1.80323 V. This is a cursor observation from the supplied screenshot, not a separately calculated or independently re-measured peak.

### 6.3 Evidence

![Workshop reference output-characteristic plot](images/workshop_reference/Screenshot_2026-12-18_152307.webp)

![Workshop reference simulation capture](images/workshop_reference/Screenshot_2026-12-18_144103.webp)

---

## 7. Why the plots show multiple curves

A `.dc` command can sweep one source or nest a sweep of a second source.

Example:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.5
```

This does not mean “plot one curve while both voltages vary together.” It means: sweep `Vdd`, and repeat that sweep at each selected `Vin`. The result is a family of curves.

For an \(I_D\)-versus-\(V_{DS}\) output-characteristic plot, multiple curves are expected because each curve represents a different \(V_{GS}\).

For a single transfer curve, the drain supply should be held at one fixed DC value while the gate/input source is swept. The exact `.dc` syntax should match the intended task circuit; do not replace the supplied nested sweep unless the task specifically asks for a single curve.

---

## 8. Results summary and interpretation

| Experiment | Device dimensions | SKY130 sweep / result | Interpretation |
|---|---|---|---|
| Image 2 | \(W=0.375\) µm, \(L=0.25\) µm | 0–1.8 V drain sweep, 0.1 V step; 0–1.8 V input sweep, 0.5 V step; 76 points | Output-characteristic family for multiple gate settings. |
| Image 1 | \(W=1.8\) µm, \(L=1.2\) µm | SKY130-adapted run; 19 gate/input sweep values visible in recorded result | Transfer-characteristic plot at the selected drain-supply condition. |
| Workshop reference | \(W=0.39\) µm, \(L=0.15\) µm | 19 × 10 nested sweep = 190 points | Separate Day 2 output-characteristic reference run. |

The two image-based tasks and the workshop reference use different device dimensions and sweep arrangements. Their plots should not be compared as though they were generated from the same netlist or operating conditions.

---

## 9. Troubleshooting notes

### TSMC model file not found

The original netlists refer to:

```text
tsmc_025um_model.mod
```

That file was not found in the supplied Ubuntu environment. ngspice cannot simulate the original TSMC netlist without the correct model file. The SKY130-adapted netlists are separate simulations using a different process model.

### SKY130 model path not found

Check that the PDK is present and that the relative path in the `.lib` statement resolves from the current working directory. If necessary, replace the relative path with the absolute path to `sky130_fd_pr/models/sky130.lib.spice`.

### Multiple curves appear

This is expected for a nested `.dc` sweep. Check the two source names and sweep ranges in the `.dc` statement before concluding that the plot is incorrect.

### Negative voltage-source branch current

ngspice's voltage-source branch-current direction can make the supply-source current negative. Plot `-vdd#branch` to display the NMOS drain current as positive for this circuit orientation.

### SKY130 compact-model warning

A model warning such as a negative `Eta0` was observed in one run. Record the warning and retain the simulator output. Do not silently remove or reinterpret it; assess whether the simulation completed and produced the expected DC data.

---

## 10. Reference material

The theoretical explanations and supporting diagrams in this repository were prepared with reference to the supplied CMOS & SPICE workshop PDFs:

- `CMOS_and_SPICE_Day-01` — NMOS structure, threshold voltage, body effect, drain current, operating regions, SKY130 model setup, and the first NMOS DC simulation.
- `CMOS_and_SPICE_Day-02` — NMOS output characteristics, transfer characteristics, long-channel versus short-channel behaviour, velocity saturation, and unified drain-current model.
- The supplied ZIP image set is retained under `images/theory_from_zip/` for the corresponding workshop diagrams and slide captures.

The equations in this README are the simplified teaching equations presented in the workshop material. The simulated curves are generated by ngspice using the SKY130 compact model.

---

## 11. Key takeaways

1. An NMOS has gate, drain, source, and body terminals; \(V_{GS}\) controls channel formation and \(V_{DS}\) drives drain current.
2. The long-channel model has cutoff, linear, and saturation operating regions.
3. The \(I_D\)–\(V_{DS}\) output characteristic is a family of curves when \(V_{GS}\) is stepped.
4. The \(I_D\)–\(V_{GS}\) transfer characteristic is obtained by sweeping gate voltage at a fixed drain bias.
5. Nested ngspice `.dc` sweeps generate multiple curves by repeating one source sweep at each value of the second source.
6. Short-channel velocity saturation can cause real device behaviour to depart from the long-channel square-law model.
7. A simulation using SKY130 is not a TSMC simulation; the model and technology must be stated accurately.

---

## 12. Image and evidence index

- `images/image_2/` — screenshots associated with the Image 2 run.
- `images/image_1/` — screenshots associated with the Image 1 run.
- `images/workshop_reference/` — screenshots associated with the separate Day 2 reference run.
- `images/theory_from_zip/` — 32 image files extracted from the supplied ZIP archive.
- `images/task_screenshots/` — separately uploaded task screenshots and supplementary captures.

The original task screenshots are retained as evidence. Filenames are preserved where possible; spaces are replaced with underscores in the repository copies.
