---
title: Healthy and Demyelinated Tissue
kernelspec:
  name: python3
  display_name: Python 3
---

# Healthy and Demyelinated Tissue

## Learning objectives

Myelin Water Fraction (MWF) imaging is widely investigated as a quantitative biomarker of myelin integrity in neurological disorders such as **multiple sclerosis (MS)**, leukodystrophies, and spinal cord injury.

In this activity, you will:
- Understand how demyelination and accompanying edema/inflammation alter both water compartments ($MWF$ and $T_{2,IEW}$).
- Recognize the signature of focal white matter lesions on *in vivo* brain MRI scans of patients with multiple sclerosis.
- Isolate the individual and combined effects of myelin loss and $T_{2,IEW}$ prolongation on the multi-exponential $T_2$ decay curve.

---

## Biophysical changes in pathological white matter

In healthy white matter, densely packed myelin sheaths trap a substantial fraction of water ($MWF \approx 15\text{–}20\%$), producing a distinct short-$T_2$ component ($T_{2,MW} \approx 20\text{ ms}$) alongside intra- and extracellular water ($T_{2,IEW} \approx 80\text{ ms}$).

During **demyelinating pathology**:
- Breakdown of myelin lipid bilayers reduces the myelin water compartment ($MWF$ decreases).
- Accompanying **edema, inflammation, and axonal loss** expand the intra-/extracellular space and shift $T_{2,IEW}$ toward longer relaxation times.

| Tissue condition | Typical MWF (%) | $T_{2,MW}$ (ms) | $T_{2,IEW}$ (ms) | Primary biophysical mechanism |
| :--- | :---: | :---: | :---: | :--- |
| **Healthy white matter** | $15\text{–}20\%$ | $\approx 20\text{ ms}$ | $\approx 80\text{ ms}$ | Intact, tightly packed myelin bilayers |
| **Normal-appearing WM (MS)** | $12\text{–}16\%$ | $\approx 20\text{ ms}$ | $80\text{–}90\text{ ms}$ | Subtle, diffuse myelin loss |
| **Acute / chronic MS lesion** | $2\text{–}8\%$ | $\approx 20\text{ ms}$ | $95\text{–}130\text{ ms}$ | Severe demyelination + edema/gliosis |

### Why does $T_{2,IEW}$ increase in diseased tissue?

In addition to lowering the Myelin Water Fraction ($MWF$), neurological pathology typically shifts the intra- and extracellular water relaxation time ($T_{2,IEW}$) toward longer values (from $\approx 80\text{ ms}$ up to $95\text{–}130\text{ ms}$). Three main microstructural mechanisms explain this prolongation:

- **Vasogenic edema and inflammation:** Breakdown of the blood–brain barrier during active demyelination leads to fluid accumulation in the tissue. Because free water molecules tumble much more rapidly and experience fewer macromolecular interactions than bound water, their transverse relaxation time ($T_2$) is significantly longer.
- **Expansion of the extracellular space (axonal loss and tissue rarefaction):** When myelin sheaths and axons degenerate, the tightly packed white matter architecture becomes looser. Water protons diffuse in larger, less restricted extracellular spaces with fewer membrane surfaces to accelerate relaxation, further increasing $T_{2,IEW}$.
- **Glial proliferation (gliosis):** In chronic lesions, damaged axons are partially replaced by reactive astrocytes and scar tissue with higher water content and lower macromolecular density than intact myelin, maintaining an elevated $T_{2,IEW}$.

---

## Clinical Example: Multiple Sclerosis (MS) Lesions *in vivo*

The figure below illustrates a real *in vivo* brain MRI scan from a patient with **multiple sclerosis (MS)**, with focal white matter lesions circled in red:

:::{figure} images/ms_circles.png
:name: fig-ms-lesions
:width: 85%
:align: center

**Real *in vivo* brain MRI in Multiple Sclerosis (MS):** Focal demyelinating white matter lesions (circled in red) exhibit both severe myelin loss (markedly reduced MWF) and increased free water/edema (prolonged $T_{2,IEW}$), creating strong contrast relative to surrounding normal-appearing white matter.
:::

Inside the plaques highlighted in red:
- **Loss of myelin bilayers** drastically lowers the local **MWF**, making the lesions appear as dark, hypointense regions on quantitative MWF maps.
- **Accompanying edema and axonal loss** simultaneously prolong **$T_{2,IEW}$**, which drives the hyperintense appearance of these plaques on conventional $T_2$-weighted and FLAIR images—and explains why the diseased signal curve remains elevated at late echo times ($TE > 120\text{ ms}$) in the simulation below.

---

## Interactive Simulation: Isolating Demyelination vs. Edema

Use the buttons above the figure below to compare **healthy white matter** ($MWF = 20\%, T_{2,IEW} = 80\text{ ms}$) against three pathological scenarios:

1. **Healthy WM:** Baseline reference ($MWF = 20\%, T_{2,IEW} = 80\text{ ms}$).
2. **Pure Demyelination:** Only the myelin water fraction drops ($MWF = 5\%$), while $T_{2,IEW}$ remains unchanged ($80\text{ ms}$).
3. **Edema Only:** Myelin remains intact ($MWF = 20\%$), but inflammation/edema prolongs $T_{2,IEW}$ to $115\text{ ms}$.
4. **MS Lesion (Both):** Combined demyelination ($MWF = 5\%$) and prolonged $T_{2,IEW}$ ($115\text{ ms}$), as observed in active MS plaques.

- **Left plot:** Signal decay $S(TE)$ compared against the healthy reference curve, with the **shaded gray area** highlighting the signal difference $\Delta S(TE)$ across echo times.
- **Right plot:** Stacked bar breakdown comparing the relative proportions of **Myelin Water ($MWF$)** and **Intra-/Extracellular Water ($IEW$)**.

:::{include} notebooks/healthy_demyelinated.ipynb
:::

---

## Self-assessment exercise

Explore the four scenarios in the interactive figure above and answer the following questions:

1. **Pure Demyelination vs. Healthy WM:** Select *"2. Pure Demyelination"*. Does the demyelinated signal curve stay **above** or **below** the healthy reference curve across echo times, and why?
2. **Combined MS Lesion (Crossover effect):** Select *"4. MS Lesion (Both)"*. Why is the diseased signal curve initially **higher** than the healthy curve at early-to-intermediate echo times ($TE \approx 15\text{–}45\text{ ms}$) and remains elevated at late echo times ($TE > 100\text{ ms}$)?
3. **Clinical specificity:** Why is multi-exponential MWF imaging more specific to myelin loss than a standard mono-exponential $T_2$ measurement?

::::{dropdown} Show solutions
:color: success
:icon: check-circle

1. **Always above the healthy curve in pure demyelination:** Because total normalized signal at $TE = 0$ is fixed to $1$ ($A_{MW} + A_{IEW} = 1$), reducing $MWF$ from $20\%$ to $5\%$ shifts $15\%$ of the water pool from the fast-decaying compartment ($T_{2,MW} = 20\text{ ms}$) into the slower intra-/extracellular compartment ($T_{2,IEW} = 80\text{ ms}$). As a result, less signal decays rapidly at early echo times, keeping the curve higher than the healthy reference.
2. **Synergistic elevation from reduced fast decay and prolonged $T_{2,IEW}$:** In an MS lesion, both effects push the normalized decay curve upward relative to healthy white matter: fewer protons decay rapidly in the myelin compartment ($MWF = 5\%$), while the remaining $95\%$ in the intra-/extracellular space decay much more slowly ($T_{2,IEW} = 115\text{ ms}$ instead of $80\text{ ms}$).
3. **Separating myelin from water content/edema:** Comparing scenarios *"2. Pure Demyelination"* and *"3. Edema Only"* shows that both pathologies elevate the overall $T_2$ signal curve. A mono-exponential $T_2$ fit cannot distinguish whether a longer $T_2$ comes from myelin loss or from edema/inflammation, whereas multi-exponential MWF isolates the short-$T_2$ myelin water fraction specifically.
::::

:::{important}
This is a simplified educational model. While a decrease in MWF is strongly associated with demyelination, MWF remains an indirect marker of myelin water and can also be influenced by iron deposition, axonal density, and inter-compartmental water exchange.
:::
