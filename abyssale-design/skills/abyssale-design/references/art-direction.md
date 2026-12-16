# Art direction

A method for designs that are made **for this client**, not averaged from every design ever seen. It
prescribes no style: it gives a way to choose one, a vocabulary to describe it, the hard rules of
the medium, the defaults to avoid, and a strict self-critique. Scale it to the request: a targeted
correction keeps the existing direction and only uses the [checks](#self-critique-before-showing).

## 1. Start from the client, not from a style

Collect what makes this design belong to this client before any visual choice:

| Input | Where it comes from |
|---|---|
| Objective, audience, channel, action expected | The brief; ask only what changes the result |
| Brand: logo, colours, fonts, tone, mandatory mentions | The brand's website (logo, colours in its CSS, fonts, tone), supplied assets, workspace fonts (`list_fonts`, `type="custom"`) |
| Subject's world: its materials, places, culture, vocabulary | The product or service itself (yoga: breath, stretch, morning light, mats, studios, slowness) |

Before any direction, note 3–5 concrete things that belong to this client only: a material, a place,
a word they use, a product shape, a photo style, read from their site or assets. Each direction
visibly uses at least one; a direction that would fit a competitor is not one.

Derive the visual choices from the subject's world and the brand, never from what a design "of this
kind" usually looks like. With no brand, propose one in the direction, and get it approved when a
person is in the conversation.

## 2. Propose 2–3 named directions

For an open-ended creation, write 2 or 3 **distinct** directions. With a person in the conversation,
let them choose before building. With nobody to choose (an API call, an unattended agent): when the
caller can choose, return the directions to it without building; when a `variant` number was given,
build that direction; otherwise build ONE drawn at random among them, not the one you judge best,
and name it and the others in the answer. Each direction has:

- **A name** of 1–3 words that says the idea ("Morning Ritual", "Swiss Calm", "Raw Concrete Flow").
- **An intent** in 2–3 sentences: what is seen first, the feeling, why it suits this audience.
- **A subtle reference** taken from the subject's world or a design movement, woven in rather than
  announced (a Japanese print's asymmetry, a 70s sports poster's type).
- **Its tokens**: the palette (§3), one or two fonts from the workspace catalog with their roles, the
  composition principle, the type scale.

The directions must differ in kind (composition, type, colour logic), not in shade. The style
vocabulary below helps name and contrast them; it is a vocabulary, not a menu to copy from.

### Style vocabulary

| Style | Defining traits |
|---|---|
| Minimalist | Dominant white space, one focal element, 1–2 colours, clean sans-serif |
| Bold typography | Type is the visual: oversized, expressive letterforms filling the canvas |
| Gradient / colour wash | Smooth mesh gradients and chromatic blends carry the mood |
| Photo-based | Full-bleed photography, text over a controlled zone or overlay |
| Illustrated | Native illustrations or bespoke drawings, artisan feel |
| Geometric / abstract | Shapes, lines and grids as the primary visuals |
| Retro / vintage | Muted palette, serif type, halftone or textured feel |
| Duotone | Photo in two colours, one of them the brand's |
| Editorial / magazine | Strong grid, large serif headline, pull-quote rhythm |
| Collage / mixed media | Cut-outs, layered paper and photo fragments |
| Retro futurism | Chrome, space-age optimism, gradients |
| Expressive / anti-design | Deliberate "wrong" composition, mixed fonts, tension |
| Playful / kawaii | Rounded shapes, pastel, characters |
| Data / infographic | A number or chart is the hero |
| Dark / moody | Near-black grounds, jewel tones, high contrast |
| Flat / solid colour | One colour field, clean icons, no gradient |
| Nature / organic | Earth tones, botanical motifs, irregular forms |
| Swiss / grid | Asymmetric grid, flush-left sans-serif, generous margins |

## 3. Palette in three tiers

1. **Theme colour**: from the brand (logo, CSS tokens). Without a brand, from the subject's world.
2. **Variants**: lighter and darker steps of the theme for grounds, panels and secondary text.
3. **One accent**: high contrast with the theme, reserved for the single thing to act on or notice.

4 to 6 named colours in all, each with a role. Correct extremes: a colour with lightness above
~85 % or saturation above ~90 % loses 15–25 % brightness; one below ~25 % lightness is lifted.
Every text is at least **4.5:1** against what is behind it, photos included (use an overlay or a
panel when it is not).

## 4. Composition

- **One dominant element.** Decide what is seen first, second, third; make the sizes say it.
- **Three zones** for advertising formats: top for the brand or the promise, middle for the message
  and the visual, bottom for the action (CTA, QR code, URL). Editorial and typographic work may
  break this deliberately.
- **Recompose each format**: a story is not a stretched square.
  Change the reading axis, the line breaks and the relative sizes; keep the intent recognisable.
- **White space is a material**: leave at least a quarter of the canvas free of content in
  calm directions; dense directions (collage, anti-design) choose density on purpose.

## 5. Hard rules of the medium

| Rule | Value |
|---|---|
| Important content (text, offer, CTA, logo) | Inside the central 70–80 % and the format's safe zone, ≥ 50–100 px from the edges |
| Typefaces | 2 at most; a clear scale (each level ≥ 1.25× the next) |
| Headline | ≥ 32 px on digital formats, ≤ 7 words per line, ≤ 3 lines in ads |
| Body text | ≥ 16 px rendered on digital formats |
| CTA | One per format, an action verb, ≥ 44 px high, the highest contrast of the design |
| Text on social ads | Keep it light: platforms favour visual-led ads (the old 20 % rule is gone, the advice stays) |
| Emphasis | Bold plus accent colour on 1–2 words at most |
| Contrast | ≥ 4.5:1 for every text |

These are floors, not a style: a direction may go far beyond them, never below.

## 6. Defaults to avoid

These come out when nothing was decided. Each is acceptable **only** when the brief or the brand
asks for it:

- Warm cream ground with a terracotta accent; near-black ground with one acid-green or vermilion
  accent: the two most common "AI" palettes.
- Everything centred, everything the same size, every element boxed in an identical rounded card.
- A pill CTA in the theme colour with white text, placed wherever space is left.
- Tracked-out all-caps eyebrows above the headline; "word · word · word" meta strings; numbered
  markers (01/02/03) that are not a sequence; a single accented word in the headline.
- Decorative dividers and hairlines that encode nothing; ornaments added because the design felt
  "too plain" (change a real lever instead: composition, headline mass, contrast, image).
- Text over a busy photo without a controlled zone.
- Stock-like imagery chosen for the topic's cliché rather than for this brand.

Review the chosen direction against this list **before building**; change and say what changed.

## 7. Self-critique before showing

Before showing a result to the user, score each format from 1 to 5 on every criterion, strictly:

| Criterion | 5 means |
|---|---|
| Hierarchy | The first, second and third reads are unmistakable |
| Composition and balance | Masses and white space feel deliberate; nothing floats |
| Alignment | Every element sits on a shared axis or a clear grid |
| Reading flow | The eye goes from promise to message to action without backtracking |
| Colour harmony | The palette's tiers are respected; the accent is rare and meaningful |
| Typography | Two fonts at most, a visible scale, no orphan or awkward break |
| Readability | Every text passes contrast and minimum size at delivery size |
| Brand fit | It could only belong to this client; no default from §6 |
| Consistency | All formats are visibly the same campaign |

Anything under 4 is fixed and re-rendered before the user sees it. Check geometry first (overlaps,
margins, safe zones, text that grew: read each format with `get_design_format`), then the rendered
preview at delivery size.

## 8. Finish by removing

A last pass adds nothing: remove the element whose absence improves the design, tighten spacing,
align what is almost aligned. Then deliver, naming the direction and why it suits the client.

Sources (method and rules adapted, not copied): [frontend-design and canvas-design](https://github.com/anthropics/skills)
(Apache 2.0), [banner-design and design](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
(MIT), [PosterGen](https://arxiv.org/html/2508.17188v1) (CC BY 4.0).
