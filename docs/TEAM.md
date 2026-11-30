# The Video Team: Who Does What, and How They Work Together

This page describes the team **as it works today**, after the vertical phase. Planned changes are listed
at the end.

---

## 1. The team at a glance

| Agent | Role | Look in the studio | Makes | Room |
|---|---|---|---|---|
| **Producer** (the coordinator, no character) | Runs the whole job, passes work between agents, asks you for approvals | — | Run folder, progress board, approval cards | — |
| **Quill** | Story writer | Round glasses, cardigan, coffee mug | The narrated script | Writers' Room |
| **Echo** | Voice | Big headphones, hoodie | The narration audio and word timings | Recording Booth |
| **Iris** | Designer | Beret, paint palette | The shot list, storyboard, style and sound plan | Art & Animation |
| **Flip** | Animator | Backwards cap, drawing tablet | The finished video (MP4) | Art & Animation |
| **Sage** | Reviewer | Older, grey beard, clipboard | A PASS or FIX report at every step | Review Room |
| **You** (the owner) | Final say | — | Approvals and feedback | — |

---

## 2. Each agent in detail

### Producer: the coordinator
- **Job:** starts a video when you type `/make-video "topic"`, runs the steps in order, sends each piece
  of work to Sage, and stops to ask you at the approval points.
- **Keeps track of:** the run folder (`videos/<date>-<topic>/`), the step, the round and the state.
  The studio board shows these.
- **Never:** writes the script, voice, design or video itself. It only coordinates.
- **Also handles:** resuming an unfinished video (`--resume`), "stuck" cards, and saving your feedback.

### Quill: the story writer
- **Job:** writes the narrated script, scene by scene. Every sentence must be something that can be
  **shown** in a scene, not just said.
- **Follows:** the video type's recipe (**explainer** or **what-if**) and the format. A vertical short has
  a hook in the first 2 s, one idea every 5–8 s, and 45–75 s in total.
- **Writes for each scene:** the narration, what the viewer should understand, and a visual idea. The
  script ends with a list of key facts for Sage to check.
- **Reads first:** the lessons notebook (`lessons.md`: "everyone" and "Quill" sections).
- **Output:** `01-script/script.md`.

### Echo: the voice
- **Job:** records the narration with the local voice (Kokoro, "Adam"), scene by scene.
- **Checks:** listens back with a local transcript to make sure every word was spoken correctly.
- **Produces word timings:** these drive the captions and the animation timing.
- **Never:** changes the words. A wording change goes back to Quill.
- **Output:** `02-voice/` (audio files, `manifest.json`, `words.json`).

### Iris: the designer
- **Job:** turns every sentence into a **beat**: what happens on screen, in which place, with which moves
  and camera.
- **Uses:** the place library (11 drawn places) and props first. A new place is drawn only when needed.
- **For vertical:** keeps the action above the captions, plans tall reveals and pans, keeps labels in the
  phone-safe area, and decides where the host stands or steps into the scene.
- **Also plans:** music and sound effects (`sound.json`).
- **Output:** `03-design/` (shot list `shots.json`, `storyboard.md`, `style.json`, `sound.json`).

### Flip: the animator
- **Job:** builds the video from Iris's shot list with the video kit (places, the host, camera,
  effects, captions, labels).
- **Draws:** only custom moves or new places that the kit doesn't have yet.
- **Checks his own work:**
  - looks at snapshots of every scene;
  - runs the **overlap check** (no text on faces) and the **safe-zone check** (no text under app
    buttons).
- **Renders:** mixes the audio and renders the MP4. If a render is cancelled, it retries automatically
  with safer settings.
- **After your final approval:** saves any new places to the library for future videos.
- **Output:** `04-video/out/video.mp4` and `04-video/credits.md`.

### Sage: the reviewer
- **Job:** checks every step **before you see it**, against a checklist:
  - the recipe and the hook;
  - "show, don't tell";
  - facts and scale (Sage may check facts online);
  - the audience;
  - vertical framing, the safe zone and readability.
- **Verdict:** **PASS** (the work goes on), or **FIX** with a list of must-fix items (the work goes back
  to the same agent).
- **Limit:** up to **3 rounds** per step. If it still doesn't pass, a **"stuck" card** asks you to accept
  it anyway, give directions, or cancel.
- **Output:** `review/gate-<n>-round-<r>.md`.

---

## 3. How they work together (today)

```mermaid
flowchart LR
    You([You: /make-video]) --> P[Producer]
    P --> Q[Quill: script] --> S1{Sage: gate 1} --> O1([You approve script])
    O1 --> E[Echo: voice] --> S2{Sage: gate 2} --> O2([You approve voice])
    O2 --> I[Iris: design] --> S3{Sage: gate 3}
    S3 --> F[Flip: video] --> S4{Sage: gate 4} --> O3([You approve final video])
    S1 -- FIX --> Q
    S2 -- FIX --> E
    S3 -- FIX --> I
    S4 -- FIX --> F
    O3 --> L[(Lessons notebook)]
```

**In words:**
1. **Quill writes**, and Sage checks the script. FIX goes back to Quill. On PASS, **you approve the
   script**.
2. **Echo records**, and Sage checks the voice. On PASS, **you approve the voice**.
3. **Iris designs**, and Sage checks the shot list. There is no owner stop here.
4. **Flip animates and renders**, and Sage checks the video. On PASS, **you approve the final video**.
5. **Lessons:** if you gave feedback, a card asks which lessons to keep in `lessons.md`. Every agent reads
   that notebook at the start of the next video.

**How information moves:** through **files** in the run folder. Each agent reads the previous agents'
files. For example, Iris reads the script and the word timings, and Flip reads the shot list.

**Your feedback:**
- **Script changes** go to Quill.
- **Voice changes** go to Echo, or back to Quill if the words must change.
- **Final-video changes** at that step are about the sound (music and effects).

Each change is checked by Sage again before you see it.

**The studio dashboard** shows the agents walking to their desks, carrying work to the next agent,
PASS/FIX stamps, and your approval cards on the big board.

---

## 4. Honest limits today

- **A relay, not a conversation.** The agents don't talk to each other. Each one does its job and hands
  over the files.
- **No sending work back between agents.** If Iris finds a line hard to animate, or Flip finds a shot
  that doesn't work, they can only work around it or leave a note. Only Sage's FIX and your feedback send
  work back.
- **One video at a time.** Renders on one PC can't run in parallel safely.

---

## 5. Planned changes (see `docs/roadmap/README.md`)

| Phase | What changes in the team |
|---|---|
| **1. Team collaboration** (next) | **Early team read:** Iris and Flip read the script and flag hard-to-show lines before you see it. **Send-back requests:** any agent can ask an earlier one for a change, with a reason, and the other agent can accept or decline. **Questions:** for example, Iris asks Quill "is the friend a kid or an adult?". **Sage decides** when two agents disagree. Limits keep it short. The studio shows the talk as speech bubbles. |
| **2. Pip, the publisher** | A new agent with a desk. After your final approval, Pip writes the title, description, tags, hashtags, cover and subtitles, in English and Indonesian, plus an upload checklist. Samples are in `docs/publish-samples/`. |
| **3. Indonesian version** | The same team makes an Indonesian version of each video: Quill adapts the script, Echo records an Indonesian voice, Flip re-times and renders, Sage checks, Pip writes the Indonesian post. |
| **4. Batch queue** (optional) | Several topics in one go, rendered one at a time. |
