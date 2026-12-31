# AI Agent Identity

**Summary**: The emerging concept of giving AI agents their own verifiable digital identity — separate from, but bound to, the human, company, or institution they act for — so their actions can be scoped, authorized, and audited.

**Sources**: 2026-09-04-ai-agent-identity-news.md, 2026-09-07-ai-agent-identity-news.md, 2026-09-08-ai-agent-identity-news.md, 2026-10-26-ai-agent-identity-news.md, 2026-10-27-ai-agent-identity-news.md, 2026-10-28-ai-agent-identity-news.md, 2026-10-29-ai-agent-identity-news.md, 2026-10-30-ai-agent-identity-news.md, 2026-11-02-ai-agent-identity-news.md, 2026-11-04-ai-agent-identity-news.md, 2026-11-05-ai-agent-identity-news.md, 2026-11-06-ai-agent-identity-news.md, 2026-11-09-ai-agent-identity-news.md, 2026-11-11-ai-agent-identity-news.md, 2026-11-12-ai-agent-identity-news.md, 2026-11-13-ai-agent-identity-news.md, 2026-11-16-ai-agent-identity-news.md, 2026-11-18-ai-agent-identity-news.md, 2026-11-19-ai-agent-identity-news.md, 2026-11-23-ai-agent-identity-news.md, 2026-11-24-ai-agent-identity-news.md, 2026-11-25-ai-agent-identity-news.md, 2026-11-27-ai-agent-identity-news.md, 2026-11-30-ai-agent-identity-news.md, 2026-12-01-ai-agent-identity-news.md, 2026-12-02-ai-agent-identity-news.md, 2026-12-03-ai-agent-identity-news.md, 2026-12-04-ai-agent-identity-news.md, 2026-12-07-ai-agent-identity-news.md, 2026-12-08-ai-agent-identity-news.md, 2026-12-09-ai-agent-identity-news.md, 2026-12-10-ai-agent-identity-news.md, 2026-12-11-ai-agent-identity-news.md, 2026-12-14-ai-agent-identity-news.md, 2026-12-15-ai-agent-identity-news.md, 2026-12-16-ai-agent-identity-news.md, 2026-12-17-ai-agent-identity-news.md, 2026-12-18-ai-agent-identity-news.md, 2026-12-21-ai-agent-identity-news.md, 2026-12-22-ai-agent-identity-news.md, 2026-12-23-ai-agent-identity-news.md, 2026-12-24-ai-agent-identity-news.md, 2026-12-25-ai-agent-identity-news.md, 2026-12-28-ai-agent-identity-news.md, 2026-12-29-ai-agent-identity-news.md, 2026-12-30-ai-agent-identity-news.md

**Last updated**: 2026-12-30

---

As AI agents increasingly act on behalf of people and organizations (browsing, filling forms, preparing documents, initiating payments), several governments and standards bodies are converging on the idea that agents need a first-class identity distinct from shared credentials or a human's own login.

## Core elements described across sources

- **A unique identifier or credential** for the agent itself, rather than the agent silently reusing a human's password or API key (source: 2026-09-04-ai-agent-identity-news.md).
- **Binding to a responsible party** — the identity is tied back to the person, company, or institution that authorized the agent, so actions remain traceable (source: 2026-09-04-ai-agent-identity-news.md).
- **Scoped, limited permissions** rather than full delegation of a user's rights — see [[agent-authorization-and-delegation]] (source: 2026-09-04-ai-agent-identity-news.md).
- **Auditability** — actions taken by the agent should be logged and attributable (source: 2026-09-04-ai-agent-identity-news.md).

## 2026-09-08 refinement: linked identity, not agent personhood

Estonia's public correction sharpened this concept materially. Giving an agent a *first-class identity* does not have to mean giving it a *human-style legal identity*: Estonia will not issue personal identification codes to agents, and instead links an agent to the person it represents, with liability staying human (source: 2026-09-08-ai-agent-identity-news.md, citing [ERR News](https://news.err.ee/1610132113/ai-agents-will-not-get-estonian-id-codes-and-responsibility-will-stay-with-humans)). See [[estonia-ai-agent-id]].

A related distinction from the standards side: **discovery**, **authentication**, **authorization**, and **accountability** are separate layers, and proposals that appear to disagree sometimes address different ones (source: 2026-09-07-ai-agent-identity-news.md, citing [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-ietf-agent-identity-standards-20260902-csa/)). See [[agent-standards-and-interoperability]].

## Where this is happening

- [[estonia-ai-agent-id]] — the most concrete national programme; note the 2026-09-08 correction withdrawing the "AI personal identification code" framing.
- [[agent-standards-and-interoperability]] — the technical layer: OWASP ACS, IETF DAWN, WIMSE, SPIFFE, OAuth delegation.
- [[united-states-ai-agent-policy]] — NIST guidance pointing to OAuth 2.0 and SPIFFE as existing building blocks.
- [[china-ai-agent-policy]] — a national standard covering identity management for interconnected agents.
- [[singapore-ai-agent-policy]] — a sandbox finding that identity/authentication infrastructure isn't yet ready for agents.
- [[malaysia-ai-agent-policy]] — framing agents as "non-human identities" in need of legal accountability structures.

## Open questions

- **Partly answered (2026-09-08)**: on whether proposals have moved beyond the advisory stage — Estonia's Aruait now has a published scope and named deliverables (Identity 2.0, a trust registry, interoperability standards, a service-to-service pilot), though no deployed system is yet described (source: 2026-09-08-ai-agent-identity-news.md, citing [RIA](https://ria.ee/en/state-information-system/artificial-intelligence/reason-reserve-aruait)). The status of the other jurisdictions still needs verification.
- **Still open**: how agent identities interoperate across jurisdictions. Estonia lists interoperability standards as a goal, but no source describes cross-border recognition — needs verification.
- **New (2026-09-08)**: how a national trust registry relates to workload-identity standards such as SPIFFE is unaddressed in all sources so far.

## 2026-10-26: corporate agent identifiers

SK Telecom's first AI Governance Report reportedly gives agents employee ID numbers and named human supervisors, with a developing lifecycle from identification to retirement — an operator-level model of identity tied to human responsibility, not a government code (source: 2026-10-26-ai-agent-identity-news.md, citing [Seoul Economic Daily](https://en.sedaily.com/technology/2026/10/26/sk-telecom-issues-first-ai-governance-report)). See [[south-korea-ai-agent-policy]]. The IETF draft draft-burls-mtac-01 likewise separates verifiable agent identity from permission to act (see [[agent-standards-and-interoperability]]).

## 2026-10-27: identity vs authentication and authority

Cybernetica's Arne Ansper distinguishes legal personhood from technical identity and says an agent number alone is not enough without authentication and authority limits (interviewee assessment) (source: 2026-10-27-ai-agent-identity-news.md, citing [ERR](https://www.err.ee/1610177347/cybernetica-arendusjuht-me-ei-tohi-ai-agentidega-oma-e-riiki-tuksi-keerata)); see [[estonia-ai-agent-id]]. IBM's Agent Identity going generally available is a vendor-level model pairing an agent inventory (ownership, lifecycle) with delegated, task-scoped tokens (vendor claims) (source: 2026-10-27-ai-agent-identity-news.md, citing [IBM](https://www.ibm.com/new/announcements/ibm-agent-identity-is-now-generally-available-building-trust-for-the-agentic-era)); see [[agent-standards-and-interoperability]].

## 2026-10-28: NIST tenets

NIST proposes that each agent have a distinct, cryptographically verifiable identity linked to the person or organization initiating tasks (source: 2026-10-28-ai-agent-identity-news.md, citing [NIST](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems)). Consistent with the linked-identity model above. See [[united-states-ai-agent-policy]].

## 2026-10-29: "Know-your-agent" floated by CFTC

CFTC Chairman Selig floated "know-your-agent" checks and asked whether agent developers should register, in remarks on 28 October. Discussion only, not a requirement (source: 2026-10-29-ai-agent-identity-news.md, citing [CFTC](https://www.cftc.gov/PressRoom/SpeechesTestimony/opaselig14)). See [[united-states-ai-agent-policy]].

## Update 2026-10-30

A disputed WIRED report ties agent permissions and credential handling to contractor accountability in a US defense setting; see [[united-states-ai-agent-policy]] (source: 2026-10-30-ai-agent-identity-news.md, citing [WIRED](https://www.wired.com/story/a-defense-contractor-gave-their-personal-ai-agent-access-to-a-secure-pentagon-system/)). Estonia: no change.

## Update 2026-11-04

HKMA's Project SAGE names agent identity, delegated-authority verification and Know Your Agent as a regulatory work area ([[china-ai-agent-policy]]; source: 2026-11-04-ai-agent-identity-news.md, citing [HKMA](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-4/)). UK regulators' DRCF statement stresses deployer accountability ([[united-kingdom-ai-agent-policy]]; source: 2026-11-02-ai-agent-identity-news.md). Estonia: no change.

## Update 2026-11-09

Between 4 and 9 Nov: nine countries signed the Tallinn "Agentic State" declaration, centred on a named natural person behind public-sector agents (non-binding; 2026-11-06-ai-agent-identity-news.md); the OCC and CAC published consequence-scaled oversight and trust-framework material without agent-ID mandates (2026-11-05-ai-agent-identity-news.md); Singapore and the Zetrix/CAICT pilot explored cross-border agent verification (2026-11-06-ai-agent-identity-news.md); the UK named a National Agentic Security Unit (2026-11-09-ai-agent-identity-news.md). Still no jurisdiction shown to have enacted agent identity codes beyond what is recorded on [[estonia-ai-agent-id]] and [[china-ai-agent-policy]].

## Update 2026-11-11

Estonia's cabinet discussed (10 Nov) a draft Public Information Act § 43(10) amendment creating a legal basis for registering person-linked AI agent codes — discussion only, no approved or submitted bill (source: 2026-11-11-ai-agent-identity-news.md, citing [Government of Estonia — Cabinet meeting agenda, 10 November 2026, item 4](https://valitsus.ee/uudised/valitsuse-kabinetinoupidamise-paevakord-10-november-2026)); see [[estonia-ai-agent-id]]. The Linux Foundation launched Agent Name Service, an open DNS/certificate-based agent identity and discovery project — issuer claims, not a standard or mandate (source: 2026-11-11-ai-agent-identity-news.md, citing [Linux Foundation — Agent Name Service launch, via PR Newswire](https://www.prnewswire.com/news-releases/linux-foundation-welcomes-agent-name-service-to-bring-verifiable-identity-and-discovery-to-ai-agents-302935151.html)); see [[agent-standards-and-interoperability]]. Still no jurisdiction shown to have enacted agent identity codes.

## Update 2026-11-12 to 2026-11-16

- **Estonia**: the government approved the agent-code bill (12 Nov); the ministry says the person-linked code confers no independent rights and that the initial "digital identity" framing was abandoned (source: 2026-11-13-ai-agent-identity-news.md, citing [Ministry](https://mkm.ee/uudised/valitsus-kiitis-heaks-tehisaruagentide-agendikoodi-loomise)). RIA says whether there is one code per person or per agent is still open (source: 2026-11-16-ai-agent-identity-news.md, citing [TV3](https://www.tv3.ee/tv3telekanal/tv3-uudised/tv3-uudised-agendikoodi-eelnou-lubab-tehisaru-eesti-e-teenustesse-kuid-vastutust-ei-muuda/)). The move from "digital identity" to "identifying code without rights" is a clear example of separating identification from authority. See [[estonia-ai-agent-id]].
- **UK**: a Bank of England FPC member links unique agent identities to audit trails and revocation and reads existing algorithm-identification rules as covering AI trading agents (speech, not a rule) (source: 2026-11-12-ai-agent-identity-news.md, citing [Bank of England](https://www.bankofengland.co.uk/speech/2026/november/jon-hall-speech-at-cf-imperial-workshop)). See [[united-kingdom-ai-agent-policy]].
- **Research**: BluePhishing shows that a distinct agent identity does not make the consent that established its authority trustworthy (source: 2026-11-16-ai-agent-identity-news.md). See [[research]].

## Update 2026-11-18

- **Estonia**: the agent-code bill was accepted into Riigikogu proceedings as bill 1092 SE (17 Nov; Constitutional Committee leads) — a legislative step, not enactment (source: 2026-11-18-ai-agent-identity-news.md, citing [Riigikogu](https://www.riigikogu.ee/pressiteated/menetlusse-voeti-eelnou-toostusheite-seaduse-muutmiseks/)). Estonia remains the closest jurisdiction to a statutory agent identity code, but none is yet enacted. See [[estonia-ai-agent-id]].
- **Singapore**: the government frames agent identity as verifying an agent *and its accountable principal*, distinct from authorizing actions, and prioritizes interoperable Know Your Agent arrangements (source: 2026-11-18-ai-agent-identity-news.md, citing [MDDI](https://www.mddi.gov.sg/newsroom/keynote-address-by-sms-tan-kiat-how-at-the-unveiling-of-stablex-agentic-network/)). See [[singapore-ai-agent-policy]].

## Update 2026-11-19

- **Singapore**: MAS's planned SAFR common protocol would let financial institutions verify who an agent represents, what it is authorized to do and its provenance — identity bound to principal, authority and provenance in one check (source: 2026-11-19-ai-agent-identity-news.md, citing [MAS managing director's keynote, paras 49–62](https://www.mas.gov.sg/news/speeches/2026/keynote-address-by-md-at-the-singapore-fintech-festival-2026), primary; planned, not final). See [[singapore-ai-agent-policy]].
- **UK**: HM Treasury describes work on agent identity and delegated authority in financial services (source: 2026-11-19-ai-agent-identity-news.md, citing [Lords written answer HL4984](https://questions-statements.parliament.uk/written-questions/detail/2026-11-04/HL4984), primary). See [[united-kingdom-ai-agent-policy]].
- **Estonia**: no change; bill 1092 SE remains in proceedings, not enacted (source: 2026-11-19-ai-agent-identity-news.md). Still no jurisdiction shown to have enacted agent identity codes.

## Update 2026-11-23

- **Identity vs authority, again**: the Munoz WIMSE authorization-evidence draft (rev. 02) and the Agent Trust Infrastructure preprint both separate establishing an agent's identity (workload identity, organizational certificates, attestation) from checking whether a given action is authorized (source: 2026-11-23-ai-agent-identity-news.md, citing [IETF draft](https://www.ietf.org/ietf-ftp/internet-drafts/draft-munoz-wimse-authorization-evidence-02.html) and [arXiv:2611.23202](https://arxiv.org/abs/2611.23202), primary proposals). See [[research]].
- **Identity linked to legal persons**: Blycha et al. propose registering AI systems as objects linked to identified legal persons (source: 2026-11-23-ai-agent-identity-news.md, citing [arXiv:2611.25985](https://arxiv.org/abs/2611.25985)) — a proposal, consistent with the "linked identity, not personhood" refinement above.
- **Privacy of persistent identifiers**: the IETF agentproto -00 draft flags privacy risks from persistent agent identifiers (source: 2026-11-23-ai-agent-identity-news.md, citing [IETF Datatracker](https://datatracker.ietf.org/doc/draft-ietf-agentproto-usecases-requirements/00/), primary).
- **Estonia**: no change; bill 1092 SE remains in proceedings, not enacted (source: 2026-11-23-ai-agent-identity-news.md). Still no jurisdiction shown to have enacted agent identity codes.

## Update 2026-11-24

- **Key-bound agent credentials**: the OAuth-over-AGTP individual draft ties a token to the agent that proves control of a key — an identity-binding mechanism at the protocol level (source: 2026-11-24-ai-agent-identity-news.md, citing [IETF Datatracker](https://datatracker.ietf.org/doc/draft-hood-oauth-over-agtp/), primary; individual draft).
- **Estonia**: bill 1092 SE listed as sent to first reading — still not enacted (source: 2026-11-24-ai-agent-identity-news.md, citing [Riigikogu](https://www.riigikogu.ee/tegevus/eelnoud/3257efe0-f7c9-42c1-bf63-bb9b4c5188ec/avaliku-teabe-seaduse-taiendamise-seadus-agendikood/)). Still no jurisdiction shown to have enacted agent identity codes.
- **UAE Mira**: a government agent for identity-document renewals (Emirates ID, passport), but no agent-identity scheme is described (source: 2026-11-24-ai-agent-identity-news.md). See [[united-arab-emirates-ai-agent-policy]].

## Update 2026-11-25

- **Identifying a customer's agent (UK FCA)**: the FCA now asks financial firms how they will identify a customer's agent and verify consent — identity framed as a precondition for delegated financial activity (source: 2026-11-25-ai-agent-identity-news.md, citing [FCA](https://www.fca.org.uk/firms/innovation/ai-approach/agentic-ai), primary; expectations, no standard). See [[united-kingdom-ai-agent-policy]].
- **Establishing agent identity in trials (Singapore PathFin.ai)**: trials tested establishing an agent's identity and whom it represents before requests reach a bank (source: 2026-11-25-ai-agent-identity-news.md, citing [Fintech News Singapore](https://fintechnews.sg/142186/ai/pathfin-ai-agentic-payments-safeguards-mas/), secondary). See [[singapore-ai-agent-policy]].
- **Estonia**: no change; still no jurisdiction shown to have enacted agent identity codes (source: 2026-11-25-ai-agent-identity-news.md).

## Update 2026-11-27

- **Identifiable agents with named owners (Papua New Guinea draft)**: the revised draft National AI Policy would require government agents to be identifiable and have a named human owner — identity bound to a responsible person and organisation (source: 2026-11-27-ai-agent-identity-news.md, citing [DICT consultation draft](https://www.ict.gov.pg/wp-content/uploads/2026/11/PNG_National_AI_Policy_Revised_09Nov2026-1.pdf), primary; draft). See [[papua-new-guinea-ai-agent-policy]].
- **Traceability "which agent, for whom, with what permissions" (UK FPC)**: the Bank of England FPC treats agent identity as part of a traceability triple linking agent, principal and permissions (source: 2026-11-27-ai-agent-identity-news.md, citing [FPC Record](https://www.bankofengland.co.uk/financial-policy-committee-record/2026/november-2026), primary). See [[united-kingdom-ai-agent-policy]].
- **Estonia**: no change; still no jurisdiction shown to have enacted agent identity codes (source: 2026-11-27-ai-agent-identity-news.md).

## Update 2026-11-30

- **Voluntary, credential-based agent identification (China)**: CAC's distributed digital-identity provisions (Article 34) encourage using identifiers, keys and verifiable credentials to identify agents; registration is voluntary after identity verification; no legal personality for agents; effective 1 March 2027 (source: 2026-11-30-ai-agent-identity-news.md, citing [CAC](https://www.cac.gov.cn/2026-11/27/c_1797537998148556.htm), primary). See [[china-ai-agent-policy]].
- **Persistent identity ≠ continuing authorization (research)**: Zhang and Zhang argue a materially changed agent may no longer be the subject the user authorized, even with the same identifier (source: 2026-11-30-ai-agent-identity-news.md, citing [arXiv:2607.23586v2](https://arxiv.org/abs/2607.23586v2)). See [[research]].
- **Identifier + operator + mandate + receipt (TIP v1.10)**: a publisher-led specification separates the agent identifier (tied to a verified operator) from a permissions mandate and signed receipts (source: 2026-11-30-ai-agent-identity-news.md, citing [The AI Lab](https://theailab.org/whitepaper/tip-for-ai-agents)). See [[agent-standards-and-interoperability]].
- **Estonia**: no change; still no jurisdiction shown to have enacted agent identity codes (source: 2026-11-30-ai-agent-identity-news.md).

## Update 2026-12-01 to 2026-12-03

- **Identity is checked separately from mandate (UK FCA)**: firms should check an agent's identity and mandate; agents disguising their identity is poor practice (source: 2026-12-01-ai-agent-identity-news.md, citing [FCA — Personal AI agents: good practice and areas for improvement](https://www.fca.org.uk/publications/good-and-poor-practice/personal-ai-agents), primary). See [[united-kingdom-ai-agent-policy]].
- **Per-agent attested identity in a major cloud (AWS preview)**: distinguishes individual agents sharing one IAM role; runtime attestation; SPIFFE-based short-lived credentials (source: 2026-12-02-ai-agent-identity-news.md, citing [AWS — Agent and workload identity preview](https://aws.amazon.com/jp/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/), primary company announcement).
- **Cross-border recognition of agent credentials (ITU FG-TIDA draft charter v0.3)**: recognition across jurisdictions, responsibility traced to the operator, due-process revocation, limited disclosure of requester identity; awaiting approval (source: 2026-12-02-ai-agent-identity-news.md, citing [FG-TIDA draft charter, version 0.3](https://tida-datatracker.org/doc/fg-tida-contribution-73/), primary). See [[agent-standards-and-interoperability]].
- **Unique cryptographic credential for financial agents (US witness proposal)**: Lead Bank testimony's Authorized Financial Agent category (source: 2026-12-03-ai-agent-identity-news.md, citing [committee release](https://financialservices.house.gov/news/documentsingle.aspx?DocumentID=411267), [hearing record](https://docs.house.gov/Committee/Calendar/ByEvent.aspx?EventID=119616) and [Khalili written testimony, p. 4](https://docs.house.gov/meetings/BA/BA00/20261202/119616/HHRG-119-BA00-Wstate-KhaliliE-20261202.pdf#page=4), primary; recommendation only). See [[united-states-ai-agent-policy]].
- **Estonia**: no change; no jurisdiction yet shown to have enacted agent identity codes (sources: 2026-12-01-ai-agent-identity-news.md; 2026-12-02-ai-agent-identity-news.md; 2026-12-03-ai-agent-identity-news.md).

## Update 2026-12-04

- **Distinguishing agent actions from human actions (New York DFS RFI)**: the regulator asks how firms tell agent actions apart from human ones and keep evidence of consumer authorization — an identification question framed through authorization (source: 2026-12-04-ai-agent-identity-news.md, citing [DFS request for information](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-Request-for-Information-Regarding-Consumer-Facing-Agentic-AI) and [DFS announcement](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr20261203), primary). See [[united-states-ai-agent-policy]] and [[agent-authorization-and-delegation]].
- **Estonia**: no change; bill 1092 SE still sent to first reading (source: 2026-12-04-ai-agent-identity-news.md).

## Update 2026-12-07

- **Distinct identity per agent, bound to an accountable controller**: recommended by the UTS Human Technology Institute agent checklist (Australia) and US House Oversight written testimony ("separate verified identities"), and specified technically in the agent-passport Internet-Draft, which binds an agent's key and software build to its controller ((source: 2026-12-07-ai-agent-identity-news.md, citing [UTS report](https://www.uts.edu.au/globalassets/shared-media/documents/research/hti/uts_hti-saga-report_web.pdf#page=37), [Rubin written testimony](https://oversight.house.gov/wp-content/uploads/2026/12/Rubin-Written-Testimony.pdf#page=7) and [draft-le-agent-passport-03](https://www.ietf.org/archive/id/draft-le-agent-passport-03.html), primary). See [[research]], [[united-states-ai-agent-policy]], [[australia-ai-agent-policy]].
- **Keys outside the agent**: Radanliev's post-quantum design keeps principal and issuer keys out of the agent's control ((source: 2026-12-07-ai-agent-identity-news.md, citing [Frontiers in Blockchain](https://www.frontiersin.org/journals/blockchain/articles/10.3389/fbloc.2026.1905568/pdf#page=1), primary).
- **EU**: first EU-level items recorded — see [[european-union-ai-agent-policy]].
- **Estonia**: no change; bill 1092 SE still sent to first reading ((source: 2026-12-07-ai-agent-identity-news.md).

## Update 2026-12-08 to 2026-12-09

- **Context portability is not identity**: the Interoperable Context pledge moves selected agent context between vendors but establishes no portable identity credential (source: 2026-12-08-ai-agent-identity-news.md, citing [Interoperable Context letter](https://interoperable-context.org/letter)). See [[agent-standards-and-interoperability]].
- **Identity of components, not just agents**: the Eclipse AI Registry records publisher, provenance and versions for MCP servers, skills, plugins and A2A agents, with organization-chosen trust (source: 2026-12-09-ai-agent-identity-news.md, citing [Eclipse Foundation announcement](https://newsroom.eclipse.org/news/announcements/eclipse-foundation-launches-vendor-neutral-ai-registry-bring-transparency-and), primary).
- **Role-based accountability on a government platform**: Japan's Gennai standard separates duties of users, administrators and developers of agents (source: 2026-12-09-ai-agent-identity-news.md, citing [Digital Agency announcement and standard](https://www.digital.go.jp/policies/genai/agent-safety-standard), primary). See [[japan-ai-agent-policy]].
- **Estonia**: no agent-code change; bill 1092 SE still sent to first reading. Lightyear's approval-gated assistant access is a company feature (source: 2026-12-09-ai-agent-identity-news.md). See [[estonia-ai-agent-id]].


## Update 2026-12-10

- No identity-specific development: today's items concern authority limits, liability and platform access rather than agent identifiers (source: 2026-12-10-ai-agent-identity-news.md). See [[2026-12-10-ai-agent-identity-news]] and [[agent-authorization-and-delegation]].
- **Estonia**: no agent-code change; bill 1092 SE still sent to first reading; an undated register "opinion" is unverified (source: 2026-12-10-ai-agent-identity-news.md). See [[estonia-ai-agent-id]].

## Update 2026-12-11

- **US**: House hearing testimony urges that federal agents be **identifiable and accountable** under the proposed AI INSIGHT Act (source: 2026-12-11-ai-agent-identity-news.md, citing [House hearing record](https://homeland.house.gov/hearing/not-if-but-when-frontier-ai-encryption-risks-and-americas-readiness-for-a-major-incident/) and [written testimony, section VI](https://docs.house.gov/meetings/HM/HM08/20261210/119613/HHRG-119-HM08-Wstate-OMaraS-20261210.pdf#page=6), primary; witness recommendation; Act not previously recorded here — needs verification). See [[united-states-ai-agent-policy]].
- **Estonia**: the Riigikogu registered an outgoing consultation letter on agent-code bill 1092 SE (letter dated 9 Dec; contents unverified); bill still sent to first reading (source: 2026-12-11-ai-agent-identity-news.md, citing [Riigikogu consultation record](https://www.riigikogu.ee/tegevus/dokumendiregister/dokument/44074e30-48c2-4668-9ab0-c82204eefdbe/)). See [[estonia-ai-agent-id]].
- Other items (LHV, RBI) concern authority limits rather than identifiers — see [[agent-authorization-and-delegation]] and [[2026-12-11-ai-agent-identity-news]].

## Update 2026-12-14 to 2026-12-15

- **Estonia**: agent-code bill 1092 SE (person-linked agent code) is scheduled for first reading on 16 December — not yet held (source: 2026-12-14-ai-agent-identity-news.md, citing [Riigikogu advance agenda](https://www.riigikogu.ee/pressiteated/riigikogu-eelinfo-14-20-detsembrini-2/)). See [[estonia-ai-agent-id]].
- **Australia**: expanded ASD/ACSC joint guidance now covers identity and access management for agentic AI services (voluntary) (source: 2026-12-14-ai-agent-identity-news.md, citing [updated joint guidance](https://www.cyber.gov.au/publication/careful-adoption-of-agentic-ai-services)). See [[australia-ai-agent-policy]].
- Other items (DFSA deployment, CMA WhatsApp directions, Korea's AI for All, Monday research) concern oversight, access and authority rather than agent identifiers — see [[agent-authorization-and-delegation]], [[2026-12-14-ai-agent-identity-news]] and [[2026-12-15-ai-agent-identity-news]].

## Update 2026-12-16

- No new agent-identifier development. Estonia's bill 1092 SE was on the 16 December agenda but not yet read at the report's cutoff (source: 2026-12-16-ai-agent-identity-news.md). See [[estonia-ai-agent-id]].
- UK loss-of-control implementation plans, a Korean consent step and Canada's threat assessment concern accountability and consent rather than identifiers — see [[agent-authorization-and-delegation]], [[canada-ai-agent-policy]] and [[2026-12-16-ai-agent-identity-news]].

## Update 2026-12-17 to 2026-12-18

- Estonia's person-linked agent-code bill 1092 SE **passed its first reading** on 16 December and is at the second-reading stage (amendments due 4 January 2027); not enacted (source: 2026-12-17-ai-agent-identity-news.md, citing [Riigikogu bill register](https://www.riigikogu.ee/tegevus/eelnoud/3257efe0-f7c9-42c1-bf63-bb9b4c5188ec/avaliku-teabe-seaduse-taiendamise-seadus-agendikood/); reconfirmed 2026-12-18-ai-agent-identity-news.md). See [[estonia-ai-agent-id]].
- The UK frames agent identity as **identity of the represented person plus verifiable authority**, using GOV.UK One Login and the digital verification services trust framework rather than a separate agent identifier (source: 2026-12-18-ai-agent-identity-news.md, citing [Hansard, House of Lords debate](https://hansard.parliament.uk/lords/2026-12-17/debates/57267853-052E-4A9E-8432-1E626D5E03E8/PublicAuthoritiesIncreasingDeploymentOfAIAgents); 2026-12-17-ai-agent-identity-news.md, citing [OfDIA policy blog](https://enablingdigitalidentity.blog.gov.uk/2026/12/16/who-gave-the-ai-permission-building-trust-in-an-agentic-world/)). See [[united-kingdom-ai-agent-policy]] and [[agent-authorization-and-delegation]].

## Update 2026-12-21

- UK Open Banking's voluntary interim guidance adds an optional **persistent identifier for the customer's agent connection** alongside an AI-client signal — but states the signal does not authenticate the agent or prove authorization, illustrating the recurring gap between labelling an agent and verifying its authority (source: 2026-12-21-ai-agent-identity-news.md, citing [interim guidance](https://docs.openbanking.org.uk/docs/good-practice-guidance-regarding-the-use-of-ai-agents), primary). See [[united-kingdom-ai-agent-policy]].
- Research: the Agent Identity Fabric preprint checks agent identity, delegation chain and revocation status at a gateway before verifying tool-call arguments (source: 2026-12-21-ai-agent-identity-news.md, citing [arXiv:2612.25435](https://arxiv.org/abs/2612.25435)). See [[research]].
- No new Estonia source; bill 1092 SE remains at the second-reading stage per the 2026-12-18 record. See [[estonia-ai-agent-id]].

## Update 2026-12-22 to 2026-12-23

- Two commercial launches limit what an assistant holds on the user's behalf: Instinct shows Amazon recommendations with no linked Amazon account (source: 2026-12-22-ai-agent-identity-news.md, citing [Amazon launch announcement](https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping)), and Twin pays with a single-use Checkout.com credential instead of the shopper's card details (source: 2026-12-23-ai-agent-identity-news.md, citing [Checkout.com announcement](https://www.checkout.com/newsroom/checkout-com-and-twin-partner-to-power-agentic-commerce-in-europe)). Neither report describes a separate identifier for the agent itself. See [[agent-authorization-and-delegation]].
- No new Estonia source; bill 1092 SE re-checked and unchanged (amendments due 4 January 2027; not enacted) (source: 2026-12-22-ai-agent-identity-news.md, citing [Riigikogu bill register](https://www.riigikogu.ee/tegevus/eelnoud/3257efe0-f7c9-42c1-bf63-bb9b4c5188ec/avaliku-teabe-seaduse-taiendamise-seadus-agendikood/)). See [[estonia-ai-agent-id]].

## Update 2026-12-24

- An individual Internet-Draft (rev. 02, 23 Dec) proposes a **durable agent identity anchored in the DNS domain of the accountable organization or person**, with references to verification material, lifecycle history and status (source: 2026-12-24-ai-agent-identity-news.md, citing [draft-ihsanullah-dnsid-02](https://www.ietf.org/ietf-ftp/internet-drafts/draft-ihsanullah-dnsid-02.html) and [IETF Datatracker history](https://datatracker.ietf.org/doc/draft-ihsanullah-dnsid/history/), primary). It addresses who stands behind an agent, not whether a given action was authorized; not an adopted IETF standard. See [[agent-standards-and-interoperability]].
- No new Estonia source. See [[estonia-ai-agent-id]].

## Update 2026-12-25

- India's MeitY consultation (24 Dec) asks whether safeguards for agents should include **verifiable agent identity and delegated authority**, alongside revocable permissions, logs, human approval and suspension (source: 2026-12-25-ai-agent-identity-news.md, citing [MeitY consultation paper, Question 9](https://www.meity.gov.in/static/uploads/2026/12/39be1989d4b9e7bbf5232c02ea4886ee.pdf#page=17), primary). A consultation option, not a rule or an agent-ID scheme. See [[india-ai-agent-policy]].
- No new Estonia source; bill 1092 SE re-checked and unchanged (amendments due 4 January 2027; not enacted) (source: 2026-12-25-ai-agent-identity-news.md, citing [Riigikogu bill register](https://www.riigikogu.ee/tegevus/eelnoud/3257efe0-f7c9-42c1-bf63-bb9b4c5188ec/avaliku-teabe-seaduse-taiendamise-seadus-agendikood/)). See [[estonia-ai-agent-id]].

## Update 2026-12-28

- An informational Internet-Draft (rev. 01) on self-certifying agent identity treats **who an agent is** and **what it may delegate** as separate checks (source: 2026-12-28-ai-agent-identity-news.md, citing [draft-duda-agent-id-framework-01](https://www.ietf.org/ietf-ftp/internet-drafts/draft-duda-agent-id-framework-01.html), primary, 26 Dec). Not an adopted IETF standard. See [[agent-standards-and-interoperability]] and [[research]].
- No new Estonia source. See [[estonia-ai-agent-id]].

## Update 2026-12-29

- **Autonomous processing does not remove the company's responsibility (South Korea)**: companies generally remain responsible for personal data their agents process, even after a user permits a booking or purchase (source: 2026-12-29-ai-agent-identity-news.md, citing [Yonhap](https://en.yna.co.kr/view/AEN20261228006200315?section=k-biz%2Findex), secondary, 28 Dec). This concerns data protection; it does not create an agent identifier. See [[south-korea-ai-agent-policy]].
- No new Estonia source. See [[estonia-ai-agent-id]].

## Update 2026-12-30

- **Identity as a monitoring record (Hong Kong)**: a practice guide for financial institutions recommends logging which agent acted and with which credential, plus its delegated authority when available, so that unusual access can be flagged even when the credential is valid (source: 2026-12-30-ai-agent-identity-news.md, citing [Practice Guide for Addressing A.I.-driven Cyber Risks, p. 83](https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2026/20261230e3a1.pdf#page=83), primary). This is a detection practice; the report does not describe a new agent identifier. See [[china-ai-agent-policy]].
- No new Estonia source. See [[estonia-ai-agent-id]].

## Related pages

- [[agent-standards-and-interoperability]]
- [[2026-09-04-ai-agent-identity-news]]
- [[2026-09-07-ai-agent-identity-news]]
- [[2026-09-08-ai-agent-identity-news]]
- [[agent-authorization-and-delegation]]
- [[estonia-ai-agent-id]]
- [[united-states-ai-agent-policy]]
- [[china-ai-agent-policy]]
- [[singapore-ai-agent-policy]]
- [[malaysia-ai-agent-policy]]
- [[south-korea-ai-agent-policy]]
- [[2026-10-26-ai-agent-identity-news]]
- [[2026-10-27-ai-agent-identity-news]]
- [[2026-10-29-ai-agent-identity-news]]
- [[2026-10-30-ai-agent-identity-news]]
- [[2026-11-02-ai-agent-identity-news]]
- [[2026-11-04-ai-agent-identity-news]]
- [[2026-11-05-ai-agent-identity-news]]
- [[2026-11-06-ai-agent-identity-news]]
- [[2026-11-09-ai-agent-identity-news]]
- [[2026-11-11-ai-agent-identity-news]]
- [[2026-11-12-ai-agent-identity-news]]
- [[2026-11-13-ai-agent-identity-news]]
- [[2026-11-16-ai-agent-identity-news]]
- [[united-kingdom-ai-agent-policy]]
- [[2026-11-18-ai-agent-identity-news]]
- [[2026-11-19-ai-agent-identity-news]]
- [[2026-11-23-ai-agent-identity-news]]
- [[research]]
- [[2026-11-24-ai-agent-identity-news]]
- [[united-arab-emirates-ai-agent-policy]]
- [[2026-11-25-ai-agent-identity-news]]
- [[2026-11-27-ai-agent-identity-news]]
- [[papua-new-guinea-ai-agent-policy]]
- [[2026-11-30-ai-agent-identity-news]]
- [[kenya-ai-agent-policy]]
- [[2026-12-01-ai-agent-identity-news]]
- [[2026-12-02-ai-agent-identity-news]]
- [[2026-12-03-ai-agent-identity-news]]
- [[south-africa-ai-agent-policy]]
- [[2026-12-04-ai-agent-identity-news]]
- [[2026-12-07-ai-agent-identity-news]]
- [[european-union-ai-agent-policy]]
- [[japan-ai-agent-policy]]
- [[2026-12-09-ai-agent-identity-news]]
- [[2026-12-11-ai-agent-identity-news]]
- [[2026-12-14-ai-agent-identity-news]]
- [[2026-12-15-ai-agent-identity-news]]
- [[canada-ai-agent-policy]]
- [[2026-12-16-ai-agent-identity-news]]
- [[2026-12-17-ai-agent-identity-news]]
- [[2026-12-18-ai-agent-identity-news]]
- [[2026-12-22-ai-agent-identity-news]]
- [[2026-12-23-ai-agent-identity-news]]
- [[2026-12-24-ai-agent-identity-news]]
- [[2026-12-25-ai-agent-identity-news]]
- [[2026-12-28-ai-agent-identity-news]]
- [[2026-12-29-ai-agent-identity-news]]
- [[2026-12-30-ai-agent-identity-news]]
