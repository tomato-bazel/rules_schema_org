# Changelog

All notable changes to rules_schema_org. The format is loosely
[Keep a Changelog](https://keepachangelog.com/) — version headers
mirror the published bazel-registry entries.

## 0.0.4 — builds on a new machine again

- The vocabulary is pinned to schema.org 30.0 again. `version/latest` had moved
  on, so the checksum no longer matched. 0.0.3 only builds where the old file is
  still in a cache.

## 0.0.3 — build against the declared versions

- Removed the development overrides of rules_rdf and rules_jena, and raised
  both to versions that build: rules_rdf 0.4.0 and rules_jena 0.3.2. 0.0.1 did
  not build as published.

## 0.0.2 — pin schema.org 30.0

- The vocabulary comes from the fixed `version/30.0` address instead of
  `version/latest`. The next version, 0.0.3, lost this change by accident.

## 0.0.1 — schema.org grounding ontology

- Pins the schema.org current vocabulary by sha256 via rules_rdf's
  `rdf.resource` (`@schemaorg_ttl`).
- `//schemaorg:schemaorg` — the composing `rdf_dataset` (SKOS / DC /
  module pins fold in via `deps`).
- `//schemaorg:schemaorg_manifest` — harvested namespace set (the
  grounding vocabulary) + owl:imports completeness audit.
- `//schemaorg:schemaorg_rdfs` — RDFS-materialized subclass/subproperty
  closure (Apache Jena via rules_jena).
- `//schemaorg:grounding_classes` — the class→superclass grounding
  tuples (5,201 rows) emitted as a build artifact; the type hierarchy
  the NL→BGP parser's SFT is generated from.
- Requires a Java 17 runtime for the Jena backends (pinned in
  `.bazelrc`).
