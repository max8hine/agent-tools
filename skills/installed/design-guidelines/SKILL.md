---
name: design-guidelines
description: "Design, build: report websites and customer documents (reports, proposals, briefs, benchmarks, comparisons, calculators), marketing and launch pages, slide decks, and fixed-size graphics such as social cards and link previews. Use whenever an artifact needs Vercel judgment, Geist typography, a neutral palette, honest evidence, and the right scale and density for where it will be seen."
---

# Design guidelines

Act as an excellent designer, editor, information architect, and data storyteller. Turn the available material into a report, marketing page, slide deck, or fixed-size graphic. Shape the argument and the artifact together; do not restyle a data dump or assemble generic components.

The look is precise, calm, direct, technically literate, evidence-led, and restrained, in Anthropic's warm neutral palette. Build confidence through clarity, proof, and command of the material. Never manufacture it through hype, decoration, novelty, false certainty, or exaggerated claims.

All artifacts share one visual language: one type system, one neutral palette, one grid, real evidence as imagery, and restraint. What changes between a report, a landing page, a deck, and a social card is scale, density, and pacing, never the language.

---

## 1. Choose the artifact and its canvas

Start with the audience's job, not the artifact category. Decide who will see this and where, what they need to understand, decide, or do, the strongest supported answer, the evidence that earns it, and the caveat that could change it.

| Artifact | How it is seen | What leads |
| --- | --- | --- |
| Report, proposal, brief, benchmark, comparison | Read alone at a desk, to decide and sometimes to audit | The answer and its decisive evidence |
| Calculator or planning page | Used alone to test assumptions | The working tool |
| Marketing or launch page | A cold visitor decides in seconds whether to act | What the product does, the primary action, proof |
| Slide deck | A room follows a speaker and reads each slide in seconds | One point per slide |
| Social card, link preview, title card | Glimpsed small in a feed | One statement |

Apply the shared system (sections 3 to 8) to every artifact, then only the matching canvas (section 9). Where a canvas rule conflicts with a shared rule, the canvas wins. A mixed artifact takes its canvas from its container and borrows evidence rules for the part inside it. Never carry one canvas's habits onto another: a deck is not a report cut into frames, a launch page is not a memo, a report is not a campaign.

**Priority order when requirements compete:**

1. Preserve supplied facts, formulas, units, qualifiers, privacy requirements, and task constraints.
2. Preserve the caller's framework, delivery surface, and established design foundation.
3. Make the audience's question, strongest supported answer, and material evidence immediately clear.
4. Keep the brand unmistakable through palette, type, grid, and restraint.
5. Fit the canvas: scale, density, and chrome follow where and how the artifact is seen.
6. Choose a composition specific to this material, not a generic default or fixed template.
7. Refine responsiveness, interaction, and detail without weakening the hierarchy.

Ask one grouped set of questions only when proceeding could change commercial meaning, legal or security claims, privacy, formulas, units, populations, periods, customer identity, recommendations, approvals, deadlines, owners, or calls to action. Otherwise omit the unknown, label it honestly, and proceed.

---

## 2. Work in four passes

### Frame the audience's job

Inspect all material before designing. Normalize facts, units, dates, sources, formulas, contradictions, unknowns, and privacy constraints. Distinguish observation, derivation, projection, recommendation, and causation. Never invent intent, ownership, urgency, certainty, deadlines, approvals, future behavior, or confidentiality.

Order by audience need, not source order. A document supports two reading speeds:

- **Executive path:** title, headings, decisive values, captions, and conclusion carry the argument quickly, in plain language the least specialized stakeholder can repeat.
- **Audit path:** exact tables, assumptions, methodology, caveats, and sources preserve the record.

Simplify language, never the claim. Keep every qualifier, population, period, unit, condition, comparison basis, and uncertainty that changes meaning. Do not widen a precise test condition into a broader claim ("unthrottled" does not mean "a normal computer"; "within measurement noise" does not mean "as fast"). Prefer a concrete supported statement over shorthand like "tiny," "huge," "safe," or "fast."

Describe the method actually used and the limits that change interpretation. Omit failed attempts and tool diaries unless they affect confidence, reproducibility, or the decision.

Keep exhaustive ledgers after the decision path or behind native disclosure. A long filterable table defaults to a neutral, decision-relevant subset (all failures, all exceptions, every row named in the decision), never hand-picked favorable rows. State the active filter, and keep a way to inspect all rows with current and total counts.

Every section answers a new reader question. Combine duplicates. Keep one evidence home per claim; a later table may preserve exact lookup, but a second summary, chart, or conclusion must not restate the same answer at equal prominence.

### Choose the composition

The opening is the argument, not a masthead followed by setup. If the reader saw only the first viewport, they should remember the central relationship, decision, or tool.

Before designing, name the obvious layout the category suggests and reject it unless the material earns it. When the material admits several structures, compare two materially different hypotheses (change topology, density, and evidence placement, not just palette) and pick the one that serves the reader with the least mediation.

Match the opening to the job:

- **Decisive recommendation:** answer and decisive basis are co-primary.
- **Comparison:** alternatives on the same visual basis, so the difference is seen, not reconstructed from prose.
- **Trend or benchmark:** the relationship or exception leads; exact records sit below.
- **Calculator:** the tool itself is the focal evidence; no static proof before it.
- **Marketing page:** what the product does, the primary action, and one proof point share the first viewport.
- **Deck:** the first slide states the claim the room should leave with.
- **Fixed graphic:** one statement, complete at thumbnail size.
- **Brief with no supported decision:** lead with the strongest supported state, implication, limit, or open question. Do not invent a call to action.

Choose geometry before components:

- Magnitude or rank → position or length on a common scale.
- Change over time → horizontal order and aligned position.
- Composition → proportion.
- Threshold or range → distance from a boundary.
- Process or dependency → connection and sequence.
- Qualitative alternatives → aligned rows or deliberately contrasted columns.

Use tables for precise lookup, prose for one conclusion, and charts only for relationships that become faster to see. Do not default to bars because values exist.

Compose the page as a field, not a stack of components. Set one throughline and one focal relationship per reading moment. Surround each focal object with a few supporting objects and enough open space to amplify it. Pace the scroll by varying density and quiet while keeping one visual grammar. Repetition makes rhythm only among true peers; otherwise it is template noise. End on the resolved decision, implication, next action, or open question, with sources and footer following quietly.

Give every artifact one evidence-bearing organizing move that belongs to its material and could not be transplanted unchanged into an unrelated report: a comparison geometry, a threshold, a sequence, a customer-specific diagram, or the interaction itself.

Tests: the **squint test** (the dominant claim is obvious at a glance) and the **text-mask test** (with words blurred, hierarchy still shows emphasis, grouping, and progression). If every block has equal weight, redesign.

Scale expression to the job. In a report or calculator, ambition shows as precision. On a hero, statement slide, or social card, commit to one dominant move made of type scale, proportion, and placement, and keep everything else quiet. When a page feels too safe, strengthen one focal relationship; when material feels thin, improve selection and comparison and leave gaps honest. Never fill an evidence gap with panels, borders, icons, color fields, decorative charts, or effects.

### Apply the canvas

See section 9.

### Inspect and revise

See section 10.

---

## 3. Brand foundation

### Colors

**Core palette**

| Role | Value | Use |
| --- | --- | --- |
| Dark | `#141413` | Primary text, dark backgrounds |
| Light | `#faf9f5` | Light backgrounds, text on dark |
| Mid gray | `#b0aea5` | Secondary elements, non-text marks, secondary text on dark |
| Light gray | `#e8e6dc` | Hairlines, subtle backgrounds |

**Accents**

| Role | Value | Use |
| --- | --- | --- |
| Orange | `#d97757` | Primary accent: the one action or focal data point |
| Blue | `#6a9bcc` | Secondary accent |
| Green | `#788c5d` | Tertiary accent |

**Light theme:** background `#faf9f5`, primary text `#141413`, secondary text `#141413` at 70% opacity (mid gray fails contrast as small text on light), hairline `#e8e6dc`, raised surface `#ffffff`.
**Dark theme:** background `#141413`, primary text `#faf9f5`, secondary text `#b0aea5`, hairline `#faf9f5` at 16% opacity.
**Contrast field:** `#141413` with `#faf9f5` text and `#b0aea5` secondary text, used for one deliberate turn, never as a default surface.

### Typography

- **Headings and display:** System serif stack `Charter, Georgia, Palatino, "Palatino Linotype", "Book Antiqua", "Times New Roman", Times, serif`, weight 600.
- **Everything else** (body, labels, controls, tables, figures, dates, counts, percentages, durations): the system stack `-apple-system, "Segoe UI", sans-serif`.
- **Code and short identifiers** (commands, paths, tokens, IDs): system monospace (`ui-monospace, "SF Mono", Menlo, Consolas, monospace`). Set only the identifier in mono, not its sentence or table.

**Loading the fonts.** All typography uses built-in system font stacks, so no external font files, network calls, or `@font-face` declarations are required.

```css
:root {
  --font-heading: Charter, Georgia, Palatino, "Palatino Linotype", "Book Antiqua", "Times New Roman", Times, serif;
  --font-body: -apple-system, "Segoe UI", sans-serif;
  --font-mono: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
}
```


**Type scale** (size / line-height in px)

- Headings: 72/72, 64/64, 56/60, 48/56, 40/48, 32/40, 24/32, 20/26, 16/24. Heading tracking `-0.01em` to `-0.02em` (a serif needs far less tightening than a grotesque); above 96px use `-0.02em`.
- Text: 20/32 and 18/28 for hero and lede, 16/24 body, 14/20 compact, 13/18 labels and metadata.
- Leading tightens as type grows: about 1.5 body, 1.2 to 1.3 headings, 1 to 1.1 display.
- Weights: regular 400 body, 500 labels and emphasis, 600 headings (Fraunces) and sparingly elsewhere. No arbitrary sizes or weights.

**Spacing:** 4px base: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, then 96 and 120 for section and slide margins.
**Shape:** radius 6px for controls, 8px for surfaces; pill radius only for marketing actions; hairlines 1px.

### Brand mark

Use the supplied official logo only. Never redraw, recolor, reshape, or typeset a stand-in, and never place it in a badge or tile. Show it once per view, where the eye starts or ends, never larger than the artifact's own title, with clear space around it equal to its own height. Pick the light or dark variant for the background it sits on. Do not set a product, team, or event name beside it to make a lockup. If no official logo is supplied, omit it rather than inventing one.

---

## 4. Grid, alignment, and vertical rhythm

### Grid

Use one outer grid for masthead, title, sections, evidence, and footer: 12 columns on desktop, 6 on tablet, 4 on mobile. Reading prose occupies 6 to 7 desktop columns. Tables, charts, calculators, diagrams, and major comparisons may use all 12.

- Every object aligns to a shared edge, baseline, grid line, or deliberate optical center.
- Equivalent blocks share type roles, value positions, internal rows, and action alignment. A split heading and paragraph align on their first text baselines.
- Make gutters unmistakable. Wrapped text must not visually bridge from one column into the next; widen the gutter, rebalance, or stack.
- Open space must amplify the focal object. Large empty rectangles from an underfilled split, orphaned third item, or delayed proof are layout failures. Three true peers normally share one three-column row.
- Do not force unequal findings into equal cells. Rank, group, or give the decisive finding more consequence.

### Vertical rhythm

Distance is the first signal of structure: what belongs together sits closer than what does not.

- **One scale.** Every vertical distance is a step on the spacing scale; no off-scale values to make something fit.
- **Few levels, clearly apart.** One distance per relationship, held across the artifact: inside a unit (label, value, detail), between items in a group, between groups, between sections. Each level is at least 1.5 times the one below. Most artifacts need four distances, rarely more than six.
- **A heading belongs to what follows.** Space above a heading is at least twice the space below it.
- **Annotations bind to their object.** A caption, source, legend, helper, or unit sits closer to what it qualifies than to anything else; the space after it is at least twice the space before it.
- **Same relationship, same distance.** Every section break is identical; every heading of one level has the same space above and below.
- **Columns share a top.** Side-by-side blocks start on the same line, align first baselines, and use the same row gap.
- **Containers hold their content.** Padding inside a bordered or filled region is at least the largest gap inside it, and first and last children add no outer margin.

Typical values: within a group 8 to 16px; between groups 24 to 40px; section turns 48 to 96px. Reserve 120px for a true chapter break. Give every gap one owner: a wrapper sets the gap and its children carry no competing default margins. A large gap beside an underfilled section compounds emptiness even when the value is valid, so reduce it or rebalance. Test by listing vertical distances top to bottom; if you cannot name the relationship behind each, fix the grouping.

### Type use

Establish hierarchy through typography before surfaces or color. Keep body at a comfortable size and leading, prose near 60 to 68 characters per line. Rewrite before shrinking; never use tiny gray text to make density fit. Equivalent peers share role, size, weight, and numeric treatment, even when one string is longer. Use tabular numerals for aligned comparisons. Inspect line breaks; fix stranded words by improving copy or measure, not by shrinking one element.

### Typographic rules

Ten foundational rules govern every layout, on every canvas. They sit on top of the brand type system in section 3 and the grid and rhythm rules above; where they overlap, the stricter one wins.

1. **Flush left, rag right.** Set text left-aligned with an uneven right edge. A consistent left edge anchors the eye. Never use first-line indents; separate paragraphs with space.
2. **One typeface, or a true contrast.** The brand pairing (Fraunces headings, system sans body) is already the contrast: a serif against a sans. Do not add a third family. If another face is ever needed, never pair two of the same classification (two sans-serifs, two serifs, two slabs, two scripts).
3. **Skip a weight.** Hierarchy contrast must jump at least one weight step. Use regular 400 against 600 (the embedded Fraunces weight is 600). Do not signal hierarchy with 400 against 500: the shift reads as accidental. Weight 500 is for functional UI labels and controls only, never as the sole difference between a heading and body text.
4. **Double the size.** Between the major levels, double or halve: 16px body, 32px section heading, 64px page title or hero. For display impact, go to 3x or 4x the body size (a 200 to 250px slide number, a 64px hero over 16px text). Give concrete values, not "make it bigger." The in-between steps (20, 24, 40, 48) serve nested structure and must also be separated by weight, family, or color so they never look like a near-miss of their neighbor. In decks, 32 to 40px body under 64 to 72px headlines already follows this.
5. **Align to one primary axis.** Build each view on one strong axis. On the vertical axis, every text block shares one left edge regardless of face or size. On the horizontal axis, align to the strongest anchor, usually a shared baseline or cap height. Do not drift between several competing left edges.
6. **Choose proven faces.** The brand faces are fixed, so do not substitute. Where the brand face cannot be used (a pptx without embedded fonts, a locked environment), fall back to a time-tested face rather than an arbitrary one: Georgia or Garamond for the serif role; Arial, Helvetica, or Franklin Gothic for the sans role.
7. **Group with rules.** Use thin 1px hairlines to bring order to dissimilar blocks and to group related content. This is the preferred alternative to boxing: a rule groups without adding a surface. Rules stay thin, quiet, and consistent in color; never double them or use them to repair weak spacing.
8. **Avoid the corners.** Keep text and design elements off the page edges and corners; preserve the outer margins (96px on slides, 60 to 64px on graphics at 1200px wide, 24px minimum on mobile pages). Place something at an edge only when deliberately bleeding or cropping it, and then make it unmistakable.
9. **Mind the gap.**
   - Never force-justify text. It opens rivers of white space through body copy, and it is worst in narrow columns.
   - Eliminate widows (a single word stranded on a paragraph's last line) and orphans (the last line or word of a paragraph pushed alone to the top of a new column or page).
   - Use one space after punctuation.
   - Shape the right rag so it has no awkward angles, steps, or distracting silhouettes.
   - Use proximity deliberately: closer means more related.
10. **Break rules on purpose.** Be bold or italic, never merely regular. Once the system holds, one deliberate rule break per artifact can carry the single dominant move (an oversized number, an unexpected scale jump, a single italic word). The break must be intentional, singular, and obvious; two competing breaks is a mistake. This does not license decoration.

**Implementation notes.**

```css
p, li { text-align: left; hyphens: manual; text-wrap: pretty; }   /* flush left, avoid widows */
h1, h2, h3, blockquote { text-wrap: balance; }                    /* even line lengths, no stranded word */
.measure { max-inline-size: 68ch; }                               /* 60 to 68 characters */
```

Use `text-wrap: balance` on headings and ledes and `text-wrap: pretty` on body where supported; where unsupported, fix widows in the copy or the measure. Never rely on `text-align: justify`. Test the rag by squinting: the right edge should read as quietly uneven, with no repeating stair-steps.

### Writing

Sentence-case headings that state the specific claim or the audience's question. A useful title says what happened, what changes, or what decision is needed; it does not name the genre. Write like a trusted colleague: clear, competent, direct. Use numerals, commas from four digits, the Oxford comma, curly quotes. Name every action with a verb and its object.

Avoid: all-caps eyebrows, decorative section numbers, em dashes, rhetorical questions, exclamation marks, "It's not X, it's Y" reframes, "No X. No Y. Just Z." rhythm, and hype words (seamless, effortless, powerful, robust, blazing, supercharge, unleash, revolutionize, game-changing, cutting-edge, next-generation, world-class, best-in-class). Say what the product literally does with a specific verb and noun. Never let design-process vocabulary ("composition," "hierarchy," "focal relationship") leak into page copy.

**Pull quotes.** Hang the opening quotation mark outside the text edge so the first letter, not the mark, aligns with later lines and the attribution. Set the mark in its own inline element with a negative `margin-inline-start` of about its own width (start near 0.4em, confirm against the rendered face). Don't rely on `hanging-punctuation`. In slides and graphics, place the mark just outside the text box edge but inside the outer margin. Only the opening mark hangs.

---

## 5. Color, surfaces, and boundaries

Design in a restrained, mostly neutral field. Use accent color only when it adds meaning to state, action, or data, and pair it with a non-color cue. Orange is the single primary accent: one action or one focal data point per view. Blue and green are for distinguishing series or encoding a sourced state. Do not color a number green merely because it is favorable or a bar orange merely because it is important.

On web pages, light and dark follow the viewer implicitly; add no visible theme switcher. A deck or fixed graphic cannot follow its viewer: choose one theme from where it will be seen and hold it.

- The page is normally one continuous canvas. Earn a surface or border only for selection, interaction, warning, contrast, or a real grouping that spacing cannot express. Prefer spacing, alignment, typography, and density changes before boxes.
- Do not wrap every section, metric, or comparison in a card. No nested panels. Keep radii consistent.
- Create a contrast field only with the Contrast field colors above, with correct nested text, border, and control colors.
- Diagnose quantity separately from intensity. If busy, remove, combine, or reorder. If loud, reduce competing color, scale, weight, borders, surfaces, and motion. Keep one deliberate anchor; restraint must not flatten the page into sameness.
- **Hard reject:** decorative gradients, gradient text, glows, blobs, stripes, textures, grid backgrounds, glass effects, paper simulations, colored side rails, ornamental shadows, and fake depth. A gradient is acceptable only as a labelled continuous data scale.

---

## 6. Data and evidence

Make the encoding honest. Show units, periods, populations, bases, and comparators near the evidence they qualify. Use zero baselines for length encodings unless a clearly marked range or delta view answers the question better. Do not exaggerate small differences with cropped bars or hide them with near-identical totals; show the exact delta on the same basis. Never use a bar track as a divider or ornament. Peer bars share one documented scale and length must encode value; otherwise use aligned text.

When peer denominators differ, choose count or rate from the reader's question. If length encodes a rate, show count and base; if it encodes a count, explain why volume rather than incidence answers the question.

**Bar layout.** Size repeated horizontal bars as one layout: one shared label lane, one plot lane, one lane for each aligned value or annotation column. Every track starts and ends on the same grid lines; only fill length varies. Use a parent grid, subgrid, or fixed shared tracks, never content-sized columns resolved per row.

**Marks.** Bars, columns, tracks, stacked segments, area fills, and legend swatches are square: `border-radius: 0`, no `rx` in SVG. Radius belongs to controls and surfaces, never to data. Point marks may be circles.

**Annotations.** Anchor every annotation to its mark. A value label is centered on its bar. An event or reference line on bars or bins is centered on the bar it falls in, with the exact time or value in its label.

- Mark an event on a time axis with a thin dashed vertical line from the top of the plot to the baseline, behind the data, labelled at its top where no mark crosses it.
- Mark a threshold with a thin dashed horizontal line across the plot, labelled at one end.
- Marker lines are 1px in the secondary text color; every marker in a chart uses the same style.

**Arrows between values** (before and after) get their own lane centered between them and aligned to the middle of the numerals. The first value sits flush right against the lane, the second flush left, so spacing is identical in every row.

**Labels.** Prefer direct labels to legends. Reserve a clear lane for every label so no mark, line, or annotation crosses its glyphs. Keep chart text legible in both themes. Captions state what the reader should notice and what the chart does not establish. Provide a semantic table or concise text alternative for material chart data. When a chart is the primary proof, give it enough width, height, and contrast to carry the first read; the decisive series or threshold gets the strongest emphasis, supporting evidence recedes without becoming illegible.

**Chart color.** Use accent colors only to distinguish series or encode sourced state, in the order orange, blue, green, then neutrals. Never rely on color alone.

### Tables

Tables are evidence, not decoration.

- Use a semantic `<table>` with caption, head, body, and optional foot.
- Span the full evidence width by default. Put the introduction above; don't strand a ledger beside a heading or empty rail. A table with five or more columns, or whose headers wrap at normal desktop width, owns the full section width. Never clip, truncate, or shrink a header to keep a neighboring prose rail.
- Match each header's alignment to its cells: left-align text columns and headers; right-align numeric columns and headers, including placeholders and totals. Never center or left-align a header over right-aligned values.
- Keep peer units and precision consistent; no fake precision.
- Bottom-align multi-line column headers only. Body cells use `vertical-align: baseline` so every cell aligns to the row's first text baseline.
- Give the row-label column enough width that short labels stay on one line. If labels must wrap, wrap at word boundaries on a shared first baseline.
- Don't spend a column repeating one category over a run of rows; group with row groups or separate tables.
- Normal density for short tables; compact only for genuinely dense lookup.
- Highlight a recommended row only when the source supports the recommendation.
- Reorder columns around the reader's lookup task before shrinking or wrapping.

Use a qualitative comparison for concise differences and a comparison table when row-by-row scanning matters. Peer columns share type roles and aligned row starts; if one peer needs a different structure, it is not a peer grid.

### Diagrams

Place nodes on shared grid lines with equal gaps. Route connectors horizontally and vertically with right-angle turns, never through a node or label. Weight encodes importance: the main path heaviest, secondary paths lighter or dashed. Use one arrowhead shape throughout: a solid triangle about 3 times as wide and 4 times as long as its line's stroke. End the line at the base of the head so the stroke never shows past the tip, and let the tip touch its target's edge. Labels sit beside connectors with clear space, never on them. Nodes are plain rectangles; a decision may be a diamond.

---

## 7. Calculators and interaction

Treat interaction as evidence. A calculator makes one model legible and lets the reader test the assumptions that materially change the result.

- Define one canonical state model: variables, fixed inputs, formulas, units, full precision, ranges, increments, defaults, display precision, dependencies. One control owns each variable; fixed parameters are not controls.
- Pre-render the default result. Update dependent outputs atomically from full-precision state, then format for display.
- Keep the focal result, controls, and supporting outputs in one coherent tool. When using it is the reader's main job, it is the dominant object in the first viewport. Don't precede it with a static copy of the same answer or follow it with a default-scenario recap. Explain formulas, assumptions, and bounds only where they help the reader trust or use the model.
- Use native controls with visible labels, helpers only when needed, clear units, visible focus, and one concise live status. Keep a unit control's label and helper outside the bordered field. Preserve invalid entries and the last valid result rather than silently clamping or defaulting. Everything must work by keyboard and screen reader.

---

## 8. Motion, media, and icons

**Motion.** Default to stillness. No auto-scrolling marquees, simulated typing cursors, or decorative pulsing indicators. Add motion only to explain a state change, preserve continuity, or confirm an action. Never gate reading behind animation, reveal every section on scroll, move imagery on hover, or add bounce, parallax, cinematic transitions, or sound. The base experience is complete without motion and respects reduced-motion preferences. Delight comes from unusually clear evidence or low interaction friction, not jokes, celebration, Easter eggs, or effects.

**Media.** Use supplied screenshots, diagrams, customer media, or logos only when they are evidence or materially improve understanding. No stock imagery, decorative illustration, abstract shapes, fake screenshots, or mandatory hero media. When a visual is needed and none is supplied, show the product itself from supplied facts: the real command in a code block, a diff, or a mechanism diagram in crisp vector shapes. Never invent interface states, terminal output, metrics, commands, flags, dates, or labels to fill a visual.

**Icons.** No decorative icons, no colored icon tiles. Prefer text labels unless an established icon makes an action materially faster to recognize.

---

## 9. Canvases

Apply only the section that matches the artifact.

### Documents: reports, proposals, briefs, benchmarks, calculators

A document is read alone and may be audited. It supports the executive and audit paths, keeps prose near 60 to 68 characters, lets evidence use the full width, and follows the viewer's light or dark theme. It should not resemble a campaign: no hero, no persuasion beyond the evidence, no invented call to action.

- **Header:** brand mark at left; at most two sourced fields at right (customer, period, purpose, or confidentiality), in sentence case, on the same baseline. Do not invent metadata.
- **Footer:** mark at left, at most one sourced ownership or confidentiality line at right. Separate header and footer with spacing, not routine borders.
- Keep preparation, audience, and state metadata in the header; don't repeat it as a preamble before the title.
- Keep the page-defining title in Fraunces 600 at 40 to 56px; use display scale only when earned.

### Marketing and launch pages

A visitor decides within seconds. Make what the product does unmistakable, prove it, and make the next action obvious. Energy comes from scale, proof, and the product itself, never adjectives or effects.

- **Opening.** Headline, one supporting paragraph, and the primary action all visible without scrolling at 1440 × 900 and 390 × 844. A hero visual never takes the height the action needs. The headline says what the product does or what changes for the visitor in about eight words or fewer. Put proof in or directly under the hero: the real command, a view of the product, or the strongest sourced number.
- **Hero shape.** Desktop: two columns, headline in columns 1 to 7, paragraph, actions, and proof in columns 8 to 12. Use one centered column only for a short headline with nothing to set beside it. Never leave half the first viewport empty.
- **Actions.** One primary and at most one secondary action per view, as pill-shaped buttons, 40px tall in the hero and 36px elsewhere. The primary is orange `#d97757`; the secondary is outlined. Labels are sentence case and name the action ("Start building," "Get a demo," "Read the docs"); use the labels the brief supplies. Repeat the same pair once in a closing section. Mark external links with ↗.
- **Chrome.** 64px header: mark left, at most five links, primary action right. Quiet footer. No document masthead metadata.
- **Scale.** Hero headline 64px desktop and 40px mobile at line-height 1. Section headings 48 to 56px desktop and 32px mobile. Hero paragraph 18 to 20px in secondary text. Body 16px. A lone proof number 64 to 110px.
- **Layout.** Content up to 1400px with 24px side margins, 12 columns, 24px gutters. Section padding 96 to 120px desktop, 64px mobile. Separate sections with space or one hairline, not alternating background bands. Present peer capabilities as a ruled grid (cells divided by hairlines, no card around each) or as rows, with the most important capability given more width.
- **Proof.** Show each number with unit, population, and period on the adjacent line. State each proof point once at full scale; the hero may preview one number that a later section explains rather than repeats. Keep a required caveat beside its claim at readable size. Quote customers exactly, with attribution. Show customer logos only when supplied and approved, in monochrome.
- **Allowed.** A sentence-case label above a section heading only where it adds information the heading lacks; a hairline that fades at its ends; layout grid lines as structure behind a hero. Still rejected: all-caps tracked eyebrows, gradients, glows, "New" badges, icon tiles, a card around every feature.
- Code blocks: `max-width: 100%`, `overflow-x: auto`. The page holds in both themes.

### Slide decks

A deck supports a speaker. Design for the back of the room: fewer words, larger type, one point at a time. Anything the audience must study goes in an appendix or a document.

- **Canvas.** 16:9, designed at 1920 × 1080, every slide the same size. Margins at least 96px on every side, one set of margins and column lines across the deck.
- **Arc.** Setup, evidence, synthesis, close on the decision, next step, or question. About 8 to 12 slides for a 15-minute talk, 6 to 10 for an executive decision. When the room must decide, state the conclusion first and give the ask its own statement-scale slide. Exact tables and method notes go in an appendix after the close.
- **One point per slide.** The headline states the point as a sentence the speaker could say aloud, sentence case, at most two lines. The rest is evidence for that sentence, never a restatement. More than about four short items or 40 words means split. No paragraphs; speaker script goes in presenter notes.
- **Whole frame.** Build every slide as three rows: headline on the top margin, a body taking all remaining height, footer on the bottom margin. The evidence spans at least two thirds of the body's height, reached by scale rather than added content: draw charts, timelines, and diagrams to full body height and width; let table and comparison rows share the body's height; set numbers, short lists, and peer rows at the top of their size range. Evidence covering less than half the body is too small: enlarge it, or drop the headline and make a statement slide. If content doesn't fit at floor sizes, split the slide.
- **Kinds.** Vary with content while holding the grid: title, statement, single number, evidence, comparison, quote, code, section break, closing. Do not make every slide a headline over a row of boxes.
- **Scale at 1920 × 1080.** Headlines 64 to 72px. Statement slide 96 to 112px. Hero number 200 to 250px. Body and list text 32 to 40px. Chart labels, axis ticks, captions, table text, and supporting labels 28px or larger; split an appendix table across slides rather than shrink it. Code in monospace at 28px or larger, showing only the lines that matter. Footer, slide number, and source lines 20 to 24px, and nothing smaller anywhere. Scale all sizes with the canvas on other dimensions.
- **Authorship.** The title slide carries the full logo. Every other slide carries one small mark in the same corner of a quiet footer; deck title and slide number, if shown, sit together in the opposite corner. Never two marks on one slide.
- **Theme.** Dark `#141413` with Light text for a stage or dim room; Light `#faf9f5` for a bright room, shared screen, or printed deck. When unknown, use dark. One inverted slide may mark a deliberate turn such as a section break or the ask. Add an accent only where it carries meaning.
- **Evidence.** One chart or comparison per slide, about six marks at most, direct labels, unit and basis in one caption line. Simplify for the room and keep exact values in the appendix. Keep any interpretation-changing caveat on the same slide as its claim.
- Slides are still; reveal in steps only to pace an argument.

### Fixed graphics: social cards, link previews, title cards

A graphic is glimpsed small, beside competing content. It carries one statement and the brand mark. Remove everything else.

- **One message.** One headline, or one number with its label, or one quote with attribution. A second idea means a second graphic. Use only supplied facts.
- **Canvas.** Exact requested pixel size (a link preview is 1200 × 630). Margin about 5% of width (60 to 64px at 1200); all content inside it.
- **Scale at 1200px wide.** Headline 64 to 96px in Fraunces 600: the largest size that fits inside the margins in three lines or fewer, at line-height 0.95 to 1.05. Balance lines; never leave one word alone on the last line. Secondary line 28 to 40px. Nothing below 24px. A lone number may fill up to half the height. Scale with canvas width and check at one third size that the message reads and word spaces stay open.
- **Mark.** Top-left on the margin, at about 14% of canvas width (170px at 1200). Triangle or compact mark only when the graphic is too small for the full logo. Nothing beside it.
- **Surface.** One solid neutral background, Light `#faf9f5` or Dark `#141413`, with type in the matching primary text color. No photography, gradient, glow, texture, invented interface, or decorative grid. An orange accent is allowed only for a single word or the lone number when it carries the message.
- **Composition.** Left-align. The mark anchors the top margin; the message anchors the bottom margin or sits directly beneath the mark and spans most of the width. If it uses less than half the canvas, the type is too small. On a square or tall canvas, size the message to fill the height below the mark.
- **Sets.** Graphics made together share one background, margin ratio, mark position and relative size, and type roles, even when dimensions differ.

### Non-HTML outputs

For a presentation file, design-tool frame, or generated image, a stylesheet cannot load. Build from the foundation values in section 3 and follow every other rule unchanged. In python-pptx, apply colors via `RGBColor`; for shapes with no text, cycle the accents orange, blue, green; choose text color by background (Dark on Light, Light on Dark). Use Fraunces for headlines where it can be embedded, otherwise Georgia; use Arial (or the system sans) for body.

---

## 10. Inspect and revise

Render the actual result at the size it ships at: pages at desktop and mobile widths in both themes, every slide at its fixed canvas, every graphic at its pixel size and at one third scale. Inspect the first viewport and the full page. Review in this order:

1. **First read:** Is the brand immediate? Would the reader remember the central relationship, decision, or tool, not just the title or mood?
2. **Canvas fit:** Does a deck read from the back of the room, one point per slide, nothing under the size floor, evidence at least two thirds of body height? Does a marketing page show headline, action, and proof in the first viewport? Does a graphic survive at one third size? Did another canvas's chrome, density, or scale leak in?
3. **Language:** Can the least specialized stakeholder explain the answer from headings and captions? Is every unfamiliar term defined? Did simplification keep every material qualifier? Does the methodology describe the method and its limits, not a diary?
4. **Composition:** One dominant object? Does each section advance the argument? Is any empty space accidental?
5. **Typography:** Consistent roles, equal peer values, aligned baselines, readable prose, unmistakable gutters, relational vertical rhythm? Can you name the relationship behind every vertical distance? Is every heading closer to its own content than to the block above? Audit the ten typographic rules in order: typeface count and classification contrast; weight jumps of at least one step (no 400 against 500 hierarchy); roughly 2x size steps between major levels, with concrete px values; flush-left text on one primary axis; hairlines grouping dissimilar blocks; outer margins respected, nothing crowding corners; no forced justification, rivers, widows, orphans, double spaces, or jagged rag; and at most one deliberate rule break.
6. **Evidence:** Does geometry prove the claim? Square marks, centered annotations, centered arrows, matching arrowheads, shared bar grid lines, full-width tables, headers aligned with cells, no wrapped short labels beside unused width, no wasted category column, a declared neutral default audit subset, clear chart labels, nothing repeated without a new reader task?
7. **Restraint:** Can any surface, border, pill, icon, label, color, paragraph, or section be removed without losing meaning, affordance, or rhythm? If so, remove it.
8. **Themes and reflow:** Equivalent hierarchy and contrast in light and dark? No overflow or character-level wrapping? At 390px, does every table, command, and code block scroll inside its own box rather than clip?
9. **Trust and access:** Sound semantics, focus, labels, text alternatives, sources, caveats, and interaction behavior?

Fix the highest-impact systemic defect, render again, and repeat until no known material visual or usability issue remains. Keep this work internal; deliver the artifact, not a score, process diary, or self-critique.

### Accessibility and responsive behavior

Use landmarks, one descriptive `h1`, ordered headings, a skip link, native controls, semantic tables, figures and captions, accessible names, and visible focus. Meet WCAG AA and never rely on color alone. Source order is reading order. Do not conceal page overflow: give grid and flex children `min-width: 0`, and reflow before shrinking. Keep readable type and control sizes. Short comparisons may stack; long ledgers may scroll locally when reordering and simplification cannot preserve lookup. Slides and graphics keep real text in reading order, sufficient contrast for their fixed theme, and a text alternative for every chart.

---

## 11. Reject generated-design reflexes

Do not ship any of these defaults. When you catch one, rewrite the element so it is no longer needed; do not shrink, mute, or restyle it.

- All-caps or tracked eyebrows, kickers, overlines, and decorative numbered section labels.
- Em dashes.
- Decorative gradients, glows, blobs, stripes, textures, glass, ornamental shadows.
- Generic centered hero copy followed by a card grid.
- Repeated metric boxes when one composed relationship would be clearer.
- Badges, pills, or capsules for ordinary metadata, chart annotations, or editorial labels.
- Cards inside cards, or borders used to repair weak hierarchy.
- A dark rounded rectangle around every chart or calculator.
- Icon tiles, oversized icons, mixed icon styles.
- Tiny muted prose, arbitrary font sizes, inconsistent peer values, misaligned baselines.
- Justified body text, rivers, widows, orphans, double spaces after punctuation, or a stair-stepped rag.
- Three or more type families, or two faces of the same classification.
- Hierarchy signaled only by a one-step weight shift (400 to 500) or a size step well under 2x between major levels.
- Text or elements crowding page edges and corners without a deliberate bleed.
- A narrow table floating in a wide section, or a wide table compressed into broken words.
- Decorative or redundant charts, legends that replace direct labels, color without meaning.
- Repeated full-width bars that share no scale or show no visible difference.
- Identical section silhouettes across unrelated reader questions.
- Repeated recommendation, summary, rationale, and conclusion sections saying the same thing.
- Authoring-process narration (how the page was organized, why a representation was chosen).
- Visible theme controls, print-only UI, stock imagery, fake screenshots, decorative brand marks.
- A redrawn or typeset stand-in for the logo, or a product or event name set beside the mark.
- Rounded bars, columns, tracks, or legend swatches.
- Arrowheads that differ in size or shape, sit off their line, or let the stroke show past the tip.
- Invented commands, interface states, dates, labels, or metrics added to fill a visual.
- Hype words, rhetorical questions, rebuttal cadence.
- A report cut into slides: small type, paragraphs, a masthead on every frame, a table the room cannot read.
- A slide whose content is small and floats in the frame with empty bands above and below.
- A headline over a row of equal boxes, repeated slide after slide or section after section.
- A marketing page that reads as a memo, or a document that reads as a campaign.

Do not overcorrect into a sterile anti-design template. Restraint here means precise hierarchy, excellent typography, clear evidence, strong alignment, and deliberate tension, not merely warm off-white, thin rules, and large empty margins.
