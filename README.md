# Barkmark Laravel Blade

Laravel/Blade implementation package for Barkmark.

The Barkmark format lives in `barkmark-spec`. This repo is for turning validated Barkmark content into app-defined Blade components without making the spec Laravel-shaped.

## Intended Shape

```txt
.bark.md
  -> Barkmark parser / validator
  -> neutral document object
  -> Blade renderer
  -> app-defined components
```

## Boundary

- Keep layout and component markup in the Laravel app.
- Keep content syntax aligned with `barkmark-spec`.
- Do not invent Barkmark syntax here without updating the spec repo first.
