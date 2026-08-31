# Social Design Framework — reference for the review and workshop skills

An adaptation of the Social Design Framework by [Rebuild.net](https://rebuild.net), as published for the Rebuild European social platforms initiative (retrieved 2026-08). Prose here is rewritten; dimension names, pattern names, principle names, the scoring scale, and legal citations are carried as-is. See Attribution at the end.

## Scoring scale

Every dimension gets an integer score:

| Score | Label | Meaning |
|---|---|---|
| 1 | Harmful | The design actively works against users in this dimension |
| 2 | Problematic | Extraction patterns present and load-bearing |
| 3 | Adequate | Neither harmful nor notable; conventional defaults |
| 4 | Good | Deliberate pro-user design choices, mostly consistent |
| 5 | Exemplary | This dimension could be cited as a model for other platforms |

## Reviewer stance

Evaluate from a European-values position: democratic participation, the commons, community empowerment, data sovereignty, human dignity. Ground claims in what you actually observed (fetched page content, code, UI copy); say plainly when a claim rests on general knowledge instead. Name dark patterns when found, always paired with a concrete counter-design. Placement is evidence: the same control in primary navigation versus buried three menus deep is two different designs, and microcopy often is the pattern ("You're all caught up" is EndDesign; "3 people are typing" is presence pressure).

## Structural lens: three eras of interface design

1. **Social/media era** — engagement extraction via the habit loop (trigger → action → variable reward → investment). Canonical patterns: infinite scroll, algorithmic amplification of emotion, notification harassment, social-proof exploitation, FOMO framing. These converged across platforms because engagement was the revenue proxy, not by accident.
2. **Generative AI era** — intent-based outcome specification replaces command-based interaction. New debt: the chat-wall problem, the iteration norm, prompt engineering as displaced competence. Run-time AI adapts structure, not just content — which cuts both ways.
3. **Agentic AI era** — proactive agents that perceive, plan, and act. The governance vocabulary is the design vocabulary: human-in-the-loop checkpoints, trust calibration, delegation UI, consequence-gating before irreversible actions, undo and audit trails. Meaningful oversight at points of impact, not micromanagement.

The engagement-revenue tie does not disappear when AI arrives; it gets a stronger engine. A hyper-personalised nudge living in a model is more dangerous than a one-size dark pattern.

## The finitude principles

The core structural claim: extraction-era social media engineered the removal of edges — no end to the scroll, no boundary between audiences, no temporal rhythm, no stopping point. Healthy design re-introduces edges. Use this vocabulary in recommendations:

- **ExplorativeUI** — the user navigates a space whose shape and edges they can see, instead of riding a conveyor-belt feed.
- **EndDesign** — genuine endings that release the user ("you're all caught up" and mean it), not cliffhangers that re-engage.
- **SpatialUI** — bounded contexts with their own norms and audiences; the inversion of context collapse (boyd/Marwick), grounded in Nissenbaum's contextual integrity.
- **SaveForLater** — decouple encountering something from consuming or sharing it now; a first-class read-later path.
- **DefaultMultilingual** — multilingualism as baseline; generative AI has made not doing it a choice.
- **ConstraintTimeLocking** — user-authored time budgets as design defaults. The ethical hinge: the user holds the key. Platform-imposed locks are paternalism; user-authored locks are sovereignty.
- **DifferentiatedTimeExperiences** — distinct tempos (daily skim, weekly deep read, monthly synthesis) instead of one continuous now.
- **LegibleCuration** — the user can see, and ideally author, the ranking: why this content, why now, in what order.
- **ReflectiveFriction** — a deliberate pause at the point of action (post, react, reshare) that restores the "do I want to do this?" decision.
- **Completability** — measure whether users finished and left satisfied, not whether they stayed.

## The EDPB deceptive-patterns taxonomy

Six cross-cutting categories from EDPB Guidelines 03/2022. Name the category when a detected pattern fits one; DSA Art. 25 makes designing against these a legal requirement for EU-facing platforms:

- **Overloading** — barraging users with prompts and options until they yield (consent fatigue, re-prompting after refusal).
- **Skipping** — flows built so users overlook data or scope implications (distraction, risky defaults made to feel safe).
- **Stirring** — steering via emotion or by visually privileging the platform-beneficial choice.
- **Obstructing** — protective or exit actions made harder than the invasive default (cancellation traps, buried "leave").
- **Fickle** — inconsistent controls and wording across screens, defeating comparison.
- **Left in the Dark** — ambiguous or conflicting information about what happens to data, content, or visibility.

Other regulation to cite where it applies: DSA Art. 27/38 (recommender transparency, non-profiling option), Art. 28 (minors), Art. 34/35 (systemic risk assessment); EU AI Act Art. 5 (prohibited manipulative/exploitative AI and social scoring — a legal red line, not a UX judgement call); GDPR data-minimisation and privacy-by-design.

---

## The 13 dimensions

Seven dimensions (Identity, Conversations, Sharing, Presence, Relationships, Reputation, Groups) trace to Kietzmann et al.'s honeycomb of social media functionality; Social Object traces to Engeström's object-centred sociality. The last three are meta-dimensions assessed holistically.

### 1. Social Object

The shared thing that gives people a reason to interact — a photo, code, a run, a neighbourhood issue, a document. The centre of the framework.

Assess: what is the core social object, and is it rich enough to carry real sociality? User-created or platform-controlled? Exportable? Does it invite co-creation or only consumption? Does it hold value outside the platform?

- Dark patterns: **Object hollowing** (object too thin — likes, status pings — to sustain sociality); **Object capture** (user-created objects locked in, no export); **Object substitution** (platform/ad content gradually displacing user content).
- Light patterns: **Object depth** (structure — provenance, versioning, context — that carries meaning); **Object portability** (frictionless full export in open formats); **Object fidelity** (platform and ad content kept structurally separate from the object).
- Key questions: What specific thing brings people together here? Do users create it or consume it? Would it survive the platform's disappearance? Does it invite response, remix, co-creation?

### 2. Platform Intent & Experience Intent

The alignment (or gap) between business logic (ROI) and user value (ROX). Revenue tied to engagement is the root cause of the extraction pattern library; the counter-design vocabulary needs a different business model or explicit utility-over-engagement commitments.

Assess: is the business model transparent, and could it be published without users feeling betrayed? Advertising (structurally misaligned) or subscription/cooperative/public? Are metrics proxies for user value or for capture? Is the design language rooted in finitude or in removing edges to maximise time spent?

- Dark patterns: **Misaligned metrics**; **Bait and switch / enshittification**; **Manufactured necessity** (pay for what was free); **Data maximalism**; **AI-native dark patterns** (per-user nudges in the model); **Engagement-as-proxy**.
- Light patterns: **Utility metrics**; **Intent contract** (plain-language business model, breaking changes need re-consent); **Earned visibility** (paid boost stays additive); **Data minimalism** (with a running public account of what's collected); **Explainable personalisation** (every nudge inspectable and toggleable); **Completability metric**.
- Key questions: Can the business model be stated in one sentence that is also good for users? Who are customers vs. users? Would success keep incentives aligned with wellbeing? Is Completability measured, or only time spent?

### 3. Identity

How users reveal, manage, and control who they are — real names vs. pseudonyms vs. anonymity, context-specific personas, disclosure granularity, exit.

Assess: minimum identity needed for the social object to work? Context-specific identities, or forced collapse into one real-name identity? Effects on marginalised users? What happens to identity data on exit? Generative AI raises the stakes: platforms can infer and recombine identity signals across contexts at scale.

- Dark patterns: **Forced identity collapse**; **Dark profiling** (fingerprinting, shadow profiles, cross-context inference); **Identity lock-in**; **Compulsory disclosure**; **AI-amplified profiling** (inferring sensitive attributes from innocuous signals).
- Light patterns: **SpatialUI identities** (native context-bound personas); **Profiling transparency** (plain-language log of inferred attributes, one-click delete); **Identity portability**; **Minimal-disclosure onboarding**; **Inference consent gate**; **Persona profiling** (show users the actual inferred segment built about them).
- Key questions: What is the minimum identity the social object needs? Can users keep contexts separate (SpatialUI)? Who is endangered by this identity design? What happens to identity data on leaving? What guards against AI-amplified inference?

### 4. Conversations

Whether the architecture produces deliberation or provocation, depth or performance.

Assess: what kinds of conversation are enabled, and how is disagreement handled — escalation or deliberation? Default visibility? Response-pressure from notifications? Affordances for listening? Sorting by engagement or by relevance? Is there ReflectiveFriction before posting, reacting, resharing? What governance exists for AI-generated posts, synthetic personas, automated engagement?

- Dark patterns: **Rage amplification**; **Notification harassment**; **Performative conversation** (designed for public performance over exchange); **False equivalence** (fringe presented as equal to established knowledge); **Frictionless amplification**; **AI content laundering** (no governance for synthetic content).
- Light patterns: **ReflectiveFriction on reply**; **Calm notifications** (batched digests default, push opt-in); **Depth-first threading**; **Provenance labelling**; **ReflectiveFriction on reshare**; **AI provenance labelling** (unspoofable labels, synthetic-engagement rate limits); **Prebunking** (inoculation against manipulation tactics); **Lateral-reading affordances** (one-click source credibility check).
- Key questions: What conversations is this designed for? Does disagreement escalate or deliberate? Do notifications pressure immediate response? Is there a pause before amplification? What defends against synthetic engagement?

### 5. Sharing

What circulates, to whom, how it spreads, and who captures the value.

Assess: default audience? Push (algorithmic) or pull (user choice)? Who benefits — creator or platform? Friction before sharing (read-before-share, context preserved, attribution)? Apply SaveForLater (capture ≠ consumption) and LegibleCuration (does the user understand why content is surfaced?).

- Dark patterns: **Frictionless virality**; **Algorithmic amplification of extremity**; **Value extraction** (users create, platform captures); **Context stripping**; **No SaveForLater**; **Opaque amplification**.
- Light patterns: **Context-preserving share**; **Calibrated amplification** (down-weight outrage-driven reach rather than ban); **Creator-value split**; **SaveForLater**; **LegibleCuration** ("why am I seeing this" on every surfaced post); **Attribution-locked sharing**; **Outside my bubble** (opt-in adjacent-perspective surfacing).
- Key questions: What is the default audience? Push or pull, and is curation legible? Who captures sharing's value? Is there friction and context preservation before reshare? Can users save without acting now?

### 6. Presence

Availability signals: online indicators, typing, read receipts, last-seen, location.

Assess: what signals exist and who do they serve — the visible user, or social pressure on them? Can users control visibility at low social cost? Opt-in or opt-out defaults? Does the architecture assume constant availability, or support ConstraintTimeLocking and DifferentiatedTimeExperiences (check-in mode, focused session, offline period)?

- Dark patterns: **Compulsory availability**; **Guilt mechanics** (read receipts and last-seen as pressure); **Surveillance by design** (location/activity broadcast); **FOMO engineering**; **Presence as social coercion** (opt-out defaults socially costly to disable); **Incompatibility with finitude**.
- Light patterns: **Presence as opt-in** (per-conversation); **No-guilt read state**; **Location minimalism** (explicit, scoped, revocable grants only); **FOMO-free digest**; **Low-cost invisibility** (no "last seen 3 days ago" shaming); **DifferentiatedTimeExperiences**.
- Key questions: Who do the presence signals serve? Can users go invisible cheaply? Is constant availability assumed? Opt-in or opt-out default? Are offline periods and slow modes supported?

### 7. Relationships

The social graph: friending vs. following, reciprocity, discovery, exit costs.

Assess: reciprocal or asymmetric connections, and what power dynamics follow? Per-group visibility control? How are connections discovered — explainable affinity or surveillance? Graph exportable? Apply Putnam's bridging-vs-bonding distinction (via New Public's Civic Signals): does discovery only reinforce homogeneous ties (bonding), or also build cross-group ties (bridging)?

- Dark patterns: **Asymmetric power** (celebrity hierarchies, parasocial dynamics); **Contact harvesting**; **Social lock-in** (non-portable graph); **Manufactured connections** (surveillance-derived suggestions); **Bonding-only design**.
- Light patterns: **Reciprocity by default**; **Consent-first import**; **Graph portability**; **Affinity-based suggestions** (explainable); **Bridging by design**.
- Key questions: Reciprocal or asymmetric, and with what power dynamics? Can users control what each group sees? Is the graph portable? Community or celebrity hierarchy? Bridging capital or bonding only?

### 8. Reputation

How standing and trustworthiness are assessed: likes, followers, karma, ratings, verification — the incentive structure for what gets created.

Assess: what does reputation actually measure — popularity, quality, helpfulness? Contextual or one collapsed score? Assigned by whom? Gameable how? Publicly visible with what incentive effects? Does it reward sustained contribution or viral moments? Decay and redemption?

- Dark patterns: **Vanity metrics**; **Reputation inequality** (early-adopter compounding); **Social proof manipulation** (purchasable/bottable signals); **Permanent record** (no path to redemption).
- Light patterns: **Muted metrics** (counts private by default); **New-voice boosting**; **Verifiable reputation**; **Reputation decay & redemption**.
- Key questions: What is actually measured? Contextual or collapsed? What are the obvious gaming strategies? Sustained quality or viral moments?

### 9. Groups

Where platform potential becomes concrete community: open/closed/secret groups, membership, permissions, governance.

Assess: what groups can form, with what governance tools (roles, voting, norm-setting)? Group-level vs. platform-level governance? Scaling behaviour? Federation or inter-group ties? Communities of practice, or audience collections?

- Dark patterns: **Echo chamber amplification**; **Governance void** (group creation without governance tools); **Platform override** (unilateral rule changes); **Growth-at-all-costs** (pushing groups past healthy size).
- Light patterns: **Bridging prompts**; **Governance starter kit**; **Community consent for rule changes**; **Healthy-size nudges** (help groups split rather than bloat).
- Key questions: What governance tools exist inside groups? How is small-to-large transition handled? Can groups set and enforce norms independently? Communities of practice or audiences?

### 10. Agency

The user's capacity to protect their attention, wellbeing, and autonomy — where the finitude principles converge.

Assess against the full finitude vocabulary: ExplorativeUI (navigable space or conveyor belt?), EndDesign (genuine endings?), LegibleCuration (visible, authorable ranking?), ConstraintTimeLocking (user-held time budgets as defaults?), DifferentiatedTimeExperiences, Completability. Plus: export and deletion as easy as signup? Meaningful governance input? For AI features: human-in-the-loop checkpoints, consequence-gating, trust calibration, audit trails, delegation UI. External accountability: are algorithmic risk assessments published (cf. DSA Art. 34/35), or is oversight purely internal?

- Dark patterns: **Illusory control** (cosmetic settings); **Roach motel**; **Algorithmic opacity**; **Learned helplessness** (churn until users give up); **Consent fatigue**; **No EndDesign**; **ConstraintTimeLocking sabotage** (budgets buried as opt-in); **Agentic overreach**; **Unaudited algorithmic risk**.
- Light patterns: **Real controls**; **One-step exit**; **LegibleCuration**; **Stable defaults**; **Consent minimalism**; **EndDesign**; **User-held ConstraintTimeLocking**; **Agentic guardrails** (confirmation, audit trail, undo for consequential agent actions); **Nutrition Label** (at-a-glance disclosure of what a feature optimises for and what data it uses); **Published risk assessment**.
- Key questions: Chronological option and legible curation? Can users understand and override the algorithm? Is leaving with your data easier or harder than joining? Genuine endings? Who holds the time-budget key? Participatory governance? For AI agents: oversight, gating, audit? Published external risk assessment?

### 11. Enable: Foundational Health (meta)

Holistic: are the conditions for healthy social life established? Does the architecture make constructive participation the default? Transparent, participatory governance? Incentives aligned with community values? Norm-setting onboarding? Do Identity, Conversations, Presence, and Platform Intent cohere? The structural question underneath everything: does the platform as a whole re-introduce edges (temporal, contextual, directional) or remove them?

- Dark patterns: **Weak governance**; **Misaligned incentives**; **Poor onboarding**; **Fragmented coordination**.
- Light patterns: **Published governance**; **Wellbeing-aligned incentives**; **Norm-setting onboarding**; **Coordinated design review**.
- Key questions: Do foundational choices align with democratic values? Clear, fairly enforced rules? Incentives for positive behaviour? Participatory governance?

### 12. Grow: Sustainable Development (meta)

Holistic: does growth create value or extract attention? Transparent, wellbeing-aligned business model? Do Sharing, Relationships, Reputation, and Groups produce network effects that benefit everyone? Does quality survive scale?

- Dark patterns: **Extractive growth**; **Degrading experience**; **Network lock-in**; **Algorithmic enshittification**.
- Light patterns: **Shared-value growth**; **Quality floor**; **Low-friction exit** (interoperability as trust-building retention); **Anti-enshittification commitment** (public degradation-tracking metrics).
- Key questions: Who does growth serve? Sustainable without exploitation? Do network effects favour users? Does quality improve or degrade with scale?

### 13. Protect: Immune System Health (meta)

Holistic: the platform's immune system against internal threats (toxicity, abuse, manipulation) and external ones (breaches, capture). Do Agency, Reputation, Conversations, and Groups combine to give both safety and freedom? Apply procedural justice (Tyler's model, via the Yale Justice Collaboratory): legitimacy of enforcement rests on **Voice** (a real path to be heard or appeal), **Neutrality** (consistent rule-based application), **Respect** (dignified communication), and **Trustworthiness** (a specific, legible rationale) — not on deterrence alone.

- Dark patterns: **Security theatre**; **Disproportionate moderation** (disparate impact on marginalised groups); **Surveillance creep** (safety as data-collection justification); **Captured governance**; **Deterrence-only enforcement**.
- Light patterns: **Measured safety** (published effectiveness data); **Equitable moderation** (audited for disparate impact); **Purpose-limited data**; **User-accountable safety**; **Voice**; **Neutral enforcement**; **Respectful enforcement**; **Trustworthy rationale**.
- Key questions: Are safety mechanisms fair and transparent? Does moderation protect vulnerable users or silence them? Can the community contribute to safety? Are safety/freedom tradeoffs acknowledged? Does enforcement embody procedural justice or only punishment?

---

## Cross-cutting checks (apply in every review)

- **Symmetry check** — are protective and reversing choices exactly as visible and easy as the platform-beneficial ones?
- **Context-integrity check** — would this information flow violate what a reasonable user expected when they shared?
- **Locate the pattern** — every detected dark pattern names where it lives (screen, control, flow step, state, or file/component when reviewing code), the observed evidence (quote real copy or code), and the interface fix (which element moves, which state gets designed, which words change).

## Attribution

- **Social Design Framework** — [Rebuild.net](https://rebuild.net), developed for the Rebuild European social platforms initiative. This file is an adaptation carried under Rebuild's participating-team grant; Rebuild has announced full open-sourcing of its frameworks on 2026-12-15.
- Kietzmann, Hermkens, McCarthy & Silvestre (2011), "Social media? Get serious! Understanding the functional building blocks of social media" — the honeycomb behind seven core dimensions.
- Engeström (2005), object-centred sociality — the Social Object.
- boyd & Marwick — context collapse; Nissenbaum — contextual integrity (SpatialUI).
- Putnam — bridging vs. bonding social capital; New Public's Civic Signals (Relationships).
- Tyler — procedural justice; Yale Justice Collaboratory (Protect).
- EDPB Guidelines 03/2022 — deceptive design patterns taxonomy; EU DSA and AI Act as cited inline.
- Weiser & Brown — calm technology; Bates (2017) — data friction; Kozyreva et al. (2022) — nudge/boost interventions; McGuire (1964) — inoculation theory; Wineburg et al. (2022) — lateral reading.
