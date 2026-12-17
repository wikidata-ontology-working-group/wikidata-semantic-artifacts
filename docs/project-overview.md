# Project overview

## Purpose

Clarify what makes a resource an ontology, taxonomy, thesaurus, controlled vocabulary, classification scheme, or data standard, and how these categories overlap. Better classification should help people discover appropriate resources and understand their relationships.

The standalone ontology belongs in `semantic-artifacts`. This repository investigates and tests its relationship to Wikidata.

## Reported problems in Wikidata

The project materials describe classifier/classified confusion, mixed classification dimensions, missing links between related categories, and insufficient separation between an artifact and its documents, versions, formats, software, or maintainers. These findings come from bounded queries and dated investigations, not a claim that every current Wikidata path has been checked.

## Proposed model — not yet settled

The presentation separates two dimensions:

- Formality: informal natural-language resources versus formal resources.
- Level: language, semantic artifact, and data. These levels express dependencies rather than class orders.

The proposed semantic-artifact category groups knowledge organization resources, conceptual structures, and constraint schemas. Formal languages and structured knowledge sources occupy neighboring levels. Software such as inference engines is associated infrastructure.

The draft treats “standard” as a status and distinguishes an artifact from its versions, files, specifications, and maintainer. A knowledge representation system is proposed as a composite of language, conceptual structure, knowledge source, and inference engine, rather than a single artifact.

## Decisions still needed

- Are formal and informal resources genuinely disjoint, and what criteria make that testable?
- How should hybrid resources such as AGROVOC and Wikidata be represented?
- Where do exchange schemas such as MARC and XML Schema belong?
- Which proposed relations already have suitable Wikidata properties?
- How should lightweight and axiomatized ontologies be distinguished?
- What scope of supporting classes and instance data is needed to test consequences?
- Which checks are blocking, and which only report inherited problems?

## Next steps

1. Agree on a small, explicit draft model and representative examples.
2. Establish dated baselines and import the existing scripts, queries, and selection definitions after review.
3. Test proposed changes in the sandbox and record both intended and unexpected consequences.
4. Discuss proposals with the broader WikiProject and affected editors.
5. Apply agreed Wikidata changes incrementally, observing results before expanding scope.

No documentation here authorizes automatic edits to Wikidata.
