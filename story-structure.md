# Story Structure & Production Blueprint
Project: My Story Content
Audience: Children and families
Format: Short 3D cartoon episodes
Default platform framing: 9:16 vertical
Target clip length: 10 seconds (subject to the active Gemini model/UI limit)
Default episode length: 3 clips × target duration (about 30 seconds)

## A. Mandatory story arc
1. **Hook (0–2 seconds):** A surprising visual, a simple mystery, or an immediately relatable question. No long introduction.
2. **Setup (remaining opening clip):** Establish the lead, location, and one clear goal/problem.
3. **Curiosity / escalation (middle clip):** Reveal a clue, obstacle, or safe surprise. Raise one question the viewer wants answered.
4. **Choice / action:** The lead character makes a meaningful, understandable choice. Show it visually rather than explaining it.
5. **Payoff / resolution:** Resolve the central problem clearly. The solution must follow from what the audience has seen.
6. **Warm ending:** A satisfying emotional beat, small laugh, or visual callback.
7. **Takeaway:** One short, positive idea woven naturally into the ending. Avoid a lecture.

## B. Three-clip episode map
| Clip | Dramatic job | Required content | Ending |
|---|---|---|---|
| Clip 1 | Hook + setup | Show the question/problem, introduce the lead and goal | A visual clue or unanswered question |
| Clip 2 | Discovery + decision | Reveal useful information, add a safe obstacle, show the character's choice | Clear action that leads into the solution |
| Clip 3 | Payoff + emotional close | Solve the problem, show reaction, land a warm/funny final beat and takeaway | Stable final pose suitable for end card added in editing |

Each clip is a separate generation request. Never force a complete multi-scene episode into a single short clip. If the active model supports fewer than 10 seconds, simplify action and dialogue to fit without speeding speech.

## C. Character and voice continuity
- Character IDs are immutable. `videos.json` is the source of truth for visual design and voice.
- Create a clean reference sheet for every recurring character before episode production: full body front, 3/4 view, side view, back view, neutral expression, and a small expression row. Plain uncluttered background; no text or labels in the generated image.
- Create one style reference image for the show's 3D cartoon look.
- Keep a separate voice profile for each character and narrator. If the interface cannot save voice identities, use a dedicated voice tool or post-production voice track with the same voice preset for every appearance.
- For strongest continuity, attach the same character reference(s) to every clip where that character appears. Use previous clip's final frame as a continuity reference when available.
- Text descriptions help but do not guarantee identity. Inspect generated output and correct drift.

## D. Dialogue sheet format
Every line must be represented with:
- `line_id`
- `speaker_id`
- `exact_text_hi` (Devanagari; exact words to be spoken)
- `delivery` (emotion, pace, intensity)
- `timing_seconds` (rough start/end within clip)
- `subtitle_en` (faithful English translation; add in post)
No unassigned dialogue. No shared or ambiguous speaker labels. No overlapping dialogue. If a character has no line, that character is silent.

## E. Clip prompt structure
Use this sequence for every scene prompt:
1. **Format:** target duration, aspect ratio, animation style.
2. **Reference lock:** exact character IDs and reference images; preserve identity.
3. **Setting:** place, time, weather, lighting, background.
4. **Shot:** framing, angle, lens feel, camera motion.
5. **Blocking:** exact positions and screen direction of each character.
6. **Action:** one main action with a clear start, progression, and end.
7. **Expression:** visible emotional change.
8. **Dialogue:** speaker ID, exact Hindi line, voice profile; explicitly state who stays silent.
9. **Audio:** ambience, discrete SFX, optional low music; no extra voices.
10. **Continuity:** opening state and final state for the next clip.
11. **Negative constraints:** no redesign, extra characters, extra dialogue, text, captions, subtitles, logos, or sudden cuts.

## F. Short-form retention principles
- The first frame should communicate something visually interesting even without sound.
- Keep one dominant subject/action per shot. Use a close-up for an important clue or reaction.
- Create a curiosity gap, not confusion: the viewer should understand what is happening but want to know what happens next.
- Change visual information regularly, but avoid frantic edits. A meaningful reaction is often stronger than constant movement.
- Use simple, repeatable visual motifs (a glowing seed, a wobbling bridge, a tiny rain cloud).
- End with a satisfying image or callback. Do not add a forced "like and subscribe" line to a children's story.

## G. Safety and age suitability
- Warm, inclusive, respectful characters. No bullying presented as funny, dangerous imitation, frightening imagery, gore, cruelty, or unsafe instructions.
- Any conflict is mild and resolved safely. Show trusted adult help when a situation requires it.
- No stereotypes about gender, disability, culture, or appearance.
- No real children's personal information. Avoid asking viewers to share names, location, school, or contact details.
- Keep moral lesson simple, positive, and demonstrated by the plot.

## H. Publishing package
Prepare after the episode is successfully generated:
- YouTube title (one strongest option), short description, 3–5 relevant hashtags, 8–15 search tags, thumbnail concept.
- Instagram/Reels caption and 5–8 relevant hashtags.
- One simple audience question suitable for family viewing.
- Use a natural mix of Hindi and English keywords where appropriate. Do not stuff unrelated trending tags. Never promise virality.

## I. Completion definition
A story is **completed** only when all planned clips are generated and reviewed, the clip order is confirmed, and the publishing package is ready. A prompt being written is not a generated video. A failed generation must remain failed/pending, not silently marked complete.
