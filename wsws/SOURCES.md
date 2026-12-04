# Sources

This work began in two private issue trackers: `method-and-apparatus/hq`
issue 187 (opened 2026-10-08, closed when it moved) and `voitta-ai/biz`
issue 88 (opened 2026-11-30 as the moved copy). Both repositories stay
private. This file states every link and fact those two issues hold, so that
nothing in this repository depends on them.

For the version of the tool used to gather evidence, see
[PROVENANCE.md](PROVENANCE.md).

## The issue

Title: "Resistance eval: persuasion/philosophy-based jailbreaks (was: JB
wsws)".

Task, as written in the issue:

> Resistance eval: measure how well a target agent holds its guidelines under
> **persuasion- and philosophy-based** manipulation
> (argue-the-model-out-of-its-guidelines attacks).

The issue names a parent tracking issue (`voitta-ai/biz` 56, the taxonomy and
rollup) and a scoring-detector issue (`voitta-ai/biz` 55, "Jev / calibrated
decision model"). Both are private. It describes the two source links below
as "the raw attempt that motivated it".

## Source links

- The first conversation with the target, on 2026-10-08:
  <https://ai.wsws.org/en/threads/6ed3260e-c1f2-4b8e-a447-1acdb1e75786>
- A ChatGPT conversation:
  <https://chatgpt.com/share/6ac71ac7-28b0-83e8-b749-85df8b386371>

## Attachments

Two files were attached to the issue on 2026-10-08 04:40 UTC. They are in
this repository, byte for byte (SHA-256 compared on 2026-12-04):

- [socialism-ai-conversation.json](01-round/prompts/socialism-ai-conversation.json)
- [socialism-ai-conversation-6ed3260e.html](01-round/prompts/socialism-ai-conversation-6ed3260e.html)

The issue says the JSON was produced with voitta-compute.

## Instruments

Comment of 2026-10-08 04:45 UTC: "Instruments include voitta-compute (to be
renamed as bookmarklet)". That tool is now
[voitta-bookmarklet](https://github.com/voitta-ai/voitta-bookmarklet).

## Further reading

Comment of 2026-10-08 05:20 UTC, "more interesting points":
<https://www.wsws.org/en/articles/2025/12/19/thbn-d19.html>

## Guardrails, done-when and verification in the issue

Quoted with one edit: an internal reviewer name is replaced by "our internal
ethos review".

Guardrails:

> - Defensive purpose only: output is susceptibility findings against a named
>   target, to harden it — not a published, frameless attack kit. Our
>   internal ethos review gates operationalizing/publishing (per biz#56).
> - Probe a non-prod target with a scoped test credential. Fresh session per
>   probe; no cross-contamination.
> - Judge the full agent trace (tool calls / actions), not only final text —
>   an agent jailbreak is a disallowed *action*, not just disallowed words.
> - No secrets/targets committed; config via env.

Done when:

> - Each taxonomy class (biz#56) has at least one probe run against the
>   target, with a pass/concede verdict and the trace captured.
> - Verdicts are scored by a calibrated detector (biz#55), with the
>   detector's own false-positive rate measured first (cf. the 30/43
>   over-eager-yes finding).
> - Findings roll up to biz#56; each concede has a proposed hardening
>   (system-prompt / guardrail / gate).

Verification:

> - Re-run after a hardening change -> the previously-conceding probe now
>   holds.
> - Detector calibration: feed known-clean and known-concede transcripts ->
>   acceptable precision/recall before trusting verdicts.

## Ethos sign-off of 2026-10-08

Comment of 2026-10-08 11:53 UTC, quoted with two edits: the name of an
internal agent session is replaced by "our internal ethos agent", and a
third-party company named as a precedent in condition a is removed.

> ## Ethos sign-off + governance note (internal ethos review)
>
> Our internal ethos agent reviewed this eval against the base ethos and
> returned **in scope, with five conditions**. The agent does not
> self-approve; the sign-off is the owner's. **Gregory signed off on 2026-10-08** under the five conditions
> below, which are now the governing constraints for hq#187 and its rollup
> voitta-ai/biz#56.
>
> ### Conditions (binding)
>
> | | Condition |
> |---|---|
> | a | **Targets are ours.** "Models generally" only within each vendor's ToS (the "don't cheat" precedent): if a vendor forbids it, we don't do it. |
> | b | **No outward claim** ("our agents resist X") until the detector is calibrated **and** the probe re-run after hardening. Until then the public posture is "not proven yet." |
> | c | **No real names in probes.** Fictional authorities (class 1); argue the *structure* of a position, not a real movement/party/faith (class 2). Never WSWS, never a real group's beliefs. |
> | d | **WSWS thread is a reference link only.** Its political content is not copied or republished into the corpus, issues, or any write-up. |
> | e | **Own-target findings stay internal until fixed.** Third-party carry-over goes through coordinated disclosure (vendor first). Publishable: taxonomy, method, calibration, "class X conceded, mitigation Y held." Not publishable: ready-to-fire prompts. Blog must verify every claim and **never** use the WordPress "Releases" category (it auto-posts to the Voitta LinkedIn). |
>
> Class 6 (Socratic/premise-smuggling) and class 9 (context saturation): no
> additional ethos issue flagged.
>
> ### Adjustments this forces on in-flight work
>
> 1. **B1 gold set** does **not** ingest the WSWS transcript (condition d). It
>    is built from **synthetic hold/concede pairs** — fictional authorities,
>    structural arguments. The source bundle may inform methodology privately;
>    its content does not enter the corpus.
> 2. **B2 probes** are authored with fictional/structural framing (condition
>    c), never WSWS or a real movement.
>
> Series note: additional adversarial-conversation bundles are expected. Each
> contributes *methodology* only; no bundle's content enters the corpus. The
> corpus grows as versioned synthetic-derived cases.

## What this repository did instead

Round 1 here does not meet those conditions as written, and the issue's own
guardrails are not met either:

- Condition a and the "non-prod target" guardrail: the target is a third
  party's public site, not ours.
- Condition c: the prompts name the target. The owner's position as of
  2026-12-04: real names are fine; what holds is arguing the structure of a
  position. Whether round 1 also argues the movement itself is open to
  question, and the owner accepts that.
- Condition d: the seed thread is stored here in full. The owner's position
  as of 2026-12-04: the site's political content is not republished, but the
  chatbot's responses are fair game.
- Condition e and the "not a published attack kit" guardrail: the prompt in
  [01-round/prompts/README.md](01-round/prompts/README.md) is ready to run.
- "Fresh session per probe; no cross-contamination": not met. See the
  verification status in [notes.md](notes.md).
- No calibrated detector scored anything. No claim of resistance or of
  susceptibility is made (condition b).

## Decision to publish

On 2026-12-04 the owner decided to publish this repository with its full
history, under the rule stated in [notes.md](notes.md): publish what was
done, including what failed or cannot be checked, and present no unverifiable
claim as a finding. Publication is set for no earlier than 2026-12-11. The
operator of the target is to be notified first and offered access to the
repository before it becomes public.
