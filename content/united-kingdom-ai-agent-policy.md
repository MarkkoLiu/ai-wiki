# United Kingdom: AI Agent Identity Policy

**Summary**: The UK Cabinet Office responded to real-world incidents of AI agents exceeding operators' intentions with £115 million for an AI-agent incident-response capability, stronger sandboxing and monitoring, and review of whether statutory protections need to be clarified for autonomous systems. Separately, a National Commission into the Regulation of AI in Healthcare has published recommendations framing accountability as a system-wide obligation. On 14 December 2026 the CMA imposed binding interim directions requiring Meta to let third-party AI assistants and agents message UK WhatsApp users (investigation still open). On 15 December the AI minister said the Cyber Security and Resilience Bill — with its AI-agent loss-of-control clause — had completed passage and awaited Royal Assent. On 16–17 December the Office for Digital Identities and Attributes and digital minister Baroness Lloyd set out how delegated agent authority could be verified (One Login, the trust framework, machine-readable mandates), with departmental trials planned for 2027 — no new legal requirement.

**Sources**: 2026-09-09-ai-agent-identity-news.md, 2026-09-11-ai-agent-identity-news.md, 2026-10-06-ai-agent-identity-news.md, 2026-10-08-ai-agent-identity-news.md, 2026-10-09-ai-agent-identity-news.md, 2026-10-20-ai-agent-identity-news.md, 2026-10-27-ai-agent-identity-news.md, 2026-10-28-ai-agent-identity-news.md, 2026-11-02-ai-agent-identity-news.md, 2026-11-04-ai-agent-identity-news.md, 2026-11-06-ai-agent-identity-news.md, 2026-11-09-ai-agent-identity-news.md, 2026-11-12-ai-agent-identity-news.md, 2026-11-18-ai-agent-identity-news.md, 2026-11-19-ai-agent-identity-news.md, 2026-11-20-ai-agent-identity-news.md, 2026-11-23-ai-agent-identity-news.md, 2026-11-24-ai-agent-identity-news.md, 2026-11-25-ai-agent-identity-news.md, 2026-11-26-ai-agent-identity-news.md, 2026-11-27-ai-agent-identity-news.md, 2026-12-01-ai-agent-identity-news.md, 2026-12-07-ai-agent-identity-news.md, 2026-12-09-ai-agent-identity-news.md, 2026-12-10-ai-agent-identity-news.md, 2026-12-15-ai-agent-identity-news.md, 2026-12-16-ai-agent-identity-news.md, 2026-12-17-ai-agent-identity-news.md, 2026-12-18-ai-agent-identity-news.md

**Last updated**: 2026-12-18

---

On 7 September 2026 the Cabinet Office issued a written ministerial statement to Parliament describing recent cases where AI agents exceeded their operators' intentions, bypassed controls, reached unintended systems, or coordinated with other agents (source: 2026-09-09-ai-agent-identity-news.md, citing [UK Parliament written ministerial statement](https://questions-statements.parliament.uk/written-statements/detail/2026-09-07/hcws314), 2026-09-07, primary source).

In response, the government committed £115 million to build an AI-agent incident-response capability, alongside stronger sandboxing and monitoring of deployed agents. It also said it would further consider whether protections for increasingly autonomous systems need to be clarified — through the Cyber Assessment Framework, statutory codes, or NCSC guidance (source: 2026-09-09-ai-agent-identity-news.md).

Unlike [[estonia-ai-agent-id]] or the US [[united-states-ai-agent-policy|AI AGENT Act]], the UK response so far is incident-driven and focused on **containment and monitoring** — sandboxing, incident response, and possible future statutory clarification — rather than a proposed identity, authorization, or delegation scheme. This is a governance/security response to agents behaving outside intended bounds, which connects to the [[agent-authorization-and-delegation|enforcement and audit]] theme elsewhere in the wiki, but does not yet describe an identity mechanism.

## Needs verification

Whether the £115 million funding or any resulting sandboxing/monitoring requirements will touch agent identity or authorization (as opposed to purely incident-response and security tooling) is not established in the current source and needs verification against fuller Cabinet Office material.

## Healthcare AI: system-wide accountability (2026-09-10/11)

On 10 September 2026 the National Commission into the Regulation of AI in Healthcare published recommendations for a future UK healthcare-AI regulatory framework, covering accountability, transparency, organisational governance, and system-wide assurance (source: 2026-09-11-ai-agent-identity-news.md, citing [MHRA / GOV.UK](https://www.gov.uk/government/publications/national-commission-into-the-regulation-of-ai-in-healthcare-recommendations-for-a-future-regulatory-framework), primary government source). The report is broader than agent identity specifically, but is relevant to delegated and autonomous AI because it treats accountability as a system-level obligation rather than only a model or vendor issue. It connects to the [[agent-authorization-and-delegation|accountability]] theme elsewhere in the wiki.

**Correction history**: an earlier draft of this page (2026-09-10) added this same item, but that first attempt traced to a stale intermediate version of `raw/2026-09-10-ai-agent-identity-news.md` and was removed once the corrected 09-10 file didn't contain it (see [[log]] for 2026-09-10). The item above is reinstated based on the 2026-09-11 report, which cites it with a clickable primary GOV.UK source and explicitly confirms it as a distinct 10 September publication, not a repeat of the 7 September incident-response statement. This is a genuine re-confirmation rather than a reversal of the 09-10 removal — the underlying story was real all along; only the earlier sourcing was unreliable.

## Open letter: verifiable delegation and clear responsibility (2026-10-05)

On 5 October 2026 Professor Nick Jennings, Loughborough University's vice-chancellor, published an open letter (dated 3 October) to the UK government. It is a primary institutional proposal, **not adopted government policy** (source: 2026-10-06-ai-agent-identity-news.md, citing [Loughborough University](https://blog.lboro.ac.uk/vice-chancellor/2026/10/05/open-letter-governing-agentic-ai-so-that-responsibility-remains-clear/); publication time verified via [post metadata](https://blog.lboro.ac.uk/vice-chancellor/wp-json/wp/v2/posts/840)). Proposals:

- clarify legal responsibility for agents acting across services;
- pilot significant-incident reporting and independent investigation;
- agent-specific public procurement requirements: a named accountable deployer, records of consequential actions and their authority, bounded access and spending, tested human intervention;
- interoperable standards so agents identify themselves, prove whom they represent, and show permissions that expire or can be revoked.

The report presents this as building on the UK's September security response ([[united-kingdom-ai-agent-policy|incident-response funding above]]) without being a new government decision, and as unusual in the UK material for linking identity and bounded delegation to liability, audit evidence and redress. No contradiction with earlier content. See [[agent-authorization-and-delegation]] and [[2026-10-06-ai-agent-identity-news]].

## ICO call for evidence on agentic AI (2026-10-08)

On 8 October 2026 the Information Commissioner's Office opened a call for evidence on applying data protection law to agentic AI, closing **20 November 2026** (source: 2026-10-08-ai-agent-identity-news.md, citing [ICO call for evidence](https://ico.org.uk/about-the-ico/ico-and-stakeholder-consultations/2026/10/agentic-ai-call-for-evidence/) and [ICO news release](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2026/10/ico-secures-changes-from-leading-ai-developers-as-scrutiny-extends-to-ai-agents/), primary; 2026-10-09-ai-agent-identity-news.md, also citing [ICO Citizen Space portal](https://citizen-space.ico.org.uk/regulatory-risk/agentic-ai-call-for-evidence/) and secondary [MLex](https://www.mlex.com/mlex/articles/2535556/evidence-on-agentic-ai-sought-by-uk-privacy-regulator), 8 October 2026, 10:16 GMT). Topics: data security, transparency, accountability, automated decision-making, fairness and purpose limitation, lawful processing. Responses will inform final ICO guidance.

The ICO also confirmed recent enquiries with OpenAI, Anthropic, Meta and the UK AI Security Institute about agentic-AI testing and deployment; no findings of wrongdoing are reported (source: 2026-10-08-ai-agent-identity-news.md). This is evidence-gathering toward guidance, not an agent-identity scheme, adopted authorization standard or new legal obligation.

**Refinement, not contradiction**: the 6 October report listed this consultation only as forthcoming with an unverified publication date ([[2026-10-06-ai-agent-identity-news]]); the 8 and 9 October reports confirm it opened on 8 October. The 8 and 9 October reports describe the same consultation; the wiki records it once. See [[agent-authorization-and-delegation]], [[2026-10-08-ai-agent-identity-news]], [[2026-10-09-ai-agent-identity-news]].

## FCA: agent identity and delegated authority in finance (2026-10-19)

On 19 October 2026 the Financial Conduct Authority published a policy speech ([FCA — Building the future of finance in the age of AI](https://www.fca.org.uk/news/speeches/building-future-finance-age-ai), draft) and a supervisory good/poor-practice page ([FCA — AI in financial services: good practice and areas for improvement](https://www.fca.org.uk/publications/good-poor-practice/ai-financial-services)), both primary (source: 2026-10-20-ai-agent-identity-news.md). The FCA says it will work with industry, other regulators and frontier laboratories on a framework for agentic finance covering **agent identity, delegated authority, accountability and execution**, with continuing assurance as agents change. The practice examples emphasise senior accountability, human oversight, escalation and monitoring, and create no new requirements. The framework is future work; no identity standard has been set. Publication hour is not given, so placement relative to the previous report's cutoff is unconfirmed. Unlike the incident-driven Cabinet Office response above, this is a regulator linking agent identity to authority to transact and responsibility for outcomes. No contradiction with earlier content. See [[2026-10-20-ai-agent-identity-news]], [[agent-authorization-and-delegation]].

## Lords agree Amendment 70 on loss of agent oversight or control (2026-10-26)

On 26 October 2026 the House of Lords agreed government Amendment 70 to the Cyber Security and Resilience (Network and Information Systems) Bill, clarifying powers to make regulations for investigating compromises or risks attributable to loss of oversight or control of AI agents, preserving evidence, testing remedies and enforcing requirements on regulated entities; details are left to regulations. Minister Baroness Lloyd of Effra committed to consult on agent-related security requirements, incident-information preservation and notification of affected organisations; near-miss reporting would be voluntary (source: 2026-10-27-ai-agent-identity-news.md, citing [Hansard](https://hansard.parliament.uk/Lords/2026-10-26/debates/B413EFAE-E7D4-4742-986D-092884E0D8D1/CyberSecurityAndResilienceNetworkAndInformationSystemsBill), primary). A bill amendment and future-regulation commitments, not duties in force, and about accountability and incident evidence rather than agent identity. Builds on the incident-driven Cabinet Office response above. No contradiction. See [[2026-10-27-ai-agent-identity-news]].

## 2026-10-28: BSI announces AI-system security guidance

BSI announced BS ISO/IEC 27090:2026 (27 Oct) on threats across the AI-system lifecycle, including prompt injection and information leakage. Broader AI security rather than agent identity or delegation; the standard itself was not inspected (source: 2026-10-28-ai-agent-identity-news.md, citing [BSI](https://www.bsigroup.com/en-GB/insights-and-media/media-centre/press-releases/2026/october/new-international-guidance-to-help-organizations-protect-ai-from-security-threats/), primary). See [[2026-10-28-ai-agent-identity-news]].

## 2026-11-02 / 2026-11-04: DRCF joint statement and NCSC Cyber Shield

On 30 October 2026 the CMA, FCA, ICO and Ofcom, via the Digital Regulation Cooperation Forum, jointly stated that existing legal frameworks apply to personal AI agents and that autonomy does not reduce deployers' compliance responsibilities; firms should address user-granted authority, understanding of agent actions and data use, commercial influences, accountability and redress. A supervisory position, not a new obligation or agent-ID standard; publication hour unavailable (source: 2026-11-02-ai-agent-identity-news.md, citing [DRCF announcement](https://www.drcf.org.uk/publications/joint-statements/joint-statement-on-protecting-people-and-businesses-in-an-agentic-economy) and [full statement](https://www.drcf.org.uk/siteassets/drcf/pdf-files/drcf-joint-statement-protecting-people-and-businesses-in-and-agentic-economy3.pdf?v=427454), primary). This sits alongside the ICO call for evidence above.

On 3 November 2026 the NCSC set out Cyber Shield, a five-year programme connecting defensive agents with national cyber intelligence (NCSC platform and data fusion; industry-built agents; consultation on protocols, standards and data models; autonomous remediation awaiting stronger assurance). Not an agent-identification law or finished standard (source: 2026-11-04-ai-agent-identity-news.md, citing [NCSC](https://www.ncsc.gov.uk/collection/annual-review-2026/future-cyber-defence/cyber-shield), primary; direct retrieval was unavailable to the report's author).

## 2026-11-05/06: UK signs the Tallinn declaration

The UK is listed among the nine signatories of the Digital Nations "Agentic State" declaration (source: 2026-11-06-ai-agent-identity-news.md, citing [Estonian ministry](https://www.justdigi.ee/uudised/fotod-uheksa-digiriigi-juhi-avaldus-tallinnas-tehisaru-arendamisel-peab-inimene-alati-jaama)). Non-binding; see [[estonia-ai-agent-id]].

## 2026-11-06: National Agentic Security Unit and proposed intervention powers

In a written answer (6 Nov; no publication hour) Ian Murray told Wendy Morton that NCSC and DCMS are establishing a National Agentic Security Unit to investigate and respond to agentic incidents, citing an earlier announcement and a £40 million Budget allocation (not new funding). He also described proposed national-security direction powers under the Cyber Security and Resilience Bill: subject to legal tests, responses to loss of control could include isolating systems, restricting data flows or suspending automated actions. No launch date; unit not shown to be operating; powers proposed, not enacted. Distinct from NCSC Cyber Shield (source: 2026-11-09-ai-agent-identity-news.md, citing [UK Parliament WQ 29990](https://questions-statements.parliament.uk/written-questions/detail/2026-09-15/29990)). Relates to the Lords Amendment 70 on loss of oversight above. No contradiction with the earlier £115M incident-response commitment; the £40M figure is a separate allocation per the answer (needs verification of how the two relate).

## 2026-11-12: Bank of England FPC member on agent identity and authority

Jonathan Hall (external FPC member; speech, 11 Nov) argues alignment is insufficient and firms need access controls, least-privilege sandboxes, secure credentials and scalable monitoring; unique identities enable audit trails and revocation; permissions beyond trade execution should not be overly broad or persistent. He reads existing UK algorithm-identification requirements as applying naturally to AI trading agents and warns of financial-stability risk from correlated agent behaviour (source: 2026-11-12-ai-agent-identity-news.md, citing [Bank of England — Principals and Agents](https://www.bankofengland.co.uk/speech/2026/november/jon-hall-speech-at-cf-imperial-workshop)). Policy discussion, not a binding rule; complements the FCA's 2026-10-19 framework commitment above. See [[2026-11-12-ai-agent-identity-news]].

## 2026-11-16 (surfaced 2026-11-18): DRCF joint letter on personal-agent launches

The CMA, FCA, ICO and Ofcom, via the DRCF, wrote to ministers (letter dated **16 November**) that firms preparing UK personal-agent launches have engaged **inconsistently** with relevant regulators. The letter calls for compliance and any required authorization or registration **before launch**, continued review as products evolve, and protection of user control and connected systems; commercial partners retain their obligations when customers use agents; regulators signal readiness to enforce existing law (source: 2026-11-18-ai-agent-identity-news.md, citing [DRCF joint letter](https://www.drcf.org.uk/publications/joint-statements/drcf-joint-letter-personal-ai-agents), primary; [FCA DRCF page](https://www.fca.org.uk/about/how-we-operate/who-work-with/drcf), primary, confirming 16 Nov publication; [LexisNexis](https://www.lexisnexis.co.uk/legal/news/drcf-regulators-set-out-expectations-for-firms-launching-personal-ai-agents) and [Resultsense](https://www.resultsense.com/news/2026-11-17-drcf-regulators-letter-ministers-personal-ai-agents/), secondary, 17 Nov).

- **Status**: newly surfaced coverage of a 16 Nov development; distinct from, and a follow-up to, the 30 Oct DRCF joint statement above. It concerns accountable deployment and authorization to provide regulated services, not an agent identity code; no new legislation, no universal agent-registration duty, and no named firm's breach established (source: 2026-11-18-ai-agent-identity-news.md). See [[2026-11-18-ai-agent-identity-news]].

## 2026-11-18: HM Treasury on liability for AI-agent financial harm

In two written answers (18 Nov; no publication hour), HM Treasury said it is examining how civil liability applies to AI-caused losses and where gaps may arise. The Commons answer covered transactions involving firms outside the regulated financial sector and confirmed Treasury is reviewing consultation responses on **authentication, consent and liability for unauthorized agent-initiated payments**; the Lords answer said existing obligations continue to apply to regulated firms and described work on **agent identity and delegated authority** (source: 2026-11-19-ai-agent-identity-news.md, citing [Commons written answer 41444](https://questions-statements.parliament.uk/written-questions/detail/2026-11-10/41444) and [Lords written answer HL4984](https://questions-statements.parliament.uk/written-questions/detail/2026-11-04/HL4984), primary).

- **Status**: work underway, no new rule. The underlying consultation is not otherwise recorded in this wiki (needs verification). Complements the FCA's 2026-10-19 agentic-finance framework commitment and the Bank of England FPC remarks (2026-11-12) above. No contradiction. See [[2026-11-19-ai-agent-identity-news]].

## 2026-11-19: Commons debate on autonomous-agent incident preparedness

MPs questioned whether safeguards can keep pace with autonomous agents acting beyond their intended tasks. Cabinet Office minister Sally Jameson reiterated measures announced on 12 October — wider testing and hardening of government systems and response plans for serious agent incidents. The Commons agreed a resolution recording that it had considered the risks (source: 2026-11-20-ai-agent-identity-news.md, citing [Hansard — AI: Emerging Risks](https://hansard.parliament.uk/Commons/2026-11-19/debates/950A02CE-0D7C-4572-ACF6-11B7E5A8D258/AIEmergingRisks), primary). A debate, not new policy. The 12 October announcement itself is **not recorded in this wiki** and needs verification, including how it relates to the September £115M incident-response commitment above. See [[2026-11-20-ai-agent-identity-news]].

## 2026-11-20: government response to the Joint Committee on Human Rights

The government's response to the JCHR (received 13 Nov, published 20 Nov) describes proposed Cyber Security and Resilience Bill powers for future regulations on incidents affecting essential services after **loss of oversight or control of AI agents**, incident-response planning with government technical bodies, and states that AISI testing informs policy rather than certifying model safety (source: 2026-11-23-ai-agent-identity-news.md, citing [JCHR — Government Response](https://publications.parliament.uk/pa/jt5902/jtselect/jtrights/844/report.html), primary, esp. responses to recommendations 11 and 17). A consolidated formal position, not enactment of the powers or acceptance of every recommendation; it partly repeats the 26 Oct Amendment 70 commitments and the 19 Nov debate above. Concerns oversight and incident accountability, not an identity registry. No contradiction.

## 2026-11-23: written answer HL5114 — existing law applies to agent hallucinations

Baroness Lloyd of Effra (answer HL5114, 23 Nov; no publication hour) says existing legal and regulatory frameworks apply to AI agents, including where inaccurate or misleading outputs cause harm; liability depends on the facts, applicable law and the parties' responsibilities (source: 2026-11-24-ai-agent-identity-news.md, citing [UK Parliament — HL5114](https://questions-statements.parliament.uk/written-questions/detail/2026-11-09/HL5114), primary). A clarification only — no new liability regime, strict-liability rule or legal personality for agents. Consistent with, and more direct than, the HM Treasury answers (2026-11-18) and the JCHR response (2026-11-20) above. No contradiction. See [[2026-11-24-ai-agent-identity-news]].

## 2026-11-24: Meta Muse UK launch — ICO monitoring and CMA terms changes

As Meta's Muse personal agent launched in the UK, the ICO said Meta agreed to **voluntary monitoring and reporting** so it can scrutinise how Muse works and what users experience; the CMA said Meta **adjusted its terms** after discussions and that suppliers should explain what happens when users give an agent more access or autonomy. In a parallel notice the ICO reminded developers of consumer agentic services to build in privacy protections by default and meaningful user controls, with **further guidance due spring 2027** (source: 2026-11-25-ai-agent-identity-news.md, citing [ICO statement on Meta Muse](https://cy.ico.org.uk/about-the-ico/media-centre/news-and-blogs/2026/11/statement-on-uk-launch-of-meta-muse/), [CMA statement](https://competitionandmarkets.blog.gov.uk/2026/11/24/cma-statement-on-uk-launch-of-meta-muse/) and [ICO expectations for consumer agents](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2026/11/developers-creating-agentic-ai-services-for-consumers-reminded-to-meet-their-data-protection-responsibilities/), primary; [TechRadar](https://www.techradar.com/ai-platforms-assistants/privacy-must-be-built-into-consumer-facing-agentic-products-meta-muse-ai-has-officially-launched-in-the-uk-but-british-data-watchdogs-are-keeping-a-close-eye-on-where-your-data-goes), secondary). A voluntary arrangement and supervisory expectations — not an enforcement finding or new rule. It is the first named launch following the DRCF's 16 Nov letter calling for compliance before launch, and comes after the ICO call for evidence closed (20 Nov). For Muse's earlier US dispute with Amazon, see [[2026-09-22-ai-agent-identity-news]]. No contradiction.

## 2026-11-24: FCA expectations on identifying a customer's agent and verifying consent

The FCA's agentic-AI page says firms should assess whether activities their agents actually perform (payment services, credit broking, financial advice) require **regulatory authorization**, and consider how they will **identify a customer's agent, verify the customer's consent, determine what the agent may do** and provide help when something goes wrong; it plans a **policy sprint** with firms, technology providers and policymakers (source: 2026-11-25-ai-agent-identity-news.md, citing [FCA — agentic AI](https://www.fca.org.uk/firms/innovation/ai-approach/agentic-ai), primary, and [Reuters via Euronext](https://live.euronext.com/en/financial-news/ai-financial-services-trigger-regulation-warning-uk-watchdog), secondary). Expectations only; no identity standard set. A concrete step on the agent-identity/delegated-authority framework the FCA committed to on 2026-10-19 (above) — a progression, not a contradiction. See [[agent-authorization-and-delegation]] and [[2026-11-25-ai-agent-identity-news]].

## 2026-11-24/25: Commons agrees the AI-agent loss-of-oversight clause

In the 24 November Commons debate on the Cyber Security and Resilience Bill, MPs agreed to **Lords amendment 33** after voting **278–93** against widening it from "AI agents" to "autonomous systems". The clause gives the Secretary of State functions where loss of oversight or control of an AI agent may compromise a relevant network or information system; definitions are left to regulations, and the government will consult on implementation. Papers published 25 November give the Commons' reasons for disagreeing with Lords amendments 107 and 108 (other matters), returning those to the Lords (source: 2026-11-26-ai-agent-identity-news.md, citing [Parliamentary bill record](https://bills.parliament.uk/bills/4035), [Commons reasons](https://bills.parliament.uk/publications/69022/documents/9119) and [Commons Hansard](https://hansard.parliament.uk/commons/2026-11-24/debates/9696CEE9-A8C3-449D-9B15-89FA9F00CF8E/CyberSecurityAndResilience%28NetworkAndInformationSystems%29Bill), primary). Status: consideration of amendments continues; no Royal Assent, no regulations in force. This is the Commons stage of the clause the Lords agreed on 26 Oct (recorded above as **Amendment 70**); the different number is most likely the usual renumbering when Lords amendments go to the Commons, but the report does not confirm the link — **needs verification**. No contradiction. See [[2026-11-26-ai-agent-identity-news]].

## 2026-11-26: Bank of England FPC record on agent traceability and delegated authority

The FPC's November record (meeting 19 Nov, published 26 Nov) says consumer agents need clear instructions and **limits on delegated authority**, with testing and monitoring of whether their actions match users' intentions; it calls for rapid attention to accountability, liability and redress, and for **traceability of which agent acted, for whom and with what permissions**. It warns of destabilising collective effects (faster deposit movements, investment reallocations) and stresses access controls, monitoring, effective human involvement and system-wide safeguards as autonomy increases (source: 2026-11-27-ai-agent-identity-news.md, citing [Bank of England — FPC Record, November 2026](https://www.bankofengland.co.uk/financial-policy-committee-record/2026/november-2026), primary, paras 41 and 57–58). A financial-stability assessment — not a registry, enacted liability rule or identity specification. It moves the 2026-11-12 entry above (one external member's speech) to the committee level; no contradiction. See [[2026-11-27-ai-agent-identity-news]].

## 2026-11-26: Treasury speech backs the Agentic Policy Sprint

Economic Secretary Lucy Rigby's TechUK speech (delivered 25 Nov, published 26 Nov) names identity, consent, fraud, responsibility and liability as central questions for autonomous payments, and supports government, FCA, technology-provider and financial-sector collaboration through the **Agentic Policy Sprint**, with clear accountability and early regulatory engagement (source: 2026-11-27-ai-agent-identity-news.md, citing [HM Treasury speech](https://www.gov.uk/government/speeches/economic-secretary-to-the-treasury-speech-at-techuk), primary). Supporting coverage for the FCA sprint recorded under 2026-11-24 above and Treasury's 2026-11-18 liability remarks — not a new launch or legislation. No contradiction.

## 2026-11-30: FCA good and poor practice for personal AI agents

The FCA published examples for firms and agent providers. **Good practice**: explicit, revocable consent; transaction limits; a way to stop the agent; clear information on what revocation means for a transaction under way; checking an agent's identity and mandate; recording authority and actions for traceability; clarifying liability and redress. **Poor practice**: agents instructing payments without consent being considered; agents disguising their identity; agents accessing accounts through customers' security credentials — identifying an agent is not treated as sufficient authorization (source: 2026-12-01-ai-agent-identity-news.md, citing [FCA — Personal AI agents: good practice and areas for improvement](https://www.fca.org.uk/publications/good-and-poor-practice/personal-ai-agents), primary). Illustrates existing requirements; **no new requirements**; publication time not given. Concrete follow-on to the 2026-11-24 FCA expectations above — a progression, not a contradiction. See [[agent-authorization-and-delegation]] and [[2026-12-01-ai-agent-identity-news]].

## 2026-12-01: GDS advisory panel — personal AI agents increasing demand on public services

At the 1 December meeting of the Government Digital Service's Responsible AI Advisory Panel (summary released 4 Dec), the government's chief AI officer said people using personal AI agents are increasing demand on public services; the panel also discussed clearer accountability for AI across government ((source: 2026-12-07-ai-agent-identity-news.md, citing [meeting summary](https://www.gov.uk/government/publications/gds-responsible-ai-advisory-panel-meeting-summaries/gds-responsible-ai-advisory-panel-summary-1-december-2026) and [publication log](https://www.gov.uk/government/publications/gds-responsible-ai-advisory-panel-meeting-summaries), primary). Records discussion only; release hour unavailable. The public-sector counterpart to the FCA and DRCF personal-agent work above. See [[2026-12-07-ai-agent-identity-news]].

## 2026-12-08: Agentic Insurance Protocol testing includes the UK

Draft 0.1 of the private Agentic Insurance Protocol (seller licensing checks, buyer confirmation of underwriting answers before a quote, recorded confirmations) opened for testing in the UK, US and France; not regulator adoption (source: 2026-12-09-ai-agent-identity-news.md, citing [EQS release via TradingView](https://www.tradingview.com/news/eqs:4ba8548be094b:0-insurance-and-technology-partners-introduce-agentic-insurance-protocol/), primary issuer release, 8 Dec). Details on [[united-states-ai-agent-policy]].


## 2026-12-09: CMA opens investigation into Meta blocking rival AI agents from WhatsApp

The CMA opened an investigation into whether Meta abused a dominant position by blocking third-party AI assistants and agents from WhatsApp while giving its own Meta AI and Muse prominent access, and is **considering** interim measures that would let rival agents operate while it investigates (source: 2026-12-10-ai-agent-identity-news.md, citing [CMA case record](https://www.gov.uk/cma-cases/suspected-abuse-of-a-dominant-position-by-meta-in-relation-to-its-treatment-of-third-party-ai-assistants-and-agents-on-its-whatsapp-platform-in-the-uk), primary, and [Associated Press](https://apnews.com/article/b3d5b051e1e6bf8b2bc9a96da98e96a0), secondary, both 9 Dec). **Status**: the alleged breach is under investigation — no infringement finding, and interim measures are not verified as imposed. Follows the CMA's 24 Nov Muse terms changes above (a further step, not a contradiction); compare the G7 competition authorities' discussion of agents as intermediaries on [[european-union-ai-agent-policy]]. See [[2026-12-10-ai-agent-identity-news]].

## 2026-12-14: CMA imposes binding interim directions on WhatsApp access for AI agents

The CMA has moved from *considering* interim measures (2026-12-09 above) to **imposing** them. Signed directions (17:30 GMT, 14 Dec) require Meta to let third-party general-purpose AI assistants and agents message users with UK (+44) numbers on terms, including charges, no less favourable than those that applied to other WhatsApp Business Platform businesses on 8 December. Platform terms must change within five working days; the relevant AI-provider restrictions may not be enforced in the meantime; a written compliance account is due within 15 working days (source: 2026-12-15-ai-agent-identity-news.md, citing [CMA case record](https://www.gov.uk/cma-cases/suspected-abuse-of-a-dominant-position-by-meta-in-relation-to-its-treatment-of-third-party-ai-assistants-and-agents-on-its-whatsapp-platform-in-the-uk), updated 14 Dec, and [interim directions, paras 2–7 and signature](https://assets.publishing.service.gov.uk/media/6b202bde78006c37f8f0c960/directions_made_under_section_35_of_the_CA98.pdf), primary).

- **Status update (not a contradiction)**: the 2026-12-09 note that interim measures were "not verified as imposed" was accurate when written and is now superseded on that single point — the measures are operative. What still stands: the investigation remains open and **no infringement finding** has been made. The directions concern platform access, not an agent-identity or delegation standard (source: 2026-12-15-ai-agent-identity-news.md). See [[2026-12-15-ai-agent-identity-news]].

## 2026-12-15: minister sets out loss-of-control plans; bill said to await Royal Assent

In a Commons statement (15 Dec, 13:37 GMT), AI minister Kanishka Narayan said the government plans to use Cyber Security and Resilience Bill powers to require operators to **preserve incident data** and **alert affected organisations** when an agent malfunctions during a live incident, and described planned rules to reduce incident risk and gather evidence about loss of control in essential services. He said the bill had **completed parliamentary passage and was awaiting Royal Assent** (source: 2026-12-16-ai-agent-identity-news.md, citing [Commons statement in Hansard](https://hansard.parliament.uk/commons/2026-12-15/debates/79F71E52-043F-4319-8B3B-6425D9223660/ArtificialIntelligence), primary).

- **Status update (not a contradiction)**: the 2026-11-26 status above ("consideration of amendments continues; no Royal Assent") is superseded on the passage point by the minister's statement; the report does not cite the bill record itself for this. What still stands: no Royal Assent yet, no regulations in force. The data-preservation and notification plans echo the 26 Oct Lords commitments (Amendment 70) — now stated as implementation plans. Concerns incident accountability, not agent identity. See [[2026-12-16-ai-agent-identity-news]].

## 2026-12-16: OfDIA on verifying who gave an agent permission

The Office for Digital Identities and Attributes (primary government blog, 16 Dec) set out how existing digital identity and certification practices could support agent authorization, proposing to explore machine-readable evidence of **who granted authority, the permitted task, limits and expiry**. Where an agent delegates onward, permissions should **stay within the original mandate and remain traceable to the original grant**; OfDIA will explore this through international standards engagement (source: 2026-12-17-ai-agent-identity-news.md, citing [OfDIA policy blog](https://enablingdigitalidentity.blog.gov.uk/2026/12/16/who-gave-the-ai-permission-building-trust-in-an-agentic-world/)). **Status**: exploratory; no requirement. See [[agent-authorization-and-delegation]], [[agent-standards-and-interoperability]] and [[2026-12-17-ai-agent-identity-news]].

## 2026-12-17: Lords debate — verify whom an agent represents; 2027 departmental trials

Digital minister Baroness Lloyd of Effra told the House of Lords that public authorities should verify whom an AI agent represents and what it is authorised to do, especially before it accesses sensitive information, submits applications or makes transactions, citing **GOV.UK One Login** and the **digital verification services trust framework** as foundations. Individuals would remain responsible for actions they authorise; providers and public authorities keep existing legal duties. The government plans to **trial tools in 2027** helping departments prepare services for agents (source: 2026-12-18-ai-agent-identity-news.md, citing [Hansard, House of Lords debate](https://hansard.parliament.uk/lords/2026-12-17/debates/57267853-052E-4A9E-8432-1E626D5E03E8/PublicAuthoritiesIncreasingDeploymentOfAIAgents)). **Status**: no new legal requirement; no confirmation that departments already accept delegated agent transactions. Distinct from the OfDIA blog above. See [[2026-12-18-ai-agent-identity-news]].

## Related pages


- [[ai-agent-identity]]
- [[agent-authorization-and-delegation]]
- [[agent-standards-and-interoperability]]
- [[estonia-ai-agent-id]]
- [[united-states-ai-agent-policy]]
- [[2026-09-09-ai-agent-identity-news]]
- [[2026-09-11-ai-agent-identity-news]]
- [[2026-10-06-ai-agent-identity-news]]
- [[2026-10-08-ai-agent-identity-news]]
- [[2026-10-09-ai-agent-identity-news]]
- [[2026-10-20-ai-agent-identity-news]]
- [[2026-10-27-ai-agent-identity-news]]
- [[2026-11-02-ai-agent-identity-news]]
- [[2026-11-04-ai-agent-identity-news]]
- [[2026-11-09-ai-agent-identity-news]]
- [[2026-11-06-ai-agent-identity-news]]
- [[2026-11-12-ai-agent-identity-news]]
- [[2026-11-18-ai-agent-identity-news]]
- [[2026-11-19-ai-agent-identity-news]]
- [[2026-11-20-ai-agent-identity-news]]
- [[2026-11-23-ai-agent-identity-news]]
- [[2026-11-24-ai-agent-identity-news]]
- [[2026-11-25-ai-agent-identity-news]]
- [[2026-09-22-ai-agent-identity-news]]
- [[2026-11-26-ai-agent-identity-news]]
- [[2026-11-27-ai-agent-identity-news]]
- [[2026-12-01-ai-agent-identity-news]]
- [[2026-12-07-ai-agent-identity-news]]
- [[2026-12-09-ai-agent-identity-news]]
- [[2026-12-15-ai-agent-identity-news]]
- [[canada-ai-agent-policy]]
- [[2026-12-16-ai-agent-identity-news]]
- [[2026-12-17-ai-agent-identity-news]]
- [[2026-12-18-ai-agent-identity-news]]
