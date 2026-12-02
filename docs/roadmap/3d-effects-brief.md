# 3D Special Effects (Blender): Ready-to-Use Brief

**Status:** On the roadmap (owner, 2026-11-29; switched from Three.js to **Blender** on 2026-12-02). It is not
designed or built yet. It comes after the earlier phases in `README.md`. Start it only when the owner asks.

**How to use this file:** when you want to start this phase, open Claude Code in this project and paste the
prompt at the bottom.

---

## 1. What this phase adds

Short **3D moments** (2–5 s) inside the normal 2D cartoon videos, made in **Blender** and placed inside a
scene. Examples: a spinning globe that dives to a country, the Moon orbiting the Earth, a camera flying
between molecules, a volcano with smoke and lava. The main look stays **2D**: 3D is a special effect, not a
style switch.

## 2. Decisions already made (with the owner)

- **The tool is Blender,** which the owner has installed. It replaces the earlier Three.js idea.
  - It gives better lighting, toon outlines and real simulations (smoke, fluids, explosions).
  - It renders reliably frame by frame, offline.
  - It can be driven by scripts from the command line (`blender -b -P script.py`), so the agents build and
    render shots without the owner opening Blender.
  - What Blender renders belongs to the owner. Blender's GPL licence does not cover output.
- **3D is optional and occasional.** It is used where it adds something: space, globes, cutaways,
  molecules, simulations, 3D comparisons. It is **never used for characters**; the host and all characters
  stay 2D.
- **The first effect is the spinning globe,** with `spin`, `dive_to <country>` and a cut to a 2D place. It
  fits the planned "Indonesia in 60 seconds" series as an opener.
- **Test before building.** See §5.

## 3. Owner's PC (given 2026-12-02)

- **GPU:** AMD Radeon RX 7800 XT, 16 GB. The owner wrote "RX 78000 XT", read as the RX 7800 XT; confirm
  at the start of the phase.
- **Blender:** 5.3.0.
- **What this means (assumptions to verify in the test):**
  - **Eevee** (Blender's fast engine) should render toon shots quickly on this card, likely seconds per
    frame or less.
  - **Cycles**, the realistic engine, works on AMD cards through HIP on Windows, but is much slower. It
    is used only if a shot needs it.

## 4. How it would work (the agreed approach)

1. **Shot scripts:** reusable Blender Python scripts per effect (`globe`, `moon_orbit`, `molecules`,
   `volcano`, …), with parameters such as the country, duration and colours. They live in the repo,
   pinned to Blender 5.3, with the version checked at start.
2. **Style:** toon shading (flat colour bands via Shader-to-RGB or a toon ramp), outlines
   (Freestyle or Line Art), and the kit's palette. Map textures are our own flat cartoon map (preferred),
   or a free-to-use NASA image with its licence recorded in the credits.
3. **Render:** Eevee, 1080×1920 (or 1920×1080), 30 fps, as a PNG sequence or transparent video. The frame
   count is exactly the beat's length, so the shot stays in sync with the voice.
4. **Into the video:** the kit places the rendered clip as a layer inside a scene, with the 2D parts
   (captions, labels, the host) on top. The existing safe-zone and overlap checks still run.
5. **Moves:** 3D camera moves (`spin`, `orbit`, `dive_to`, `fly_through`) named in Iris's shot list
   and listed in MOVES.md.
6. **Agents:**
   - **Iris** plans a 3D shot only when it shows something better than 2D.
   - **Flip** runs the Blender script and renders.
   - **Sage** checks the style match, the sync and the facts. For example, the globe's geography must be
     right.
7. **Caching:** a rendered 3D shot is saved and reused when its parameters don't change. A finished
   globe opener renders once.

## 5. The test (first task of the phase) and the fallback

The test must answer these questions:
- Can Blender 5.3 be driven reliably **from the command line** on the owner's Windows PC (path with
  spaces, GPU on)?
- **Render time** for a 3–5 s globe shot on the RX 7800 XT, with Eevee.
- Does the **toon look match** the 2D places? Show the owner a style sheet before going further.
- Does the video engine (HyperFrames) play a **rendered clip inside a scene** frame-accurately?
- **Development in the cloud:** can Blender be installed in the cloud workspace for building and
  testing? If the network blocks it, the scripts are tested on the owner's PC.

**Fallback if the test fails:** a 2D globe, made from a flat map scrolling inside a circle with shading.

## 6. Effects after the first one

| Effect | Effort | Notes |
|---|---|---|
| Moon orbit, solar system | Small | Reuses the globe |
| Earth layers cutaway | Small–medium | A sphere with a slice removed |
| Molecules, atoms, crystals | Small | Balls and sticks |
| 3D bars, size comparisons | Small–medium | Basic shapes |
| Volcano with smoke and lava | Medium | Blender simulation; fits Krakatoa |
| Ocean waves, splash, explosion | Medium | Simulations; explosions useful for action videos |
| 3D characters | Large | **Not planned.** Characters stay 2D |

## 7. Constraints (same as the rest of the project)

- Free and offline; no paid add-ons or assets without the owner's approval; telemetry off.
- Landscape and existing vertical output must not change (golden checks). 3D is used only when a shot asks
  for it.
- Windows-safe paths and subprocess lists; never widen `.claude/settings.json` without the owner's
  approval.
- Original art only. Every texture or asset licence is checked and recorded in the credits.
- The owner's personal info never goes into files or requests.
- The owner approves the style sheet before the effect is used in videos.

## 8. Open questions for the design conversation

1. Confirm the GPU model (RX 7800 XT?) and the Blender install path.
2. Globe look: a flat cartoon map (our own art) or a NASA image with toon shading?
3. Should the globe become a fixed series opener?
4. Which effect comes second (Moon orbit, molecules or volcano)?
5. What render-time limit per 3D shot does the owner accept?

---

## Copy-paste prompt

```
I want to start the 3D special effects phase (Blender) for the video agent team.
Read docs/roadmap/3d-effects-brief.md first; it has the decisions already made,
my PC details, the approach, the constraints and the open questions. Also read
lessons.md, docs/roadmap/README.md and the latest specs in docs/superpowers/specs/.

Please:
1. Tell me which earlier roadmap phases are not done yet, and ask whether to continue anyway.
2. Use the brainstorming skill: ask me the open questions one at a time (with your
   recommendation), then write the design doc.
3. Start with the test (Blender from the command line, render time on my GPU, style match,
   clip inside a scene) and show me a style sheet before building more. If the test fails,
   use the 2D-globe fallback.
4. Build with subagent-driven development, then show me a test video with the globe
   before merging to main.
Don't merge to main until I approve.
```
