# Icebox

This document holds operator-requested notes and deferred ideas. Its entries do not establish requirements, authorize work, or guide current implementation decisions.

## Dossier Fact-Checking Pilot

DC Derm Docs was the test client. The pilot tested whether public research could answer explicit unknowns in a client dossier. On October 28, 2026, nine suggested answers and their linked source notes were posted and verified. Peter's review of the suggestions and feedback on the process were pending at that checkpoint. Comments on factual conflicts were deferred.

Retain the pushed `codex/dossier-pilot` branch at `92f4ce0` as the restart point. The branch holds the approved pilot requirements and delivery record. When Vikas resumes the pilot, check Peter's replies and the outcomes of the suggestions, then decide whether to proceed with factual-conflict comments and whether to integrate the branch into `main`. See the [pilot delivery record](https://github.com/vikaspromo/benchmark-spike-content/commit/92f4ce0cd9740f66f954044ea3cd34e4670112cd).

## Separate Article Overlap Checks

Make a within-batch overlap check routine for every provider with multiple articles in the same batch. Compare the questions the articles answer and adjust the emphasis of overlapping articles within their assigned topics.

Run a separate check for overlap between the batch articles and pages already published on that provider’s website. Identify the published page by title and link, and explain what the batch article adds. This would make the two comparisons explicit in the existing [article production flow](architecture.md#article-production-flow).
