---
id: filter-chip
name: Filter Chip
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
figma: https://www.figma.com/design/6eBMsT6rIV3rKJE07YLBXD/Core-Components--Chip--Copy-?node-id=33005-4017
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-04
---

# CRD: Filter Chip

---

# 1 · Requirements

## Purpose

Lets shoppers narrow a list of results, such as SERP or PLP, by one property at a time. A row of
filter chips shows which filters are applied and lets the user change or remove each one in
place.

## Scope

**In scope:** toggle chips for on/off filters; menu chips that open a multi-select menu of
values; the menu itself, with its Apply and Reset actions.

**Out of scope:**

- A value the user typed, such as a search term → Input Chip
- A non-interactive status label, such as "New" → Badge / Tag
- Moving between views or categories → Tabs / Link

## Anatomy

- **Chip**: the clickable pill, made up of:
  - **Container**
  - **Leading icon** (optional)
  - **Colour swatch** (optional): a dot showing a colour value
  - **Label**
  - **Counter** (optional): how many more values are applied
  - **Trailing icon** (menu chips only): a **chevron**, or the **clear button** once a value is
    applied
- **Menu** (menu chips only): a popover on desktop, a bottom sheet on mobile web, made up of:
  - **Option list**: one checkbox per value
  - **Apply button**
  - **Reset button**

## Functional requirements

* F1: A chip is a toggle chip or a menu chip.
* F2: Activating a toggle chip switches its filter on when off, and off when on.
* F3: Activating a menu chip's body opens its menu.
* F4: A chip shows a leading icon or a colour swatch, never both.
* F5: The option list allows several values to be selected at once.
* F6: Changes in the menu apply to the results only when the Apply button is activated.
* F7: Closing the menu any way other than the Apply button discards its unapplied changes.
* [open] F8: The Reset button clears every option in the option list.
* F9: Activating the clear button removes every applied value of that filter.
* F10: A toggle chip has no trailing icon.
* F11: A menu chip shows the chevron when no value is applied, and the clear button when one
  or more are.
* F12: The label truncates with an ellipsis once the chip reaches its maximum width.
* F13: The counter and trailing icon stay fully visible when the label truncates.
* F14: A chip is the same width in its selected and unselected states, for the same content.

## States

* S1: Default.
* S2: Hover.
* S3: Pressed.
* S4: Focus, on the chip body and, separately, on the clear button.
* S5: Open: a menu chip while its menu is shown.
* S6: Selected: a toggle chip that is on, or a menu chip with one or more applied values.
* S7: Selected-hover.
* [open] S8: Disabled: the chip can't be activated.
* [review] S9: Toggle chips and menu chips share one selected appearance: a stronger border
  and a bold label.

## Behaviour

* [open] B1: The menu shows as a bottom sheet on mobile web and as a popover anchored to the
  chip on desktop.

## Content

* C1: With no applied value, the label shows the filter's name.
* C2: With one or more applied values, the label shows the first applied value.
* C3: With more than one applied value, the counter shows "+" and the number of further applied
  values.

## Accessibility

* A1: The clear button is its own focusable control, after the chip body in focus order.
* A2: The clear button's accessible name is "Remove filter: " followed by the label and, if
  shown, the counter's count as "and {n} more".
* A3: After the clear button removes a filter, focus moves to the chip body.
* A4: The chip announces nothing when results change; the page's results live region does.
* [open] A5: A toggle chip sets `aria-pressed` to `true` when on and `false` when off.
* [open] A6: A menu chip's body sets `aria-haspopup` and `aria-expanded`, `true` while the menu
  is shown.

## Integration

**Composition rules:**

* I1: The option list uses the Checkbox component for each value.
* I2: The Apply button and Reset button use the Button component.

**Children:** Checkbox, Button (no CRDs yet)

**Used in:** the SERP and PLP filter row

## Ruled out

- A second size (the taller `stacked` variant): the single size already meets the minimum
  touch target.
- A checkmark on selected toggle chips: one selected look across the filter row.
- Applying menu changes when the menu closes: it makes the Apply button redundant and
  surprises users who meant to cancel.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Does the Reset button apply at once, or wait for the Apply button? (F8) | Designer | Before menu design | Open |
| Can a disabled chip with applied values still be cleared? When is a chip disabled rather than hidden? (S8) | Designer | Before design specs | Open |
| Which breakpoint switches the menu from popover to bottom sheet? (B1) | Designer | Before menu design | Open |
| Where does focus go when the menu opens and when it closes? | Designer | Before menu design | Open |
| What moves when the menu opens and closes, and what happens under reduced motion? | Designer | Before menu design | Open |
| Does A&D need compact label text (sticky on the Chips page), given the single size? | Designer, with A&D | Before design specs | Open |
| Icons need colour tokens that stay in sync with text colour (sticky on the Chips page). New MM token or existing alias? | Designer | Before design specs | Open |
| Do Checkbox and Button exist as library components the menu can use? | Designer | Before menu design | Open |

## Notes

- The filter row, not the chip, scrolls horizontally on mobile web when the chips don't fit.
  This belongs to a filter row CRD once one exists.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-04: Toggle and menu chips are one component (F1): they sit in the same filter row and
  must read as one family.
* 2026-12-04: The chip owns its menu rather than reusing a general menu component: the filter
  menu's content is specific to filtering.
* 2026-12-04: Width is reserved for the bold label (F14), so neighbouring chips never shift
  when one is selected. Code-only: Figma shows the bold label without the reserved width.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

- To filter a list of results by one property, such as brand or delivery option.
- A toggle chip for a filter that is simply on or off; a menu chip for a filter with several
  values to choose from.

**When not to use:**

- To show something the user typed: use Input Chip.
- To label an item's status: use Badge / Tag.
- To switch between views or categories: use Tabs or Link.

**Patterns:**

**Content:**

## Gotchas

- Closing the menu without the Apply button throws away the user's ticks (F7).

---
