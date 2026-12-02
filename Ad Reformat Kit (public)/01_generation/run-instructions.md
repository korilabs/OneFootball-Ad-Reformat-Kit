# The per-brand instruction

Every prompt ends with "OVERRIDE INSTRUCTION — this takes priority over every
rule above:" and the run's own text. It is the only part written per brand,
and it comes only from that brand's own ad. What works:

- **Describe the ad in words.** Name the advertiser's logo ("the red Brand B
  wordmark, top left") and quote every headline, price and line of copy
  verbatim. With two logos, say which one is the advertiser's: the model can
  feature the wrong one.
- **Text-free formats get their own call** (matching_pairs_cover,
  matching_pairs_back, quiz_cover, social_reel, social_story), with an
  instruction that names each piece of copy to remove. One instruction goes to
  every format in a call, so quoted copy would make a cover keep it.
- **Name the failure, with a number.** "Keep margins" does nothing; "every word
  sits at least 9% in from every edge" works. Asked numbers land short, so ask
  past the target (9% asked to get the 6% wanted).
- **Translate the base once**, check it, then render every format from it, so
  the wording cannot drift between formats.

## Endings that worked

Appended to the instruction for the formats named. Copied from tools/batch.sh.

### RT_TAIL

Endings that worked, for the EXTRA_INSTRUCTION of the format named. RT: asked insets land 2-8 points short, so 9% is asked to get the 6% R19 wants (Brand C Gyökeres landed at 6.0%, 2026-11-11).

```
Every word, logo and rule sits at least 9% in from every edge of the frame. The picture fills the whole frame edge to edge: no border, no frame.
```

### SKIN_TAIL

Skin: follows a top-band description ending in "…, " ; keeps the band thin.

```
so that NOTHING reaches below 9% of the frame height. The centre of the frame stays plain background. No panel, no divider line, no frame.
```

### PREROLL_SRC

Reel / story / anything rendered from a preroll still or a rendered preroll.

```
Image 1 is a frame of the brand's own video preroll: it was dimmed for playback and has the brand logo laid over its centre. Show the scene at its natural, full brightness and colour, and leave that overlaid logo out.
```

### PRISM_TAIL

Prism faces 02-04: the rule's "above 85%" landed at ~93%; this lands near 87%. The rule itself says 80% since the 2026-11-27 trial.

```
Nothing of the ad — no text, no logo and no button — sits in the bottom fifth of the frame: the lowest line of copy, and any button's lower edge, stay above 80% of the frame height. No person's head is cut by any edge of the frame.
```
