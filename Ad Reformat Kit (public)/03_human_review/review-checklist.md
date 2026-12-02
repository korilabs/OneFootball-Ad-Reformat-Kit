# Review checklist

Apply every section that matches a file in the folder. Measure where a number
is given, and quote the measurement. "Live" means what the slot actually shows.
The evidence behind each line is in `docs/model-behaviour.md`; the defect class
to log is in brackets. Log a class only for a `FIX`. An `ASK` is a question for
the user and gets no defect row.

## Before looking

- Read the brand's latest rows in `data/runs.jsonl` (`grep '"brand": "<Brand>"'`).
  A `placement` of `'X' N% from <side>, accepted` is the nearest copy's measured
  margin, and `STILL TOO CLOSE` is copy cut or under 2%. If `crop` says
  `could not clear the magenta edge` or `STILL OFF SHAPE`, flag banner_01. [no_band]
- A `qa` of `pass` with `score 0` means the checker never ran: the run log keeps
  the verdict but drops the error. `placement: not measured (…)` means nothing
  measured the margins. Both happen when the OpenAI credit runs out mid-run
  (Brand CB, 2026-11-12). Measure those files' margins yourself.
- Open the source input(s). Note the advertiser's logo, the headline, the main
  offer and the button, and which lines are legal text: "Every format" says
  which text is read.

## Every format

- Copy and logos: R19 asks for 6% from every live edge, skins excepted, but a
  margin is a `FIX` only when copy or a logo is cut by an edge or sits closer
  than 2% to it. From 2% up it is `OK`: put the measured number in the evidence
  and move on, and don't `ASK` about margins. The user set this on 2026-11-16
  ("always accept"), having accepted every margin that re-rendering had failed
  to move; 2% as the line for "touching" is the main session's reading of
  that. Apply it the same way in every brand and every format, RTs included.
  Measure against what the slot shows: a banner band off the slot's shape loses
  its ends, which put Brand Y's logo 0.4% inside the slot. Since 2026-11-16 the
  placement check works to the same 2% line, for lettering of every size, and
  the run log has its number for words. Measure these yourself, because the
  check doesn't see them: [edge_margin]
  - logo emblems and crests: it boxes words only, so it passes a crest at 3%;
  - a button's pill: it boxes the button's words, not its outline (Brand AE's
    pill 4.6% from the bottom).
- Every sentence of the headline is there. Brand S's banner_02 dropped the
  second of two Arabic sentences. [other]
- Text is read by how much it matters. The user set this on 2026-11-17: the
  slots are small, the small copy isn't read in them, and zooming on every line
  of it was a large part of a review's time. Three kinds: [small_print]
  - **Read exactly**: the headline and its sub-line, the main offer (its price,
    percentage or date), the button, the advertiser's logo, and the player's
    name on a real-time rectangle. Compare with the source letter by letter,
    with a zoom where the whole render doesn't show it clearly. Digits drift
    most. A wrong letter, figure or accent is a `FIX`.
  - **Never read**: legal lines, terms and conditions, footnotes and asterisked
    qualifiers, "18+" and responsible-gambling lines, whatever their size. No
    zoom and no comparison: garbled letters in them are `OK`. Check only that
    the line is there on a format that keeps the source's copy (the skin and
    the text-free formats drop it) and that it looks like a line of text.
    Missing there, it is an `ASK`, because a client may require it. Its margin
    is judged like any other copy's, as above.
  - **Everything else**, meaning the ad's other lines (tags, a card's lines,
    fixture lines, secondary figures) and lettering in the scene (plates,
    boards, placards, signs, shirt names): read it off the whole render as you
    already see it, without a crop. What reads wrong there is a `FIX` only if
    it can be read in the slot, so measure the letters before calling it.
    Under 8 px tall at the slot's size they can't be read there, and it is
    `OK` with the number in the evidence. Slot size: the letter's height in
    the render × the slot width ÷ the render width, from the table in
    README.md. The user accepted Brand X's placard 'STÄTT' at about 6 px ("the
    wrong spelling in Brand X is fine", 2026-11-16); 8 px is the main session's
    line between that and Brand AF's shop signs, readable at 12–18 px.
- The advertiser's logo, not a partner's, seal or watch maker's. [wrong_logo]
- No seam, stacked second picture, band down a side, limb ending mid-air or
  smeared object where the picture was extended. A cut-out person whose lower
  edge the source hides under a panel must not end in a straight cut in
  mid-air where the layout moved the panel (Brand W's poster and quiz cover,
  2026-11-16). [hard_edge]
- No product, person, rear view or accessory the source doesn't show. [invented]
- Every person is the source's person: same sex, age, hair, kit colours, and
  the same side of the face. Brand AF's man came back as a young woman twice;
  Brand AC's was turned to face the other way (2026-11-12). [invented]
- No face or head sliced by a frame edge. A head wholly out of frame, or hair
  running off an edge, is fine. [head_cut]
- The file is opaque: `PIL.Image.open(f).mode` is `RGB`. Only `jersey`,
  `wwc_jersey` and scene 04 are meant to have transparency; any other `RGBA`
  file is a `FIX`. Brand AA LatAm's carousel came back `RGBA` twice
  (2026-11-20). [other]
- A product's own label is not ad copy. A format that drops the ad's copy keeps
  the label's printing, and no format adds lines to it (Brand AA
  LatAm's quiz_cover lost the label, 2026-11-20). [small_print]

## preroll

- The logo's centre within about 44–56% of the width and height (measure);
  42–44% is accepted. Only the position counts: a logo touching or over the
  subject is not a defect (R11 keeps it in the centre even there). [preroll_logo]
- The advertiser's logo only, crisp and undimmed; the scene dimmed lightly,
  not dark. No other copy. [wrong_logo] [kept_text]

## skin

- Judge at the live page edge: the page covers x 18.8%–81.2% from 20.6% down
  (the yellow box on the review sheet). Copy, faces and a product's front clear
  it. A shoulder, arm or mirror tip under the page is fine. [skin_edge]
  The sheet draws the format's `clear_zone`, 0.18/0.82/0.20: those same measured
  numbers, rounded outward on purpose. The gap between the two is not a finding.
- Copy in the top band, nothing below ~9% of the height except in the side strips.
- Copy's margin from the frame's own edges: R19 asks the top band and the
  columns for 1.5%, and it is a `FIX` only when cut or under 0.5%, the
  placement check's line for the skin. The 2% line under "Every format" is not
  the skin's. [edge_margin]
- A car fits a strip only small and facing the camera, at about 86–99% of the width.
- A photograph ad's skin shows the whole photograph as one panoramic backdrop
  behind the page. A tall slice of it in a strip, with plain colour beside it,
  reads as a picture cut in half: `FIX`, even when the slice clears the page.
  The user found Brand AI's and Brand AJ's on 2026-11-25 ("same issue as the Brand AI
  one") after both had passed review. [skin_edge]
- Never fix a skin by hand. Re-render.

## banner_01

- It is a cut band (about 6.4:1), not a full picture, with no magenta left on
  any edge. A lavender line counts as magenta: the filler blended with the
  band's own colour, along the first or last row. It is a `FIX` even where the
  slot would trim it, and the fix is the hand crop. On 2026-11-17 one review
  called it a fix and another passed it. Since 2026-11-18 the crop drops two
  lines at each cut edge, which would have cleared all three such lines of
  those two days. [no_band]
- Every head and every line of copy inside the yellow slot crop. The slot trims
  the top and bottom when the band is narrower than 6.41:1, so the tallest head
  is the usual casualty, and the sides when it is wider: Brand T's 7.16:1 lost
  5.2% a side, leaving its logo 3% inside. Measure the ends against the slot
  crop, not the band. [slot_crop] [edge_margin]
- Never blurred or mirrored sides.

## banner_02

- Everything inside the slot crop; it loses about 9% at the top and bottom. [slot_crop]

## real_time_rectangle

- The whole old headline is gone, every line and fragment. The new one reads
  exactly the agreed phrase with the player's name spelt right, diacritics
  included. No logo or wordmark was replaced by it. [headline]
- Margins as under "Every format": a `FIX` only when cut or closer than 2%.
  [edge_margin]
- Filename ends in the ASCII-folded player name.

## photo_ad_live_push

- Everything a `photo_ad` is held to, and the headline: the whole old headline
  is gone, every line and fragment, and in its place is the goal shout alone,
  on one line, with no player's name. No logo or wordmark was replaced by it.
  [headline]
- The shout is the language's own, 11 letters and one "!": English
  `GOOOOOOOOAL!` (8 O), German `TOOOOOOOOOR!` (9 O), Italian and Portuguese
  `GOOOOOOOOOL!` (9 O), Spanish `¡GOOOOOOOOOL!` (9 O, with the opening mark),
  French `BUUUUUUUUUT!` (9 U).
  Count the O's once and put the count in the evidence, but a run that is
  one O short or long is `OK`: Brand CC's first render had 8 for 9, and the user
  said "That spelling is very minor. It's fine either way" (2026-11-17).
  That ruling was on one O; taking a run two or more off as an `ASK` is the
  main session's reading of it. A `FIX` is a wrong word: another language's
  shout, a first or last letter wrong or missing, a letter other than the
  held vowel inside the run, the "!" missing, or the word broken, hyphenated
  or spaced out. [headline]
- Filename carries no player.

## mobile_poster and prism faces 02–04

- Poster: one continuous picture, not two stacked. [hard_edge]
- Faces: nothing of the ad in the bottom 10%, the yellow line on the sheet:
  no text, logo or button, including a button's outline. All 7 faces over the
  line on 2026-11-26 were logged `fail`, so look at a failed face's bottom
  first. [prism_bottom]
- Face 04: a tight detail. A head is either wholly in frame or wholly out. [head_cut]
- Each face clearly different from the poster and from the other faces at a
  glance. The poster pushed in or pulled back, with the same arrangement, is a
  look-alike. Face 02 does it most (Brand O, Brand U, Brand S, Brand T,
  2026-11-12; 8 of 16 brands on 2026-11-26). [look_alike]
- The faces copy the poster's logo position, so check the poster first. A
  poster logo at 5% from the top gives every face a logo at 5% (Brand T); a
  lockup at the poster's bottom pulls the faces' lockup across the 90% line
  (Brand S). [edge_margin] [prism_bottom]
- Text on a face matches what that face pictures. [small_print]
- Every face carries the poster's logo, its whole lockup. Face 04 dropped it
  in five brands on 2026-11-27 (Brand BU, Brand BV, Brand BS twice, Brand BD
  keeping only its own logo of a two-part lockup), face 03 once (Brand BS).
  [wrong_logo]

## matching_pairs_cover, matching_pairs_back, quiz_cover

- No words, no logo, no badge, no lockup, except what is printed on a product's
  own packaging or on a person's clothing (see "Not a defect"). [kept_text]
- Back: one subject. Cover: not the same picture as the back. [look_alike]
- quiz_cover and matching_pairs_cover, when taller than their source: compare where the bottom
  edge cuts each person with where the source cuts them. Legs, hands or feet the
  source leaves out are invented, even in a seamless picture (Brand F's quiz
  cover, 2026-11-11, passed review with both players full-length). Behind the
  people, nothing the source doesn't show: no completed crest, sign or object. [invented]
- The same with no person: nothing below the source's cut. Brand S's skyline
  grew a lake, Brand N's site a second bench, and iDM's dog its
  back and paws (2026-11-12). [invented] A flat white or plain band where the
  picture stops at the cut is a letterbox. [hard_edge]

## social_story, social_reel

- Built from the preroll moment, at natural brightness, with no overlaid logo.
- No added copy. [kept_text]

## social_image, social_carousel

- From the social or post input if there is one.
- No invented views. A car seen only from the front is never shown from the rear. [invented]

## jersey

- Image 2's kit exactly: colours, crest, kit maker, sponsor. The man, phone and
  undershirt unchanged. Transparent background with no painted checkerboard.

## medium_rectangle_raffle

- Everything a `medium_rectangle` is held to, plus exactly one button reading
  the language's `RAFFLE_CTAS` wording, spelt right (capitals allowed). The
  ad's own CTA, if it had one, is gone, not left beside it. A second button,
  a reworded button or a missing one is a `FIX`. [headline]

## social_giveaway

- The ad's picture, product and logo, recomposed to 4:5, not a new shot.
- The whole old headline is gone; the language's `GIVEAWAYS` headline is the
  largest text with its line beneath it, spelt right, and no prize, date or
  hashtag was added. No small print. [headline]

## wwc_scene_01–10, wwc_hoc_sunset, wwc_story_01–03

- Compare with the template (`service/templates/`), not with an ad: only the
  listed placeholder spots changed. No "YOUR BRAND", roundel or star left;
  each mark is the brand's logo, spelt and shaped right, in image 2's colours,
  printed straight on the surface with nothing round it: no white or black
  badge, pill or patch (2026-11-26). The white or black version of the logo
  only where the run set `LOGO_TONE`. A part of the logo lost in the colour
  is a `FIX` unless the user chose it (Brand CD's red rim). [wrong_logo]
- The placeholder green is gone from every listed surface and is the colour
  the run printed; the plants keep their green. People, faces, hands, kits,
  screens and the view are unchanged. [invented]
- A logo turned on its side, or doubled (a lone emblem stacked above the full
  lockup), is a `FIX`. Tall banners, flags and cushions do it most: turned on
  Brand AP's and Brand CE's story 01, Brand CF's scene 08 and Brand CG's scene 08 cushion;
  doubled on Brand CE's scenes 03 and 09 and Brand CH's scene 07 (2026-11-26).
  [wrong_logo]
- Nothing branded off the listed spots: a branded panel on a planter (Brand AP
  scene 06, Brand CE scene 10). A guest's shirt recoloured on scene 05 is the
  same (Brand CI fixed, Brand CJ accepted; 2026-11-26). [invented] A logo
  added on a cushion or the sofa is NOT a defect, even on a plain one (scene
  05's dark-green cushions, scene 09's and 10's foreground cushion): the user,
  2026-11-27, after six such fixes in Brand CH, Brand CK, Brand BN and FS.
- Story 01's desk mug, and the cushion cut by the right edge in scene 04 and
  the sunset, are placeholder spots too: the whole mug or cushion in the brand
  colour, the logo in place of the star. The template's dark green left on
  either is a `FIX` (Brand CH, Brand CK, Brand CL, Brand CI, 2026-11-26).
  [other]
- With `SCENE_PRODUCT`: two or three of the product, small, where people
  would have them, looking like its photo. More, a product as the focus, or
  a new person or table for it is a `FIX`. [invented]
- Scene 03: each of the three flags is where the template has it, on its own
  pole, at its size and in its fold; the tall middle pole carries ONE flag, at
  its left, and no flag is green or added (Brand CM, Brand CN, 2026-11-24). [invented]
- Scene 04 only: the left side fades to transparent exactly as the template.
- Scene 09: the parasol stays white and the guests' green dresses keep their
  green. There is ONE hanging banner; a second one on the plain back wall at
  the left (x ~8–15%, y ~27–40%) is a `FIX` (Brand CM, Brand CO, Brand CP,
  2026-11-24). Scene 10: the laptops, papers and people are unchanged, and
  the two cushions at the far left edge (the starred one at x 0–3%, y ~46–52%,
  and the one below it) are in the brand colour, the star now the logo.
  [invented]
- The sunset: the handwritten "Home Of Creators" title in the sky is unchanged,
  its letters, colours and stroke. [invented]
- The stories: the story's own interface is the template's exactly (the
  The publisher avatar, name, tick and time, the progress bar, the icons and the
  status bar). Story 01 keeps its headline, trophy icon, dashed frame and the
  "Player 1/2/3" poll; the star badges on the kits in all three stories are
  part of the kits and stay in their own gold and dark green (not a missed
  placeholder; Brand CN's story 01 turned them brand blue, 2026-11-24); story 03's
  tablet picture is unchanged. [invented]

## social_home_of_creators

- As `social_giveaway`, with "HOME OF CREATORS" in English as the only
  headline, spelt right, and no line under it. [headline]

## preroll_home_of_creators

- As `preroll` (dimmed by about a third, nothing dark), with "HOME OF
  CREATORS" in English as the only headline, spelt right, centred, and the
  logo crisp above or beneath it. None of the ad's headline left. [headline]

## wwc_jersey

- As `jersey`: the kit is the club's, crest, maker and sponsor in place; her
  face, hair, hands, nails and jeans unchanged; background transparent.

## Not a defect

- A "qa fail" in the log by itself.
- A skin's zone-check flag at the 10% line, when the live edge is clear.
- A shirt number or stadium board near an edge. [small_print]
- Garbled letters in a legal line, terms, a footnote or a responsible-gambling
  line. They are never read (see "Every format"). [small_print]
- Wrong lettering under 8 px tall at the slot's size, outside the text that is
  read exactly. [small_print]
- A bare emblem where the logo has one: the brand's mark without its wordmark
  (Brand BU's speech mark, FS's mark, Brand CQ's ellipse), in the WWC scenes,
  the Home of Creators preroll and the social image. The user, 2026-11-27:
  "bare emblem is also fine". A wrong, garbled, turned or doubled logo is
  still a `FIX`.
- A logo added on a cushion or the sofa in a WWC scene (the user, 2026-11-27).
- A brand logo printed on a person's clothing (shirt, kit, cap). It is part of
  the person, not a logo under the no-logo rules (R18 for quiz_cover, R9 for the
  memory-game cards), so it is never a defect there.
- A typo copied from the source, on a render that kept it. On a render that
  changed it, it is at most an `ASK`.
- A preroll logo touching the subject: an arm, a person, a product. Only the
  logo's position counts. [preroll_logo]
