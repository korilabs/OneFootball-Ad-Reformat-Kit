# How the image model behaves

What `gpt-image` (via `images.edit`, `QUALITY=medium`) reliably does to our
prompts, with the evidence. One section per behaviour. Each says what we do
about it and where that lives:

- **in the prompt**: `service/ad_formats.py` asks for it, so every render gets it.
- **in a check**: the pipeline measures it.
- **manual**: a person catches it in review and re-runs with a recipe
  (`.claude/skills/reformat-batch/fix-recipes.md`).

"Manual" is debt. Each one recurs until it moves up the list. New evidence goes
here with a date and the brands. The counts come from `tools.defects summary`
once the log has history; before 2026-11-11 they were reconstructed from chat.

---

## 1. It redraws everything; nothing is copied

Every render re-typesets every letter and re-draws every logo, even through
the edit endpoint with the source as image 1. Words survive better than digits.

- Iliad's legal text came back with the prize pool as €292.180,00 for €29.218,00
  and a wrong closing date, and the checker passed it (2026-10-30).
- Brand AV's tyre sizes ("295/30 R20" as 265/30 or R22) were wrong in all six
  formats with the test badges, though quoted verbatim every time (2026-11-06).
- Shirt names and boards: Brand M's #19 "LAPORTE YAMAL" for LAMINE YAMAL; Brand M's
  stadium boards garbled (2026-11-10). Spelling: "GROSER", "MIIROWELLE",
  "XC99", Brand Y's plate "FI-004.1X" (2026-11-03–05).

2026-11-12/13 added marks and punctuation: Brand N's ™ came back
as 'TM' plus a stray glyph, Brand AF's ® garbled, and Brand P's 'ZEIG, WAS
ZÄHLT.' as 'ZEIG. WAS 'ZÄHLT.'. Quoting each with a way out fixed all three
first time. Lettering on a product or livery that is small in the scene did
not recover. Brand BA's Brand BB clamp labels (about 8 px at the slot) failed four
renders, Brand AF's down tube failed with "'Brand AX' or plain" and with "plain",
and Brand AB' القطرية on the fuselage stayed smudged. The model draws the
lettering it sees on the object whatever the prompt says, so "plain" is not a
way out there. A way out does work for copy: dropping "or left plain" from
Brand AF's working recipe broke Brand AX again.

Letters also pick up marks from their neighbours, and letters drawn as
graphics get dropped (2026-11-16). Brand X's placard read "STÄTT" for "STATT" in
seven of ten renders, the umlaut copied up from "SPÄTER" on the line below;
spelling it out fixed two of three. Brand Y's red tags read "TREK ING", without
the orange chevron that stands for the second K, until the chevron was named.

**What we do:** manual. The review zooms only on the text it reads exactly
(headline, main offer, button, logo). Legal lines are not read, and other small
text counts only where it can be read at the slot's size (the user's bar of
2026-11-17, in review-checklist.md). In the prompt, quote it verbatim with a
way out ("…or left off"); offer to drop it after one failed re-run.
**Where it should go:** a deterministic layer. Typeset legal lines and paste the
real logo instead of asking the model to draw them, and add an OCR comparison
with the source as a check.

## 2. Numbers in a prompt are knobs with a bias, not specs

A position or margin asked in % lands 2–8 points short, toward the edge. Skins
are the exception and overshoot, drawing copy and subjects 4–10 points further
in than asked.

| Ask | Got | Where |
|---|---|---|
| prism button above 85% | 93% | Brand C 2026-11-10 |
| prism copy out of the bottom 12% | 91% | same, re-run |
| prism button above 80% | 87% ✓ | same, second re-run |
| RT every word ≥ 7–9% in | 2–4.7% | Brand CR Mbappé, Brand M, Brand Z Spain |
| RT every word ≥ 9% in | 6.0% ✓ | Brand C Gyökeres 2026-11-11 |
| skin copy within 8% | 11–18% | Brand CE, Brand CS, Brand CT 2026-10-23 |
| logo emblem ≥ 9% from the top | 5.05%, 4.09%, 5.4% | Brand E photo_ad, Brand AA photo_ad and mobile_poster 2026-11-11 |
| same, 13% | 4.93% | Brand E photo_ad |
| lockup's top edge at 10% | 3.73% | Brand E photo_ad |
| a band above the logo as tall as the logo | 5.89%, 5.5% | Brand AA photo_ad, mobile_poster |
| banner_02 headline ≥ 10% from the right | 4.55%, 4.41% | Brand E |
| below the button a band as tall as the button | ≥ 6% ✓ | Brand AE mobile_poster, medium_rectangle 2026-11-12 |
| a band below the logo as tall as the logo | 5.33% (from 4.87%) | Brand AF RT |
| one centred column no wider than the logo | 5.02% (from 4.7%) | Brand AG RT |
| a band above the starball as tall as it | 4.23% (moved 0 px) | Brand AB RT |
| a band below the legal line 3× its height | 5.4% (from 3.7%) | Brand U photo_ad |
| skin: a can 7–8% of the width | 12.3%, 11.4%, 10.6% | Brand AM skin 2026-11-17 |
| skin: a group of six boxes given a height | 22.6% wide, then 28.6% | Brand AN skin 2026-11-18 |
| skin: the same group "in ONE tall column, one box wide" | 3.9–13.3% ✓ | same |
| preroll: a wall sign's middle at 50% of the height | 38.8% | Brand K preroll 2026-11-18 |
| same, its top and bottom at 39% / 61% | 30.5% / 52.6% | same |
| same, at 43% / 65% | 31.8% / 55.5%, centre 43.7% ✓ | same |
| "the legal line is not exempt", ≥ 9% | ≥ 6% ✓ (second try) | Brand U medium_rectangle |
| small tagline: 9%, then a sized gap, then "its top at 12% of the height" | 2.0–4.7% | Brand R photo_ad, medium_rectangle, RT |
| banner_01 logo ≥ 14% in | on the slot's crop line | Brand T |

A logo's emblem or crest at the top edge stalls at 4–6% whatever is asked.
Raising the number did nothing or made it worse. In 2026-11-11's three batches
`edge_margin` was the biggest class, 13 of 26 defect rows, and 10 of those were
an emblem or crest at the top. The placement check can't help, because Vision
boxes words, not emblems: it passed Brand E's crest at 2.6% and called Brand AA' poster "inside" with the emblem at 5.3%.

2026-11-12/13's 15 brands confirmed it at scale: `edge_margin` was 46 of 112
defect rows (41%). Emblems stalled again (Brand AB' and Brand AC's UCL
starballs at 4.2–4.3%, Brand P's Brand AD crest at 4.9%, Brand U's star ring
at 1.9–3.6%). Sizing the gap against a named element is the best ask so far:
it moves copy and buttons from under 5% to 5–6%, and past 6% only for
Brand AE's button. Two more blind spots in the check showed up:

- It held lettering under 2.5% of the height to 2% while R19 asks 6% of all
  copy (a separate small-print line, gone since 2026-11-16, when all lettering
  went to 2%). Brand U's legal lines and Brand R's tagline passed it at
  2–4%, and no ask got Brand R's tagline past 4.7%.
- It boxes a button's words, not its pill (Brand AE, 4.6%).

**Raising R19's number does nothing reliable (2026-11-16).** Nine pairs were
rendered from the same instruction with 6% and with 10% asked, both without
the placement check: photo_ad, medium_rectangle and mobile_poster for Brand W,
Brand X and Brand Y. Nearest copy or logo to an edge, 6% → 10% asked:

| | photo_ad | medium_rectangle | mobile_poster |
|---|---|---|---|
| Brand W | 9.1% → 9.0% | 4.4% → 5.6% | 3.2% → 2.7% |
| Brand X | 14.4% → 8.0% | 5.8% → 4.1% | 6.4% → 5.8% |
| Brand Y | 6.1% → 7.1% | 13.1% → 19.6% | 10.4% → 10.6% |

Four moved further in and five stayed or came closer. The only two at 10% or
more were already there with 6% asked. No render gained a border or a shrunken
picture, but the layout paid: Brand X's photo_ad turned its panel into a floating
card over a bookcase the source lacks, and Brand Y's poster headline shrank 13%.
So the number stays at 6%.

What ended the loop was the bar, not the ask. That day the user set "always
accept": a margin is a defect only when copy or a logo is cut or closer than
2% to an edge. In 40 delivered files that left one margin fix, Brand Y's
banner_01, 0.4% inside the slot because its band was off shape. Under the old
5% line six more files would have been re-rendered and re-reviewed.

**What we do:** in a check for words that are cut or touching, manual for the
rest. `tools/batch.sh` asks past the target (`$RT_TAIL` 9%, `$PRISM_TAIL`
80%). Since 2026-11-16 a margin from 2% up is accepted without a question
(review-checklist), and the placement check works to the same bar: one
re-render, only for copy cut by an edge or under 2% from it, with the margin
of anything short of 6% written to the run log. Until then it re-rendered
under 5% and followed with a rescue, which left a frame in 5 of its 9 uses on
2026-11-11/13 and is removed.
**Where it should go:** calibrated numbers in `ad_formats.py` (the prism rule
still says 85%), and a measured ask→got curve per format. For emblems, a logo
box in the placement check (a logo detector or the source's logo matched in
the render), so it measures what it now misses.

## 3. Each render is a sample

The same prompt gives different layouts. A re-render re-rolls rather than
corrects, and a recipe that worked once can fail the next time (Brand CU's preroll
reached 42%, not 50%). October's stats: 914 image calls for 578 files, 1.58 per
file, at ~$0.021 a call. 2026-11-12/13: 344 image calls for 293 renders and 202
delivered files, 1.70 per delivered file. Defects per 100 renders across the
whole log by then: prism face 02 85, social_image 78, prism face 03 62,
banner_01 57.
2026-11-25, the biggest day so far: 1,966 image calls for 1,592 delivered files
across 51 brands, 1.23 per file, and 17% of the calls re-renders. Re-renders per
100 files were highest on prism face 03 (55), the skin (51), the Home of
Creators preroll (50) and prism face 04 (45); the regular poster, photo ad and
medium rectangle stayed at 2–4. A call took a median 20 s, a scene about 30 s.

**What we do:** manual re-runs, one at a time, with a person judging.
**Where it should go:** two candidates for the risky formats (preroll,
banner_01, prism faces, skin), measured, the better one kept. That costs cents
per brand.

## 4. Contradictions are resolved at random

When two instructions conflict, the model picks, and not the same way each time.
Earlier cases of this were the invented CTA, the branding leak and the
fabricated face (see CLAUDE.md).

- **Preroll logo, open.** The layout says "crop tightly to the main subject";
  R11 says the logo stays in the exact centre even over the subject. The model
  lifts the logo instead: 24–40% of the height, or sitting on the subject, in
  about 16 brands in 2026-11-02–10 (Brand H, Brand I, Brand CV, Brand CW, Brand CX, Brand E, Brand CY, Brand CZ, Brand G, Brand DA, Brand DB, Brand J…).

  Stating R11's precedence in the instruction settles it: "the centre comes
  first: the logo stays there even where it sits over the players". That hit
  49.6% for Brand E and 50.0% for Brand F first time (2026-11-11). For Brand E
  the subject-moved-aside recipe had missed twice, at 35.8% and 38.9%.
- **quiz_cover height, open.** The format's layout says to extend the scene
  "upward and downward — more sky, ceiling, wall, floor"; R4 says to keep the
  source's crop. Where the source cuts people at the bottom, the model extends
  them. Brand F's two players got legs, socks and boots, and the checker and
  the reviewer both passed it (2026-11-11). Naming the source's cut part by
  part, and sending the extension upward, fixed the crop on the third render,
  which then completed the wall crest behind the players instead.

  With nobody cut, it extends the ground instead. Brand S's quiz_cover grew a
  lake and a promenade below the skyline, Brand N's a second
  bench and a stack of boards, and iDM's matching-pairs cover gave the dog its
  back and paws (2026-11-12). Asked to stop at the source's cut, Brand BA's
  stopped the photo and filled the rest of the frame with a flat white band.
  So "fill the tall frame" and "add nothing below" were reconciled with a
  letterbox. Naming what must not appear fixed Brand S and iDM first time.
  Brand BA also needed "full-bleed, no band".

  On 2026-11-26 it happened on 10 files in 7 brands: the covers of Brand AP,
  Brand CE, Brand CG, Brand DC and Brand CL (and Brand CL's
  mobile_poster), and Brand BK's two covers, which drew whole stems and curled
  fingers below a close-up's cut. Naming the cut fixed all but Brand BK, where
  it left a plain band below a straight cut, and "runs to the very bottom
  edge" brought the fingers back. The layout said "upward and downward"
  until the 2026-11-27 trial, which extends downward only where nothing runs
  off the source's bottom edge. That did not change the rate: the quiz cover
  still drew below the source's cut in 4 of 19 brands that day (Brand AS
  0.0's bottle base, Brand BL's table, Brand BM's trousers, Brand DD'
  shirt), against 5 of 26 the day before. The cut named in the run
  instruction, "The bottom edge cuts across <what> exactly where image 1's
  picture ends: never <what lies below>", fixed every one first time. The
  general sentence does not work; the named place does. Reverted to "upward
  and downward" on 2026-11-30 at the user's word.
- **Type-only ads, settled by the user.** R13, R9 and R18 ask for a photograph
  or a subject. An ad that is only type on a gradient has neither, while the
  rest of the rules say never to generate a base ad. Brand AH (2026-11-12) was
  held and the user chose design only: built from the ad's gradients, glows
  and type, with no photograph or object. All ten picture formats came back
  with no invented subject.

**What we do:** manual (the preroll_logo recipe, now R11's own wording; the
`invented` recipe for tall covers).
**Where it should go:** the precedence written into `ad_formats.py`. For the
preroll, the layout's "crop tightly" yields to R11's centre. Better still,
render the end frame without a logo and composite the real one at 50/50. For
quiz_cover, the layout extends downward only where no person is cut by the
source's bottom edge, and R4 comes first. For type-only ads, a design-only
branch in R13 and the picture formats, instead of a sentence in each run.

## 5. It keeps what the slot will cut

The model composes for the render, not for what the slot shows.

- banner_01: the band seldom comes out at exactly 6.41:1, and the slot trims the
  difference off the top and bottom, taking the tallest head: Brand DE, Brand DF,
  Brand DG, Brand DH, Brand L, Brand G, Brand M, Brand Z Spain; banner_02 for Brand DE and
  Brand CV (2026-11-03–10).
- banner_02 with a stacked lockup: Brand E's Brand Q crest fell outside the slot
  twice, the second time with a 24% inset asked. The same render laid out side
  by side (lockup left, headline right) fit the slot first time (2026-11-11).
- Prism faces: copy and buttons in the bottom 10%, under the app's buttons, in
  ten brands in 2026-11-02–10.
- Skins: the live page covers x 18.8%–81.2% from 20.6% down (measured
  2026-10-29); subjects and products ran under it in ~13 brands in November.

**What we do:** in a check for prism and skin zones (the zone check and
`review_sheet.py`); manual for banner heads.
**Where it should go:** a face-box check against the slot crop.

## 6. Vague asks do nothing; named failures work

"Balanced margins" barely moved the at-the-edge rate (2026-10-23). Naming the
specific failure fixed it first time:

- "ONE continuous photograph … no second picture, no seam" (Brand Z Spain's
  stacked mobile poster, 2026-11-10).
- "the arm runs to the bottom edge" (Brand DI banner_02), "the car runs off the
  right edge" (Brand DJ banners).
- "every player's WHOLE head inside the band" (Brand E banner_01, 2026-11-11,
  the fourth brand it fixed first time).
- "The bottom edge cuts across <each part>, exactly as image 1 cuts them"
  (Brand F quiz_cover, 2026-11-11): the vaguer v2 still added a hand.
- "the phone's SCREEN faces the camera" (Brand BR story, reel and
  image, 2026-11-19), where the viewpoint alone, "from the pitch side", left
  the phone's back to the viewer.
- "Their bodies run straight down off the bottom edge … no table, no worktop"
  (Brand BF matching_pairs_cover, 2026-11-19), where the cut alone put a worktop
  in front of them.

## 7. Faces and heads at the frame edge

A brief for a tight detail ("never a full face") gets heads sliced at an edge:
prism face 04 for Brand DK (rejected by the user, 2026-10-30), Brand DL, Brand DM,
Brand CW, Brand DH (2026-11-02–06). A head wholly out of frame passed
(Brand DN), as did hair running off an edge (Brand DO Argentina).

2026-11-25: five more on face 04 (Brand DP, Brand BS, Brand DQ, Brand DR, Brand DS). "The top
edge runs across her neck, below her chin: nothing of her face in the frame"
fixed each of them first time.

- **prompt** (2026-11-25): face 04 now says exactly that, and lists "hands,
  collar, shoulder" where it said "hands, collar, jaw". Not yet measured on a
  batch.

## 8. Two logos: it may feature the wrong one

The Brand DT preroll centred the Brand DU quality seal; a
Brand DV skin dropped Brand DV for the watch maker's Brand DW logo
(2026-10-30). **What we do:** manual. Name the advertiser's logo in the instruction.

## 9. Extended pictures get hard edges

Where the model extends a picture to a new shape it can join with a visible
edge: two stacked photos (Brand Z Spain), an arm ending in mid-air (Brand DI), an
SUV smeared into snow (Brand DJ), bands down the sides (Brand CW),
2026-11-02–10. The placement rescue added its own: a faint frame where the
shrunk original was pasted back (Brand CO, Brand DX, Brand AW, smart, Brand CV), which
is why RTs ran with `PLACEMENT=0` until the rescue was removed on 2026-11-16.

A cut-out person is a special case. Where the source hides the lower edge of a
cut-out figure under a panel, a layout that moves the panel leaves the figure
ending in a straight cut in mid-air: Brand W's man in the mobile poster, the quiz
cover and banner_02 (2026-11-16). Saying where the body goes fixed each first
time ("runs off the bottom edge", "the panel overlaps his waist"). On a tall
matching-pairs cover the same figure grew 15% below the source's cut instead.

## 10. Instructions leak across formats

`EXTRA_INSTRUCTION` reaches every format in a run. Quoted copy made Brand DO
Brasil's quiz cover and matching-pairs back keep text (2026-11-04), and
quiz_cover keeps copy it should drop even without that (Brand DN, Brand DY,
Brand AV). **What we do:** text-free formats get their own run.

Removals reach the product too. Told to drop the ad's copy, Brand AA
LatAm's quiz_cover took the bottle's label printing with it (2026-11-20).
**What we do:** manual. The checklist says a product's label is not ad copy,
and fix-recipes (small_print) has the wording.

## 11. Safety refusals: random, except when they aren't

Refusals on recognisable real people are inconsistent, and a re-run usually
clears them. A refusal flagged `sexual` repeats: Brand CA's underwear ad was
refused 29 times in 30, and went through once the input was cropped above the
briefs (2026-11-04). Brand DZ's matching-pairs back was refused three times in
a row, with no category in the log, and went through ten minutes later in the
fix round (2026-11-26). Brand EA film posters were refused twice each, with
no category in the log: the two Brand EB 5 posters given together to be merged into
one, and the Brand EC 2 poster (the dragon with its rider), both
`tools.restyle` translations to Spanish. The jail poster alone, with no
instruction (only sharper), was refused too, so it is the picture, not the
wording; Brand EB was put together by hand instead. In the same run, Brand ED's
*Brand EE* and *Brand EF 4* (three real actors' faces) went through first
time (2026-12-01).

## 12. The checker is a weak judge

The LLM checker gives false fails ("recrop" on R13 formats, R9 on
matching_pairs_back) and false passes (an invented product, Iliad's wrong
numbers). Its verdict stopped buying re-renders on 2026-10-29. Geometry (Vision
word boxes) is more reliable than judgement wherever the question is "where is
it", which covers about 80% of November's fixes.

On 2026-11-11 it gave 8 "fail" verdicts. Seven were on renders that shipped
after review: Brand E's skin and prism faces 02, 03 and 04, and Brand F's
preroll, skin and matching-pairs cover. It passed Brand F's quiz cover with
invented legs. Only Brand E's 38.9% preroll was a real fail.

On 2026-11-12/13 it gave 60 "fail" verdicts in 293 renders. They were mostly
matching_pairs_back (14, R9 on a back that shows the product, as the format
asks), the prism faces (24) and skins (6). Four prerolls failed on R11 or R2,
calling the centred logo leftover copy, an added wordmark or off-centre, yet
all four had the logo at 48–51%. When its call
fails, the run log records the render as `pass` with `score 0`, because
`log_run()` keeps the verdict and drops `Verdict.error`. Five renders were
logged like that, four of them Brand CB's after the OpenAI credit ran out.

On 2026-11-16 it gave 6 "fail" verdicts in the 49 first renders of Brand W, Brand X
and Brand Y, none on a file the review found defective: a medium rectangle, a
matching-pairs back, two prerolls and two prism faces. All eight files that
did need a re-render were logged as "pass" or "warn".

On 2026-11-26 the review found 83 defects in the 716 files delivered. On the
renders they were found in, the checker had said `pass` 33 times, `warn` 3
and `fail` 20; 27 were templates it never sees (the WWC scenes, sunset and
stories). Of its 114 `fail` verdicts, 31 were on files with a defect. The 7
prism faces with copy in the bottom 10% were all logged `fail` (the zone
check covers that band), but no verdict buys a re-render (`SKIN_RETRIES=0`),
so all 7 waited for the review.

2026-11-27, the zone re-render's first day: it fired 21 times (17 prism
faces, 4 skins). 7 came back clear and were kept, 8 were no better and 6 were
blocked by the checker for something else: 21 calls in the day's 690, 7 of
them useful. The review logged no prism face with copy under the buttons
that day, on the 11 still flagged either. Two flags were scene text: FS's
hanging station sign "FS" (skin) and the "r" of a tote's print (Brand BV).

## 13. Prism faces copy the poster

The faces chain from the finished poster and keep too much of it:

- **Its shot.** Face 02 came back as the poster pushed in or pulled back, with
  the same arrangement, in Brand O, Brand U, Brand S and Brand T, and face 03
  in Brand O (2026-11-12). A new pose asked for was ignored: Brand O's 03
  came back side-on, as on the poster. A new camera direction or a new hero
  worked: the boots from their feet end, the tower alone from its foot, a
  close portrait from her other side.
- **Its lockup position.** Brand T's poster logo sat 5% from the top, and so did
  every face's. Brand S's lockup sat at the poster's bottom, and the faces put
  it across the 90% line despite `$PRISM_TAIL`. Moving the copy up moves its
  emblem toward the top edge (Brand U's star ring, 1.9–3.6%).
- **2026-11-26.** Face 02 had a defect in 11 of 16 brands, face 03 in 3 and
  face 04 in 2. Eight face 02s were the poster pushed in or pulled back
  (Brand AO, Brand AP, Brand CG, Brand EG, Brand CI, Brand CH, Brand CK, Brand EH).
  Their run instructions named a distance ("alone, close, from the shoulders
  up"); face 03's named a different hero, often from a new direction ("seen
  from a low angle"), and one of those was a look-alike (Brand CK). Face
  02's own shot, "the hero close-up, in image 1's own setting", with the text
  where image 1 has it and the product only from the sides it shows, leaves
  distance as the one thing to change. Copy crossed the 90% line on 7 faces
  (Brand EI 02 and 03, Brand AP 04, Brand EG 02, Brand DZ 02–04), mostly where the
  poster had it.

**What we do:** manual (the look_alike and prism_bottom recipes).
**Where it should go:** the prism rules in `ad_formats.py`: where the logo sits
on a face, the 80% limit (still 85% there), and "a different camera position
from the poster", not "a different pose". None of the three was there by
2026-11-26. The faces over the line are already logged `fail`, so one
re-render naming the line, as placement does for margins, would fix them
before the review.
**Trial, 2026-11-27** (branch `claude/prompt-trial-2026-11-27`, for that
day's batches; reverted if it did not help): face 02 shot from "a CAMERA
POSITION image 1 does not use", R14 asks for a different camera position
rather than distance, the line is 80%, and a zone fail buys one re-render
naming what sat in the zone (`[zone: …]` in the run log).
Result, 17 brands on the trial (Brand CQ rendered before it): face 02 had a
defect in 3 of 17 brands against 11 of 16 the day before, and was the poster
again in 3 (Brand BU, Brand EJ, Brand EK) against 8. No face had copy under
the buttons, against 7. New that day: a face dropped the logo, face 04 in
five brands (Brand BU, Brand BV, Brand BS twice, Brand BD's lockup cut to its
logo) and face 03 once (Brand BS), against none on 2026-11-26. "<Brand> is the
advertiser, and its logo MUST be on this face: at the top centre …" fixed
it; Brand BS's face 03 needed "its logo comes FIRST on this face". Whether the
80% line causes it, by leaving the text block less room, is not known.
On 2026-11-30 the user kept the prism changes (the face 02 shot, R14's
camera position, the 80% line and the zone re-render) and had the cover and
skin wording reverted (§4, §17).

## 14. People drift

The model swaps or turns people it is asked to keep. Brand AF's man, grey-flecked
and moustached, came back as a young woman in two formats; Brand AC's man
was turned to face the other way, his face drawn from a side the source never
shows. Kit drifts too: Brand U's Brand EL shorts turned white and an
Brand AY kit gained a '7' (2026-11-12). Naming what identifies the person
("grey-flecked curly dark hair and a moustache, never a woman and never a
younger face") and the way they face fixed it.

**What we do:** manual (the `invented` recipe for swapped people).

## 15. It miscounts a long run of one letter

`photo_ad_live_push` writes a goal shout of eleven letters, eight or nine of
them the same O. Its first render (Brand CC, Portuguese, 2026-11-17) was asked for
`GOOOOOOOOOL!`, with the count in words ("the letter O exactly nine times in a
row — nine, not eight and not ten", "eleven letters in all"), and wrote eight
O's. Everything else about the swap was right first time: the whole old
headline gone, one line, no name, the model's wordmark kept. The run
instruction also asked for the shout "as wide as the 'ORA 5' wordmark above it
and no wider", and it came back exactly that wide, so the width may have cost
the letter as much as the counting did. One render, so neither is settled.

The automatic checks do not see it: the checker passed the render at 94, and
Cloud Vision reads the run as it is drawn, so it can count it (it read ten
letters) but nothing compares that with the fixed spelling.

- **in the prompt**: since that render R21 also spells the shout letter by
  letter (`G-O-O-O-O-O-O-O-O-O-L`, the form that fixes misspelt words in
  fix-recipes) and says never to drop a letter to fit a width. The first
  render under it, Brand BO's English 'GOOOOOOOOAL!' with eight O's, was right
  first time (2026-11-18), as was Brand AM's slogan, with its run of three I's,, quoted letter by
  letter, in all six of its headlines (2026-11-17). Two brands, so not
  settled.
- **manual**: the review counts the O's and notes the number. The user took
  the 8-for-9 as it was ("That spelling is very minor. It's fine either way"),
  so one O off is not re-rendered.

---

## 16. It can return a transparent picture

Brand AA LatAm's social_carousel, a bottle on a plain backdrop, came
back as an `RGBA` file twice, the second time on a plain re-run (2026-11-20).
Naming "one fully opaque photograph … no transparent, empty or cut-out area"
gave an `RGB` file. Brand EM's social_story and social_reel came back transparent
too (2026-11-25), fixed by "one fully opaque photograph, solid red to every
corner". Two brands in five days.

- **manual**: the checklist checks every file's mode, and fix-recipes has the
  wording.
- **open**: the pipeline already passes a format's `background` to the API
  (`jersey` asks for `transparent`). Asking for `opaque` on every other format
  would move this into the request itself.

## 17. A skin's photograph: it slices rather than shrinks

Told that a subject too large for its 10% side column is cropped by the
frame's outer edge, it cropped: half a car (Brand EN), half a girl
(Brand AQ), a woman cut at two edges (Brand AR), and twice a tall slice of the photo
in the left column with plain colour beside it (Brand AI, Brand AJ; Brand EO's had
rounded corners). All passed review; the user found all six on 2026-11-25
("why don't we use the full pic?", then "redo all four").

Asked for the whole photograph as one panoramic backdrop, it did it first time
(Brand EO, Brand AI). It still will not shrink a person into the column:

| Ask | Got | Where |
|---|---|---|
| girl, chest up, 11% wide | ~25% wide | Brand AQ 2026-11-25, 2 tries |
| woman, chest up, 11% wide | ~26% wide | Brand AR, same day |
| car small, far back, 86–97% | 76–97% | Brand EN, 3 tries |
| car "far away down the coast road, SMALL in the distance: no wider than 10%", 86–97% | 81–92% ✓ | Brand AJ; Brand AL the same way |

A car shrinks when it is sent down a road into the distance; a person in the
foreground does not.

On 2026-11-26 the backdrop was right in 5 of 5 skins and the subject's size
wrong in 5 of 5, asked "chest up, under a third of the height, 4–15% wide":

| Ask | Got | Where |
|---|---|---|
| chest up, ≤⅓ tall, 4–15% | 27% wide, cut at the elbow by the left edge | Brand B |
| same | 20% wide, cut by the left and bottom edges | Brand AO (robot) |
| same | ~50% tall, 0–19.5%, shoulder at the edge | Brand AP |
| can | 58% tall | Brand AM |
| Brand EP on the table | 10% of it under the page | Brand EQ |
| "far back on the pitch, SMALL in the distance, full-length … ≤40% tall, ≤8% wide, 5–14%" | ~4–15%, 3–11%, 3–14% wide ✓ | Brand B, Brand AO, Brand AP |
| "far back on the long table, SMALL in the distance" | clear of the page ✓ | Brand EQ |

A person shrinks the way a car does once they stand far off, full-length. The
height can still overshoot (Brand AP 63%), but nothing was cut.

- **prompt** (2026-11-25): the skin's composition asks for the whole
  photograph edge to edge. Right in 5 of 5 on 2026-11-26.
- **prompt** (2026-11-26, reverted 2026-11-30): the subject stands far back, small, a person
  full-length, ≤40% tall, ≤8% wide, at 5–14% (86–95% on the right), naming
  R4 as overridden; the checker is told the same. One check render with no
  run instruction (Brand B, same day) came back whole and full-length, nothing
  cut, but ~70% tall and ~19% wide at x 75–94%, the face on the live page
  edge. The format's wording alone is not enough yet.
- **manual** (2026-11-26): the run instruction still names the side, the
  subject and the page at 18–82% (fix-recipes.md, `skin_edge`).
- **2026-11-27**, with that wording in the prompt: 7 of 19 skins had a
  defect, against 9 of 26 the day before, so no change. Five had the subject
  under the page, and four of those were not one person: Brand AS 0.0's
  hand and bottle came back 16% wide, Brand AT's case 20%, FS's family 24%,
  Brand ER's group to 78%. Each was fixed first time by making it one
  narrow upright thing: the product ALONE, with no hand, its narrow side to
  the camera, "its left side at 87% or further right"; a group "in single
  file one behind another, seen from behind … as ONE narrow column".
  The far-back wording and the two-hands clause were reverted on
  2026-11-30 at the user's word; the skin is back to "WHOLE and SMALL
  inside that side's outer 10%", and the size goes in the run instruction.
- **manual**: the checklist fails a slice; fix-recipes has the backdrop and
  distant-car wording. People who stay too wide ship as hold-outs.

---

## Open experiments

Each produces a number that settles a question above.

1. **Calibration** (§2): ask the prism bottom and the RT inset at three values
   on five brands; fit what lands. Done for R19's safe area on 2026-11-16 (§2):
   no reliable effect. The prism bottom is still open.
2. **Variance** (§3): five samples of one preroll prompt on three brands; the
   spread of the logo centre says whether best-of-two pays.
3. **Composite vs generate** (§1, §4): a logo-free end frame plus the pasted
   logo, against the current preroll, on Brand H, Brand I and Brand G.
4. **Rates** (all): two weeks of `tools.defects` logging, before and after each
   prompt change.
5. **Letter count** (§15): the next live pushes say whether the letter-by-letter
   spelling carries the count, with and without a run instruction; the hosted
   path sends none.
6. **Look-alike score** (§13): score each prism face's similarity to face 01
   and compare it with the review's look_alike labels. If a threshold
   separates them, a face over it gets one re-render naming a new camera
   direction. Fix rounds overwrite the first renders, so keep them from the
   next batch.
