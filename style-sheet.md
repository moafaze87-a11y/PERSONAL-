# Style sheet

Learned from 4 reference videos (`reference/ref0–ref3.mp4`, all ~1 min, 9:16, same creator and the same
editing template). This describes structure and feel only. Never reuse their footage, script, voice,
music, handle, profile or photos; rebuild everything with the user's own content and branding.

**Confidence notes:** the references arrived WhatsApp-compressed (478x850), so colours are approximate,
fonts are identified by eye (closest free match given), and sizes are scaled up to 1080x1920.
No transcript was made (Whisper model download blocked), so spoken-word timing is inferred from the
on-screen captions, not measured.

---

## 1. Overall format
- Talking-head explainer, ~55–65 s, one speaker seated outdoors in warm, golden-hour light, looking at the camera.
- Fast, information-dense: every 1–2 s *something* appears on screen (a label, a list item, a coloured word),
  and the shot itself changes every ~3–4 s.
- Four on-screen "modes" alternate: **A** talking head + captions, **B** talking head + comparison labels,
  **C** split screen with a dark info card on top, **D** B-roll (walking through a renovation) with captions.
- Ends on a branded "follow along" end card.

## 2. Cut rhythm (measured)
| Ref | Length | Hard cuts | Avg shot |
|---|---|---|---|
| ref0 | 57 s | 12 | 4.4 s |
| ref1 | 62 s | 17 | 3.5 s |
| ref2 | 66 s | 21 | 3.0 s |
| ref3 | 61 s | 14 | 4.1 s |

- **Target: a new shot every 3–4 s, and a new on-screen element every 1–2 s in between.**
- Talking-head jump cuts switch between a wider framing and a ~110–120 % punch-in to hide cuts and keep energy.
- B-roll inserts are short: 2–4 s, usually in the first 10 s (right after the hook) and once mid-video.

## 3. The first 3 seconds (hook)
- The speaker starts talking at frame 1. No intro, no logo, no title card.
- **Hook box** on screen from 0 s for ~3–4 s, over the talking head: 2 short lines in **solid red rounded
  boxes**, a question then a punchy flip-answer (pattern: *"[Common belief]?" / "[Contrarian answer]"*).
  It disappears at the first cut (usually to B-roll at ~4–6 s).
- Variant (ref2): no hook box; instead the comparison labels (red vs green) pop in from 1 s, setting up a
  "this vs that" conflict immediately.
- Captions are running from the first word.

## 4. Captions (speech captions)
- **References:** one word (sometimes two short words) at a time, popped on exactly with the speech.
  Bold white sans, thick black outline + soft shadow, centred horizontally.
  Position: ~37 % from the top on the talking head (chest area, below the face); on split-screen shots they
  sit at the bottom of the dark card, just above the seam.
- Keywords are coloured by meaning: **green = positive / gain** (equity, cash, multifamily, 100 %),
  **red = negative / risk** (losing, draws, gains-tax, overthink).
- **For our videos (CLAUDE.md rule wins):** show **3–4 words** at a time; **exactly one** word is highlighted,
  moving with the speech. The highlight colour is borrowed from the references' meaning-colours:
  - active word is a positive keyword → green; negative keyword → red; any other word → accent yellow `#FFD43B`
    (until the user's brand colour is known);
  - inactive words: white. Only the active word gets colour, so there is never more than one highlighted word.
- Size at 1080x1920: ~90–100 px, weight 800 (Inter ExtraBold), 8 px black stroke, soft drop shadow.
  On the dark card: same font, no stroke, ~72 px.
- Position for us: y ≈ 1150–1300 px on full-frame shots (well clear of the bottom 300 px);
  on split screens, at the bottom of the card, above the seam.

## 5. Typography
| Element | Look in refs | Our font (installed / free) |
|---|---|---|
| Speech captions | heavy rounded grotesk, white, black outline | **Inter ExtraBold / Black** |
| Hook boxes & comparison pills | condensed sans in rounded colour pills (social-app "text with background" style) | **Roboto Condensed Bold** or **Oswald Medium** (Google Fonts) — fallback Inter Display SemiBold |
| Card kicker ("WHY PEOPLE WAIT") | small, ALL CAPS, wide letter-spacing (~0.2 em), grey | Inter SemiBold, 34 px, tracking 0.22 em, `#A0A0A0` |
| Card title ("High **rates**") | big bold sans, white + one coloured word | Inter Display Bold, ~100 px |
| Card list items | bold sans, number "01/02/03" coloured, one coloured keyword | Inter Bold ~52 px, number Inter Bold in accent colour |
| End-card headline ("follow along") | gold *serif italic* with small tracked caps kicker above | **Playfair Display Bold Italic** + Inter SemiBold tracked kicker |

## 6. Colour palette (sampled, approximate)
| Role | Hex |
|---|---|
| Red (hook boxes, negative pill, negative words) | `#FE1423` – `#FF2D2D` |
| Green (positive pill, positive words, card accents) | `#00A537` pills, `#22C55E` text |
| Card background | vertical gradient `#222222` → `#090909` |
| Card list-item box | `#1E1E1E`, 1 px border `#2C2C2C`, radius ~14 px |
| End-card background | near-black `#070909` with a subtle warm vignette |
| End-card gold | ~`#C9A45C` → `#E7C887` gradient |
| Caption text | `#FFFFFF`, stroke `#000000` |

When the user's brand colours arrive, they replace the **accent** (yellow) and the end-card gold; red/green
stay as the meaning-colours unless the user says otherwise.

## 7. On-screen graphics (the template's building blocks)
**B. Comparison labels (talking head)**
- Two pills at the top third: left **red** (the worse option), right **green** (the better option),
  e.g. "Option A" vs "Option B", "Right now" vs "Later", "Wait" vs "Buy now".
- Under each pill, short bullet lines stack up **one at a time, synced to the speech**, coloured
  white (neutral fact), red (downside), green (upside), with black outline, no box.
- For us: pills at y ≈ 330–420 px (below the 200 px safe line), max 2–4 bullet lines per side.

**C. Split-screen info card**
- Dark gradient card fills the top ~55 % (0–1060 px); the talking head is cropped tighter into the bottom 45 %.
- Card layout from the top: kicker (small grey caps) → title (white + one coloured word) → numbered list
  boxes "01 / 02 / 03" that appear one per spoken point; colour of the number matches the point's meaning.
- For us: keep the kicker at y ≥ 220 px.

**Big statement (talking head)**
- Occasionally one large 2–3-word line in red or green (with a smaller white sub-line) at the top third,
  e.g. a key takeaway. Used 1–2 times per video.

**End card (last ~3–5 s)**
- Near-black screen, small tracked-caps kicker + big gold serif-italic "follow along" style line, then a
  social-profile-style card (avatar, name, bio, Follow / Message buttons, 3 thumbnail posts) with an animated
  tap on Follow → "Following" and a heart pop on a post.
- **For us:** rebuild with the user's own logo, handle, photo and posts only if provided. **Never invent
  follower/post counts or bio claims.** If the user gives no profile data, use the logo (small) + handle +
  "follow along" line only.

## 8. Motion and transitions
- **Cuts are hard cuts.** No whip pans, no zoom transitions between shots.
- Cards: hard cut to split-screen, then the title **fades + de-blurs in** over ~0.2–0.3 s (blur 12 px → 0).
- List items, bullet lines, pills: same quick fade + de-blur (or a small 0.9 → 1.0 scale pop), ~0.15–0.25 s,
  timed to the spoken word.
- Captions: instant pop on each word (no slide).
- Talking head: static camera; energy comes from punch-in jump cuts (100 % ↔ ~115 %).
- End card: fades in from black over ~0.4 s with a slight upward drift; a fake "finger tap" circle presses Follow.
- Nothing ever slides in from off-screen; everything materialises in place.

## 9. Sound design
- The voiceover is dominant and clean; no music swells and no silence gaps (a quiet bed is always present).
- **Short "pop/tick" SFX** (bright, 5–10 kHz bursts, very short) on label/pill/list-item pop-ins — clearly
  visible in the spectrogram at each label appearance.
- **Soft whoosh/impact** on many cuts into cards or B-roll (measured +10 to +28 dB high-frequency jump at
  ~half the cuts).
- A faint steady tonal layer (~1.2 kHz, pulsing) runs under parts of the videos. It could be a very low music
  bed or a processing artefact — **unverified**. Per CLAUDE.md we use **no music** unless asked.
- Reference loudness: -16 to -18 LUFS integrated, LRA 3–5 LU (heavily compressed voice). **Ours: -14 LUFS.**
- SFX level: ~12–18 dB under the voice so they feel like texture, not effects.

## 10. Recipe for our videos (default plan)
1. 0–3 s: talking head + hook box (question / flip-answer, written from the user's own script) + captions from word 1.
2. ~3–8 s: 2–4 s of B-roll if the user provides any; otherwise a punch-in jump cut.
3. Body: alternate talking head with comparison labels ↔ split-screen card with a growing numbered list,
   every ~3–4 s; one "big statement" at the key point.
4. Pop SFX on every label/list item; soft whoosh on cuts into cards/B-roll.
5. Last 3–5 s: end card with the user's logo (small), handle and "follow along" line.
6. Every number, claim or result on screen must come from the user's own words or material.

## Change log
- 2026-12-15: created from 4 references (ref0–ref3, same creator/template). Unclear points noted inline:
  exact fonts (matched by eye), exact colours (compressed source), music bed (unverified), word timing (no transcript).
