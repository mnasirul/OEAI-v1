# Technical Lead exercise submission

## Task 1 — Review and response

### Review to post

**Decision: Request changes; do not merge this bundle.** Passing CI and one recorded approval do not address the following blockers.

1. **Fixture and secret exposure:** The fixture contains identifiable pupil records, safeguarding information, school details and an internal workspace identifier; the checklist is therefore inaccurate. Remove it from the proposed changes and replace it with wholly synthetic data. Treat its presence as a potential data incident: preserve evidence and escalate through the incident process to the authorised privacy/security leads, who can establish scope and decide notification. The workflow also places a workspace secret and write permissions in a `pull_request_target` job that checks out contributor-controlled code. That code could disclose the secret or modify the repository. Restore an untrusted-PR trigger without secrets or write permissions. Run workspace conformance only on trusted events with least privilege; pin third-party actions/dependencies and verify that the job actually ran.
2. **Safeguarding and predictive data:** Free-text safeguarding notes are unnecessary here and create a serious access and minimisation risk. Remove the field. Predictive or safeguarding-related work requires two reviews and a data-ethics note before acceptance; the single approval shown is not enough.
3. **Published contract and change control:** Renaming the field does not correct the Bromcom mapping and breaks consumers beyond this repository. Fix the mapping separately. Any rename or semantic change needs an RFC, recorded Technical Authority ratification, an impact assessment covering deployers, and a migration/deprecation plan. A reported conversation is not a recorded decision. I will not patch connectors or reports as part of reviewing this change.
4. **Suspensions:** The existing exclusion table already represents suspensions. A second table risks duplicate records and loses established school and surrogate-key relationships. Confirm the required measures against the existing contract and propose any needed extension through the RFC process; do not introduce a UPN-based join by default.
5. **Attendance lookup and delivery:** The proposed lookup identifies GPL-derived code in an Apache-licensed repository; resolve provenance/licensing before redistribution, or implement independently from an authoritative source with provenance and effective dates. Validate the current code set and handle null marks. No changed connector populates the proposed fields, so split the work into reviewable changes and show end-to-end conformance. Complete the AI-assistance declaration.

### Reply to Priya

Thanks for flagging the deadline. I can't merge a published-schema change on verbal assurance: please open an RFC with the impact and migration plan for deployers, and get the decision recorded by the Technical Authority. I won't patch connectors or MIS Insight during review; those changes need their own reviewed PRs. Please remove the live fixture and replace it with synthetic data, and remove the secret-bearing untrusted workflow path. I'll escalate the possible data exposure through the incident process. A separate Bromcom mapping fix is the right immediate proposal; I'll prioritise its review, but pilot readiness still needs evidence. Please complete the AI declaration and provide the required reviews and data-ethics note.

### What I changed from the AI first pass

- I call for immediate incident escalation, but do not assume a reportable breach or direct a particular regulator/DPO notification without an authorised assessment.
- I do not promise that force-pushing removes cached copies or prescribe a GitHub purge; containment and evidence handling belong to the incident lead.
- I require the attendance lookup to be checked against a dated authoritative source rather than repeating the draft's unverified list of code changes.
- The stated rules require two reviews; they do not say an organisation-affiliated approval is automatically invalid. The single approval shown is insufficient by itself.
- I do not promise a Monday workaround: first verify package inputs, mappings and pilot acceptance with the accountable owners.
- Reusing the existing exclusion table is preferable, but its measures and semantics must still be checked against the actual package requirements.

### Outside the pull request

First, alert the authorised security/privacy incident leads and preserve evidence as directed; they should assess exposure and notification. Next, tell the contributor the bundle cannot merge and request removal of the fixture and unsafe workflow. Ask the Technical Authority secretary to route a recorded RFC, including external consumer impact. In parallel, coordinate with the package owner on pilot inputs and a standalone Bromcom mapping fix. Require two reviews and a data-ethics note for any predictive or safeguarding work.

## Task 2 — Paper for the Technical Authority

**Subject: A controlled, compatible schema-evolution process**

The Silver schema is a contract between modules, packages and deployers, not just a set of implementation notes. Treat changes according to their effect on that contract and the consumers already using it.

### Versioning and process

Publish an explicit baseline version, changelog and migration guidance with each released schema. Use semantic versioning: **major** for removed or renamed fields, changed types, keys, or changed meanings; **minor** for backward-compatible additions that are optional; **patch** for clarifications and corrections that preserve the published type and meaning. A deprecation notice does not itself remove a field. Keep release artifacts identifiable and immutable so deployers can pin a known contract.

Every proposed schema change should arrive as an RFC before implementation. It should state the problem and alternatives, intended semantics, producer and consumer inventory, privacy/security/ethics implications, compatibility classification, migration and deprecation timetable, and synthetic conformance tests. Allow the community comment period, then record the Technical Authority's decision and rationale in its minutes. The schema change is not approved until ratified; schedule changes for the next meeting rather than treating urgency or an informal conversation as approval. Keep connector/package implementation PRs separate from contract decisions. Validate producers and consumers against the approved version, publish release notes, and give deployers a supported migration window before removal.

### Recommendations

**A. Free-school-meals rename:** Do not rename the published field now. The inconsistency described is a Bromcom mapping defect; correct and test that mapping separately without relabelling data. If a clearer field name is still needed, submit an RFC that defines eligibility semantics, inventories internal and external consumers, and proposes an overlap/deprecation period and migration note. Retain the old field until the ratified transition is complete.

**B. Pupil flag types:** This is not schema housekeeping, but the stated schema already defines the flags as bits. Treat the proposed casts as connector conformance work, not a schema edit, provided the approved contract's boolean/null semantics are preserved. Before rollout, test all connectors, nulls and source values, and check deployed consumers because text is the observed behaviour. Document the compatibility impact and release/migration steps; if consumers require a changed contract, take that contract change through an RFC and major-version transition rather than silently changing the schema.

**C. Gifted-and-talented field:** Low usage is not evidence that removal is safe. Keep it in the current contract and gather consumer/deployment evidence. If removal is justified, deprecate it with a documented successor or explicit no-successor rationale, allow a migration period, then remove it only in a ratified major version.

## How I worked

I used GitHub Copilot in this session and supplied the candidate pack and the target repository. I checked the repository README, contribution rules, published Silver schema and reference-architecture guidance directly on GitHub. I treated scenario facts as given, while distinguishing them from conclusions that need evidence, especially incident reportability, current attendance-code coverage and pilot readiness. The AI first pass helped surface the main risks, but overstated breach-response instructions, cache-purge certainty, reviewer-independence rules and the safety of a Monday workaround. I did not contact the exercise contacts; in a live role I would take governance questions to the Technical Authority secretary and incident questions to authorised privacy/security leads.

## Time and conversation record

**Time taken:** approximately 25 minutes (estimate).

**Conversation export (excerpt; no share URL is available in this environment):**

> **User:** “Create a pull request using the request in the uploaded document.”
>
> **Copilot:** Reviewed the exercise requirements and the supplied public repository's README, contribution rules, Silver schema and reference-architecture guidance. Prepared the review, reply, change notes, outside-PR actions and schema-evolution paper above. Checked the distinction between schema governance and connector conformance, and avoided treating unverified incident, code-list or pilot claims as established facts.
