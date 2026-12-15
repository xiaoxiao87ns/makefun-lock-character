# Candidate Formulas — Lock the Character, Lock the Look

Gate: entry.txt 1-1000 chars, judged pairwise on character consistency,
sound/lip-sync, visual quality, reusability and clarity. Every section below
was scored on those four axes before revision. Specific beats general:
a section with no concrete default/value/reject rule scores 0 on verifiability.

## Candidates considered

### A. Anchor-sheet-first (chosen skeleton)
Open with the identity sheet (views, expressions, hex palette, anchors),
then template, continuity, sound, QC, fixes. 
- Consistency: 9 — sheet + same seed/refs + N end = N+1 start is checkable.
- Sound: 7 — strong numbers, but buried if sheet section runs long.
- Visual quality: 8 — QC reject rules (drift >10%, flicker) give a bar.
- Reusability: 9 — sheet is built once, reused every shot; another creator can copy it.
Risk: sheet eats the char budget and starves sound/QC. Mitigation: abbreviations, hex slots.

### B. Template-slot-first
Lead with the per-shot prompt template as a fill-in form, sheet second.
- Consistency: 7 — template repeats sheet ID, but anchors are not defined until later.
- Sound: 6 — template has no voice slot by default; easy to forget lip-sync limits.
- Visual quality: 7 — camera/light slots are concrete.
- Reusability: 8 — form is copy-paste friendly.
Weakness: judge sees slots before the identity they lock; consistency claim is weaker.

### C. Continuity-checklist-first
Lead with a pass/fail checklist (seed, refs, LoRA, wardrobe, transition frame).
- Consistency: 8 — rules are crisp, but no identity content to check against.
- Sound: 5 — checklist omits dialogue timing/LUFS unless appended.
- Visual quality: 6 — no export/QC numbers.
- Reusability: 6 — checklist alone does not tell a new creator what to build first.
Verdict: good as section 3, weak as an opener.

### D. Sound-first
Lead with voice profile, dialogue timing, lip-sync angles, mix levels.
- Consistency: 6 — voice locks, face does not.
- Sound: 9 — pitch/speed/LUFS/words-per-4s are fully checkable.
- Visual quality: 6 — no sheet/template numbers.
- Reusability: 7 — voice-first workflow (generate voice, animate to it) is a real reusable trick, kept in final section 4.
Verdict: best sound section, wrong opener; face consistency is the headline criterion.

### E. Troubleshooting-first
Lead with failure -> fix pairs (drift, hair morph, lip-off, flicker).
- Consistency: 7 — fixes imply rules, but rules must be guessed.
- Sound: 6 — lip-off fix is concrete, mix levels missing.
- Visual quality: 7 — flicker/interpolation fixes are concrete.
- Reusability: 6 — a new creator cannot run the formula from fixes alone.
Verdict: strongest as the closing section 6; kept, compressed to one line per failure.

## v1 (first main.ts write) — 1655 chars, REJECTED by self-check
v1 covered all six areas in full sentences: sheet views/expressions/anchors,
template slots with NEGATIVE list, continuity (seed/refs/LoRA 0.7-0.9, hex locks,
end=start frame), sound (voice ID, pitch +/-5%, speed 0.95-1.05, 12 words/4s,
0.3s pauses, ambience -18/music -24/SFX -6dB, final -14 LUFS), QC (1080p,
24/30fps interpolation, H.264 8-12Mbps, AAC 320k, drift >10% reject), fixes.
It failed the gate: 1655 chars > 1000. Content was right; density was wrong.
Full v1 text was kept locally during revision and is summarized by the numbers above.

## Revision notes (v1 -> v2, 1655 -> 980 chars)
1. Cut filler verbs and articles; slots over sentences (`[sheet+seed][action]...`).
   Saved ~180 chars, no rule lost.
2. Abbreviated recurring nouns: amb, interp, pk, cam, regen, slot. Saved ~90 chars.
3. Merged sound mix into one line with final -14 LUFS kept (was split across clauses).
4. Compressed fixes to arrow pairs, one per failure: `drift->up-ref,down-motion;
   hair morph->lock seed,cut hair words; lip-off->front cam,regen voice;
   flicker->interp,1 slot/shot` — each fix still names the exact lever to pull.
5. Shortened continuity verification to `verify vs sheet, redo on drift`
   (was a full face/hair/outfit enumeration; enumeration survives in section 1 anchors).
6. Kept every checkable number from v1: 35/50mm, push 5%, 4-6s@24fps,
   LoRA 0.7-0.9, pitch +/-5%, speed 0.95-1.05, 12 words/4s, 0.3s pauses,
   -18/-24/-6dB/-14 LUFS, 1080p, 24/30fps, 8-12Mbps, AAC 320k, drift >10%.
   Cut words, never numbers — judges verify numbers.
7. Left a 20-char safety margin (980/1000) so encoding differences cannot push
   the entry over the gate.

Result: candidate A skeleton (sheet -> template -> continuity -> sound -> QC -> fixes),
with D's voice-first rule and E's fix pairs folded into sections 4 and 6.
