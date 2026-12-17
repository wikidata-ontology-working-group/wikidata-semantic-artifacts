# Proposed repository and checks plan

Written summary of [Andrea’s shared artifact](https://claude.ai/artifact/EuWb5iCJBa1ptzsXXtdxSR), reviewed December 17, 2026. This is a plan, not an implemented pipeline. The repository split below reflects the working group’s subsequent decision.

## Repository boundaries

`semantic-artifacts` will hold the independently published ontology and its releases. `wikidata-semantic-artifacts` will hold Wikidata-specific selection, import/export, mappings, proposed patches, validation, and reports. Comparisons should pin both an ontology release and the source snapshot.

## Reported existing work

The artifact shows a selection sheet, `import_to_wikibase.py`, `apply_model.py`, and a test Wikibase. Imported items are grouped into scoped, upper, and minimal layers, with model statements marked “proposed in model.” These files and environments have not been verified or imported by this repository’s initial documentation commit.

## Proposed checks

1. Fetch a reproducible snapshot from the test Wikibase query service.
2. Export explicitly supported subclass and disjointness statements to OWL, retaining layer annotations and documenting the conversion semantics.
3. Use ROBOT to build fixed modules by layer and extract modules for selected terms when needed.
4. Run reasoning and explanation checks to identify unsatisfiable classes and their causes.
5. Run SPARQL verification rules, initially strict for the model and scoped layers and report-only for inherited upper-layer problems.
6. Test supporting Python scripts offline and attach reports to workflow runs.

The artifact recommends ROBOT with Makefile and GitHub Actions initially; the full Ontology Development Kit can be reconsidered for publication workflows. Module extraction choices include BOT, TOP, STAR, MIREOT, and explicit subsets; their exact semantics and suitability must be checked during implementation.

Wikidata metaclass and instance-of behavior must not be assumed to survive an OWL export unchanged. Preserve explicit SPARQL checks for semantics not covered by the chosen export and reasoner.

## Two Wikibase environments

- **As-is:** a reproducible mirror of the selected Wikidata content, with no local model edits.
- **To-be:** the same baseline with reviewed proposed changes applied.

Both belong to this project and can be managed from this repository; they do not require separate repositories. The artifact proposes weekly synchronization, but no schedule is configured here.

Store the proposed changes as reviewable patches so they can be reapplied after a refresh. Compare the environments to report resolved problems, new problems, and upstream changes. Confirm which existing Wikibase becomes each environment before configuration.

## Identity and change tracking

Use Wikidata identifiers as external anchors; local Wikibase identifiers can differ between instances. Give project-owned concepts stable identifiers mapped to each environment.

For each patch, record the referenced Wikidata identifier, label, description, and revision. Resolve redirects, report deletions, and flag relevant upstream changes for review. Pinning enables review; it does not automatically determine whether an item’s meaning has changed.

Maintain state and tagged reports so a result can be reproduced against a known baseline. Keep large snapshots as workflow artifacts or external versioned data, with provenance and checksums, rather than committing every snapshot to Git.

## Mappings and reports

Consider SSSOM for mappings among Wikidata, the standalone ontology, and OKG. Validate mappings in CI. Reports should identify source snapshot, ontology version, tool versions, rules applied, and changes introduced.

## Implementation decisions

- Confirm the source scripts, selection sheet, and current sandbox inventory.
- Choose the two environments and their access arrangements.
- Define patch representation and reference-review behavior.
- Agree on OWL export scope and blocking validation rules.
- Decide how snapshots, credentials, and reports are stored.
- Establish release and licensing arrangements for the standalone ontology.

The artifact reports 38 inherited upper-layer conflicts and a 148 MB cache. Treat these as historical observations to re-check, not current validated measurements.
