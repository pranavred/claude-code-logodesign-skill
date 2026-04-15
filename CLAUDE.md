# Claude Code Logo Design Skill

Standalone Claude Code skill for professional SVG logo design.

## Structure

```
.claude-plugin/
  marketplace.json         # Plugin registry
  plugin.json              # Plugin metadata
skills/
  logo-design/
    SKILL.md               # Main skill instructions
    assets/
      preview.html         # Live preview scaffold (do not modify)
    references/            # On-demand reference docs (loaded by topic)
      logo-techniques.md
      path-patterns.md
      icon-design.md
      advanced-techniques.md
      animation.md
      optimization.md
      editing-workflow.md
      accessibility-and-pitfalls.md
```

## Skill: logo-design

The `logo-design` skill guides a full logo design process:

1. **Discovery** -- Clarifies mood, focus, and inspiration with the user
2. **Ideation** -- Domain-specific brainstorming, metaphor exploration, cliche avoidance
3. **SVG Authoring** -- Hand-written SVG code with geometric construction
4. **Progressive Preview** -- Live-reloading preview.html with variants.js
5. **Dark Mode** -- Separate `-dark.svg` variants for colored logos
6. **Optimization** -- SVGO pipeline, tight viewBox, no editor cruft

## Version Management

Bump version in both `plugin.json` and the plugin entry in `marketplace.json` when making changes.
