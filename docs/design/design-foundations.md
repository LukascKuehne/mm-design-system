# Design foundations

The facts `ds-design-component` and the CRD skills rely on. The skills carry the workflows.

- **Part 1, Your system** describes the Metro Markets Figma setup: the MDS and MM token
  libraries, the Ohmnicons icon library and the component file. Read from the files on
  2026-12-04. When a library changes, change this too.
- **Part 2, Working in Figma** is general Figma and Figma API knowledge for any system. Keep it,
  and add to it.

Rules for **changing or adding tokens** (tiers, naming, who decides) live in config § Paths →
`token_conventions`. Team facts (people, repo, page conventions) live in
`.claude/design-system.config.md`.

---

# Part 1 · Your system

## Files

Four files. Tokens and icons live in published libraries; the component file consumes them.

| Role | File | Key | Holds |
|---|---|---|---|
| base tokens | MDS – Tokens | `CT41nh52bJY4AHGLrjpJuh` | Collection `MDS`: 218 variables, `core` and `alias` |
| MM tokens | MM – Tokens | `JyLb528MGZVnMxvKdj0Guk` | Collection `mm-core`: 36 variables extending MDS for Metro Markets |
| icons | Ohmnicons | `Kpx6DYKKlJkrUsMYZfq51j` | Page MM Icons: 434 icon sets |
| component library | config § Figma → `component_library` | | The components, text styles and effect styles |

**Every token is remote in the component file.** It binds library variables, so a new or
changed token is only visible there after its library is published (Part 2 § Publish gates).
MDS is read-only for this repo; MM – Tokens is the designer's to change (`token_conventions`
§ Who decides).

The component file holds two local collections of its own: `Chat / Breakpoints` (2 variables,
Desktop and Mobile) and an empty `Local Aliases`. Components don't bind either.

## Token tiers

**`core` → `alias`**, by aliasing, in both libraries. Components and text styles bind **`alias`**.
What belongs in each tier: `token_conventions` § The two tiers.

The libraries cross-reference: MM `alias` tokens point at MDS `core` and at MM's own `core`, and
one MDS token points into MM (`alias/radius/interaction` → MM `border/radius/medium-large`).

There's no component tier. Component-specific detail is a gap to raise, not something to invent
(`token_conventions` § Adding a token).

## Mode axes

None. `MDS` has one mode (`Tokens`), `mm-core` one (`Mode 1`). No theme, brand or breakpoint
modes: there's no dark theme to check. Breakpoints are plain values (§ Layout).

## Naming

Lowercase, `/`-separated, starting with the tier: `core/color/blue/base`,
`alias/color/interaction/primary/hover/base`. The patterns: `token_conventions` § Names. Two MM
tokens break the pattern (`border/radius/medium-large`, `layout/scale/*`, no `core/` prefix).
Deprecated tokens follow config § Tokens → `deprecated_name`.

## Colour

The `alias` colour groups (MDS unless marked):

| Group | Tokens | Use |
|---|---|---|
| `text` | `base`, `secondary`, `tertiary`, `title/base`, `title/secondary`, `title/inverted`; MM: `secondary/inverted` | Text and icons |
| `container` | `primary` (white), `secondary` (blue tint), `tertiary` (grey tint) | Component and card backgrounds |
| `page` | `base` | The page itself |
| `separator` | `text`, `border/normal`, `border/soft`, `border/strong` | Dividers and outlines |
| `interaction` | `primary`, `secondary`, `tertiary`, `danger`, `form`, `disabled`, `group`; MM: `link/disabled`, `form/disabled`, `disabled/base`, flat `secondary` and `tertiary` | Anything clickable |
| `notification` | `error`, `warning`, `info`, `success`, `offline`, `invalid` | Messages and status |
| `navigation` | `primary`, `secondary` | Header and nav bars |
| `focus` | one token (blue tint) | The focus ring stroke |
| MM `alert` | `info`, `warning`, `success`, `error` | Alert backgrounds |
| MM `chart` | `categorical/1`–`4` | Data visualisation |
| MM `overlay-backdrop` | one token | Scrims behind dialogs |

**`base` and `stack`.** An interaction or notification token comes in pairs: `base` is the
fill, `stack` is what sits on it (text and icon). `interaction/primary/base` is the blue
button, `interaction/primary/stack` its white label. States nest inside: `…/hover/base`,
`…/active/stack`, `…/visited/…`.

## Text styles

In the component file, local, every one bound to MDS variables (family, weight, size, leading).

| Group | Styles | Size / line height |
|---|---|---|
| `Title/Decorative` | `Intro strong`, `Intro`, `Intro small`, `Display` | Display 32/40 |
| `Title` | `Title 1`–`Title 6` | 32/40 … 18/24 (Title 3) … 12/16 (Title 6) |
| `Text/{large\|base\|small\|x-small}` | `regular`, `strong`, `link`, `strong link`, `description`, `description strong`, `description link`, `description link strong` | large 18/24 · base 16/24 · small 14/20 · x-small 12/16 |

- One family, **Lato**, `core/font/family/base`; two weights, `Regular` and `Bold`
  (`core/font/weight/*`). **Never pick a font by hand.**
- `link` styles underline. `description` styles are the secondary-text variants.
- No uppercase or monospace styles.
- One style name is malformed: `Text/large/description linkleading text`.

## Spacing

**Two alias scales, both on `core/scale/layout`**: `container` for layout inside surfaces,
`interaction` for controls. Gap and padding are separate tokens with the same values.

| `core/scale/layout` | px | `alias/spacing/container` | `alias/spacing/interaction` |
|---|---|---|---|
| `xxxsmall` | 2 | | `gap-tiny`, `padding-tiny` |
| `xxsmall` | 4 | `quaternary/gap`, `quaternary/padding` | `gap-smaller`, `padding-smaller` |
| `xsmall` | 8 | `tertiary/gap`, `tertiary/padding` | `gap-small`, `padding-small` |
| `small` | 12 | `secondary/gap` | `gap`, `padding` |
| `base` | 16 | `primary/gap`, `secondary/padding` | `gap-large`, `padding-large` |
| `medium` | 20 | | `gap-big`, `padding-big` |
| `large` | 24 | `primary/padding` | |
| `xlarge`, `xxlarge` | 32, 48 | | |

MM adds `alias/layout/page-margin/{base|medium}` (16, 24) and `layout/scale/s-xsmall` (10),
`x-xxlarge` (40).

**Other numbers:**

| Kind | Bind | Values |
|---|---|---|
| Radius | `alias/radius/*` | `container/primary` 4, `container/secondary` 4, `container/tertiary` 2, `interaction` 6 (MM), `rounded` 16 |
| Border width | `alias/border/*` | `separator`, `focus`, `interaction/base`, `navigation/base` 1 · `interaction/active`, `interaction/form`, `notification` 2 · `navigation/active` 4 |
| Font size | `alias/font-size/{text\|title}/*` | text 12–18, title 12–64 |
| Line height | `alias/leading/*` | 16–40 |
| Opacity | `core/opacity/*` | `transparent` 0 · `barely` 10 · `translucent` 20 · `semi` 40 · `frosted` 60 · `opaque` 100 |

**No alias for a pill.** A fully rounded shape binds `core/border/radius/circle` (50) directly:
the one accepted `core` binding, until an alias exists.

## Layout

MM breakpoints, `core/layout/breakpoint/*`: `xsmall` 320 · `small` 375 · `medium` 768 · `large`
1024 · `xlarge` 1440 · `xxlarge` 1920. Page max width `alias/layout/max-width` (1440).

## Effects and icons

- **Effect styles**, local in the component file, applied as styles, never rebuilt by hand.
  None bind a colour variable: all are black at a fixed alpha.
  - Drop shadows: `Shadow-small`, `Shadow-Medium`, `Shadow-large`, `Shadow-xx-large`, each but
    the last with a `-hover` twin one step stronger.
  - `Inner-shadow-small`, `Inner-shadow-medium`.
  - No focus ring style: focus is a stroke in `alias/color/focus`, width `alias/border/focus`.
- **Icons** come from Ohmnicons as `icon / {Name}` component sets, with a `Size` variant:
  `small` 16 · `base` 24 · `medium` 32 · `bigger` 48 · `large` 80. Pick the size by variant,
  don't resize. Masters (`_icon-Master / {Name}`) are internal: never instance them.

## System rules

Each rule, and the question it raises for every new component.

- **Single brand, single theme.** Nothing varies by brand or mode.
- **Interactive states live in variants**, coloured by the `interaction/*` state tokens
  (`hover`, `active`, `visited`, `disabled`). *Which states does this component have, and does
  each one have its `base` and `stack` token?*
- **Contrast passes** in the one mode (config § Accessibility).

## Design conventions

- **Text fits its container** in every variant, at the longest realistic content. It wraps or
  truncates; it never spills out.
- **Nested corners**: an inner corner's radius is the outer radius minus the padding between
  them, taken to the nearest radius token. At zero or less, the inner corner is square.
- **Icon and label rows centre on the cross axis.**
- **Interactive targets are at least 24×24** (`docs/design/accessibility.md`).

## About the designer

- **Role:** product designer with some design system experience. Explain workflow terms, not
  design basics.
- **Platforms:** web, desktop and mobile web. One responsive component; check it across the MM
  breakpoints (§ Layout).
- **First component:** Filter Chip, in the Chips page of the component file.
- **Challenge style:** direct and brisk. Short questions, a clear recommendation, push back on
  weak reasoning, and still ask for reasons.

---

# Part 2 · Working in Figma

## Before you finish a layout

The three failures that break layouts most often. Details are in § Working in Figma via MCP.

1. **Text sizing.** A new text node grows sideways forever. Inside a container, set it to fill
   the width and grow in height, or truncate it if it's a single-line label.
2. **Order of operations.** Append a node to its auto-layout parent before setting it to fill or
   hug.
3. **Look at it.** Screenshot every variant and doc frame (`get_screenshot`). Reading node state
   misses text spilling out, overlaps, clipped content and uneven padding.

## Finding tokens

**Use `search_design_system` against the published library.** The Plugin API
(`getLocalVariablesAsync`, `getVariableByIdAsync`) only sees variables already imported into the
current file. It can't see unpublished or unused library tokens, so it reports a token as missing
when it merely hasn't been imported.

**Don't use an exported token JSON to decide what exists.** It's generated downstream for code,
lags until the library is republished and re-exported, and may be keyed on code syntax rather than
the variable name. For design work, the published library is the authority.

**Reading a resolved value:** `variable.resolveForConsumer(node)`. `valuesByMode` returns the
alias, not a number.

## Publish gates

**Consumers only see PUBLISHED values.** After editing tokens, the source library must be
published before a downstream file's imports, bindings or demos reflect the change.
`importVariableByKeyAsync` fails outright on an unpublished variable, and "not found" almost always
means needs-publish, not wrong key. Each tier is its own gate: publish them in aliasing order.

Only config § Roles → `publisher` publishes. **Pause and ask at every gate.**

## Building layouts

These apply to everything built in Figma.

- **Auto-layout everywhere.** Pages, screens and components are built from auto-layout frames.
  Absolute positioning is rare and deliberate: a badge pinned to a corner, an overlay.
- **Never use a spacer frame**: no empty frame with `layoutGrow = 1`, and no fixed-size empty
  frame to push things apart. A spacer leaks into every instance and into dev handoff, needs
  maintaining across variants, and hides the layout intent. Use the real mechanism:
  `primaryAxisAlignItems`, `FILL` on an element that genuinely fills, absolute positioning with
  constraints, padding, or moving a visibility binding. If no clean mechanism exists, say so and
  ask.
- **Clip content only where it's genuinely needed**: a screen root, a scroll viewport, a frame
  whose content really overflows, or a rounded frame with full-bleed children. Elsewhere, clipping
  hides overflow rather than fixing it: the content is still there, still wrong, still in the
  accessibility tree. It also cuts shadows.
- **Never fake an edge-docked panel with uniform padding.** A side panel or bar that docks to an
  edge is its own frame in the layout, not content pushed inward by padding on the root.
- **Strip the defaults on every frame you create.** `figma.createFrame()` and
  `figma.createAutoLayout()` ship a solid white fill and clip content on. Set `frame.fills = []`
  and `frame.clipsContent = false` immediately. A frame keeps a fill only when it's bound to a
  token.
- **Every gap, padding and size binds to a token**, never a hardcoded number (§ Spacing).

## Working in Figma via MCP

Facts only. Procedures (which keys, what order, how to recover) belong in the skills.

**Any claim here about what the Figma API cannot do is a dated observation about someone else's
product.** Write the date, and re-test before trusting it.

### Reads and writes

- **A rejected or interrupted `use_figma` write may already have landed.** A call reported
  "rejected by user" had in fact fully run (2026-09-25). Re-read the file state before re-running
  anything, say what actually landed, and guard mutations with a verify-it-exists check so a
  re-run fails safely.
- **A script is transactional.** One thrown error rolls back everything, so put read-back
  reporting in a separate call.
- **Reads straight after a mutation are stale within the same script.** `defaultVariant` still
  reported the old variant right after a reorder; a fresh call showed the truth. Verify read-back
  in a separate call, not just on error. *(2026-09-09)*
- **`get_metadata`'s page list includes only LOADED pages**, without saying it's partial. It
  reported 2 pages in a 63-page file. `figma.root.children` inside `use_figma` returns them all,
  and child counts on an unloaded page also read low: load the page before trusting a count.
  *(Re-test: on 2026-11-25, called without a node id, it listed all 10 pages of the starter file.)*
- **`importComponentSetByKeyAsync` returns the PUBLISHED mirror, not the editable node.** The same
  set exists twice: a local node on its page (`remote: false`, writable) and a library mirror
  (`remote: true`, no parent, read-only) sharing one key. Read published state from the mirror;
  write to the local node, and **check `.remote` before any mutation**. *(2026-09-09)*

### Variables and paints

- **Bind paint colour with `setBoundVariableForPaint`.** `setBoundVariable` doesn't work for
  paints.
- **Imported-but-unused variables get pruned between scripts.** Import and bind in the same
  script, and null-check before binding.
- **A paint binding can die silently between scripts.** The binding stays (`boundVariables`
  shows the alias, `resolveForConsumer` returns the right value) but the paint renders nothing.
  **The tell: `paint.color` reads `{r:1,g:1,b:1}` instead of the resolved colour.** At risk:
  variables not already used elsewhere in the file. Re-assigning the fill or stroke does not fix
  it; **create the node fresh in the script that imports the variable**, or clone a good node.
  Verify by rendering (`get_screenshot`), not by reading state: `absoluteRenderBounds` and an
  in-script `node.screenshot()` both missed it. *(2026-09)*
- **Effects bound through an effect style show the style's internal variables** in
  `effects.boundVariables`, which can look like a forbidden lower-tier binding. **Read
  `node.effectStyleId` before judging an effect.**

### Text

- **New text nodes grow sideways forever.** `figma.createText()` defaults to `textAutoResize =
  'WIDTH_AND_HEIGHT'`, so in a fixed or fill container the text runs out of it. Set
  `layoutSizingHorizontal = 'FILL'` and `textAutoResize = 'HEIGHT'` so it wraps. A single-line
  label in a fixed-size component: `textTruncation = 'ENDING'` and `maxLines = 1`.
- **Load the font before writing text.** `loadFontAsync` the node's font before setting
  `characters` or any font property, or it throws.
- **Apply the text style; never reproduce it by hand.** Hand-matched text has no style binding,
  so it goes stale silently.
- **`setTextStyleIdAsync()` changes the node's resolved font.** Before writing any
  font-dependent property afterwards (restoring `textDecoration`, say), `loadFontAsync` the NEW
  font, or it throws `Cannot write to node with unloaded font`.
- **A hugging text node with `maxWidth` wraps, but the box stays at `maxWidth`.** Whatever follows
  it in the row (a required-field asterisk, say) pins to the end of the box, not to the last word.
  *(2026-10)*
- **Switching modes or editing instance text can need fonts you haven't loaded.** On an
  "unloaded font" error, parse the family and style from the message, load it and retry.

### Component sets and auto-layout

- **Sizing modes need the parent first.** `layoutSizingHorizontal` or `layoutSizingVertical =
  'FILL'` throws on a node that isn't yet a child of an auto-layout frame, and `'HUG'` works only
  on auto-layout frames and text. Append, then set sizing.
- **A set's default variant comes from canvas POSITION, not child order.** The default is
  whichever variant sits top-left. *(2026-09-09)*
- **Sets can be `GRID` auto-layout**, where `x`/`y` are computed and can't be written. Place with
  `child.setGridChildPosition(row, col)`, called on each child, not on the set. The readable anchors are `gridRowAnchorIndex` and
  `gridColumnAnchorIndex`; **`gridRowStart` / `gridColumnStart` throw on read**. The setter
  throws on an occupied cell, so swapping cells in a full grid needs `gridColumnCount` (or
  `gridRowCount`) raised temporarily to park in. *(2026-09-09)*
- **Grid children ignore the cell.** Auto-layout children dropped into a GRID frame hug, and
  `FILL` is rejected. Pin the tracks to fixed sizes and resize the child to the cell.
  *(2026-09-16)*
- **Variants of mixed sizes need uniform FIXED tracks.** With HUG or flex tracks, the grid sizes
  each track to its biggest variant and moves the others as they change. Set every
  `gridColumnSizes` and `gridRowSizes` entry to FIXED, sized to the largest variant.
  *(2026-10)*
- **`resize()` on a FILL or HUG child silently flips it to FIXED.** Restore the sizing mode
  after resizing.
- **`layoutSizingHorizontal` reads FIXED on a hidden node**, even straight after setting it to
  FILL, and the setting may not stick. Set `layoutAlign = 'STRETCH'` while the node is visible,
  then hide it. *(2026-10)*
- **`rescale()` scales text with the artwork**, so it shrinks type too. Prefer `resize()` on
  auto-layout instances; keep `rescale()` for things that must stay proportional.
- **`SPACE_BETWEEN` centres a lone child.** When a boolean prop hides a child, Figma drops it
  from the *instance's* children entirely, so a two-child `SPACE_BETWEEN` row becomes one child,
  centred. The library variant looks fine because the child is visible there. **Fix: bind the
  visibility to the artwork *inside* a fixed-size wrapper**, so the wrapper always holds its
  place. Clear an existing binding with `componentPropertyReferences = {}`; `null` throws.
  *(2026-08-28)*
- **`resize()` doesn't refit a GRID set.** After converting a set to GRID or placing children, the
  frame keeps its old size and squeezes flex tracks. Set `gridColumnSizes` and `gridRowSizes` to
  HUG (FIXED when variants differ in size, above), then `resize()` explicitly to padding×2 + Σ track sizes + gaps.
- **GRID stretches variants to the row height.** Set every variant's `layoutSizingVertical =
  'HUG'` after converting, and again after any `resize()`. Rows beyond `gridRowCount` collapse to
  zero height, so the set must hug its height.
- **Auto-flow grids.** Some GRID sets have `gridAutoTracks = 'ROWS'` (missing from the bundled
  typings, so probe the live node). Symptoms: setting `gridRowCount` throws "cannot set … while
  GridAutoTracks is set", and `setGridChildPosition` throws "automatically positioned items — use
  parent.insertChild()". `gridAutoTracks = 'NONE'` unlocks the counts, but items may stay
  auto-positioned; then cell = layer index, row-major. Set `gridColumnCount` first, sort the
  children into row-major order, and `insertChild(i, child)`.
- **Variant option order can be fixed by renaming.** `editComponentProperty` rejects
  `variantOptions`, and reordering children doesn't change the picker, but renaming each value away
  and back, in the order you want, does. *(2026-10)*
- **Grid geometry keeps reflowing between scripts** after big variant additions, so geometry read
  in the script that added variants is stale. Position labels around a set in a fresh script, and
  verify them in another. Screenshot the bottom of the set, not just the top.
- **A single override on a nested node can't be reset by script.** `resetOverrides()` exists
  only on instances and strips *all* their overrides. Writing the main component's value back
  doesn't clear the override flag and can bake in different behaviour (an auto gap becomes a
  literal `0`). Set what renders correctly, then hand the person the one-click fix: right-click
  the layer → **Reset changes**. *(2026-08-28)*
- **`resetOverrides()` misses some overrides**: values set with `setProperties`, and content
  inside a nested instance's own slot. Set those back to their defaults explicitly. *(2026-10)*
- **Renaming a main component doesn't rename its instances' layers**, or nested instances' names.
  They keep the old name until a script renames them. *(2026-10)*

### Cloning and swapping

- **Cloning a variant within a set strips all `componentPropertyReferences`**: text `characters`,
  `visible` and `mainComponent` swap refs, silently. The set-level property definitions survive, so
  the damage is invisible until a consumer selects the new variant and the props vanish from the
  panel. After every clone batch, copy refs from the source variant by layer path or name (merge
  only what's missing: `{...want, ...current}`), then check ref-count parity per variant. Cloning a
  standalone COMPONENT, or a whole set, preserves refs.
- **Cloning a variant within a set degrades its SLOT nodes to plain FRAMEs** and strips
  `slotContentId` and `visible` refs. Cloning a standalone COMPONENT keeps slots, and
  `combineAsVariants` re-homes the slot property onto the new set. **Recovery:** set
  `componentPropertyReferences = { visible, slotContentId }` on the degraded frame using the set's
  *existing* slot property ids, and Figma re-promotes it to a SLOT. It still reads FRAME in the same
  script; verify in a fresh call. If the slot property doesn't exist on the set yet, one manual
  Convert-to-slot creates it.
- **Cloning within a set copies Dev Mode annotations.** Strip them from the clones so an annotation
  stays on one variant.
- **`swapComponent` keeps instance overrides.** Stale override bindings (old fills, effects) sit on
  top of the new main component and keep the old look. Call `resetOverrides()` after a swap where
  the target's own design should win, then reapply deliberate overrides.
- **Text with per-range fills** (`boundVariables.textRangeFills`): assigning `node.fills` doesn't
  clear the range binding. Load the fonts, then `setRangeFills(0, characters.length, [paint])`.
- **`setBoundVariableForPaint(paint, 'color', null)` silently unbinds** when a pruned variable
  resolves to null: a raw fill, no error. Null-check every resolved variable and throw if missing.

### Slots

- **SLOT properties can't be set with `setProperties`.** It throws `Slot component property
  values cannot be edited`. The slot is a real child node (`type: 'SLOT'`) that accepts
  `appendChild`: add content structurally. *(2026-09-16)*
- **A variant change on one slot child can invalidate sibling node references** for the rest of
  the script, even with fresh lookups. Configure instances before appending them, or split the
  work across calls.
- **A hidden child disappears from an instance's `.children`.** Never iterate by a captured
  index; re-query after each mutation.
- **`FILL` on slot children must be set in a later call** than the slot surgery.

### Annotations and descriptions

- **Annotations are writable via MCP**: `node.annotations = [{ labelMarkdown }]` *(2026-09-09)*.
  They surface in **Dev Mode**, so they're for developers and dev agents.
- **Notes a designer needs** at insert time go in the component set description instead. It's
  also how a note reaches a dev agent: `get_design_context` returns the description (and dev
  resource links, below), not Dev Mode annotations.
- **An agent can't post Figma comments.** Draft the comment, with the node link, for a person to
  paste. *(2026-10)*
- **Dev resource links can't be written by an agent.** `use_figma` blocks them both ways, so a
  person adds them. An agent reads them via `get_design_context` on a variant, under
  **Documentation**; nested components' links don't come through. *(2026-10-06)*

### Motion

- **A keyframe's easing controls the segment going *into* it**, so the first keyframe's easing is
  never used. Each animation goes on an instance in its own top-level motion frame,
  never on the set (`ds-design-component` → `documentation-frames.md` § Motion frames). *(2026-10)*

## Where to go next

| Task | Skill |
|---|---|
| Setting up the kit, or checking the setup | `ds-setup` |
| Writing a CRD | `ds-crd-write` |
| Reviewing a CRD, or its Figma page against it | `ds-crd-review` |
| Updating a CRD after design or build | `ds-crd-update` |
| Designing or extending a component in Figma | `ds-design-component` |
| Tightening the prose of a doc | `ds-simplify-prose` |

Adding or changing a token: `token_conventions`.
