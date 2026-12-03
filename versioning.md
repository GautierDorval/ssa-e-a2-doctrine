# Versioning

## Version intent

Versions reflect doctrinal evolution, not performance changes.

Package, component, document and schema versions identify different objects.
The v1.4.0 package does not stabilize the proposed or RFC modules it
contains. CCL remains proposed and SSA-E-R remains RFC until an explicit
component decision supersedes those qualifications.

For an immutable citation, identify the available package release or source
commit, component name and declared component version, file/section, and rule
identifier where one exists. A future archival edition may add its own edition
DOI; no DOI is assigned to this repository here. The associated monograph's DOI
identifies that book, not this source package.

The 41 source-document URLs in the v1.4.0 JSON-LD graph target the v1.4.0 tag
of this repository. They identify the corresponding package files without
changing their stable `@id` values. Historical release links and external
dependencies retain their own explicit version or revision references.
Canonical repository links continue to identify the maintained source.

## Backward compatibility

New versions must not contradict prior definitions without an explicit deprecation note.

## Change discipline

Changes must:
- preserve layer roles
- preserve non-transactional constraints
- preserve authoritative silence rules
- preserve Q-Layer response authorization semantics (no implicit override)

## Optional integrity fingerprints (implementations)

Some reference implementations may publish SHA-256 fingerprints for critical machine-first artifacts
(e.g., entity graphs, manifests, governance entrypoints) to prevent silent drift and support auditability.

This mechanism is a versioning and change-control aid.
It does not imply enforcement over external systems, and it must not be interpreted as a guarantee,
certification, or authority proof.

## Proposed layers and boundary modules

Some modules may be published as proposed before they are stabilized.

Proposed modules:
- are visible in the doctrine;
- may use normative language to define boundaries;
- must state their status explicitly;
- must not be represented as mature implementation proof;
- must not absorb adjacent layers by naming alone.

CCL and semantic-boundary are proposed modules in v1.4.0.

A proposed module may be stabilized only when:
- its rule identifiers are unique;
- its terminology is consistent across the corpus;
- its non-goals are explicit;
- its implementation artifacts have neutral schemas or patterns;
- measured protocols, if claimed, are backed by published evidence records.

## RFC modules (experimental doctrinal extensions)

Some doctrinal modules may be introduced with an explicit RFC status.

RFC modules:
- are doctrinal and conceptual, not operational guarantees,
- may evolve between minor versions,
- must be explicitly marked as RFC in canonical documents,
- must not be interpreted as enforcement over external systems.

SSA-E-R is an RFC module:
- it governs restitution only (form and depth of an already-legitimate answer),
- it is applied post Q-Layer authorization,
- it must not override Q-Layer outputs (clarificationRequired or legitimateNoAnswer),
- it must fall back to Q-Layer when compliant restitution would require invention.

## Recommended tagging

Tag releases as:
- v1.0, v1.1, v1.2…

Each tag should correspond to a coherent doctrinal state.

If an RFC module is introduced or materially revised, the release notes must:
- identify the module,
- state its RFC status,
- state its non-override and non-transactional constraints,
- state whether any canonical definitions or doctrinal entity graphs were updated.
