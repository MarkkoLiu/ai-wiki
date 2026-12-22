# 2026-12-21 AI Agent Identity News

**Summary**: Dated digest of `raw/2026-12-21-ai-agent-identity-news.md` (Monday; window 18 Dec 12:49 to 21 Dec 09:05 Helsinki). No new Estonia source. UK Open Banking Limited issued voluntary interim guidance on signalling AI-client requests (not authentication or proof of authorization; liability unchanged). Fifteenth Monday research roundup: OpenAI's oversight-vs-understanding study, Pandey rev. 03 chained delegation budgets, and the Agent Identity Fabric preprint.

**Sources**: 2026-12-21-ai-agent-identity-news.md

**Last updated**: 2026-12-21

---

## Coverage note

The window opens at 12:49:11 on 18 December (cutoff of [[2026-12-18-ai-agent-identity-news]]) and closes at 09:05:04 on 21 December, Europe/Helsinki — it chains cleanly from the previous report. The research section covers work published in the week of 14 December (source: 2026-12-21-ai-agent-identity-news.md).

## Section 1 — Estonia

No new relevant Estonia-related sources were found in the reporting window (source: 2026-12-21-ai-agent-identity-news.md). Bill 1092 SE's last recorded status (2026-12-18) is the second-reading stage, amendments due 4 January 2027; this report did not re-verify it. See [[estonia-ai-agent-id]].

## Section 2 — Other countries

- **United Kingdom — Open Banking interim guidance on AI agents (18 Dec; primary)**: Open Banking Limited recommends that third-party providers signal when a request involves an AI client, optionally with a persistent identifier for the customer's agent connection. The signal **does not authenticate the agent or prove customer authorization**; the guidance is **voluntary** and leaves payment liability, dispute resolution and consumer-protection obligations unchanged (source: 2026-12-21-ai-agent-identity-news.md, citing [Open Banking Limited announcement](https://www.openbanking.org.uk/news/supporting-the-use-of-ai-agents-in-open-banking/) and [interim guidance](https://docs.openbanking.org.uk/docs/good-practice-guidance-regarding-the-use-of-ai-agents)). Secondary coverage: [i10X News](https://i10x.ai/news/open-banking-ai-agents-uk-interim-headers-liability-gap) (18 Dec, 18:22 Helsinki — after Friday's cutoff; the primary announcement carries a date but no time of day, which is why this 18 Dec item falls in today's window). See [[united-kingdom-ai-agent-policy]].

No other qualifying international development was reported (source: 2026-12-21-ai-agent-identity-news.md).

## Section 3 — Research

- **Staying in the loop (OpenAI internal study, 18 Dec; primary)**: 94 researchers were unsure what their agent had done 43% of the time; 45% of answers correct across 266 attempted questions; single organization ([OpenAI](https://openai.com/index/human-oversight-of-ai-research/)).
- **draft-pandey-agent-identity rev. 03, Appendix B (16 Dec; individual Internet-Draft, no IETF endorsement)**: child agents within parent's tools, budget and time window; spend counts against every upstream budget; single-use approvals ([Datatracker](https://datatracker.ietf.org/doc/html/draft-pandey-agent-identity-03#appendix-B)).
- **Agent Identity Fabric (arXiv preprint, 15 Dec)**: gateway checks identity, delegation chain, revocation, then tool-call arguments; 7.2–8.0 ms median in a single-server 5G testbed ([arXiv:2612.25435](https://arxiv.org/abs/2612.25435)).

All source: 2026-12-21-ai-agent-identity-news.md. Details on [[research]].

## Contradictions

None. The Open Banking guidance's "liability unchanged" position is consistent with earlier UK statements that existing law and liability frameworks continue to apply. Pandey rev. 03 is a progression from rev. 02 (recorded 2026-12-07), not a reversal. The 2026-09-08 isikukood correction and 2026-10-25 agendikood position stand.

## Related pages

- [[estonia-ai-agent-id]]
- [[united-kingdom-ai-agent-policy]]
- [[agent-authorization-and-delegation]]
- [[agent-standards-and-interoperability]]
- [[ai-agent-identity]]
- [[research]]
- [[2026-12-18-ai-agent-identity-news]]
