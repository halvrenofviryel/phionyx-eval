# phionyx-eval — engineering architecture

Private consolidation inspection: 27 November 2026. Existing normative and
historical documents retain their versions; this is a current developer map.

Alpha eval-side LLM-as-judge/importer toolkit v0.1.0a2. It records model-origin scores and deterministic rubric aggregation, not scientific truth.

## Code and ownership

| Surface | Responsibility |
|---|---|
| `src/phionyx_eval/protocols.py, rubrics.py` | LLMClient protocol and typed rubric/judgment contracts. |
| `src/phionyx_eval/judge.py` | Prompt construction, strict response parsing, aggregate score and threshold-derived verdict. |
| `src/phionyx_eval/envelope.py, importers/` | Judgment envelope and external evaluation record import. |

## Contract flow

Claim + evidence + rubric -> caller-supplied fallible model scores -> deterministic parser/aggregation -> attributed Judgment envelope.

## Implementation and assurance limits

Deterministic verdict calculation does not make model-supplied scores independent observations. It must not approve its own evidence, update GAC memory or serve as sole host acceptance authority. No benchmark runner or compliance certification.

## Integration and review discipline

GAC–GCA owns its identity, durable cognitive state and learned methods. These
components retain their own domain/evidence ownership; optional model or framework
state never becomes GAC identity by being imported. Treat model proposals and
self-reports as fallible attributed data. Integrity/signatures do not establish
semantic truth, effective enforcement or independent observation.

A reviewer should inspect the named interface, negative controls, dependency
version and actual output before accepting a change. Preserve old failures and
source pins. This guide records inspected implementation; it does not activate
all integrations or establish customer readiness.
