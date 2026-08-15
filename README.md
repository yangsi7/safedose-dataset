# SafeDose dataset

The dose-tier and pharmacokinetic-parameter dataset used by SafeDose, published here separately from
the application, DRM-free, under **CC BY 4.0**.

SafeDose itself — the app, its binary and its Swift source — is proprietary and is **not** in this
repository. This repository is data only.

## Why this repository exists

The dose tiers are used under CC BY 4.0. That licence, at **§2(a)(5)(B)**, forbids applying effective
technological measures to the licensed material where doing so restricts a recipient's exercise of
the licensed rights. Apple applies FairPlay DRM to every binary shipped through the App Store. This
DRM-free copy is what lets any recipient exercise the licensed rights over the data without going
near the App Store copy.

## Files

| File | Contents |
|---|---|
| `dose-tiers.json` | The published dose tiers for every substance/route row SafeDose ships — 17 rows. Source: PsychonautWiki semantic data. |
| `pk-parameters.json` | The pharmacokinetic parameter set — 14 authored parameter blocks. Sources: FDA prescribing information via DailyMed, EMA summaries of product characteristics, and peer-reviewed pharmacokinetic literature, cited per value. |
| `SOURCES.md` | The attribution notice, reproduced verbatim. It travels with this copy of the data. |
| `LICENSE` | The CC BY 4.0 legal code, in full. |

## Provenance

**Dose tiers — PsychonautWiki, CC BY 4.0 semantic layer.** PsychonautWiki licenses its *semantic
data* under CC BY 4.0 and its *article body text* under a different, share-alike licence. The dose
tiers here come from the semantic layer only, so the licence that applies to them is **CC BY 4.0**
and no share-alike obligation reaches this dataset. No PsychonautWiki article prose is reproduced in
this repository or in SafeDose.

PsychonautWiki serves the same substance box through three faces — the template wikitext, the
rendered article, and the GraphQL API — and they can disagree. Every row records which faces were
read, whether they agreed, and the fetch date. Where two faces publish different numbers, **both are
recorded and neither is reconciled** (see lorazepam's `contested` block).

**Pharmacokinetic parameters — FDA/DailyMed, EMA and the literature.** These are not PsychonautWiki's
and carry no inbound Creative Commons obligation. DailyMed content is a work of the United States
government in the public domain; EMA material is reproduced with the acknowledgement *source:
European Medicines Agency*; literature-derived values carry their own citation on the value. They are
published here under CC BY 4.0 alongside the tiers so the whole dataset travels under one licence.

**Not used.** This dataset contains no data from DrugBank, Erowid or TripSit.

## What was modified

Required by CC BY 4.0 §3(a)(1)(B), and stated in `SOURCES.md` as well:

> Modified: published dose bands are reduced to a single value, rows are selected, and substance and
> route names are normalised.

Concretely:

- **Rows are selected.** Only the substance/route rows SafeDose ships appear here. PsychonautWiki
  publishes bands for substances and routes that are not in this file.
- **Bands are reduced to a single value.** Each published band carries an `anchor`, under the rule
  `anchor := band minimum`. The published `band_min` and `band_max` are recorded alongside it, so the
  reduction is visible rather than baked in. `band_max: null` means the published band is open-topped
  (*"150 mg +"*). `anchor: null` means no band minimum is published — the value is an upper bound
  (*"< 5 mg"*) — and the tier then carries an `anchor_note` saying so.
- **Names are normalised.** Substance and route names are rewritten to stable lowercase ASCII slugs.
- **Nothing is interpolated or substituted.** Where a shipping row has no published band, its `tiers`
  are `null` with a `tiers_absent_reason`, rather than borrowed from another route or another
  substance. Two rows are in that state.

No published number in this dataset was re-derived or corrected. Values are transcribed.

## Attribution — what you must do if you reuse this

You are free to share and adapt this dataset, including commercially, under CC BY 4.0. In return the
licence requires that you:

1. **Credit PsychonautWiki for the dose tiers**, name the licence, and link to it:
   > Dose tiers are taken from PsychonautWiki semantic data (https://psychonautwiki.org) and used
   > under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
   A bare "source: PsychonautWiki" does **not** satisfy CC BY 4.0 — §3(a)(1)(A)(iii) and §3(a)(1)(C)
   require the licence URI.
2. **Indicate that you modified the material, and retain the indication of previous modifications** —
   §3(a)(1)(B). The *"Modified:"* sentence above is that indication for this copy; keep it, and add
   your own.
3. **Not imply endorsement** — §2(b)(6). PsychonautWiki does not endorse SafeDose, and neither the
   FDA nor the European Medicines Agency does.
4. **Not apply DRM or additional restrictions** that would stop a recipient exercising the licensed
   rights — §2(a)(5)(B).
5. **Acknowledge the European Medicines Agency as the source** of any EMA-derived value you carry
   forward, per the EMA legal notice.

The full text of the licence is in `LICENSE`.

## Reading notes

- **`pk-parameters.json` value notes are reproduced unedited.** They cite SafeDose's own internal
  decision records by identifier (`ADR-nnnn`, `D-nn`, `RES-nnn`) and issue number. Those records are
  not public and the identifiers will not resolve for you. They are kept anyway: the notes carry
  caveats, contested readings and explicit *do-not-use* flags on individual values, and stripping the
  references would have meant editing the caveats.
- **Provenance marks** on a value: `F` = read in the source's own table or text after fetching it;
  `S` = abstract or secondary citation; `D` = derived, with the equation and inputs shown in the
  note; `-` = not applicable. A `D` is never silently promoted to an `F`.
- **`parameter_set_version`** in `pk-parameters.json` is monotonic and identifies which parameter set
  a given SafeDose build holds.

## Scope

This is a reference dataset transcribed from published sources. It states no recommendation, and
SafeDose makes none.

---

SafeDose © 2026 Simon Yang. All rights reserved. This dataset is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
