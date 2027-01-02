# Manifest Portability Policy

This policy defines how the workspace should remain recoverable when local directories, drive letters, or platform projection roots change.

## Machine deployment

The tracked manifest describes root names and relative links. Before the first
Workspace command, copy `workspace.local.yaml.template` to an external JSON file
and replace every placeholder with an absolute path. Use UTF-8 JSON for portable
standalone clients. Point each checkout at that file with an ignored
`workspace.local.yaml` containing just `{"machine_file": "/absolute/path/to/instance.json"}`.
A direct JSON object using the template fields is also supported. The file is
trusted local configuration. Keep it private and back it up separately. Only path
fields may be supplied. A missing or unresolved deployment stops runtime loading.
Use `source_of_truth` for the canonical development checkout, including when a
review worktree shares that deployment. Independent clones need their own files.

Use `scripts.workspace.manifest_loader.load_manifest` for the full runtime view
or `scripts.workspace.local_config.load_machine_manifest` for early startup.
Use `apply_local_overrides=False` only for framework inspection or export.
The loader expands `@platform/`, `@platform-parent/` and `@workspace/` links.
The projection compiler writes relative links and skill compatibility paths
are derived from the first exposure. Verify a move with
`python -m scripts.workspace.projection_compiler --check-parity` and the checks
below. Changing paths alone does not move files, recreate links or grant access.

## Prefer Workspace-Relative Internal Paths

Workspace-internal source paths should be workspace-relative whenever possible:

- `shared.source_path`
- `packages[].source_path`
- `packages[].runtime_path`
- `packages[].engineering_path`
- `packages[].shared_path`
- `packages[].reports_path`
- `packages[].protocol_manifest`
- `skills[].source_path` in the manifest loader's runtime view
- `skills[].package_id` in the manifest loader's runtime view
- `skills[].protocol_dependencies` in the manifest loader's runtime view
- `skills[].exposures[].projection_id` in the manifest loader's runtime view
- `projections[].target_path`
- `protocols[].path`
- required and optional skill file paths

This keeps source layout portable even when the workspace root changes.

## Bootstrap Discovery

`workspace.source_of_truth` should be explainable by bounded bootstrap discovery. Tools should find `workspace_manifest.yaml` by walking upward from a provided start directory with a maximum parent depth, not by scanning an entire drive.

Use:

```powershell
python -m scripts.workspace.bootstrap_workspace
```

## Projection Paths Are Deployment Data

Projection paths are local deployment compatibility surfaces for active platforms such as Codex, Claude Code, Hermes, and Antigravity. They are not portable source layout. A moved workspace may require intentionally updating projection roots and recreating links after review.

`skills[].platform` and `skills[].projection_path` are compatibility aliases for the first exposure during the manifest 1.x migration. Runtime `skills[]` is the aggregated view from `scripts.workspace.manifest_loader`; source records live in owner-local catalogs. New readers should prefer `skills[].exposures[]` and resolve paths through `projections[]`.

## Protocol Resolution

Resolve workspace governance through:

```text
workspace_manifest.yaml -> shared.source_path
```

Resolve domain protocols through:

```text
manifest loader -> skills[].package_id
workspace_manifest.yaml -> packages[].shared_path
workspace_manifest.yaml -> packages[].protocol_manifest
```

Prefer workspace-relative protocol paths. Platform projections are discovery
surfaces, not replacement protocol sources.

## Migration Checks

Before migrating directories, run:

```powershell
python -m scripts.workspace.bootstrap_workspace
python -m scripts.validation.validate_manifest
python -m scripts.workspace.migration_dry_run --scenario root-rename --new-root <new-workspace-root>
python -m scripts.validation.validate_protocols
powershell -ExecutionPolicy Bypass -File scripts\validation\check_links.ps1
```

## Manifest Maintenance

The manifest is the source of truth, but it is not a magic file that never
changes. If the workspace root, package paths, shared roots, or platform roots
intentionally move, change the owning framework or deployment file and rerun validation.

Reports may contain old paths as snapshots. If reports conflict with the manifest, trust the manifest and regenerate reports.

Source moves must also follow `shared/operations/session_continuity_policy.md`. Session
stores stay outside the Git tree, and old working-directory values may remain as
historical metadata when project identity is unchanged.

## Classified path observations

Report path matches retain their file, token and classification reason. Manifest
roots and owner catalogs explain deployment locations; catalog internal source
paths still need review. Historical TASK/PLAN records, ledgers, migration maps,
report snapshots and engineering evidence retain the paths actually observed.
Test fixtures and exact replacement/leak-detection signatures are not production
defaults. Signature files do not exempt unrelated runtime assignments. Unexplained
active source or current-memory references remain review items. Classification
never grants write authority or permission to migrate a path.

Agent projections declare `kind: agent` and nonempty `required_files`. Validation
requires each entrypoint to exist inside its target under the Workspace `agents/`
source root. Unknown kinds, missing files and escaping paths fail validation;
unreferenced skill projections continue to warn.
