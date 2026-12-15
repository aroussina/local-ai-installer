# Artifact and runtime-policy contract

Read during the selected-checkpoint audit and again before downloading, reusing or resolving runtime artifacts during installation. Use [the manifest schema](../templates/ARTIFACT_MANIFEST.schema.json) and [the verification schema](../templates/DOWNLOAD_VERIFICATION.schema.json). They describe evidence, not permission to download.

## Files and revisions

- Write `<run_dir>/ARTIFACT_MANIFEST.json` with `schema_version`, run ID, plan/manifest revisions, timestamp, approved destination-root IDs/absolute paths, artifacts, runtime policies and totals.
- Preserve every approved manifest as an immutable snapshot with its SHA-256 recorded beside the approval in RUN_STATE. Changes create a new revision; never erase the approved scope.
- Record actual download checks separately in `<run_dir>/DOWNLOAD_VERIFICATION.json`, referencing the exact manifest revision and its SHA-256. Expected metadata is never marked as an observed verification result.
- Validate the proposed manifest before requesting approval and each in-policy resolution before acquiring or executing its artifacts. Apply the schema and semantic checks below. Enable and confirm URI/timestamp format checking: some validators treat `format` only as an annotation or omit optional format support. Check those fields explicitly if needed. Use available tooling; do not install dependencies without approval. If no schema validator exists, check the contract explicitly and record manual validation rather than claiming automated validation.

## Artifact fields

Each artifact has a unique ID, roles, disposition (`required`, `optional`, `excluded`), source URL/repository/immutable revision/filename, destination-root ID and relative file path, byte size, license/provenance, expected integrity evidence and optional runtime-policy ID. Account-local model/runtime roots and workspace evidence roots are explicit, not inferred from the current shell directory.

All sizes are integer **bytes**. No GB/GiB strings or guessed hash values. Essential revision, size, license/provenance and integrity fields cannot be unknown for included records. Null is allowed only as the schema permits for excluded or inapplicable fields (for example no runtime policy on a weight file). Included model, vision and accelerator files require an expected cryptographic digest from authoritative metadata. Runtime/dependency files may instead use a documented immutable source, signed-release or package-lock verification mechanism; record and verify that evidence before execution. If required integrity cannot be established, exclude an optional path or block the essential one.

Use one entry per physical file/shard. Multiple roles may reference that entry. Do not list the same download twice for separate runtime profiles. Record omitted methods without a downloadable artifact in the approval plan's disposition table, not as fictitious files.

## Runtime update policies

- `pinned`: exact source and immutable revision; no automatic replacement.
- `bounded_channel`: explicit source/channel, inclusive version bounds and permitted change scope in the human approval plan. Resolve the actual immutable build and integrity metadata before downloading/executing it. Compare semantic versions using the source's versioning rules, not string ordering.
- Each runtime artifact references its policy. Dependencies may reference the policy authorizing their resolver/lock. New resolutions within an approved bounded policy get a new manifest revision and compatibility checks, while preserving the original approved snapshot. Outside-policy versions, new sources, unapproved patches or increased caps require revised approval.
- Neither policy authorizes a different model checkpoint or precision.
- An already installed runtime may be approved for reuse using its observed version/build, local executable fingerprint and available provenance in the plan/policy. If no file is being obtained, do not invent a downloadable artifact or require reproducing its historical archive hash. Probe compatibility and recheck the local fingerprint before reuse. This exception does not waive integrity checks for downloaded or reused model weights.

## Semantic checks required in addition to JSON Schema

1. Run/plan IDs match the approval. The approved manifest revision and digest match the immutable snapshot. Any later manifest is linked to that snapshot and uses a new revision. For an in-policy runtime resolution, record the base approval and resolved digest separately and verify all changes against the approved bounds and caps. Other material changes require revised approval. Artifact, runtime-policy and destination-root IDs are unique; source/revision/filename tuples are not duplicated. All policy/root references resolve.
2. Included sources resolve to the stated immutable revisions; model weights come from the required download host. Source evidence, license and provenance apply to the actual conversion, not merely the base model.
3. Join each relative destination to its explicit approved root, then verify the resolved path remains inside it with no parent traversal or symlink escape. A schema-valid absolute root is not permission to write there; the human plan must approve it. Validate extracted paths separately.
4. `required_download_bytes` sums distinct required files. `maximum_artifact_download_bytes` sums required plus optional files, excluding excluded entries. Do not count already verified reusable files as new network transfer; record them in the plan with their verification reference and subtract them explicitly from the remaining network budget, not from artifact-size totals.
5. Maximum planned transfer plus a disclosed allowance for resolvers/dependencies fits `network_cap_bytes`; `estimated_working_storage_bytes` fits `working_storage_cap_bytes` and available storage. Artifact totals are not the same as expanded working storage. Recheck cumulative network/disk use before newly resolved optional downloads.
6. Every included file has valid expected integrity; any runtime policy/build is compatible with detected hardware, model, tools and approved accelerator paths. Optional does not mean unverified permission to execute.
7. Download verification uses the exact referenced manifest. Its per-file IDs resolve to included artifacts and its local paths match their approved destinations. `verified` requires observed size equality and successful digest/source/signature/lock verification by the recorded method. A failed result blocks loading/execution. A cached file needs verification too.
8. Cross-check the plan's engine and accelerator rows before presenting it. Each included engine must be covered by a runtime policy and a specific runtime artifact or documented installed-build reuse. Link every trial to the weights and companions it needs. An embedded accelerator references the existing weight ID; it does not cover an external drafter or a different engine. Excluded and unresolved routes add no authorized files or transfer cost; shared files count once.

Keep the human plan short but explicit about selected precision, choices, caps, update policy, changes and tests. The machine-readable manifest carries exact facts; it does not hide a material trade-off from the user.
