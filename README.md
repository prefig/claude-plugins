# prefig Claude Code plugins

A plugin marketplace from the [prefig](https://github.com/prefig) org.

## Install

```
/plugin marketplace add prefig/claude-plugins
/plugin install social-design@prefig
```

## Plugins

### social-design

Run the [Social Design Framework](https://rebuild.net) audit natively in Claude Code — no API key, no web app.

```
/social-design:review https://example-platform.eu     # audit a live platform
/social-design:review this codebase                   # audit the code you're in
/social-design:workshop <concept or path to docs>     # map a new platform idea before building
```

The review scores 13 framework dimensions (1 Harmful → 5 Exemplary) with strengths, dark patterns, recommendations, and a European perspective per dimension. The workshop maps a concept across the same dimensions and returns design considerations, suggestions, and anti-patterns to avoid.

## Licensing

Original plugin code and manifests in this repository are MIT-licensed (see `LICENSE`).

The framework-derived reference content in `plugins/social-design/skills/shared/framework.md` is an adaptation of the Social Design Framework by [Rebuild.net](https://rebuild.net), carried under Rebuild's participating-team adaptation grant, with attribution. Seven core dimensions trace to Kietzmann et al. (2011); the Social Object concept traces to Engeström; the deceptive-patterns taxonomy follows EDPB Guidelines 03/2022. Rebuild has announced it will open-source all frameworks on 2026-12-15; attribution will be trued up against the licensed release then.
