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

## List of models chosen

All done through [OpenRouter](https://openrouter.ai/).

 1. deepseek/deepseek-v4-pro-0813
 2. x-ai/grok-4.7
 3. qwen/qwen3.8-max-prime
 4. google/gemini-4-carbon
 5. mistralai/mistral-large-4-0
 6. moonshotai/kimi-k3.1-pro
 


