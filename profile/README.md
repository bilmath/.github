<p align="center">
  <img src="https://raw.githubusercontent.com/bilmath/.github/main/profile/assets/banner.svg" alt="bilmath: mathematics you can pick up and turn over" width="100%">
</p>

<h3 align="center">Mathematics you can pick up and turn over.</h3>

<p align="center">
  <a href="https://bilmath.github.io/explainers/"><b>Open the explainers</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/bilmath/explainers">Source</a>
  &nbsp;·&nbsp;
  <a href="https://bilmath.github.io/explainers/Pareto-Boundary/">Start with the Pareto frontier</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/bilmath/.github/main/profile/assets/divider.svg" alt="" width="60%">
</p>

**bilmath** is a small workshop for mathematics and operations research. We build explainers in which
every picture, slider and sentence is computed from one tested model, so the page cannot say one
thing while the diagram shows another.

## What we make

| | | |
|:--:|:--|:--|
| <img src="https://raw.githubusercontent.com/bilmath/.github/main/profile/assets/glyph-explain.svg" width="36" alt=""> | **Explain** | Long-form pages with native MathML and interactive plots you can drag, flip and break. |
| <img src="https://raw.githubusercontent.com/bilmath/.github/main/profile/assets/glyph-model.svg" width="36" alt=""> | **Model** | A pure, dependency-free module per concept. It runs in Node and in the browser. |
| <img src="https://raw.githubusercontent.com/bilmath/.github/main/profile/assets/glyph-prove.svg" width="36" alt=""> | **Prove** | Tests that check every number the prose quotes, and cross-check each algorithm against another. |
| <img src="https://raw.githubusercontent.com/bilmath/.github/main/profile/assets/glyph-build.svg" width="36" alt=""> | **Build** | Isometric instruments whose mechanism *is* the mathematics, and short videos generated from the same data. |

## First explainer: the Pareto frontier

You want a trip that is cheap **and** fast. You cannot have both, so which options are still worth
considering? Option $a$ **dominates** option $b$ when it is at least as good on every count and
strictly better on one (here smaller is better):

$$
a \prec b \quad\Longleftrightarrow\quad \forall i:\ f_i(a) \le f_i(b) \ \ \text{and}\ \ \exists j:\ f_j(a) < f_j(b)
$$

The **Pareto frontier** is what remains when every dominated option is removed:

$$
\mathcal{P}(S) = \lbrace\, a \in S \;:\; \nexists\, b \in S,\ b \prec a \,\rbrace
$$

Three things the explainer lets you find out by hand:

- A **try square** laid on a point tests dominance: if another point sits inside the corner, yours is beaten.
- A **straightedge** pushed in from the ideal corner is a weighted sum, and it never touches a point sitting in a dent of the frontier.
- A **fence and a pusher** (cap one objective, minimise the other) reach every frontier point, dents included.

And one fact that surprises most people: among $n$ random options with two independent objectives,
the expected number on the frontier is only the harmonic number

$$
\mathbb{E}\left[\,\lvert \mathcal{P} \rvert\,\right] = H_n = 1 + \tfrac12 + \tfrac13 + \dots + \tfrac1n ,
$$

but it climbs quickly as objectives are added, until nearly everything is "optimal".

<p align="center">
  <a href="https://bilmath.github.io/explainers/Pareto-Boundary/"><b>Try it</b></a>
</p>

## How an explainer is built

```mermaid
flowchart LR
  R[Research<br/>sources and caveats] --> M[Truth model<br/>pure module + tests]
  M --> F[Figures<br/>isometric instruments]
  M --> P[Page<br/>MathML + widgets]
  M --> V[Video<br/>scenes from data]
  F --> P
  V --> P
  P --> C{Gates<br/>tests, screenshots,<br/>keyboard, sources}
  C --> S[Published]
```

The rules we hold ourselves to:

1. **The model comes first.** Nothing visual starts until the tests are green.
2. **One running example** per concept, small enough to hold in your head, containing the counterexample to the most tempting wrong belief.
3. **Every claim has a source**, and anything we could not verify is left out or says so.
4. **The web platform is enough.** No frameworks, no trackers, no fonts from elsewhere. Everything works from the keyboard, and every live readout is written out in words.

## Reuse it

The pipeline is packaged as agent skills in
[`explainers/.claude/skills`](https://github.com/bilmath/explainers/tree/main/.claude/skills):
`math-explainer`, `math-anatomy-figures`, `math-explainer-webapp` and `math-explainer-video`.
Copy the folder into another repository to explain a different concept the same way.

<p align="center">
  <img src="https://raw.githubusercontent.com/bilmath/.github/main/profile/assets/divider.svg" alt="" width="60%">
</p>

<p align="center"><sub>Code is MIT licensed. Numbers in running examples are illustrative unless a source is given.</sub></p>
