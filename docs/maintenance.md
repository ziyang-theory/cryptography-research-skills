# Maintenance

[Introduction and installation](../README.md)

```text
README.md                         Introduction and quick installation
LICENSE                           MIT license and copyright notice
CITATION.cff                      Optional academic citation metadata
docs/skills.md                    Skill catalog and selection guide
docs/installation.md              Agent compatibility and installation options
docs/maintenance.md               Repository layout and validation
research/                         Four skills for clarifying ideas and reasoning
writing/                          Six manuscript and presentation skills
implementation/                   Three protocol, benchmark, and artifact skills
collections.json                  Collection membership
scripts/install.py                Selective installation for Codex or Claude Code
tests/test_install.py              Isolated installer regression tests
submission/                       Plugin release inputs and review fixtures
scripts/build_plugin.py            Reproducible skills-only plugin packaging
tests/test_build_plugin.py         Plugin packaging regression tests
.claude-plugin/                   Claude plugin manifest and marketplace catalog
scripts/sync_claude_plugin.py      Derive Claude metadata from release inputs
tests/test_sync_claude_plugin.py   Claude metadata and discovery regression tests
docs/claude-publishing.md          Claude release and directory submission guide
requirements-dev.txt              Packaging/test development dependencies
```

Each skill has a self-contained `SKILL.md`, optional task-specific `references/`, and optional `agents/openai.yaml`. The three collections are installation groups, not additional skills. Installation defaults to Research. Keep each skill in one collection according to its main deliverable; companion skills can belong to another collection without becoming mandatory dependencies.

## Keep the collection small

Organize by the requested deliverable, as in the [catalog](skills.md). The common thread is a claim, its supporting evidence, and the scope of the conclusion. Keep proof validity, protocol correspondence, measurements, and publication checks distinct.

- Put the minimal usable workflow in `SKILL.md`. Load references for a concrete uncertainty or task mode, not for every invocation.
- Give each rule one home within a skill. Keep only essential safeguards in the entrypoint; do not repeat the same checklist in its references.
- Add a reference only for substantial reusable detail. A new example normally belongs in an existing reference, and a past failure does not automatically justify a universal rule.
- Keep paper-specific examples and source notes optional. Preserve their versions and verification limits; do not turn examples into defaults for other constructions.
- Recommend another skill only for a separate part of the user's task. An individual installation must remain usable without sibling folders or a shared mandatory guide.
- Match effort to scope: a sentence edit needs no full research ledger, and a preferred proof style is not a validity condition. For new simulation proofs, prefer a simulator followed by meaningful hybrids; preserve direct arguments and existing organization when appropriate.

Change existing guidance before adding a new skill. A new skill needs a distinct deliverable and a trigger that does not compete with an existing one. Keep generic agent instructions, private conversation exports, local provenance reports, and backups out of this collection.

## Validate changes

Install the development dependencies in your Python environment, then run the tests:

```sh
python3 -m pip install -r requirements-dev.txt
python3 scripts/sync_claude_plugin.py --check
python3 -m unittest discover -s tests -v
```

PyYAML is required only by packaging preflight and its tests; version 6.0.3 was tested. Standalone installation and the distributed skills do not require it. The installer tests can still run with the standard library alone using `python3 -m unittest discover -s tests -p test_install.py -v`.

The tests isolate personal directories in temporary homes and check selection, shared targets, repeated installation, dry-run, and conflict protection. Packaging preflight safely parses skill frontmatter and optional `agents/openai.yaml`, checks required strings and known interface field types, and resolves icon paths to packaged files. These are local structural checks, not complete host-schema validation. Also check whether every reference is reachable and each skill works when copied alone. Run `git diff --check` and inspect the diff against the working state that preceded the edit.

For substantive routing or workflow changes, try representative requests with an independent reviewer. Include a narrow task that should stay narrow and a technical case whose safeguards must survive. These checks provide behavioral evidence, not proof of response quality across all tasks.

For the OpenAI plugin release layout, metadata, review cases, and build commands, see the [submission guide](../submission/README.md). The package builder copies the selected source skills into a generated `skills/` directory without changing standalone installation. Keep behavioral test observations separate from expected outcomes and from package validation results.

For Claude releases, update the portable identity/version in `submission/plugin.json`, run `python3 scripts/sync_claude_plugin.py`, and commit the generated `.claude-plugin/` files. Run Claude's own validator and a marketplace installation as described in [Claude publishing](claude-publishing.md). The Claude manifest loads the three source collections directly; do not add duplicate skill trees. The OpenAI ZIP build remains independent of these Claude metadata files.
