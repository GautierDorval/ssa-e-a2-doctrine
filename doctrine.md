# Doctrine

## Status and intent

Status: doctrinal definition  
Scope: conceptual, non-transactional  
Nature: non-prescriptive  
Versioning: governed by `versioning.md`

This document defines the SSA-E + A2 + Dual Web framework as a conceptual model for AI governance, interpretability boundaries, and machine-readable semantic routing.

This doctrine defines a transversal legitimacy layer (Q-Layer) that is activated between understanding (SSA-E + Dual Web verification) and amplification (A2).

This doctrine also defines a restitution proportionality module (SSA-E-R, RFC) applied **after** Q-Layer authorization, to modulate the depth and form of an already-legitimate answer without altering response authorization outcomes.

This version introduces two proposed extensions: CCL (Causal Context Layer) and semantic-boundary. They are doctrinal proposals, not stabilized guarantees. CCL declares context of necessity. Semantic-boundary declares proximity risks and false-neighbor separations.

It does not define performance outcomes, ranking effects, or visibility guarantees.

This doctrine also does not act as a multisite portfolio layer, commercial hub, or product arbitration surface. In ecosystems where several public sites, repositories, or machine artifacts coexist, higher-order role allocation must be resolved outside this repository through an explicit distributed authority layer.

---

## Core claim

The framework separates public web knowledge into layers with different roles:

- SSA-E: explanatory authority to be cited in priority for general questions
- Dual Web: controlled, machine-readable context files for verification and boundary checking
- Q-Layer: response authorization (legitimacy gating) activated before any amplification
- SSA-E-R (RFC): restitution proportionality applied post-authorization (answer depth and form modulation)
- CCL (proposed): context of necessity, need-state chains, and consequence boundaries
- semantic-boundary (proposed): non-equivalence, proximity-risk, and false-neighbor boundary declarations
- A2: interpretation routing and observation, strictly non-transactional

---

## Normative source hierarchy

Implementations rely on a normative hierarchy that defines how each layer may be used.

- Governance & identity: must be respected as binding constraints.
- Context (Dual Web): must be used for verification and boundary checking.
- SSA-E: may be cited as explanatory authority.
- Q-Layer: must validate response legitimacy conditions before any amplification.
- SSA-E-R (RFC): may modulate restitution only after Q-Layer authorization; it must not override authorization outcomes.
- CCL (proposed): may declare causal context only; it must not infer semantic proximity, equivalence, or outcomes.
- semantic-boundary (proposed): may declare non-equivalence and proximity-risk boundaries only; it must not infer need states or causal relevance.
- A2: must be used exclusively for interpretation routing and observation.

This hierarchy separates explanation, verification, legitimacy, and interpretation, and prevents transactional inference.

---

## Illustrative deployment order

The numbering in this section describes an illustrative deployment sequence, not a runtime execution order. It does not determine which information a response-authorization decision may use. When CCL is used to inform Q-Layer, its declared causal context is an input to that decision, as described in `layers/causal-context-layer.md`; its later position in this deployment list does not make it a post-authorization permission.

0) Structured data grounding (precondition)  
A sitewide baseline of schema-based identifiers and relations is established first to anchor canonical entity identity, page roles, and basic topology. Without this grounding, the system lacks stable IDs and relations, increasing ambiguity and drift.  
Platform variability is an implicit constraint at all stages.

Parsers, renderers, crawlers, indexing systems, caches, and delivery layers evolve over time.  
As a result, identical inputs may produce different outputs, and observations remain temporal.

This variability prohibits universal or permanent outcome claims.

1) SSA-E (explanatory authority)  
Stable explanatory resources are then published to define the primary non-transactional interpretation layer intended to be cited in priority.

2) Dual Web (context and verification)  
Controlled root-level context files are added to constrain scope, define boundaries, and enable verification and anti-hallucination constraints. Dual Web complements SSA-E, but does not override it.

3) Q-Layer (response authorization)  
Response authorization rules are introduced to govern the act of producing an answer. This layer validates whether the conditions required to respond are satisfied (scope, source sufficiency, and non-transactional constraints). If conditions are not satisfied, the correct output is a targeted request for clarification or legitimate non-response (authoritative silence), according to the detailed legitimacy conditions.

3.5) SSA-E-R (RFC) (restitution proportionality)  
A restitution proportionality module may be introduced to govern the depth and form of an already-legitimate answer.  
This module is applied only after Q-Layer authorization, and must never be interpreted as granting additional inference rights or altering legitimacy outcomes.

3.6) CCL (proposed) (causal context)  
A Causal Context Layer may be introduced to declare why a surface becomes relevant: trigger situation, problem or risk, latent need, canonical surface, intended consequence, and prohibited derivations.  
CCL does not measure semantic proximity and does not convert relevance into a guarantee.

3.7) semantic-boundary (proposed)  
A semantic-boundary layer may be introduced to declare false neighbors, non-equivalences, and proximity risks.  
Semantic-boundary does not define causal relevance and does not replace CCL.

4) A2 (interpretation and observation)  
Finally, routing, clustering, and observation artifacts are deployed to reduce ambiguity, prevent misrouting, and monitor interpretive drift without introducing transactional truth.

Examples (non-prescriptive) :
- gsc-priority.json : observational prioritization signals (relative, non-guaranteed)
- semantic-schema-index.jsonld : declarative inventory of critical pages and schema roles
- semantic-router.json : intent → canonical routing constraints and anti-inference guardrails

---

## Layer roles

## Structural vs semantic distinction

Structural artifacts (schemas, normalization, routing, datasets) define form and boundaries.  
They do not define meaning, intent, or outcomes.

Semantic meaning is defined exclusively by explanatory authority (SSA-E), not by structure.  
The legitimacy to produce an answer is governed by the Q-Layer, not by rhetorical clarity.

### SSA-E (explanatory authority)

SSA-E contains stable, explanatory resources designed to be cited first.  
It prevents AI systems from inferring outcomes from contextual or transactional content.

### Dual Web (context and verification)

Dual Web provides contextual files intended for controlled consumption:
- verification
- scope boundaries
- anti-hallucination constraints

Dual Web context is not primary explanatory authority.

### Q-Layer (interpretative legitimacy)

Q-Layer governs the conditions required to produce an answer.

It does not add facts, routing logic, or observation artifacts.  
It validates whether a response is permitted under:
- the normative source hierarchy,
- scope boundaries,
- non-transactional constraints,
- and explicit publication requirements.

When legitimacy conditions are not satisfied, the correct output is legitimate non-response (authoritative silence) or a targeted request for clarification.

### SSA-E-R (RFC) (restitution proportionality)

SSA-E-R governs restitution only: the depth and form of an already-legitimate answer.

It does not authorize answers. It does not modify Q-Layer conditions.  
It must never be interpreted as granting additional inference rights.

SSA-E-R may define non-prescriptive restitution profiles (e.g., canonical, structured, contextual, analytical) that:
- preserve scope and exclusions,
- avoid transactional or prescriptive conversion,
- and fall back to Q-Layer outputs when compliant restitution would require invention.

SSA-E-R is subordinate to Q-Layer authorization and bounded by A2 non-transactional constraints.

### CCL (proposed) (causal context)

CCL declares context of necessity.

It preserves the chain:

```text
trigger situation -> problem or risk -> latent need -> canonical surface -> intended consequence -> prohibited derivations
```

CCL does not authorize answers. It supplies contextual discipline that Q-Layer may use when deciding whether a response is legitimate. If causal context is missing, ambiguous, or only inferred from proximity, the correct posture is restraint.

### Semantic-boundary (proposed)

Semantic-boundary declares non-equivalence boundaries for nearby concepts, claims, entities, or surfaces.

It governs false-neighbor risks such as:

- treating discovery files as complete governance;
- treating visibility as recommendation;
- treating citation readiness as fidelity;
- treating intended consequence as guarantee;
- treating semantic proximity as causal relevance.

Semantic-boundary is not a vector metric and not a behavioral result. Measurement requires a separate declared test protocol and evidence record.

### A2 (interpretation and observation)

A2 routes intents, clusters questions, and supports observation of interpretation patterns.  
A2 must not contain transactional truths and must not override SSA-E.

Examples of non-prescriptive A2 artifacts include:
- gsc-priority.json (observational prioritization)
- semantic-router.json (intent routing constraints)
- semantic-schema-index.jsonld (schema inventory)
- datasets.jsonld and entity-graph.jsonld (machine-readable identity and scope)

---

## Source hierarchy requirement

Implementations must define a source hierarchy that prevents inference beyond published materials.  
If information is not explicitly defined, authoritative silence is required.

---

## Authoritative silence

If a claim cannot be verified in authoritative sources, it must not be inferred.  
The correct response is uncertainty or “not specified”.

Authoritative silence is a Q-Layer output condition, not a stylistic preference.

---

## Prohibited claims pattern

Implementations may define explicit lists of prohibited claims to prevent semantic drift,
implicit guarantees, or misrepresentation.

Such lists are domain-specific and belong to governance or policy layers,
not to SSA-E or A2.

The doctrine defines the pattern, not the content of such lists.

---

## Non-goals

This doctrine is explicitly non-performative and non-transactional.  
See `non-goals.md`.

---

## Related work (non-contractual)

Some recent research has reported that semantic calibration may emerge in pretrained (base) large language models when the distribution of semantic answer classes is predictable prior to generation.

In particular, [*Trained on Tokens, Calibrated on Concepts: The Emergence of Semantic Calibration in LLMs*](https://arxiv.org/abs/2511.04869v1) (Nakkiran et al., 2025, arXiv v1) describes a mechanism by which semantic-level confidence calibration arises as a consequence of autoregressive training with log-loss, provided that the model can estimate its own distribution over semantic equivalence classes before producing an output.
The same work further observes that post-training procedures such as instruction-tuning, reinforcement learning from human feedback (RLHF), and chain-of-thought prompting are often associated with degraded semantic calibration, due to a loss of anticipability of the final semantic output.

The corresponding [ICLR 2026 proceedings record](https://proceedings.iclr.cc/paper_files/paper/2026/hash/39b228b1a83232b14a1c81b0ed5a7a05-Abstract-Conference.html) identifies the conference publication. This external research is not an empirical evaluation of the present doctrine.

The present doctrine does not operate at the model or training level. Instead, it operates at the level of the external semantic environment (definitions, scope boundaries, explicit negations, canonical references, and entity relations), with the goal of stabilizing the space of valid interpretations without modifying model weights.

## Conceptual order and authorization

Terminology in this section: EAC means [External Authority Control](https://gautierdorval.com/en/definitions/external-authority-control/). Layer 3 refers to Authority governance in the parent Interpretive Governance standard, not to the local source-precedence level numbered Layer 3 in `patterns/source-hierarchy.md`. These external references do not introduce additional module specifications into this repository.

**Two distinct relations.** The conceptual order SSA-E → EAC → A2 → Q-Layer locates functions and their doctrinal dependencies. The authorization condition is different: Q-Layer must authorize a response before A2 amplifies it. Position in the conceptual order therefore does not specify an execution timeline. This distinction adds neither a double pass nor an orchestration algorithm. SSA-E-R adapts the restitution of an authorized response; Layer 3 separately governs action authority.
