# Changelog

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `v0.1.0` tag is a baseline, not a release: it marks where versioning starts so the first real release is `0.2.0` rather than `1.0.0`. The schema stays below 1.0.0 until its shape settles, so a breaking change bumps the minor version. See [CONTRIBUTING.md](CONTRIBUTING.md#releasing-maintainers).

## [Unreleased]

### Fixed

- **The shell lint runs the runner image's shellcheck instead of downloading one.**

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.73.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.71.0...v0.73.0), which mends the failing daily sync and brings the new website style.**
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.75.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.73.0...v0.75.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/justfile`, `website/assets/css/site.css`, `website/assets/js/site.js`, `website/content/browse/_content.gotmpl`, `website/hugo.toml`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/pager.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/browse/section.html`, `website/layouts/home.html`, `website/layouts/home.llms.txt`, `website/pyproject.toml`, `website/scripts/prepare.sh`, `website/scripts/vendor.sh`, `website/uv.lock`, `.github/workflows/knowledge-website.yaml`, `website/assets/js/browse-worker.js`, `website/assets/js/browse.js`, `website/layouts/_partials/browse-classes.html`, `website/layouts/_partials/browse-named.html`, `website/layouts/_partials/quick-start.html`, `website/layouts/browse/page.html` and `website/scripts/data-db.py` here.
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.76.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.75.0...v0.76.0).** The release changed `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-sync.sh`, `website/.gitignore`, `website/hugo.toml`, `website/layouts/_markup/render-codeblock-mermaid.html`, `website/layouts/_partials/vendor.html`, `website/scripts/build.sh`, `website/scripts/prepare.sh`, `website/scripts/vendor.sh` and `.github/workflows/knowledge-website.yaml` here.
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.77.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.76.0...v0.77.0).** The release changed `.github/workflows/knowledge-librarian.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-preflight.sh` and `.lokf/scripts/knowledge-sync.sh` here. The sync also wrote the template over a local edit of `.github/workflows/knowledge-website.yaml`.

## [0.11.7] - 2026-11-30

### Fixed

- **An upstream-watch report too long for an issue is cut below GitHub's limit, and the whole report goes on the run's summary page.**

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.71.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.70.3...v0.71.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-sync.sh`, `website/pyproject.toml`, `website/uv.lock` and `.github/workflows/knowledge-website.yaml` here.

## [0.11.6] - 2026-11-19

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.70.3](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.70.1...v0.70.3).** The release changed `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md` and `.lokf/scripts/knowledge-sync.sh` here. The sync also wrote the template over a local edit of `.github/workflows/knowledge-release.yaml` and `.github/workflows/knowledge-sync.yaml`.

## [0.11.5] - 2026-11-19

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.70.1](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.69.2...v0.70.1).** The release changed `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh` and `.lokf/m365/ktl-docent-m365.md` here.

## [0.11.4] - 2026-11-19

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.69.2](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.66.0...v0.69.2).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-provenance.sh`, `.lokf/scripts/knowledge-feedback.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/m365/ktl-docent-m365.md`, `.lokf/justfile`, `website/assets/css/site.css`, `website/assets/js/graph.js`, `website/assets/js/site.js`, `website/content/_content.gotmpl`, `website/content/knowledge/_content.gotmpl`, `website/.gitignore`, `website/hugo.toml`, `website/layouts/_markup/render-blockquote.html`, `website/layouts/_markup/render-codeblock-mermaid.html`, `website/layouts/_markup/render-heading.html`, `website/layouts/_markup/render-link.html`, `website/layouts/_partials/gendoc.html`, `website/layouts/_partials/heroes.html`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/markdown-file.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/route.html`, `website/layouts/_partials/schema-file.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/tools.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/health.html`, `website/layouts/home.badge.json`, `website/layouts/home.llms.txt`, `website/layouts/page.atom.xml`, `website/layouts/page.html`, `website/layouts/schema/section.html`, `website/pyproject.toml`, `website/scripts/build.sh`, `website/scripts/clean-html.py`, `website/scripts/prepare.sh`, `website/uv.lock`, `.github/workflows/knowledge-website.yaml`, `website/layouts/_partials/own.html`, `website/layouts/_partials/spec.html`, `website/scripts/check-svg.py`, `website/scripts/lokf-export.py`, `website/scripts/site-values.py`, `website/scripts/uv-env.sh` and `website/scripts/vendor.sh` here.

## [0.11.3] - 2026-11-16

### Fixed

- **Each GitHub release carries its changelog section as its body**: semantic-release asks for the notes again after the changelog commit, and `changelog-release.mjs notes` now answers with the promoted section instead of the empty Unreleased one.

## [0.11.2] - 2026-11-15

### Changed

- **The release tools are in `.release/`**, outside `.github/`, where Dependabot's pull requests for them were refused.

## [0.11.1] - 2026-11-15

### Added

- **`scorecard.yml` publishes this repository's OpenSSF Scorecard.**
- **The README shows the CI, licence, OpenSSF Scorecard and KTL scorecard badges.**
- **`codeql.yml` scans the Python, the JavaScript and the workflows with CodeQL.**

### Changed

- **The knowledge website is built with Hugo from the ktl-website templates**, set by `website/site.toml`, in place of the Astro site.
- **The release job installs semantic-release with `npm ci` from `.github/release/package-lock.json`**, which pins every package it pulls in by hash.
- **The project requires Python 3.11 or later**, since Python 3.10's support ended in October 2026.

### Security

- **The sidecar copies are at Knowledge Trust Ladder [v0.66.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/v0.66.0/CHANGELOG.md), and `.lokf/pyproject.toml` pins `ktl==0.66.0`**, which the librarian installs its skill from.

## [0.11.0] - 2026-11-07

### Added

- **The schema as RDF Turtle and the merged schema**, in `project/rdf/` and `project/linkml/`, from `just gen-rdf` and `just gen-merged-schema`.

### Changed

- **The bundle's schema files sit in `.lokf/schema/`**: `lokf.yaml` and the `lokf adapt` copy `slsa.yaml`, as KTL v0.62.0 lays them out.

## [0.10.1] - 2026-11-02

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.60.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.59.0...v0.60.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/.gitignore`, `.lokf/justfile`, `website/scripts/config.mjs`, `website/scripts/sync.mjs` and `.github/workflows/knowledge-website.yaml` here.

## [0.10.0] - 2026-11-01

### Added

- **EARL outcomes and more SPDX Build mappings.** The VSA results `PASSED` and `FAILED` mean W3C EARL 1.0's `passed` and `failed`. Internal parameters are close to SPDX's `environment`, and the external parameters and resolved dependencies relate to SPDX's `configSource` fields, as SLSA's table for migrating from 0.2 places them; the build platform relates to SPDX's `Tool`.

### Fixed

- **The Pydantic model imports.** The vendored in-toto core is lmodel/in-toto v0.2.1's, whose two URI types no longer set `base: URI`, which `gen-pydantic` wrote as an annotation it never imported.

## [0.9.0] - 2026-11-01

### Added

- **Mappings to SLSA's predicate type URIs, SPDX 3.0.1, DOAP and PROV-O.** The two predicate classes map exactly to their predicate types; the build provenance's fields map closely to SPDX's Build profile, and packages, parties and repositories to SPDX, PROV-O and DOAP terms, by the project's own comparison.
- **The attestation's JSON keys as aliases**, such as `buildType` on `build_type` and `timeVerified` on `time_verified`; tests check each against SLSA's provenance format and VSA schema.
- **Disjoint classes for the ontology:** a predicate is of one kind only, and no named reference is both a branch and a tag. Each module also gains `in_language` and `keywords`.

### Changed

- **The vendored in-toto core is lmodel/in-toto v0.2.0's**, which adds SPDX 3.0.1 and DCAT mappings, in-toto's JSON names as aliases and disjoint predicate kinds; nothing in it is renamed or narrowed.

## [0.8.0] - 2026-10-30

### Changed

- **The in-toto layer comes from lmodel/in-toto's core module at v0.1.0**, vendored at `src/slsa/schema/in_toto/in_toto_core.yaml`, and the schema's own copy is gone. The class names stay, and the six classes and their keys take in-toto's IRIs; `media_type` and `algorithm` take the IRIs LOKF gives them.
- **`SlsaPredicate` extends in-toto's `InTotoPredicate`.** A statement keeps its `predicate` key, which the adapt copy calls `slsa_predicate`, because LOKF's `predicate` is a relation's type.
- **`attestation_storage_uri`, `signing_tool` and `transparency_log_entry` moved to `SlsaStatement`**, a subclass of `InTotoStatement` that `SlsaDocument` holds, since in-toto's statement carries only what its specification defines.
- **`build_type`, `builder_id` and `verifier_id` take in-toto's `in_toto_type_uri`, and `started_on`, `finished_on` and `time_verified` take `in_toto_timestamp`**, the field types the SLSA specification gives them. A timestamp now ends in Z, and a type URI keeps its scheme and host in lowercase.

## [0.7.1] - 2026-10-29

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.59.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.56.2...v0.59.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-apply.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/m365/ktl-docent-m365.md`, `website/package-lock.json`, `website/package.json`, `website/scripts/config.mjs` and `.github/workflows/knowledge-website.yaml` here.

## [0.7.0] - 2026-10-28

### Added

- **The documentation site's home page has a Schema button, which opens the schema's pages.**
- **The build checks that `.lokf/slsa.yaml` matches the schema and `.lokf/lokf.yaml`.**
- **The README says what the schema models, what shaped it and what it maps to.**

### Changed

- **The knowledge bundle needs lokf 0.9.0, and `.lokf/slsa.yaml`, the release's schema asset, is regenerated by its released `adapt`.** The slot `revision` is `slsa_revision` in the copy, with its IRI unchanged, because LOKF 0.9.0 defines `revision`; a host concept that writes `revision` for an SLSA source revision renames the key.

## [0.6.0] - 2026-10-27

### Added

- **The digest set names every algorithm in-toto defines, and `additional_digests` holds any other, such as an SCS's own `svn_revision_id`.** A resource descriptor can also carry its `content`, base64-encoded, and `SlsaDocument` holds `control_planes`, the one class its root could not reach.
- **`verified_levels` and the dependency counts take an issuer's own results beside SLSA's, through the `slsa_result_value` type.** An issuer's own result is printable ASCII and never starts with `SLSA_`, in any letter case.
- **`docs/index.md` says what each validator checks, and a test keeps the rules the schema states twice in step.**

### Changed

- **Validation enforces the in-toto and SLSA rules the descriptions stated, and data that breaks them no longer validates.** A descriptor needs a URI, a digest or its content, a digest set at least one digest, each statement subject and input attestation a digest, a VSA's policy a URI, and build provenance its `external_parameters`; a null value counts as absent.
- **A required list may not be empty, and a digest has its algorithm's length.** `dir_hash` takes 64 hexadecimal digits, and a SHAKE or BLAKE2 digest at least 32 bytes.

### Deprecated

- **`organization_properties`: its `ORG_SOURCE_` values go in `verified_levels`, where the attestation's JSON puts them.**

### Fixed

- **Descriptions and comments match the v1.2 specification and the adoption study.** Hermetic builds are not a Build L3 aim, an automated review is not two-party review, the storage comment names SLSA's preferred places, and the study's claims and sub-theme names follow the paper.
- **`project/java/` drops the 23 classes left over from the names used before 0.4.0.**
- **The README's KTL section gives the right reason the copy renames no key.**
- **codespell and typos accept `gost` and `intoto`, and skip the KTL scripts and `website/package-lock.json`.**

## [0.5.3] - 2026-10-27

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.56.2](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.56.1...v0.56.2).** The release changed `.lokf/.gitignore` here.

## [0.5.2] - 2026-10-26

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.56.1](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.55.2...v0.56.1).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-sync.sh`, `website/astro.config.mjs`, `website/scripts/check-links.mjs`, `website/scripts/config.mjs`, `website/scripts/markdown-ktl.mjs`, `website/scripts/raw-html.mjs`, `website/scripts/routes.mjs`, `website/scripts/sync.mjs`, `website/src/components/ConceptCard.astro`, `website/src/components/ConceptPreviews.astro`, `website/src/components/KnowledgeGraph.astro`, `website/src/components/Mermaid.astro`, `website/src/components/Neighbourhood.astro`, `website/src/components/TrustChart.astro`, `website/src/content.config.ts`, `website/src/pages/og/[...route].ts`, `website/src/styles/catalogue.css` and `.github/workflows/knowledge-website.yaml` here.

## [0.5.1] - 2026-10-26

### Fixed

- **The old mkdocs addresses still reach their pages once the website is at Knowledge Trust Ladder v0.56.0.** `site.config.mjs` names them in `REDIRECTS` and keeps `docs/templates-linkml/` off the site with `DOCS.exclude`, since v0.56.0 no longer reads `MKDOCS`. The two schema files and the whitepaper are linked on GitHub, not served by the site.

## [0.5.0] - 2026-10-24

### Changed

- **The knowledge site replaces the mkdocs site at the same address.** It is built from `website/` by the Knowledge website workflow, and the old `/elements/` pages redirect to `/schema/`.

## [0.4.0] - 2026-10-24

### Changed

- **The schema is rebuilt to LinkML conventions, and every data key changes.** Classes carry a prefix (`InTotoStatement`, `SlsaPackage`), and slots are snake_case attributes of their class. A statement nests its predicate as in-toto does, build parameters and component versions are lists of named values, references between classes go through identifiers, and the paper's citations move from descriptions into comments. Data written for the old schema does not validate.
- **The schema is modular.** `slsa_core` and one module per track or predicate sit under `slsa.yaml`, so an importer can take one module; `docs/schema/slsa.yaml` stays the merged file.
- **`.lokf/slsa.yaml` is regenerated**, and `just lokf-adapt` and `just lokf-adapt-check` write and check it. The README lists the classes a concept may use as its `type`.
- **The specification copy is exactly `docs/spec/draft/` at tag `v1.2`**: `build-requirements.md` is upstream's text again, and three pages that were not in that tree are gone.

### Removed

- **`Builder`** is folded into `SlsaBuildPlatform`, which the specification calls the same thing; **`versionTag`** goes with it. **`SlsaDocument.verifier`** and the other provenance fields on the root go too; the root holds attestations and entities.

## [0.3.1] - 2026-10-23

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.55.2](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/600b61b91446922d12453cfbcc843a6ab86c8fd5...v0.55.2).** The release changed `.lokf/scripts/knowledge-preflight.sh` and `.lokf/scripts/knowledge-sync.sh` here.

## [0.3.0] - 2026-10-23

### Added

- **The knowledge bundle's domain schema is the SLSA schema.** `.lokf/slsa.yaml` is the copy `lokf adapt` wrote from `src/slsa/schema/slsa.yaml`, and `.lokf/justfile` validates the bundle against it, so a concept may name one of ten SLSA classes as its `type`.
- **A Knowledge Trust Ladder (KTL) section in the README** lists those classes for the plugins' *Known LOKF types* setting and the SLSA keys the copy renames.

## [0.2.0] - 2026-10-22

### Added

- **Governance files.** `AI_COVENANT.md`, `SECURITY.md`, `NOTICE`, this changelog, and issue and pull request templates.
- **Attribution for the SLSA specification copy and the Secure Software Factory whitepaper**, in the README and `NOTICE`, as their licenses ask.
- **`lint-and-docs.yaml`**: ShellCheck, actionlint, word budgets, markdownlint, link checks and codespell.
- **`upstream-watch.yaml`**: a weekly check that `src/slsa/schema/spec/` still matches SLSA's tag `v1.2` and that no newer version is tagged.
- **Releases through semantic-release**, from this changelog, dispatching the PyPI upload and the knowledge bundle zip behind repository variables.

### Changed

- **The distribution is `slsa-linkml`**; the import package stays `slsa`. PyPI publishing is off until `PYPI_RELEASE_ENABLED` is `true`.
- **`just lint` reports errors only**, as CI now runs it; the schema has no lint errors and 85 warnings.
- **`docs/schema/slsa.yaml` is regenerated** from the current schema; it still carried the description from before the last schema change.

### Security

- **Every workflow pins its actions to commit SHAs**, runs harden-runner in audit mode, and declares `permissions: {}` at the top; Dependabot groups the action and dependency updates.
