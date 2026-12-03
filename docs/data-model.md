# Data Model

## Client Information

Client information can include multiple websites and physical locations. Keep each fact associated with the client, clinician, location or treatment it concerns. Distinguish physical locations from article target geography, and treatments from bookable appointments. Clinician roles, credentials and treatment associations must refer to the correct person.

A **dossier** is Benchmark's internal account-team summary of one client. It can contain public and nonpublic information. Distinguish dossier statements and open questions from confirmed facts.

## Article Research Material

Keep source links and the passages needed to verify the resulting article’s factual claims and practice associations in its support-and-check record under [Assignments and Article Status](#assignments-and-article-status). Retain material limits or conflicts when they affect those claims or unresolved issues. Sources can support several passages; do not repeat the same evidence for each occurrence. [Writing Standards](writing-standards.md#content-types) owns material eligibility.

Distinguish source statements from interpretation and unknown associations from confirmed ones. Evidence for one product does not establish another formulation or device model.

In the production inputs for each new article, record whether a [dossier](#client-information) was available and accessible. When consulted, identify the dossier by client and a restricted reference, with the date consulted and document revision if available. Record material leads and how they affected the research or article coverage, or record that they had no material effect. For a nonpublic fact used in the article, retain a restricted reference to Peter's confirmation and permission to publish. Keep nonpublic dossier passages and correspondence out of repository delivery.

## Assignments and Article Status

Identify an assignment by its original assignment reference, client and supplied prompt number. The prompt number remains fixed through revisions. [User Design](userdesign.md#assignment-delivery-and-tracking) defines how assignment identity appears in article filenames and the review index.

The **assignment type** is the resolved label that selects the applicable [Writing Standards](writing-standards.md). Record one of `SEO`, `AEO` or `Landing Page` for new assignments. [Architecture](architecture.md#understand-the-assignment) defines how to resolve the label and how to handle earlier assignments.

An **article version** identifies a retained draft or revision of one assignment. The **agent version** is the repository commit identifying the governing requirements actually used to produce that article version. The customer Doc URL identifies the shared review document, which can contain later article versions under [User Design’s revision experience](userdesign.md#review-revision-and-writing-feedback).

Retain the article and one compact support-and-check record for each drafted version. If a required fact prevents drafting, retain the record for the assignment. Keep posted customer comments in the linked Google Doc. The record contains:

- **Identity:** The original assignment reference, the exact article version checked when a draft exists and the customer Doc URL once the Doc exists.
- **Article status:** The current status under the meanings below.
- **Production inputs:** The assignment type, the agent version and exact references to any additional operator-approved production instructions used. If relevant production inputs were uncommitted, include their exact diff; the commit alone does not identify those inputs.
- **Claim support:** The source evidence required by [Article Research Material](#article-research-material).
- **Final checks:** The outcome and concise evidence for every applicable requirement, with the body-word count when a draft exists. For a failure, identify the affected requirement, the location when applicable and what would resolve it. Distinguish facts that prevent compliance from other failures, inapplicable requirements and checks that were unavailable or unverified.
- **Unresolved issues:** Issues that still affect verification, revision or delivery. For a missing fact that prevents a compliant article, record the decision and evidence under [Architecture](architecture.md#research-and-resolve).

The article assessment is the final-check portion of this record. [Engineering](engineering.md#checklist-and-evidence) owns how evidence establishes each result; [Architecture](architecture.md#evaluate-and-revise) owns checking and revision.

Preserve reviewed article versions with the evidence for their checks. Keep current status, customer Doc links and other delivery information up to date in the same record, replacing superseded delivery information.

Briefs, plans, outlines, research for assignments not yet drafted, investigation notes, intermediate checks and transfer files are working material. Keep that material while it is needed for authorized work under [AGENTS](../AGENTS.md#identify-the-required-changes). Once the article and support-and-check record contain the needed evidence and unresolved issues, separate working material is no longer required. Do not retain production histories or duplicate research, assessment and provenance records.

Article status has the following meanings, using the labels defined in [User Design](userdesign.md#assignment-delivery-and-tracking):

- Drafting: The article is being prepared for Alex's review; this includes unresolved checklist failures before delivery.
- Missing Information: Available evidence cannot support a fact essential to meeting the assignment or Writing Standards. Retain any supported draft and record the gap. When Vikas asks to put the articles on the sheet, include an available draft under [User Design’s review index rules](userdesign.md#assignment-delivery-and-tracking). Resume production when new evidence can resolve the gap.
- Ready for Review: The resulting article meets the assignment and has passed the applicable checks for Alex’s editorial review. This is the final production status for that version.

[User Design](userdesign.md#review-revision-and-writing-feedback) defines the customer review and revision process.
