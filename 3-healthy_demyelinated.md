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
- Compare the multi-exponential $T_2$ decay curves and $T_2$ distributions of healthy white matter versus demyelinated tissue.
- Understand how myelin loss and accompanying inflammation/edema alter the two water compartments.

---

## Comparing healthy and pathological white matter

In healthy white matter, densely packed myelin sheaths trap a substantial fraction of water ($MWF \approx 15\text{–}20\%$), producing a distinct short-$T_2$ peak ($T_2 < 40\text{ ms}$).

During **demyelination**:
- Breakdown of myelin bilayers reduces the myelin water compartment ($A_{MW}$ decreases), shrinking the short-$T_2$ peak.
- Accompanying **edema, inflammation, or axonal loss** often expands the intra-/extracellular water space ($A_{IEW}$ increases) and shifts $T_{2,IEW}$ toward longer relaxation times.

| Tissue condition | Typical MWF (%) | $T_{2,MW}$ (ms) | $T_{2,IEW}$ (ms) | Primary biophysical mechanism |
| :--- | :---: | :---: | :---: | :--- |
| **Healthy white matter** | $15\text{–}20\%$ | $\approx 20\text{ ms}$ | $\approx 80\text{ ms}$ | Intact myelin bilayers |
| **Normal-appearing WM (MS)** | $12\text{–}16\%$ | $\approx 20\text{ ms}$ | $80\text{–}90\text{ ms}$ | Subtle diffuse myelin loss |
| **Acute / chronic MS lesion** | $2\text{–}8\%$ | $\approx 20\text{ ms}$ | $95\text{–}130\text{ ms}$ | Severe demyelination + edema |

### Why does $T_{2,IEW}$ increase in diseased tissue?

In addition to reducing the Myelin Water Fraction ($MWF$), neurological pathology typically shifts the intra- and extracellular water relaxation time ($T_{2,IEW}$) toward longer values (for example, from $\approx 80\text{ ms}$ in healthy white matter up to $95\text{–}130\text{ ms}$ in active or chronic lesions). Three main microstructural mechanisms explain this prolongation:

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

Inside the lesions highlighted in red:
- **Loss of myelin bilayers** drastically lowers the local **MWF**, making the plaques appear as dark, hypointense regions on quantitative MWF maps.
- **Accompanying edema and axonal loss** simultaneously prolong **$T_{2,IEW}$**, which drives the hyperintense appearance of these plaques on conventional $T_2$-weighted and FLAIR images—and explains why the diseased signal curve remains elevated at late echo times ($TE > 120\text{ ms}$) in the simulation below.

---

## Interactive simulation

Use the slider below to adjust the **MWF of the demyelinated tissue** (from $2\%$ to $20\%$) while comparing it against a healthy white matter reference ($MWF = 20\%$):

- **Left plot:** Normalized signal decay $S(TE)$ over echo time.
- **Right plot:** Underlying $T_2$ distribution showing the myelin water peak ($T_2 < 40\text{ ms}$) and the intra-/extracellular water peak ($T_2 > 40\text{ ms}$).

:::{include} notebooks/healthy_demyelinated.ipynb
:::

---

## Self-assessment exercise

Consider the following questions while exploring the simulation:

1. **Initial signal contribution:** How does a decrease in MWF (from $20\%$ down to $5\%$) affect the area under the short-$T_2$ peak ($T_2 < 40\text{ ms}$) and the initial rapid drop of the signal curve?
2. **Evolution over echo time ($TE$):** How does the difference between the healthy and demyelinated signal curves evolve from early echo times ($TE < 40\text{ ms}$) to late echo times ($TE > 120\text{ ms}$)?
3. **Clinical specificity:** Why is MWF more specific to myelin loss than a standard mono-exponential $T_2$ measurement?

::::{dropdown} Show solutions
:color: success
:icon: check-circle

1. **Reduced short-$T_2$ peak and flatter initial decay:** Lowering MWF from $20\%$ to $5\%$ shrinks the short-$T_2$ peak by a factor of 4. Because less water undergoes rapid relaxation ($T_{2,MW} = 20\text{ ms}$), the steep initial drop at early echo times ($TE < 40\text{ ms}$) becomes noticeably flatter.
2. **Crossover between early and late echoes:** At very early echoes ($TE \approx 10\text{–}40\text{ ms}$), the demyelinated curve initially stays slightly higher if $T_{2,IEW}$ is prolonged by edema, or diverges depending on total water content. At late echoes ($TE > 120\text{ ms}$), myelin water has completely decayed in both tissues, so the separation between the two curves is driven solely by the difference in $T_{2,IEW}$ ($80\text{ ms}$ vs. $105\text{ ms}$).
3. **Separating myelin from water content/edema:** A mono-exponential $T_2$ fit averages all water compartments together and cannot distinguish whether an elevated $T_2$ comes from demyelination or from inflammation/edema. Multi-exponential MWF isolates the short-$T_2$ water trapped within myelin sheaths, providing a more direct indicator of myelin integrity.
::::

:::{important}
This is a simplified educational model. While a decrease in MWF is strongly associated with demyelination, MWF remains an indirect marker of myelin water and can also be influenced by iron deposition, axonal density, and inter-compartmental water exchange.
:::
