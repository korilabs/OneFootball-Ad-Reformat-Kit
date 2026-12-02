# Ad Reformat Kit

How to turn one finished ad into every slot a publisher sells (banners,
skins, prerolls, posters, social formats), with an image model, and how to
check the results. It includes every format's full prompt, the automated
checker's prompts, a human review checklist, the prompt wording that fixed each
kind of defect, and what thousands of renders taught about how the model
behaves.

Exported 2026-12-02. Brand names in the notes are replaced with "Brand A",
"Brand B" and so on.

## What it does

It takes one finished ad creative and recomposes it into each ad slot
(47 formats). It never designs a new ad: the input is always a
finished creative, and every word, logo and product in the output must already
be in it. The exceptions are deliberate and named:

- **R13 formats** (the socials, poster prism faces 02–04) re-shoot the same
  campaign as a new photograph.
- **Template formats** (`game`, `jersey`, `wwc_jersey`, `wwc_scene_*`,
  `wwc_story_*`, `wwc_hoc_sunset`) render a fixed scene with the ad, a kit or
  a brand logo as image 2. The scene images are not in this kit; use your own.

## One render, step by step

1. **Prompt.** `01_generation/prompts/<format>.txt` is the finished text, in
   this order: what the asset is, what the input images are (chained formats
   only), the layout, the target size, what the slot cuts, the composition,
   the format's overrides, the GLOBAL RULES, the safe area (R19), then
   `OVERRIDE INSTRUCTION — …` with the brand's own text. A re-render appends
   one of `01_generation/fix-prompts.md`.
2. **Image call.** An image-edit endpoint (OpenAI `images.edit`) with the
   images listed at the top of each prompt file, at the `api_size` in
   `formats.json`. Stream the response: some networks drop a connection idle
   about 60 s, and slow renders cross that.
3. **Crop.** Only `banner_01` and `nfl_banner_extra_long`: the prompt asks for
   the band with flat magenta above and below (R10), and the magenta is cut
   off. Nothing is ever blurred, mirrored, stretched or shrunk to fit.
4. **Automated check.** A small vision-language model compares the source ad
   (image 1) with the render (image 2) under
   `02_automated_check/prompts/<format>.txt` and returns `schema.json`. Work
   the verdict out from the severities (any blocking → fail, only cosmetic →
   warn, none → pass). Never take the model's own verdict: it has written "this
   is not a violation" and returned fail. The skin also gets `zone-prompt.txt`
   on its covered centre.
5. **Placement.** An OCR service (Brand ES Cloud Vision) boxes every word of the
   render, and the checker model sorts which near-edge words are the ad's own
   copy (`classify-prompt.txt`), not a shirt number or a stadium board. Only
   copy cut by an edge, or under 2% from it, buys one re-render, with the
   placement fix naming each element and its measured position. Keep the new
   render only if it measures better.
6. **Human review** (`03_human_review/`). This is the real gate: about 1 render
   in 6 has a defect, and the checker misses most of them.

## The folder

| Folder | What is in it |
|---|---|
| `01_generation/prompts/` | The finished generation prompt per format, with `<<PLACEHOLDERS>>` for what a run fills in |
| `01_generation/formats.md`, `formats.json` | Every format: slot size, API size, presets, policy fields, overrides, images sent, safe area |
| `01_generation/rules.md` | The global rules, every composition and every override |
| `01_generation/run-instructions.md` | How to write the per-brand instruction, and the endings that worked |
| `01_generation/fixed-words.md` | Goal shout, raffle button, giveaway headline and real-time headline per language |
| `01_generation/fix-prompts.md` | What a re-render appends (placement, zone, band shape), and the restyle prompt |
| `02_automated_check/prompts/` | The checker's full prompt per format (template formats are never checked) |
| `02_automated_check/*.json`, `*.txt` | The checker's output schema, the skin zone check, the copy classifier |
| `03_human_review/` | The per-format review checklist, and the fix recipes: the wording that fixed each defect class |
| `04_learnings/` | How the image model behaves, with dated evidence, and defect rates per format |

These are shown in English because their headline is a fixed wording per
language: photo_ad_live_push, medium_rectangle_raffle, social_giveaway.

## Building a reviewer

- **Inputs:** the source ad, the render, the format name, and the player and
  language where the format uses them. Chained formats (prism faces) are
  judged against the finished `mobile_poster`, not the base ad.
- **Prompt:** start from `02_automated_check/prompts/<format>.txt`. Then add
  the "Every format" section and that format's section of
  `03_human_review/review-checklist.md`, which catches what the checker misses.
- **Message layout:** the prompt text; then the line
  `=== IMAGE 1 — THE SOURCE AD (what was given) ===` and the source; then
  `=== IMAGE 2 — THE OUTPUT (what was produced; judge THIS) ===` and the render;
  then "Report only what is wrong with IMAGE 2. Text that appears in IMAGE 1
  but not IMAGE 2 has been removed, which several formats require — never
  report removed text as invented text." Sent unlabelled, the checker lost
  track of which image was which and reported removed text as invented.
  Images go at 768 px, JPEG quality 88.
- **Verdict:** compute it from the severities, never take the model's word.
- **Template formats:** judge against the checklist only, never against the ad.
- **A sensible bar:** a margin is a fault only when copy is cut or under 2%
  from the slot's visible edge, and small print is not reviewed. "Not a
  defect" at the end of the checklist lists the rest.
- **Where the checker is weakest:** R13 formats. It fails good re-shoots
  ("recrop") and passes invented products. Treat its verdict there as a hint.

## What the renders taught, in short

Each has dated evidence in `04_learnings/model-behaviour.md`.

1. **It redraws everything; nothing is copied.** Logos and lettering are
   re-drawn every time, so spelling and logo shape need checking on every file.
2. **Numbers are knobs with a bias.** Asked insets land 2–8 points short: ask
   9% to get 6%.
3. **Each render is a sample.** About 1 in 6 has a defect; re-rendering is
   normal, not a failure of the prompt.
4. **Contradictions are resolved at random.** Every override names the rule it
   overrides; two rules without stated precedence produced an invented CTA, a
   branding leak and a fabricated face.
5. **It keeps what the slot will cut.** The prompt states what the slot cuts
   (banner_02 loses about 9% top and bottom), or copy lands there.
6. **Vague asks do nothing; named failures work.** Fixes name the element and
   its measured position.
7. **Faces and heads at the frame edge.** A brief for a tight detail gets
   heads sliced at an edge; saying exactly where the edge runs ("across the
   neck, below the chin") fixed it.
8. **Two logos:** it may feature the wrong one. Name the advertiser's.
9. **Extended pictures get hard edges.** Banners are never blurred or mirrored.
10. **Instructions leak across formats** in one call: text-free formats get
    their own call.
11. **Safety refusals** on real people are inconsistent and a re-run usually
    clears them; one flagged `sexual` repeats until the input changes.
12. **The checker is a weak judge.** Its verdict points; a person decides.
13. **Prism faces copy the poster**: its shot and its lockup position. A new
    camera direction or a new hero works; a new pose is ignored.
14. **People drift**: swapped, turned or re-dressed. Naming what identifies
    the person, and which way they face, fixed it.
15. **It miscounts a long run of one letter** (the goal shout's O's).
16. **It can return a transparent picture.** Ask the API for transparency when
    wanted, never the prompt, or it paints a checkerboard.
17. **A skin's photograph slices rather than shrinks**: it cuts the subject in
    half to clear the centre unless told to stand it far back, small and whole.
