# OEAI Technical Lead – Technical Exercise Submission

## Task 1: Pull Request #214

### Review

**Decision: request changes. This pull request must not merge in its current form.**

1. **Blocker – personal and sensitive data.** `students_sample.json` is described as an extract from a live pilot trust. UPNs, dates of birth, postcodes, names, SEN and child-protection status, safeguarding text and school details are identifiable or sensitive; shuffling names is not anonymisation. Remove the fixture and data, use synthetic records, and ask the trust DPO for breach advice. The repository owner should coordinate any removal of cached copies. Do not mark the checklist complete until history and PR artefacts are checked.

2. **Blocker – Actions security.** `pull_request_target` runs fork code with repository secrets and write-scoped permissions. A pull request can steal `OEAI_TEST_WORKSPACE_TOKEN` or push to the repository. Restore `pull_request`, remove write permissions and secrets for fork PRs, and run workspace conformance only for trusted events such as `push` to `main` or manual dispatch. Pin actions to commit SHAs and dependencies to reviewed versions.

3. **Blocker – licence incompatibility.** The lookup adapts GPL-3.0-or-later material and cannot simply be distributed in an Apache-2.0 repository. Remove or replace it with OEAI-authored code and independently recorded DfE data.

4. **Blocker – safeguarding and data ethics.** Safeguarding text is highly sensitive and unnecessary for the stated attendance feature. It could expose child-protection context outside established controls. Drop `Safeguarding_Notes`. If needed later, require an RFC, access-control and retention design, DPIA, data-ethics review and independent approvals.

5. **Blocker – breaking FSM rename.** `Free_School_Meals` is published. Renaming it breaks reports and deployed modules, and it would not correct Bromcom's take-up/eligibility mapping. Fix Bromcom separately and route a schema RFC through the Technical Authority. A rename needs a compatibility period, alias or both fields, and a deployer migration note.

6. **Schema reuse.** `fact_Suspension` overlaps `fact_Exclusion`, whose `Type_Code` already distinguishes suspensions. The proposed table lacks established school/surrogate keys, joins by UPN and permits collisions. Prefer `fact_Exclusion`, add only justified fields such as `Sessions` and `Days`, and retain its key model.

7. **Lookup implementation.** The mapping is incomplete and should not enter this PR. Use OEAI-authored, effective-dated DfE guidance; handle null as unknown, test superseded meanings and keep PA v2 logic or a governed lookup separate from the published contract.

8. **Process.** Split the source fix, schema decision, lookup and feature work into independent PRs. Complete the AI declaration. Marcus's organisational approval is not independent OEAI review. Require two reviews and a data-ethics note for any predictive or safeguarding change.

### Reply to Priya's Tuesday comment

Priya, a one-line model change can still be a breaking published-schema change for deployers. Tom's comment shows the impact extends beyond this repository.

The FSM schema decision belongs in an RFC and on the TA record; I cannot rely on a private conversation or Chair notice that I was not party to. Please open the RFC and obtain the TA Chair or TA decision as agreed.

I will not patch connectors or MIS Insight as part of merging this PR. Those are publishable changes needing their own review and testing. Monday need not wait: fix Bromcom eligibility separately, reuse existing exclusion/suspension data for PA v2, and defer the lookup to a governed, dated implementation.

### What I changed

- **Added the privacy finding as an urgent blocker.** It is not enough to mark the checklist: the fixture contains personal and potentially special-category data and needs DPO escalation.
- **Strengthened the Actions finding.** The draft's security diagnosis is retained, with the key consequence that any fork PR could access secrets or repository write capability.
- **Narrowed safeguarding into a governance decision.** I rejected the column rather than assuming it is technically impossible, and tied restoration to access control and DPIA evidence.
- **Separated source correctness from renaming.** The rename would not correct Bromcom's take-up/eligibility mapping.
- **Kept independent reviews and split-PR process.** Published-asset fixes need OEAI reviewers, and predictive changes need the rule-mandated two reviews.
- **Removed unsupported claims outside the evidence.** The draft's recommendation to purge GitHub cache was reported as a question for GitHub Support and privacy owner, not as an action already confirmed.

### Outside the pull request

1. Confirm with the pilot trust DPO that the fixture is data and whether breach reporting is required; contain access and agree retention.
2. Escalate the workflow and secret risk to OEAI security/repository owners; inspect Actions history and revoke or rotate the shared test token if exposed.
3. Ask Brightwell to open separate PRs and an FSM RFC; ask the TA secretary to record the RFC and Chair/TA disposition.
4. Ask Tom and a second deployer for compatibility impact, then publish migration guidance.
5. Ask Priya for a corrected data-definition source and independent Bromcom review; request an OEAI data-ethics and safeguarding review for any reinstated safeguarding data.

## Task 2: Schema Evolution Paper

**Purpose.** OEAI should use published schema versions and explicit change classes so contributors and deployers can plan safely. The Technical Authority should approve contract changes, with operational fixes documented and reviewed through the normal published-asset process.

**Recommended model.** Publish a documented Silver schema version in addition to the existing DBML asset. Use semantic versioning for the data contract:

- **Patch:** documentation corrections, notes, nullable metadata or implementation fixes that do not change the value, meaning or shape observed by consumers.
- **Minor:** backward-compatible additions, such as a new optional column or table. They require conformance tests and a release note, and may require DPIA/data-ethics review if they introduce sensitive or predictive fields.
- **Major:** breaking changes, including renaming or removing columns, changing types or semantics, changing keys, or changing existing values. Major changes require an RFC and TA ratification before the breaking state becomes current.

A change RFC should state the business need, affected assets and consumers, source definitions, migration and deprecation approach, sensitive-data implications, review evidence and planned release. RFC approval should be recorded by the TA secretary. Changes to a published asset remain ratified changes even if a connector implementation is small.

**Release compatibility.** Maintain a non-breaking period: preserve old names or provide a view/alias, publish migration guidance, and set a removal date only after announced-deployer evidence is acceptable. Major versions should run side by side where feasible. Deprecation should have a duration agreed by the TA and measured by actual consumption rather than an arbitrary merge deadline.

**Recommendations**

**A – Free School Meals rename.** **TA/RFC, major.** It is a consumer-visible breaking rename and, if implemented only, could conceal an incorrect source mapping. Before renaming, fix the field semantics and prove eligibility versus meal take-up. Do not merge from an informal Chair conversation. Release in a deprecation-compatible change set with a migration note, implementation updates and affected-deployer evidence. The RFC record can be prepared now, while the TA ratifies at the next meeting if there is no emergency delegation that is itself recorded.

**B – flag types.** **Published-asset bug fix, not TA/RFC solely by instinct.** The silver schema already declares these fields as `bit`, while connectors expose text. Brightwell's PR should cast and validate source values, document unknown/null semantics and add conformance tests. This is implementation correction for fields already defined in the contract, so it may be treated as patch-level if the cast exactly preserves the published meaning and is lossless. If connectors differ in semantics or introduce a value shift, it becomes a major/ratification item. Downstream boolean consumers should be protected; evidence should include each connector and null/unknown values.

**C – Gifted and Talented removal.** **TA/RFC, major.** Low usage does not remove compatibility obligations. The column is published and downstream reports or pipelines may consume it. Remove it only in a major release after RFC, TA approval, an impact query/consumer register, migration guidance and a stated deprecation period. If the data source is still capable of supplying it, retain the column until a TA-agreed retirement date. If deprecation is not practical, publish the removal as a clearly identified breaking release rather than "housekeeping."

**Governance.** Independent OEAI review should validate published-schema changes. Predictive, machine-learning or safeguarding-related changes require two reviews and a data-ethics note; sensitive fields also need security, privacy and access-control review. TA ratification is the authority for contract-breaking or high-impact semantic changes, not an approval mechanism for isolated implementation bugs.

## How I worked

I used this Copilot coding-agent session and the supplied exercise pack. I checked the repository's public current state, DBML, connector references and pull-request template, and treated the private PR content as the exercise record. I did not rely on the first-pass review alone: I separated licence, security, privacy, schema, deployment and process findings and checked them against the stated rules. The AI first pass was helpful for broad risk discovery, but overstated that GitHub cache removal was immediately under OEAI control and it did not fully distinguish a published-schema bug fix from a breaking schema decision. I have not asked an external colleague for clarification.

**AI conversations:** This Copilot agent session is the record of this work; no separate share/export link was generated.

**Time taken:** approximately 45 minutes.
