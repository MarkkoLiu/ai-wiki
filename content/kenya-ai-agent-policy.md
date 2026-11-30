# Kenya: Government Platform for Authorized Agent Action

**Summary**: Kenya is building a unified government API platform to prepare for AI agents in public-service delivery, with bounded, authorized action, audit trails and escalation to human officers (September 2026). In November 2026 the data-protection regulator (ODPC) issued AI guidance calling for documented limits on agent authority and human approval before high-impact actions.

**Sources**: 2026-09-24-ai-agent-identity-news.md, 2026-11-27-ai-agent-identity-news.md, 2026-11-30-ai-agent-identity-news.md

**Last updated**: 2026-11-30

---

## 2026-09-23: unified platform linking government systems

Kenya is building an enterprise platform to connect government systems through secure APIs as it prepares to use AI agents in public-service delivery. Principal Secretary for ICT and the Digital Economy John Tanui described this as a shift toward systems that can pursue **authorized outcomes within defined limits**, while keeping human judgment (source: 2026-09-24-ai-agent-identity-news.md, citing [TechTrendsKE — State plans unified platform to link government systems](https://techtrendske.co.ke/2026/09/23/state-plans-unified-platform-to-link-government-systems/), 2026-09-23, secondary reporting on a government keynote).

The stated control model includes (same source):

- Zero Trust architecture
- explicit data-access rules
- authorization of individual actions
- audit trails
- error handling
- escalation to human officers

This is an implementation direction for bounded delegated authority across public-sector systems, not an agent-identity scheme in the sense of unique identifiers or a registry. In kind, it sits closer to Australia's accountable-human and harness-enforcement guidance ([[australia-ai-agent-policy]]) and Singapore's guidance-led approach ([[singapore-ai-agent-policy]]) than to Estonia's Aruait programme ([[estonia-ai-agent-id]]). See [[agent-authorization-and-delegation]].

## Needs verification

- The only source so far is secondary reporting of a keynote. A primary government document (policy, tender, or technical specification) has not been found.
- Whether the platform will issue agent-specific identities or credentials is not stated.

## See also (2026-11-27)

Papua New Guinea's revised draft National AI Policy proposes a comparable bounded-authority model for government agents, adding named human owners and per-action user approval in its pilot (source: 2026-11-27-ai-agent-identity-news.md). See [[papua-new-guinea-ai-agent-policy]].

## 2026-11-30: ODPC Guidance Note on AI — documented limits on agent authority

Kenya's Office of the Data Protection Commissioner (ODPC) says developers and deployers of AI agents should (source: 2026-11-30-ai-agent-identity-news.md, citing [ODPC — Guidance Note on Artificial Intelligence, p. 50](https://www.odpc.go.ke/wp-content/uploads/2026/11/GUIDANCE-NOTE-ON-ARTIFICIAL-INTELLIGENCE-.pdf), primary, dated November 2026, exact release day unconfirmed; and [Know Your Agent](https://kya.fi/news-2026-11-28-kenya-odpc-agentic-ai/), secondary, 28 Nov):

- document and enforce the scope of an agent's authority;
- obtain documented human approval before high-impact or irreversible actions, including financial transactions and disclosure of personal data to third parties;
- maintain tested interruption and rollback controls and tamper-evident records;
- identify an accountable person.

Responsibility for processing stays with the **data controller**. The note explains expectations under existing data protection law rather than creating new law (same source).

**Relation to earlier entries**: this is the first primary Kenyan government document in this wiki, but it is a different instrument (regulator guidance) from the unified API platform recorded above, which still rests only on secondary reporting. It complements rather than contradicts the platform's bounded-authority model. It still does not describe agent-specific identities or credentials. See [[agent-authorization-and-delegation]], [[2026-11-30-ai-agent-identity-news]].

## Related pages

- [[agent-authorization-and-delegation]]
- [[ai-agent-identity]]
- [[australia-ai-agent-policy]]
- [[singapore-ai-agent-policy]]
- [[estonia-ai-agent-id]]
- [[2026-09-24-ai-agent-identity-news]]
- [[papua-new-guinea-ai-agent-policy]]
- [[2026-11-30-ai-agent-identity-news]]
