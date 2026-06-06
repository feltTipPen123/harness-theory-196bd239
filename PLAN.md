# PLAN — First Principles of Agent Harnesses

A standalone explainer site condensing the key papers behind agent harnesses, and resolving
a specific misconception with theory + high-school-level math.

## The misconception to resolve
Herman thought "LLM + LLM judge leads to junk eventually," but observed that "multiple LLMs
with different contexts produce BETTER results." Both observations are correct — they're about
**two different loops**:

- **Closed loop, same context** (a model judging/refining itself in the same thread; or, in
  training, recursively learning from its own output) → degrades. Three reasons: no new
  information (data-processing inequality), measured self-preference bias, and — in the training
  case — literal model collapse (tails vanish). The "junk eventually" intuition is right here.
- **Open ensemble, diverse contexts/models** (self-consistency, debate, multi-agent with isolated
  contexts, a verifier in a clean context) → genuinely better, because errors **decorrelate** and
  **verifying is easier than generating**.

## The maximum (the ceiling)
Gains are bounded by how correlated the agents' errors are. The variance of an N-way average is
`σ²·[(1−ρ)/N + ρ]`, which floors at `ρσ²` as N→∞. Effective independent votes cap at `1/ρ`.
You cannot vote your way past a mistake all agents share. The only lever that raises the ceiling
is **diversity** (different contexts/models/framings) plus an **independent verifier**.

## Deliverable
A single self-contained ADHD-friendly page (`index.html`), dark "blueprint/observatory" theme,
distinct from the Stewardship set. Sections: what a harness is → the two loops → why the closed
loop rots → why the diverse ensemble wins → the math (Condorcet, the ceiling formula + an SVG
chart, effective votes, bias-not-removed, generation-vs-verification) → "what is the maximum?"
→ design rules → the condensed canon of papers → references.

Published to a new GitHub repo with an unguessable slug + GitHub Pages. Verified live via
agent-browser before being declared done.

## Math, explained at high-school level
- Condorcet jury: N independent voters each right with prob p>0.5 → majority → 100% as N grows.
  Worked: 3 friends @70% → 78%, 5 → 84%. If they copy each other, N copies = 1 vote. If p<0.5,
  more voters makes it WORSE.
- Ceiling: `σ²[(1−ρ)/N + ρ] → ρσ²`. ρ = how alike their mistakes are. ρ=0 → error→0; ρ=1 → no gain.
- Effective votes `N/(1+(N−1)ρ) → 1/ρ`.
- Averaging removes random scatter, never shared bias.
- Verifying is easier than generating (NP intuition) → an independent checker adds real signal.

## Sources
~45 papers surveyed across two research sweeps. Canon shortlist of ~10 flagged on the page.
Caveat reproduced on the page: a few figures came from secondary snippets; metric definitions and
core results are from primary sources.

## Status
See README.md for the live URL.
