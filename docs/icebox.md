# Icebox

This document holds operator-requested notes and deferred ideas. Its entries do not establish requirements, authorize work, or guide current implementation decisions.

## Batch 4 — December 2026 Assignments

[Marta's assignment email](https://mail.google.com/mail/u/?authuser=vikassood%40gmail.com#all/1a223f88df74ea65) lists 64 pieces due December 20, 2026. The counts below are based on the individual prompts.

| Client | SEO articles | AEO articles | Landing pages | Total |
|---|---:|---:|---:|---:|
| DC Derm Docs | 13 | 0 | 9 | 22 |
| Dontage | 8 | 8 | 0 | 16 |
| Dr. Narine / A New You Aesthetics | 18 | 0 | 0 | 18 |
| Lake Landing Aesthetics & Wellness | 8 | 0 | 0 | 8 |
| **Total** | **47** | **8** | **9** | **64** |

Marta lists nine DC Derm Docs landing pages at 600 words each. [Peter's reply](https://mail.google.com/mail/u/?authuser=vikassood%40gmail.com#all/1a2275625c04b34a) names six. Keep all nine in the batch inventory and confirm the scope of the three omitted from his reply: Dark Spots and Melasma Treatments, Ear Piercing Services, and Non-Surgical Skin Tightening.

Proposed work split: group the 55 articles by client and use the existing article workflow. First compare [Peter's landing-page instructions](https://mail.google.com/mail/u/?authuser=vikassood%40gmail.com#all/1a2275625c04b34a) and his [Botox service-page example](https://dc-dermdocs.com/botox-washington-dc/) with the current [Writing Standards](writing-standards.md). Use that comparison to propose a service-page output profile for review, then test it on the assigned Botox revamp and one other confirmed service page before applying it across the set.

## Dossier Fact-Checking Pilot

DC Derm Docs was the test client. The pilot tested whether public research could answer explicit unknowns in a client dossier. On October 28, 2026, nine suggested answers and their linked source notes were posted and verified. Peter's review of the suggestions and feedback on the process were pending at that checkpoint. Comments on factual conflicts were deferred.

Retain the pushed `codex/dossier-pilot` branch at `92f4ce0` as the restart point. The branch holds the approved pilot requirements and delivery record. When Vikas resumes the pilot, check Peter's replies and the outcomes of the suggestions, then decide whether to proceed with factual-conflict comments and whether to integrate the branch into `main`. See the [pilot delivery record](https://github.com/vikaspromo/benchmark-spike-content/commit/92f4ce0cd9740f66f954044ea3cd34e4670112cd).

## Separate Article Overlap Checks

Make a within-batch overlap check routine for every provider with multiple articles in the same batch. Compare the questions the articles answer and adjust the emphasis of overlapping articles within their assigned topics.

Run a separate check for overlap between the batch articles and pages already published on that provider’s website. Identify the published page by title and link, and explain what the batch article adds. This would make the two comparisons explicit in the existing [article production flow](architecture.md#article-production-flow).
