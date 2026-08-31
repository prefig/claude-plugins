# Social Design Review plugin

Two skills, both grounded in the shared reference `skills/shared/framework.md`:

- `/social-design:review <url | path | "this codebase" | description>` — audit an existing platform across the 13 Social Design Framework dimensions. Per dimension: a 1-5 score (Harmful / Problematic / Adequate / Good / Exemplary), strengths, dark patterns detected (with where they live), recommendations, and a European perspective. Ends with a score table and average.
- `/social-design:workshop <concept | path to concept docs>` — map a new platform idea across the same dimensions before building. Per dimension: design considerations to resolve before coding, concrete suggestions, anti-patterns to watch out for, and a European perspective.

Add `html` to either invocation (e.g. `/social-design:review https://example.eu html`) to also get the report as a single self-contained HTML file, styled and shareable.

Framework: [Social Design Framework — Rebuild.net](https://rebuild.net). See the repository README for licensing.
