# Classification Taxonomy

Use collection paths that are stable enough for long-term references. Prefer moving uncertain papers into `inbox/` first instead of forcing a weak category.

## Naming Rules

- Use lowercase ASCII path segments where practical.
- Use hyphens for multiword English terms.
- Keep paths short and topic-oriented.
- Avoid author names, years, or one-off experiment names as top-level collection names.
- Use `reviews` for broad review articles that span multiple technical collections.
- When a paper belongs to multiple topics, place it in the primary technical context and record secondary tags in notes.

## Initial Collections

```text
physics/
  hedp/
  laser-plasma/
  strong-field-qed/
  pic/
  radiation-sources/
ai-for-science/
  ml-for-plasma/
  surrogate-models/
methods/
  diagnostics/
  simulation/
reviews/
```

## Collection Guidance

`physics/hedp`
: High-energy-density physics, warm dense matter, ICF-adjacent experiments, high-pressure plasma states, and HEDP review papers.

`physics/laser-plasma`
: Laser wakefield acceleration, plasma waveguides, laser-solid interaction, laser-driven acceleration, and related experiment/theory papers.

`physics/strong-field-qed`
: Nonlinear Compton scattering, Breit-Wheeler pair production, radiation reaction, QED cascades, and strong-field effects in plasma or laser environments.

`physics/pic`
: Particle-in-cell methods, PIC code papers, algorithms, benchmark studies, numerical stability, and simulation infrastructure.

`physics/radiation-sources`
: Betatron radiation, gamma-ray sources, bremsstrahlung sources, X-ray generation, neutron/photon diagnostics from plasma or accelerator sources.

`ai-for-science/ml-for-plasma`
: ML models for plasma diagnosis, acceleration optimization, surrogate inference, control, reconstruction, or data analysis.

`ai-for-science/surrogate-models`
: General surrogate modeling, reduced-order models, emulator methods, uncertainty-aware scientific ML, and cross-domain model papers relevant to the library.

`methods/diagnostics`
: Experimental diagnostics, detector methods, image analysis, spectroscopy, radiography, and measurement workflows.

`methods/simulation`
: Simulation methodology not specific to PIC, numerical methods, benchmark suites, workflow automation, and reproducibility infrastructure.

`reviews`
: Reviews, roadmaps, tutorials, and survey papers whose primary value is synthesis rather than a single technical result.

## When To Create A New Collection

Create a new collection only when at least one condition is met:

- Five or more papers clearly share a narrower topic.
- The topic is a recurring research direction for the user.
- The existing categories would hide important retrieval intent.

Document new collections in this file and update `README.md` if the taxonomy meaningfully changes.

