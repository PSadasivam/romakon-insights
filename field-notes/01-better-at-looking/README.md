# Field Note 01: The Sky Didn't Get Busier. We Got Better at Looking.

*Field Notes from the ROMAKON Archive · Asteroids · Published December 22, 2026 · Data as of December 22, 2026*
*Illustrated version: [prabhusadasivam.com/field-notes/better-at-looking](https://prabhusadasivam.com/field-notes/better-at-looking)*

In the whole of the 1990s, astronomers recorded 13 asteroids passing closer to Earth than the Moon. In 2025
alone they recorded 189. The asteroids almost certainly didn't change. Our telescopes did.

![Recorded passes closer than the Moon per year, 1995 to 2026, with near-Earth asteroid discoveries per year](chart.png)

## The science: what the record shows

ROMAKON holds every close approach to Earth within 0.05 au (about 19.5 lunar distances) listed in NASA/JPL's
close-approach data from 1900
to today, as computed by NASA's Jet Propulsion Laboratory: 34,009 recorded passes before December 22,
2026, plus 25 predicted for the following four weeks.

- **The count closely tracks discovery activity.** From 2000 to 2025, the yearly number of passes inside one lunar distance
  and the yearly number of near-Earth asteroid discoveries (NASA CNEOS, all surveys) have a Pearson
  correlation of **0.96**. Jumps line up with surveys reaching scale: LINEAR (1998), Catalina (2004),
  Pan-STARRS (2011), ATLAS (2017).
- **The closest passes are the smallest rocks.** Of the 1,682 recorded passes inside one lunar distance,
  **93.5%** are objects with absolute magnitude H above 26, smaller than about 30 meters.

  | Closest distance | Passes | Median H | Typical size |
  |---|---:|---:|---:|
  | Inside 1 lunar distance | 1,682 | 28.6 | 5 to 11 m |
  | 1 to 5 lunar distances | 6,749 | 26.9 | 11 to 25 m |
  | 10 to 19.5 lunar distances | 16,939 | 25.2 | 24 to 54 m |

  This is a selection effect: a five-meter rock is too faint to see unless it comes very close.
- **The past keeps changing.** Approaches before about 1990 were not observed at the time; JPL computes them
  backward from orbits of asteroids discovered since. Between our archive snapshots of April 30 and
  December 22, 2026, recorded approaches dated 1900 to 1909 grew from 932 to 968 (+3.9%), those before 1990
  from 10,820 to 11,339 (+4.8%), and all those before 2026 from 31,440 to 32,190 (+2.4%). Every decade grew.
  See [`data/retroactive_growth.csv`](data/retroactive_growth.csv).

## For decision-makers

- **A rising count is first a statement about your sensors.** Before a trend in what you measure becomes a
  decision, rule out a trend in how well you measure it.
- **History is not fixed when your instruments improve.** Keep the date a number was produced, not just the
  date it describes.
- **Time-stamped archives compound.** Anyone can download today's catalog. Only someone who kept April's copy
  can show how much December changed it.

## Prediction (registered December 22, 2026)

The Vera C. Rubin Observatory goes deep but revisits each field only every few nights. The tiny, fast objects
that make up nearly all passes inside one lunar distance are found by fast-cadence surveys such as ATLAS and
Catalina. So Rubin should lift discoveries without lifting the closest passes, breaking the 0.96 relationship.

- NASA CNEOS reports **more than 4,000** near-Earth asteroid discoveries for calendar 2027.
- Recorded passes inside one lunar distance during 2027 number **between 140 and 260**.
- Scored against JPL and CNEOS data as of **March 31, 2028**. If passes exceed 260, this reading is wrong.
  The result will be published either way. See [the predictions record](../../predictions/README.md).

## For students and researchers: open questions

1. **What is the true rate?** Correct yearly counts for each survey's detection efficiency.
2. **Does the sky agree?** Does the CNEOS fireball rate imply the same population of 5 to 10 m objects?
3. **Where are the blind spots?** Gaps by month, lunar phase or approach direction.
4. **How much will the past still grow?** Model the remaining fill-in of twentieth-century approaches.

## Method and data

| File | Contents |
|---|---|
| [`data/yearly_counts.csv`](data/yearly_counts.csv) | 1990 to 2026: passes inside one lunar distance (JPL, via ROMAKON, approach dates through Dec 22, 2026) and near-Earth asteroid discoveries, all surveys (CNEOS, data as of Dec 19, 2026). 2026 is partial |
| [`data/size_by_distance.csv`](data/size_by_distance.csv) | Passes, median H and share with H above 26 for three distance bands |
| [`data/retroactive_growth.csv`](data/retroactive_growth.csv) | Recorded close approaches per decade (1900 to 2025) in two ROMAKON snapshots, April 30 and December 22, 2026, with the number and percentage added. The April snapshot is an archive vintage kept by ROMAKON; JPL serves only its current catalog |

- Correlation: Pearson, complete years 2000 to 2025.
- Sizes: diameter from H with albedos 0.05 to 0.25.
- Close-approach counts are computed from JPL's current orbit catalog and grow as asteroids are discovered;
  numbers here are as of the date above. Every figure counts recorded approaches dated before 00:00 UTC on
  December 22, 2026; predicted approaches after that are excluded.

**Correction, December 23, 2026 (v1.0.1).** Version 1.0.0 gave the archive's size as "34,034 passes in all".
That total included 25 approaches predicted for the following four weeks; 34,009 were recorded before the
cutoff. No finding, chart, data file or prediction depended on it: the 1,682 passes inside one lunar distance
include no predicted ones. See [CHANGELOG.md](../../CHANGELOG.md).

## Sources

- NASA/JPL Solar System Dynamics. SBDB Close-Approach Data API. https://ssd-api.jpl.nasa.gov/doc/cad.html
- NASA CNEOS. Discovery Statistics. https://cneos.jpl.nasa.gov/stats/
- NASA CNEOS. Fireball and Bolide Data. https://cneos.jpl.nasa.gov/fireballs/
- NSF–DOE Vera C. Rubin Observatory. https://rubinobservatory.org/
