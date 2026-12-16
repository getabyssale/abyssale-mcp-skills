# Editing a design

Edit for the client, not for the edit. A draft is free and nothing is saved before the commit:
use it to show, compare and let the person choose, when there is one.

## 1. Read before touching

- `get_design` for the layers, `get_design_format` for each format the change touches: the texts,
  the colours, the boxes, the preview. Look at the preview before deciding anything.
- Find the brand in the design itself: its logo, its dominant colour, its fonts, its tone. An edit
  stays inside it unless the user asks to change it. A website or brand guide from the user wins
  over what the design shows.

## 2. Exact request: do exactly that

"Change the price to $49", "hide the badge": one draft with that edit, nothing else. Then check
what it may have broken (step 4) and say so, without fixing it unasked.

## 3. Open request: propose, don't decide

"Make it better", "more modern", "fix it": look for these, in this order, and propose the 2–4
that matter most. Each with what you see and why it helps:

| Look for | Edit to propose |
|---|---|
| No clear first read: two elements fight for attention | Make one dominant (size, weight, colour); quiet the other |
| A colour outside the brand: a CTA, a panel, a text | Bring it back to the brand's theme colour or its accent |
| More than one accent colour | Keep one accent, for the one thing to act on |
| A text under 4.5:1 against what is behind it | A darker or lighter text, or a panel / overlay behind it |
| A headline over 7 words per line or 3 lines | Shorter copy (propose it), or a smaller size in that format only |
| A text or CTA closer than 50 px to an edge, or cut by it | Move it in that format only (`layout`) |
| A CTA that is not an action verb, or not the highest contrast | "Shop now", "Book my seat"…; its colour the accent |
| More than two typefaces | The brand's font for titles, one for body text |
| Lines of a headline touching, or a paragraph too airy | `line_height`: about 95–110 for a large headline, 130–150 for body text |
| An all-caps title cramped, or a large title too loose | `char_spacing`: +50 to +150 on small caps, −10 to −30 on a big headline |
| Texts of one block aligned differently | One `text_align` for the block, the same in every format |
| Text over a busy part of a photo | Move the text, add a shape behind it, lower the photo's opacity, or a soft `shadow` on the text |
| A photo's subject cut off, or off-centre in some formats | `alignment` toward the subject (`top center` for a face), `fitting_type: cover` |
| A photo whose colours clash with the brand | `filter_name: duotone` with a preset close to the brand, or `grayscale` behind a coloured text |
| Hard corners next to rounded ones (cards, buttons, photos) | One `radius` for all of them |
| A flat panel or button that should read as the thing to press | A subtle `shadow` (blur 10–20, offset_y 4–10, a dark colour at ~30% alpha), or a gradient `background_color` of the accent |
| Heavy effects: several shadows, thick outlines, tilted layers | Take them away (`shadow: null`, `stroke: null`, `rotation: 0`): one effect at most, and only with a reason |
| Formats that no longer look like one campaign | Same colours, fonts and copy; boxes adapted per format |

Present them as a short list the user can accept one by one. Put only the accepted ones in the
draft. With nobody to pick (an API call, an unattended agent), put the 2–4 edits in the draft and
list each with its reason in the answer.

## 4. After each edit: check what moved

The answer of `edit_design` says what the commit will apply, not how it will look. A text that
grows may overlap its neighbour or leave the format; a button grows with its label. After the
commit, read each edited format (`get_design_format`, the preview) and, if something broke, say
it and propose the fix as a new draft.

## 5. Show, then commit

With a person in the conversation, before `commit_design_edits`: list the changes the draft holds,
in their words ("headline: 'Summer sale', in brand red"), and wait for a yes. One commit per
approval: never commit to "see what it gives". An unattended agent commits once the draft holds
what its caller asked for.

## 6. Never

- Change the logo, a legal mention or a price unasked.
- Restyle the whole design when one change was asked.
- Add decoration (dividers, badges, ornaments) to fix a design that feels plain: change a real
  lever instead (hierarchy, contrast, size, space).
