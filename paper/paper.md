---
title: 'energese: ggplot2 layers for H.T. Odum''s Energy Systems Language'
tags:
  - R
  - ggplot2
  - systems ecology
  - energy systems language
  - emergy
  - reproducible diagrams
authors:
  - name: Eric Scheier
    orcid: 0000-0001-9849-9089
    affiliation: 1
affiliations:
  - name: Environment, Ecology & Energy Program, University of North Carolina at Chapel Hill, USA
    index: 1
date: 24 December 2026
bibliography: paper.bib
---

# Summary

`energese` is an R package that implements the ten canonical symbols of Howard T.
Odum's *Energy Systems Language* (ESL) — also called *Energese* or the *energy
circuit language* — as first-class `ggplot2` layers [@wickham2016]. ESL is a visual
grammar for diagramming the flows and storages of energy (and, by Odum's emergy
accounting, of any resource) through ecological and socio-economic systems
[@odum1994; @brown2004]. Each of its symbols — source, generic flow, storage,
consumer, interaction, producer, switch, self-limiter, heat sink, and money
transaction — is exposed by `energese` as a proper `geom_odum_*()` with standard
aesthetics (`x`, `y`, `width`, `height`, `fill`, `colour`, `alpha`, `linewidth`),
vectorised over the rows of a data frame and composable in an ordinary `ggplot()`
pipeline. Symbol geometry follows the canonical reference chart, which the package
reproduces from R via `plot_energese_reference()`. Low-level vertex helpers that
return tibbles of polygon coordinates are also exported for users who want to
hand-compose `geom_polygon()` layers. The package is MIT-licensed, documented with
`roxygen2` and `pkgdown`, and tested with `testthat`.

# Statement of need

ESL is a standard notation across systems ecology, ecological economics, and emergy
analysis [@odum1994; @odumpigeon1970; @brown2004], but in practice its diagrams are
drawn by hand or in general-purpose or proprietary drawing tools. That makes them
non-reproducible: a diagram cannot be regenerated from data, version-controlled
alongside an analysis, or restyled programmatically, and it drifts from the model it
is meant to depict. Researchers who work in a reproducible R workflow have had no way
to produce ESL figures within it.

`energese` fills that gap by making ESL a grammar-of-graphics citizen. Because each
symbol is a real `ggplot2` geom driven by a data frame, energy-systems diagrams
become *reproducible artifacts*: they are generated from the same tabular data that
parameterises a model, they re-render deterministically, and they compose with the
rest of a `ggplot2` figure (scales, facets, themes, annotations). This supports three
audiences: systems-ecology and emergy researchers who want publication figures under
version control; instructors teaching ESL who need a quick, canonical reference
(`plot_energese_reference()`); and modellers in adjacent fields — including household
energy-adequacy and energy-justice work, the context in which the package was
developed — who want to diagram resource flows directly from their analysis data.

# Example

```r
library(ggplot2)
library(energese)

# a minimal solar food web, laid out from a data frame
ggplot() +
  geom_odum_source(aes(x = 0, y = 2)) +        # the Sun
  geom_odum_producer(aes(x = 2, y = 2)) +      # grass
  geom_odum_consumer(aes(x = 4, y = 2)) +      # grazers
  geom_odum_heat_sink(aes(x = 2, y = 0)) +     # dissipated heat
  coord_equal() + theme_void()

# the full canonical reference chart, rendered from R
plot_energese_reference()
```

# Availability

`energese` is available on GitHub at <https://github.com/ericscheier/energese> with
documentation at <https://energese.org>. It depends only on `ggplot2` and `tibble`
and requires R \(\geq\) 4.1.

# Acknowledgements

ESL is the work of Howard T. Odum and the systems-ecology tradition he founded; this
package only renders its notation. Development was supported by the author's doctoral
research on household energy adequacy at the University of North Carolina at Chapel
Hill.

# References
