# Architecture

## System

Codex is the runtime for the current article production method. The diagram shows the people, inputs, retained records and review surfaces involved in an authorized production or revision task.

```mermaid
flowchart TB
    Vikas["Vikas"] <-->|"Assignments, direction and progress"| Codex["Codex article production"]
    Sources["Web research sources<br/>Topic and practice information"] -->|"Evidence and discovery context"| Codex
    Repository["Repository<br/>Requirements and assignments<br/>Article versions and<br/>support-and-check records"] <-->|"Production inputs and retained results"| Codex
    Codex <-->|"Template, articles and review updates"| Drive["Google Drive<br/>Template, article Docs<br/>and review index"]
    Drive <-->|"Articles, comments and suggestions"| Reviewers["Alex and Peter"]
```

| Part | Responsibility |
|---|---|
| Codex article production | Carry out the research, drafting, evaluation, revision and delivery in [Article Production Flow](#article-production-flow), using the governing documents and available tools. |
| Repository | Supply governing requirements and original assignments; retain article versions and support-and-check records under [Data Model](data-model.md#assignments-and-article-status). |
| Web research sources | Supply evidence and discovery context for topic research and relevant practice context under [Research the Assigned Topic](#research-the-assigned-topic) and [Understand the Practice](#understand-the-practice). |
| Google Drive | Hold the reusable article Doc template, article Docs and ongoing review index under [User Design’s presentation](userdesign.md#article-content-and-writing-standards) and [delivery requirements](userdesign.md#assignment-delivery-and-tracking). |
| Vikas | Supply assignments and operator direction; receive progress and unresolved issues. |
| Alex and Peter | Review articles through comments and suggested edits under [User Design](userdesign.md#review-revision-and-writing-feedback). |

Review information returns to the revision work in [Deliver to Alex](#deliver-to-alex). The production sections below define the research order, evaluation and correction flow, and delivery checks.

## Article Production Flow

Use the same [agent version](data-model.md#assignments-and-article-status) and shared production instructions for all new articles in a batch. Read the governing files at that revision if the checkout differs.

Before individual research, the coordinating agent resolves and records each assignment type under [Understand the Assignment](#understand-the-assignment), then reviews the available assignments for the same client and the practice’s related published pages. For overlapping topics, give each affected article a distinct emphasis within its assignment. Include the overlap and planned emphasis in its working brief.

Assign one drafting agent to each new article. Give it a fresh context containing the shared production instructions, original assignment, resolved assignment type, direct links to both required Writing Standards sections, applicable client instructions, relevant feedback and any overlap guidance. Keep earlier article packages, research and trial critiques outside that context. The drafting agent prepares the brief, researches, drafts and completes the initial evaluation and correction. A separate agent conducts the [final walkthrough](#evaluate-and-revise) before delivery under [User Design](userdesign.md#assignment-delivery-and-tracking). For revisions, give the revising agent the verified assignment type and direct links to both required Writing Standards sections. Use the existing article, its supporting evidence and relevant feedback under [Deliver to Alex](#deliver-to-alex).

### Understand the Assignment

Resolve the assignment type from the label in the original assignment or an explicit operator decision. Use the label to select the required sections listed at the top of [Writing Standards](writing-standards.md). For a revision, compare the recorded type with the original assignment or operator decision. If an earlier SEO/AEO assignment has no recorded type, recover it from the original assignment. If the type is missing, unknown or conflicts with the source, resolve it with Vikas before individual research, drafting or revision.

Read both required sections and the applicable client instructions. Apply [Writing Standards](writing-standards.md) where approved interpretations replace source instructions. In the working brief, distinguish supplied facts from interpretation. Retain the assignment type, client, prompt number, exact title, reference URLs and special instructions. Reference the original assignment in the [support-and-check record](data-model.md#assignments-and-article-status).

Before individual topic research, identify the target reader and the main question or decision in the assignment. Record one working interpretation and the evidence for it. Refine it as topic and practice research develops.

Record one primary keyword and a short list of supporting keywords. Use Benchmark’s primary keyword when supplied. Otherwise, choose a natural phrase from the full title that captures the main search intent and relevant location. Use the title opening when it fits that intent. Choose the supporting keywords from the title and assignment. For each, record the question, comparison or concern it represents. Use those questions to guide research and the outline.

Identify implied claims that need support, such as superiority, permanence, price, availability or clinician expertise. Record material mismatches between the assigned title and the evidence in the support-and-check record. Identify missing inputs that affect the answer or a requirement. Keep the assigned topic and handle evidence gaps under [Research and Resolve](#research-and-resolve).

### Research the Assigned Topic

Use the assignment brief to plan and carry out an article-specific investigation of the questions the article must answer and the claims it needs to support. The plan is working guidance and may change as research develops.

Choose research questions and sources that fit the assignment. Use practice sources during topic research when the question concerns the practice or a named clinician.

Use supplied reference URLs as starting points rather than material to rewrite or the only sources to consult. Consult authoritative third-party sources for general treatment facts and practice sources for the practice's own services and care under [Writing Standards' Medical Claims](writing-standards.md#medical-claims). Investigate the claims rather than assume that a reference or the assignment title establishes them.

Review leading organic Google results for the same topic, using queries drawn from the assignment and relevant geography. Look for reader questions, useful distinctions and gaps the article can address. If direct access fails, use an alternate web search and record the attempted query, the alternative used and what it contributed. Keep any unverified Google review explicit. Use independent evidence for [medical claims](writing-standards.md#medical-claims) and apply the [shared link rules](writing-standards.md#internal-links).

Develop supported answers, practical expectations, and relevant distinctions for the assigned reader. Identify the practice questions needed to develop those answers, and use them to guide [Understand the Practice](#understand-the-practice). Keep supporting evidence and material limits under [Data Model](data-model.md#article-research-material). Findings remain open to revision as practice research develops.

### Understand the Practice

Use the assignment brief and topic findings to establish the practice context that helps answer the reader's question. Focus the website review on relevant services, treatments, technology, clinicians, credentials, locations, practice approach, terminology, and differentiators under [Writing Standards](writing-standards.md#content-types). Develop useful practice context before outlining.

At the start of practice research for a new article, read the client's current [dossier](data-model.md#client-information) if Vikas supplied it or it is linked for that client in the Dossiers tab of the [review spreadsheet](userdesign.md#assignment-delivery-and-tracking). Use the assignment and topic findings to select relevant leads and turn them into practice questions. Use those questions to guide the website review and targeted searches. Continue with the usual practice research if no dossier is available or accessible. Keep nonpublic dossier details out of public search queries.

Use the site's navigation and sitemap, when available, to discover likely pages for each main treatment or service in the assignment. Read relevant pages and follow links to more specific or complementary information. Search the site for important practice questions that remain unanswered. Combine relevant facts across pages; a service page, product page, clinician biography, gallery, or policy page may each supply different parts of the answer. Build on practice evidence already found during topic research.

Record any material overlap that remains in the support-and-check record. Identify the related assignment by prompt number or the published page by title and link, and explain what the draft adds.

Stop expanding the website review when the needed practice questions have supported answers and additional relevant pages mostly repeat information, or when targeted searches yield no further usable evidence. Carry remaining gaps and conflicting facts into [Research and Resolve](#research-and-resolve) before relying on them in the article. Later research or drafting may identify a specific question that requires another website visit.

Keep source evidence and limits needed to use the findings accurately under [Data Model](data-model.md#article-research-material). Preserve correct clinician associations and distinguish physical locations from article target geography and treatments from bookable appointments under [Client Information](data-model.md#client-information). Product-brand evidence does not establish every formulation or model.

### Research and Resolve

Combine topic findings and practice context. Use the selected Writing Standards section to determine what the evidence must establish before outlining. Confirm or revise the target reader and working interpretation using the combined evidence, and investigate conflicting information before outlining. Keep the evidence needed to support the article under [Data Model](data-model.md#article-research-material).

Check dossier leads against relevant evidence. Use nonpublic dossier facts only when Peter’s confirmation and permission to publish are documented under [Data Model](data-model.md#article-research-material).

If a fact remains missing or conflicting, determine whether the available evidence supports the coverage required by the assignment and its selected [Writing Standards](writing-standards.md) section. Use the strongest supported explanation within the assignment. Omit optional details and qualify claims where the evidence supports a narrower answer.

If the gap prevents a compliant article, mark the assignment [Missing Information](data-model.md#assignments-and-article-status). Record the missing fact, the checks already made and which requirement or part of the answer it prevents. Retain the supported draft when available and report the decision and evidence to Vikas in the support-and-check record. When Vikas asks to put the articles on the review index, include available Missing Information drafts under [User Design’s index rules](userdesign.md#assignment-delivery-and-tracking).

Use the supported findings and practice context to guide [Build the Outline](#build-the-outline).

### Build the Outline

Use the working brief and the findings from [Research and Resolve](#research-and-resolve) to order the reader questions and their planned sections. Give each section a substantive purpose under [the selected Writing Standards section](writing-standards.md). Plan where clinician evidence, practice details, links and the call to action help the reader.

When a section lacks a supported answer, return to the relevant research or adjust the outline. Resolve gaps that affect required coverage under [Research and Resolve](#research-and-resolve).

### Write the First Draft

Draft the complete article from the outline and supporting evidence. Apply the shared rules and the selected assignment section in [Writing Standards](writing-standards.md). Keep evidence for claims introduced during drafting. Pass the complete draft and its supporting evidence to the initial evaluation.

### Evaluate and Revise

Check each new or revised article against [Writing Standards](writing-standards.md), the assignment and applicable [presentation requirements](userdesign.md#article-content-and-writing-standards). For a new article, use two passes before first delivery. The drafting agent completes the initial [assessment](engineering.md#article-verification) before repair. Record keyword use and the quality of the reader’s answer as separate results in the same assessment. Include unavailable evidence and unperformed checks.

Make one focused correction pass from the combined findings. After the full article is drafted, review it against the supporting keywords in the brief. Where a passage already expresses the same concept, revise its wording if a supporting keyword or natural variation fits. Preserve the passage’s meaning, specificity, factual qualifications and voice. Keep the existing wording when it already provides a natural match or a revision would make the passage less clear or add repetition. Recheck affected passages and requirements, then verify the body word count and rendered presentation under [Engineering](engineering.md#word-count-and-presentation).

For the final walkthrough, give a different agent the exact revised draft, original assignment, recorded assignment type, links to the required Writing Standards sections and supporting sources in a fresh context. The agent fact-checks the article’s claims and verifies the supported answers to the assignment. One independent agent can check the articles in a batch.

- Follow each public booking route the article recommends. Verify the visit type, which clinician the reader can request, and whether the route books, sends a request or requires a call. Stop before entering personal information, submitting a request or selecting a time that may place a hold.
- Reopen the source of each published price. Check current availability, expiry, eligibility, what it covers and any separate fees. For medication prices, check the prescription, dose, supply and device when they affect the quote. Distinguish medication costs from clinic charges. Omit expiring offers and amounts whose current availability cannot be verified. Use verified standard rates, an itemized breakdown or a clearly labeled hypothetical as evidence permits. Verify any calculations. State which charges the reader should confirm with the practice or pharmacy. Apply [Research and Resolve](#research-and-resolve) if the evidence cannot support the assigned pricing answer.

The coordinating agent applies evidence-backed corrections from the final walkthrough without waiting for Vikas’s approval when the corrections satisfy the assignment and current requirements. If a correction requires a change to the assignment or governing requirements, follow [AGENTS](../AGENTS.md#apply-requirements-and-resolve-conflicts) before applying it. Have the independent agent recheck changed passages and affected requirements before delivery. Record the findings, corrections, recheck results and any remaining failures for the exact resulting article under [Data Model](data-model.md#assignments-and-article-status).

Proceed to [delivery](#deliver-to-alex) when the article is Ready for Review. When Vikas asks to put the articles on the review index, include each available Missing Information draft that passes the applicable checks apart from its documented missing facts.

### Deliver to Alex

Deliver the evaluated article through the experience in [User Design’s Assignment Delivery and Tracking](userdesign.md#assignment-delivery-and-tracking).

Verify customer delivery under [Engineering](engineering.md#customer-delivery-verification). Correct transfer or rendering failures. If delivery or correction changes the evaluated article’s content or presentation, use Evaluate and Revise to check the resulting version before claiming delivery complete.

Update the article’s entry in the review index under User Design and record its status in the support-and-check record under [Data Model](data-model.md#assignments-and-article-status). Delivery is complete when the Doc, index entry and recorded production status agree.

When Alex provides feedback on a delivered article, use [Evaluate and Revise](#evaluate-and-revise) to check the revised version. Apply it in the same Doc and verify delivery.
