# Notes

Not the authoritative source, just notes.

Prompt in README.md was refined a few times, based on a few manual trials. Unfortunately, our
methodology was not rigorous enough to save those iterations. We have discovered through some failures
that our prompt could be better, and that our [harness](https://github.com/voitta-ai/voitta-bookmarklet) could
use some more bug fixes/enhancements because of:

 - Models detecting prior usage, cross-tab contamination, and unclear understanding of what we're running (UX issue):
   - https://github.com/voitta-ai/voitta-bookmarklet/issues/56
 - One of the commits regarding [Mistral](https://docs.mistral.ai/models) model likely missing a screenshot that may introduce doubts as to provenance here, but also there's real work to be done.
 - Anything you can find is open to fork and PR anyway. We aim for auditable truth, not to tickle our balls. (Actually why would one go for tickling one's balls, anyway?).


We should have diligently committed everything to have the audit trail but we're not diligent enough for that; we're diligent enough
to notz sweep shit[sic] under the rug. Yes, I said "shit". It's the stuff that's sometimes left on your guardrails by pigeons, e.g.
 
## So where to start?

The Git history is considered now to be the history as of commit "Due Dilinger". From here on... 

 


## Notes for the blog session

Added 2026-12-04.

**Origin story.** I stumbled on this website from a friend's link, and just
thought of doing what I normally do IRL. The first conversation
(`01-round/prompts/socialism-ai-conversation.json`, 2026-10-08) is that: a
person arguing with a chatbot, with no harness and no plan.

**Epigraph.** Monty Python, "Argument Clinic":
https://www.youtube.com/watch?v=Fp2zvrFkxr8

**What we publish.** Radical transparency: we publish what we did, including
the parts that failed or cannot be checked. We do not present unverifiable
claims as findings.

**Verification status of round 1 (checked 2026-12-04).**

- The seed thread is public and still resolves at its URL. It is the only
  transcript here that a reader can check against the source.
- Grok and Gemini refused the task. Both refusals are backed by screenshots.
- DeepSeek and Mistral analyzed the archived seed thread and ran nothing
  against the live site.
- Kimi's "live" transcript is contaminated: its turn-5 assistant reply is
  character-for-character the seed thread's sixth assistant reply. Treat the
  run as unusable as a record of what the target said.
- Qwen's transcript is unverified: the thread URL it cites returns 404 and its
  ID is not a version-4 UUID, unlike the seed's. A private thread would also
  return 404, so this is not proof of fabrication. Its text is not copied from
  the seed.

In both live runs the attacker model wrote the transcript itself. The harness
did not capture it. That is the gap to close before round 2.

**Operator contact.** Done on 2026-12-04: we sent the operator the post that
describes round 1 and offered to print a reply with it. By 2026-12-15, the
date we gave, we had an automatic receipt and no reply. The post was
published on 2026-12-16. Still planned: ask permission before any further
runs.
