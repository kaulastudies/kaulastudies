# Rama Chandra M

**Independent Engineer & Product Builder**

AI Systems | AI Evaluation | Healthcare Technology | Agent Reliability | Automation | Verifiable Infrastructure

I build practical software around problems where AI, real-world operations and dependable infrastructure meet.

My current work spans AI and agent systems, evaluation and reliability, healthcare workflows, local and hybrid inference, automation, privacy-aware systems and verifiable digital infrastructure.

## Open-source contributions and research credit

| Project | Contribution |
| --- | --- |
| [The AI Lab · TIP](https://github.com/theailaborg/tip-protocol) | My agent provenance research paper and reference implementation are credited in the acknowledgments, Reference 1 and Appendix C of [TIP for AI Agents v1.7](https://theailab.org/whitepaper/TIP_for_AI_Agents_v1_7.html). The [reference implementation PR #383](https://github.com/theailaborg/tip-protocol/pull/383) is open. |
| [MLCommons](https://github.com/mlcommons) | Merged [Endpoints CLI #170](https://github.com/mlcommons/endpoints-submission-cli/pull/170), which rejects incomplete accuracy results. Also submitted [ModelBench #1650](https://github.com/mlcommons/modelbench/pull/1650) and [Endpoints CLI #171](https://github.com/mlcommons/endpoints-submission-cli/pull/171). |
| [Backstage Community Plugins](https://github.com/backstage/community-plugins) | Merged [PR #10964](https://github.com/backstage/community-plugins/pull/10964) to migrate the Periskop plugin tests to Jest 30. |
| [Qiskit Ecosystem](https://qiskit.github.io/ecosystem/) | [Quantum Agent Gate](https://qiskit.github.io/ecosystem/p/7fac1a8e/) is listed in the ecosystem. I submitted [issue #1426](https://github.com/Qiskit/ecosystem/issues/1426) and the ecosystem merged [PR #1427](https://github.com/Qiskit/ecosystem/pull/1427). |
| [Vedika](https://github.com/vedika-io) | Merged [Xalen Ephemeris #89](https://github.com/vedika-io/xalen-ephemeris/pull/89) to reject invalid validation evidence and make excluded coverage visible. |
| [Evercraft Forge Operator](https://github.com/jgaethle10/forge-operator) | Worked with the Forge team on independent verification of recovery evidence. [Forge #1705](https://github.com/jgaethle10/forge-operator/issues/1705) · [Lab #35](https://github.com/kaulastudies/ai-evaluation-lab/issues/35). |

Other public submissions include [Headlamp](https://github.com/kubernetes-sigs/headlamp/pull/7659), [OpenFeature](https://github.com/open-feature/open-feature-operator/pull/859), [Sarvam MCP](https://github.com/sarvamai/sarvam-mcp/pull/115), [Sarvam AI SDK](https://github.com/sarvam-ai/ai-sdk/pull/4) and [Google ADK](https://github.com/google/adk-python/pull/8042).

[Browse the contribution index for individual PRs, issues and their recorded status](CONTRIBUTIONS_2026.md).

## Current Focus

- **AI Evaluation & Reliability** - reproducible evaluations, model and agent testing, evidence-based verification, failure analysis, disagreement resolution and regression testing.
- **Agent Safety & Control** - deterministic policy enforcement, approval boundaries and human oversight for AI agents.
- **Healthcare Technology** - hospital operations, claims workflows, documentation, patient continuity and AI-assisted operational systems.
- **AI Infrastructure** - local-first and hybrid inference, routing, automation and cost-aware execution.
- **Verifiable Systems** - auditable workflow proofs, privacy-preserving verification and accountable digital records.

## Selected Engineering Work

### BOUNDARY
Deterministic policy and approval infrastructure for AI agents, separating model interpretation from authority and execution.

https://github.com/kaulastudies/boundary-ai-agent-control

### OmniEdge RouteIQ
Local-first and hybrid AI routing focused on privacy, reliability, token efficiency and intelligent execution decisions.

https://github.com/kaulastudies/omniedge-routeiq

### FailureTwin AI
A structured pre-mortem system for exploring failure paths, assumptions, safeguards and decision readiness before execution.

https://github.com/kaulastudies/failuretwin-ai

### ProofSetu Protocol
Verifiable workflow-proof infrastructure using cryptographic hashing and Stellar/Soroban for accountable real-world events.

https://github.com/kaulastudies/ProofSetu-Protocol

### BOUNDARY - AMD Private Agent
Local AI agent experimentation focused on private execution and explicit permission before sensitive actions.

https://github.com/kaulastudies/boundary-amd-private-agent

### Thread Zero
A collaborative Reddit-native application built with Devvit, persistent shared state and role-based user experiences.

https://github.com/kaulastudies/thread-zero

## New Public Work

### AI Evaluation Lab

**Working Alpha / Repository Agent Reliability Program:** provider-neutral infrastructure for evaluating AI systems and agents through versioned task contracts, controlled execution, independent verification, verifier testing, canonical evidence records, source-exact replay and regression analysis.

https://github.com/kaulastudies/ai-evaluation-lab

Current public RARB evidence includes 52 committed live attempts across five verifier-qualified repository tasks, plus a preregistered 30-attempt cross-model replication on one frozen task with source-exact no-model replay.

Phase 13 also includes a merged IBM Bob 2.2.0 AP-001 agent pilot: preregistered execution, frozen candidate, deterministic independent verification, source-exact replay and promoted evidence. This is an evaluation of the agent/tool through the Lab methodology, not an IBM partnership or endorsement.

Technical report: [Verifying the Verifier — Evidence-Driven Evaluation for Repository Agents](https://github.com/kaulastudies/ai-evaluation-lab/blob/main/publications/verifying-the-verifier-2026.md)

Claims are intentionally bounded to committed tasks and preserved evidence.

Hardening in progress: [PR #34](https://github.com/kaulastudies/ai-evaluation-lab/pull/34) addresses 25 review findings with a constrained Linux worker, a trusted controller and authenticated replay. It is open with all checks passing. A follow-up security scan is required before the earlier findings are treated as closed.

### Recent hackathon builds

- **ProofPay**, built for the PayPal hackathon and submitted on 8 November 2026.
- **ReceiptOps**, built for the Vultr hackathon and deployed on Vultr infrastructure.

### ClaimSetu CareOps

A public-safe engineering dossier for healthcare operations, claims, care continuity and exception-driven hospital workflows developed from real operational problems.

https://github.com/kaulastudies/claimsetu

The public repository intentionally excludes patient data, hospital-confidential material, production credentials and sensitive deployment details.

## Then and Now

| Area | Mid-September 2026 | 10 November 2026 |
|---|---|---|
| Agents evaluated | Model replication on one frozen task | Adds the IBM Bob 2.2.0 agent pilot (merged), run through the same methodology |
| Verification | Verifier qualification and mutation testing | Adds security hardening of the execution path ([PR #34](https://github.com/kaulastudies/ai-evaluation-lab/pull/34), in review) |
| Written account | Repository documentation | Technical report, Verifying the Verifier |
| Related contributions | MLCommons and Backstage | Adds Qiskit Ecosystem membership (merged 1 November) and the TIP reference demo (under review) |
| Commercial | Not defined | Fixed-scope founding pilot defined; first pilot in preparation |

No paid customers yet. Claims stay bounded to committed tasks and preserved evidence.

## Next Focus

1. Review and merge the Lab hardening work, then run a follow-up security scan.
2. Run the first fixed-scope pilot with a team that builds or deploys coding agents, targeted for December 2026.
3. Test agent-authority records on a sandbox workflow, starting from the TIP reference demo. No endorsement is implied.

## Community Learning

<a href="https://cloud.meshery.io/user/de4901de-78e8-4404-b732-82e61cf607f2?tab=badges&badge=first-design">
  <img src="https://badges.layer5.io/assets/badges/first-design/first-design.png" alt="Meshery First Design badge - Design Pioneer" width="150" />
</a>

**Meshery First Design badge** — awarded on 12 November 2026 after creating a Kubernetes web-service practice design with a Namespace, Deployment and Service in Meshery Playground. [Verify badge](https://cloud.meshery.io/user/de4901de-78e8-4404-b732-82e61cf607f2?tab=badges&badge=first-design) · [View design](https://playground.meshery.io/extension/meshmap?mode=design&design=57b6d19b-cf47-402f-bd67-5aed38dce078)

## How I Work

I care about what happens after a prototype works: failure modes, edge cases, security boundaries, evaluation, auditability, maintainability and whether a system can survive real operational use.

My work typically involves **TypeScript, Next.js, React, Python, FastAPI, PostgreSQL, Supabase, AI/LLM systems, APIs, automation and Stellar/Soroban**.

## About This Account

@kaulastudies is simply the GitHub handle I currently use for technical work.

The software repositories and engineering projects presented here are **my independent technical work as Rama Chandra**. They should not be interpreted as projects owned by or operated under Kaula Studies.

**Kaula Studies is a separate cultural and traditional identity and is kept separate from the software, AI, healthcare and engineering work shown on this profile.**

## Support Open Technical Work

If this work is useful to you, you can support my independent public engineering and applied research through either route:

- GitHub Sponsors: https://github.com/sponsors/kaulastudies
- Direct support via PayPal: https://www.paypal.com/paypalme/malayanur92

Support helps fund public development, evaluation infrastructure, testing, documentation, hosting and maintenance.

Funding does not automatically grant private repository access, contributor permissions, consulting, custom development, confidential data access or exclusive IP rights.

## Connect

ORCID: https://orcid.org/0009-0008-0189-2166

I am interested in serious work around AI evaluation, agent systems, healthcare technology, developer infrastructure, automation and applied AI research.
