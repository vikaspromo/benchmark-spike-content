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
| Alex and Peter | Review articles through comments and suggested edits. Route client-information questions and article acceptance under [User Design](userdesign.md#review-revision-and-writing-feedback). |

Review information returns to the revision work in [Deliver to Alex](#deliver-to-alex). The production sections below define the research order, evaluation and correction flow, and delivery checks.

## Article Production Flow

Use the same [agent version](data-model.md#assignments-and-article-status) and shared production instructions for all new articles in a batch. Read the governing files at that revision if the checkout differs.

Before individual research, the coordinating agent reviews the available assignments for the same client and the practice’s related published pages. For overlapping topics, give each affected article a distinct emphasis within its assignment. Include the overlap and planned emphasis in its working brief.

Assign one drafting agent to each new article. Give it a fresh context containing the shared production instructions, original assignment, applicable client instructions, relevant feedback and any overlap guidance. Keep earlier article packages, research and trial critiques outside that context. The drafting agent prepares the brief, researches, drafts and completes the initial evaluation and correction. A separate agent conducts the [final walkthrough](#evaluate-and-revise) before delivery under [User Design](userdesign.md#assignment-delivery-and-tracking). For revisions, use the existing article, its supporting evidence and relevant feedback under [Deliver to Alex](#deliver-to-alex).

### Understand the Assignment

Read the original assignment and applicable shared and client instructions. Apply [Writing Standards](writing-standards.md) where approved interpretations replace source instructions. In the working brief, distinguish supplied facts from interpretation. Retain the client, prompt number, exact title, reference URLs and special instructions. Reference the original assignment in the [support-and-check record](data-model.md#assignments-and-article-status).

Before individual topic research, identify the target reader and the main question or decision in the assignment. Record one working interpretation and the evidence for it. Refine it as topic and practice research develops.

Record one primary keyword and a short list of supporting keywords. Use Benchmark’s primary keyword when supplied. Otherwise, choose a natural phrase from the full title that captures the main search intent and relevant location. Use the title opening when it fits that intent. For each supporting keyword, record the specific question, comparison or concern it represents and the planned section that will answer it. Update the mapping as research and the outline develop.

Identify implied claims that need support, such as superiority, permanence, price, availability or clinician expertise. Record material mismatches between the assigned title and the evidence in the support-and-check record. Identify missing inputs that affect the answer or a requirement. Resolve a proposed change to the assigned topic with Alex.

### Research the Assigned Topic

Use the assignment brief to plan and carry out an article-specific investigation of the questions the article must answer and the claims it needs to support. The plan is working guidance and may change as research develops.

Choose research questions and sources that fit the assignment. Use practice sources during topic research when the question concerns the practice or a named clinician.

Use supplied reference URLs as starting points rather than material to rewrite or the only sources to consult. Consult authoritative third-party sources for general treatment facts and practice sources for the practice's own services and care under [Writing Standards' Medical Claims](writing-standards.md#medical-claims). Investigate the claims rather than assume that a reference or the assignment title establishes them.

Review leading organic Google results for the same topic, using queries drawn from the assignment and relevant geography. Look for reader questions, useful distinctions and gaps the article can address. If direct access fails, use an alternate web search and record the attempted query, the alternative used and what it contributed. Keep any unverified Google review explicit. Use independent evidence for [medical claims](writing-standards.md#medical-claims) and apply the [article link rules](writing-standards.md#links).

Develop supported answers, practical expectations, and relevant distinctions for the assigned reader. Identify the practice questions needed to develop those answers, and use them to guide [Understand the Practice](#understand-the-practice). Keep supporting evidence and material limits under [Data Model](data-model.md#article-research-material). Findings remain open to revision as practice research develops. Route questions that require customer input under [User Design](userdesign.md#review-revision-and-writing-feedback).

### Understand the Practice

Use the assignment brief and topic findings to establish the practice context that helps answer the reader's question. Focus the website review on relevant services, treatments, technology, clinicians, credentials, locations, practice approach, terminology, and differentiators under [Writing Standards](writing-standards.md#content-types). Develop useful practice context before outlining.

At the start of practice research for a new article, read the client's current [dossier](data-model.md#client-information) if Vikas supplied it or it is linked for that client in the Dossiers tab of the [review spreadsheet](userdesign.md#assignment-delivery-and-tracking). Use the assignment and topic findings to select relevant leads and turn them into practice questions. Use those questions to guide the website review and targeted searches. Continue with the usual practice research if no dossier is available or accessible. Keep nonpublic dossier details out of public search queries.

Use the site's navigation and sitemap, when available, to discover likely pages for each main treatment or service in the assignment. Read relevant pages and follow links to more specific or complementary information. Search the site for important practice questions that remain unanswered. Combine relevant facts across pages; a service page, product page, clinician biography, gallery, or policy page may each supply different parts of the answer. Build on practice evidence already found during topic research.

Record any material overlap that remains in the support-and-check record. Identify the related assignment by prompt number or the published page by title and link, and explain what the draft adds.

Stop expanding the website review when the needed practice questions have supported answers and additional relevant pages mostly repeat information, or when targeted searches yield no further usable evidence. Carry remaining gaps and conflicting facts into [Research and Resolve](#research-and-resolve) before relying on them in the article. Later research or drafting may identify a specific question that requires another website visit.

Keep source evidence and limits needed to use the findings accurately under [Data Model](data-model.md#article-research-material). Preserve correct clinician associations and distinguish physical locations from article target geography and treatments from bookable appointments under [Client Information](data-model.md#client-information). Product-brand evidence does not establish every formulation or model.

### Research and Resolve

Combine topic findings and practice context to establish a supported central answer. Confirm or revise the target reader and working interpretation using the combined evidence, and investigate conflicting information before outlining. Keep the evidence needed to support the article under [Data Model](data-model.md#article-research-material).

A missing fact is required when the article needs it to satisfy [Writing Standards](writing-standards.md), an applicable assignment requirement, or its central answer. Use supported wording or omit the detail when that satisfies the requirements without weakening the answer. Material that could improve an otherwise complete, compliant article is optional.

Handle the remaining gap according to its effect on this article:

- **Optional material:** Prepare the article without it and use [User Design's optional-material comments](userdesign.md#review-revision-and-writing-feedback).
- **A required answer that could change the direction:** Resolve it before drafting when it could change the premise, treatment focus, central answer, or recommendation. Investigate further or bring the specific question to the responsible contact under [User Design](userdesign.md#review-revision-and-writing-feedback). Keep the dependency explicit; a marker does not establish a supported direction.
- **A required fact that can be inserted later:** When the responsible contact can supply the fact without changing the supported direction, draft the supported content and use [User Design's Needs Information process](userdesign.md#review-revision-and-writing-feedback). Apply [Evaluate and Revise](#evaluate-and-revise) before delivery; missing information does not excuse other failures.

Check the dossier leads you pursue against relevant source passages. Investigate discrepancies and route unresolved client facts to Peter under [User Design](userdesign.md#review-revision-and-writing-feedback). Before relying on a nonpublic fact in the article, confirm it with Peter and confirm that it may be published. Apply the same gap rules above when support remains incomplete.

Base these decisions on the article's actual needs. Use the supported central answer, practice context, and explicit remaining dependencies to guide [Build the Outline](#build-the-outline).

### Build the Outline

Use the supported central answer and the working brief to order the reader questions and their planned sections. Give each section a substantive purpose under [Writing Standards](writing-standards.md#section-focus). Plan where clinician evidence, practice details, links and the call to action help the reader. Identify where any required information pending from the customer belongs.

When a section lacks a supported answer, return to the relevant research or adjust the outline. Resolve gaps that affect the central answer under [Research and Resolve](#research-and-resolve).

### Write the First Draft

Draft the complete article from the outline and supporting evidence under [Writing Standards](writing-standards.md). Append the FAQ after the call to action. Keep evidence for claims introduced during drafting and prepare any applicable markers and comments under [User Design](userdesign.md#review-revision-and-writing-feedback). Pass the complete draft and its supporting evidence to the initial evaluation.

### Evaluate and Revise

Check each new or revised article against [Writing Standards](writing-standards.md), the assignment and applicable [presentation requirements](userdesign.md#article-content-and-writing-standards). For a new article, use two passes before first delivery. The drafting agent completes the initial [assessment](engineering.md#article-verification) before repair. Record keyword use and the quality of the reader’s answer as separate results in the same assessment. Include unavailable evidence and unperformed checks.

Make one focused correction pass from the combined findings. Recheck affected passages and requirements, then verify the body word count and rendered presentation under [Engineering](engineering.md#word-count-and-presentation).

For the final walkthrough, give a different agent the exact revised draft, assignment and supporting sources in a fresh context. The agent fact-checks the article’s claims and verifies the supported answers to the assignment. One independent agent can check the articles in a batch.

- Follow each public booking route the article recommends. Verify the visit type, which clinician the reader can request, and whether the route books, sends a request or requires a call. Stop before entering personal information, submitting a request or selecting a time that may place a hold.
- Reopen the source of each published price. Check current availability, expiry, eligibility, what it covers and any separate fees. For medication prices, check the prescription, dose, supply and device when they affect the quote. Distinguish medication costs from clinic charges. Omit expiring offers and amounts whose current availability cannot be verified. Use verified standard rates, an itemized breakdown or a clearly labeled hypothetical as evidence permits. Verify any calculations. State which charges the reader should confirm with the practice or pharmacy. Flag an unanswered pricing question before delivery.

Give Vikas the evidenced findings and specific proposed corrections. Apply approved corrections, then have the independent agent recheck changed passages and affected requirements. Record the results and any remaining failures for the exact resulting article under [Data Model](data-model.md#assignments-and-article-status).

Proceed to delivery when the applicable checks pass. Required facts eligible for [Needs Information](userdesign.md#review-revision-and-writing-feedback) follow that process and remain distinct from other failures. [Deliver to Alex](#deliver-to-alex) covers verification of the actual customer Doc.

### Deliver to Alex

Deliver the evaluated article through the experience in [User Design’s Assignment Delivery and Tracking](userdesign.md#assignment-delivery-and-tracking).

Preserve the evaluated text, headings, links and markers in the assigned Google Doc. Add missing-information comments under [Review, Revision, and Writing Feedback](userdesign.md#review-revision-and-writing-feedback); plain-text notes do not replace Google Doc comments.

Verify that the actual customer Doc preserves the evaluated article and its required comments under [Engineering](engineering.md#customer-delivery-verification). A local export or successful upload alone does not establish delivery. Correct transfer or rendering failures. If delivery or correction changes the evaluated article’s content or presentation, use Evaluate and Revise to check the resulting version before claiming delivery complete.

Update the article’s entry in the review index under User Design and record its status in the support-and-check record under [Data Model](data-model.md#assignments-and-article-status). Use Needs Information for required facts awaiting customer input; otherwise use Ready for Review after the checks pass. Delivery is complete when the Doc, comments, entry in the review index and recorded status are correct.

When the responsible contact provides information or Alex provides writing feedback, revise the same Doc and use Evaluate and Revise before updating its status under User Design. Accepted requires Alex’s confirmation.
