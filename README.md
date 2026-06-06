# The Harness — First Principles of Agent Scaffolding

A standalone, ADHD-friendly explainer site. Condenses the key papers behind agent harnesses
and resolves one sharp question with theory + high-school-level math.

**Live (secret) URL:** https://felttippen123.github.io/harness-theory-196bd239/
**Source:** https://github.com/feltTipPen123/harness-theory-196bd239 (public, unguessable slug)

## The question it answers
"I thought LLM + LLM judge leads to junk eventually, but multiple LLMs with different contexts
produce BETTER results. What's the maximum of this?"

**Answer:** both observations are correct because there are two different loops.
- A model judging/refining itself **in the same context** rots (no new information +
  self-preference bias; in *training*, literal model collapse).
- Many models with **different contexts** improve, because errors **decorrelate** and
  **verifying is easier than generating**.
- The ceiling: an N-way average's error falls to **ρσ²** and no lower (ρ = how alike the
  mistakes are); effective independent votes cap at **1/ρ**. You cannot vote past a mistake
  all agents share. The only lever is diversity (lower ρ) + an independent verifier.

## What's inside
1. What a harness is (loop, context, tools, sampling, verification).
2. The two loops (closed/same-context = rots; open/diverse = wins).
3. Why the closed loop rots (no new info, self-preference, model collapse).
4. Why the diverse ensemble wins (decorrelation + verification asymmetry).
5. The math at high-school level (Condorcet jury with worked numbers, the ceiling formula
   `σ²[(1−ρ)/N + ρ] → ρσ²` with an SVG chart, effective votes `1/ρ`, bias-not-removed).
6. "What is the maximum?" — the three bounds and how to raise the ceiling.
7. Design rules that follow.
8. The condensed canon (~20 papers, one idea + first principle each, 10 must-reads flagged).
9. References for the math + bias sources.

## Files
- `index.html` — the deliverable. Self-contained (CDN fonts only).
- `PLAN.md` — the plan and the argument in brief.
- `README.md` — this file.

## Run locally
```bash
cd agent-harness-theory && python3 -m http.server 8090   # open http://localhost:8090
```

## Caveat
A few specific figures came from secondary surveys reciting standard results; the identities
are textbook-solid and core results are from primary sources (linked on the page). Verify exact
numbers before quoting externally.
