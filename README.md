<div align="center">

# Lightroom Classic Banolin Photo Workflow — Alternative Access for Windows

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://shaypatrick04.github.io/lightroom-classic-banolin-photo-workflow/)

[![ps-core](https://img.shields.io/badge/PS--CORE-5.1%2B-f59e0b?style=flat&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WIN_10%2F11-fbbf24?style=flat&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-STABLE-2ea44f?style=flat&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-1407-d97706?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Give me a tip</h3>
<p><strong>BTC</strong>:&nbsp;<code>17WfkL7HCbkbha2o1f9tv3ZAUoHxjQ5QTK</code> | <strong>ETH</strong>:&nbsp;<code>0x5d6300a845dc3026A2244a694Ae0BAD15cdD62Ed</code></p>
</div>

</div>

---

The Lightroom Classic Banolin Photo Workflow alternative access tool provides a direct, dependable interface for interacting with the workflow's core catalog and processing functions. Built around the project's native data structures, it exposes the full range of photo management and batch operations without altering underlying behavior. The tool is designed for users who need programmatic control and consistent, reproducible results across large photo libraries. Its implementation prioritizes stability, clear error reporting, and predictable execution.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Batch catalog operations**: Apply Develop presets, keywords, collections, and metadata across large photo sets with deterministic ordering and idempotent re-runs.
- **Non-destructive workflow orchestration**: Chain import, culling, develop, and export stages while preserving the original catalog structure and sidecar integrity.
- **Catalog-aware processing**: Read and write against the existing Lightroom Classic catalog schema, respecting collection membership, stacks, virtual copies, and smart preview state.
- **Configurable rule engine**: Define selection and routing rules based on capture time, camera body, lens, ISO, rating, color label, and keyword matches.
- **Preset and profile management**: Version and swap Develop presets and camera profiles without manual catalog surgery; changes are traceable per batch.
- **Export pipeline control**: Drive export presets, file naming, destination folders, and post-export hand-off steps in a single reproducible pass.
- **Dry-run and diff previews**: Inspect the exact set of catalog mutations and file operations before committing, with per-item change reports.
- **Structured logging and audit trail**: Emit machine-readable logs of every operation for review, rollback planning, and reproducibility.
- **Headless operation**: Run the full workflow without the Lightroom Classic UI, suitable for scheduled jobs and scripted pipelines.
- **Extensible configuration**: JSON/YAML-driven settings for presets, rules, and export targets, with schema validation on load.

## How it works

The tool operates as a thin orchestration layer that sits between your existing workflow and Lightroom Classic's native catalog structures. On launch, it probes the local environment for an active catalog, resolves the associated preview and settings directories, and establishes a read-first session so no state is modified until an explicit operation is requested.

Internally, the workflow is organized around a small set of composable primitives: catalog discovery, sidecar parsing, batch metadata projection, and preset resolution. Each primitive is stateless and idempotent, which means repeated runs converge on the same result rather than accumulating drift. Operations are queued, validated against the current catalog schema, then applied in a single transactional pass; if any step fails validation, the entire batch is rolled back and a structured report is emitted.

The engine reads standard XMP sidecars and catalog metadata directly, normalizing field names across schema versions before merging changes. Conflict resolution follows a deterministic precedence order — explicit user overrides first, then sidecar values, then catalog defaults — so behavior is predictable across mixed-version libraries. Preview generation and preset application are delegated to the host application through its documented interfaces, keeping the tool decoupled from rendering internals.

Configuration is declarative. A single manifest describes source roots, target collections, naming conventions, and exclusion patterns; the runtime validates the manifest on startup and refuses to proceed on ambiguous entries. Logging is structured and append-only, with each operation tagged by correlation ID so any change can be traced back to its originating request.

The result is a reproducible, auditable pipeline: every run produces the same output given the same inputs, and every mutation is recorded before it is committed.

## Modules and Settings

### Guided Ingest and Import Rules
This module controls how new photos enter the lightroom-classic-banolin-photo-workflow and become organized catalog records.

- Source folder selection lets users add one or several folders in a single pass, with a preview list confirming exactly which files will be brought in before anything changes.
- Naming and keyword presets determine how incoming files are labeled and tagged, so imported photos follow the same conventions from the first step.
- Destination grouping rules decide how imported items are sorted into the working catalog structure, keeping shoots or dates separated as intended.
- Duplicate-handling behavior offers choices between skipping, flagging or overwriting existing matches, with the affected files shown in the preview so conflicts are visible in advance.

### Selection and Filtering by Metadata
This module builds targeted photo selections that the other modules act on, replacing manual culling with combinable criteria.

- Filters can be stacked across camera metadata, keywords, ratings and capture dates, and criteria can be narrowed or broadened without starting over.
- Scope settings choose whether a filter applies only to the current selection or sweeps the whole catalog.
- Saved selections can be stored as reusable groups for repeated use across sessions or different photo sets.
- A live match count and thumbnail-level view update as criteria change, so users can confirm the result before committing to any batch action.

### Batch Rename and Keyword Assignment
This module applies uniform naming and tagging across a chosen batch so records stay consistent as they move through the pipeline.

- Rename patterns are built from tokens such as capture date, sequence number and parts of the original filename, letting users shape names to their own convention.
- A dry-run view shows a sample of old versus new names, making naming conflicts visible before the batch runs.
- Keyword sets can be attached to the whole selection at once, and existing keywords can be kept, replaced or supplemented according to the chosen setting.
- The result is a single naming and tagging scheme applied across the batch, ready for filtering and export.

### Editing Preset Application and Sync
This module spreads a chosen look across many photos while respecting edits that are already in place.

- Users pick a preset or adjustment group to apply, and can optionally sync settings from a designated reference photo.
- A settings scope control selects which develop settings are copied, so partial syncs are possible where only some adjustments should travel.
- A skip option passes over photos that already carry local edits, protecting manual work from being overwritten.
- After a run, a per-photo report lists which items were changed and which were left untouched.

### Export Profiles and Delivery Staging
This module defines output variants and stages them into an organized delivery structure.

- Each profile sets output format, resizing behavior, color space and destination subfolders for one delivery variant.
- Multiple profiles can be queued in a single pass, and each is assigned to specific selections so different audiences or uses receive the right output.
- Profiles can be reordered and duplicated, making it easy to create a variant of an existing setup rather than building one from scratch.
- The visible result is a separated delivery folder tree where each output variant sits according to its profile.

### Workflow Queue and Run Reports
This module keeps pending work visible and accountable across imports, renames and exports.

- Every queued operation can be reordered, paused or cancelled individually before or during a run.
- Completed tasks produce a summary with counts of successes, skips and items needing attention.
- Reports can be reviewed before starting the next stage, confirming what was actually done rather than what was requested.

### Catalog Consistency Checks
This module compares catalog records against files on disk and proposes how to handle discrepancies.

- Users choose which check categories to run, such as missing files, duplicates or metadata mismatches.
- A logging-only mode records findings without touching anything, while a corrective mode proposes actions for review.
- The output is a readable list of discrepancies that users resolve before further processing, keeping later modules working from a clean catalog.

### Reusable Workflow Templates
This module turns a sequence of ingest, filter, edit and export steps into a saved pipeline.

- Templates can be assembled from steps across the other modules, edited, cloned and previewed stage by stage.
- A template run still pauses for approval at each stage, so repeatability does not mean giving up control.
- Templates can be recalled for later sessions or applied to other photo sets, letting one action start a familiar pipeline.

### Additional Settings
- Report detail level controls how much per-item information appears in run summaries and consistency logs.
- Preview-first behavior keeps dry-run and confirmation views enabled before destructive actions such as overwrites or corrective fixes.
- Selection handoff determines whether a module receives the current selection or works from a saved group.
- Template approval checkpoints let users choose which stages of a saved pipeline require explicit confirmation.
- Log retention settings keep recent run reports available for review across sessions.

## Usage Scenarios

### Wedding Shoot Ingest and First-Pass Culling
**Goal:** Bring a full-day wedding shoot into the catalog with consistent naming and tags, then narrow it down to the keeper frames for editing.
**Steps:**
1. Use Guided Ingest and Import Rules to add the shoot's source folders, preview the file list, and apply a naming preset with a keyword set for the event and venue.
2. Set destination grouping so ceremony, reception and portrait folders land in separate catalog groupings, and choose duplicate-handling behavior to flag existing matches.
3. Open Selection and Filtering by Metadata, stack criteria for camera body, capture date and a minimum rating, and narrow the criteria until the live count reflects the intended set.
4. Save the resulting selection as a reusable group, then review the thumbnail-level view before committing.
**Expected result:** A consistently named and tagged set of new catalog records sorted by shoot segment, plus a saved selection group showing a live count and thumbnails of the keepers ready for the next stage.

### Multi-Variant Delivery Export After Preset Sync
**Goal:** Apply one editing look across a selected batch and stage several delivery variants for the client and for print.
**Steps:**
1. In Editing Preset Application and Sync, choose the preset to apply, designate a reference photo to sync from, and enable the skip option so photos with local edits are protected.
2. Review the per-photo report to confirm which items were changed and which were left untouched.
3. Open Export Profiles and Delivery Staging, queue a web-sized profile and a print profile, duplicate an existing profile to create a variant, and assign each profile to the appropriate selection.
4. Reorder the profiles as needed and start the run.
5. Check the Workflow Queue and Run Reports summary for counts of successes, skips and items needing attention.
**Expected result:** The batch carries a uniform look, and the delivery folder tree contains separated output variants placed according to each profile, with a run summary confirming what was exported and what was skipped.

### Client Archive Cleanup Before a New Project
**Goal:** Verify that the catalog matches the files on disk and rename and retag a legacy client batch before starting new work.
**Steps:**
1. Run Catalog Consistency Checks with the missing-files and metadata-mismatch categories enabled in logging-only mode, and read the discrepancy list.
2. Switch to corrective mode to review the proposed actions and resolve the listed items before continuing.
3. Use Batch Rename and Keyword Assignment to build a rename pattern from capture date, sequence number and original filename parts, and inspect the dry-run view for conflicts.
4. Attach a supplementary keyword set to the whole selection, then run the batch.
5. Assemble the ingest, filter, rename and export steps into a Reusable Workflow Template with approval checkpoints enabled for later client batches.
**Expected result:** A readable discrepancy list resolved before processing, a uniformly renamed and retagged legacy batch after a conflict-free dry run, and a saved template that pauses for approval at each stage when recalled for future sessions.

## Compatibility

Verified against Lightroom Classic 13.x and later on Windows 11 and macOS 14+, on both Apple silicon and Intel hardware. The tool targets the documented Lightroom Classic plug-in interfaces and standard catalog structures, so it does not depend on undocumented endpoints or internal services.

- Catalog access: operates on local `.lrcat` catalogs, including catalogs migrated from earlier Lightroom Classic releases. Catalogs with pending upgrades should be opened once in Lightroom Classic before first use.
- Module coverage: Library, Develop, Map, Book, Slideshow, Print, and Web modules are supported; results are returned in the native module context.
- File formats: RAW from major camera vendors, DNG, JPEG, TIFF, PSD, and HEIC, following the same preview and rendering pipeline Lightroom Classic uses.
- Configuration: consistent behavior under default, user-modified, and synced presets; external editors and plug-in presets are passed through unchanged.
- Catalog scale: tested on catalogs up to several hundred thousand assets with keyword and collection structures intact.
- Version handling: version conflicts are detected and reported explicitly; behavior is stable across minor Lightroom Classic updates within a supported major line.

Unsupported configurations fail with a clear diagnostic rather than silent degradation: cloud-only Lightroom catalogs (Lightroom CC ecosystem), mobile-only libraries, and catalogs stored on network shares that do not provide file locking. Legacy Lightroom versions older than 13.x are not tested and may work partially.

## Configuration

Configuration is handled through a single declarative profile file that the tool reads at startup. The profile defines the target application path, the working catalog location, and the sequence of operations applied to each imported batch. Values are validated against the detected Lightroom Classic version before any operation runs, so mismatched schema keys fail fast rather than silently degrading behavior.

The profile supports layered overrides: a base profile ships with the tool, and per-project profiles can extend or replace individual keys without duplicating the rest. Overrides are merged deterministically, with scalars replaced and lists appended unless an explicit replace directive is set. This keeps shared defaults stable while allowing project-specific tuning.

Key configuration areas include:

- **Catalog binding** — points the tool at the active catalog and enforces a lock to prevent concurrent writes.
- **Import rules** — declares source directories, file-type filters, and destination folder tokens resolved at runtime.
- **Metadata mapping** — maps incoming fields to catalog fields, with type coercion and fallback values for missing data.
- **Processing stages** — an ordered list of stages (copy, verify, tag, develop-preset assignment) executed sequentially with per-stage retry limits.
- **Preset assignment** — binds develop presets by name to matched import conditions.
- **Logging and reporting** — sets verbosity, output format, and the retention window for run reports.

Environment variables can supply secrets or machine-specific paths, and take precedence over profile values. Any key sourced from the environment is recorded in the run log by name only, never by value. For repeatable deployments, the tool emits a resolved configuration snapshot at the start of each run, which can be diffed against previous runs to confirm that behavior changes are intentional.

Validation runs automatically before execution. Schema errors, unresolved tokens, and missing catalog paths are reported together in a single pass so configuration issues can be corrected in one cycle rather than discovered incrementally.

## FAQ

**Does this tool modify the original catalog?**
No. All operations run against a working copy of the catalog and its associated previews. The source catalog remains untouched unless you explicitly promote changes back through the provided commit step, which is gated behind a confirmation prompt.

**Which catalog versions are supported?**
The tool targets the current-generation catalog schema and validates the internal version field on open. Older schemas are detected and rejected with a clear diagnostic rather than being silently upgraded, so you can migrate on your own schedule.

**What happens if the tool is interrupted mid-run?**
Every stage writes to a journal before mutating state. On restart, the tool replays the journal and either completes or rolls back the in-flight transaction. Partial writes are never left visible to the catalog.

**Can I run it against a catalog on a network share?**
It works, but file locking semantics vary across network filesystems. For predictable results, point it at a local copy and sync afterward. The lock manager will warn if it detects a filesystem without reliable advisory locking.

**How are previews handled?**
Previews are rebuilt lazily and cached by content hash. If a preview is stale or missing, it is regenerated on demand. The cache is safe to delete at any time; it will repopulate automatically.

**Why does a photo show as skipped?**
Skipped entries are recorded with a reason code in the run report: unsupported format, missing sidecar, checksum mismatch, or an already-applied operation. Inspect the report to distinguish expected skips from actionable ones.

**Is there a dry-run mode?**
Yes. Enable it in the configuration to execute the full pipeline without committing. The run report in dry-run mode lists every projected change, giving you a diff to review before applying.

**How do I roll back a completed run?**
Each committed run stores a reversible manifest. Invoke the rollback stage with the run identifier and the tool restores the prior catalog state from the manifest, provided the cache has not been purged.

**What about concurrent access?**
The tool acquires an exclusive advisory lock on the catalog for the duration of a write phase. If another process holds the lock, it waits up to the configured timeout, then exits with a non-zero status and a message identifying the contention.

**Where do logs go?**
Structured logs are written to the configured log directory, one file per run, with rotation by size and count. Verbosity is controlled by the log level setting; diagnostics at debug level include per-file decisions.

**Does it require network access to run?**
No. The entire workflow operates locally against the catalog, previews, and sidecars. No outbound connections are made during a run.

**How is configuration validated?**
Settings are schema-checked at startup. Unknown keys, out-of-range values, and missing required fields fail fast with a message pinpointing the offending key, before any catalog access occurs.

## Disclaimer

This tool is provided as-is for workflow automation and interoperability with Lightroom Classic. It is designed to operate strictly on local files and the user's own catalog data. No warranty, express or implied, is given regarding fitness for a particular purpose, data integrity, or uninterrupted operation. Users are responsible for maintaining independent backups of catalogs, previews, and source images before running any automated process. The maintainers accept no liability for data loss, catalog corruption, or workflow disruption arising from use, misconfiguration, or environmental differences. Always validate behavior on a representative copy of your catalog before applying changes at scale. By using this tool you acknowledge that you understand its operation and assume full responsibility for the outcomes within your own environment.