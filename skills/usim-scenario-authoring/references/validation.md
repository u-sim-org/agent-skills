# Validation and delivery

The archive contains a release-matched snapshot generated from the canonical .usim contract and docs. `profile.json` identifies the schema and format version. For a different deployment, obtain its matching schema and references from `/docs/downloads/`; do not assume the newest profile matches an older scenario.

## Structural checks

Validate raw scenario content against `profile-schema.json` with a JSON Schema draft-07 validator. Disable coercion, default insertion, and removal of additional properties. The schema does not validate all reference relationships, graph behavior, image content, attachment limits, or package metadata. Report the actual validator and result; visual inspection alone is not a schema validation pass.

## Full Suite checks

When working inside the u-sim Suite repository, use the existing `assertScenario` export from `lib/workspace-store.ts` for shape and content checks, followed by `validateScenario` from `lib/scenario-validation.ts` for semantic errors. Call semantic validation only after the shape check succeeds. Do not reimplement a weaker validator and label it equivalent. Repository dependencies must be available; these source modules are not bundled in the skill.

Outside the repository, use the target application's supported Builder validation workflow when available. If it is unavailable, report schema validation and manual reference review separately and leave Suite semantic/runtime validation unverified. These skills do not install a validator or supply an MCP server. Never invent a `validate_scenario` tool or public validation endpoint.

## Playtest decisions and timing

In Builder, open the draft and choose **Review → Run playtest**. Inspect the steps behind each failure and check **Coverage** for missed branches. In **Replay**, download the plan before leaving Review. Load it after a fix to repeat the same decisions. The playtest uses current edits and creates no learner run.

With a Suite checkout and its pinned content installed, run `npm run scenario:playtest -- path/to/draft.usim` on a standalone export. Add `--plan path/to/plan.json` to repeat a path. Keep reports private. Record the revision, paths tested, findings and gaps. A passing path only covers the decisions it exercised.

For save and reload behavior, use a disposable run within the user's scope. Verify live AI interactions separately. A playtest cannot establish clinical correctness or readiness for publication.

## Baseline authoring checks

For newly authored flows, baseline is starting conditions only. No action or resource destination returns to baseline, including self-loops. A meaningful milestone advances to a distinct non-baseline phase even with unchanged physiology; routine resource requests need no new state. Check that splitting a phase preserves original deterioration deadlines and that cancellation covers effective treatment on every relevant branch, not recognition alone. Keep assessment references intact. These are authoring checks beyond schema validity: preserve explicit legacy/imported behavior on unrelated edits and report baseline loops for review rather than automatically migrating them.

## Packaging

`scenario-example.json` is a canonical document with `format: "usim-scenario"`, `formatVersion: "3.0"`, and `scenarioId`. A plain `.usim` download contains this document directly. Workspace revisions, run state and delivery records are separate application data. Import and export preserve document identity; an intentional duplicate receives a new identity.

Use the supported document export path when available. Do not invent clinical approval, successful execution, or archive packaging support. Publication requires complete semantic validation; a draft may still contain incomplete authoring work.
