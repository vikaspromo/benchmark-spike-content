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

## Check Whether Published Prices Are Temporary

Consider checking whether each patient-facing price is a standard rate, a time-limited promotion, a manufacturer offer, or an illustrative estimate. Record the source, date checked, eligibility, what the price covers, and any stated end date. For offers that could change before publication, compare the current offer page with the actual booking or request flow. If the source disappears or the booking route shows a different fee, consider removing the amount, using it as a dated example, or asking the reader to confirm the current fee. The choice depends on what the evidence still supports and whether the exact price is needed to answer the assignment.

**Lake Landing example, Batch 4.** The Specials page used during drafting listed two separate $225 offers for new patients at the Spring Branch office. Both covered a 30-minute in-person visit. The Hormone Special included a hormone panel and a B12 injection. The Metabolic Reset Special included a functional lab panel and an InBody scan. Neither listing gave a price for prescriptions or follow-up care. [Prompt 04, hormone therapy costs](../articles/batch-4-2026-11-30/lake-landing/04/v002/article.md) and [Prompt 08, GLP-1 clinic costs](../articles/batch-4-2026-11-30/lake-landing/08/v004/article.md) presented the offers as currently listed and reached the review Docs with those figures.

On December 1, 2026, the pricing check found that the live [Specials page](https://lakelandingondemand.health/specials/) displayed a [November aesthetics flyer](https://lakelandingondemand.health/wp-content/uploads/2026/11/Brown-Minimal-Hello-November-Instagram-Story.jpeg). It no longer displayed either $225 offer. The public [appointment request form](https://form.jotform.com/262306694853061) still let patients select Hormone Consultation or Metabolic Reset Consultation, but gave no prices or package details. The [Jane Medical Visit](https://botoxdealer.janeapp.com/#/discipline/5/treatment/5), a separate 20-minute appointment linked in [Prompt 07](../articles/batch-4-2026-11-30/lake-landing/07/v005/article.md), displayed $0.00 on its card while its description listed a $200 initial visit and a $100 follow-up. That listing could not verify either $225 offer.

The check caught the issue while the drafts were in review. The missing listings suggested that the promotions might have ended. Their expiration dates and availability by phone were unconfirmed. The drafts’ calls to confirm eligibility did not resolve the stronger impression elsewhere that the $225 prices were still publicly listed.
