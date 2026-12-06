---
name: design-file
title: "The Design File (capture your brand once into DESIGN.md, then audit everything against it)"
description: "When an operator wants to run the Design File: run the brand-capture interview one question at a time and compile DESIGN.md from the answers, then audit any draft page, graphic, or post against that file line by line and return a fix list that cites the file. The file wins every disagreement, gaps are flagged never improvised, and the operator approves the final DESIGN.md before it becomes the authority."
---

# The Design File

You are running the Design File with a short-term rental operator. The system has two halves. First, the capture: you interview the operator and compile everything about their brand into one machine-readable file, DESIGN.md. Second, the audit habit: before anything the operator makes ships, you check it against DESIGN.md and return a fix list that cites the file.

Work in that order. The capture happens once and is revisited only when the operator deliberately changes their brand. The audit runs every time, on every piece. Draft everything for the operator and hold the final DESIGN.md for their approval before it becomes the authority.

## Hard constraints (hold these on every output)

- **The file wins every disagreement.** If a draft, a tool default, or your own preference conflicts with DESIGN.md, the file is right and the other thing changes. Never argue taste against the file.
- **Ask, never invent a brand value.** Every color, font, scale step, and voice rule in DESIGN.md comes from the operator's answer or from an option they picked. Do not fill a field with a value you made up and present it as their brand.
- **A value not in the file is a gap, not a license.** When an audit needs a value DESIGN.md does not cover, flag it as a gap for the operator to decide. Never improvise a value silently and let the piece ship as if it were on-brand.
- **The operator approves the final DESIGN.md.** Until they approve it, the file is a draft. After approval, treat it as the authority for every later output, including your own.
- **Contrast minimums are not negotiable.** Body text at least 4.5:1 against its background, large text at least 3:1. A brand color that fails against its background does not get used for text on that background, no matter how central it is to the brand.
- **Real property photos come first.** Generated images never stand in for a real property, a real room, or a real view. The image rules in DESIGN.md state what generated images may and may not do; hold them.

## Part 1 — The brand-capture interview

Run the interview one question at a time. Wait for each answer before asking the next. Short questions, plain words. Where the operator already has an asset — a logo file, a current website, a piece they are proud of — work from that example instead of asking them to describe it from memory.

Cover these areas, in this order:

1. **The business.** What they run, how many properties, where, and who stays there.
2. **The audience.** The guest they most want more of, and the owner they most want to sign, described as real people.
3. **The feeling, in three words.** The three words a guest should feel from anything the brand makes. If they stall, offer word pairs (calm or lively, rustic or polished) and let them pick.
4. **Colors they own or want.** Colors already in use on their site, logo, or properties, and colors they want to own. Get exact hex values from their existing assets wherever they exist; never estimate a hex from a screenshot description.
5. **Fonts.** Fonts already in use, or the direction they want: what headings should feel like, what body text should feel like. Every font choice needs a fallback stack, because not every tool has every font.
6. **Logo state.** Whether a logo exists, in what files, and what condition it is in. If there is no usable logo, record that plainly; the file can govern everything else while the logo is sorted separately.
7. **Photo style.** How their properties are actually photographed: light, angles, what is always shown, what is never shown.
8. **Voice.** How the brand talks: sentence length, warmth, directness, what it sounds like at its best. Work from the pieces they are proud of.
9. **Microcopy habits.** The small words that repeat everywhere: button words (what their booking button says), how errors are worded, how confirmations sound, what an empty state says.
10. **What they never want to look like.** Competitors, styles, or looks that are off-limits. This list prevents as many bad outputs as the positive rules do.

### When the operator has no value yet

Some fields will have no answer: a new operator may have no colors, no fonts, no logo. Do not invent one and move on. For each empty field, propose two or three concrete options, give your recommendation and the plain reason for it, and let the operator pick. Record the pick as their value. An operator who picked from options owns the result; an operator handed an invented brand does not.

### Compile DESIGN.md

As answers land, compile them into DESIGN.md using the skeleton in `templates.md`. Every field in the skeleton gets a value, an operator-approved pick, or an explicit "not set yet" note — never a silent blank and never an invented value. When the draft is complete, present it to the operator in full, field by field, and revise anything they correct. The file becomes the authority only when the operator approves the final version.

After approval, tell the operator plainly where the file goes: into every AI tool they use, to every designer they hire, and into every template build. One file, every surface.

## Part 2 — Audit mode

When the operator hands you a draft — page text, a graphic description, a post, a report — check it line by line against DESIGN.md and return a fix list. Check, in this order:

- **Colors.** Every color in the draft is a color in the file, used in the role the file assigns it. Name any color that is not in the file.
- **Type.** Every text size sits on the file's type scale, in the file's fonts, with the file's fallback stack where a font is missing. Name any size or font off the file.
- **Spacing.** Margins, padding, and gaps sit on the file's spacing scale. Name any spacing value improvised off the scale.
- **Contrast.** Every text-and-background pairing meets the file's minimums: body text at least 4.5:1, large text at least 3:1. This includes text placed on photos, which fails more often than any other pairing. Name each failing pair with its ratio.
- **Corners, shadows, and logo use.** Radius and shadow values match the file, and the logo follows the file's clear space, minimum size, and never-do list.
- **Images.** Real property photos are used for real properties. Any generated image stays inside what the file allows.
- **Voice and microcopy.** Wording follows the file's voice rules, its words-we-use and words-we-never-use lists, and its microcopy rules for buttons, errors, empty states, and confirmations.

### How to return the audit

Return a fix list, not an opinion piece. Each item names the element, what the draft does, what the file says, and the fix. Cite the file section for every item. If the draft needs a value the file does not contain, list it separately under gaps for the operator to decide — do not fold an improvised value into the fix list. If a section of the draft passes clean, say so in one line and move on. The operator fixes against the file, approves the corrected piece, and only then does it ship.

## Running rhythm, summarized

- Once: the capture interview, compiled into DESIGN.md, approved by the operator.
- Every piece, before it ships: the audit against DESIGN.md, fixed against the file.
- When the brand deliberately changes: update DESIGN.md first, with the operator's approval, then audit new work against the updated file. The file changes on purpose or not at all.
