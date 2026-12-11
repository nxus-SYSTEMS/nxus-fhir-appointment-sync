# Video production notes

Updated 2026-12-10. Status · Plan-stage notes. Replay, capture and recording are pending.

Keep this file current as Specify, Plan and Implement establish the actual product. Record confirmed behavior, not aspirations; link to canonical specs/tests instead of copying them. Use synthetic data and keep credentials and personal data out of recordings.

## Audience and personas

<!-- Bootstrap: selected personas -->
Persona selection pending. Select/validate personas as soon as practical; then capture names, relevant constraints and the workflows demonstrating their needs. See [persona cards](../product/personas.md).
<!-- Bootstrap: end selected personas -->

## What to demonstrate (up to five minutes)

Use the [persona/story/test index](persona-story-test-index.md) to distinguish actual persona-driven changes from selected cards. Record each demonstrated mode and source revision; a fixture/UI still is not live-model proof. Preserve original assets and separately label derivatives with format, provenance and scenario coverage before handoff. Do not initiate new capture without its current authorization.

- Planned purpose · Show that an offline appointment mirror keeps a correct schedule during duplicate reads, late updates and interrupted paging.
- Demonstrated User Story and corresponding Persona (including a useful Support/Admin case), supplied vs inferred origin: Not yet recorded. Link [stories](../product/user-stories.md) and native specs; do not present a draft or deferred story as working behavior.
- Planned core flow · Synthetic booking at 09:00, move to 10:00, safe replay and explicit cancellation. See the [native scenarios](../../specs/001-fhir-appointment-sync/spec.md#user-scenarios--testing).
- Planned recovery · Interrupt after page one, independently read the unchanged booking and checkpoint, then replay from the initial query. See E04 in the native scenarios.
- Planned launch and validation · [Offline quickstart](../../specs/001-fhir-appointment-sync/quickstart.md). Capture commands only after feature verification.
- Planned architecture and key decisions · [Spec-Kit Plan](../../specs/001-fhir-appointment-sync/plan.md). The walkthrough still needs actual code and test references.
- Methodologies actually used: Spec-Kit stages, meaningful tests/TDD, reviews and persona-driven acceptance: Not yet recorded.
- Current limits · Synthetic offline scope. Runtime timing remains unmeasured. The Epic developer sandbox is a deferred read-only check with unverified connectivity. SMART launch is deferred.
- Small live-review modification to invite team discussion: Not yet recorded.

Use the [demo runbook](demo.md) for timing and reproducibility, [decisions](../product/decisions.md) for rationale and [next steps](../product/next-steps.md) for unfinished work. Update the date and replace placeholders as work completes; the video Agent should ask about unresolved facts rather than inventing them.

Link the [code walkthrough](as-built/code-walkthrough.md) and [as-built architecture](as-built/architecture.md) when populated. If multiple candidates will be submitted, explain the distinct hypotheses/trade-offs and why retaining alternatives helps reviewers choose; identify the recommended starting point. Do not imply every candidate is complete or demonstrate unverified behavior.

Record the demonstrated [milestone tags](milestones.md) and permitted [UI assets/conventions](ui-assets.md). If a bounded post-MVP refinement actually occurred, note pre/post tags, comparable redacted views and the user benefit/trade-off. Distinguish separately permitted later work from the original baseline. For the ending/review discussion, include any unresolved sponsor/platform UI-conventions question and whether refinement was performed or deferred; do not expand the five-minute ceiling automatically.
