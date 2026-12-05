# Dra Thal Gyur

> [!IMPORTANT]
> **This work now lives in Kanava.** Active English editing and review happen only in the [Kanava project “Dra Thal Gyur”](https://translate.padma.io/?project=project_fbbf6bb4a5464d57b7a1da4a537ea0c9&edition=edition_3fbb3b9ec666422e8d342a44cfa157ec&view=editor) (project `project_fbbf6bb4a5464d57b7a1da4a537ea0c9`, edition `edition_3fbb3b9ec666422e8d342a44cfa157ec`). It was imported on 5 October 2026 from commit [`5479e972`](https://github.com/Lotus-King-Translation/Dra-Thal-Gyur/tree/5479e9727f16d4bd0c2a593e29ce4373f0a6494a) of this repository (import receipt `completed_dd4f8ea45eee3266ee59e9143ea16ee1a9921787842f42843af03cfbdee673c9`). This repository stays as the research archive and pre-migration history; please don't edit the English here.

Working repository for a Tibetan–English translation of the **Dra Thal Gyur root tantra**, supported by Vimalamitra's commentary in [The-Great-Commentary](https://github.com/Lotus-King-Translation/The-Great-Commentary).

**Active source: Adzom, BDRC W1KG11703, volume 1.** The scan governs readings; the cleaned Adzom e-text is an aid awaiting project proofreading. The working translation and its current coverage are recorded in [translations/](translations/README.md).

## Paired reading edition

[Read Tibetan](paired/source.md) · [Read English](paired/translation.md) ·
[Format and validation](paired/README.md) · [Continuation](paired/HANDOFF.md)

The paired-text/2 edition preserves the fixed `root-tantra-v1.0.0` Tibetan and
`translation-golden-aligned-v1.0.0` English. Its 2,667 shared pairs declare source
presentation explicitly: 48 prose, 2,448 verse, 2 h1 and 169 h3; no paired h2 is
invented. Six chapter wrappers and the distinct closing material are preserved.
Five v1 pair memberships changed with [complete lineage](paired/v2/PAIR-AUDIT.json).
The exact two-file corpus, notes and source coverage are checked mechanically;
this is not a new semantic review of inherited English.

## Layout

| Location | Contents |
| --- | --- |
| [diplomatic/](diplomatic/README.md) | Released six-chapter golden edition: corrected Adzom reading, restorations, apparatus and explicit coverage limits |
| [source/](source/README.md) | Only the selected Adzom root-tantra facsimile and its e-text |
| [editions/](editions/README.md) | Acquired reference editions, image archives, e-texts, metadata, and unresolved acquisition leads |
| [AGENTS.md](AGENTS.md) | Shared Phase D contract plus retained project-specific preservation and paired-edition instructions |
| [guidelines/](guidelines/tibetan_translation_standard_v2.md) | Active combined standard 2.1.0; separate earlier component copies preserved |
| [glossary/](glossary/expanded_tibetan_english_glossary.csv) | Active shared P2 glossary: 283 rows, eight columns |
| [GUIDANCE-PROVENANCE.json](GUIDANCE-PROVENANCE.json) | Historical acquisition commit/checksums; current policy adoption is recorded in DECISIONS.md |

**The whole root tantra bounded v1 is released.** Read [the fixed edition](diplomatic/root-tantra-v1/release/README.md), tagged `root-tantra-v1.0.0`. Exhaustive witness collation remains unfinished. Preservation and later work begin at [diplomatic/HANDOFF.md](diplomatic/HANDOFF.md) on `main`. It provides restart checks, an exact work queue and remote checkpoint instructions. The edition and all preserved recovery archives are together on this branch.

## Reading the source

Open [source/Dra-Thal-Gyur-Adzom-2000.pdf](source/Dra-Thal-Gyur-Adzom-2000.pdf). It contains 205 full-resolution scan pages (BDRC images 3–207), including the title and closing material. The same PDF is archived in the Adzom edition folder; Git LFS stores the identical bytes as one content object.

PDFs and ZIPs are stored through Git LFS. After cloning, run `git lfs pull`. From the repository root, verify the acquisition inventory with `shasum -a 256 -c editions/SHA256SUMS`; verify the active files with `cd source && shasum -a 256 -c SHA256SUMS`.

The [edition catalogue](editions/CATALOGUE.md) distinguishes actual files from catalogue-only records, partial scan sets, and unverified leads. Multiple manifestations or e-texts do not automatically constitute independent witnesses. Preserve each source's attribution and restrictions; this repository grants no additional redistribution rights.

Full asset verification after materializing all required Git LFS files: `python3 diplomatic/tools/verify_recovered_assets.py` (requires pikepdf). It checks documented local guidance revisions and writes the current `diplomatic/ASSET-VALIDATION.json`; it does not overwrite historical reports. The original acquisition validator and asset bytes remain preserved.

## Shared policy and review continuation

[Current project status](PROJECT-STATUS.md) · [Translation/review handoff](translations/HANDOFF.md) · [P1/P2/P3 adoption and retained decisions](DECISIONS.md#policy-adoption-2026-10-05). The common policy is adopted for an assigned post-translation review; no English review or correction is performed by this update.
