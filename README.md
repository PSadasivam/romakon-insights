# ROMAKON Insights

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25577019.svg)](https://doi.org/10.5281/zenodo.25577019)

Findings, published aggregates and dated predictions from **ROMAKON™**, the curated deep space archive of
[Prabhu's Deep Space Labs](https://prabhusadasivam.com/romakon).

ROMAKON holds a century of space records: Earth's geomagnetic activity every three hours since 1932, and
every close approach to Earth within 0.05 au listed in NASA/JPL's close-approach data since 1900 (near-Earth
objects: almost all asteroids, a few comets). The records come from GFZ Potsdam, NOAA and
NASA/JPL. We unify them, correct them and keep them current. This repository holds what the archive
*reveals*. The archive itself is proprietary and is not distributed. Every underlying observation remains
freely available from its source, linked in each note, so every finding here can be checked independently.

## Contents

| Path | What it holds |
|---|---|
| [`field-notes/`](field-notes/) | One folder per Field Note: the note, its chart and the aggregates behind it (`data/*.csv`) |
| [`predictions/`](predictions/README.md) | Every prediction we have registered, before the data existed, and how each was scored |
| [`CITATION.cff`](CITATION.cff) | How to cite this work |
| [`CHANGELOG.md`](CHANGELOG.md) | Every release, and every correction, explained |

## Field Notes

| No. | Date | Title |
|---|---|---|
| 01 | Dec 22, 2026 | [The Sky Didn't Get Busier. We Got Better at Looking.](field-notes/01-better-at-looking/README.md) |
| 02 | Dec 23, 2026 | [The Past Is Still Changing](field-notes/02-past-still-changing/README.md) |

Each note has three layers: the science, why it matters for decision-makers, and open questions for students
and researchers. The full illustrated versions are at
[prabhusadasivam.com/field-notes](https://prabhusadasivam.com/field-notes).

## What the data files are, and are not

The CSV files are presentation-scale aggregates: the yearly totals and summary statistics behind each
published chart or table. They are not records from the archive, and they are not a substitute for the
sources. To work with the underlying observations, use the sources directly:

- **Kp index:** GFZ German Research Centre for Geosciences, [doi:10.5880/Kp.0001](https://doi.org/10.5880/Kp.0001),
  CC BY 4.0. Cite Matzka, J., Stolle, C., Yamazaki, Y., Bronkalla, O. and Morschhauser, A. (2021),
  *Space Weather*, 19, e2020SW002641. Provisional recent values: NOAA Space Weather Prediction Center (public domain).
- **Asteroid close approaches:** NASA/JPL Solar System Dynamics, [SBDB close-approach data](https://ssd-api.jpl.nasa.gov/doc/cad.html) (public domain).
- **Near-Earth asteroid discoveries:** NASA Center for Near-Earth Object Studies, [discovery statistics](https://cneos.jpl.nasa.gov/stats/) (public domain).

## Why "ROMAKON"

In the sixth century, at Ujjain, the astronomer Varāhamihira summarized the five schools of astronomy then known
in India in the *Pañcasiddhāntikā*. One was the *Romaka Siddhānta*, "the doctrine of the Romans": Greek astronomy
(the epicycle theory, Hipparchus's tropical year and the Metonic cycle) that reached India from the Greco-Roman world
and was reworked into a tradition of its own. Its original text is lost; it survives because Varāhamihira collected
and kept it. ROMAKON (pronounced *ROH-mah-kon*) is a modern coinage in that tradition: draw on the work of many,
examine it from a new perspective, and keep what would otherwise be lost. The founder's story:
[prabhusadasivam.com/romakon/story](https://prabhusadasivam.com/romakon/story).

## How to cite

Sadasivam, P. (2026). *ROMAKON Insights: Field Notes, aggregates and predictions from the ROMAKON deep space
archive*. Zenodo. https://doi.org/10.5281/zenodo.25577019

This DOI always resolves to the latest release; each release also has its own DOI (v1.0.0:
[10.5281/zenodo.25577020](https://doi.org/10.5281/zenodo.25577020)), which fixes the exact content, including
the wording and date of each registered prediction. Please also cite the upstream data sources named in each note.

Releases are deliberate research milestones (a new note, a registered or scored prediction, a correction) and
are archived permanently at Zenodo; see
[ADR-010](https://github.com/PSadasivam/deep-space-portal/blob/main/docs/zenodo-adr.md).

## License

Text, charts and data files in this repository are licensed under
[Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). Upstream data remains under its own
terms, listed above. ROMAKON is a trademark of Prabhu Sadasivam; the license does not grant rights to the name.

## Contact

Researchers and students who want to pursue a question raised here are welcome to reach out on
[LinkedIn](https://www.linkedin.com/in/prabhusadasivam/).

Not affiliated with or endorsed by NASA, NOAA or GFZ.
