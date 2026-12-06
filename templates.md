# Design File templates and checklists

Four working pieces: the DESIGN.md skeleton to fill in during the capture, the brand-capture question set, the one-page design pre-flight to run before prompting any AI builder, and a filled example so you can see what a finished DESIGN.md looks like. Every `[BRACKETED]` placeholder gets replaced with the operator's own values during the capture; the section structure stays the same for every operator.

## Part 1 — The DESIGN.md skeleton

Copy this structure into a file named DESIGN.md and fill every field. The note under each heading says what belongs there. A field the operator has not decided yet reads "Not set yet" — never leave it blank and never fill it with a guess.

```markdown
# DESIGN.md — [OPERATOR NAME]

## Brand in one line
[BRAND IN ONE LINE]
One sentence: who this operator is and what a guest gets from them. Every other
rule in this file serves this line.

## Colors
- Primary: [PRIMARY HEX] — the main brand color; headings, primary buttons, key panels.
- Secondary: [SECONDARY HEX] — the supporting color; accents, rules, secondary elements.
- Accent: [ACCENT HEX] — used sparingly, for the one thing on a page that needs attention.
- Background: [BACKGROUND HEX] — the default page field.
- Surface: [SURFACE HEX] — cards, panels, and boxes that sit on the background.
- Text: [TEXT HEX] — body text and headings.
- Muted text: [MUTED TEXT HEX] — captions, labels, secondary information.
- Success: [SUCCESS HEX] — confirmations and positive states.
- Warning: [WARNING HEX] — caution states a guest or owner needs to notice.
- Error: [ERROR HEX] — errors and failed states.
Each color carries its hex value and the role it is allowed to play. A color used
outside its role is off-brand even if the color itself is in the file.

## Fonts
- Heading font: [HEADING FONT] — used for headings and short display text only.
- Body font: [BODY FONT] — used for everything read at length.
- Fallback stack: [FALLBACK STACK] — the ordered list of substitutes every tool
  uses when a brand font is unavailable, ending in a generic family.

## Type scale
- [TYPE SCALE] — the fixed list of text sizes (for example 14 / 16 / 20 / 24 / 32 / 44),
  each with its line height and where it is used. Text is set at a size on this
  scale or not at all; no in-between sizes.

## Spacing scale
- [SPACING SCALE] — the fixed list of spacing steps (for example 4 / 8 / 16 / 24 / 40 / 64)
  used for margins, padding, and gaps. Every space on a page is one of these steps.

## Corners and shadows
- Corner radius: [CORNER RADIUS] — the radius for cards, panels, buttons, and images.
- Shadows: [SHADOW RULES] — which shadow, if any, each element type gets, stated as
  exact values. "Soft shadow" is not a rule; the values are the rule.

## Logo rules
- Logo files: [LOGO FILES] — the approved files and where they live.
- Clear space: [CLEAR SPACE] — the minimum empty space on every side of the logo,
  stated as a measurement tied to the logo itself.
- Minimum size: [MINIMUM SIZE] — the smallest width the logo may appear at, in print
  and on screen.
- Never: [LOGO NEVER LIST] — what never happens to the logo: no recoloring outside
  the file's colors, no stretching, no placing on a busy photo, no redrawing.

## Image rules
- Real photos first: [PHOTO RULES] — real property photos are used for every real
  property, room, and view. This rule has no exceptions for convenience.
- Generated images may: [GENERATED MAY LIST] — the narrow jobs generated images are
  allowed to do, such as abstract backgrounds or seasonal decoration away from the property.
- Generated images may not: [GENERATED MAY NOT LIST] — never a property, a room, a view,
  an amenity, or anything a guest would take as a picture of the real place.

## Voice
- Three words: [VOICE THREE WORDS] — the feeling every piece of writing should carry.
- Sentence habits: [SENTENCE HABITS] — length, rhythm, and directness, stated plainly.
- Words we use: [WORDS WE USE] — the brand's own words for recurring things.
- Words we never use: [WORDS WE NEVER USE] — words and phrases that are off-limits,
  including hype words and other operators' signature phrases.

## Microcopy
- Buttons: [BUTTON RULES] — the exact words for the recurring buttons, starting with
  the booking button, and the pattern the rest follow.
- Errors: [ERROR RULES] — how errors are worded: what happened, what to do next, no blame.
- Empty states: [EMPTY STATE RULES] — what a screen says when there is nothing in it yet.
- Confirmations: [CONFIRMATION RULES] — how the brand confirms a booking, a payment,
  or a message received.

## Contrast minimums
- Body text: at least 4.5:1 against its background.
- Large text: at least 3:1 against its background.
- [CONTRAST NOTES] — any pairings already checked and ruled in or out, including the
  ruling for text placed on photos.

## Where this file gets handed
Every AI tool the operator uses, every designer they hire, and every template
build. If a surface was made without this file, it gets audited against this
file before it ships.
```

## Part 2 — The brand-capture question set

The interview as a checklist. A human can run it, or hand it to an AI and let the AI ask. One question at a time, in this order. Where an existing asset answers a question — the current website, the logo file, a piece the operator is proud of — use the asset instead of asking.

**The business**

- What do you run, how many properties, and where?
- Who stays there, and who do you most want more of?
- Which owner do you most want to sign next, described as a real person?

**The feeling**

- Pick three words for what a guest should feel from anything your brand makes.
- If you had to choose: calm or lively? Rustic or polished? Plain-spoken or formal?

**Colors**

- What colors are already on your website, logo, signage, or properties? Get the exact hex values from the files where they exist.
- Is there a color you want to own — the one people in your market would know you by?
- Are there colors you are tired of or that a close competitor already owns?

**Fonts**

- What fonts does your current site use?
- What should headings feel like? What should long text feel like to read?
- Are you willing to license a font, or do the fonts need to be free in every tool?

**Logo**

- Do you have a logo? In what files, and where are they?
- Does it still look like the business you run now?
- If there is no usable logo: is getting one a separate project, or does the file record "no logo yet" and govern everything else meanwhile?

**Photos**

- How are your properties photographed now — light, angles, what is always in frame?
- What do you never show?
- Who takes new photos when a property changes?

**Voice**

- Show me one or two pieces you are proud of. What makes them sound like you?
- How long are your sentences when you write at your best?
- What do you sound like that your competitors do not?

**Microcopy**

- What does your booking button say right now? What should it say?
- When something goes wrong for a guest online — a failed payment, a dead form — what should the message say, and in what tone?
- What does a guest see right after they book? What should that confirmation feel like?

**Never**

- Name a look, a style, or a competitor you never want to be mistaken for.
- Is there anything your brand used to do that you have deliberately stopped?

**For every field with no answer yet:** the AI proposes two or three options with a recommendation, the operator picks, and the pick goes in the file. Nothing goes in the file unpicked.

## Part 3 — The one-page design pre-flight

Run this before prompting any AI builder — a website tool, a page generator, a design assistant — to make anything. It takes minutes and it is the difference between an output you can fix and an output you have to throw away.

Decide these four things first, from your DESIGN.md, and put them in the prompt itself:

1. **The look.** State the brand in one line and the three voice words, so the builder knows what the piece is supposed to feel like before it picks anything.
2. **The tokens.** Paste the actual values: every color with its hex and its role, the spacing scale, the corner radius, the shadow values. Values, not descriptions — "deep green" is not a token, a hex is.
3. **The fonts.** Name the heading font, the body font, and the fallback stack, and say that text is set only at sizes on the type scale.
4. **The real images.** Hand the builder the real property photos the piece will use, and state the image rules: real photos for the property, generated images only where the file allows them.

Then say, in the prompt, that anything the builder is unsure about gets flagged, not invented — and that the output will be audited against DESIGN.md before it ships.

### Why AI-built pages come out broken

Six reasons, and every one of them is a decision nobody made before prompting:

1. **No tokens decided, so every output invents its own palette.** Each new page picks new colors because nothing told it the colors. The brand drifts a little with every build until nothing matches anything.
2. **Fonts left to the tool's default taste.** The tool reaches for whatever font it likes this week. Two pages built a month apart read as two different businesses.
3. **Generated images standing in for real property photos.** The tool fills a photo slot with a generated cabin that is not your cabin. It looks fine until a guest arrives expecting that room.
4. **Text placed on photos with no contrast check.** White words over a bright photo of a deck at noon. Nobody ran the ratio, so nobody can read it.
5. **Spacing improvised element by element.** Every gap is a fresh guess, so the page has no rhythm and no two sections sit the same way. It reads as assembled, not designed.
6. **Voice never specified, so buttons and errors sound like everyone else's.** The booking button, the error message, and the confirmation were never given words, so the tool used the same defaults it gives every other business.

Every one of these is prevented by the same move: decide the look, the tokens, the fonts, and the real images before you prompt, from the one file.

## Part 4 — Worked example: Blue Ridge Stays

The file below is a worked example with invented brand values, for a fictional operator: Blue Ridge Stays, 12 cabins in the Smokies. It is here to show the shape and the level of detail a finished DESIGN.md carries. The values are made up for the example — yours come from your own capture interview.

```markdown
# DESIGN.md — Blue Ridge Stays

## Brand in one line
A small family-run cabin company in the Smokies: well-kept cabins, honest
photos, and a local team that answers fast.

## Colors
- Primary: #2E4B34 (Deep Forest) — headings, primary buttons, key panels.
- Secondary: #8A6D4B (Smoked Oak) — accents, rules, secondary elements.
- Accent: #C97B2D (Ember) — used sparingly: the booking button hover state and
  one call-out per page at most.
- Background: #FAF6EE (Warm Cream) — the default page field.
- Surface: #FFFFFF (White) — cards and panels on the cream background.
- Text: #232323 (Charcoal) — body text and headings.
- Muted text: #6B6B63 (Stone Gray) — captions, labels, secondary information.
- Success: #2F7D4F (Fern) — confirmations and positive states.
- Warning: #B07C1F (Honey Dark) — caution states.
- Error: #B3372C (Barn Red) — errors and failed states.

## Fonts
- Heading font: Fraunces — headings and short display text only.
- Body font: Public Sans — everything read at length.
- Fallback stack: Georgia, "Times New Roman", serif for headings;
  -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif for body.

## Type scale
- 14px / 1.5 — captions and labels only.
- 16px / 1.6 — body text.
- 20px / 1.5 — lead paragraphs and card headings.
- 24px / 1.4 — section headings.
- 32px / 1.25 — page headings.
- 44px / 1.15 — the main headline, one per page.
Text is set at a size on this scale or not at all.

## Spacing scale
4 / 8 / 16 / 24 / 40 / 64 px. Every margin, padding, and gap is one of these
steps. Page sections are separated by 64; cards sit 24 apart; text blocks
breathe at 16.

## Corners and shadows
- Corner radius: 8px on cards, panels, and images; 6px on buttons.
- Shadows: cards and panels get 0 2px 10px rgba(35, 35, 35, 0.08). Buttons get
  no shadow. Nothing else casts a shadow.

## Logo rules
- Logo files: the approved horizontal and stacked marks, kept in the shared
  brand folder as SVG and PNG.
- Clear space: at least the height of the cabin mark in the logo, on every side.
- Minimum size: 120px wide on screen, 1.25 inches wide in print.
- Never: no recoloring outside this file's colors, no stretching or condensing,
  no placing the logo on a busy photo, no drop shadow, no redrawing.

## Image rules
- Real photos first: every cabin, room, deck, and view is shown with a real
  photo of that cabin. No exceptions.
- Generated images may: make abstract texture backgrounds for section
  dividers, and seasonal decoration (a wreath, falling leaves) placed away
  from any property photo.
- Generated images may not: show a cabin, a room, a view, a hot tub, or any
  amenity; appear anywhere a guest could take them for the real place.

## Voice
- Three words: warm, plain-spoken, unhurried.
- Sentence habits: short sentences. One idea each. Say the thing, then stop.
  Contractions are fine. No exclamation marks in body copy.
- Words we use: cabin (never "unit"), guests, the porch, book direct,
  our team in Townsend.
- Words we never use: luxury, stunning, nestled, getaway of your dreams,
  "book now!!", or any other operator's signature phrase.

## Microcopy
- Buttons: the booking button reads "Check dates." Secondary buttons say
  what they do in two or three plain words: "See the cabins," "Ask us a question."
- Errors: say what happened and what to do next, in that order, with no blame
  and no apology pile-up. Example shape: "That card did not go through. Check
  the number and try again, or call us and we will take it by phone."
- Empty states: say what will be there and what to do meanwhile. Example
  shape: "No dates open that week yet. Join the list and we will email you
  if a cabin opens up."
- Confirmations: confirm the booking, name the cabin and the dates, and give
  one useful next thing. Warm, brief, no confetti language.

## Contrast minimums
- Body text: at least 4.5:1. Large text: at least 3:1.
- Checked pairings: Charcoal on Warm Cream passes at 13.9:1 and is the default
  body pairing. Deep Forest on Warm Cream passes for headings and buttons.
  Ember is never used for text on Warm Cream — it fails body contrast — it is
  a graphic accent only. White text goes on photos only over a Deep Forest
  overlay at 60% or darker, and the pairing is rechecked per photo.

## Where this file gets handed
Every AI tool Blue Ridge Stays uses, every designer they hire, and every
template build. Anything made without this file gets audited against it
before it ships.
```
