# Product requirements: Noted Learn

**Status:** proposal, not implemented. [Curriculum and rubrics](./curriculum-plan.md) · [Delivery backlog](./curriculum-tasks.md)

## Product decision

Keep the existing sight-reading drills as **Free Practice**. Add **Learn**, a guided keyboard course answering three questions: What do I do now? How do I know I can do it? What should I practise next?

The primary learner is a first-time, self-directed player with access to piano keys but no teacher, notation vocabulary or MIDI expertise. A returning student should be able to resume in one action. A student with an acoustic piano should be able to finish without pretending the browser heard them.

**Outcome:** the learner can independently prepare a short two-hand performance, read a different easy tune and create a musical variation. The 12 milestone rubrics define success. Time spent, lesson views and lifetime accuracy do not.

## Starting point

Source review of [the interface](../index.html), [practice logic](../app.js) and [README](../README.md), not a hardware test:

| Today | Implication for Learn |
| --- | --- |
| Static HTML, CSS, vanilla JavaScript and VexFlow via CDN. | Keep a static deployment. Separate lesson content from notation, input and scoring. No framework or accounts required. |
| Random single notes or sequences of 2, 3, 4, 6 or 8 whole notes. Selecting both clefs chooses one per challenge. | Keep these drills. Add authored phrases, bounded prompt sets, multiple bars and later a simultaneous grand staff. |
| Pitch conversion uses letter position rather than semitone distance. D4 maps to 61 instead of 62; random chromatic pitches collapse to naturals. | Correct and test pitch identity before trusting results. Keep written spelling distinct from sounding pitch. |
| MIDI access is requested at startup. Permission alone can show “connected” with no input. Only positive-velocity note starts are evaluated. | Distinguish device states. Add release, timestamp and simultaneous-note handling in stages. |
| A sequence error schedules a restart; counters are in memory and count key presses. | Keep the drill option. Learn needs recoverable practice, finite assessment takes and saved evidence per skill. |

## Reference hardware: Novation FLkey 37

The full course must work on a 37-key USB MIDI controller with no built-in sound. Use the [setup and range table](./curriculum-plan.md#set-up-a-37-key-keyboard). The following are Release A requirements and apply to every later release:

- **R10 · Range.** Ask the learner to play both end keys with pitch-changing modes off. Do not assume the default octave from the model name. A standard FLkey 37 layout spans 36 semitones; accept both 36–72 and 48–84. Show a 37-key diagram with MIDI 60 highlighted. If the low end exceeds 48, suggest Octave −; if the high end is below 72, suggest Octave +. If the span or pitch classes are unexpected, recheck the input, transpose setting and endpoints before suggesting a shift. Recheck after reconnect or a reported octave change. Setup presses never count as attempts.
- **R11 · Sound.** Offer a user-enabled, velocity-sensitive browser piano for live MIDI input, with at least four simultaneous notes, independent releases and live monitoring off when using external audio. Release all sounding notes on disconnect or exit. Keep demonstrations and click separate from graded input. No DAW or paid plugin required.
- **R12 · Playability.** Keep all required Learn material, including generated prompts and retries, within MIDI 48–72 and the activity's taught range. No mid-exercise shifts. Grade exact octaves, not just note names. For M09 use the written G inversion (D4–G4–B4), not G4–B4–D5. The ungraded keyboard exploration can use all keys. In Free Practice offer a device-range filter intersecting each clef's normal range with the measured keyboard range; preserve unrestricted drills when not selected.

## Student experience

1. **Start.** Choose Learn or Free Practice. Learn offers “Connect a MIDI keyboard”, “Use my own piano” or “Explore on screen”. Show a keyboard diagram and play a high/low example before introducing notation. Explain what each mode can check.
2. **Today.** Show one recommended action, its duration, and the reason for it. Example: “Continue: Leave space · 10 min. Yesterday you kept a beat. Today you'll keep it going during a rest.” Show the full path, checked milestones and optional reviews underneath.
3. **Lesson.** Show a single instruction, replayable example, accessible text alternative, score or keyboard, and controls to slow down, repeat a bar, reveal help or pause. Start sound only on student action. Fade prompts before an independent attempt.
4. **Check.** Show “I can…” criteria before starting. Offer practice or a fresh take. Afterward show each result, one useful correction and a retry or check-off action. Example: “You found all five notes. The rest needs one silent beat. Tap bar 3 with me.”
5. **Return.** Resume the last unfinished activity, not a stale timer. Offer a two-minute review of an earlier skill before new material. Always allow browsing, revisiting and continuing without a pass; skipping never grants a check.

## Functional requirements

| ID | Requirement | Acceptance condition |
| --- | --- | --- |
| R1 | Separate Learn from Free Practice. | Existing modes, clef choices, lengths, new challenge and session counters remain available. Switching views cancels pending playback, input and delayed resets; drills never award course credit. |
| R2 | Support MIDI, physical self-check and on-screen exploration. | Distinguish unsupported browser, denied permission, no input, connected and disconnected. Demonstrate a test key. Allow retry or mode change without losing completed work. On-screen work can check reading and theory but not certify physical playing. |
| R3 | Deliver the authored path. | Each unit contains three lessons, a playable application, a check and a recovery exercise. Every lesson has an objective, prerequisites, example, guided task, independent task, help and exit action. No prompt depends on an untaught skill. |
| R4 | Provide accurate notation and examples. | Score, keyboard, sound and evaluator agree on pitch, octave, spelling, beat, duration and rests. Allow replay, count-in and slower rehearsal. Introduce bass, paired staves, chords and accidentals only where taught. |
| R5 | Give actionable feedback. | In guided work pause at the missed note or loop a selected bar. In a timed take keep going and highlight trouble afterwards. Distinguish wrong octave, wrong pitch, missed start, extra note and timing errors. Never infer posture, finger choice or hand identity from MIDI. |
| R6 | Make progress checkable. | Each milestone lists observable criteria and evidence source. A learner can tick a completed checklist, see its date, revisit it, and undo an accidental check. A partial attempt shows remaining criteria. |
| R7 | Resume and review. | Persist locally by stable course, unit, lesson and activity IDs. On return suggest the earliest unfinished recommended step and an optional review. Completed checks survive reloads, breaks and new failed takes. |
| R8 | Make the course usable without colour, sound or precise timing. | Keyboard-operable controls, visible focus, labelled keys, scalable scores, text feedback and visual beat cues. Provide untimed alternatives and accessible note descriptions. Label substituted visual tasks accurately rather than claiming hearing was tested. |
| R9 | Protect learner data. | Explain browser-local storage and its limits. No account, microphone, uploaded performances or raw MIDI history. Confirm progress reset. Show a visible session-only warning if saving fails. |

## What a check means

- **Not started → In progress → Ready to check → Checked.** A lesson is complete after its independent activity and reflection, not when opened. A checkpoint can be attempted directly. A unit is checked only when its milestone is checked. Show lessons completed separately from milestones, e.g. “9/36 lessons · 2/12 milestones”. All 12 checks complete the course.
- **Evidence:** for each criterion display `App checked`, `Self checked` or `Adapted` with a plain-language explanation. A MIDI result can satisfy pitch and timing; a student confirms technique, expression and creative work. Self-check uses the same itemised rubric with replay and “Not yet”. If timing is adapted, ask the student to count a steady pulse at their own pace. Do not report a measured BPM. Mark mixed evidence explicitly.
- **Integrity:** help, preview of a supposed unseen example, or slowing below the target changes that take to practice. A new independent take restores eligibility. Disconnecting or pausing interrupts a timed take without recording a failure. Restart that take with a count-in. A combined performance must pass its criteria in one take; separate theory and reflection items can be saved independently.
- **Review:** offer a different example at the next session and again roughly a week later. Prioritise missed skills, at most one suggested review per session. A missed review recommends practice without removing a check. Undoing a check updates the total, not unrelated work.
- **Local record:** save content version, resume point, preferences, completed activities, criterion summaries (result, date, source, tempo where relevant), milestone confirmations and review dates. Preserve compatible records across content updates. If a rubric changes, label prior evidence with its version and offer reassessment.

## Assessment rules to pilot

The [unit rubrics](./curriculum-plan.md) supply the actual thresholds. These proposed scoring rules must be trialled with beginner players and real devices before release.

| Task | Rule |
| --- | --- |
| Pitch prompts and untimed patterns | Compare exact sounding pitch including octave. Score first responses only, one per target. A correction is useful practice, not another success. For an exact sequence require every pitch in order, with no extras. Balance the allowed notes across a set. |
| Timed playing | Give one bar of count-in. Match each start to only one nearest expected onset in its part. Begin with a tolerance of ±20% of one beat, capped at 180 ms and below half the nearest gap. At 60 BPM the window is ±180 ms. Report pitch and pulse separately; a wrong key can still be on time. Missing events earn no credit; subtract unmatched extra starts from the corresponding correct count, floor at zero. Never shift all later targets after one miss. |
| Rests and holds | Use note releases as well as starts, pedal off. Allow the same boundary tolerance for releases; require no sounding key inside a rest beyond those margins. If release data is unreliable, ask for a self-check instead of inventing a result. |
| Together notes | For a chord require the exact pitch set sounding together with starts within 120 ms of one another, in any order. For two-part pieces use the written registers to match pitches, not assumptions about which hand played. A joint entry needs both starts within 120 ms and in the beat window. |
| Theory, ear and creation | Use choices, ordering, playing back a heard pattern and explaining a choice. Give a reason after an answer. Use self-checks for open-ended work; never grade taste. |

## Scope and release gates

| Release | Deliverable | Decision to advance |
| --- | --- | --- |
| A · First tune | Units 1–3, guided and independent playing, single-staff rhythm, local checklist, self-check and MIDI. | First-time players can find C, count a rest, play “Out and Back” and resume. Validate the learning loop before authoring the remaining lessons in detail. |
| B · Both hands | Units 4–6, bass, grand staff, held notes, joint entries and review. | A player can follow a hand change and sustain a bass note under a moving melody without false errors. |
| C · Musical vocabulary | Units 7–9, subdivisions, metre, accidentals, scales and chords. | Written, heard and graded versions agree across all new material. |
| D · Independence | Units 10–12, rehearsal tools, unseen reading, ear work, composition, recital and next goals. | Complete all 12 milestones by MIDI-assisted and self-check routes; verify the final rubric against teacher judgement. |

**Pilot targets, not observed results:** recruit five absolute beginners for Release A. At least four should find and play middle C within five minutes without facilitator help, resume on a second visit unaided and complete the first tune by the end of Unit 3. Log where help was needed with consent, not background tracking. Compare at least 20 labelled takes with a piano educator; target agreement on at least 18, with zero known wrong-pitch passes on deterministic test cases. Repeat the comparison for two-hand and recital scoring before their releases. If a gate fails, adjust the lesson or scorer and retest.

**Not in this course:** cloud sync, subscriptions, competitive rankings, microphone transcription, automated posture detection, advanced repertoire, or a general score editor. Use original or appropriately licensed examples. Show required keys before each unit. Confirm device range, tempo tolerances and accessibility alternatives during pilots.
