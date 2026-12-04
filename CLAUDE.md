# CRD DS workflow starter

Your design system repo, built with the design system workflow kit (starter edition).

@.claude/CLAUDE.kit.md

- **Your system's details:** `.claude/design-system.config.md`
- **Skills:** `.claude/skills/`. Start with "Set up the workflow kit."
- **Docs:** `docs/crd/` for CRDs, `docs/design/` for foundations, token conventions,
  accessibility and the glossary

Add your own notes below. Leave the import line above as it is.

## This repo's own setup

- **Not the starter Figma file.** The component file binds tokens from two published libraries,
  MDS – Tokens and MM – Tokens, and icons from Ohmnicons (`docs/design/design-foundations.md`
  § Files). The starter rule "One Figma file, no publish gates" does not apply: **publish gates
  apply to MM – Tokens**, and MDS – Tokens is read-only (changes are proposals).
