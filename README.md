# amc-cheatsheet

Atmospheric Multiphase Chemistry Cheat Sheet

**Open it online: https://karljohnsonnn.github.io/amc-cheatsheet/**

A single interactive HTML page: open the link above, or `index.html` in a browser. It needs no build step and no server.
Equations and the hover cards are typeset in LaTeX fonts by KaTeX (with mhchem), loaded from the jsDelivr CDN;
web fonts come from Google Fonts. Without a network the page shows shorter plain-HTML cards and system fonts.

## What is on it

- A droplet schematic of the six uptake steps (gas diffusion, accommodation, bulk diffusion, Henry equilibrium,
  bulk and interfacial reaction), the gas phase that feeds them (emission, gas-phase oxidation, the concentration
  profile towards the drop) and the processes linked to them, with a key to every symbol of the uptake equation.
- A field map: 94 topics of the field on one wheel, with 108 cross-connections, in seven parts read clockwise
  from emissions to impacts. Each topic card has a plain-language paragraph; an 11-stop path guides newcomers.
  Hover a topic or a curve to read it, click to pin it; a pinned topic keeps its connections lit and links to
  its section of the sheet. All 94 topics carry a "state of the art" note (416 papers): written from journal articles retrieved on 2026-12-01
  and 2026-12-02, every DOI checked at Crossref and every sentence checked against the abstracts it cites, before and
  after an editing pass. The notes report what the papers claim, not whether the field agrees. Filters for connection type,
  evidence level and decade, and a search.
- Three live calculators: aqueous partitioning against the effective Henry constant, S(IV) oxidation rates
  against pH, and an uptake and time-scale calculator.
- Reference panels: units, Henry constants, acid constants, activity models, aqueous rate constants, sulfur,
  nitrogen, organics, the air-water interface, dust and soot, models, and resources and references.
- Evidence marks (established, debated, open problem) on the panels and topics where it matters.
- Hover cards written for readers new to chemistry: short paragraphs, terms defined in each card, every equation
  on its own centred line, worked examples with the arithmetic.
- A 3D field cloud (`cloud.html`, linked from the field map): the 94 topics as glowing point clusters, each domain marked
  by a typical glyph (H₂O, •OH, SO₄²⁻, …). Two layouts: Structure (part > domain > topic, pulled together by the
  connections) and Axes (x where it happens, y decade, z how settled). Zooming in names every topic in view and shows
  a group's dependencies by type with its meta information. Every topic carries a small line pictogram of what it is
  about. It turns slowly (speed adjustable) around the zoomed group; click a topic to stop, empty space to turn again. Needs WebGL; three.js comes from the jsDelivr CDN.
- A light/dark switch in the section bar (follows the system until clicked).
- Every section folds from its title; "Collapse all" in the section bar. A card index at the end lists every
  hover card as plain text, so the page can be searched and printed.

## Sources and status

- Built around Scheres Firak, Schaefer, Mujahid and Herrmann (2026), Atmospheric chemistry: from the gas phase
  to the multiphase system, ChemTexts 12:12, https://doi.org/10.1007/s40828-026-00226-w (CC BY 4.0).
  Layout idea: J. L. Jimenez, Atmospheric Chemistry Cheat Sheet (2015).
- Henry constants, acid constants, accommodation coefficients and rate constants were compared with an
  MCM3.3.1-CAPRAM4.0 mechanism; differences are noted in the hover cards.
- The references were matched against Crossref (authors, year, volume, pages, DOI). Claims that were wrong or
  overstated were corrected against the primary papers, among them the NO2 + S(IV) rate constant
  (Lee and Schwartz 1983 give a lower limit of 2e6 M-1 s-1), seawater ionic strength, black-carbon data,
  Fe(III)-oxalate constants and the H2O2 + S(IV) enhancement at high ionic strength.
- Values are rounded for orientation. Check the primary source before using a number in a model or a paper.
