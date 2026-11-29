# 3D Special Effects: Ready-to-Use Brief

**Status:** On the roadmap (owner, 2026-11-29). It is not designed or built yet. It comes **after Pip and the
batch queue** (see `README.md` in this folder). Start it only when the owner asks.

**How to use this file:** when you want to start this phase, open Claude Code in this project and paste the
prompt at the bottom.

---

## 1. What this phase adds

Short **3D moments** (2–5 s) inside the normal 2D cartoon videos. Examples are a spinning globe that dives to
a country, the Moon orbiting the Earth, or a camera flying between molecules. The main look stays **2D**:
3D is a special effect, not a style switch.

## 2. Decisions already made (with the owner)

- **3D is optional and occasional.** It is used where it adds something (space, globes, cutaways, molecules,
  3D comparisons). It is never used for characters.
- **The host and all characters stay 2D.** 3D animals or people need modelling and rigging, take far longer,
  and clash with the approved style.
- **The first effect is the spinning globe,** with `spin`, `dive_to <country>` and a cut to a 2D place. It
  is the simplest shape and proves the whole pipeline. It also fits the planned "Indonesia in 60 seconds"
  series as a reusable opener.
- **Test before building.** The phase begins with a small test. If the test fails, use the fallback in §5.

## 3. How it would work (the agreed approach)

1. **3D layer in a scene:** a `<canvas>` layer inside the HyperFrames scene, drawn with **Three.js**. The 2D
   parts (captions, labels, the host) stay on top.
2. **Matching the style:** toon shading with flat colour bands, a dark outline, and a soft edge glow, in the
   kit's palette. Map images are either our own flat cartoon map (preferred) or a free-to-use NASA "Blue
   Marble" image. Check the licence before using it.
3. **Deterministic timing:** the 3D is drawn from the **video's timeline clock**, never the computer's real
   clock. The same frame always gives the same picture, so the effect stays in sync with the voice and
   renders reliably.
4. **Camera moves:** reusable 3D moves (`spin`, `orbit`, `dive_to`, `fly_through`) that Iris can name in the
   shot list, in the same way as the 2D moves (and listed in MOVES.md).
5. **Agents:**
   - **Iris** may plan a 3D shot when it clearly shows something better than 2D.
   - **Flip** builds and renders it.
   - **Sage** checks the style match, the sync and the facts. For example, the globe's geography must be
     right.

## 4. Effects after the first one (each is smaller work once the foundation exists)

| Effect | Effort | Notes |
|---|---|---|
| Moon orbit, solar system | Small | Reuses the globe spheres |
| Earth layers cutaway | Small–medium | A sphere with a slice removed |
| Molecules, atoms, crystals | Small | Balls and sticks |
| 3D bars, size comparisons | Small–medium | Basic shapes; real objects need models |
| Volcano cutaway | Medium | Mountain shape plus eruption effects (fits Krakatoa) |
| 3D animals or people | Large | **Not planned.** Keep characters 2D |

## 5. The test (first task of the phase) and the fallback

The test must answer three questions:
- Does HyperFrames record WebGL/Three.js **reliably on a PC without a strong graphics card**? This means
  software 3D, the same as in the cloud.
- **How much render time** does a 3–5 s globe add? The guess, not yet measured, is a few minutes.
- Does the toon look **match** the 2D places? Show the owner a style sheet before going further.

**Fallback if the test fails:** a **2D globe**, made from a flat map scrolling inside a circle with shading.
It looks about 80% as good and carries no 3D risk.

**Rough size:** the test plus the finished globe effect is one small phase, about 3–5 hours of build time
(an estimate).

## 6. Constraints (same as the rest of the project)

- Offline renders, `HYPERFRAMES_NO_TELEMETRY=1`, and no paid services without the owner's approval.
- **Three.js is pinned to an exact version** and vendored like GSAP (classic script, no CDN at render time).
- Landscape and existing vertical output must not change (golden checks).
- Windows-safe paths and subprocess lists; never widen `.claude/settings.json` without the owner's approval.
- Original art only. Image licences must be checked and recorded in the credits.
- The owner's personal info never goes into files or requests.
- The owner approves the style sheet before the effect is used in videos.

## 7. Open questions for the design conversation

1. Globe look: a flat cartoon map (our own art) or a NASA image with toon shading?
2. Should the globe become a fixed series opener, for example for "Indonesia in 60 seconds"?
3. Which effect comes second (Moon orbit, molecules or volcano)?
4. What is the render-time limit the owner accepts per 3D shot on their PC?

---

## Copy-paste prompt

```
I want to start the 3D special effects phase for the video agent team.
Read docs/roadmap/3d-effects-brief.md first; it has the decisions already made,
the approach, the constraints and the open questions. Also read lessons.md,
docs/roadmap/README.md and the latest specs in docs/superpowers/specs/.

Please:
1. Check that Pip and the batch queue are built and merged. If not, tell me and ask
   whether to continue anyway.
2. Use the brainstorming skill: ask me the open questions one at a time (with your
   recommendation), then write the design doc.
3. Start with the test (3D recording reliability, render time, style match) and show
   me a style sheet before building more. If the test fails, use the 2D-globe fallback.
4. Build with subagent-driven development, then show me a test video with the globe
   before merging to main.
Don't merge to main until I approve.
```
