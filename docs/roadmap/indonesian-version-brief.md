# Indonesian Version: Ready-to-Use Brief

**Status:** On the roadmap (owner, 2026-11-29). Not designed or built yet; start only when the owner asks.
It comes after the team collaboration phase and Pip (see `README.md`).

---

## 1. Goal

**Make once, publish twice:** every video gets an English version for the international audience and an
**Indonesian version** for the Indonesian audience. Both versions share the same animation. Nothing is
redrawn.

## 2. Decisions already made (with the owner)

- **Two full versions (option 2).** The Indonesian version gets its own voice, burned-in captions, labels,
  cover, title, description and tags. Subtitles alone (option 1) are the fallback; YouTube multi-audio
  (option 3) is not relied on.
- **Recommended:** two accounts, one English and one Indonesian, on both YouTube and TikTok. The owner
  decides; this is a recommendation, not a requirement of the build.
- **Pip is bilingual from day one** (planned in the Pip phase). This phase adds the Indonesian *video*.

## 3. How it would work

1. **Quill** *adapts* the approved English script into natural Indonesian, with local examples where they
   help. It is not a word-for-word translation. The facts and the scene structure stay the same.
2. **Echo** records the Indonesian voice and the word timings.
3. **Iris and Flip** re-time the same shot list to the new voice; captions, tags and labels come out in
   Indonesian. Indonesian is often longer, so beats stretch and the safe zone and overlap checks run again.
4. **Sage** checks the Indonesian: meaning, facts, natural phrasing and hook timing.
5. **Pip** writes the Indonesian title, description, tags and cover.
6. **Owner gates:** approve the Indonesian script and voice, then the final video. Changed-lines-only
   re-approval keeps this short.
7. A flag such as `/make-video "..." --lang id` (or `--langs en,id` for both) is decided in the design.

## 4. Biggest unknown: the Indonesian voice (test first)

The current engine (Kokoro, voice `am_adam`) has **no Indonesian voice**, as far as is known at the time of
writing. The phase starts with a **voice test**: 2–3 candidates, a short sample each, and the owner chooses.

Candidates to check, each with its licence (commercial use matters if the owner monetises), quality,
offline use and Windows support:
- free local voices (quality and licences vary; some forbid commercial use);
- online voices (for example Microsoft's; good quality, but they need internet and their terms must be
  checked);
- the owner's own recorded voice.

The test must also check word-timing accuracy, because captions and animation depend on it.

## 5. Constraints

- Same as the project: offline where possible, no paid services without the owner's approval, telemetry
  off, Windows-safe, never widen `.claude/settings.json`, and the owner's personal info never in files or
  requests.
- The English pipeline and output must not change (golden checks).
- `lessons.md` gets an Indonesian section (phrasing preferences, words to avoid).

## 6. Open questions for the design conversation

1. Which voice, after the test? Male or female, and what tone?
2. Make both versions in every run, or Indonesian only on request?
3. Formal ("Anda") or casual ("kamu") Indonesian? The samples so far use casual "kamu".
4. Should the Indonesian version get local examples (e.g. Indonesian places) or stay identical?

---

## Copy-paste prompt

```
I want to start the Indonesian version phase for the video agent team.
Read docs/roadmap/indonesian-version-brief.md first, plus docs/roadmap/README.md,
lessons.md and the latest specs in docs/superpowers/specs/.

Please:
1. Check that the collaboration phase and Pip are built and merged. If not, tell me and ask
   whether to continue anyway.
2. Start with the Indonesian voice test: 2-3 candidates with licence notes and a short
   sample of each, and let me choose.
3. Use the brainstorming skill for the open questions (one at a time, with your
   recommendation), then write the design doc for my approval.
4. Build with subagent-driven development and show me an Indonesian test video before merging.
Don't merge to main until I approve.
```
