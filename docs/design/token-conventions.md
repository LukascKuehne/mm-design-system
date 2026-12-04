# Token conventions

The rules for **changing or adding tokens**: which tier and library a token belongs in, what
it's called, and who decides. For designing *with* the tokens (what to bind, spacing, text
styles), see `design-foundations.md`.

## The two tiers

Each tier aliases the one before it. Both tiers exist in both libraries.

| Tier | Holds | Named by |
|---|---|---|
| **`core`** | Raw values: colour ramps, the layout and typographic scales, font family and weights, radii, border widths, opacity, breakpoints | What it *is*: `core/color/blue/tint40`, `core/scale/layout/base` |
| **`alias`** | What things are for: text, containers, interaction, notification, spacing, radius, borders, font sizes, leading | What it's *for*: `alias/color/interaction/primary/hover/base`, `alias/spacing/container/tertiary/gap` |

- **Components and text styles bind `alias` tokens. Never `core`.** A binding straight to a
  `core` value gets left behind when the system is restyled. Figma won't stop you: `core`
  colours carry every scope and are published, so the rule is ours to keep.
- **Accepted exceptions**, until an alias exists: `core/border/radius/circle` for pills, and
  `core/font/family/*` and `core/font/weight/*` inside text styles.
- **Raw values live only in `core`.** An `alias` token always aliases.

## The two libraries

| Library | Owns | Changes |
|---|---|---|
| **MDS** (`MDS – Tokens`) | The base system shared beyond Metro Markets | **Read-only here.** A missing MDS token is a proposal to the MDS owners, recorded in the CRD |
| **MM** (`MM – Tokens`, collection `mm-core`) | Metro Markets additions and overrides | The designer adds and changes these (§ Who decides) |

**New tokens go into MM.** An MM `alias` may point at an MDS `core` value (most do) or at an MM
`core` value when MDS lacks the raw value.

## Names

`{tier}/{type}/{group}/…/{leaf}`, lowercase, `/`-separated, hyphens inside a word
(`font-size`, `gap-small`).

### Colour

`alias/color/{group}/{role}/{state}/{part}`

`alias/color/interaction/primary/hover/base` · `alias/color/notification/error/stack` ·
`alias/color/text/secondary`

| Part | Values | Means |
|---|---|---|
| **group** | `text`, `container`, `page`, `separator`, `interaction`, `notification`, `navigation`, `focus`; MM: `alert`, `chart`, `overlay-backdrop` | What kind of thing it colours |
| **role** | interaction: `primary`, `secondary`, `tertiary`, `danger`, `form`, `disabled`; notification: `error`, `warning`, `info`, `success`, `offline`, `invalid`; text and container: `base`, `primary`, `secondary`, `tertiary` | Emphasis or meaning |
| **state** | `hover`, `active`, `visited`, `disabled`. Omitted for the default state | Interactive state |
| **part** | `base` (the fill), `stack` (text and icons on it), `border` | Which part of the element |

- **Every `base` has a `stack`** that passes contrast on it. Add one, add both.
- **Names carry no hue.** `primary`, `danger`, `secondary` say what a colour is for. Hues
  (`blue`, `red`) belong only in `core`. `core/color/brand/*` is the one place the brand lives.

### Scales

T-shirt sizes on `core`: `xxxsmall` · `xxsmall` · `xsmall` · `small` · `base` · `medium` ·
`large` · `xlarge` · `xxlarge` …, plus `increment` (1). Colour ramps use `tint{n}` (lighter),
`shade{n}` (darker) and `faded{n}` (desaturated) around `base`.

`alias` spacing is ordinal: `container/{primary|secondary|tertiary|quaternary}/{gap|padding}`,
largest first, and `interaction/{gap|padding}`, with an optional `-{tiny|smaller|small|large|big}` suffix (plain
`gap` and `padding` are 12).

### Known irregulars

Leave these alone unless renaming is the task; never copy them.

- MM `border/radius/medium-large` and `layout/scale/*` lack the `core/` prefix.
- `alias/color/notification/warning/stack` aliases another alias (`alias/color/text/base`).

## Adding a token for a new component

### Which tier and library

Ask in this order. Stop at the first yes.

1. **Does an existing `alias` token already do the job?** Bind it. No new token.
2. **Is it close enough to an existing token that the difference isn't worth a new one?** Bind
   the nearest, and record the compromise in the CRD.
3. **Is it a new purpose that other components could use?** A new MM `alias`, aliasing an
   existing `core` value.
4. **Is the raw value missing?** A new MM `core` value first, then the `alias`. Needs a really
   good reason: stick to the scales.
5. **Does it belong in the base system for everyone?** Propose it to MDS; meanwhile, add it to
   MM so the work isn't blocked, and note that it should move.

There's no component tier. Detail only one component needs is a sign to reuse a broader
`alias`, not to add a component token.

### Who decides

**The designer, for every new or changed MM token.** Claude recommends a tier, library and
name, with the reason from the list above. The designer decides, and the decision goes in the
CRD's Design decisions with its reason. **MDS changes are proposals**: the designer writes them
down, the MDS owners decide.

### Doing it

1. **Name it** by § Names.
2. **Alias it.** Raw values only in `core`.
3. **Scopes**: the narrowest that fits. Copy a sibling's: `GAP` for spacing,
   `CORNER_RADIUS` for radius, `STROKE_FLOAT` for borders, `ALL_FILLS` (+ `STROKE_COLOR` where
   it strokes) for colours, `TEXT_FILL` for text-only.
4. **Description**: one line on what it's for, in the siblings' style.
5. **Code syntax**, Web `var(--mds-{path with / as -})` and iOS `Mds{PathInPascalCase}`, as on
   the existing `core` tokens.
6. **Check contrast** for a `base`/`stack` pair, per `accessibility.md`.
7. **Publish MM – Tokens**, then accept the update in the component file before binding.

### Examples

**Filter chip, selected background → `alias/color/interaction/secondary/base`** (step 1). It
already pairs with `…/secondary/stack`.

**A chip that needs a pill shape → `core/border/radius/circle`** (accepted exception), or a new
MM `alias/radius/pill` if more components want it (step 3).

**A 13/20 compact text size → a new MM `core` font size** only if the 12/16 and 14/20 styles
genuinely don't work (step 4).

## Before you finish

- [ ] The tier and library follow § Which tier, and the CRD records why
- [ ] The name follows § Names, with no hue outside `core`
- [ ] It aliases; any raw value is in `core`
- [ ] A `base` colour has its `stack`, and the pair passes contrast
- [ ] Scopes, description and code syntax are set
- [ ] MM – Tokens is published and the component file has the update
