---
description: Design-workshop a NEW social platform concept across the 13 Social Design Framework dimensions (Rebuild.net) before building. Takes a concept description or a path to concept docs; returns per-dimension design considerations, suggestions, anti-patterns to avoid, and a European perspective.
disable-model-invocation: true
---

# Social Design Workshop

Map the platform concept in `$ARGUMENTS` across the Social Design Framework, as pre-build design guidance.

## Step 1: Load the framework

Read `${CLAUDE_PLUGIN_ROOT}/skills/shared/framework.md` in full before analyzing anything. Use its dimension vocabulary, finitude principles, and EDPB taxonomy throughout.

## Step 2: Take in the concept

First, if the arguments end with `html` as a standalone final word (an output modifier, not part of a path or the concept prose), strip it and remember that HTML output was requested (Step 5). Then read the remainder as the concept input.

- If `$ARGUMENTS` is empty: ask for a concept description or a path to concept docs, then stop.
- If `$ARGUMENTS` contains one or more file/directory paths: read them (concept docs, pitch material, wireframe descriptions) and ground the guidance in their content.
- Otherwise treat the text as the concept. A one-line concept is workable: flag what is undecided as design considerations rather than inventing specifics.

Two standing considerations color everything:
- **The attention-economy trap**: the finitude principles are essentially unmonetizable under advertising — a feed that ends and helps you leave loses the ad auction. If the concept has advertising revenue, name this tension explicitly.
- **Design against the EDPB taxonomy by construction**: symmetric choice presentation, equal friction for protective and invasive actions, no re-prompting after refusal — not patches later.

## Step 3: Map all 13 dimensions

For each of the 13 dimensions in the framework file, in order, produce exactly these sections:

```
## <N>. <Dimension title>

### Design Considerations
### Suggestions
### Watch Out For
### European Perspective
```

Rules:
- **Design Considerations** (3-5 bullets): the questions and decisions this team must resolve before coding, tailored to the concept.
- **Suggestions** (3-5 bullets): concrete design choices — adapt the dimension's light patterns to this concept rather than restating them generically; name the finitude principle at work; land each one at interface level where possible (the screen or component, where it sits, the state it covers, one piece of microcopy when the words carry the design). Reference real platform examples, good and bad, where they help.
- **Watch Out For** (2-4 bullets): the dark patterns and traps this type of platform is most likely to fall into, with the EDPB category named where one applies.
- **European Perspective**: one paragraph — participation, the commons, data sovereignty, democratic empowerment; cite regulation by article where relevant (DSA Art. 25/27/28/38, AI Act Art. 5, GDPR minimisation).

If the concept involves generative or agentic AI features, address the governance vocabulary (human-in-the-loop, consequence-gating, delegation UI, trust calibration, audit trails) in the relevant dimensions — these are interface design problems, not backend problems.

## Step 4: Summary

End with:

1. The three or four decisions with the highest downstream cost if made by default rather than deliberately.
2. A one-paragraph read on where the concept sits on the finitude spectrum — does it re-introduce edges or remove them?
3. The attribution line: `Social Design Framework — Rebuild.net (https://rebuild.net)`

Print the guidance in the conversation. Write it to a markdown file only when the user asks for a file (the HTML path below has its own rule).

## Step 5: HTML report (only when asked)

If Step 2 stripped a trailing `html` modifier, or the user asks for an HTML/shareable/rendered report: also write the guidance as a single self-contained HTML file. Copy `${CLAUDE_PLUGIN_ROOT}/skills/shared/report-template.html` and fill it per its embedded instructions, using the workshop's four section headings per dimension and omitting score badges (workshop mode has no scores — drop the Scores table and average row, keep the highlights block for the highest-cost default decisions). Write it to the current working directory as `social-design-workshop-<concept-slug>-<YYYY-MM-DD>.html` and tell the user the path. Do not produce HTML when it was not requested.
