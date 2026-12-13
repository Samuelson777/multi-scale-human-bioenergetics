# Multi-Scale Bioenergetics, Biomechanical Output, and Thermodynamic Limits of Power Within the Human Body: A Comparative and Systems-Level Synthesis

## Overview

This repository houses the research synthesis manuscript and accompanying single-page interactive web application (**Human Bioenergetics & Physiological Power Explorer**) authored by **Samuelson G**.

The work investigates how chemical free energy is transduced, partitioned, and dissipated across **nine orders of spatial magnitude**—from nanoscale mitochondrial proton-motive forces ($\sim 10^{-9}\text{ m}$) to whole-body human athletic performance, comparative zoological extremes, and wearable bioelectronic energy harvesting ($\sim 10^{0}\text{ m}$). By uniting non-equilibrium thermodynamics, organ-level metabolic scaling, neuro-epithelial electrophysiology, and musculoskeletal mechanics, this synthesis defines the physical and physiological ceilings governing human power output.

[![DOI](https://img.shields.io/badge/DOI%20ResearchGate-10.13140/RG.2.2.33882.99527-blue)](https://doi.org/10.13140/RG.2.2.33882.99527)  
[![Zenodo](https://img.shields.io/badge/Zenodo-blue)](https://zenodo.org/records/25162556)  
[![Academia.edu](https://img.shields.io/badge/Academia.edu-blue)](https://www.academia.edu/183933660/Multi_Scale_Bioenergetics_Biomechanical_Output_and_Thermodynamic_Limits_of_Power_Within_the_Human_Body_A_Comparative_and_Systems_Level_Synthesis) 

## Multi-Scale Architecture & Key Findings

### 1. Molecular & Mitochondrial Bioenergetics ($10^{-9}\text{ m}$)

* **In Situ Free Energy Amplification:** While standard biochemical hydrolysis of ATP yields $\Delta G^{\circ\prime}_{\text{ATP}} \approx -30.5\text{ kJ/mol}$, tight intracellular regulation of the $[\text{ATP}]/([\text{ADP}][\text{P}_i])$ ratio and $\text{Mg}^{2+}$ buffering amplifies the actual in situ phosphorylation potential to $-60\text{ to }-69\text{ kJ/mol}$ in resting human myocytes and neurons.

* **Daily Turnover vs. Standing Pool:** The human body maintains a standing pool of only $\sim 80\text{–}100\text{ g}$ of ATP yet recycles roughly its own body mass ($\sim 65\text{–}80\text{ kg/day}$) under basal conditions, scaling up to $>0.5\text{ kg/min}$ during peak aerobic exertion.

* **Temporal Crossover Kinetics:** High-power phosphagen (ATP-PCr) and glycolytic pathways dominate supramaximal bursts before yielding to mitochondrial oxidative phosphorylation at the $\sim 75\text{-second}$ **metabolic crossover point**.

### 2. Whole-Body Basal Partitioning & Cardiac Hemodynamics ($10^{-2}\text{–}10^{0}\text{ m}$)

* **High-Metabolic-Rate Organ Disproportionality:** Four core organs—the **liver, brain, heart, and kidneys**—account for only $5.48\%$ **of total adult body mass** yet consume $57.96\%$ **(**$\sim 81.70\text{ W}$**)** of total basal metabolic power ($\sim 80\text{–}100\text{ W}$ resting thermal dissipation).

* **Cardiac Power Output (**$\text{CPO}$**):** Operating continuously as a dual-circuit hydraulic pump ($\text{CPO} = \text{MAP} \times \text{CO} / 451$), the healthy human heart generates $\sim 1.0\text{–}1.3\text{ W}$ at rest and scales over fivefold to $6.0\text{–}7.5\text{ W}$ during maximal endurance exercise, while falling below $0.6\text{ W}$ in severe cardiogenic shock.

### 3. Neuro-Epithelial & Cellular Bioelectricity ($10^{-6}\text{–}10^{-1}\text{ m}$)

* **Regional Neural Energy Budgets:** Although the adult human brain consumes $\sim 20\text{ W}$ ($\sim 20\%$ of resting oxygen uptake) on $\sim 2\%$ of body mass, subcellular ATP allocation differs sharply by cytoarchitecture: **neocortical grey matter** dedicates $\sim 50\%$ of its ATP to excitatory synaptic signaling, whereas the **cerebellar cortex** allocates $\sim 54\%$ to maintaining resting membrane potentials across densely packed granule cells.

* **Endogenous Wound Batteries:** Polarized epithelial monolayers actively pump $\text{Na}^+$ and $\text{Cl}^-$ ions to maintain transepithelial potentials ($15\text{–}60\text{ mV}$). Tissue injury short-circuits this battery, generating lateral endogenous electric fields of $40\text{–}200\text{ mV/mm}$ that guide galvanotactic cell migration and tissue repair.

### 4. Myocellular Mechanics & Human Endurance Ceilings ($10^{-5}\text{–}10^{0}\text{ m}$)

* **Myosin Heavy Chain (MHC) Isoform Specialization:** Single-fiber power density scales across fiber phenotypes from slow oxidative **Type I** ($\sim 50\text{–}80\text{ W/L}$) to fast oxidative-glycolytic **Type IIa** ($\sim 150\text{–}250\text{ W/L}$) and fast glycolytic **Type IIx** ($\sim 300\text{–}450+\text{ W/L}$), trading thermodynamic efficiency ($\sim 20\text{–}25\%$ net mechanical efficiency) for peak shortening velocity.

* **Power-Duration Hyperbola & Alimentary Ceiling:** Short-to-medium duration performance follows the two-parameter Critical Power model, $P(t) = W'/t + CP$, where elite sprint cyclists exceed $1,800\text{–}2,200\text{ W}$ ($>25\text{ W/kg}$) for $<10\text{ s}$ and sustain $400\text{–}460\text{ W}$ ($6.0\text{–}6.7\text{ W/kg}$) at $CP$. Over multi-week ultra-endurance events, sustainable metabolic scope decays asymptotically toward the $\sim 2.5\times \text{BMR}$ **alimentary assimilation ceiling**.

### 5. Comparative Zoology & Bioelectronic Harvesting

* **Allometric Scaling vs. Evolutionary Extremes:** Resting metabolic rate scales across mammals via Kleiber's law ($P \propto M^{0.75}$), bounded at the extremes by mass-specific specialists such as hovering hummingbirds, Etruscan shrews, and burst-accelerating insects.

* **Wearable Energy Harvesting:** Non-invasive thermoelectric, kinetic/piezoelectric, and sweat-lactate biofuel harvesters recover $10\text{ }\mu\text{W}\text{ to }10\text{ mW}$—orders of magnitude below gross human metabolic dissipation, yet sufficient to power ultra-low-power implantable pacemakers ($\sim 10\text{–}50\text{ }\mu\text{W}$) and autonomous biosensors.

## Interactive Web Explorer

The companion single-page application (`index.html`) translates the manuscript's mathematical models and datasets into an interactive scientific dashboard:

* **In Situ** $\Delta G_{\text{ATP}}$ **& Adenylate Energy Charge Simulator:** Adjust intracellular $[\text{ATP}]$, $[\text{ADP}]$, and $[\text{P}_i]$ concentrations in real time to observe non-equilibrium phosphorylation potential shifts and thermodynamic efficiency.

* **Exercise Duration Crossover Scrubber:** Interactive timeline illustrating ATP resynthesis contributions across phosphagen, glycolytic, and oxidative pathways from $1\text{ s}$ to $3,600\text{ s}$.

* **Age-Stratified Organ Power & Hemodynamic CPO Calculator:** Compare organ mass percentages against basal wattage across developmental cohorts and simulate Cardiac Power Output under resting, athletic, and clinical heart-failure states.

* **Neural Subcellular Budget & Wound Battery Inspector:** Interactive breakdown of neocortical vs. cerebellar ATP partitioning and transepithelial bioelectric gradients.

* **Critical Power (**$CP$**) & Multi-Day Alimentary Decay Models:** Dynamic power-duration curves for elite athletic phenotypes alongside longitudinal metabolic scope decay trajectories.

* **Comparative Species & Bioelectronic Harvester Matrix:** Filterable cross-species metabolic scaling explorer and wearable power-harvesting comparison tool.

## Repository Structure

```
├── index.html                  # Self-contained interactive web dashboard (HTML5, Tailwind CSS, Chart.js)
├── README.md                   # Project documentation, synthesis summary, and citation metadata
├── manuscript/                 # Formatted research paper files (PDF / LaTeX / DOCX)
│   └── Multi_Scale_Bioenergetics_Samuelson_G.pdf
└── LICENSE                     # Dual licensing information (CC BY 4.0 for text/data, MIT for code)


```

## Getting Started

### Running Locally

Because the interactive explorer is engineered as a zero-build, single-file web application (`index.html`), no package managers or local servers are required:


## Citation

If you reference this synthesis, its compiled datasets, or the interactive visualization framework in academic or educational work, please cite:

```
@misc{samuelson2026bioenergetics,
  author       = {Samuelson, G.},
  title        = {Multi-Scale Bioenergetics, Biomechanical Output, and Thermodynamic Limits of Power Within the Human Body: A Comparative and Systems-Level Synthesis},
  year         = {2026},
  publisher    = {Open Science Repository / GitHub},
  note         = {Interactive Systems Dashboard and Research Synthesis}
}


```

## Conclusion

Power within the human body is not governed by a single bottleneck, but by a tightly coupled hierarchy of thermodynamic, structural, and transport constraints across spatial and temporal scales. At the molecular level, living cells maintain far-from-equilibrium adenylate ratios that nearly double the free energy harvested per mole of ATP hydrolyzed, yet macroscopic mechanical work remains bounded by a $\sim 20\text{–}25\%$ chemomechanical conversion efficiency that obligates continuous heat dissipation. At the systems level, high-cost visceral and neural tissues claim nearly three-fifths of resting basal expenditure from less than six percent of body mass, while peak external mechanical output transitions seamlessly from millisecond phosphagen bursts ($>2,000\text{ W}$) to critical aerobic thresholds ($\sim 400\text{–}460\text{ W}$) and ultimately to the $\sim 2.5\times \text{BMR}$ gastrointestinal assimilation limit over multi-day horizons.

By pairing a rigorous systems-level synthesis with an open-access interactive explorer (`index.html`), this project demonstrates how fundamental physical laws unify cellular biochemistry, clinical hemodynamics, athletic physiology, comparative biology, and next-generation bioelectronic engineering.

## License

* **Manuscript, Synthesized Data & Figures:** Licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

* **Interactive Web Application (`index.html`):** Licensed under the [MIT License](https://github.com/Samuelson777/multi-scale-human-bioenergetics/blob/main/LICENSE).
