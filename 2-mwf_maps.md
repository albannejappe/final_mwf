---
title: Exploring Myelin Water Fraction Maps
kernelspec:
  name: python3
  display_name: Python 3
---

# Exploring Myelin Water Fraction Maps

## Learning objectives

By estimating the **Myelin Water Fraction (MWF)** voxel by voxel across an imaging slice, we obtain a quantitative **MWF map**. In this section, you will learn how to:

- Interpret a real *in vivo* **spinal cord MWF map** reconstructed from multi-echo spin-echo MRI data in qMRLab.
- Distinguish qualitative $T_2$-weighted contrast from quantitative MWF maps.
- Recognize the anatomical signature of white matter tracts, gray matter, and focal demyelinating lesions.

---

## Real *in vivo* Spinal Cord MRI Example (qMRLab Dataset)

To see what a quantitative MWF map looks like in practice, the figure below displays **real *in vivo* human spinal cord MRI data downloaded from the official [qMRLab](https://qmrlab.org/) example dataset** (`mwf` model).

This multi-echo spin-echo (CPMG) acquisition was fitted voxel by voxel in MATLAB using qMRLab's multi-exponential $T_2$ model:

- **Left — First Spin-Echo Image ($TE_1$):** Shows standard anatomical contrast where the surrounding cerebrospinal fluid (CSF) appears bright and the central gray matter appears slightly brighter than the surrounding white matter.
- **Right — Quantitative MWF Map ($0\text{–}50\%$):** Isolates the short-$T_2$ myelin water fraction in each voxel, clearly delineating the spinal cord's internal anatomy:
  - **Surrounding white matter columns ($MWF \approx 20\text{–}40\%$):** The dorsal, lateral, and ventral white matter tracts are densely myelinated and appear bright yellow-white.
  - **Central butterfly-shaped gray matter ($MWF \approx 5\text{–}15\%$):** The characteristic H-shaped gray matter horns contain far less myelin and stand out in dark red.
  - **Cerebrospinal fluid ring ($MWF \approx 0\%$):** The subarachnoid CSF surrounding the cord consists of free water with no myelin-trapped compartment, appearing completely black.

:::{include} notebooks/mwf_real_qmrlab.ipynb
:::

---

## Interactive Simulation: Healthy vs. Demyelinated Tissue Map

While the real qMRLab dataset above illustrates a healthy spinal cord slice, simulations help us visualize how pathology alters both images simultaneously. Use the buttons above the figure below to switch between a **healthy model** and a **focal demyelinating lesion** (such as an MS plaque):

:::{include} notebooks/mwf_maps.ipynb
:::

---

## Guided Interpretation Exercise

Compare the two maps in the visualizations above:

1. **In the real spinal cord dataset (Section 1), why does the central H-shaped butterfly appear dark red on the MWF map while the surrounding ring of CSF is completely black ($0\%$)?**
2. **In the interactive simulation (Section 2), switch between "Healthy White Matter" and "Demyelinating Lesion (MS)". How do both the $T_2$-weighted image (left) and the MWF map (right) change inside the lesion?**

::::{dropdown} Show solutions
:color: success
:icon: check-circle

1. **Gray matter vs. pure free water:** The central H-shaped region is spinal gray matter, which contains neuronal cell bodies and a small amount of myelinated fibers ($MWF \approx 5\text{–}15\%$, dark red). In contrast, the outer ring is pure cerebrospinal fluid (CSF) with no myelin bilayers at all ($MWF = 0\%$, black), even though CSF is very bright on the $T_2$-weighted image.
2. **Opposite contrast changes in both maps:** When switching to the demyelinating lesion, the lesion becomes **brighter (hyperintense)** on the $T_2$-weighted image due to edema and increased free water, while simultaneously becoming **darker (hypointense)** on the quantitative MWF map due to localized myelin loss.
::::
