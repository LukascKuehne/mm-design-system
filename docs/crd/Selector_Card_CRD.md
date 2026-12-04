---
id: selector-card
name: SelectorCard
version: 0.1.0
format: 2
lifecycle: requested
tier: core
composition: composite
category: forms
status:
  requirements: in_progress
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/qVJqgeYBPUG9eGDASGeV7D/Core-Components?node-id=28783-212
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-04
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
SelectorCardGroup or, for a checkbox, on their own.

**Out of scope:**

- Short options with a label only → Radio or Checkbox
- An on/off setting that applies at once → Toggle
- Asking one question across several cards → SelectorCardGroup

## Anatomy

- **Card**: the selectable container
- **Control**: a radio or a checkbox
- **Leading media** (optional): an icon, a logo or a product image
- **Title**
- **Label** (optional): a secondary line under the title
- **Meta** (optional): short text in the title row, such as a price
- **Trailing media** (optional): a badge
- **Add-on** (optional): extra content below the title row
- **Expanded content** (optional): content below the card's main row
- **Error message** (optional)
- **Focus ring**

## Functional requirements

* F1: A card's control is a radio or a checkbox.
* [open] F2: Activating anywhere on the card activates its control.
* F3: A card has one of two layouts: card, standing alone with its own border, or list, joined
  to its neighbours by shared dividers.
* F4: A condensed card has less padding and smaller text than the default density.
* F5: Expanded content shows when the consumer turns it on, whether or not the card is selected.
* F6: Leading media holds an icon, a logo or a product image.
* F7: Trailing media holds a badge.
* F8: A disabled card can't be selected.
* F9: A card in error shows the error border; the error message shows only when the consumer
  sets one.

## States

* S1: Default.
* S2: Hover.
* S3: Selected.
* S4: Selected-hover.
* S5: Disabled.
* S6: Error.
* S7: Focus, on top of any other state.

## Behaviour

## Content

* C1: The error message has no default text; the consumer sets it.

## Accessibility

* [open] A1: The card's accessible name is the title.
* [open] A2: The label and meta are the card's accessible description.
* [open] A3: The error message is linked to the card's control as its description.
* [open] A4: Showing or hiding expanded content doesn't move focus.

## Integration

**Composition rules:**

* I1: The control uses the Radio or Checkbox component.
* I2: Trailing media uses the Badge component.
* [open] I3: A card used without a SelectorCardGroup has a checkbox control.

**Children:** Radio, Checkbox, Badge (no CRDs yet)

**Used in:** SelectorCardGroup; on its own as a single checkbox card

## Ruled out

- A toggle (switch) control: a switch applies at once, while a selection card is a choice
  submitted with its form. On/off settings use Toggle.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| What is the add-on for, as distinct from expanded content? | Designer | Before design changes | Open |

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-04: Expanded content is consumer-controlled (F5), not tied to selection: some content
  helps shoppers decide before they choose.
* 2026-12-04: Both the card and its group can show an error message: standalone cards need one.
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

**Content:**

- A disabled card's label says why it's unavailable, such as "Not available for bulky items".
- Meta holds a price, a price difference such as "+€2,00", or other short text.

## Gotchas

---
