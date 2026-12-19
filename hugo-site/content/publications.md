---
title: "Publications"
---

## Patents

### System and method for a recommendation mechanism regarding store remodels

**US Patent 11,113,652 B2**. Published as [US 2020/0090101 A1](https://patents.google.com/patent/US20200090101A1/en).

| | |
|---|---|
| **Inventors** | Nikesh Srivastava, Sameer Shah, Uruj Fatima |
| **Assignee** | Walmart Apollo LLC |
| **Application** | US 16/569,892, filed 13 Sep 2019 |
| **Published** | 19 Mar 2020 |
| **Granted** | 7 Sep 2021 |
| **Status** | Active |

A large retailer has to decide which of its stores to remodel each year, with a limited budget.
The patent describes an iterative, tiered system that recommends which stores to remodel:

1. **Forecast the impact.** A Bayesian Structural Time Series model estimates how each store's
   performance would change with or without a remodel.
2. **Classify and cost.** An ensemble classifier flags the stores that need a remodel, and a cost
   model estimates what each one would cost.
3. **Optimise the portfolio.** The forecasts and costs feed an optimisation model. It picks the
   best set of stores that fits the budget and other business constraints.
4. **Remodel.** Work begins on the selected stores, and their results feed the next round.

[View on Google Patents](https://patents.google.com/patent/US11113652B2/en) ·
[Download PDF](https://patentimages.storage.googleapis.com/fd/c7/14/2b25c3f4882177/US20200090101A1.pdf)

{{< pdf src="https://patentimages.storage.googleapis.com/fd/c7/14/2b25c3f4882177/US20200090101A1.pdf" title="Published application, US 2020/0090101 A1" >}}

## Academic projects

### The Möbius Transformations

**Undergraduate final-year project in Mathematics**, Indian Institute of Science (IISc), Bangalore, 2015.
Supervised by Prof. Kaushal Verma.

Möbius transformations are maps of the form *g(z) = (az + b) / (cz + d)* on the extended complex
plane. They map circles to circles and form a group under composition. The project studies them in
detail and builds up to discrete groups:

1. **In higher dimensions.** Möbius transformations on ℝⁿ ∪ {∞} are defined as compositions of
   reflections in spheres and planes. The project looks at the group they form, its topology, and
   how the Poincaré extension gives two models of hyperbolic space (the upper half-space and the
   unit ball).
2. **On the complex plane.** Each transformation corresponds to a 2×2 matrix in SL₂(ℂ). The trace
   of that matrix sorts the transformations into parabolic, elliptic and hyperbolic (loxodromic)
   types, by their fixed points, and describes how their iterates behave.
3. **Discrete groups.** An introduction to Fuchsian groups, the discrete subgroups of PSL₂(ℝ),
   and the theorem that a subgroup is Fuchsian exactly when it acts properly discontinuously on
   the upper half-plane.

#### Synopsis

{{< pdf src="docs/BS_Project_Synopsis.pdf" title="Synopsis (4 pages)" >}}

#### Presentation slides

{{< pdf src="docs/BS_Project_Presentation.pdf" title="Presentation slides" ratio="4 / 3" >}}
