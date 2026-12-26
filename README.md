# Math for AI safety notes

Working notes by Niels Feld on the mathematics of AI safety.

## The bound λ ≤ d/2 in Theorem 2.1 of MAIS-A6

[PDF](mais-a6/a6-bound.pdf) · [TeX](mais-a6/a6-bound.tex) · [The passage of MAIS-A6](https://github.com/Math-for-AI-Safety/MAIS/blob/f5f8b929714a117397be5d38b2777107733b8e3f/agendas/A6/MAIS-A6.tex#L105-L113)

Theorem 2.1 of the research agenda MAIS-A6 of [Math for AI Safety](https://github.com/Math-for-AI-Safety/MAIS) says that the learning coefficient λ of a model with d parameters is at most d/2, wherever the true parameters lie. At the tip of a plane cusp λ is 3/2, although d/2 = 1. The example is essentially due to [Kuriki (2017)](https://doi.org/10.1111/rssb.12187).

The note checks this example in 31 numbered steps. Twenty more steps compare the other definitions of λ, treat a regular model on the same domain, and prove the bound when some true parameter is an interior point. The note ends with three suggested changes to the agenda.

**Status** · Unrefereed, 22 December 2026. The mathematical ideas and text are primarily AI-generated (GPT-6.3 Astra and Claude). I have checked every step line by line. Nevertheless, my overall understanding of singular learning theory is still very limited (but growing). Corrections are welcome.

The text is available under [CC BY 4.0](LICENSE).


## A counterexample to Stanley's conjecture for monomial ideals

[Note and Lean proof](stanley-depth/) · [PDF](stanley-depth/stanley-depth-note.pdf)

This is a result in commutative algebra that came out of work on mathematics for AI safety.
The mathematical ideas and text are primarily AI-generated. The note is unrefereed.
See the [folder README](stanley-depth/README.md) for what was checked and the licences.
