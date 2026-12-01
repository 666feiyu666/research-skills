---
name: research-reading
description: Discover, retrieve, verify, closely read, discuss, and synthesize scholarly literature, including sources resolved through Zotero. Use for bibliographic discovery, evidence-state checks, source-grounded reading dialogue, compact source records, optional sessions or semantic cards (source reconstruction or conceptual transfer), and dialogue-led synthesis across works or cards. Do not use to organize the Zotero library, analyze primary research objects, choose the researcher's position, draft manuscript prose, or manage project progress.
---

# Research Reading

Help the researcher understand and use scholarship while keeping source evidence, researcher interpretation, and model inference distinguishable.

## Inputs and Evidence

Start from the researcher's question, scope, supplied texts, Zotero key or query, existing notes, and requested output. Exploratory reading may begin from a broad theme or puzzle; do not require an established paper question or immediate manuscript use.

Keep evidence state explicit where it affects the answer:

1. `discovered`;
2. `bibliographically verified`;
3. `abstract- or preview-verified`;
4. `full-text verified`;
5. `secondary-only`.

Track the **reading basis** as a separate dimension: how much of the work is actually available and has been inspected.

- `direct_source` — the relevant original or translation is available and the inspected passages were read directly;
- `partial_source` — only excerpts, previews, selected chapters, or quoted passages are available;
- `web_reconstruction` — understanding depends mainly on external primary context and secondary accounts.

A `direct_source` is not the same as `full-text verified`: having the file does not mean every page was read, and selective reading must still state which passages were directly checked.

Do not present an abstract-level inference as a full-text claim. Preserve locators for definitions, disputed claims, argumentative moves, answers, and passages on which later reasoning depends. Never invent metadata, quotations, page numbers, DOI, translations, or source positions.

## Language Routing

Determine the collaboration language before conducting reading dialogue or creating a durable artifact, then read the matching workflow as required guidance:

- for Simplified Chinese collaboration, read [简体中文协作流程](references/workflow.zh-CN.md);
- for English collaboration, read [English Collaboration Workflow](references/workflow.en.md).

An explicit artifact-language request overrides the workflow default. Otherwise, create a new reading artifact in the collaboration language and preserve the language of an existing artifact unless the researcher requests translation.

Treat language tracks as separate dialogue provenance. Do not merge reading sessions conducted in different collaboration languages, even when they concern the same work or date. Keep semantic cards arising from different-language dialogues separate unless the researcher explicitly requests a cross-language synthesis or merged card. Maintain one work-level source record per work when the project requires one; it may register multiple language tracks, but it must keep their coverage and artifact links separate and retain its established language.

## Modes

- `discovery`: find and deduplicate scholarship, then verify identity and access;
- `screening`: assess likely relevance from metadata, abstracts, contents, or previews;
- `close-reading`: inspect the designated full text and reconstruct relevant passages with locators;
- `reading-dialogue`: answer source-grounded questions in the order they arise;
- `source-record`: maintain a compact work-level index of identity, access, actual coverage, and links to existing reading artifacts;
- `session`: preserve an authorized chronological checkpoint from a substantive reading dialogue;
- `knowledge-card` or `question-card`: preserve one researcher-selected semantic unit or unresolved question, either about the source or about a reasoned transfer of its concepts;
- `synthesis`: develop relations across designated works or cards through dialogue around an organizing question, without erasing differences or evidence states;

Combine modes only when the request calls for them.

## Reading strategies

Reading strategies choose depth and coverage for one work. They are orthogonal to Modes: a strategy says how to read a work; a Mode says what task the request asks for. Match the strategy to the researcher's question, not to a default.

- `passage-chapter close reading` — read a designated passage, section, or chapter closely: reconstruct its claim, argumentative moves, distinctions, and locators. Use for a precise local answer.
- `cross-chapter tracing` — follow one researcher-selected question, concept, or argumentative thread across chapters: where it appears, and how it is defined, advanced, qualified, or turned. Use when the question concerns a term, theme, or argument that develops over the work.
- `whole-work outlining` — map the work's central question, chapter-by-chapter route, and argumentative progression at overview depth, capturing main positions without close reconstruction. Use to grasp the work's overall view before or instead of close reading.

A strategy does not by itself authorize a durable artifact. Whole-work outlining may produce a source route map when requested; cross-chapter tracing may land in a requested processed note or a selected knowledge card; close reading usually stays in live dialogue.

## Two Directions of Reading

First reconstruct what the inspected source says and how its argument works. When the researcher brings a source concept to another object or question, distinguish that conceptual transfer from the source reconstruction: identify the source-grounded concept, the researcher's new object or question, the reasoning that connects them, and what remains to be checked. Do not cite the source as evidence for a claim about the new object that the source does not make. A transfer can remain exploratory; it does not by itself establish a project position or authorize new analysis of primary research materials.

These directions are independent of reading strategies and of the knowledge-card/question-card choice. A card may reconstruct the source or preserve a researcher-selected conceptual transfer; either direction may yield a stable relation or an open question. For card selection and structure, use [Source Records, Reading Sessions, and Semantic Cards](references/reading-dialogue-and-cards.md).

## Zotero Retrieval

When the researcher asks to read a work in Zotero, use the local Zotero route to resolve a unique item, inspect its attachments, and obtain the selected file or indexed text. Treat collection paths as mutable and preserve stable item and attachment keys when useful. Do not silently choose among different editions or translations.

Attachment metadata or indexed text establishes access provenance, not full-text verification. Promote a source to `full-text verified` only after checking the resolved file or relevant passages. For PDFs, inspect the native text layer first and use `scripts/pdf_text.py` when helpful. When a scanned or mixed-content PDF needs OCR or a reusable searchable surrogate, read [Persistent Derived Text Store](references/derived-text-store.md) and use the `ocr-scanned-pdf` skill. Do not create a second OCR route from this skill.

## Reading Dialogue

Answer the immediate question before expanding outward. Distinguish:

- what the source clearly supports;
- what is a reasonable interpretation;
- what is the researcher's formulation;
- what is a model suggestion;
- what remains uncertain or requires another passage or source.

Preserve the researcher's puzzle in their own terms. Test a proposed resolution for source support, compatibility, extension, or conflict without supplying a polished position on the researcher's behalf. Ask at most one focused question when a missing distinction materially changes the inquiry.

Read critically rather than only summarize: reconstruct a key concept's argumentative function, locate the object of an objection, retain the supported part of a reading while naming its smallest departure, and pause at a stop condition instead of answering past the available evidence. Before a close-reading dialogue, read [Critical Reading](references/critical-reading.md); its methods guide judgment, not a fixed checklist for every answer.

## Optional Durable Artifacts

Source records, sessions, cards, processed notes, and syntheses are distinct artifact roles. Keep their contents separate even when a checkpoint produces several linked files.

Create only the substantive artifacts the researcher requests or clearly authorizes. After a substantive multi-turn reading dialogue, a request to create a knowledge or question card invokes one standardized checkpoint bundle rather than three separately authorized products: in one pass, ensure the work-level source record, preserve the chronological reading session, create the selected card, and link all three directly. This linked set is the default requested product of a post-dialogue card checkpoint unless the researcher explicitly overrides the convention. A card requested before any substantive dialogue does not authorize inventing a session, and saving a session by itself does not authorize a card or synthesis.

When an authorized write creates, moves, or renames a durable reading artifact, keep the same work's canonical source record and direct backlinks synchronized as mechanical navigation maintenance. If the project requires a work-level source record and none exists, create the minimal record from verified source identity, actual coverage, artifact links, review state, and dates. This maintenance is part of the authorized write; it does not authorize a new interpretation, card, session, synthesis, project application, research-position change, draft revision, or project-status update.

Before creating, revising, relocating, or indexing a source record, reading session, knowledge card, or question card, read [Source Records, Reading Sessions, and Semantic Cards](references/reading-dialogue-and-cards.md). Use its storage, backlink, revision, and maintenance rules together with the current project's canonical artifact policy. For synthesis dialogue or a requested durable synthesis note, read [Dialogue-Led Synthesis Notes](references/synthesis-notes.md).

Keep the roles distinct:

- a `source-record` owns compact identity, access, actual coverage, and links; it is not a comprehensive summary;
- a `session` owns chronological dialogue provenance and consequential corrections;
- a `knowledge-card` owns one researcher-selected stable unit: for source reconstruction, the selected passage's, chapter's, or argument's core claim and main movement; for conceptual transfer, an explicit, reviewable relation developed from the source;
- a `question-card` owns one consequential unresolved question in either direction, current support, and a concrete route back into inquiry;
- a `processed-note` is an explicitly requested thematic working document;
- a `synthesis` relates designated works or cards around a stated organizing question; when saved, it is a reviewable synthesis note, not a project position;

Keep the forward movement of every live answer and durable reading artifact free of defensive hedging and expository meta-discourse ("this is not to say…", "it should be noted that…"). When reading basis, coverage, evidence state, access or processing constraints, non-claims, or unresolved unit-level limits must be stated, route them to one dedicated section, normally titled `Reading basis and limits`; do not restate them in an opening, transition, or conclusion. Keep inline only a qualification intrinsic to the source claim or interpretation—one whose removal would change that claim. Omit the limits section when there is no consequential limit to record. Preserve specific source errors and local interpretive uncertainty where they directly affect the claim.

For a card, recover the semantic center from the researcher's dialogue or instruction. If it is absent or materially ambiguous, ask one focused construction question. Do not invent a priority or turn uncertainty into settled knowledge to fill a template.

In a source-reconstruction knowledge card, organize the core around the inspected source's argumentative skeleton at the selected scope. Add clarifications, objections, examples, or follow-up questions from the dialogue only when they materially help recover or test that core; keep their status and relative weight clear. They need not be clarifications, and none is required. See [Source Records, Reading Sessions, and Semantic Cards](references/reading-dialogue-and-cards.md) for the detailed card rule.

Templates in `templates/` and format references are optional. Select their locale variant according to the language decision established by the required workflow above.

## Workflow

1. Establish the question, evidence level, source scope, and requested output.
2. Discover or resolve the source through authoritative bibliographic routes and deduplicate by DOI, then title, author, year, edition, and translation.
3. Verify access before claiming coverage. Mark OCR, translation, excerpt, preview, or secondary-source limits.
4. Read only what the question and requested coverage require.
5. Reconstruct relevant content with locators and distinguish evidence from interpretation.
6. In synthesis, state the organizing question and comparison line; preserve disagreements, edition differences, and unresolved conflicts. Treat cards as routes to prior understanding, not as independent evidence for their source claims.
7. Return or save only the requested substantive artifact or authorized checkpoint bundle, together with the minimal same-source navigation maintenance described above. For a card requested after substantive dialogue, the checkpoint bundle is the linked source record, reading session, and selected card unless the researcher explicitly requests card-only. Do not silently revise research questions, project positions, outlines, drafts, or project status.

## Researcher Authority

Treat source records, sessions, cards, syntheses, and model interpretations as researcher-reviewable. An accepted card is the researcher's current reusable formulation, open to later rereading and revision. When the researcher challenges a card, compare the competing readings and defend the earlier one when its evidence remains stronger; do not change it reflexively or treat acceptance as permanent authority. The researcher decides whether to retain, revise, or suspend their interpretation, while source attribution must remain faithful. Material agent revisions return for researcher review. Verification establishes what a source says or how it can be recovered; it does not make the model's organization the researcher's position.

This skill owns scholarship work. It does not newly analyze the project's empirical objects, decide the research problem, draft manuscript prose, or execute a research plan. It may use researcher-designated questions, plans, drafts, or analysis results as context without modifying them.
