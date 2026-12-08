---
id: selector-card
name: SelectorCard
version: 0.2.6
format: 2
lifecycle: active
tier: core
composition: composite
category: forms
status:
  requirements: complete
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/qVJqgeYBPUG9eGDASGeV7D/Core-Components?node-id=28783-212
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-08
---

# CRD: SelectorCard

---

# 1 · Requirements

## Purpose

A selectable card for choices that need more than a label: a description, a price, an image.
Shoppers compare the options in place and pick one or several, such as delivery or payment
options.

## Scope

**In scope:** single choice (radio) and multiple choice (checkbox) cards, used in a
SelectorCardGroup or on their own.

**Out of scope:**

- Short options with a label only → Radio or Checkbox
- An on/off setting that applies at once → Toggle
- Asking one question across several cards → SelectorCardGroup

## Anatomy

- **Card**: the selectable container
- **Control**: a radio or a checkbox, which can be visually hidden
- **Leading media** (optional): an icon, a logo or a product image
- **Title**
- **Title icon** (optional): directly after the title; a decorative icon, or a clickable info
  icon
- **Label** (optional): a secondary line under the title
- **Title media** (optional): a slot right after the title and label, as one block, centred
  vertically in the row; an icon, a logo or a small badge
- **Meta** (optional): short text in the title row, such as a price
- **Trailing media** (optional): a badge
- **Info button** (optional): at the end of the row; opens more details
- **Add-on** (optional): short extra content under the title row that belongs to the option,
  such as a delivery date
- **Expanded content** (optional): a larger section below the card's main row, such as a form
- **Error message** (optional)
- **Focus ring**

## Functional requirements

* F1: A card's control is a radio or a checkbox.
* F2: Activating anywhere on the card, except the info button or a clickable title icon,
  activates its control.
* F3: A card has one of two layouts: card, standing alone with its own border, or list, joined
  to its neighbours by shared dividers.
* F4: A condensed card has less padding and smaller text than the default density.
* F5: Expanded content shows when the consumer turns it on, whether or not the card is selected.
* F6: Leading media holds an icon, a logo or a product image.
* F7: Trailing media holds a badge.
* F8: A disabled card can't be selected.
* F9: A card in error shows the error border; the error message shows only when the consumer
  sets one.
* F10: The control can be visually hidden; the card then shows selection through its border and
  fill only.
* F11: In a disabled card, icons in leading and trailing media take the same colour as the
  disabled title and label.
* F12: The info button and a clickable title icon open a drawer or modal; they never change the
  selection.
* F13: A card has at most one interactive element besides its control: the info button or a
  clickable title icon.
* F14: The title icon sits directly after the title.
* F15: Title media follows the title and label as one block, centred vertically in the row, until
  space runs out (B2).
* F16: Title media holds only non-interactive content.

## States

* S1: Default.
* S2: Hover.
* S3: Selected.
* S4: Selected-hover.
* S5: Disabled.
* S6: Error.
* S7: Focus, on top of any other state.

## Behaviour

* B1: When space runs out, the title and label wrap onto more lines; they never truncate.
* B2: When space runs out, title media and trailing media move below the title and label.
* B3: The control, meta and info button stay on the first line, aligned with the title, at every
  width.

## Content

* C1: The error message has no default text; the consumer sets it.

## Accessibility

* A1: The card's accessible name is the title.
* A2: The card's accessible description is the label followed by the meta.
* A3: The error message follows the label and meta in the card's accessible description.
* A4: Showing or hiding expanded content doesn't move focus.
* A5: A card with a hidden control is still announced as a radio or a checkbox, with its checked
  state.
* A6: The info button or clickable title icon is its own focusable control, after the card's
  control in focus order.
* A7: The info button or clickable title icon has the accessible name "More about" followed by
  the title.
* A8: A decorative title icon is hidden from screen readers; a title icon that carries meaning
  has a text alternative, read with the title.

## Integration

**Composition rules:**

* I1: The control uses the Radio or Checkbox component.
* I2: Trailing media uses the Badge component.

* I3: The info button and a clickable title icon use the Icon Button component.

**Children:** Radio, Checkbox, Badge, Icon Button (no CRDs yet)

**Used in:** SelectorCardGroup; on its own

## Ruled out

- Any other interactive content inside a card (links, steppers, toggles): it competes with the
  card's own click target and breaks the radio or checkbox semantics.
- A toggle (switch) control: a switch applies at once, while a selection card is a choice
  submitted with its form. On/off settings use Toggle.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Add an MM token for the focus ring's corner radius | Designer | Before build | Open |
| Without a visible control, hover and selected+hover look almost the same. Does selection need a stronger cue? | Designer | Before build | Open |

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| state | Variant | default | default, hover, selected, selected+hover, disabled, error | |
| variant | Variant | card | card, list | |
| isCondensed | Variant | false | false, true | |
| hasFocus | Boolean | false | | Figma-only: shows the focus ring for specs |
| hasExpandedContent | Boolean | false | | |
| Expanded content slot | Slot | | | |
| hasError | Boolean | true | | Has an effect in the error state only |
| Error | Text | Error message | | |
| control (content part) | Variant | radio | radio, checkbox | |
| textSize (content part) | Variant | large | large, small | |
| hasControl (content part) | Boolean | true | | Off hides the control visually; the card still selects (F10) |
| Title, Label, Meta (content part) | Text | | | |
| hasLabel, hasMeta (content part) | Boolean | | | |
| hasLeadingMedia, Leading Media slot (content part) | Boolean, Slot | | | |
| hasTrailingMedia, Trailing Media slot (content part) | Boolean, Slot | | | |
| hasAddon, Addon slot (content part) | Boolean, Slot | | | |
| hasTitleIcon, Title icon (content part) | Boolean, Instance swap | false | Ohmnicons icons | The decorative title icon |
| hasTitleInfoButton (content part) | Boolean | false | | The clickable title icon: always the Info icon (F12, A6, A7). Never with hasInfoButton (F13) |
| hasInfoButton (content part) | Boolean | false | | Never with a clickable title icon (F13) |
| hasTitleMedia, Title media slot (content part) | Boolean, Slot | false | | Non-interactive content only (F16) |
| width (content part) | Variant | regular | regular, narrow | Figma-only: don't build. Narrow shows B1–B3; pick it whenever the content doesn't fit |

## Design decisions

* 2026-12-08: When space runs out, text wraps and media moves below it (B1–B3), while the
  control, price and info button keep their place: the option stays readable and comparable at
  320px and 400% zoom.
* 2026-12-08: Title media sits with the title and label (F15), not at the end of the row like
  trailing media: some details belong next to the option's name.
* 2026-12-08: Extra details are offered three ways: a link in the group header, text in the
  add-on, or an info button (F12, F13). Each fits a different amount and kind of detail.
* 2026-12-08: The title icon can be decorative or clickable: product teams asked for both.
* 2026-12-08: A clickable title icon is always the Info icon: one icon means "more details"
  everywhere.
* 2026-12-08: At most one interactive element besides the control (F13): click targets and tab
  order stay predictable.
* 2026-12-08: The control can be hidden (F10): some option tiles read cleaner without a visible
  radio or checkbox; selection stays visible through the card's border and fill.
* 2026-12-04: Disabled cards use the MM disabled background, not a striped image: a token can
  restyle it.
* 2026-12-04: The focus ring's corner radius keeps a raw-value binding until an MM token exists.
* 2026-12-04: Expanded content is consumer-controlled (F5), not tied to selection: some content
  helps shoppers decide before they choose.
* 2026-12-04: Both the card and its group can show an error message: standalone cards need one.
* 2026-12-04: Radio cards may stand alone, outside a SelectorCardGroup: some layouts place
  cards apart.
* 2026-12-04: Unavailable options stay visible and disabled when shoppers need to know they
  exist; options that never apply are hidden.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

- For choices that need more than a label: a description, a price or an image.

**When not to use:**

- For short options with only a label: use Radio or Checkbox.
- For an on/off setting that applies at once: use Toggle.

**Patterns:**

- **Details for a whole group:** put a link in the SelectorCardGroup header that opens one drawer
  explaining every option.
- **Short details for one option:** write them in the add-on; no modal needed.
- **Longer details for one option:** use the info button, or a clickable title icon, to open a
  drawer or modal.

**Content:**

- A disabled card's label says why it's unavailable, such as "Not available for bulky items".
- Meta holds a price, a price difference such as "+€2,00", or other short text.

## Gotchas

- Radio cards placed apart, outside a SelectorCardGroup, still need grouping in code, or several
  can be selected at once.

---
