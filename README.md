# Research Vault Template

A public, Git-native research knowledge vault that is compatible with Obsidian, aware of Zotero ownership, and designed for careful human-and-agent collaboration.

## Quick start

1. Create a private repository from this template. Use [v1.2.0](https://github.com/JerrySkywalker/research-vault-template/releases/tag/v1.2.0) as the stable reference and record the exact source you adopt.
2. Open the clone as an Obsidian vault; only stable baseline settings are tracked.
3. Create a project portal that links to its executable design-lab repository.
4. Record durable assets with logical `asset_ref` values and provenance, not absolute paths.
5. Commit reviewable knowledge changes.

Follow [specialization](docs/SPECIALIZATION.md) to establish the instance identity and review baseline.

## Model

The vault holds cross-project knowledge. Each design-lab repository holds its own executable research state and evidence. Zotero owns bibliographic records and managed attachments. Durable large assets live in `ResearchLibrary`; high-churn execution belongs in a local work area and rebuildable output belongs in a cache. These locations are roles, not a synchronization system.

The portable roles are **source** (reviewable Git notes and template files), **work/build** (disposable processing), **cache** (rebuildable data), **artifact** (retained run evidence and receipts), and **durable asset** (large material kept outside Git). A host chooses its own directories for the latter four roles. Repository-local `generated/`, `cache/`, and `work/` are ignored safety boundaries, not canonical homes. Commit only deliberately reviewed compact evidence and references with provenance; a validator result does not admit scientific evidence.

Use logical durable-asset references rather than machine paths:

```yaml
asset_ref: projects/<project>/<artifact>
```

## Directory roles

- `inbox/` — provisional, bounded capture.
- `concepts/`, `literature/`, `methods/` — canonical cross-project understanding.
- `projects/` — portals and summaries, not duplicated project evidence.
- `terminology/` — reviewed cross-project bilingual canonical terms, not project-local vocabulary.
- `maps/` — human and agent navigation maps.
- `templates/` and `bibliography/` — reusable note material and bibliographic-facing Markdown.

For an exact Project Lab citation and a separately reviewed reusable note, read [project reference guidance](docs/PROJECT_REFERENCES.md).

## Start a note

Copy the smallest matching file from `templates/`, give it a clear descriptive filename, and replace only the relevant placeholders. The templates use a small shared vocabulary (`type`, `status`, `tags`, `projects`) so people and agents can navigate them without a universal ontology. Bibliographic notes retain Zotero-native identifiers; asset references remain logical.

See the [promotion workflow](docs/PROMOTION_WORKFLOW.md) before promoting capture to canonical knowledge, and the [Obsidian conventions](docs/OBSIDIAN.md) before changing vault settings.

See [external integration boundaries](docs/INTEGRATIONS.md) for bibliography identifiers, portable Markdown/Obsidian use, durable asset provenance, and provider-neutral agents.

For cross-project wording, use the [canonical terminology guide](docs/TERMINOLOGY.md) and its [single-note form](templates/term.md). The public template has no real domain term corpus.

For mathematics, use the optional [mathematical knowledge guide](docs/MATHEMATICS.md) and its synthetic worked note. Keep reusable explanations and exact references in the Vault. A Design Lab or external library holds the proof source. Lean and Mathlib are optional for the Vault, including for validation.

## Working with agents

Capture authorized material in `inbox/`, promote it deliberately, and make canonical refactors reviewable Git changes. Keep project code, experiment registers, run histories, and adopted designs in their canonical design-lab repository. Keep Zotero databases, attachment trees, and durable binary assets out of this repository.

The [governance contract](docs/GOVERNANCE.md) defines `CAPTURE`, `ROUTINE_UPDATE`, and `CANONICAL_CHANGE`, the human review gate, evidence and decision boundaries, and ordinary Git handling for concurrent work.

## Template evolution

Generated repositories are independent. Template improvements are versioned at a milestone, reviewed for applicability, then brought into an actual repository through an explicit branch or PR. There is no automatic sync, submodule, subtree, or template remote.

Machine locations may be useful local examples, but are never canonical identities.

See the [ResearchFabric compatibility set](https://github.com/JerrySkywalker/ResearchFabric/blob/main/compatibility/release-set.example.yaml) for the current released template pair.

When creating an instance, replace the template name, description, and any example remotes with the instance identity, then create the concise `TEMPLATE_BASELINE.md` and cumulative `TEMPLATE_UPGRADES.md` described by the lifecycle contract. Keep general operating guidance that remains true for the instance; do not retain template branding as a second identity. Details: [specializing this template](docs/SPECIALIZATION.md) and [reviewing a safe upgrade](docs/UPGRADE.md).

## Validation

Run `python scripts/validate_template.py` before proposing template changes. It uses only the Python standard library and Git to check the public repository shape and documented ignore boundaries; it does not inspect personal data or integrate with external services.

Template source contributors should read [contributing guidance](CONTRIBUTING.md), the [changelog](CHANGELOG.md), and the [maintainer release procedure](docs/RELEASING.md). The source repository runs template checks on Windows and Linux; a generated instance may replace that source-only CI with its own checks.

For a growing vault, keep each canonical note focused, use the documented directories, and keep generated indexes and caches outside Git. Validate a representative synthetic instance before changing layout or indexing conventions.
