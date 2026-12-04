---
id: selector-card-group
name: SelectorCardGroup
version: 0.2.1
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
figma: https://www.figma.com/design/qVJqgeYBPUG9eGDASGeV7D/Core-Components?node-id=28839-9621
docs_site:
related_crds:
  dependency: [selector-card]
  precedent: []
last_updated: 2026-12-04
---

# CRD: SelectorCardGroup

---

# 1 · Requirements

## Purpose

Asks one question with a set of SelectorCards: one answer (radio cards) or several (checkbox
cards). It names the question, lays the cards out and shows the question's error.

## Scope

**In scope:** single-choice and multiple-choice groups of SelectorCards, vertical or
horizontal.

**Out of scope:**

- A single on/off card → SelectorCard on its own
- Validating the answer (required, minimum, maximum) → the consumer's form

## Anatomy

- **Group**: the container
- **Legend** (optional): the question
- **Header** (optional): supporting content about the whole question, under the legend, such
  as help text or a notice
- **Cards**: SelectorCards
- **Error message** (optional)

## Functional requirements

* F1: Every card in a group has the same control type.
* F2: A group holds any number of cards.
* F3: A group is laid out vertically or horizontally.
* F4: The group doesn't count or limit selections; the consumer validates them.
* F5: The error message shows only when the consumer sets one.

## States

* S1: Default.
* S2: Error: the error message is shown.

## Behaviour

* B1: Below the medium breakpoint, a horizontal group stacks its cards vertically.

## Content

* C1: The error message has no default text; the consumer sets it.

## Accessibility

* A1: The group's accessible name is the legend.
* A2: A group with a hidden legend has an accessible name set by the consumer.
* A3: The error message is the group's accessible description.

## Integration

**Composition rules:**

* I1: Every card takes the group's layout, card or list.
* I2: Every card takes the group's density, default or condensed.

**Children:** SelectorCard

**Used in:**

## Ruled out

- Mixing radio and checkbox cards in one group: a group asks one kind of question, and keyboard
  and screen reader behaviour must stay consistent.
- A fixed maximum of six cards: cards go in a slot, so long sets work without extra switches.
- Built-in minimum and maximum selection rules: rules vary per screen, so the consumer
  validates.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| variant | Variant | card | card, list | Passed to every card (I1) |
| isCondensed | Variant | false | false, true | Passed to every card (I2) |
| orientation | Variant | vertical | vertical, horizontal | |
| hasLegend | Boolean | true | | |
| Legend | Text | Legend | | |
| hasHeader | Boolean | false | | |
| Header slot | Slot | | | |
| Cards slot | Slot | | SelectorCard | |
| hasError | Boolean | false | | |
| Error | Text | Error message | | |

## Design decisions

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

- To ask one question whose options need SelectorCards.

**When not to use:**

- For a single on/off card: use SelectorCard on its own.

**Patterns:**

- For long option sets, use the list layout.

**Content:**

## Gotchas

---
