# Noted Learn: delivery checklist

[Product requirements](./curriculum-prd.md) · [Lesson plan and student milestones](./curriculum-plan.md)

These boxes track **delivery**, not learner progress. Each row names its prerequisites and the evidence needed to close it. Complete one release and its learner trial before expanding the course. Content design and engineering can proceed in parallel within each release.

## A · Prove the journey from first key to first tune

**First working slice:** take one beginner from opening Learn through M01, closing the browser and returning to see the check saved. Do this before building timed grading or scaling up content.

- [ ] **A01 · Capture the baseline** (R1; no dependencies). Record expected behaviour for both practice modes, each clef setting, all five lengths, regeneration, wrong notes, sequence restart and counters. Identify pitch mismatches as defects, not behaviour to preserve.
- [ ] **A02 · Establish pitch accuracy** (R4; A01). Separate spelling, octave and sounding pitch. Test every natural across E2–A5, including C4 = 60, D4 = 62, E4 = 64 and B–C boundaries. Confirm generated natural prompts match displayed and accepted keys in both clefs.
- [ ] **A03 · Storyboard the first lesson** (R2–R3, R8; no dependencies). Draft the first screen, keyboard diagram, sound examples, instructor wording, C4 recovery hint and check-off card. Have a novice follow the instructions without knowing a note name.
- [ ] **A04 · Define the lesson format** (R3–R4; A03). Represent objectives, prerequisites, stable IDs, bars, allowed pitches, examples, help, independent variants, rubric and evidence source. Walk M01 and the four-bar M03 piece through it without special-case lesson logic.
- [ ] **A05 · Separate Learn and Free Practice** (R1–R2; A01, A03). Provide entry, path, lesson and return navigation. Verify no pending drill timer, stale MIDI event, sound or score leaks between views.
- [ ] **A06 · Make setup recoverable** (R2, R8; A05). Test unsupported MIDI, permission denied, permission granted with zero inputs, actual key receipt, hot plug and disconnect. Provide an on-screen keyboard, physical self-check and clear labels for what can be assessed.
- [ ] **A07 · Deliver guided and independent pitch practice** (R3–R5; A02, A04, A06). Play or display a model, constrain keys to taught notes, fade hints, distinguish wrong octave and score first responses. Verify M01 can be practised repeatedly with no score inflation.
- [ ] **A08 · Save and resume checks** (R6–R7, R9; A04, A05). Deliver per-criterion results, learner confirmation, undo, totals, next action and browser-local storage. Test reload, partial work, later failed retries, content version change, blocked storage and confirmed reset.
- [ ] **A08a · Calibrate the FLkey 37** (R10, R12; A02, A06). Check both 36–72 and 48–84 layouts, too-high and too-low settings, semitone transpose, reconnect and an incorrect endpoint. Confirm the correct physical C lights for MIDI 60. Test the optional device filter against both clefs and keep calibration out of scoring.
- [ ] **A08b · Make the controller audible** (R11; A06). Test live piano sound without a DAW, soft/loud playing, four simultaneous keys, independent release, disconnect and external-audio mute. Verify playback cannot award credit.
- [ ] **A09 · Walk the first slice** (A07, A08, A08a, A08b). Complete M01 with an FLkey 37 and separately with a piano and manual checklist. Reload and resume at Unit 2. Confirm an on-screen-only run cannot claim physical performance.
- [ ] **A10 · Build rhythm practice** (R4–R5, R8; A09). Render and play quarters, halves, wholes and rests in 4/4. Add visual pulse, adjustable click, count-in, timestamped starts and releases. Check inside/outside timing boundaries, an extra note, a missed note, a held-through rest, interruption and untimed self-check.
- [ ] **A11 · Author Units 1–3** (R3–R6; A09). Finish all nine lessons with original demonstrations, diagrams, practice variants, independent prompts and recovery activities. Have a piano educator verify hand positions, vocabulary, score and beat totals.
- [ ] **A12 · Pilot Release A** (A10, A11). Run M01–M03 end to end. Check keyboard-only navigation, zoom, no audio, no colour cues, small screen and Free Practice regression. Run the five-beginner trial and educator comparison in the PRD. Resolve failed gates before B.

## B · Read with either hand

- [ ] **B01 · Add bass and grand staff** (R4; A12). Show single and paired staves, aligned beats, hand rests and both spellings of middle C. Confirm responsive layout and spoken/text equivalents.
- [ ] **B02 · Support overlapping notes** (R4–R5; B01). Track simultaneous starts and independent releases. Test a sustained C3 under four RH notes, reversed onset order, late joint starts and release encoded as zero-velocity note-on.
- [ ] **B03 · Schedule short reviews** (R7; A12). Offer a different earlier example on return and roughly a week later. Test skipped days, a missed review and a previously checked milestone. Never force a review before new work.
- [ ] **B04 · Author Units 4–6** (R3, R6; A12). Prepare nine lessons, interval pairs, bass echoes, alternating-hand bars and the M06 performance. Verify no unfamiliar pitches or finger changes appear without instruction.
- [ ] **B05 · Validate Release B** (B02–B04). Observe a beginner switching hands and combining parts. Compare scoring with an educator using the PRD gate, test manual checks and confirm M01–M03 survive the upgrade.

## C · Connect theory to playing

- [ ] **C01 · Extend metre and durations** (R4–R5; B05). Render, demonstrate and assess eighth pairs, dotted halves and 3/4. Verify the M07 exercise has 12 starts across four bars and does not double-count subdivisions.
- [ ] **C02 · Teach written and sounding pitch** (R4; B05). Add sharp, flat, natural and key-signature notation with bar resets. Check C sharp and D flat sound alike but look different, and F sharp persists correctly in G major.
- [ ] **C03 · Evaluate chords** (R5; B05). Distinguish broken and blocked triads. Test missing and extra keys, different press orders and starts either side of the chord tolerance. Keep self-check available.
- [ ] **C04 · Author Units 7–9** (R3, R6; B05). Produce nine lessons with listen/compare prompts, waltz, scale fingering, major/minor contrast and C–F–G–C accompaniment. Require a played example for every theory topic.
- [ ] **C05 · Validate Release C** (C01–C04). Have an educator play from each score and compare notation, playback, expected events and feedback. Pilot the three checks and revisit any unexplained theory vocabulary.

## D · Prepare, perform and keep learning

- [ ] **D01 · Build rehearsal controls** (R4–R5; C05). Support hands apart, bar loops, slower practice and uninterrupted full takes. Test loop boundaries, changing tempo and recovery after a missed beat.
- [ ] **D02 · Prepare transfer tasks** (R3–R6; C05). Create a reviewed pool of unseen four-bar examples with exactly ten pitches each, three-note audio calls and a two-bar creative prompt. Keep demoed material out of first-sight scoring; label repeats as practice if the pool runs out.
- [ ] **D03 · Author Units 10–12** (R3, R6; C05). Finish the last nine lessons, “Home Again”, annotated rehearsal examples, creative ending guide, recital reflection and post-course choices. Verify all eight bars add up, with 23 melody starts and eight bass starts.
- [ ] **D04 · Deliver the recital check** (R5–R7; D01–D03). Test exact pass boundaries and one below each threshold. Reject combining partial performance takes. Preserve separate reflection, explanation and creative checks. Verify adapted results remain visibly distinct.
- [ ] **D05 · Conduct final acceptance** (R1–R12; D04). Run the complete 36-lesson path on an FLkey 37 without shifting mid-course and separately by self-check, including a mid-course reload and an interrupted recital. Confirm 12/12 only after all checks. Repeat educator comparison, accessibility checks and the Free Practice baseline.
- [ ] **D06 · Publish learner guidance** (D05). Update the README and in-app help with supported setups, storage limitations, practice routine, troubleshooting, course outcomes, attribution and next steps. Replace proposed features with shipped behaviour only after verification.

## Definition of done for every unit

- [ ] Check every required pitch, chord, generated variant and review against the unit range and both FLkey layouts. Test C5 at the top edge, the M09 G chord with LH G3 plus RH D4–G4–B4, and the recital without octave changes where applicable.
- [ ] A first-time learner can tell what to try, hear or inspect an example, practise, get useful help and demonstrate the skill without hints.
- [ ] An educator has checked the pitches, beats, fingering, difficulty progression and answers. Examples are original or cleared for use.
- [ ] Each criterion has a passing example, a near miss, an appropriate evidence source and a specific recovery activity.
- [ ] The learner can leave, resume, check off the milestone, undo it and revisit it without losing other progress.
