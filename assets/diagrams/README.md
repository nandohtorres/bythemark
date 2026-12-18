# Architecture diagrams

[Project overview](../../README.md)

Open a diagram at full size to inspect the connections. Each SVG is a standalone illustration. The Mermaid files are editable summaries of the same flows with their own layout. Editing one format does not regenerate the other.

| View | Illustration | Editable | Explanation |
|---|---|---|---|
| System overview | [SVG](svg/01-system-overview.svg) | [Mermaid](source/01-system-overview.mmd) | [Design](../../README.md) |
| AWS accounts and trust boundaries | [SVG](svg/02-aws-trust-boundaries.svg) | [Mermaid](source/02-aws-trust-boundaries.mmd) | [Design](../../docs/architecture/README.md) |
| Six subsystems and their hard boundaries | [SVG](svg/03-six-subsystem-architecture.svg) | [Mermaid](source/03-six-subsystem-architecture.mmd) | [Design](../../docs/architecture/README.md) |
| Authorization and execution | [SVG](svg/04-authorization-and-execution.svg) | [Mermaid](source/04-authorization-and-execution.mmd) | [Design](../../docs/architecture/authorization.md) |
| Independent evidence verification | [SVG](svg/05-independent-evidence-verification.svg) | [Mermaid](source/05-independent-evidence-verification.mmd) | [Design](../../docs/architecture/evidence.md) |
| AI model broker and guardrails | [SVG](svg/06-ai-model-broker-and-guardrails.svg) | [Mermaid](source/06-ai-model-broker-and-guardrails.mmd) | [Design](../../docs/ai-governance/README.md) |
| Containment, stop and supervised recovery | [SVG](svg/07-incident-response-and-recovery.svg) | [Mermaid](source/07-incident-response-and-recovery.mmd) | [Design](../../docs/security/response.md) |
| Secure development and deployment | [SVG](svg/08-secure-development-and-deployment.svg) | [Mermaid](source/08-secure-development-and-deployment.mmd) | [Design](../../docs/security/delivery.md) |

Amber marks human decisions, blue marks deterministic services, teal marks protected evidence, red marks restrictions and violet marks optional model assistance. In the verification view, green, red and grey mark supported, contradicted and unknown verdicts. The model broker itself enforces deterministic policy. Its dashed outline in the overview indicates that the entire advisory path is optional.

Arrows describe logical dependencies or requests. They do not grant access. The accounts view shows selected network paths and omits individual endpoint resources. The six numbered labels identify subsystem responsibilities across views.

[Project header graphic](svg/00-readme-header.svg)
