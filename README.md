# amc-cheatsheet

Atmospheric Multiphase Chemistry Cheat Sheet

A single interactive HTML page: open `index.html` in a browser. It needs no build step and no server.
Web fonts come from Google Fonts; without a network the page falls back to system fonts.

## What is on it

- A droplet schematic of the six uptake steps (gas diffusion, accommodation, bulk diffusion, Henry equilibrium,
  bulk and interfacial reaction) with hover cards.
- Three live calculators: aqueous partitioning against the effective Henry constant, S(IV) oxidation rates
  against pH, and an uptake/time-scale calculator.
- Reference panels: units, Henry constants, acid constants, activity models, aqueous rate constants, sulfur,
  nitrogen, organics, the air-water interface, dust and soot, models, and a list of resources and references.

## Sources and status

- Built around Scheres Firak, Schaefer, Mujahid and Herrmann (2026), Atmospheric chemistry: from the gas phase
  to the multiphase system, ChemTexts 12:12, https://doi.org/10.1007/s40828-026-00226-w (CC BY 4.0).
  Layout idea: J. L. Jimenez, Atmospheric Chemistry Cheat Sheet (2015).
- Henry constants, acid constants, accommodation coefficients and rate constants were compared with an
  MCM3.3.1-CAPRAM4.0 mechanism; differences are noted in the hover cards.
- Values are rounded for orientation. Many literature values and the "further references" list were written
  from memory and are not verified against the original papers. Check the primary source before using a number.
