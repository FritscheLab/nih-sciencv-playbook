---
title: Changelog
nav_order: 13
---

# Changelog

## Unreleased

- Upcoming changes will be listed here.

## v1.12 (December 11, 2026)

- Directed PD/PI changes on multi-component and multi-project awards to Prior Approval - Other Request in eRA Commons.
- Clarified when to use award-specific annual RPPR attachment instructions, with an example for fellowships.
- Linked the CPOS XML cheat sheet and the generator prompt in both directions.

## v1.11 (November 19, 2026)

- Clarified that named individuals must certify their own forms and that staff must use delegated access without sharing login credentials.
- Updated CPOS guidance for reportable monetary donations and NIH’s foreign-collaboration FAQs, clarified RPPR certification evidence, and verified current form expiration dates.
- Replaced the ORCID screenshot placeholder with a diagram showing which two fields must match. Linked to official illustrated instructions and moved scroll cues above wide Mermaid diagrams.
- Clarified the XML validator’s upload-mode behavior, improved its mobile layout, and revised the XML cheat sheet to cover approved tool use and the optional validator.
- Declared the Jekyll theme’s Rake dependency for local builds.

## v1.10 (October 2, 2026)

- Repaired Mermaid mobile readability with keyboard-accessible scrolling, added SVG titles/descriptions for diagram types with renderer limitations, improved mindmap/timeline label contrast, and separated crowded XML-review labels and block connectors.
- Added locked Ruby/Jekyll and Mermaid browser-QA dependencies, documented local builds and captures, and updated publication instructions for the existing GitHub Pages repository.
- Corrected the footer's disclaimer link to the generated page URL.
- Fixed mobile overflow and checkbox-label wrapping in the XML validator and added a persistent accessible name for its editor.
- Added a sourced institutional alert for SciENcv's reported **September 19, 2026** signing-certificate rollover and older PDFs in submissions **on or after September 26, 2026**, with re-certification, attachment-replacement, and validation steps.
- Corrected re-certification/download order and linked certificate checks from the home page, README, certification pages, troubleshooting, and reminder template.
- Added NIH's **September 29, 2026** foreign-component scenarios and clarified manuscript editing versus significant research performed abroad.
- Added RPPR MFTRP signature/date and final/interim guidance, and documented the FAQ/notice/guide conflict over separate Section G.1 statements.
- Replaced active links to the redirected Common Forms hub with current official notices/instructions and recorded the **October 2, 2026** review scope and unresolved source checks.

## v1.9 (Aug 2026)

- Reworked site diagrams around their actual purpose: vertical timelines for dates, swimlanes for ownership handoffs, state diagrams for lifecycles and validation loops, structural diagrams for document/XML composition, and tables or checklists where a flowchart was redundant; also upgraded Mermaid and activated the supported Just the Docs Sass hooks for a wider, more readable desktop layout.
- Added NIH's current RST topic clarification covering malign foreign talent recruitment program risks and the prohibition on NIH senior/key personnel participating.
- Clarified that every individual listed on the application R&R Senior/Key Person Profile, including Other Significant Contributors, needs the combined NIH biosketch; retained the current RPPR matrix for new OSCs.
- Added the FY2027 Extramural LRP guide, including the optional additional combined biosketch for one mentoring-team member, co-mentor, or key recommender.
- Recast high-traffic policy, enforcement, migration, and department pages as current operational guidance and removed completed rollout-period commentary while preserving historical changelog entries.
- Hardened the CLI and browser CPOS XML validators for real calendar dates, ASCII-only numeric fields, and person-month values from 0–12 with no more than two decimal places, with synchronized mirrors and regression tests.
- Corrected the CPOS XML prompt and intake guidance for external in-kind contributions, Facilities/Equipment routing, project-versus-subproject amounts, indirect costs, currency conversion, defensible estimates, composite de-duplication, date handling, and pre-certification completion.
- Added the NIH-required Honors fallback for individuals with nothing to report and the SciENcv delegate notification workflow.
- Added the active OMB `3145-0279` renewal notice as a maintainer-only monitoring item, replaced stale or redirected official links, and refreshed the official source review through **2026-08-31**.
- Removed tracked generated Python bytecode and ignored future Python cache files.

## v1.8 (Jul 2026)

- Corrected final NIH Biosketch instructions: select **up to 5 + up to 5 Products**; either narrative may refer parenthetically to any selected product; use lead author/year or PMID/PMCID rather than full bibliographic citations or hyperlinks.
- Added an active research-security guide covering the **May 25, 2026** RST requirement, the **Jan 25, 2026** MFTRP prohibition and application certifications, and the separate annual RPPR Section G.1 MFTRP statements.
- Added a person- and stage-specific application/JIT/RPPR/Prior Approval matrix, including the narrow Training RPPR rule for new training faculty and the Change of PD/PI workflow.
- Distinguished NIH’s **Oct 1, 2025** institutional Other Support disclosure-training requirement from application RST, and strengthened foreign-coauthorship routing under **NOT-OD-26-084**.
- Added the eRA account-consolidation workflow and post-consolidation ORCID/role checks.
- Added a mechanism-specific note for the 2026 Extramural Loan Repayment Program application cycle, which requires digitally certified applicant and applicable mentor biosketches through ASSIST.
- Clarified that certified SciENcv Common Forms stay unmodified by default while participating-faculty compilations, foreign contracts, and annual MFTRP statements follow their own explicit flattening rules.
- Removed the CPOS XML validator’s false warning for valid Unicode punctuation, synchronized the browser validator, tests, and generated cheat sheet, and preserved XML-reserved-character validation.
- Refreshed the official source catalog and maintenance checklist through **2026-07-17**.

## v1.7 (Jul 2026)

- Refreshed official-source review dates to **2026-07-07**.
- Added **NOT-OD-26-084** as a related foreign-component source and clarified that CPOS disclosure and foreign-component reporting are overlapping but separate workflows.
- Updated eRA ORCID help references for the **June 17, 2026** revision and added a short account-linking caveat for fellowship, career development, and trainee validation contexts.

## v1.6 (May 2026)

- Refreshed enforcement wording so current pages lead with active **May 8, 2026** submission-stopping error behavior and omit leniency-period history from operational guidance.
- Updated official-source review dates to **2026-05-14**.

## v1.5 (May 2026)

- Enabled Mermaid rendering for the Just the Docs site with a pinned Mermaid version.
- Added inline workflow diagrams across policy, getting-ready, biosketch, CPOS, XML upload, transition, quickstart, walkthrough, and troubleshooting pages.

## v1.4 (May 2026)

- Fixed CPOS XML Validator + Normalizer false positives against NLM's blank upload template, hardened browser result rendering, tightened person-month numeric checks, and preserved moved in-kind text during auto-shortening.

## v1.3 (May 2026)

- Updated references and policy pages for **NOT-OD-26-079**: NIH leniency period ends **May 7, 2026**; system warnings become submission-stopping errors on **May 8, 2026**.
- Added **NOT-OD-26-017** / Research Security Training certification reminders for Common Forms certified before **April 22, 2026** and applications due on/after **May 25, 2026**.
- Updated ORCID setup language to require both the **eRA Commons ORCID link** and a matching **SciENcv PID**.
- Updated CPOS XML guidance to reflect NIH's April 22, 2026 zero person-month support for 2026-1 Common Forms.
- Refreshed `docs/references.md` against official NIH/eRA/NCBI/NLM/NSF sources; added missing official GPS, FAQ, disclosure-training, XML troubleshooting, and NSPM-33 links; and clarified source hierarchy so NIH hub/newest Guide Notice timing controls over lagging form pages, eRA controls ORCID enforcement language, NLM controls XML upload details, and NSF/OSTP provide policy context rather than NIH-specific requirements.

## v1.2 (Mar 2026)

- Updated policy/timeline language across the site to reflect NIH’s current **leniency period through May 2026**, with warning-level validations and a later Guide Notice expected for submission-blocking errors.
- Clarified ORCID requirements: link to **eRA Commons** is the documented NIH requirement; additional MyNCBI/SciENcv linked-account steps are framed as workflow support unless NIH/eRA states otherwise.
- Clarified CPOS timing and scope: CPOS is not assumed at initial application in all cases, added the mentored career-development mentor/co-mentor exception, and expanded consulting/in-kind/foreign-appointment guidance.
- Expanded certification guidance: named individual must certify; downloaded SciENcv PDFs may be renamed but must not be altered; re-certification is needed when content changes or signatures are older than 12 months at submission.
- Strengthened biosketch supplement/product guidance (Contributions to Science edge cases, product metadata expectations, and practical no-formal-citation reference patterns).
- Updated XML upload docs and examples to reinforce valid status values (`current`/`pending`), required post-upload QC in SciENcv, and date-format handling.
- Refreshed the Appendix long-form guide against official NIH and eRA Commons sources (review date: **2026-03-02**) and re-framed it as a **current reference** companion.
- Added maintainer operations support: new short quarterly checklist page, maintenance-page checklist links, and appendix-reference wording updates for consistency.

## v1.1 (Jan 2026)

- Added CPOS **XML Upload & Automation** section (includes AI prompt, QC checklist, and workflow patterns)
- Added lightweight XML validator script (`tools/validate_cpos_xml.py`)

## v1.0 (Jan 2026)

- Initial GitHub Pages structure using Just the Docs
- Role-based quickstarts, templates, and troubleshooting
