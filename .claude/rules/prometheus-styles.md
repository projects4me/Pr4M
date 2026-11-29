---
paths:
  - "prometheus/app/styles/**"
---

# Prometheus styles (Phase 4 design system)

- Where a rule goes: `prometheus/docs/ui/scss-architecture.md` §2. A component's look goes in `components/<group>/<name>.scss` under its root class (the component path in kebab case); shell in `layout/`; module-shared in `modules/`; one page in `pages/<module>/`; tokens in `settings/tokens.scss` (light **and** dark).
- Tokens only: no hex, no Sass colour functions, no raw `z-index` (use `--p4m-z-*`), no raw `border-radius` (use `--p4m-radius-card|control|pill|round`), no raw shadows (use `--p4m-shadow-1|2|3`). Alpha via `color-mix`.
- No dark-mode rules in components: a colour that differs in dark mode is a semantic token.
- Never add to `legacy/`; don't add new uses of a legacy class where a component exists (design-system §17). Move a class's entry in `lib/template-lint/compat-classes.mjs` from `warn` to `error`, and delete the class from `legacy/`, only when no template uses it any more; list the classes still in use in the PR.
- No `!important` outside `vendor/`. No bare generic class selectors (`.active`, `.selected`, `.open`, `.side`, `.empty`, `.opt`, `.main`, `.search`, `.header`) and no stacked variants (`.box.box-primary`); state classes are `is-*` (scss-architecture §3).
- Viewport breakpoints only in `layout/` and `pages/` via the `respond-below` mixin; components use container queries for their own narrow layouts.
- Respect `prefers-reduced-motion` (opacity only) and keep a visible `:focus-visible` ring.
