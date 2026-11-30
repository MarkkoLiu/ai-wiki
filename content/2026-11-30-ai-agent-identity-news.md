# 2026-11-30 AI Agent Identity News

**Summary**: Dated digest of `raw/2026-11-30-ai-agent-identity-news.md` (Monday; window 27 Nov 09:00 to 30 Nov 09:00 Helsinki). No new Estonia development (bill 1092 SE still sent to first reading). China's CAC and ten departments publish distributed digital-identity provisions whose Article 34 encourages using them to identify AI agents (effective 1 March 2027); Kenya's data-protection regulator issues AI guidance calling for documented limits on agent authority and human approval before high-impact actions. Twelfth Monday research roundup: approval vs policy administration in coding agents, authority ceilings for evolving agents, user stranding after safe refusal, an IETF OAuth delegation gap analysis, and TIP v1.10.

**Sources**: 2026-11-30-ai-agent-identity-news.md

**Last updated**: 2026-11-30

---

## Section 1 — Estonia

No new relevant, non-duplicate Estonia-related source was verified in the window. The Riigikogu register still lists agent-code bill **1092 SE** as **sent to first reading**; no completed first reading, passage or operational agent-code system was verified (source: 2026-11-30-ai-agent-identity-news.md, citing [Riigikogu bill record](https://www.riigikogu.ee/tegevus/eelnoud/3257efe0-f7c9-42c1-bf63-bb9b4c5188ec/avaliku-teabe-seaduse-taiendamise-seadus-agendikood/), primary background; status-update time unavailable). The report also notes recent Korean coverage repeating the bill submission, and that the Government Office innovation-fund export shows a 27 Nov compilation update while its Aruait entry keeps a 31 July update date — neither counted as new. All standing positions on [[estonia-ai-agent-id]] unchanged.

## Section 2 — Other countries

- **China — distributed digital-identity provisions encourage agent identification (published 27 Nov 19:00 China time; signed 13 Nov; primary)**: the Cyberspace Administration of China and ten other departments published provisions on interoperability and mutual recognition of distributed digital identity. **Article 34** encourages using the framework to identify agents and support trust and interoperability between them. It uses identifiers, keys and verifiable credentials or attestations; registration is **voluntary** after identity verification; credentials may cover data authorization and delegated tasks. Takes effect **1 March 2027** (source: 2026-11-30-ai-agent-identity-news.md, citing [CAC provisions](https://www.cac.gov.cn/2026-11/27/c_1797537998148556.htm), primary, esp. Arts 5, 12–13 and 34; [Xinhua](https://www3.xinhuanet.com/politics/20261127/b4748ddc9f474c8996c881fa601577d8/c.html), secondary state media, confirming the effective date). **Status**: does not require every agent to register, grant agents legal personality, or make identity proof of unlimited authority; the report warns it should not be confused with a finalized standalone agent-interconnection standard. See [[china-ai-agent-policy]].
- **Kenya — ODPC AI guidance on limits to agent authority (primary guidance dated November 2026, exact day unconfirmed; secondary coverage 28 Nov)**: the Office of the Data Protection Commissioner says developers and deployers should document and enforce the scope of an agent's authority; require documented human approval before high-impact or irreversible actions (including financial transactions and disclosing personal data to third parties); keep tested interruption and rollback controls and tamper-evident records; and name an accountable person. Responsibility for processing stays with the data controller; the note explains expectations under existing data protection law (source: 2026-11-30-ai-agent-identity-news.md, citing [ODPC Guidance Note on AI, p. 50](https://www.odpc.go.ke/wp-content/uploads/2026/11/GUIDANCE-NOTE-ON-ARTIFICIAL-INTELLIGENCE-.pdf), primary; [Know Your Agent](https://kya.fi/news-2026-11-28-kenya-odpc-agentic-ai/), secondary). See [[kenya-ai-agent-policy]].

No other qualifying, non-duplicate country-level development was verified (source: 2026-11-30-ai-agent-identity-news.md).

## Section 3 — Research (Monday)

Five items; original submission/revision dates retained, not treated as in-window publication dates (source: 2026-11-30-ai-agent-identity-news.md). Full entries on [[research]].

- **When Answering Is Administering** (Fei et al., [arXiv:2611.32195](https://arxiv.org/abs/2611.32195), 24 Nov): across 13 permission designs in 10 coding-agent systems, recommends separating approval of one action from authority to administer future policy, and keeping evidence of who authorized each rule.
- **Are You Still the Agent I Authorized?** (Zhang and Zhang, [arXiv:2607.23586v2](https://arxiv.org/abs/2607.23586v2), v2 25 Nov; first submitted 26 Jul): a grant may survive skill/tool/workflow changes only below a user-set authority ceiling that agent-produced evidence cannot raise; result depends on complete mediation, trustworthy monitoring and attenuating delegation.
- **Protecting the System, Stranding the User** (Bhatia and Neuman, [arXiv:2611.19598](https://arxiv.org/abs/2611.19598), 14 Nov; HAIPS workshop poster per arXiv): blocking escalation is insufficient if a halted multi-agent workflow leaves the user bearing consequences; proposes coupling recovery/compensating actions to authorization capabilities. Hypotheses, not deployment evidence.
- **Delegation for Agentic AI in OAuth-Based Architectures** (Abdallah et al., [individual Internet-Draft -00](https://datatracker.ietf.org/doc/draft-cea-list-vaultys-oauth-agent-deleg-reqs-gaps/00/), 25 Nov): gap analysis on cross-organization verification of grant origin and limits, chain-wide revocation and audit attribution. See [[agent-standards-and-interoperability]].
- **TIP for AI Agents v1.10** (The AI Lab, [specification](https://theailab.org/whitepaper/tip-for-ai-agents), 29 Nov): agent identifier tied to a verified operator, permissions in a separate mandate, signed receipts from receiving services; revision clarifies checks on existing TIP nodes and ends mandates signed with a replaced key. Publisher-led; agent-record registration pending. First TIP entry in this wiki.

## Excluded / not counted (per the report's deduplication notes)

Papua New Guinea's draft policy, the Bank of England's November record, the Treasury speech, FCA guidance, OpenID AAuth and Linux Foundation ANS stories were deduplicated as already covered; later commentary created no new policy events. Vendor marketing, event listings and general governance commentary excluded (source: 2026-11-30-ai-agent-identity-news.md).

## Contradictions

None. The CAC provisions are a separate instrument from the June 2026 interconnection standard recorded (from secondary SCMP reporting) on [[china-ai-agent-policy]]; they neither confirm nor overturn it. The Kenya ODPC note is a different instrument from the API-platform plan already recorded. The 2026-09-08 isikukood correction and 2026-10-25 agendikood position stand.

## Related pages

- [[estonia-ai-agent-id]]
- [[china-ai-agent-policy]]
- [[kenya-ai-agent-policy]]
- [[research]]
- [[agent-authorization-and-delegation]]
- [[ai-agent-identity]]
- [[agent-standards-and-interoperability]]
- [[2026-11-27-ai-agent-identity-news]]
- [[2026-11-23-ai-agent-identity-news]]
