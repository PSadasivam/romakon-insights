# Field Note 02: The Past Is Still Changing

*Field Notes from the ROMAKON Archive · Asteroids · Published December 23, 2026 · Data as of December 22, 2026*
*Illustrated version: [prabhusadasivam.com/field-notes/past-still-changing](https://prabhusadasivam.com/field-notes/past-still-changing)*

Around August 13, 1908, a rock perhaps 8 to 18 meters across slipped past Earth. NASA/JPL's best estimate
puts it at 1.3 times the Moon's distance. No one saw it. No one knew it had happened until August 2026, when
the asteroid, now called *2026 PS9*, was discovered and its orbit was run backward 118 years.

![Change in each decade's record of close approaches between the April 30 and December 22, 2026 snapshots, by cause](chart.png)

## The science: what changed

Close approaches before about 1990 were mostly not observed as they happened. JPL computes them backward from
the orbits of asteroids found since, and serves only its current catalog. Because ROMAKON kept a complete copy
of itself as of April 30, 2026, we can measure how much that history changed by December 22, 2026, approach
by approach.

| Approaches dated | April 30 | December 22 | Change |
|---|---:|---:|---:|
| 1900 to 1909 | 932 | 968 | +36 (+3.9%) |
| 1900 to 1989 | 10,820 | 11,339 | +519 (+4.8%) |
| 1900 to 2025 | 31,440 | 32,190 | +750 (+2.4%) |

Every decade changed. Each from the 1900s to the 1990s grew by 3.9% to 5.6%; the 2010s and 2020 to 2025 grew
by under 1%.

**Three ways the past changes.** Of the 40 approaches added to 1900 to 1909 (and 4 removed):

- **New discoveries: 15**, from asteroids first designated in 2026. Before 1990 overall: 406 of 553 additions (73%).
- **Better orbits for known asteroids: 16**, from 14 asteroids already listed in April. 40% of the 1900 to
  1909 additions, against 20% before 1990.
- **Other newcomers: 9**, from asteroids designated before 2026 with no approach listed in April.
- **Removals: 4.** Two of the asteroids behind them, *2021 CN9* and *2025 RV6*, now have no listed approach
  between 1900 and today; under their revised orbits, their only close approaches lie in 2042 and 2058.

**How sure is a century-old approach?** In JPL's data as of December 23, 2026, the 42 approaches dated 1900 to
1909 added since April have a median 3-sigma timing uncertainty of ±10.9 hours, against ±2.6 hours for the
928 listed before; 45% are uncertain by more than a day, against 33%. *2026 PS9*'s 1908 pass could have come
anywhere from 0.67 to 16.6 lunar distances, up to 4.8 days either side of August 13. On December 23, JPL listed
970 approaches for 1900 to 1909, two more than the day before.

## For decision-makers

- **History has versions.** Keep each version with the date it was produced, as economists do with data
  vintages ([ALFRED](https://alfred.stlouisfed.org/)).
- **Judge past decisions by what was knowable then.** Scoring decisions, forecasts or models against today's
  revised history rewards hindsight (look-ahead bias).
- **AI learns the past you give it.** A model trained on today's corrected records learns a history no one at
  the time could see.
- **Revisions are information.** Where history changes most shows where knowledge is thinnest.

> We often revisit our decisions when the future changes. How often do we revisit them when our understanding
> of the past changes?

## A commitment

On April 30, 2027, one year after the first snapshot, we will repeat this measurement and publish the result,
whatever it shows.

## For students and researchers: open questions

1. **When does a decade stop changing?** Model additions per decade from discovery rates and observation arcs.
2. **Which reconstructed approaches might not qualify?** How many have a 3-sigma distance range beyond 0.05 au?
3. **Why do objects leave the list?** Separate orbit revisions from identifications (two designations, one asteroid).
4. **Will Rubin rewrite the twentieth century?** How many Rubin discoveries will add past approaches, and where?

## Method and data

| File | Contents |
|---|---|
| [`data/snapshot_comparison.csv`](data/snapshot_comparison.csv) | Per decade (1900 to 2025) and for 1900 to 1989 and 1900 to 2025: approaches recorded in the April 30 and December 22, 2026 snapshots, net and percentage change, and additions by cause (first designated in 2026, other new objects, objects already listed) and removals |
| [`data/uncertainty_1900_1909.csv`](data/uncertainty_1900_1909.csv) | For approaches dated 1900 to 1909 in JPL's close-approach data as of December 23, 2026: count, median 3-sigma timing uncertainty (hours) and share uncertain by more than a day, for those added since April 30 and those listed before |

- **Snapshots.** ROMAKON as of 02:56 UTC on April 30, 2026 (kept unchanged as a permanent vintage) and as of
  December 22, 2026; both complete refreshes of JPL's close-approach data within 0.05 au of Earth, fetched with
  the same query.
- **Matching.** Approaches are matched on object and approach time; a numbered object keeps its provisional
  designation as identity (*2015 GY* became *892304*), so renaming is not counted as change.
- **Causes.** "First designated in 2026" uses the provisional designation, which the Minor Planet Center assigns
  by half-month of discovery. "Already listed" means the object had another approach on the April list.
- **Sizes** from absolute magnitude H with albedos 0.05 to 0.25.

## Sources

- NASA/JPL Solar System Dynamics. SBDB Close-Approach Data API. https://ssd-api.jpl.nasa.gov/doc/cad.html
- IAU Minor Planet Center. New- and Old-Style Minor Planet Designations. https://www.minorplanetcenter.net/iau/info/OldDesDoc.html
- Federal Reserve Bank of St. Louis. ALFRED. https://alfred.stlouisfed.org/
