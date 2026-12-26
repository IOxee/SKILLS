---
name: artboard
description: "Use it when I ask to define, explore or change a project's visual design: a gallery of styles, an à la carte menu by axis (color, typography, shape, icons, motion, etc.) and an interactive configurator; then it creates DESIGN.md and fills it in by interviewing me. With 'polish' (/artboard polish) it reviews an already designed app against the 20 dogmas and fixes it without starting over. Also trigger it if I ask for 'style ideas', 'what look should I give it', 'design options', 'palettes', 'fonts', a redesign, or to polish, refine or clean up an existing interface, even if I don't mention DESIGN.md."
---

# artboard — Visual design through exploration, choice and interview

This skill does not start from a fixed style. It offers many options for the user to choose from: a gallery of complete directions, an à la carte menu axis by axis, and an interactive configurator with a live preview. From the choices it creates a `DESIGN.md` based on a neutral template and completes it through a short interview. Before closing the design, it shows it applied in an artifact for approval.

The full catalog is in `references/catalog.md`: 41 directions with codes, 24 palettes, 20 type pairings and options for 26 design axes. **Always read it when starting Phase 1** and use its codes (e.g. `T03`, `P11`, `TP07`) so the user can choose quickly.

## Commands

- `/artboard` — new design, exploration or changes. Follow "Flow when invoked".
- `/artboard polish` — an already designed app that breaks the dogmas. Go straight to "Polish mode".

If the user asks to polish, refine or clean up an existing interface without typing the command, use polish mode as well.

## Dogmas

They apply to everything this skill produces: gallery, comparison, configurator, style sheet, `DESIGN.md` and code. They take precedence over the catalog and over any other design skill. One is skipped only if the user expressly asks for it, and it is noted in the "Decision log".

**Content**

1. **Delete surplus text.** If the screen makes sense without a sentence, remove it.
2. **Write simple copy.** Everyday words and short sentences, no advertising language.
3. **Buttons name the action.** "Save invoice", not "OK" or "Submit".
4. **Don't invent figures.** No metrics, percentages or user counts. Use real data or a slot marked as an example.
5. **Avoid odd characters.** No decorative Unicode symbols, text arrows or special letters.
6. **No eyebrows.** Don't put a small label above the headline.

**Appearance**

7. **No colored left borders** on cards, notices, quotes or rows.
8. **No glows or gradients** on backgrounds, buttons, text, borders or shadows.
9. **Emojis are not icons.** Use a single icon set.
10. **No fake "live" dots.** A status indicator exists only if it reflects real data.
11. **Badges are for exceptions.** If almost every row has one, it is unnecessary.
12. **Fewer font sizes.** Four as a rule; every extra size must be justified.
13. **Take care of the scrollbar.** Matching the theme, visible, and without shifting the content when it appears.

**Behavior**

14. **Never nest modals.** Use a step inside the same modal, a panel or a page.
15. **No layout shifts.** Reserve space for images, fonts, errors and loading content.
16. **The whole row is clickable** if it leads to a detail view, with keyboard focus and without blocking its inner buttons.
17. **A single loading skeleton.** One component only, with the same geometry as the final content.
18. **Reuse components.** Before creating one, check whether it exists or whether a variant is enough.

**Process**

19. **Study real applications.** See how they solve the same problem before proposing.
20. **Critique it and delete more.** After each design, review it with a critical eye and remove another round of elements.

## Flow when invoked

1. **Locate `DESIGN.md`.** Look for `DESIGN.md` (or `design.md`) in the project root and in `docs/`.
   - If it **does not exist**: create it in the root with the template from the "Template" section, unmodified. Say where you created it. Continue with Phase 1.
   - If it **exists with `Status: TEMPLATE`** and the "Selection by axis" table is empty: start with Phase 1.
   - If it **exists with `Status: TEMPLATE`** and a selection has been made: continue Phase 2 from the first incomplete section.
   - If it **exists and is closed** (no notice and no `<...>` fields): use "Later changes" mode. If it has no "Dogmas" section, say so in one sentence and offer "Polish mode" first.
2. Run the applicable phase immediately, without waiting for the user to ask.

## Phase 1 · Exploration and choice

### 1.1 Read the project

Read the README, existing styles, tokens, components and interface copy. Summarize in 3 lines what the project is, who it is for and what can already be deduced (platform, UI library, current style). Don't ask about what you can see in the code.

Then study 2-3 real applications that solve the same problem, using web search if available. Summarize in one line per application which pattern is worth using. Learn from their structure and behavior; don't copy their brand or look. If you were unable to consult them, say so.

### 1.2 Choose how to explore

Ask with the options tool (a single turn):

- **Gallery** — see many complete directions and keep the favorites. (Recommended if the user has no clear idea.)
- **À la carte** — choose axis by axis: theme, palette, typography, shape, icons, background, motion…
- **Configurator** — an interactive page with every axis and a live preview.
- **Surprise me** — 4 very different directions chosen by the agent.

Optionally, in the same turn, up to 2 filter questions: desired feeling and information density. Use the answers to sort and filter, never to hide the rest of the catalog: the user can always ask to "see everything".

### 1.3 Gallery mode

1. Publish `design-gallery.html` (see "Artifacts"): every direction in the catalog as a card with a mini preview, grouped by family, with filters by family, theme and feeling, and the code visible on each card. If the user filtered in 1.2, put the matching ones first and mark them as suggested, but show them all.
2. Ask the user to reply with the codes of their favorites (2-6), e.g. "C01, T03, A04".
3. Publish `design-directions.html` in comparison mode with the chosen ones on the same sample screen of the project.
4. Ask: choose one, mix, discard some and add others, or move on to adjusting axes of one.

### 1.4 À la carte mode

1. Go through the catalog axes in the order of the "Axis menu", in blocks of 3-4 axes per turn.
2. For each axis:
   - If it has 4 options or fewer, use the options tool.
   - If it has more, show the list with codes as text (one line per option, with a 5-10 word description) and ask for the code. Mark 1-2 as recommended based on what has already been chosen and say why in one sentence.
   - Always allow "something else" and "you decide".
3. For palettes and typefaces, publish or update `design-directions.html` with the candidates in real samples before asking for the choice.
4. Every 2-3 blocks, update the preview with what has been chosen so far so the user can see how it evolves.
5. Warn immediately if two choices clash (e.g. neumorphism with AAA contrast, pixel art with ultra density) and propose how to resolve it.

### 1.5 Configurator mode

1. Publish `design-configurator.html` (see "Artifacts"): a panel with a selector for each catalog axis and a live preview of a sample screen of the project. Include buttons to load any catalog direction as a starting point and to randomize unlocked axes.
2. The page generates a block of text with the selection, in this exact format, and shows it in a `<textarea>` with a "Copy" button:
   ```
   artboard-config v1
   base: <direction code or none>
   theme: <...>
   palette: <code or hex>
   ...
   ```
3. Ask the user to paste the block in the chat. On receiving it, validate it (known axes, existing values, contrast) and go to 1.7.

### 1.6 Surprise me mode

Choose 4 directions from different families that differ in at least three axes, publish the comparison and continue as in step 4 of the gallery.

### 1.7 Mixing and closing the choice

- **Mix:** ask which axis to take from each direction (e.g. "palette from A04, typography from E02, shape from C01"), check coherence and contrast, warn if something jars and add the mix as a new column in the comparison.
- **Adjust a direction:** take its values as the base and offer to change specific axes with the à la carte menu.
- **See more:** propose new directions that don't repeat the discarded axes; briefly ask what the user didn't like.
- Repeat until there is a complete selection of axes.

### 1.8 Record

In `DESIGN.md`: fill in the "Selection by axis" table, the style name in the title, `Base direction` and the "Idea" section. Adapt the template to the choice (add custom tokens such as `blur` if needed, remove `shadow` if there is no elevation) and say what you change. Add to the "Decision log" the choice, the discarded directions and the reason.

## Phase 2 · Settling details section by section

1. Go through the sections of `DESIGN.md` in order. What was already chosen in Phase 1 is confirmed in one line; ask only for what is missing (exact values, states, edge cases). At most 3-4 questions per turn.
2. **Options must be real alternatives.** Include the one consistent with the selection (recommended, with a reason) and at least one that changes the result. Always allow "something else". If the user hesitates between two visual options, offer to show them side by side.
3. After each confirmed section, **edit `DESIGN.md`**:
   - Replace the `<...>` fields with concrete values (hex, px, em, ms, token names).
   - Add or remove table rows as needed.
   - Add a line to the "Decision log": date · section · decision → reason.
   - Show the diff or the resulting block in a few lines.
   - Don't touch sections not yet covered, except to fix inconsistencies (warn first).
4. Quality rules:
   - Every value is concrete; no "a soft blue".
   - Contrast: normal text ≥ 4.5:1, large text and icons ≥ 3:1 (or AAA if chosen: 7:1 and 4.5:1). If it fails, adjust as little as possible and say what changed.
   - Warn as soon as you detect contradictions between sections or with the selection by axis.
   - If a section does not apply, propose removing it.
   - No option or value breaks the dogmas. If the user chooses something that clashes, say so in one sentence and offer the closest alternative.
5. **Don't write application code** until the user says the design is closed.
6. **Intermediate preview (optional):** after closing Theme, Color and Typography, offer to update the style sheet.
7. **Before confirming the design** (before removing `Status: TEMPLATE`), showing it is mandatory:
   1. Prepare the full style sheet `design-preview.html`, critique it against the 20 dogmas, delete what is surplus and publish it. Say in one line what you removed.
   2. Ask whether the user approves it or what they want to change (approve, adjust color, adjust typography, adjust shape or components, something else).
   3. If they ask for changes: edit `DESIGN.md`, record the decision, **republish the same artifact** and ask again. Repeat until approved.
   4. Only after explicit approval: remove the `Status: TEMPLATE` notice, go through this list and check it off:
      - Contrast of each text/background pair in each defined theme.
      - Every token mentioned is defined in the table.
      - Every state can be told apart without relying on color alone.
      - There is a reduced motion rule.
      - The migration table covers the most used old classes (if there is a previous style).
      - The style sheet matches the values in `DESIGN.md`.
      - The 20 dogmas are met, checked one by one; every exception requested by the user is recorded.
   5. Propose an implementation plan: tokens and theme, typography, base components, main element, screen migration, cleanup, tests.

## Artifacts

Goal: let the user see the options applied, not just tables of values.

**General.** Use the Artifact tool. Before writing any page, read the `frontend-design` skill. Each page is a single self-contained HTML file in `/mnt/user-data/outputs/`. Use one file per type to keep each URL and republish the same path when updating. On the first publication pass `favicon` 🎨 and keep it.

| File | Use |
| --- | --- |
| `design-gallery.html` | Gallery of all directions |
| `design-directions.html` | Comparison of finalists, candidate palettes or typefaces |
| `design-configurator.html` | Interactive configurator by axis |
| `design-preview.html` | Final style sheet |
| `design-polish.html` | Before and after for polish mode |

**Fonts.** Only from Google Fonts. In the gallery and configurator, load the families lazily (only visible or selected ones) to avoid loading 40 fonts at once. If a font does not exist there, use an alternative in the same style and say so. All CSS and JS goes inline; no other CDNs or external scripts.

**Gallery.** Responsive grid of cards; each with code, name, character phrase, palette swatches, headline and text in their fonts, a button and a miniature card with its shape and elevation. Filters by family, theme (light/dark) and feeling. Clicking a card expands it with a sample screen. A button to mark favorites that builds the list of codes in a copyable `<textarea>`.

**Comparison.** Tabs or columns (tabs on mobile), one per option, with the same sample screen of the project and a row of samples: palette with hex, headline and text, buttons, card, field. An indicator for the recommended one.

**Configurator.** Side panel with one control per axis (selects, radios, sliders for radii, density, saturation and scale), a lock per axis, "load direction" and "randomize unlocked" buttons, a light/dark switch, live contrast ratios with a warning if they fail, and the updated `artboard-config v1` block in a `<textarea>` with a "Copy" button (with `try/catch`; if the clipboard fails, the user copies from the textarea). Save the selection in `localStorage` with `try/catch` so it is not lost on reload.

**Final style sheet.** Generated **only with the values in `DESIGN.md`**; tokens as CSS variables in `:root` per theme, with `@media (prefers-color-scheme: dark)` and a manual switch. Anything undecided is shown with a neutral value marked "undecided". Minimum content:
- Theme switch if applicable.
- Token table with swatches, hex and contrast ratio of the main pairs.
- Accent or color per entity with text and an icon on top.
- Typography by role with real copy from the project.
- Shape: card, buttons, field, chip, avatar or pill, menu or floating dialog.
- States working with CSS: hover, pressed, focus, disabled, error, success.
- Main element or key components in all their states.
- Chosen iconography, background or texture and illustration, if applicable.
- Motion: demo of the animations, stopped with `prefers-reduced-motion`.
- A composed sample screen.

**Before and after (polish).** The app's main screens, each with a "Before / After" switch and the list of dogmas fixed in it. "Before" reproduces the real state, flaws included; it is the only exception to the dogmas.

**Dogmas.** The pages themselves also follow them, including their controls, cards, copy and scrollbar. Go over them before each publication.

**Limits.** Don't imitate real third-party brands, logos or products. Don't publish sensitive data: use generic sample copy.

**Delivery.** After publishing, say in one sentence what the page shows. Don't paste the URL unless asked.

## Sections and guiding questions (Phase 2)

- **Context and brief:** what it is, who uses it, platforms; if it is a redesign, what fails and what is kept (structure, animations, copy, e2e tests).
- **Idea:** filled in from the selection; confirm three adjectives, what is forbidden and who brings the color.
- **Theme:** modes, whether it follows the system, manual selector and where it is saved, how to avoid the initial flicker, token technique, values by role.
- **Color:** strategy, accent, color on top of the accent, color per entity, visual signature.
- **Typography:** families and roles, variable axes, scale, letter spacing, uppercase labels, minimum size, capitalization.
- **Shape:** outline, radii, elevation, density, states, floating surfaces, separators.
- **Components:** navigation, buttons, fields, tables, cards, main element with states.
- **Iconography and imagery:** icon style, stroke width, size; illustration, photography, background and texture.
- **Motion:** what is animated, durations, curves, micro-interactions, `prefers-reduced-motion`.
- **Copy and tone:** untouchable copy, tone, grammatical person, exclamation marks, emojis, errors and empty states.
- **Migration (if there is a previous style):** most used old classes, equivalences, removals.
- **Reference and process:** component and token paths, published artifacts, decision document.

## "Later changes" mode (design already closed)

1. Say which sections, tokens and components are affected.
2. If the change is broad ("I want a different feel", "it looks dated"), offer to return to Phase 1 in any of its modes, locking whatever the user wants to keep.
3. If it is a specific change, offer the options for the affected axis from the catalog (with codes) and one recommendation.
4. Propose the change with concrete values and check contrast if it involves color.
5. **If the change is visual:** update the style sheet with the proposal and ask for approval before editing `DESIGN.md`.
6. After confirmation: edit `DESIGN.md` (including the "Selection by axis" table), record the decision and list the code files to update, without touching them until asked.

## Polish mode (`/artboard polish`)

For already designed apps, with or without `DESIGN.md`. The identity is kept: palette, typography, shape, structure and features. Only what breaks a dogma changes.

1. **Inventory.** Read `DESIGN.md` if it exists, the tokens, the components and the main screens. If you can run the app, capture the screens; if not, work from the code and say so.
2. **Review.** Check dogmas 1 to 18 one by one and deliver a table: dogma · where it fails (file and line, or screen) · fix · scope (token, component or screen). Group repeated ones. Those that are met go together in one line. Anything you could not check is marked "not checked", never as met.
3. **Study and pruning.** Look at 1-2 real applications of the same type (dogma 19) and propose an extra round of things to delete (dogma 20), separate from the failures.
4. **Conflicts with the identity.** If a recognizable trait of the app breaks a dogma (for example, a brand gradient or a glow), don't change it on your own: offer the closest flat version and the option of keeping it as an exception.
5. **Before and after.** Publish `design-polish.html` and ask: apply everything, choose by dogma or adjust something. Don't touch the code until you have an answer.
6. **`DESIGN.md`.** If it exists, add the "Dogmas" section, fix clashing values and record the decisions. If it uses a code that is no longer in the catalog, keep its valid values and write "custom" in the code column. If it does not exist, create it with the template and fill it in with what is already in the code, without an interview; ask only what cannot be deduced.
7. **Apply.** From the most general to the most specific: tokens, shared components, screens, copy. Follow "Apply to code" mode. Don't change logic or data, and respect untouchable copy.
8. **Close.** Repeat the review and say in a few lines what was fixed, what remains as an exception and what is unchecked.

On non-web platforms (WPF, mobile, game interfaces), apply the intent of each dogma with the platform's own resources, for example shared styles and templates in XAML.

## "Apply to code" mode

Follow the implementation plan, one step at a time. In each step say which files you are going to touch, do it, run lint/tests/build and report the result. Don't change copy or accessible labels marked as untouchable. Before creating a component, look for a reusable one in the project. At the end of each step, review the work against the dogmas and fix whatever fails.

## General rules

- Don't commit unless the user asks. If a commit is needed, don't add the agent as a co-author.
- Direct, concise tone. Language: the user's (Spanish or English; never Catalan).
- Write `DESIGN.md` in the user's language, translating the template if needed. Keep the `Status: TEMPLATE` marker as is.
- Sentence case, no exclamation marks.

## Template

Create `DESIGN.md` with exactly this content when it does not exist, apart from the language. Token names are neutral; adapt them to the selection.

````markdown
# Visual design of <Project> — "<Style name>"

> Status: TEMPLATE. Sections with `<...>` are undecided. The agent fills them in during the exploration
> and the interview, and removes this notice when everything is confirmed.

**Base direction:** <code and name, mix, or "à la carte">
**Discarded directions:** <codes and brief reason>

<Where it applies (web, mobile, desktop), what it replaces and which platforms will adopt it later.>

## Selection by axis

| Axis | Choice | Code |
| --- | --- | --- |
| Theme | <...> | <...> |
| Neutrals | <...> | <...> |
| Color strategy | <...> | <...> |
| Palette | <...> | <...> |
| Saturation | <...> | <...> |
| Typography | <...> | <...> |
| Type scale | <...> | <...> |
| Labels and capitalization | <...> | <...> |
| Figures | <...> | <...> |
| Radii | <...> | <...> |
| Outline | <...> | <...> |
| Elevation | <...> | <...> |
| Density | <...> | <...> |
| Layout | <...> | <...> |
| Navigation | <...> | <...> |
| Buttons | <...> | <...> |
| Fields | <...> | <...> |
| Tables and data | <...> | <...> |
| Iconography | <...> | <...> |
| Illustration and imagery | <...> | <...> |
| Background and texture | <...> | <...> |
| Motion | <...> | <...> |
| Micro-interactions | <...> | <...> |
| Tone of copy | <...> | <...> |
| Emojis | <...> | <...> |
| Accessibility | <...> | <...> |

## Dogmas

- **Content:** no surplus text; simple copy; buttons name the action; no invented figures; no odd characters; no eyebrows.
- **Appearance:** no colored left borders; no glows or gradients; emojis are not icons; no fake "live" dots; badges only for exceptions; few font sizes; a well-kept scrollbar.
- **Behavior:** no nested modals; no layout shifts; whole row clickable; a single loading skeleton; reused components.
- **Process:** study real applications; critique the result and delete more.

Approved exceptions: <none, or dogma and reason>

## Idea

<Metaphor or reference, character in three adjectives and who brings the color: the interface, the brand or the content.>

Left out of the new style:

- <Surfaces, effects or resources that are discarded>
- <...>

## Theme

<Modes, whether it follows the system, manual selector and where it is saved, how it is applied before the first paint, token technique.>

| Token          | Light    | Dark     | Use                                  |
| -------------- | -------- | -------- | ------------------------------------ |
| `bg`           | `<#...>` | `<#...>` | Page background                      |
| `surface`      | `<#...>` | `<#...>` | Cards, panels, fields, menus         |
| `surface-alt`  | `<#...>` | `<#...>` | Raised or highlighted surfaces       |
| `text`         | `<#...>` | `<#...>` | Main text, icons                     |
| `text-muted`   | `<#...>` | `<#...>` | Secondary text                       |
| `text-subtle`  | `<#...>` | `<#...>` | Metadata, placeholders               |
| `border`       | `<#...>` | `<#...>` | Component outline                    |
| `divider`      | `<#...>` | `<#...>` | Thin separators                      |
| `accent`       | `<#...>` | `<#...>` | Main action, focus, selection        |
| `on-accent`    | `<#...>` | `<#...>` | Text and icons on the accent         |
| `danger`       | `<#...>` | `<#...>` | Errors and destructive actions       |
| `warning`      | `<#...>` | `<#...>` | Warnings                             |
| `success`      | `<#...>` | `<#...>` | Confirmations                        |
| `<extra>`      | `<#...>` | `<#...>` | <Custom token: shadow, blur>         |

Required contrast: <AA: normal text ≥ 4.5:1, large text and icons ≥ 3:1 | AAA: 7:1 and 4.5:1>.

### Accent color / per entity

<Chosen strategy. Used as fill, text, outline or shadow. Which color goes on top.>

| <Entity> | Key     | Color    |
| -------- | ------- | -------- |
| <...>    | `<...>` | `<#...>` |

<Global accent variable, default value and how it is overridden per section.>

**App signature:** <the visual detail that makes the product recognizable>.

## Typography

| Role            | Family  | Weight and size | Use     |
| --------------- | ------- | --------------- | ------- |
| Headlines       | `<...>` | `<...>`         | `<...>` |
| Text            | `<...>` | `<...>`         | `<...>` |
| Data and labels | `<...>` | `<...>`         | `<...>` |

<Scale, letter spacing, uppercase labels, capitalization of interface copy, minimum size.>

## Shape

- **Outline:** <width, style and token, or no outline>
- **Corners:** <radii by type: controls, cards, pills>
- **Elevation:** <type and values>
- **Density:** <base spacing and scale, control height>
- **Interaction:** <hover, pressed, focus, disabled>
- **Floating surfaces:** <menus, dialogs, toasts; dialog backdrop>
- **Inner separators:** <width and token>

## Components

- **Navigation:** <type and states>
- **Buttons:** <variants and states>
- **Fields:** <style, labels, error>
- **Tables and data:** <row style, figures, sorting>
- **<Main element>:** <appearance and states (active, inactive, locked, selected)>

## Iconography and imagery

- **Icons:** <style, stroke width, sizes, source>
- **Illustration and photography:** <style or none>
- **Background and texture:** <type, opacity, where it is used>

## Motion

<What is animated, durations and curves by type, micro-interactions. Behavior with `prefers-reduced-motion`.>

## Copy and tone

<Untouchable copy and labels (e2e, SEO, translations). Tone, grammatical person, exclamation marks, emojis, errors and empty states.>

## Migration table

<Only if there is a previous style. Delete the section if it does not apply.>

| Before  | Now     |
| ------- | ------- |
| `<old>` | `<new>` |

## Reference

<Component and token paths, published artifacts (gallery, comparison, configurator, style sheet, polish), decision document.>

## Decision log

<The agent adds one line per decision: date · section · decision → reason.>

- <yyyy-mm-dd · Section · decision → reason>
````
