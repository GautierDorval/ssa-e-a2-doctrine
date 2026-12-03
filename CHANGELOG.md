# Changelog

This changelog documents doctrinal evolution (conceptual changes), not performance changes.

## v1.4.0

Package v1.4.0 includes proposed CCL and semantic-boundary modules and SSA-E-R
0.1 (RFC). Package versioning does not imply component stabilization.

- Release preparation (2026-12-02): aligned package metadata and release-specific
  document URLs with v1.4.0 while preserving historical references and component
  qualifications. Aligned observability terminology with the Q-Layer output
  classes and made the deployment sequence consistently illustrative.

- Pre-release source clarification (2026-12-02): qualified the local source-hierarchy
  numbering and external EAC / Layer 3 references; distinguished CCL functional
  placement from deployment order; aligned Q-Layer traceability wording with its
  existing output classes; repaired three dependency links to their homonymous
  objects at a fixed parent revision; removed an incomplete editorial fragment;
  and updated a related-work citation with a versioned primary source and the
  conference proceedings record. Neutralized the wording of an earlier
  author-requested removal entry. This clarification did not change versions,
  maturities, normative rules or licenses and did not create a release.

- Harmonisation preparation (2026-11-30): corrected the CFF preferred citation
  to the supported bibliographic type `report`, keeping the root resource type,
  rights and unreleased version unchanged. Replaced six unavailable v1.4.0
  links with the existing immutable source revision containing those objects.
  Distinguished package, component, document and schema versions. No tag,
  release, DOI, module stabilization or historical edition was created.
  Clarified conceptual order versus response authorization in doctrine.md
  and layers/q-layer.md, and recorded SSA-E-R component identity as 0.1 RFC
  without changing its authorization or restitution rules.

- Added CCL (Causal Context Layer) as a proposed core doctrinal layer.
- Added semantic-boundary as a proposed boundary layer for proximity-risk and false-neighbor declarations.
- Added proposed patterns for false neighbors, proximity vs causality, consequence vs guarantee, and causal internal mesh.
- Clarified that causal relevance does not imply guarantee, transaction, proof, or semantic equivalence.
- Clarified that semantic proximity does not create latent need, causal relevance, or equivalence.
- Updated terminology, principles, versioning, links, citation metadata, and JSON-LD doctrinal graph.
- Hardened `scripts/validate_repo.py` with rule identifier uniqueness checks.
- Removed biographical details from the README author section at the author's request (2026-11-09). The canonical identity link is unchanged.
- Clarified source allocation: gautierdorval.com is the author and general doctrinal source (author corpus), this repository remains the source of record for the SSA-E specification, and implementation surfaces apply it without redefining it. In `links.json`, `relationships.canonical_controller` is replaced by `relationships.author_doctrinal_source` and `relationships.specification_source_of_record`. The JSON-LD Person node now lists `https://gautierdorval.com/en/entity/#person` in `sameAs`; its historical `@id` is unchanged.
- Referenced interpretive fidelity (entry term: reconstruction fidelity) as a concept defined in the author corpus, outside this doctrine: a terminology entry relating it to Q-Layer and SSA-E-R, a "No fidelity guarantee" limitation citing the public fidelity rubric at a fixed revision, an observability boundary between access, retrieval and answer fidelity, a guide pointer in `ECOSYSTEM.md`, and `relationships.related_concepts` in `links.json`. No layer, rule, release version or JSON-LD term changed.

---

## v1.3.1

- Maintenance and consistency hardening:
  - Aligned `CITATION.cff`, `links.json`, and this changelog with the current release.
  - Removed a duplicated section in `layers/q-layer.md` ("Traceability of non-actions").
  - Fixed a malformed Markdown code fence in `implementations/better-robots-txt.md`.
  - Expanded coverage of the doctrinal JSON-LD entity graph (`ssa-e-a2-dual-web-doctrine.jsonld`).
  - Added minimal CI to validate JSON/JSON-LD syntax, Markdown fence balance, and internal link integrity.

## v1.3.0

- Introduced SSA-E-R (RFC): a restitution proportionality module applied **after** Q-Layer authorization.
- Added `layers/ssa-e-r.md` and updated the doctrine narrative to include SSA-E-R in the layer stack.
- Updated the doctrinal JSON-LD graph to include SSA-E-R and set repository version to 1.3.0.

## v1.2.0

- Added Q-Layer as a transversal interpretative legitimacy layer.
- Introduced response authorization pattern documentation.
- Updated doctrine, terminology, and principles to incorporate legitimacy gating and legitimate non-response.

## v1.1.0

- Prior release (SSA-E + A2 + Dual Web).
