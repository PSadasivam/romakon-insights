# Changelog

Releases are archived permanently at Zenodo (all versions: [10.5281/zenodo.25577019](https://doi.org/10.5281/zenodo.25577019)).
Published findings and registered predictions are never edited silently; corrections are released and
explained here.

## v1.1.0 · December 23, 2026

Archived: [10.5281/zenodo.25584672](https://doi.org/10.5281/zenodo.25584672).

Second Field Note, plus precision updates to the first.

- Field Note 02, "The Past Is Still Changing": an approach-by-approach comparison of the April 30 and December
  22, 2026 archive snapshots. The 1900 to 1909 record grew by 36 (+3.9%): 15 approaches from asteroids
  discovered in 2026, 16 from refined orbits of known asteroids, 9 from other newcomers, 4 removed. Adds
  `snapshot_comparison.csv` (per decade, by cause) and `uncertainty_1900_1909.csv` (JPL 3-sigma timing
  uncertainty, added vs earlier approaches). Commits to repeating the measurement on April 30, 2027.
- Precision: the archive covers close approaches listed in NASA/JPL's close-approach data (near-Earth
  objects: almost all asteroids; 8 of 34,034 rows are comets, none inside one lunar distance, so no Field Note
  01 figure changes). Interpretive wording now states that the evidence is consistent with changing
  observational capability, rather than implying correlation proves cause.
- Field Note 01: added `data/retroactive_growth.csv`, the per-decade counts behind "the past keeps changing",
  and stated the figure precisely (1900 to 1909: 932 to 968, +3.9%, between the April 30 and December 22, 2026
  snapshots; previously rounded to 4%).

## v1.0.1 · December 23, 2026

Archived: [10.5281/zenodo.25582968](https://doi.org/10.5281/zenodo.25582968).

**Correction to Field Note 01.** v1.0.0 described the archive as holding "34,034 passes in all". That figure
was the total held, including 25 close approaches predicted for the four weeks after the December 22, 2026
cutoff. The recorded count before the cutoff was 34,009. The text now says so, and states the counting rule:
figures count recorded approaches (dated before the cutoff); predicted approaches are excluded.

Unchanged: every finding, the chart, both data files and prediction P-2026-01. The 1,682 passes inside one
lunar distance include no predicted approaches.

## v1.0.0 · December 23, 2026

First release: Field Note 01 ("The Sky Didn't Get Busier. We Got Better at Looking."), its aggregates, and
prediction P-2026-01 ([10.5281/zenodo.25577020](https://doi.org/10.5281/zenodo.25577020)).
