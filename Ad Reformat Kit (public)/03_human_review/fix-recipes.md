# Fix recipes

Instruction wording that fixed each defect class, for the `EXTRA_INSTRUCTION`
of a single-format re-run. Replace `<…>` with the brand's own description. Put
the advertiser and copy description first (logo in words, copy quoted), then
the recipe. When a recipe fails twice, stop and offer the user a choice
instead of a third blind re-roll.

A recipe is for re-running the format that had the defect, on that brand. It
never goes into a first run, and never into another brand's instructions:
Brand D's solid banner background, copied up front into five brands, flattened
all their banners (2026-11-24; SKILL.md §3).

Log the outcome with `tools.defects outcome … --fix "<the wording>"`, so this file
can be checked against real success rates rather than memory.

## preroll_logo — logo off-centre

Use R11's own wording: the centre first, even over the subject.

> The logo in the EXACT centre of the frame is <logo in words>, alone: its
> middle at 50% of the frame width and 50% of the frame height, exactly halfway
> down the frame. The centre comes first: the logo stays there even where it
> sits over <the subject> — never move it up or aside to clear them. <The scene,
> as in image 1.> No other text: <each piece of copy to leave out>.

First time for Brand E (49.6%) and Brand F (50.0%) on 2026-11-11. For Brand E
the older recipe below had missed twice (35.8%, then 38.9%), because it asks
for the logo clear of the subject, and the model lifts the logo to get that.
A logo touching the subject is not a defect. Used from the first render in
every preroll of 2026-11-12/13 (12 brands), every logo landed at 48–51%.

The older recipe moves the subject away from the logo instead. It worked for
Brand G, Brand H, Brand I, Brand E and Brand J (2026-11) and lands at 42–50%.
Use it only when the logo really must stay clear:

> …alone, on the <open background>: its middle at 50% of the frame width and
> 50% of the frame height. Seen from further back: <subject>, small, at the
> RIGHT, entirely right of 68% of the frame width — <every part named> — with a
> clear band of <background> between the logo and <subject>. No other text.

For a subject along the bottom: "…sit low along the bottom of the frame, all of
their tops below 64% of the frame height".

A logo that is part of the scene, like Brand K's raised wall sign, lands where
signs hang, 8–11 points higher than asked (2026-11-18). Its middle asked at
50/50 came back at 38.8%; its top and bottom asked at 39% / 61% came back at
30.5% / 52.6%. Aim low: top and bottom at 43% / 65%, the desk top at 84%,
landed at 31.8% / 55.5%, centre 43.7%, accepted.

## slot_crop — banner slot cuts a head or the lockup

banner_01:

> Seen further back: <people> are smaller, every person's WHOLE head inside the
> band, with a clear margin of <background> above the tallest head.

Worked first time for Brand G, Brand L, Brand M and Brand E (2026-11), and for
Brand N with the logo named too: "the logo tab with a margin
above it at least half its height" (2026-11-12).

banner_01 with a logo stacked above the headline: the stack is the first thing
an off-shape band loses (Brand O's logo trimmed to 1.8% in a 5.40:1 band).
Lay it out side by side from the start:

> Inside the band lay it out side by side, nothing stacked: <logo> at the LEFT
> end, the headline on two lines next to it, <subject> further back at the
> RIGHT, with a clear margin above and below each, a fifth of the band.

Brand O's second try came back 6.83:1 with the logo 6.77% inside the slot;
Brand P's ("the lockup's left end at least 10% in from the left edge")
came back 6.41:1 first time.

banner_02, a stacked lockup or headline cut at the top or bottom: lay it out
side by side.

> Lay it out side by side across the middle of the frame: <the whole lockup> at
> the LEFT, <the subject> in the centre, and the headline '<…>' at the RIGHT on
> two or three lines. Nothing but <background> sits in the top 20% or the bottom
> 20% of the frame, because the slot cuts about 9% off each.

Brand E, 2026-11-11: two stacked renders lost the Brand Q crest to the slot, even
with a 24% inset asked, and a third got rescue seams. The side-by-side layout
fit the slot vertically first time. Its headline then ran to 4.4–4.6% from the
right edge with 10% asked; the user accepted that.

Asked from the first render in all 15 brands of 2026-11-12/13, it had one slot
cut: Brand R's crown. "Both men seen further back and smaller, both WHOLE
heads with a clear margin of painting above them" fixed it first time.

## prism_bottom — copy in the prism's button zone

Use `$PRISM_TAIL` (lowest copy and any button above 80% of the height). Asking
for 85%, or for "the bottom 12%", still landed in the zone (Brand C
2026-11-10).

The faces copy the poster's lockup position, so a poster whose logo or last
line sits low pulls every face across the 90% line, `$PRISM_TAIL` or not
(Brand S, Brand T, Brand U, 2026-11-12). Say where the low element goes:

> The logo with its emblem sits directly beneath the button, high on the face,
> NOT at the bottom: nothing of the ad below 80% of the height.

> The whole copy block — <the headline and every line under it> — sits in the
> upper part of the face: nothing of it, not even '<the last line>', sits in
> the bottom quarter of the face, which is picture only.

The first fixed Brand S's face 04 first time and face 02 on the second try; the
second fixed Brand T's faces 02 and 04 first time. Copy pushed up takes its
emblem up too: Brand U's faces cleared the bottom and then put the UWCL star
ring 1.9–3.6% from the top. The user accepted those.

## look_alike — prism face repeats the poster

Face 02 most often comes back as the poster pushed in or pulled back, with the
same arrangement (Brand O, Brand U, Brand S, Brand T, 2026-11-12). Asking for a
new pose doesn't fix it: Brand O's face 03 was asked to show the man on his
elbows and came back side-on, as on the poster. Move the camera, or give the
face a different hero:

> This face must not repeat the poster: <the hero>, <where the camera is>,
> <what fills the foreground>.

- "the pair of recovery boots, close up, seen low from their FEET END, boot
  tips large in the foreground, the man softly out of focus behind" (Brand O
  02, first try)
- "shot straight on from far down the pitch: the man small in the CENTRE facing
  the camera, … boots pointing at the camera; never the poster's side-on view"
  (Brand O 03, third try)
- "the tall tower ALONE fills the face, seen steeply from near its foot"
  (Brand S 02, a skyline with no person or product)
- "a new close portrait from her left side, … as she lifts the orange phone to
  her cheek" (Brand T 02, first try)

A new viewpoint can show lettering the source never did: Brand O 03 moved
the boots' lettering to their fronts and garbled it. Add "<lettering> kept on
<the side where image 1 shows it>".

The matching-pairs back too close to its cover is fixed the same way: Brand V's
moved the camera "low behind his right shoulder, fist large against the
floodlights" and made him "the ONLY person in the frame: no woman, no other
fan, no flag" (2026-11-20, first time).

## edge_margin — copy or a logo at the edge

Since 2026-11-16 a margin is re-rendered only when copy or a logo is cut by an
edge or closer than 2% to it (review-checklist, "Every format"). The recipes
below are for those cases. Raising R19's number for a whole render is not one
of them: asked 10% in place of 6% on nine pairs (Brand W, Brand X and Brand Y; photo_ad,
medium_rectangle, mobile_poster), the nearest element moved further in on four
and stayed or came closer on five, and Brand X's photo_ad turned its panel into a
floating card (model-behaviour §2).

- Use `$RT_TAIL` (9%, which lands near 6%).
- If a long headline still runs to the edge, size it: "set the headline no
  wider than <the wordmark/logo above it>". This fixed Brand M, where a column
  centre and limit ("centre at 72% of the width, nothing right of 89%") only
  reached 4.6% (Brand Z Spain).
- A logo emblem or crest near the top edge: ask once, then ask the user. The
  placement check boxes words only, so it never measures the emblem.
  - A number lifts an emblem off the edge, but it stalls between 4% and 6%:
    Brand E's Brand Q crest went from 2.6% to 5.05% with 9% asked, then 4.93% with
    13%, then 3.73% with a smaller lockup placed at 10%.
  - Sizing the gap against the logo worked once in two: "Above the logo there
    is a band of open <background> at least as tall as the whole logo, <emblem>
    included". It took Brand AA' photo_ad from 4.09% to 5.89%, but left
    the mobile_poster at 5.5% (2026-11-11).
  - The user accepted every one of these at 5–6% (Brand E 5.05%, Brand AA 5.5% and 5.89%). Re-rolling never reached 6% and cost a review
    pass each time.
  - 2026-11-12/13 added more: Brand AB' UCL starball (4.23%; the sized
    gap moved it 0 px), Brand AC's (4.3%), Brand P's Brand AD crest (4.93%,
    4.96%) and Brand U's star ring on three prism faces (2.3–3.6%). The user
    accepted all of them.
- Size the gap against a named element. It lifts copy and buttons from under 5%
  to 5–6%, and now and then past 6%:
  - "Below the button a band of <background> at least as tall as the button
    itself" (Brand AE mobile_poster and medium_rectangle, past 6% first time).
  - "A band of <panel> below the logo at least as tall as the logo" (Brand AF
    RT, 4.87% → 5.33%).
  - "Everything in the panel in one centred column no wider than the logo, as
    much <panel> left of it as right" (Brand AG RT, 4.7% → 5.02%).
- The far end of a side-by-side banner: "<the last element>'s right end at
  least 10% in, as far from the right edge as <the logo> is from the left"
  (Brand S banner_01 5.72%, Brand AH 5.2%).
- Small print: taglines and legal lines land at 2–4%. The placement check
  holds them to the same 2% as all other lettering (its separate small-print
  line went on 2026-11-16). For one that is cut or under 2%, say it isn't
  exempt:
  - "The legal line is not exempt: its lowest letters at least 9% above the
    bottom edge" fixed Brand U's medium_rectangle on the second try. "A band
    below the legal line three times its height" got the photo_ad to 5.4%.
  - It failed on Brand R's small top tagline. A %, a sized gap and an absolute
    position ("the top of the tagline sits at 12% of the frame height") all
    landed it 2.0–4.7% from the top in three formats. The user accepted them.
- A small logo on a social image: "the small <brand> logo at least 9% in from
  the top and the left edge, with open space above it at least twice its
  height" (Brand T and Brand AB, first time). Those ran with `PLACEMENT=0`
  to keep the rescue off; with the rescue gone the check stays on.
- A source that is itself tight comes back tight. Brand T's copy sits 3.6–4.1%
  from the left in the source; the RT asked for a band to its left as wide as
  the logo's emblem and got 3.8–4.5%. The user accepted it.
- Never ask for type to run off an edge or "as large as the frame". Brand AH's
  face 04 was asked for exactly that, did it, and broke R19. Use "as large as fits, every
  letter whole and fully inside, at least 8% of <background> to each side edge".

## skin_edge — subject or copy under the page

**A photograph ad: the whole photograph, never a slice.** Brand AI's skin (a tall
slice of the photo in the left strip, plain colour elsewhere) and Brand AJ's (a palm
tree and road slice) both read as a picture cut in half, and the user had both
redone (2026-11-25: "why don't we use the full pic?"). What the user accepted:

> The whole frame is image 1's photograph, widened into one panoramic backdrop
> that fills the frame from edge to edge: <sky> across the top, <scene>, <ground>
> at the bottom. <Subject>, whole, in the right part of the frame. Across the TOP
> BAND … one line: <logo>, <headline>, <cta>, so that NOTHING of the copy reaches
> below 9% of the frame height.

The hero still has to clear the page. Brand AJ's Brand AK, asked "whole … between
80% and 97%", came back 37% wide with two thirds under the page; "far away down
the coast road, SMALL in the distance: no wider than 10% … between 86% and 97%"
put it at 81–92% (2026-11-25), as Brand AL's distant car had.

Copy that needs the ad's flat colour behind it goes on a band of that colour
across the top (Brand AJ's orange), not on a panel in the picture. A type-only ad
has no photograph and keeps the plain-colour skin with the logo in a strip.

The recipes below are for a subject that must fit a strip.

> In the RIGHT strip stands <subject>, small, <head, face, product> entirely
> inside the right 11% of the frame width, nothing of <them> further left than
> 89% of the width. In the LEFT strip <second subject>, small, entirely inside
> the left 11% of the frame width. <Scene> fills the centre, with no person in it.

Top band: "Across the TOP BAND — the top 10% of the frame height, starting at
least 2% below the top edge — set <logo> at the left, <copy> …, `$SKIN_TAIL`".
Products have been given a width (phones 12%, a watch 8%), and a car: "small,
facing the camera, at 86–99% of the width". But a width does not shrink a
subject that comes back too big: Brand AM's can came back 12.3%, 11.4% and
10.6% wide against 7–8% asked (2026-11-17). What shrank it depends on the
subject:

- **One object: a height, with the page named.** "no taller than a third of
  the frame height … The website's page covers everything left of 82% … the
  can's left side … at 85% or further right" cleared both sides (Brand AM,
  second try).
- **A group: a narrow shape.** A height made Brand AN's six boxes larger,
  22.6% wide and then 28.6%. "stacked one on top of another in ONE tall
  column, one box wide" put them at 3.9–13.3%, first time (2026-11-18).
- **A person (or a figure like Brand AO's robot): far back, full-length.**
  "Chest up, no taller than a third/quarter, between 4% and 15%" came back
  27%, 20% and 19.5% wide and half the height, cut by the left or bottom
  edge, on Brand B, Brand AO and Brand AP (2026-11-26), as on Brand AQ and Brand AR the
  day before. "<Subject> stands far back on the pitch, SMALL in the distance,
  seen full-length from <head> to <feet> … no taller than 40% of the frame
  height and no wider than 8% … all of <them> between 5% and 14%" put each
  one whole and clear of the page, first time: ~4–15%, 3–11% and 3–14% wide.
  The height can still overshoot (Brand AP 63%), but nothing is cut. Where the
  photo has no ground (Brand AP's all-sky ad), add "a low strip of green pitch
  along the very bottom" for them to stand on.

A product worn on long limbs doesn't fit an 11% strip. Brand O's recovery
boots ran under the page in three poses (legs out, side-on, frontal).
"Knees drawn up, boots on bent legs, lettering facing the camera, all inside
the left 11%" got closest, with the boot tips at 26–30%, and the user accepted
it. Ask after the second try.

A product with a hand, or a group, comes back far wider than asked. Make it
one narrow upright thing (2026-11-27, each first time):
- "the bottle ALONE, upright, with no hand: no taller than a third … no wider
  than 6%, its left side at 87% or further right" (Brand AS 0.0, ~84–94%).
- "the case stands upright on its narrow end, slim side to the camera … no
  wider than 6%, its left side at 87% or further right; the page covers
  everything left of 82%" (Brand AT Gaming, 88–96%).
- "in single file one behind another, seen from behind … as ONE narrow column
  … no wider than 7% … between 87% and 96%. Nothing of any person sits left
  of 86%" (Brand AU's family, heads at 84–89%).


## head_cut — face sliced by an edge

> No person's head is cut by any edge of the frame: <person>'s whole head,
> including the top of the hair, is inside the frame.

On prism face 04, a head wholly out of frame is also acceptable: "a detail of
<hands/collar>, with the head out of frame entirely".

Brand R's skin cut a player's head (2026-11-20). Making the players smaller
fixed it first time:

> <the players> from the waist up and SMALL: no taller than 45% of the frame
> height, each WHOLE head inside the frame, with plain <wall> between his head
> and the frame's edge.

## small_print — text redrawn wrong

For text the review reads (review-checklist.md, "Every format"). Since
2026-11-17 a garbled legal line, or lettering too small to read in the slot, is
not a `FIX` and buys no re-run.

Quote it verbatim, with a way out:

> The names on the shirts are copied exactly from image 1: 'OYARZABAL' above
> the 21 and 'LAMINE YAMAL' above the 19; if a name cannot be copied exactly,
> leave that back without a name rather than write another.

> Every advertising board in the stadium reads exactly 'THE WORLD'S GAME' or is
> left blank — no other letters.

Digits drift even when quoted (Brand AV's tyre sizes, 6 of 6). After one
failed verbatim re-run, offer to leave the element out of that format
(Brand AW's banner legal line, Brand AV's badges). Ask; a client may require it.

Never drop the way out when you edit a recipe. Brand AF's bike back read
'Brand AX' with it; a re-run that left out "or left plain" came back 'CAWVAN',
and putting it back fixed it.

A letter that borrows a mark from its neighbour: Brand X's placard read 'STÄTT'
for 'STATT' in seven of ten renders, the umlaut copied up from 'SPÄTER' on the
line below (2026-11-16). Spell the word out and name the neighbour:

> 'STATT' is spelt S-T-A-T-T with a plain A and no dots above it: only
> 'SPÄTER' on the line below carries an Ä.

That fixed the photo_ad and the RT first time and failed on the quiz cover.
There, hiding the line worked: "the young man's head and shoulder hide the
lower part of the placard: only its first two lines show". Hiding is for scene
text only, never for the ad's copy. The user then said the misspelt placard
was fine as it was, so for scene text ask before spending a second render.

A letter drawn as a graphic is dropped unless it is named. Brand Y's red tags
read 'TREK ING', without the orange chevron that stands for the second K:

> in each tag 'TREKKING' is complete, all eight letters, its second K drawn as
> an orange chevron as in image 1.

First time (photo_ad, 2026-11-16).

Marks and punctuation, each first time (2026-11-12):

> The ™ after 'World' is one clean small superscript 'TM', copied exactly from
> image 1, or left off — no other mark.

(Brand N; the same wording fixed Brand AF's ®.)

> 'ZEIG,' — ZEIG followed by a comma, never a full stop — then 'WAS ZÄHLT.'
> with nothing in front of ZÄHLT.

(Brand P, after 'ZEIG. WAS 'ZÄHLT.')

Kit and trophy lettering, with the place it belongs:

> The Brand AY sleeve sponsor reads exactly 'Brand AZ' on the same sleeve
> as in image 1, or her sleeves are left plain.

> The engraving reads exactly 'COUPE DES CLUBS CHAMPIONS EUROPÉENS' or is left
> plain.

(Brand U and Brand AB skins.)

Lettering on a product or a livery that is small in the scene rarely recovers,
and "plain" doesn't make the model leave it off:

- Brand BA's Brand BB clamp labels (about 8 px at the slot) stayed garbled through
  "no lettering", then through a quote with a way out.
- Brand AF's down tube stayed garbled through "'Brand AX' or plain", then "plain".
- Brand AB' القطرية on the fuselage stayed smudged.

After one failed try, measure its size at the slot and ask the user; they
accepted all three. Signs in the scene do clear: "blank hanging sign boards"
fixed Brand AF's quiz cover.

### A product's own label

Told to drop the ad's copy, Brand AA LatAm's quiz_cover took the
bottle's label printing with it (2026-11-20). Say which copy goes and that the
label stays (first time):

> Remove only the ad's copy beside the bottle. The bottle's own label is NOT
> ad copy and keeps all its printing.

The story and reel got the label's text wrong. Naming what the label carries,
and ruling out the small claim lines, fixed both first time:

> On the bottle: <the logo>, '<line 1>', '<line 2>', '<figure>' only. No line
> of small claim text anywhere on the bottle.

Brand BC' carousel got the bag's lettering wrong: "on the bag's front only the
Brand BC logo and the pictured chips: no flavour name and no other lettering,
apart from the two warning octagons as in image 1" (2026-11-19, first time).

Shirt numbers change in a new shot: Brand BD's 33 became 23 on the story
and reel. "Every shirt keeps its own name and number exactly as in image 1:
the second player from the left wears 33, never 23" fixed both; the social
image needed who wears what named (2026-11-27).


## invented — a tall cover shows more than the source

When quiz_cover (or any format taller than its source) fills the height, it
completes bodies the source cuts off: Brand F's two players came back
full-length, with legs, socks and boots (2026-11-11). Name where the source
cuts each person, and send the extension upward:

> The bottom edge cuts across <where image 1 cuts each person, part by part>,
> exactly as image 1 cuts them: never show <the parts below that cut>. Fill
> the tall frame by extending the scene UPWARD — more <ceiling, lights, sky>.

- Brand F v2 still showed a hand and shorts down to mid-thigh.
- v3 named each cut and got the crop right. It then completed the Brand BE crest on
  the wall behind the players, although the prompt said the wall stays dark red
  below its letters. The user accepted v3.
- The cause is the format's own layout ("extend … upward and downward"); see
  model-behaviour §4.

With no person cut, it invents ground below the cut instead: Brand S's skyline
grew a lake and a promenade, Brand BA's worker a second bench and a stack of
boards, iDM's dog its back and paws (2026-11-12). Name what must not appear:

> The bottom edge cuts across <the lower part of the buildings>, exactly as
> image 1 cuts them: never show <the ground, streets, trees, a shore, a lake or
> any water>.

> Show him exactly as image 1 cuts him: only his head and the tops of his
> shoulders, the rest of his body hidden beneath the edge of <the table top>,
> which runs across the frame just above his head as in image 1. Never show
> his back, his legs, his paws or a tail.

Brand S's and iDM's were fixed first time. Asked for the cut alone, Brand BA's
v2 stopped the photo there and filled the rest with a flat white band, so add
the full bleed:

> The picture runs full-bleed to all four edges of the frame: no white or flat
> band, no border, no letterbox. The frame's bottom edge is image 1's own
> bottom cut — across <…> — so nothing is added below or in front of <them>:
> no <…>. ALL of the extra height goes ABOVE <them>: more <sky, ceiling>.

A cut-out person on a plain ground has no "more room" to show, so a tall cover
shows more of the person instead. Brand W's matching-pairs cover added 15% below
the source's cut: jacket hem, pockets and jeans (2026-11-16). Name the cut by
a landmark on the person and by what hides it in the source:

> The bottom edge of the frame cuts across him just below the end of the red
> scarf, exactly where image 1's blue panel begins: never show the jacket's hem
> or pockets, his trousers or his legs.

First time.

A bystander in a product-only social image: Brand Y's social_image added a woman
standing at the wall. "No person anywhere in the frame: the terrace is empty
apart from the car and the charging post" removed her, first time (2026-11-16).

Asked for the cut, it can put something in front of the people instead, such
as a table or a worktop. Say that the bodies run off the edge (2026-11-19,
first time each):

> Their bodies run straight down off the bottom edge of the frame: <each
> person's clothing> reaches the very bottom row of the frame, and nothing
> stands in front of them — no table, no worktop, no counter edge and no
> surface of any kind runs across the bottom. (Brand BF)

> His planted leg runs straight down to the bottom edge; the bottom edge cuts
> across that trouser leg and <the chair's base> where image 1's frame ends,
> so neither the ankle nor its shoe shows. (Brand BG)

With several people, name the cut for each one: "just below the name KIMMICH
… below BROWN … exactly where image 1's picture ends: no hand at the bottom,
no shorts, nothing below that cut" (Brand BH, 2026-11-20, first time).

The extra height can also fill with new things. Brand BI's cover added an elf, a
forklift, a sleigh and a garland; "only image 1's own minifigures, nothing new
(no …); hazy out-of-focus <colour> where the tags were and in all the extra
height above" fixed it (2026-11-19, first time). Brand BC' stadium the same
day: "the bottom edge cuts across the blue-and-yellow outer wall as image 1
does: never the wall's base, pavement, road, vehicle, street lamp or people
below it".

Check the instruction's own counts against image 1 before blaming the model:
Brand BJ's turbine came back with three blades because our instruction said
three. Image 1 has four (2026-11-19).

Not every cover fixes. Brand R's players: "cut across the shins" gave legs
ending at socks over empty grass, and "socks run off the bottom edge" gave a
6.5% black letterbox. The user shipped v1, boots over 11% of pitch
(2026-11-20). After two failed tries, offer the earlier version.
Brand BK's toast, a close-up cut below the glasses' bowls (2026-11-26): v1 drew
whole stems and curled fingers; naming the cut gave a straight cut over an 8%
plain band (v2); "the photograph runs to the very bottom edge" removed the
band and brought the fingers back (v3). The user shipped v3 on the quiz cover,
where the fingers look natural, and v2 on the matching-pairs cover.

The named cut fixed every tall cover first time on 2026-11-27, while the
format's own sentence on it did not (model-behaviour §4): Brand AS 0.0 "just
below its blue oval label, and across the hand's fingers … never its base",
Brand BL "across the grass and the picnic table's white tablecloth … never the
table's legs, a bench", Brand BM "across his pink floral shirt at
the waist … never his belt, trousers or legs … ALL extra height ABOVE",
Brand BN "just below the hem of her blue shirt … no shorts number".


## invented — a person swapped or turned

The model replaced Brand AF's man with a young woman twice (preroll, matching
pairs cover), and turned Brand AC's man to face the other way, drawing his
face from a side the source never shows (2026-11-12). Name what identifies
him, and the way he faces:

> <the man> with grey-flecked curly dark hair and a moustache, exactly as in
> image 1, never a woman and never a younger face.

> <the man> exactly as in image 1, facing left, <his fist on his leading arm>.

The first fixed both Brand AF files first time; the second fixed Brand AC's
skin on the second try. Kit colours drift the same way (Brand U: City's
shorts turned white, Brand AY's gained a '7'). Name them when they matter.

In a group, clothes drift between people. Brand BO's banner_02 and social_image
were fixed by naming every friend with their clothes as in image 1 ("the
fringed-bob woman in a grey-taupe cardigan over a white T-shirt; only the
lower-left man wears blue"), first time (2026-11-19).

Shirts seen from behind get invented printing: "The backs of the shirts are
plain <colour>: no crest, no badge, no number and no name on any back"
(Brand R reel, 2026-11-20, first time).

## invented — a product or prop redrawn

When words don't fix a product's shape, crop the product out of the input and
give the crop as image 1. Brand AF's bike lost its top tube and gained mudguards
in two re-runs; from the crop, with the top tube and "bare tyres with NO
mudguards" named, it came back right.

A prop: "any ball shown is the match ball exactly as in image 1: brushstroke
rings, no stars and no printed logo" (Brand U carousel, first time).

Never ask for a product the source doesn't show. Brand D's reel, made from
the preroll frame, drew the can our instruction named; "only those two, no can
and no other product" fixed it (2026-11-20). A drink in a new shot comes back
branded unless told: "a tall, plain clear pint glass: no printing, no label
and no logo on it" (Brand BO prism 03, 2026-11-19, first time).

A collectible gets swapped for another of its kind. Brand BP's graded card
became a Luka Dončić card in the carousel and reel; "The graded card is
exactly the one in image 1: a 2020 Chronicles Desmond Bane card, Memphis,
number 22 … Never another player" fixed both first time. Brand BD's pins
gained a dog, houses and a flag; "Only image 1's own pins, each exactly as
image 1 shows it, and no other: no dog, no new pin" fixed four formats first
time (2026-11-27).


## kept_text — text-free format kept copy

Run the format on its own and list the removals:

> Remove <logo>, '<line 1>', '<line 2>', the <price> and the <button> entirely
> and continue the <background> where they were. No words anywhere.

A partner's mark on a prop, or a brand name the model prints on the product,
needs naming too:

- "If the trophy shows, its plinth is plain dark, without the starball"
  (Brand AB reel, first time).
- "No competition logo anywhere in the picture: no banner, flag, board or
  screen showing <it>" (Brand U social_image, after it hung the UWCL lockup
  as a stadium banner).
- Brand AF's bike came back with Brand AF on the down tube; the source reads
  Brand AX. Quote what the product carries in image 1.

## hard_edge — seam, stacked pictures, smear

Name the continuity:

> The picture is ONE continuous photograph from the top edge to the bottom
> edge: no panel, no band, no second picture, no hard edge or seam across it.

Or "the arm runs to the bottom edge", "the car runs off the right edge".

Group shots (Brand BQ, 2026-11-18):

- "Arms round each other's shoulders" gave a see-through hand on the story.
  "Shoulder to shoulder, no arm round another player" removed it.
- The legs then faded into a dark haze over the bottom quarter. Cutting the
  frame across the players at mid-thigh fixed that.
- On banner_02 the players ended in a straight line over the flat backdrop:
  "their shirts continue to the bottom edge".

Name the object that broke, whole, each first time unless noted (2026-11-12):

- A ghosted object: "the side table holds its amber vase whole and solid, no
  ghost and no cut line" (Brand AC banner_02).
- A box behind a moved lockup: "the lockup straight on the curtain with its
  folds continuing behind it, no panel or box" (Brand AC skin, second try).
- A soft graphic drawn as a bar: "one wide soft glowing ribbon of light, a
  third of the frame wide, curving down through the CENTRE, soft blurred edges
  like a long-exposure light trail; never a hard bar, never at the side edge"
  (Brand AH matching_pairs_cover).
- A smear where the picture was extended: "the mat runs unbroken" (Brand O
  banner_02).
- A coloured glow round a subject in front of flat graphics: "the red bars are
  flat, crisp red with clean sharp edges where they pass behind the man: no
  glow, halo or blur of red in the white gaps around him" (Brand W banner_01,
  2026-11-16).

A cut-out person whose lower edge the source hides under a panel ends in a
straight cut in mid-air once the layout moves the panel. Brand W's man did in the
mobile poster, the quiz cover and banner_02 (2026-11-16). Say where the body
goes; each of these worked first time:

> The headline sits ABOVE the man, under the logo. The price panel sits
> directly beneath him and overlaps his waist, exactly as in image 1: his body
> never ends in mid-air, no cut edge of his jacket shows, and there is no
> white between him and the panel.

> His body runs off the bottom edge: the frame's bottom edge is the line where
> image 1's panel begins, so his jacket meets the bottom edge across its whole
> width. There is no white beneath him.

- A banner's end is padded only when it is one flat colour, so a textured
  background shows the join. Brand D's banner_01: "ONE SOLID charcoal
  #3A3A3A: NO concrete, no texture, no grain, no mottling, no light falloff"
  gave even edge rows and an invisible pad (2026-11-20, first time). It is a
  fix for that join, not a default: it drops the ad's own background.
- A prism face's figure stopping above the stand: "her <jacket> and her body
  run straight down off the bottom edge of the face: the stand shows only
  beside her, never beneath her" (Brand BR prism 02, 2026-11-19, first
  time).

- People cut by a flat line above a white strip (Brand BS's two women, five
  formats, 2026-11-27): "The woman in the red dress and the woman in the
  apron run straight down off the bottom edge of the frame … no white below
  them and no flat cut line across them", first time in all five.


## rescue_frame — frame left by the placement rescue

No new render can have one: the rescue was removed from the pipeline on
2026-11-16, after it left a frame in 5 of its 9 uses on 2026-11-11/13. For a
file rendered before that whose `placement` says `rescued at` and shows a
frame, re-run it as it was asked. The check stays on: it now spends one
re-render at most, and only on copy cut by an edge or under 2% from it.

Before the removal the recipe was a re-run with `PLACEMENT=0` and the inset
asked for in numbers ("the logo at least 9% in from the top edge"). That
cleared all four frames of 2026-11-12 (Brand O banner_02, Brand AF photo_ad,
Brand U social_image, Brand R photo_ad) on the first re-run, though the
margins then landed 4–6%.

## headline — RT headline wrong

> The headline is '<old headline>'. Replace ALL of it with exactly '<new
> phrase>' in the same <type description>, in its place; no word of the old
> headline may remain. Keep <logo> above it, <other lines>, and <scene>.

If it replaced a wordmark instead (Brand BT), name the wordmark as something
to keep.

When the player is one of a group, name them in the scene from the first
render: "the player this headline names … stays fully in view, never cut by
an edge or hidden behind another player" kept Dembélé, the fourth of four,
whole first time (Brand BQ, 2026-11-18).

## other — a sentence of the headline dropped

A headline of two sentences can lose one in any format. Brand S's banner_02 set
only the first Arabic sentence and dropped 'هذا هو أرامكو.'. Quote the whole
headline, every sentence, and say how many: "the WHOLE headline, both
sentences, quoted in full" (fixed first time).

## wrong_logo — wrong logo featured

> <Advertiser> is the advertiser: <its logo in words>. <The other mark> is
> <the partner's / a quality seal> and is not the logo to feature.

A logo that is part of the scene (Brand K's raised wall sign) gets a flat copy
added unless the prompt says otherwise. "It is the only logo: no second, flat
logo is added anywhere" held in all 11 formats (2026-11-18).

A prism face without the logo (2026-11-27): "<Brand> is the advertiser, and
its logo MUST be on this face: at the top centre, the <Brand> logo …" fixed
Brand BU's 02 and 04, Brand BV's and Brand BS's 04 first time. Brand BS's 03 needed
"its logo comes FIRST on this face: at the very top, the blue Brand BS logo …
directly beneath it the headline". Brand BD's two-part lockup: "the WHOLE
lockup … the red Brand BD logo, the thin divider AND the Brand BW crest,
never the Brand BD logo alone".

A logo recoloured: Brand BX' chrome logo came back gold in four formats;
describing it as image 1 shows it, "its two-line wordmark, both in chrome white,
never gold", fixed all four first time (2026-11-27).


## no_band — banner_01 not a band, or magenta left

A full picture: re-run. Magenta that wouldn't clear twice: crop by hand to the
first and last rows with no magenta, check the cut edges for a pink fringe,
and keep the uncropped file in `out/_rejected/`.

A lavender line along the first or last row is the filler blended with the
band's colour, and the pipeline's tint test passes it. It was on 3 of 7
banners on 2026-11-17/18 (Brand BY, Brand BZ, Brand BO), each cropped by hand,
and on Brand BO it also kept the band's flat ends from being extended, so it
shipped at 5.40:1. Since 2026-11-18 the crop drops two lines at each cut edge.
A line that still shows gets the same hand crop.

Brand O's and Brand U's first banner_01 had no magenta at all, a full 3:1
picture (2026-11-12). The re-run with the band laid out side by side (see
slot_crop) came back as a band. A band off 6.41:1 then loses its ends to the
slot: Brand U's 5.12:1 lost the tops of three heads, and Brand T's 7.16:1 lost
5.2% of each side. Brand T took three tries. The sized gap put the logo on the
slot's crop line, and the third left magenta the pipeline couldn't cut. The
user accepted v1, so restore the best earlier version rather than crop a
fourth.

Give both ends of the band a margin from the start, so an off-shape band has
something to lose: "<the logo>'s left end sits at least 10% in from the left
edge of the band, and <the subject>'s right end at least 10% in from the right
edge". Brand Y's first band was 7.25:1 and the slot left the logo 0.4% inside it;
with that sentence it came back 6.01:1 with the logo 8.3% inside (2026-11-16).
A re-render for something else can still come back off shape: Brand W's, re-run
for a halo, came back 6.67:1 with the logo 1.5% inside the slot. The user
shipped it.

A band whose own colour is close to magenta. Brand BF's raspberry pink, asked for
as "magenta-pink", gave no band. Naming it as a RED pink with its hex ("Brand BF's
raspberry red-pink, #E2035A … clearly darker and redder than the pure magenta
#FF00FF outside the band") brought the band back first time (2026-11-19). But
the magenta test reads that colour as magenta too (min(R,B) − G = 87, over
`MAGENTA_TINT` 35), so the crop can never clear the band's edge. It was cropped
by hand (rows 189–496) and padded with the pipeline's own `pad_to_ratio`,
6.70 → 6.41:1. Expect the same hand crop for any band in a pink or purple.

## type_only — an ad with no person, product or scene

Ask the user first (see SKILL.md §2). For Brand AH, pure type on a gradient,
they chose design only, and every picture format got this sentence:

> DESIGN ONLY: image 1 is pure typography on a gradient, with no person, no
> product and no scene, so this frame is built from the ad's own graphic
> language and nothing else — its gradients, glows and type. No photograph, no
> person or hand, no device, screen, laptop, office, building, landscape or
> object of any kind.

All ten came back with no invented subject. One drew its ribbon as a hard bar
(see hard_edge). For an ad with a scene but no person or product (Brand S's
skyline), each prism face is a new shot of the scene alone (see look_alike).

## other — the phone faces the wrong way

A phone filming the match: the model shows its back to the viewer. Brand BR's story, reel and image wanted the screen. "From the pitch side"
failed; saying what faces the camera fixed all three on the second try
(2026-11-19):

> Seen from behind the fans towards the pitch, the phone's SCREEN faces the
> camera showing the pitch being filmed (no lettering or interface), its
> camera bar towards the pitch.

The opposite view (prism 03, first time): "seen from the pitch side looking
up into the stand: the fans face the camera, the phone held up towards the
pitch with its camera bar facing the camera".

## other — a transparent render

Brand AA LatAm's carousel came back as an `RGBA` file, and a plain
re-run came back `RGBA` again (2026-11-20). Naming an opaque picture fixed it:

> One fully opaque photograph: a solid <backdrop colour> fills every corner
> and every edge, no transparent, empty or cut-out area.

It happened on a product on a plain backdrop. Only `jersey`, `wwc_jersey` and
scene 04 are meant to be transparent.

## Safety refusals

A refusal flagged `sexual` repeats every time (Brand CA, 29 of 30). Crop the input
to remove the trigger (above the briefs), keep logo, face and product, and
tell the user. Refusals on recognisable people are random: re-run.
