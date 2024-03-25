# Recipe syntax

Recipes are written in a subset of markdown with optional frontmatter to specify metadata.

## Structure

```markdown
---
servings: 2
tags: meat
source: https://example.org
...

# Yummy recipe

This is a yummy recipe.

---

Season `250g meat` with `1TS pepper`.
```

### Frontmatter

Frontmatter is entirely optional.
If a recipe includes metadata, it comes first.
Frontmatter starts with `---` and ends with `...`.

**Properties**
* `servings`: The amount of servings. Defaults to 1. The amount is used as a reference when scaling the recipe.
* `tags`: A list of arbitrary strings to tag a recipe with.
* `source`: An url where the recipe originates from.

### Intro

Every recipe starts with an intro (the part between the optional frontmatter and the first horizontal rule).
It must contain a headline (h1), which is used as the recipes title.
It may be followed by a description of the recipe.

### Steps

Each step is separated by a horizontal rule.

### Ingredient

Steps may contain ingredients, which are written as code (`` `ingredient` ``).
Ingredients may be prefixed by a quantity which may be followed by a unit.

```markdown
`salt`
`1 apple`
`100ml water`
```