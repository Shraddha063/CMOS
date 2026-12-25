# NMOS DC Characterisation using ngspice and the SKY130 PDK

This repository documents two NMOS DC-simulation exercises and one separate workshop reference run. The work was carried out in Ubuntu using **ngspice 27** and the **SKY130 `nfet_01v8` compact model**.

The repository deliberately separates the two assigned circuits from the additional Day 2 reference experiment. The plots are SKY130-adapted results; they are **not** results from the original TSMC model.

---

## 1. What this work investigates

The objective is to simulate and interpret the DC behaviour of an NMOS transistor by varying its gate and drain voltages, then relate the resulting curves to the device's operating regions.

Two types of characteristics are relevant:

- **Output characteristic, \(I_D\) versus \(V_{DS}\):** drain current is plotted against drain-to-source voltage for multiple fixed gate-to-source voltages. This produces a family of curves.
- **Transfer characteristic, \(I_D\) versus \(V_{GS}\):** drain current is plotted against gate-to-source voltage while the drain bias is held at a selected value. This produces a gate-controlled current curve.

The experiments use different transistor dimensions and sweep conditions. Their plots should therefore be interpreted separately.

## 2. Simulation environment and model

| Item | Setup used |
|---|---|
| OS | Ubuntu 18.04 in VirtualBox |
| Simulator | ngspice 27 |
| PDK | SKY130 |
| NMOS model | `sky130_fd_pr__nfet_01v8` |
| Model library | `sky130_fd_pr/models/sky130.lib.spice` |
| Model corner | `tt` (typical) |

The model library is included in the SPICE deck with:

```spice
.lib "sky130_fd_pr/models/sky130.lib.spice" tt
```

The path must resolve from the directory in which ngspice is launched. If it does not, use the correct absolute path to the installed SKY130 model library.

### Why the process model was changed

The original task circuits referenced `tsmc_025um_model.mod`. That model file was not available in the simulation environment: ngspice reported that it could not find it.

To continue the DC-characterisation exercise, the circuits were adapted to use the available SKY130 NMOS model and a 1.8 V operating range. This is a **technology-model substitution**, not a port that preserves TSMC device behaviour. Consequently:

- the original TSMC simulations are not claimed as completed;
- the plotted simulation evidence in this repository is from the SKY130-adapted runs;
- numerical results from the two process models must not be treated as directly equivalent.

---

## 3. Experiment 1 — Image 2: smaller NMOS, output characteristics

This experiment is documented first, following the requested task order.

### 3.1 Circuit and device parameters

| Parameter | Original task | SKY130-adapted run |
|---|---:|---:|
| NMOS width \(W\) | 0.375 µm | 0.375 µm |
| NMOS length \(L\) | 0.25 µm | 0.25 µm |
| Drain supply sweep | 0–2.5 V, 0.1 V step | 0–1.8 V, 0.1 V step |
| Gate/input sweep | 0–2.5 V, 0.5 V step | 0–1.8 V, 0.5 V step |
| Device model | TSMC model (unavailable) | SKY130 `nfet_01v8` |

The SKY130-adapted run used this nested DC sweep:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.5
```

### 3.2 What the sweep does

`Vdd` is swept from 0 V to 1.8 V in 0.1 V increments. For each selected value of `Vin`, ngspice repeats the complete `Vdd` sweep.

There are 19 drain-voltage points and 4 gate/input settings:

\[
19 \times 4 = 76 \text{ DC points}
\]

The result is an **output-characteristic family**: each curve represents a different gate bias. The gate voltage controls channel formation and the drain voltage determines the operating point along each curve.

### 3.3 How to interpret the curves

At low \(V_{DS}\), the channel behaves approximately like a voltage-controlled resistance and \(I_D\) rises with \(V_{DS}\). At higher \(V_{DS}\), the curve becomes less steep as the device enters saturation. Increasing \(V_{GS}\) strengthens the channel and raises the drain current, so the curves move upward.

The recorded run produced 76 DC points. A negative `Eta0` compact-model warning was also observed. The warning is recorded rather than hidden; it does not by itself establish that the simulation failed.

### 3.4 Simulation evidence

The images below are a small selection of the supplied captures: the characteristic plot, a simulation/plot view, and a later run capture.

![Image 2 output-characteristic family](images/01_image2_output_characteristics.png)

![Image 2 simulation and plot](images/02_image2_simulation_and_plot.png)

![Image 2 later run evidence](images/03_image2_later_run_evidence.png)

---

## 4. Experiment 2 — Image 1: larger NMOS, transfer characteristic

This is the second assigned experiment. It uses a different device size and a transfer-characteristic view.

### 4.1 Circuit and device parameters

| Parameter | Original task | SKY130-adapted run |
|---|---:|---:|
| NMOS width \(W\) | 1.8 µm | 1.8 µm |
| NMOS length \(L\) | 1.2 µm | 1.2 µm |
| Original input sweep | 0–2.5 V, 0.1 V step | SKY130-compatible 0–1.8 V range |
| Model | TSMC model (unavailable) | SKY130 `nfet_01v8` |

For the SKY130 setup used in this run, the device dimensions were entered as `w=1.8 l=1.2` rather than adding another `u` suffix. This follows the scale convention used by the model setup in the run; the convention should be checked before reusing these values in a different PDK setup.

The recorded DC result showed 19 gate/input sweep values. The plotted view is the transfer-characteristic view: drain current against the swept gate/input voltage at the selected drain bias.

### 4.2 What the curve means

Below threshold, the NMOS is weakly conducting and the drain current is very small. As \(V_{GS}\) rises above threshold, an inversion channel forms and the drain current increases. The transfer curve therefore shows how strongly the gate voltage controls the channel current under the selected drain-bias condition.

### 4.3 Simulation evidence

![Image 1 initial transfer plot](images/04_image1_initial_transfer_plot.png)

![Image 1 characteristic plot](images/05_image1_characteristic_plot.png)

![Image 1 simulation and plot](images/06_image1_simulation_and_plot.png)

---

## 5. Separate workshop reference — Day 2 `ID–VDS` run

This is a supporting workshop experiment, **not Image 1 or Image 2**. It is kept separate so its device dimensions and sweep are not confused with the assigned tasks.

Reference netlist name:

```text
day2_nfet_idvds_L015_W039.spice
```

### 5.1 Device and sweep settings

| Parameter | Value |
|---|---:|
| NMOS width \(W\) | 0.39 µm |
| NMOS length \(L\) | 0.15 µm |
| \(W/L\) | 2.6 |
| \(V_{DD}\) sweep | 0–1.8 V, 0.1 V step |
| \(V_{IN}\) sweep | 0–1.8 V, 0.2 V step |

The workshop reference deck uses the SKY130 model and the nested sweep:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

The full sweep contains 19 drain-voltage points for each of 10 input-voltage settings:

\[
19 \times 10 = 190 \text{ DC points}
\]

The plotted current is the negative of the drain-supply source branch current for this source orientation:

```text
setplot dc1
plot -vdd#branch
```

A cursor reading of approximately 198.969 µA near 1.80323 V was visible in the supplied workshop capture. This is a screenshot observation, not a separately re-measured value.

### 5.2 Reference evidence

![Day 2 reference simulation](images/07_reference_simulation.png)

![Day 2 reference output-characteristic plot](images/08_reference_output_characteristics.png)

---

## 6. Theory needed to understand the results

### 6.1 NMOS terminals and controlling voltages

An NMOS has four terminals: gate, drain, source, and body. The important voltages are:

\[
V_{GS}=V_G-V_S,\qquad V_{DS}=V_D-V_S
\]

In the grounded-source and grounded-body test circuit, the gate input sets \(V_{GS}\), while the drain supply sets \(V_{DS}\).

### 6.2 Threshold and operating regions

For an enhancement-mode NMOS, a sufficiently positive \(V_{GS}\) attracts electrons to the surface beneath the gate. When \(V_{GS}\) exceeds the threshold voltage \(V_T\), an inversion channel forms.

Define the gate overdrive:

\[
V_{GT}=V_{GS}-V_T
\]

The simplified long-channel model describes three operating regions:

| Region | Condition | Meaning |
|---|---|---|
| Cutoff | \(V_{GS}\leq V_T\) | No strong inversion channel; idealised current is approximately zero. |
| Linear / triode | \(V_{GS}>V_T\), \(V_{DS}<V_{GT}\) | Channel exists from source to drain; current rises with \(V_{DS}\). |
| Saturation | \(V_{GS}>V_T\), \(V_{DS}\geq V_{GT}\) | Channel pinches off near the drain; current becomes less dependent on \(V_{DS}\). |

The ideal boundary is:

\[
V_{DS,\mathrm{sat}}=V_{GS}-V_T=V_{GT}
\]

### 6.3 Long-channel drain-current equations

Let:

\[
k_n=\mu_n C_{ox}\frac{W}{L}
\]

In the linear region:

\[
I_D=k_n\left[(V_{GS}-V_T)V_{DS}-\frac{V_{DS}^2}{2}\right]
\]

In ideal saturation:

\[
I_D=\frac{k_n}{2}(V_{GS}-V_T)^2
\]

A first-order channel-length-modulation correction is:

\[
I_D=\frac{k_n}{2}(V_{GS}-V_T)^2(1+\lambda V_{DS})
\]

These are **teaching-model equations** used to understand the shape of the curves. ngspice uses the SKY130 compact model for the actual simulation, which includes additional process/device effects.

### 6.4 Short-channel behaviour and velocity saturation

The workshop material also discusses velocity saturation. In a short-channel transistor, the electric field can become large enough that carrier velocity approaches a limiting value instead of continuing to increase proportionally with field. The long-channel square-law model then becomes less accurate.

The selected workshop figures below are included because they directly support this explanation. Other supplied screenshots covering CMOS inverter operation and voltage-transfer characteristics are not included because they are outside the scope of these NMOS DC-characterisation runs.

![Workshop comparison of NMOS characteristics](images/09_theory_device_characteristic_comparison.png)

![Velocity-saturation curve](images/10_theory_velocity_saturation_curve.png)

![Velocity-saturation explanation](images/11_theory_velocity_saturation_explanation.png)

---

## 7. Important simulation notes

### Why multiple curves appear

A nested sweep such as:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.5
```

does not vary both sources together along one diagonal path. ngspice sweeps `Vdd` and repeats that sweep at each `Vin` value. This is why an output-characteristic plot contains multiple curves.

### Why plot `-vdd#branch`

ngspice follows a defined current direction for voltage-source branch current. With the supply orientation used in these circuits, the reported branch current can be negative. Plotting `-vdd#branch` reverses the sign so the NMOS drain current is displayed as positive.

### Model warnings

A compact-model warning (including the negative `Eta0` warning observed in one run) should be reported accurately. Check whether ngspice completed the analysis and produced the expected data; do not silently suppress the warning or assume that every warning means the run failed.

---

## 8. What was completed and what is not claimed

- The two assigned circuits were adapted to the available SKY130 model and simulated in ngspice.
- Image 2 produced a 76-point nested DC sweep and an output-characteristic family.
- Image 1 produced a transfer-characteristic view with 19 gate/input sweep values visible in the recorded result.
- The separate Day 2 reference circuit produced a 190-point nested sweep.
- The original TSMC simulations are **not** claimed as completed because `tsmc_025um_model.mod` was unavailable.
- This repository contains selected plot and terminal screenshots as evidence. It does not claim to contain the complete original TSMC source decks or complete task-specific SKY130 netlist files where those source files were not available in the supplied material.

## 9. Repository layout

All images are kept together in one flat `images/` directory. The numeric prefixes give the reading order and make it easy to identify each image from the README.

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

The image order follows the README: Image 2 experiment, Image 1 experiment, separate workshop reference, then supporting theory. Only selected images relevant to the explanation are included; repeated or unrelated screenshots are not added just to increase the file count.

## 10. Reference material

The background topics are based on the supplied *CMOS and SPICE* workshop material, particularly the NMOS DC-characterisation and Day 2 discussions of output characteristics, transfer characteristics, and velocity saturation. The screenshots numbered 09–11 in `images/` are selected figures from the supplied workshop ZIP; they are supporting explanations, not measured results from the task simulations.
