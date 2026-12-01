# Icebox

This document holds operator-requested notes and deferred ideas. Its entries do not establish requirements, authorize work, or guide current implementation decisions.

## Batch 4 — Remaining December 2026 Assignments

The following 43 pieces remain from [Marta's December 20, 2026 assignment](https://mail.google.com/mail/u/?authuser=vikassood%40gmail.com#all/1a223f88df74ea65). The [DC Derm Docs articles](../articles/batch-4-2026-11-30/README.md) and [Lake Landing articles](../articles/batch-4-2026-11-30/lake-landing/README.md) have been delivered for review.

| Client | SEO articles | AEO articles | Landing pages | Total |
|---|---:|---:|---:|---:|
| DC Derm Docs | 0 | 0 | 9 | 9 |
| Dontage | 8 | 8 | 0 | 16 |
| Dr. Narine / A New You Aesthetics | 18 | 0 | 0 | 18 |
| **Total** | **26** | **8** | **9** | **43** |

Marta lists nine DC Derm Docs landing pages at 600 words each. [Peter's reply](https://mail.google.com/mail/u/?authuser=vikassood%40gmail.com#all/1a2275625c04b34a) names six. Keep all nine in the batch inventory and confirm the scope of the three omitted from his reply: Dark Spots and Melasma Treatments, Ear Piercing Services, and Non-Surgical Skin Tightening.

Use the existing article workflow for the 34 remaining articles, grouped by client. For the landing pages, compare [Peter's instructions](https://mail.google.com/mail/u/?authuser=vikassood%40gmail.com#all/1a2275625c04b34a) and his [Botox service-page example](https://dc-dermdocs.com/botox-washington-dc/) with the current [Writing Standards](writing-standards.md). Use that comparison to propose a service-page output profile for review, then test it on the assigned Botox revamp and one other confirmed service page before applying it across the set.

## Dossier Fact-Checking Pilot

DC Derm Docs was the test client. The pilot tested whether public research could answer explicit unknowns in a client dossier. On October 28, 2026, nine suggested answers and their linked source notes were posted and verified. Peter's review of the suggestions and feedback on the process were pending at that checkpoint. Comments on factual conflicts were deferred.

Retain the pushed `codex/dossier-pilot` branch at `92f4ce0` as the restart point. The branch holds the approved pilot requirements and delivery record. When Vikas resumes the pilot, check Peter's replies and the outcomes of the suggestions, then decide whether to proceed with factual-conflict comments and whether to integrate the branch into `main`. See the [pilot delivery record](https://github.com/vikaspromo/benchmark-spike-content/commit/92f4ce0cd9740f66f954044ea3cd34e4670112cd).

## Separate Article Overlap Checks

The [article production flow](architecture.md#article-production-flow) already calls for comparing assignments with one another and checking the practice’s published pages. The deferred idea is to run those comparisons as two distinct checks for every provider with multiple articles in a batch.
