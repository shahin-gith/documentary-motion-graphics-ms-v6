---
name: documentary-motion-graphics-ms-v6
description: Documentary Motion Graphics MS V6 — vertical (1080×1920) documentary motion graphics combining Visual Motion by MS + Subtitle Style by MS. Dark navy/brown grid+glow background, glass cards, blur-to-sharp staggered entrances synced to voiceover keywords, slow push-in, expanding-circle transitions, hero word/year, and integrated clause subtitles (top / below-card with underline wipe / accent pill, no bottom bar, no word highlight). Use when Shahin asks for V6 / documentary motion graphics vertical video. Technique learned from a reference (18 Dec 2026); never copy reference content, footage, music or branding.
---

# Documentary Motion Graphics MS V6

Vertical documentary edition of `visual-motion-ms` + `subtitle-style-ms`, named by Shahin 18 Dec 2026. For history / science / mystery documentary stories told with motion graphics instead of footage.

## Quick start
- Inputs: Shahin-approved documentary topic + script (verified facts only), recorded Bengali voiceover, element list per line.
- Format: **vertical 1080×1920, 30 fps**, ~20 s example; full videos prefer <3 min, max 5 min unless Shahin says otherwise.
- Run order: topic approved → script approved → voice recorded → timings measured from voice (ffmpeg silencedetect / Faster-Whisper) → scene/element map → render → frame-check contact sheet → show Shahin → upload only after his permission, with AI label + thumbnail (photoshop-thumbnail-by-ms / documentary-thumbnail-ms, realistic subject).
- Stack (Shahin rule): FFmpeg + HyperFrames + Remotion + GSAP + Piper + Faster-Whisper + Auto-Editor where each fits; code-render (PIL/Remotion) is fine for examples.

## 1. Purpose & scope
- Problem: documentary stories in flat slides or pop-in graphics lose viewers; bottom caption bars cover the visuals.
- Output: premium dark vertical documentary scenes — every element builds in sync with the spoken keyword, subtitles feel part of the composition, story hook in first 10 s, conclusion at the end.
- In scope: background, glass cards, diagrams/objects drawn or copyright-free, hero year/word, transitions, subtitle chunking/placement/animation, voice-sync.
- Out of scope: choosing topic/script facts (Shahin approves; verify from authentic sources, never invent claims/dates/quotes), voice choice, thumbnail, uploading/scheduling.

## 2. Fixed vs. variable
| Fixed every run | Variable per video |
|---|---|
| Vertical 1080×1920, 30 fps | Duration / scene count |
| Dark background navy ~#0A112B or warm brown-black ~#240F0E + faint grid + slow drifting glow blobs; frame never frozen | Which hue per scene; accent blue vs coral |
| Glass centre card ~88% width, rounded 24–32 px, thin light border, contents build step by step | Card contents (dish, map, document, vial, chart…) |
| Entrances blur→sharp + fade + slight rise/scale, 0.35–0.6 s ease-out; nothing pops in | Which elements, in naming order |
| Sibling stagger 0.2–0.3 s, synced to spoken naming word; new element every 1.5–3 s | Element count per beat |
| Slow push-in ~100%→103–105% per scene | Scene length 4–8 s |
| Expanding-circle wipe 0.5–0.8 s or blur-crossfade between beats; **no hard cuts** | Transition anchor / next-scene colour |
| Hero year/word huge bold, letters stagger blur→sharp | Hero text (১৯২৮, পেনিসিলিন…) |
| Subtitle: one clause at a time, ~3–6 Bengali words, white medium Bengali sans ~44–56 px @1080×1920 | Exact chunk boundaries |
| Subtitle placements (vertical): top-centre ~8–12% from top; below-card ~78–84%; or blue/coral accent pill on card edge / beside hero | Placement per scene; pill colour; underline on/off |
| Subtitle enters fade + rise + blur→sharp 0.3–0.45 s, on first spoken word, timing measured from voice | Hold = spoken clause (~1.5–3 s) |
| **No bottom caption bar, no word-by-word karaoke highlight** | Language (Bengali default; Latin in Latin font) |
| Text measured to fit inside box/pill with padding; Bengali numerals for years/numbers in Bengali text | Topic/assets — copyright-free/original/generated exact subject only |
| Normal speed always; loudness-normalize ~−16 LUFS, TP −1.5; soft copyright-free music ~half volume (none for Islamic) | Music track |

Conflicts with a fixed element: raise with Shahin, never silently drift. Channel rules (soft-light pages, Islamic no-music/no-faces, orientation per Page) override this skill where Shahin has set them — flag the conflict, he decides.

### Vertical adaptation (differs from horizontal reference)
- Card is centred vertically (~30–68% of height); subtitle below-card sits lower (~78–84%) to clear platform UI; keep bottom ~12% free of essential text.
- Hero word stacks above card or replaces card for that beat; side chips become a row under hero, not beside it.
- Stagger direction: top→bottom or left→right within card rows; never elements entering from off-frame sides.
- Flagged: vertical proportions first used in the V6 example (18 Dec 2026); if Shahin changes them, update this section.

## 3. Repeatable steps
1. Verify story facts from authentic sources; write script: hook ≤10 s → beats → conclusion. Get Shahin's script approval.
2. Record voice; measure every clause start/end (silencedetect segments, Whisper refine). Never guess timings.
3. Split into beats (4–8 s); per beat assign background hue, card/hero, elements in naming order, subtitle chunks + placement (max 1 pill per beat).
4. Build background: dark fill, faint grid (alpha ~8–12%), 2–3 radial glow blobs drifting at different speeds.
5. Per scene: card enters (scale 0.96→1, fade, blur→sharp, 0.5 s); contents stagger in on naming words; bars wipe L→R 0.8–1.2 s; lines draw from centre; rings expand+fade on reveals; cursor glides + click pulse for UI beats.
6. Hero beats: year/word letters stagger 0.06–0.1 s apart blur→sharp; chips row slides in after.
7. Subtitles: chunk 3–6 words (never split name/number from unit); measure text, shrink font to fit zone/pill with ≥28 px horizontal padding; animate in on first word; optional blue underline wipes L→R across clause; exit as next replaces it in same anchor.
8. Transition beats with expanding circle of next background colour, 0.5–0.8 s ease-in-out, or blur crossfade. Apply slow push-in per scene.
9. Mix: voice clear on top, music soft underneath (none for Islamic), loudnorm I=-16 TP=-1.5. Render 30 fps, libx264/yuv420p, AAC.
10. Frame-check contact sheet (fps=1/2 tile): exact subject match every frame, no tofu, no text outside boxes, no pop-ins, subtitle sync. Fix only broken frames; new versioned filename.
11. Show Shahin with thumbnail; upload only after permission, AI label on, source small in caption/on screen, never spoken.

## 4. Do's & don'ts
- Do: ease everything; background always subtly moving; one focal element at a time; emphasis via hero word/pill, not colouring single subtitle words.
- Do: exact subject match — a named object/person/place must look like itself; no exact subject → logo-free generic or generated, never a wrong-brand/mismatched photo. Maps never invented: blueprint/reference of the actual period map, rebuilt.
- Don't: hard cuts, binary pop-in, fast zoom/shake, frozen background, >1 hero word per beat, two subtitle phrases at once, guessed timings.
- Don't: copy any reference video's content, logos, footage, music or wording; copyrighted posters/photos never used, even with credit.
- Don't: controversial/half-told stories; full flow, longer video instead of Reel if needed. No prophets'/Sahaba faces in Islamic topics.

## 5. Unknowns / no guessing
- Reference exact font/easing unknown → default Hind Siliguri / Noto Sans Bengali, ease-out cubic. One question to Shahin if he wants otherwise, with this default proposed.
- Vertical subtitle safe-zone vs each platform's UI: default bottom 12% kept clear; verify on first upload per platform.
- Example glow may run slightly brighter than reference; tune down if Shahin prefers.

## 6. Prompt template
"Make a [duration] vertical documentary video on [verified topic] using Documentary Motion Graphics MS V6: dark navy/brown grid+glow, glass cards, blur-to-sharp staggered entrances synced to voiceover keywords, slow push-in, expanding-circle transitions, hero [year/word], clause subtitles top / below-card / accent pill, no bottom bar, no word highlight. Script: [approved script]. Timings measured from voice, frame-check before showing me, do not upload without permission."

## Checklist
- [ ] Facts verified, script approved by Shahin
- [ ] Timings measured from actual voice
- [ ] Every entrance blur→sharp, eased, staggered on naming word
- [ ] Glow drifting, grid faint, push-in applied
- [ ] Circle-wipe/blur transitions, no hard cuts
- [ ] Subtitles 3–6 words, one at a time, fit pill/zone, no tofu
- [ ] Frame-checked, thumbnail ready, shown before upload
