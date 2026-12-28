# Agent Standards and Interoperability

**Summary**: The technical standards layer beneath national policy — runtime control, agent discovery, workload identity, and delegation protocols — and the recurring finding that discovery, identity, authorization, and accountability are distinct layers that are often conflated.

**Sources**: 2026-09-04-ai-agent-identity-news.md, 2026-09-07-ai-agent-identity-news.md, 2026-09-08-ai-agent-identity-news.md, 2026-09-09-ai-agent-identity-news.md, 2026-09-14-ai-agent-identity-news.md, 2026-09-16-ai-agent-identity-news.md, 2026-09-18-ai-agent-identity-news.md, 2026-09-21-ai-agent-identity-news.md, 2026-09-25-ai-agent-identity-news.md, 2026-09-28-ai-agent-identity-news.md, 2026-09-29-ai-agent-identity-news.md, 2026-10-06-ai-agent-identity-news.md, 2026-10-12-ai-agent-identity-news.md, 2026-10-16-ai-agent-identity-news.md, 2026-10-21-ai-agent-identity-news.md, 2026-10-26-ai-agent-identity-news.md, 2026-10-27-ai-agent-identity-news.md, 2026-10-28-ai-agent-identity-news.md, 2026-11-05-ai-agent-identity-news.md, 2026-11-06-ai-agent-identity-news.md, 2026-11-09-ai-agent-identity-news.md, 2026-11-11-ai-agent-identity-news.md, 2026-11-13-ai-agent-identity-news.md, 2026-11-16-ai-agent-identity-news.md, 2026-11-18-ai-agent-identity-news.md, 2026-11-19-ai-agent-identity-news.md, 2026-11-23-ai-agent-identity-news.md, 2026-11-24-ai-agent-identity-news.md, 2026-11-30-ai-agent-identity-news.md, 2026-12-02-ai-agent-identity-news.md, 2026-12-03-ai-agent-identity-news.md, 2026-12-07-ai-agent-identity-news.md, 2026-12-08-ai-agent-identity-news.md, 2026-12-09-ai-agent-identity-news.md, 2026-12-17-ai-agent-identity-news.md, 2026-12-21-ai-agent-identity-news.md, 2026-12-24-ai-agent-identity-news.md, 2026-12-28-ai-agent-identity-news.md

**Last updated**: 2026-12-28

---

National proposals such as [[estonia-ai-agent-id]] describe *what* should be true of an agent's authority. The standards work below concerns *how* that is implemented and enforced across systems.

## Separating the layers

The Cloud Security Alliance notes that the proposed IETF **DAWN** work addresses discovery of agents that are *already identified*, while identity and authorization are developing separately around **WIMSE**, **OAuth delegation**, and **SPIFFE**-style workload identifiers. Discovery, authentication, authorization, and accountability are related but distinct layers (source: 2026-09-07-ai-agent-identity-news.md, citing [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-ietf-agent-identity-standards-20260902-csa/), published 2026-09-02).

This distinction is a useful lens on the rest of the wiki: proposals that sound contradictory sometimes address different layers.

## Runtime control

**OWASP Agent Control Standard (ACS)** — 2026-09-01, a primary standards project — defines an open foundation for inspectable, traceable, instrumentable agents, and runtime enforcement of declarative safety policies through portable middleware hooks (source: 2026-09-07-ai-agent-identity-news.md, citing [OWASP](https://genai.owasp.org/resource/agent-control-standard-acs/)). It addresses the operational control layer that makes agent identity, access, actions, and behaviour observable and enforceable.

## Existing identity building blocks

NIST points to **OAuth 2.0** and **SPIFFE** as existing patterns for binding unique identifiers, credentials, and entitlements to a responsible party rather than sharing credentials (source: 2026-09-04-ai-agent-identity-news.md, citing [NIST](https://www.nist.gov/blogs/cybersecurity-insights/back-future-why-agentic-ai-needs-strong-identity-foundation)). See [[united-states-ai-agent-policy]].

## Interoperability as a national goal

Estonia's Aruait project lists **interoperability standards** and an automated service-to-service pilot among its planned outputs, alongside an Identity 2.0 authority framework and a public AI-assistant trust registry (source: 2026-09-08-ai-agent-identity-news.md, citing [RIA](https://ria.ee/en/state-information-system/artificial-intelligence/reason-reserve-aruait)). This places a government project directly on the same layer as the standards work above.

## 2026-09-09: authorization envelopes and domain-specific delegation standards

A new Internet-Draft proposes the **Agent Authorization Envelope (AAE)**: a structured, machine-evaluable container recording what an agent is mandated to do, which constraints apply, and how long authority remains valid — extending conventional OAuth/API-key authorization toward bounded, auditable autonomous action (source: 2026-09-09-ai-agent-identity-news.md, citing [AAE Internet-Draft](https://nic.csc.fi/pub/files/index/internet-drafts/draft-kroehl-agentic-trust-aae-02.html), 2026-09-06). This is an independent submission, not an adopted IETF standard, and sits alongside DAWN, WIMSE, and SPIFFE as candidate pieces of the identity/authorization layer.

Separately, **EMVCo** — the card-payments standards body — opened feedback (until 30 September 2026) on a draft framework for card-based agentic payments, whose central question is establishing that a consumer delegated authority to an agent, including for recurring purchases, cumulative budgets, and post-transaction actions (source: 2026-09-09-ai-agent-identity-news.md, citing [EMVCo](https://www.emvco.com/news/emvco-requests-feedback-on-framework-for-secure-interoperable-and-scalable-card-based-agentic-payments/), 2026-09-01). This is the first **domain-specific** (payments) standards effort recorded in the wiki, distinct from the general-purpose identity/authorization work above. See [[agent-authorization-and-delegation]] for the delegation-model framing of both items.

## 2026-09-14: research on authorization envelopes and execution-time enforcement

The [[research]] page's first Monday roundup adds academic grounding to this layer: a preprint proposing an "Agentic Principal Chain" authorization envelope that only narrows (never widens) across a multi-agent delegation chain, and a separate experimental study finding that a deterministic guard at the point of action — not exposure of authority evidence to the planner — is what actually enforces authorization correctly (source: 2026-09-14-ai-agent-identity-news.md, citing [arXiv:2608.15888](https://arxiv.org/abs/2608.15888) and [arXiv:2609.08472](https://arxiv.org/abs/2609.08472)). See [[research]] for full summaries.

## 2026-09-16: NIST IR 8587 finalised, and an industry standards body under discussion

NIST and CISA finalised **NIST IR 8587**, an implementation guide for protecting identity tokens, access tokens, and assertions against forgery, theft, and misuse — covering identity-provider/authorization-server architecture, signing-key protection, token verification, lifecycle controls, revocation, interoperability, and continuous monitoring. It extends the OAuth 2.0/SPIFFE building blocks already noted above, but NIST explicitly states it is **not** a comprehensive treatment of AI-agent identity, pointing instead to separate NCCoE work on that topic (source: 2026-09-16-ai-agent-identity-news.md, citing [NIST announcement](https://www.nist.gov/news-events/news/2026/09/nist-finalizes-guidelines-protecting-online-identity-and-access-tokens) and [NIST IR 8587 publication record](https://csrc.nist.gov/pubs/ir/8587/final), 2026-09-15). This is a further illustration of the layer-separation theme above: hardening the token/credential layer does not by itself resolve agent identity, mandate, or per-action authority.

Separately, OpenAI, Anthropic, and Google DeepMind confirmed weeks of safety coordination and discussion of a possible **industry standards body** to set common safety-testing and auditing practices; OpenAI said it supports proposed independent verification requirements for leading frontier-model developers. The body is not yet formally established, and its authority, membership, and any government-oversight role are unresolved (source: 2026-09-16-ai-agent-identity-news.md, citing [TechCrunch](https://techcrunch.com/2026/09/15/openai-anthropic-google-have-been-in-talks-on-ai-safety-for-weeks/) and [Deutsche Welle](https://www.dw.com/en/ai-leaders-call-for-regulations-trump-dismisses-hoaxes/a-79284638), 2026-09-15/16). Unlike OWASP ACS, DAWN, WIMSE, AAE, and EMVCo above — each an open or multi-stakeholder technical standards effort — this would be an **industry self-governance body** formed by model developers themselves, closer in kind to Microsoft's 2026-09-15 voluntary Code of Conduct than to a conventional standards-setting organisation. See [[united-states-ai-agent-policy]] and [[agent-authorization-and-delegation]].

## 2026-09-18: ITU/World Bank focus group frames agent identity as a trust chain

The **International Telecommunication Union**, with **World Bank Group** participation, launched a Focus Group on Trust and Identity for Humans and Agentic AI (TIDA), tasked with developing terminology, use cases, identity models, credential formats, assurance levels, lifecycle controls, and mechanisms for government systems to verify agent authorization before it acts (source: 2026-09-18-ai-agent-identity-news.md, citing [ITU](https://www.itu.int/hub/2026/09/building-trust-into-the-next-generation-of-digital-services/), 2026-09-17). This is the first **UN-system / multilateral** standards effort recorded in the wiki, distinct in kind from the industry-led (OWASP, IETF, EMVCo) and national (NIST) work above, and from the industry self-governance body OpenAI/Anthropic/Google DeepMind discussed on 2026-09-16.

Substantively, the ITU frames an agent credential as evidence of a **trust chain** — person or organization, delegation, agent, action — rather than a legal identity belonging to the agent itself, and calls for delegation that is specific, time-bound, traceable, and revocable, with auditable per-action evidence. This is consistent with, rather than competing against, the "limited, auditable, revocable" delegation model already recorded for Estonia's Identity 2.0, the AAE Internet-Draft, and the US bills — but adds a stated goal of **mutual recognition across agencies and borders**, which no source in the wiki has previously addressed. See [[agent-authorization-and-delegation]].

## 2026-09-21: WIMSE's identity-management draft advances to working-group status; a signed-receipt draft joins the stack

The **WIMSE working-group draft "AI Identity Management System" (draft-ietf-wimse-aims-00)** — first noted here on 2026-09-07 only as one candidate identity/authorization effort alongside DAWN, OAuth delegation, and SPIFFE — has matured into a working-group document. It composes existing mechanisms (unique workload identifiers, short-lived cryptographically bound credentials, OAuth-based delegated authorization, transaction tokens, cross-domain access, monitoring, policy, compliance) into a concrete Agent Identity Management System, rather than inventing a new protocol, and requires the represented user's or system's context to be preserved through to authorization decisions and audit trails (source: 2026-09-21-ai-agent-identity-news.md, citing [IETF Datatracker](https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/), published 2026-09-15).

A separate individual Internet-Draft, **"Agent Authority Transition Receipts for Agentic Systems"** (no IETF endorsement or formal standing), proposes a signed, non-bearer receipt format binding one proposed operation to the represented principal, acting agent, action digest, policy/version, evaluated evidence, validity period, decision, and predecessor authority state, with fail-closed handling of missing or unverifiable evidence. It is designed to compose with OAuth, workload identity, attestation, and delegation protocols rather than replace them (source: 2026-09-21-ai-agent-identity-news.md, citing [IETF Datatracker](https://datatracker.ietf.org/doc/draft-watts-agent-authority-transition-receipts/), published 2026-09-12, updated 2026-09-14).

Also newly surfaced: an academic review of 89 sources organizing agent authorization around a principal chain (human → operator/deployer → orchestrator agent → sub-agent → tool endpoint) and five control layers, naming the authorization decision at tool-invocation time as unresolved (source: 2026-09-21-ai-agent-identity-news.md, citing [arXiv:2609.15906](https://arxiv.org/abs/2609.15906)). See [[research]] for full summaries of all three items. No new Estonia or other-country development was found today.

## 2026-09-25: OECD launches a Working Group on Agentic AI in Government

The **OECD Working Group on Agentic AI in Government** brings together officials from member countries — including Estonia, Australia, Canada, Israel, Japan, Korea, Singapore, and the United Kingdom — to compare national experience and develop practical guidance on agentic AI in the public sector: foundations, guardrails, and public engagement. Writing in a personal capacity rather than as a formal OECD or member-country position, the authors name legal authority, human approval, durable logs, security controls, and reversible action as necessary safeguards for agents able to change official records or trigger state processes (source: 2026-09-25-ai-agent-identity-news.md, citing [OECD.AI — Governing with agentic AI: when machines act on government's behalf](https://oecd.ai/en/wonk/governing-with-agentic-ai-when-machines-act-on-governments-behalf)).

This is the second explicitly multilateral coordination effort recorded in the wiki, after the 2026-09-18 ITU/World Bank TIDA focus group. The two differ in kind: TIDA is developing technical identity models, credential formats, and assurance levels for cross-border mutual recognition, while the OECD group is framed around comparative government policy and public-sector guardrails — closer to a policy-coordination forum than a technical-standards body — though its member list overlaps with countries already tracked here. See [[estonia-ai-agent-id]] for Estonia's specific participation, and [[australia-ai-agent-policy]] and [[united-kingdom-ai-agent-policy]] for two other named member countries. Whether the OECD group and ITU/World Bank TIDA coordinate with each other, or work independently, **needs verification**.

On 2026-09-29, Australia's Digital Transformation Agency formally confirmed its own participation in the OECD working group with a primary national source, naming clear operating boundaries, meaningful human oversight, continuing human accountability, and effective control as its stated requirements for increasing agent autonomy (source: 2026-09-29-ai-agent-identity-news.md, citing [DTA — Australia joins new OECD working group on agentic AI in government](https://www.dta.gov.au/articles/australia-joins-new-oecd-working-group-agentic-ai-government-0)). This restates, with a primary Australian source, participation already known from the OECD's own 2026-09-25 commentary rather than adding a new substantive claim; see [[australia-ai-agent-policy]] for full detail.

## 2026-09-28: a durable-identity registry and governance authority proposed for autonomous agents

A three-document individual-Internet-Draft series proposes a persistent, durable identity for autonomous agents — distinct from their replaceable names, credentials, keys, and accounts — built around an Agent Identity Registry System with permanent `aid` identifiers, hardware-backed anchors, assurance tiers, and competing registrars, plus a multi-stakeholder Agent Identity Authority governing the namespace, trust store, accreditation, dispute resolution, and registry succession (source: 2026-09-28-ai-agent-identity-news.md, citing [Identity for Autonomous Agents and Robots](https://datatracker.ietf.org/doc/draft-drake-agent-identity-problem-statement/), [Agent Identity Registry System](https://www.ietf.org/archive/id/draft-drake-agent-identity-registry-04.html), and [The Agent Identity Authority](https://www.ietf.org/archive/id/draft-drake-agent-identity-governance-00.html)). Like the WIMSE AIMS and Agent Authority Transition Receipts drafts noted on 2026-09-21, these are individual submissions with no IETF endorsement or formal standing, and their status is explicitly preliminary. Unlike WIMSE AIMS, which treats an agent as a workload identified through existing OAuth/credential mechanisms, this series proposes a new, agent-specific, permanent-identifier registry and a governance body to run it — a materially different architectural bet.

Separately, a preprint proposes capability tokens cryptographically bound to both an agent and its issuer, carrying explicit scope, verifiable by a service as only-narrowing at each delegation step — drawing on the proposed OAuth Agent Authorization Profile and W3C DID/Verifiable Credential concepts (source: 2026-09-28-ai-agent-identity-news.md, citing [arXiv:2609.30824](https://arxiv.org/abs/2609.30824)). This is a concrete technical mechanism for the same only-narrows-never-widens principle already recorded for the Agentic Principal Chain model (2026-09-14) and the WIMSE/AAE/Transition-Receipts stack. See [[research]] for full detail on both items and two further papers from this week's roundup.

## Open questions (needs verification)

- How a national trust registry (Estonia) would relate to, or interoperate with, workload-identity standards such as SPIFFE is not addressed in any source so far and needs verification.
- Whether OWASP ACS, DAWN, and WIMSE have converging or competing identity models is not established in the current sources.
- How the ITU/World Bank TIDA focus group's cross-border mutual-recognition goal would relate to national schemes (Estonia's Aruait, US NIST guidance) or to industry standards (OWASP ACS, DAWN, WIMSE, AAE) is not yet addressed and needs verification as the group's work develops.
- Whether the WIMSE AIMS draft and the Agent Authority Transition Receipts draft are meant to compose with each other, or address overlapping ground independently, is not established.
- Whether the new OECD Working Group on Agentic AI in Government coordinates with the ITU/World Bank TIDA focus group, given overlapping member countries, is not established and needs verification.
- This page now has two competing durable-identity proposals for agents at different maturity levels — the WIMSE AIMS working-group draft (workload-identity-based) and the new Agent Identity Registry System (permanent-identifier-based, 2026-09-28). Whether these are meant to compose, compete, or address different agent populations is not established.

## 2026-10-06: call for interoperable agent self-identification and delegation proof (UK)

The Loughborough vice-chancellor's open letter (proposal only; names no specific standard) calls for interoperable standards through which agents identify themselves, prove whom they represent, and demonstrate expiring or revocable permissions (source: 2026-10-06-ai-agent-identity-news.md, citing [Loughborough University](https://blog.lboro.ac.uk/vice-chancellor/2026/10/05/open-letter-governing-agentic-ai-so-that-responsibility-remains-clear/)). See [[united-kingdom-ai-agent-policy]].

## 2026-10-12: Poppy (Personal Agent Protocol) draft

Sierra's Draft 0.1 Personal Agent Protocol lets a business recognise a personal agent and its customer, with customer delegation and business-defined permitted actions; its operations extension separates proposing from confirming an action, requires standing permission to cover company/account/action/terms, bars company-generated text from counting as user approval, and uses operation identifiers against duplicate execution (source: 2026-10-12-ai-agent-identity-news.md, citing [Sierra](https://sierra.ai/blog/poppy), [spec](https://personalagentprotocol.org/docs/spec), [operations extension](https://personalagentprotocol.org/docs/extensions/operations); primary, industry draft — not an adopted government or IETF standard). Limit noted by the report: confirmation records the agent's assertion of approval, not independent proof the human approved. Whether Poppy composes with the IETF AAE/receipt drafts is not addressed — needs verification.

## 2026-10-16: Proof x401 rollout details

Proof published rollout details for **x401**: an agent identity wallet and HTTP challenge flow in which a service requests verified identity attributes and a signature on transaction terms, the person approves on their device, and the service verifies the credential, signature and terms and can retain the evidence. The protocol was first published in June and a first production implementation announced in September. It remains a **vendor protocol in active development**, not a government or IETF standard; legal-effect claims are the vendor's (source: 2026-10-16-ai-agent-identity-news.md, citing [Proof — x401 launch](https://www.proof.com/blog/proof-launches-x401-giving-ai-agents-a-way-to-prove-who-they-represent---and-what-theyre-authorized-to-do) and [x401 spec 0.1.0](https://x401.proof.com/spec/0.1.0/)). It ties the represented person to approval of a specific action, complementing the delegation-envelope drafts above and [[agent-authorization-and-delegation]].

## 2026-10-21: agent URI scheme, revision 04 (individual draft)

[The agent URI Scheme and Verifiable Agent Identity, revision 04](https://datatracker.ietf.org/doc/html/draft-narvaneni-agent-uri-04) (independent authors Yaswanth Narvaneni and Sai Purnima Ravi; IETF Datatracker, 20 October 2026; primary technical proposal). A stable agent URI maps to an identity document served over HTTPS and ties agent keys to a web origin or DID; profiles cover signed HTTP requests and short-lived instances using WIMSE workload credentials. It separates proof of key control from claims about the operator and from authorization to act — another instance of the identity/authorization layering described above. **Individual Internet-Draft, not an adopted or endorsed IETF standard**; publication hour unverified (source: 2026-10-21-ai-agent-identity-news.md).


## 2026-10-26: MTAC certificate draft and W3C strategy paper

- **draft-burls-mtac-01** (19 Oct, individual Internet-Draft, not an adopted IETF standard): Merkle Tree Agent Certificates identify one agent instance and record the sponsor a CA regards as accountable; optional scope and model/configuration declarations; audit cosigner. Explicitly a certificate neither authorizes actions nor records behavior; sponsor attribution is not a legal finding of liability; no implementation of this revision reported ((source: 2026-10-26-ai-agent-identity-news.md, citing [IETF](https://www.ietf.org/ietf-ftp/internet-drafts/draft-burls-mtac-01.html)).
- **W3C strategy paper** (announced 21 Oct, Strategy Team): maps gaps in agent identity profiles, delegated authority, consent and approval across web standards; proposes possible work, not an approved protocol or charter ((source: 2026-10-26-ai-agent-identity-news.md, citing [W3C paper](https://www.w3.org/2026/10/w3c-and-state-of-web-in-ai-era.html) and [announcement](https://www.w3.org/news/2026/w3c-and-the-state-of-the-web-in-the-ai-era/), primary).

Both reinforce the identity vs. authorization split. See [[research]].

## 2026-10-27: IBM Agent Identity generally available

IBM announced general availability of Agent Identity (from September private preview): agent inventory with ownership and lifecycle state, on-behalf-of delegation, short-lived task-scoped tokens, runtime policy checks, audit trails; IBM Verify for identity/authorization and HashiCorp Vault for credentials of systems that cannot accept delegated tokens. A proprietary product, not a standard, and independently untested (source: 2026-10-27-ai-agent-identity-news.md, citing [IBM](https://www.ibm.com/new/announcements/ibm-agent-identity-is-now-generally-available-building-trust-for-the-agentic-era)). See [[2026-10-27-ai-agent-identity-news]].

## 2026-10-28: NIST tenets and BS ISO/IEC 27090:2026

NIST's ten design tenets are a government design vision that existing standards cannot yet fully meet (source: 2026-10-28-ai-agent-identity-news.md, citing [NIST](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems)). BSI announced BS ISO/IEC 27090:2026 on AI-system security: adjacent to, not a specification of, agent identity (source: same report, citing [BSI](https://www.bsigroup.com/en-GB/insights-and-media/media-centre/press-releases/2026/october/new-international-guidance-to-help-organizations-protect-ai-from-security-threats/)).

## 2026-11-04 to 2026-11-09: WIMSE rev. 01, ITU-T focus group, CAC trust framework

- WIMSE AI Identity Management System draft revision 01 (2 Nov) adds deprovisioning, session re-authorization and a per-trust-domain policy-system section; still an Informational draft (source: 2026-11-09-ai-agent-identity-news.md, citing [draft -01](https://www.ietf.org/archive/id/draft-ietf-wimse-aims-01.html)). See [[research]].
- Zetrix/CAICT intend KYA pilot findings to feed ITU-T SG17's Focus Group on Trust and Identity for Humans and Agentic AI — pre-standardisation input only (source: 2026-11-06-ai-agent-identity-news.md). See [[china-ai-agent-policy]].
- CAC's 4 Nov initiative proposes open interoperability standards and a verifiable, traceable trust framework for agent discovery, negotiation and execution — a proposal, not a specification (source: 2026-11-05-ai-agent-identity-news.md).
- Singapore (MDDI, 5 Nov) warns against incompatible sector-specific frameworks and plans regional standards work in 2027 (source: 2026-11-06-ai-agent-identity-news.md). See [[singapore-ai-agent-policy]].

## 2026-11-11: Agent Name Service launches as a Linux Foundation project

- The Linux Foundation announced (10 Nov) that **Agent Name Service (ANS)** has launched as a foundation project, formalising a June announcement of intent. ANS uses DNS and certificate-based signals for agent identity, verification and discovery; its seven-document specification covers naming and registration, versioning, DNS publication, log auditing, integrity monitoring and agent-to-agent authentication, under a technical steering committee. The issuer reports eleven supporting organisations and early interoperability work with AGNTCY and Agentic Resource Discovery (source: 2026-11-11-ai-agent-identity-news.md, citing [Linux Foundation — Agent Name Service launch, via PR Newswire](https://www.prnewswire.com/news-releases/linux-foundation-welcomes-agent-name-service-to-bring-verifiable-identity-and-discovery-to-ai-agents-302935151.html), primary issuer release, not independent reporting).
- **Status and layer**: open, foundation-governed identity infrastructure rather than a proprietary product — but not a government scheme, statutory requirement or final IETF/ISO standard; adoption claims are untested. Consistent with this page's recurring finding, identity/discovery does not by itself establish delegated permission or accountability ([[agent-authorization-and-delegation]]). See [[2026-11-11-ai-agent-identity-news]].

## 2026-11-13 / 2026-11-16: CAICT project noted; capability-token and consent research

- A CAICT agent-collaboration and MCP application-security standards project was surfaced, but its initiation traces to a 3 Nov ministry plan and the accessible text shows no approval or final standard; the report did not count it as new (source: 2026-11-13-ai-agent-identity-news.md, citing [CAICT](https://aihub.caict.ac.cn/docs/TCS5VZ6QmVGR)). Status **needs verification**. See [[china-ai-agent-policy]].
- Research relevant to this layer: AgentCap enforces short-lived capability tokens at an MCP wrapper; BluePhishing shows consent abuse against Microsoft Entra agent identity blueprints (source: 2026-11-16-ai-agent-identity-news.md). See [[research]].

## 2026-11-18: Singapore on interoperable Know Your Agent and DNS-based verification

Singapore's government named **interoperable Know Your Agent** arrangements and cross-organization trusted-transaction testing as collaboration priorities, and said IMDA is exploring **DNS-based cross-platform agent verification** (source: 2026-11-18-ai-agent-identity-news.md, citing [MDDI](https://www.mddi.gov.sg/newsroom/keynote-address-by-sms-tan-kiat-how-at-the-unveiling-of-stablex-agentic-network/), primary). This is exploratory government work, not a selected standard; whether it relates to the Linux Foundation's DNS-based Agent Name Service (2026-11-11 above) is not stated and **needs verification**. See [[singapore-ai-agent-policy]] and [[2026-11-18-ai-agent-identity-news]].

## 2026-11-19: MAS plans a common agent verification protocol

The next phase of MAS's SAFR programme would develop a **common protocol** for financial institutions to verify who an agent represents, what it is authorized to do and what provenance assurances exist, tested alongside an Agentic Money Sandbox (source: 2026-11-19-ai-agent-identity-news.md, citing [MAS managing director's keynote, paras 49–62](https://www.mas.gov.sg/news/speeches/2026/keynote-address-by-md-at-the-singapore-fintech-festival-2026) and [MAS and Future of Finance Institute announcement](https://www.mas.gov.sg/news/media-releases/2026/mas-and-future-of-finance-institute-set-out-initiatives-in-support-of-national-ai-missions), primary). Protocol development, not a finalized standard; a sector-level (finance) counterpart to the interoperable Know Your Agent priority recorded on 2026-11-18. See [[singapore-ai-agent-policy]] and [[2026-11-19-ai-agent-identity-news]].

## 2026-11-20: IETF agentproto requirements draft; signed authorization-evidence records

- **IETF agentproto, -00 (primary working-group draft)**: *Agentic AI Use Cases and Requirements* proposes baseline requirements for mutual authentication, checking credentials at use, propagating withdrawal of authority through delegation chains, explicit reporting when an action exceeds delegated scope, and addresses privacy risks of persistent identifiers (source: 2026-11-23-ai-agent-identity-news.md, citing [draft-ietf-agentproto-usecases-requirements-00](https://datatracker.ietf.org/doc/draft-ietf-agentproto-usecases-requirements/00/), primary). Guides future protocol design; not an RFC, a universal identity standard or a legal duty, and does not show existing agents comply.
- **WIMSE authorization-evidence profile, rev. 02 (individual draft)**: a signed Permit for a pre-execution decision paired with a Closure Record of dispatch evidence, linking workload identity and delegated-subject context to parent–child authorization records (source: 2026-11-23-ai-agent-identity-news.md, citing [draft-munoz-wimse-authorization-evidence-02](https://www.ietf.org/ietf-ftp/internet-drafts/draft-munoz-wimse-authorization-evidence-02.html), primary). Separates "agent is identifiable" from "this action was permitted". Detailed on [[research]].
- Open question: how agentproto's requirements relate to WIMSE AIMS, Agent Name Service and the agent URI draft is not addressed in the source (needs verification).

## 2026-11-23: OAuth 2.0 over the Agent Transfer Protocol (individual draft)

Chris Hood's individual Internet-Draft proposes a profile for carrying OAuth 2.0 over the Agent Transfer Protocol (AGTP): a token is bound to the agent that can prove control of the corresponding key, and a subagent needing direct access obtains its **own** token through an exchange that checks the delegation chain (source: 2026-11-24-ai-agent-identity-news.md, citing [IETF Datatracker](https://datatracker.ietf.org/doc/draft-hood-oauth-over-agtp/) and [IETF publication notice](https://mailarchive.ietf.org/arch/msg/i-d-announce/Q8920rfXTc-vn0Ba9LhszZkvVDA/), primary, 23 Nov 18:02 UTC). An individual submission, not an endorsed IETF standard or RFC. Relates to the agentproto requirement to propagate authority through delegation chains (2026-11-20 above); whether AGTP itself is recorded elsewhere in this wiki or has working-group status **needs verification**. See [[2026-11-24-ai-agent-identity-news]].

## 2026-11-30: OAuth delegation gap analysis; TIP v1.10; China's identity-interoperability provisions

- **IETF individual draft — Delegation for Agentic AI in OAuth-Based Architectures (-00, 25 Nov)**: requirements and gap analysis on verifying grant origin and limits across independent services, chain-wide revocation and audit attribution (source: 2026-11-30-ai-agent-identity-news.md, citing [IETF Datatracker](https://datatracker.ietf.org/doc/draft-cea-list-vaultys-oauth-agent-deleg-reqs-gaps/00/), primary). Not an RFC. Overlaps the agentproto requirement to propagate withdrawal of authority through delegation chains (2026-11-20 above) and the OAuth-over-AGTP per-subagent tokens (2026-11-23 above); the drafts' relationship **needs verification**.
- **TIP for AI Agents v1.10 (The AI Lab, 29 Nov)**: identifier tied to a verified operator, separate mandate, signed receipts; revision ends mandates signed with a replaced key (source: 2026-11-30-ai-agent-identity-news.md, citing [The AI Lab](https://theailab.org/whitepaper/tip-for-ai-agents), primary). Publisher-led specification, not a recognized standard; agent-record registration pending.
- **China CAC distributed digital-identity provisions (27 Nov)**: national interoperability and mutual-recognition rules for identifiers, keys and verifiable credentials, with Article 34 encouraging use for agent identification and cross-agent trust (source: 2026-11-30-ai-agent-identity-news.md, citing [CAC](https://www.cac.gov.cn/2026-11/27/c_1797537998148556.htm), primary). Not a standalone agent-interconnection standard. See [[china-ai-agent-policy]].
- Detailed research entries on [[research]].

## 2026-12-01: FG-TIDA draft charter on cross-border credentials; AWS SPIFFE-based agent identities; G7 HAIP findings

- **ITU FG-TIDA draft charter v0.3 (recorded 1 Dec; primary contribution)**: revised at the Paris meeting; proposes a framework for authorities to recognize agent credentials issued in other jurisdictions, trace responsibility to the agent's operator, revoke participation subject to due process, and limit disclosure of a requester's identity to authorized verifiers. Submitted, **awaiting approval** (source: 2026-12-02-ai-agent-identity-news.md, citing [FG-TIDA draft charter, version 0.3](https://tida-datatracker.org/doc/fg-tida-contribution-73/), primary). The first concrete text on the cross-border mutual-recognition goal noted as an open question since the 2026-09-18 launch (above); how it would interact with national schemes still **needs verification**.
- **AWS agent and workload identity preview (1 Dec)**: runtime-attested identities for individual agents sharing an IAM role, with short-lived SPIFFE-based credentials — a large-cloud implementation of SPIFFE for agents (source: 2026-12-02-ai-agent-identity-news.md, citing [AWS — Agent and workload identity preview](https://aws.amazon.com/jp/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/), primary company announcement).
- **OECD.AI on G7 HAIP 2.0 reports (1 Dec)**: 8 of 26 organisations building or deploying agents assess risks from interactions among agents; 5 describe how they monitor them; some use distinct identities and permissions per agent (source: 2026-12-02-ai-agent-identity-news.md, citing [OECD.AI — Early findings from HAIP 2.0](https://oecd.ai/en/wonk/governing-agentic-ai-early-findings-from-the-haip-2-0-reporting-framework), primary analysis of voluntary self-reports).
- **Korea agent-payments pilot (1 Dec)** aims at shared authentication/approval specifications (source: 2026-12-03-ai-agent-identity-news.md, citing [Yonhap News Agency](https://www.yna.co.kr/view/AKR20261202082600017?section=economy/all), secondary). See [[south-korea-ai-agent-policy]].

## 2026-12-07: agent passport draft; session-scoped authorization rev. 02; TIP v1.12

- **draft-le-agent-passport-03 (individual Internet-Draft, dated 5 Dec)**: signed passport binding agent key and software build to an accountable controller; narrowing delegation receipts; audit distinguishes confirmed from stale revocation status ((source: 2026-12-07-ai-agent-identity-news.md, citing [revision 03](https://www.ietf.org/archive/id/draft-le-agent-passport-03.html) and [Datatracker history](https://datatracker.ietf.org/doc/draft-le-agent-passport/history/), primary). Intended Standards Track; individual proposal only.
- **draft-pandey-agent-identity rev. 02 (6 Dec)**: sponsor-bound sessions; per-call check against agent ∩ sponsor ∩ session permissions; informational ((source: 2026-12-07-ai-agent-identity-news.md, citing [Datatracker](https://datatracker.ietf.org/doc/draft-pandey-agent-identity/), primary). Revises the November proposal promoted on the WIMSE list ([[2026-11-26-ai-agent-identity-news]]).
- **TIP for AI Agents v1.12 (6 Dec)**: adds separate-device approval per high-risk action, following v1.10 (above); registration and client-side approval pending ((source: 2026-12-07-ai-agent-identity-news.md, citing [The AI Lab](https://theailab.org/whitepaper/tip-for-ai-agents), primary). Publisher-led, not a recognized standard.
- **WEF "Unit of Governance"** names cross-organizational revocation as an open question — echoing the chain-wide revocation gap in the OAuth delegation gap analysis (2026-11-30 above) ((source: 2026-12-07-ai-agent-identity-news.md, citing [WEF](https://reports.weforum.org/docs/The_Unit_of_Governance_2026.pdf#page=3), primary).
- Detailed entries on [[research]].

## 2026-12-07 to 2026-12-08: portable agent context pledge; Eclipse AI Registry; Agentic Insurance Protocol draft

- **Interoperable Context letter (OpenAI, Notion, Microsoft, NVIDIA; updated 7 Dec)**: commitment to develop standards for moving selected information (knowledge bases, instructions, skills, agent-to-agent documents) across agents, with memories and internal state allowed to stay private (source: 2026-12-08-ai-agent-identity-news.md, citing [Interoperable Context letter](https://interoperable-context.org/letter), primary; [Reuters, via Yahoo](https://tech.yahoo.com/ai/articles/nvidia-openai-microsoft-form-consortium-173107793.html), secondary). Voluntary; no identity credential or authorization protocol. See [[united-states-ai-agent-policy]].
- **Eclipse Foundation AI Registry (beta, 8 Dec)**: registry of MCP servers, skills, plugins, A2A agents and sandbox extensions with provenance and **pluralistic trust** — each organization picks whose approval decisions to recognize (source: 2026-12-09-ai-agent-identity-news.md, citing [Eclipse Foundation announcement](https://newsroom.eclipse.org/news/announcements/eclipse-foundation-launches-vendor-neutral-ai-registry-bring-transparency-and), primary). Component discovery and trust, distinct from agent identity — consistent with this page's recurring discovery-vs-identity distinction. See [[european-union-ai-agent-policy]].
- **Agentic Insurance Protocol draft 0.1 (8 Dec)**: open-source, domain-specific protocol (licensing/eligibility checks, recorded buyer confirmations), joining EMVCo-style payments work as a sector-specific effort (source: 2026-12-09-ai-agent-identity-news.md, citing [EQS release via TradingView](https://www.tradingview.com/news/eqs:4ba8548be094b:0-insurance-and-technology-partners-introduce-agentic-insurance-protocol/), primary issuer release). Private proposal.
- **Japan Gennai agent standard** is a platform governance standard, not an interoperability standard (source: 2026-12-09-ai-agent-identity-news.md, citing [Digital Agency announcement and standard](https://www.digital.go.jp/policies/genai/agent-safety-standard)). See [[japan-ai-agent-policy]].

## 2026-12-16: UK OfDIA to take delegated-authority evidence into international standards work

The UK Office for Digital Identities and Attributes plans to explore machine-readable evidence of agent mandates (grantor, task, limits, expiry, traceable onward delegation) through its international standards engagement, building on existing digital identity certification practice (source: 2026-12-17-ai-agent-identity-news.md, citing [OfDIA policy blog](https://enablingdigitalidentity.blog.gov.uk/2026/12/16/who-gave-the-ai-permission-building-trust-in-an-agentic-world/), primary; exploratory). See [[united-kingdom-ai-agent-policy]] and [[2026-12-17-ai-agent-identity-news]].

## 2026-12-21: Open Banking AI-client signal; draft-pandey-agent-identity rev. 03

- **UK Open Banking interim guidance (18 Dec; primary)**: an optional request signal for AI-client involvement and an optional persistent identifier for the customer's agent connection — a disclosure convention, explicitly not agent authentication or proof of authorization; voluntary (source: 2026-12-21-ai-agent-identity-news.md, citing [Open Banking Limited announcement](https://www.openbanking.org.uk/news/supporting-the-use-of-ai-agents-in-open-banking/) and [interim guidance](https://docs.openbanking.org.uk/docs/good-practice-guidance-regarding-the-use-of-ai-agents)). See [[united-kingdom-ai-agent-policy]].
- **draft-pandey-agent-identity rev. 03 (16 Dec; individual draft, no IETF endorsement)**: Appendix B constrains onward delegation — child agents within the parent's tools, budget and time window; spending charged against every upstream budget; single-use approvals (source: 2026-12-21-ai-agent-identity-news.md, citing [draft-pandey-agent-identity-03, Appendix B](https://datatracker.ietf.org/doc/html/draft-pandey-agent-identity-03#appendix-B)). Progression from rev. 02 (2026-12-07 section above). See [[research]].

## 2026-12-23: DNS-anchored durable agent identity (individual draft, rev. 02)

*DNS-Anchored Durable Identity for AI Agents*, revision 02, proposes using the DNS domain of an **accountable organization or person** as a durable identity anchor for an agent, with references to its verification material, lifecycle history and status (source: 2026-12-24-ai-agent-identity-news.md, citing [draft-ihsanullah-dnsid-02](https://www.ietf.org/ietf-ftp/internet-drafts/draft-ihsanullah-dnsid-02.html) and [IETF Datatracker history](https://datatracker.ietf.org/doc/draft-ihsanullah-dnsid/history/), primary, 23 Dec). It would help a verifier identify who stands behind an agent; it would not by itself prove that a user authorized a particular action. **Status**: an individual Internet-Draft, not an adopted IETF standard. First appearance of this draft in the wiki; the report does not say what changed from earlier revisions.

Other DNS-based work recorded here: Agent Name Service (2026-11-11 above) and IMDA's exploration of DNS-based verification (2026-11-18 above). The report states no link between them and this draft. See [[ai-agent-identity]] and [[2026-12-24-ai-agent-identity-news]].

## 2026-12-28: self-certifying identity and capability-based delegation (Internet-Draft, rev. 01)

*Self-Certifying Identity and Capability-Based Delegation for Autonomous AI Agents*, revision 01, by Duda and colleagues, separates the check on who an agent is from the check on what it may delegate. The receiving agent would verify, before carrying out a task, that the requesting agent may both perform the task and pass it on (source: 2026-12-28-ai-agent-identity-news.md, citing [draft-duda-agent-id-framework-01](https://www.ietf.org/ietf-ftp/internet-drafts/draft-duda-agent-id-framework-01.html), primary, 26 Dec). **Status**: an informational Internet-Draft, not an adopted IETF standard. First appearance of this draft in the wiki; the report does not say what changed from the earlier revision.

It covers a different question from the DNS-anchored identity draft (2026-12-23 above), which addresses who stands behind an agent. The report states no link between the two. See [[research]] and [[2026-12-28-ai-agent-identity-news]].

## Related pages

- [[ai-agent-identity]]
- [[agent-authorization-and-delegation]]
- [[estonia-ai-agent-id]]
- [[united-states-ai-agent-policy]]
- [[2026-09-07-ai-agent-identity-news]]
- [[2026-09-08-ai-agent-identity-news]]
- [[2026-09-09-ai-agent-identity-news]]
- [[2026-09-14-ai-agent-identity-news]]
- [[2026-09-16-ai-agent-identity-news]]
- [[2026-09-18-ai-agent-identity-news]]
- [[2026-09-21-ai-agent-identity-news]]
- [[2026-09-25-ai-agent-identity-news]]
- [[2026-09-28-ai-agent-identity-news]]
- [[2026-09-29-ai-agent-identity-news]]
- [[australia-ai-agent-policy]]
- [[united-kingdom-ai-agent-policy]]
- [[research]]
- [[2026-10-12-ai-agent-identity-news]]
- [[2026-10-21-ai-agent-identity-news]]
- [[2026-10-26-ai-agent-identity-news]]
- [[2026-10-27-ai-agent-identity-news]]
- [[2026-11-09-ai-agent-identity-news]]
- [[china-ai-agent-policy]]
- [[singapore-ai-agent-policy]]
- [[2026-11-11-ai-agent-identity-news]]
- [[2026-11-13-ai-agent-identity-news]]
- [[2026-11-16-ai-agent-identity-news]]
- [[2026-11-18-ai-agent-identity-news]]
- [[2026-11-19-ai-agent-identity-news]]
- [[2026-11-23-ai-agent-identity-news]]
- [[2026-11-24-ai-agent-identity-news]]
- [[2026-11-30-ai-agent-identity-news]]
- [[2026-12-02-ai-agent-identity-news]]
- [[2026-12-03-ai-agent-identity-news]]
- [[south-korea-ai-agent-policy]]
- [[2026-12-07-ai-agent-identity-news]]
- [[european-union-ai-agent-policy]]
- [[japan-ai-agent-policy]]
- [[2026-12-08-ai-agent-identity-news]]
- [[2026-12-09-ai-agent-identity-news]]
- [[2026-12-17-ai-agent-identity-news]]
- [[2026-12-24-ai-agent-identity-news]]
- [[2026-12-28-ai-agent-identity-news]]
