---
description: Audit a social platform or codebase across the 13 Social Design Framework dimensions (Rebuild.net). Scores 1-5 per dimension with strengths, dark patterns, recommendations, and a European perspective. Takes a URL, a repo path, "this codebase", or a plain description.
disable-model-invocation: true
---

# Social Design Review

Audit the target in `$ARGUMENTS` against the Social Design Framework.

## Step 1: Load the framework

Read `${CLAUDE_PLUGIN_ROOT}/skills/shared/framework.md` in full before analyzing anything. It defines the 13 dimensions, the 1-5 scoring scale, the dark/light pattern vocabularies, the finitude principles, the EDPB taxonomy, and the cross-cutting checks. Use its vocabulary throughout.

## Step 2: Detect the target

First, if the arguments end with `html` as a standalone final word (an output modifier, not part of a URL, path, or the description text), strip it and remember that HTML output was requested (Step 5). Then detect the target on the remainder.

State which mode you chose at the start of your output. In order:

1. **Empty arguments** — do not produce a report. Ask the user for a platform URL, a codebase path (or "this codebase"), or a description, then stop.
2. **URL** — fetch the page, plus linked about/help/pricing/policy pages where reachable. Evidence rules:
   - If the URL cannot be fetched at all: say so and ask for a description instead of inventing findings.
   - If only logged-out/marketing surfaces were fetchable (login-gated dimensions like Presence, Relationships, Reputation, Groups unobservable): say so, mark those dimensions' scores **provisional — low evidence**, and invite the user to supply a usage description before treating the report as final.
   - Distinguish clearly between what the fetched pages show (quote real copy) and what rests on general knowledge of the platform.
3. **Path or "this codebase"** — read the actual code and copy rather than asking the user to describe the product. Prioritize: README and docs describing the product; UI copy, templates/components; settings/preferences surfaces; notification logic; signup/onboarding and deletion flows; data export; feed/ranking logic. Bound the pass: read what the 13 dimensions need, not the whole tree. If a prescribed surface does not exist (no deletion flow, no export), treat the absence itself as evidence for the relevant dimension. Where a claim depends on runtime or operational behavior that code cannot show (actual moderation practice, real notification volume), mark the affected score **provisional — low evidence**, same as the URL shallow-evidence rule.
4. **Anything else non-empty** — treat the text as the platform description.

## Step 3: Analyze all 13 dimensions

For each of the 13 dimensions in the framework file, in order, produce exactly these sections:

```
## <N>. <Dimension title>

### Strengths
### Assessment
### Score: <single digit 1-5> — <label>
### Dark Patterns Detected
### Recommendations
### European Perspective
```

Rules:
- **Strengths** (2-4 bullets): what the platform genuinely does well here. Be honest; "none observed" is allowed.
- **Assessment** (1-2 paragraphs): balanced evaluation in context.
- **Score**: an integer 1-5 with its label (1 Harmful, 2 Problematic, 3 Adequate, 4 Good, 5 Exemplary). Append "(provisional — low evidence)" when the shallow-evidence rule applies.
- **Dark Patterns Detected**: name each pattern from the dimension's vocabulary (or "None detected"), the EDPB category where one applies, and **where it lives** — the screen, control, flow step, state, or (for code targets) file/component — with the observed evidence. Fold the interface fix into Recommendations.
- **Recommendations** (3-5 bullets): concrete and actionable. Where a light pattern from the dimension's list counters a detected dark pattern, name it and describe the specific change (which element moves, which state gets designed, which words change). Reach beyond the listed patterns only when none fit.
- **European Perspective**: one paragraph on aligning this dimension with participation, the commons, and democratic empowerment; cite regulation by article where it applies. When the target is already EU-values-native, keep these paragraphs short and distinct rather than repeating the same alignment claim thirteen times.

## Step 4: Summary

End with:

1. A score table: one row per dimension (`| # | Dimension | Score | Label |`), plus the average (one decimal place — verify it matches the rows).
2. A short paragraph naming the two or three highest-leverage changes across the whole review.
3. The attribution line: `Social Design Framework — Rebuild.net (https://rebuild.net)`

Print the report in the conversation. Write it to a markdown file only when the user asks for a file (the HTML path below has its own rule).

## Step 5: HTML report (only when asked)

If Step 2 stripped a trailing `html` modifier, or the user asks for an HTML/shareable/rendered report: also write the full report as a single self-contained HTML file. Copy `${CLAUDE_PLUGIN_ROOT}/skills/shared/report-template.html`, fill its `{{...}}` placeholders, and repeat its dimension block once per dimension (the template documents the structure, badge classes `s1`–`s5`, and the `prov` class for provisional scores). Write it to the current working directory as `social-design-review-<target-slug>-<YYYY-MM-DD>.html` and tell the user the path. Do not produce HTML when it was not requested.
