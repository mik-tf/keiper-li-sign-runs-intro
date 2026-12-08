---
title: 'How long can the curve of the Li coefficients keep bending the same way? `\\[1.2ex]\large\itshape`{=latex} Introductory text to Sign runs and the density of sign changes of Keiper-Li second differences'
description: "An introduction, without needing equations, to how long the second differences of the Li coefficients can keep one sign: the reader will understand what the paper proves, why every new result depends on the Riemann hypothesis, and where a further independence hypothesis enters. Version 1.0.4 corrects one statement of version 1.0.3: the date of the paper's version 1.2.3."
author: "Michaël Perreault"
date: "2026-12-08"
format: "article"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "How long can the curve of the Li coefficients keep bending the same way?"
header-includes:
  - \usepackage{float}
  - \floatplacement{figure}{H}
---

DOI of this text: [doi:10.5281/zenodo.24577218](https://doi.org/10.5281/zenodo.24577218)

This is an introductory text to the research paper *Sign runs and the density of sign changes of Keiper-Li second differences* [[Per26]](https://doi.org/10.5281/zenodo.24486137), by the same author. The paper has the proofs and the full computations. This note has the idea. No equations are needed to follow it. It makes no claim the paper does not make, and for each claim it says whether it is proved, certified by computer with error bars, or only computed.

One caution comes first, and it matters more here than usual. **Every new result of the paper is conditional.** All five theorems of the paper assume the Riemann hypothesis (RH), whose announced proof is described just below, and three of them also assume a second, unproved, hypothesis about independence. The paper proves nothing unconditional about the questions below. It does not prove RH and it does not disprove it.

> **Status as of 2 December 2026:** on 20 November 2026 Alpöge announced a proof of the Riemann hypothesis, together with a Lean 4 formalization. The Lean FRO and Mathlib Initiative report that the formal proof was checked by the Lean kernel and by independent third-party checkers, and Rubinstein reports that all modules compile, that the five main theorems use only the three standard axioms, and that the independent kernel nanoda found no error (21 November 2026), so, according to these two reports, RH is machine-checked. It is not yet refereed: as of 2 December 2026 the announcement has not been peer reviewed; a working draft by Rubinstein reduces the main inequality to numbered hypotheses that it does not prove, and a written proof of RH, following Alpöge's construction and claiming to be complete, not refereed, was posted on 27 November [[Liu26]](https://arxiv.org/abs/2611.38136), which the author of the paper has not checked. Subject to Alpöge's proof, Theorems A and B hold without assuming RH. Theorems C, D and D$'$ still need LI$_\theta(700)$ and LI$_\theta(1400)$, LI$_\theta$, and LI$_\theta(100)$ respectively, which the result does not supply. This note says neither that RH is open nor that it is proved.

# Where the earlier paper stopped

The Riemann zeta function has famous zeros, the nontrivial zeros, and RH says that they all lie on one straight line. A list of numbers $\lambda_1, \lambda_2, \lambda_3, \dots$, the **Li coefficients**, is computed from those zeros. Think of the list as the heights of points on a curve. The **second difference** $c_n$ measures how that curve bends at the point $n$: if $c_n$ is positive the curve bends upward there, like a bowl, and if it is negative it bends downward, like a hill.

The companion paper [[Per26a]](https://doi.org/10.5281/zenodo.24447746) answered a first question: does the curve always bend the same way? It is **proved**, with no hypothesis, that $c_n$ is positive for infinitely many $n$ and negative for infinitely many $n$. It is **certified** by computer that $c_1, \dots, c_{117}$ are all positive and that $c_{118}$ is negative. So the curve bends upward for 117 steps, then flips, and it keeps flipping.

That leaves two questions that the earlier paper does not answer. How **long** can a stretch of one sign be? And how **often** does the sign change?

# The idea: one wave per zero

Under RH, each zero of zeta contributes one simple wave to $c_n$, a cosine that goes up and down as $n$ grows. Zeros higher up the line give slower waves and carry smaller weight. The sequence $c_n$ is the sum of all these waves. This is a formula of the paper (conditional on RH), not a guess.

![The wave of the first zero. One period is about 88.8 steps. The red dots are seven consecutive troughs. Seven troughs always fit in a window of 622 consecutive steps. This is drawn from the exact period and is computed, not a result.](figures/intro_fig1_wave.png){width=92%}

The first zero has the heaviest weight and the fastest wave. One full period of its wave is about 88.8 steps long, the shortest of all. Alone, it would be positive for about 44 steps, negative for the next 44, and so on. The question is how much the other zeros can disturb this.

# A run cannot be longer than 621 (under RH)

A **run** is a maximal block of consecutive $n$ where $c_n$ has one sign. The first result, Theorem A, is **conditional on RH, and computer-assisted**: every window of 622 consecutive steps contains both a positive and a negative $c_n$, so every run is at most 621 long.

Here is the idea. Suppose a long run of positive values existed. Take the values of $c_n$ at the seven troughs of the first zero's wave inside that window, and add them up with fixed weights chosen so that all the weights are positive. The sum would then be positive. But at those points the first zero pushes the sum down by a fixed amount, and the paper shows by a certified computation, in ball arithmetic (every number is carried with a guaranteed error bound), that all the other zeros together cannot push it back up. They are bounded without any knowledge of their phases (the phase of a wave is where it is in its cycle). This is a contradiction, so no such run exists. The same argument works for negative runs at the crests.

The computation covers 2000 zeros that were checked one by one with error bars, and a bound for everything beyond. The deduction of Theorem A from RH, Li's formula and the certified zeros is also checked in the proof assistant Lean 4. Earlier versions of the paper had a weaker bound, 1572, which the new one replaces.

# Runs of 312, again and again (under RH)

The second result, Theorem B, goes the other way. It is **conditional on RH, and computer-assisted**: runs of at least 312 consecutive positive values, and of 312 consecutive negative values, occur again and again, with positive lower density: from some point on, their starting points always make up at least a fixed positive share of all the steps so far. The paper gives two explicit huge numbers, of about 1240 digits each, where such a run begins.

![The lengths that appear. Blue: the first run, certified without any hypothesis in the companion paper. Green: runs of 312 recur, under RH. Orange: longer runs, under RH and an independence hypothesis. Red: under RH no run is longer than 621. Pale red: a later paper lowers this to 592. The shaded range, from 476 to 592, is open under RH and the independence hypothesis for the first 1400 zeros; under RH alone the open range starts at 312.](figures/intro_fig2_ladder.png){width=92%}

The idea is the reverse of the previous one. At a well chosen starting point, the first 300 zeros all have their waves lined up so that together they stay above the bound for all the other zeros for 312 steps. Then a compactness argument (the phases of these waves move in a closed and bounded space) shows that this alignment recurs, in every block of bounded length. No independence hypothesis is used. Together, under RH the longest runs lie between 312 and 621, so the paper leaves that range open. A later paper by the same author [[Per26b]](https://doi.org/10.5281/zenodo.24517615) lowers the upper end to 592, still under RH. The paper says plainly that the true maximal length is **not known**.

# Longer runs, with a second hypothesis

To go beyond 312 the paper adds a hypothesis, called $\mathrm{LI}_\theta$: a precise statement that the angles of the waves of the first zeros (each wave turns by a fixed angle at every step), together with the number $\pi$, are independent of each other, in the sense that no whole-number combination of them gives zero, apart from the one in which every whole number is zero. It is **unproved and open**. It is not the usual independence hypothesis on the zeros themselves, and the paper claims no relation between the two.

![The certified margin for the run of 392. The blue curve is the sum of the first 700 waves along the run and it stays above the red line, the bound for all the remaining zeros. The closest approach is about $4\cdot10^{-5}$, at step 145. The plot is drawn in double precision from a quantity that is certified in ball arithmetic.](figures/intro_fig3_margin.png){width=92%}

Under RH and this hypothesis for the first 700 zeros, Theorem C, **conditional and computer-assisted**, gives runs of 392 positive values, and of 392 negative values, with positive lower density. With the first 1400 zeros the length is 476. The density bound is astronomically small, about $10^{-2465}$ for the first case. The paper says that the point is only that it is positive. The reason is that independent angles make the waves wander over all combinations, and a certified computation shows that one combination, a phase chosen in advance, gives the run.

# How often does the sign change?

The wave of the first zero alone changes sign about once every 44.4 steps, a share of about $0.0225$ of all steps. The paper compares the true sign changes with this. Under RH and the independence hypothesis in its strongest form, with every zero counted, Theorem D, **conditional and computer-assisted**, proves that the share of sign changes exists, and that it lies between $0.9694$ and $0.9711$ times the share of the first wave alone. So the sign changes of $c_n$ are slightly rarer than those of the first wave, by about 3 percent. They are not more frequent.

A variant, Theorem D$'$, gives a much narrower bracket for a model made of the first 100 waves only. It is **conditional**, and it is a statement about the model, not about $c_n$.

![The sign-change density as a share of the first wave alone. The green bar is the proved bracket, under RH and the independence hypothesis. The orange diamond is an extrapolation and the blue dot a count in a table, neither of them a proof. The red mark is 1, the first wave alone.](figures/intro_fig4_density.png){width=92%}

Three further items are **numerical** and not proofs. Models with more and more waves give ratios that fall and settle near $0.970$, and a simple extrapolation gives about $0.9701$, with a band from about $0.9697$ to $0.9704$. And in a public table of Li coefficients up to $n = 10^5$, the sign of $c_n$ changes 2173 times, which is a ratio of $0.9653$ to the first wave alone. The paper notes that a finite range need not match the limit, and that the table result is an illustration, not evidence for or against Theorem D.

# What is established

![What the paper establishes, and under what assumption. The earlier items are from the companion paper. All new results are conditional.](figures/intro_fig5_coverage.png){width=88%}

Figure 5 sorts the claims by what each one rests on, from no hypothesis at all to computation alone.

# What this note does not claim

It does not prove RH and it does not disprove it. The paper's results concern the sign of a sequence built from the Li coefficients, and they assume RH. Li's criterion is not used. The status of RH, with the paper's own list of conditional results, is in the note at the top.

It does not say that the independence hypothesis is true, and it does not claim to know the true longest run. It does not claim a complete survey of the literature. To the author's knowledge no earlier work bounds the runs of this sequence or computes the density of its sign changes. The methods, a torus model of a sum of waves, an equidistribution theorem of Weyl (independent angles, added again and again, spread out evenly around the circle), and a Fourier computation, are classical in spirit, and the paper makes no claim of novelty for them.

# Where to go next

- The paper itself [[Per26]](https://doi.org/10.5281/zenodo.24486137), with the proofs and, in its repository, the certificates, the Lean project and the scripts.
- The companion paper on the first sign change [[Per26a]](https://doi.org/10.5281/zenodo.24447746).
- The later paper on the longest run [[Per26b]](https://doi.org/10.5281/zenodo.24517615), which lowers the upper end to 592 under RH and, under further hypotheses, finds runs of 589 that recur.
- The public code and certificates, at [github.com/mik-tf/keiper-li-sign-runs](https://github.com/mik-tf/keiper-li-sign-runs).

```{=latex}
\par\ifdim\dimexpr\pagegoal-\pagetotal\relax<15\baselineskip\ifdim\pagetotal>0pt\newpage\fi\fi
```

# Use of AI {-}

Claude (Anthropic) was used in November and December 2026, under the author's direction, for drafting, figures and checks.

# Read the research paper {-}

```{=latex}
\raggedright
```

The full paper, with the proofs, is *Sign runs and the density of sign changes of Keiper-Li second differences*, by Michaël Perreault.

DOI: [doi:10.5281/zenodo.24486137](https://doi.org/10.5281/zenodo.24486137)

# References {-}

[Liu26] B. Liu, *On a complete written proof of the Riemann Hypothesis*, preprint, arXiv:2611.38136 (v1, 27 November 2026), not peer reviewed. [arXiv:2611.38136](https://arxiv.org/abs/2611.38136)

[Per26] M. Perreault, *Sign runs and the density of sign changes of Keiper-Li second differences*, 2026, Zenodo. [doi:10.5281/zenodo.24486137](https://doi.org/10.5281/zenodo.24486137).

[Per26a] M. Perreault, *Sign changes of Keiper-Li second differences*, 2026, Zenodo. [doi:10.5281/zenodo.24447746](https://doi.org/10.5281/zenodo.24447746).

[Per26b] M. Perreault, *The longest sign run of Keiper-Li second differences: a torus problem and its dual*, 2026, Zenodo. [doi:10.5281/zenodo.24517615](https://doi.org/10.5281/zenodo.24517615).

# Correction (v1.0.4) {#correction}

This version corrects one statement of version 1.0.3. Version 1.0.3 said, in the third item below, that the paper's version 1.2.3 is dated 2 December 2026. That version of the paper was released on 3 December 2026, and the paper's version 1.2.4 corrects the date in its own version history. No result of the paper changes.

**Correction (v1.0.3).** Version 1.0.3 corrected six statements of version 1.0.2.

First, version 1.0.2 presented the lengths from 312 to 621 (under RH) and from 476 to 621 (under RH and the independence hypothesis) as the open ranges, without saying that a later paper by the same author [[Per26b]](https://doi.org/10.5281/zenodo.24517615) had already lowered the upper end of both ranges, to 593 and now to 592, under RH. The text gave 312 to 621 as where the longest runs lie, and Figure 2 and its caption marked 476 to 621 as open. The paper made the same statement and withdraws it in its version 1.2.3. This text now says that the paper leaves the range from 312 to 621 open and that the later paper lowers its upper end to 592, and Figure 2 is redrawn with the open range from 476 to 592.

Second, version 1.0.2 described the independence hypothesis as a statement about the angles of the waves alone. In the paper the hypothesis is about those angles together with the number $\pi$, and this text now says so.

Third, the status note of version 1.0.2, dated 27 November 2026, said that no complete human-readable proof had been published, although a written proof that claims to be complete, not refereed, was posted that day. The status note now follows the remark in the paper's version 1.2.3 (3 December 2026).

Fourth, version 1.0.2 said that zeros higher up the line give faster waves, and it called the wave of the first zero the slowest. That is the wrong way round. Each wave turns by a fixed angle at every step, and the angle is smaller for a higher zero. So higher zeros give slower waves, and the wave of the first zero is the fastest. This text now says so.

Fifth, version 1.0.2 said that most of the new results assume RH and that some assume the independence hypothesis. In the paper all five theorems assume RH, and three of them assume an independence hypothesis as well. This text now says so.

Sixth, version 1.0.2 said that the share of sign changes in Theorem D lies between $0.9695$ and $0.9710$ times the share of the first wave alone. Both ends were rounded inward, so the sentence gave a narrower bracket than the one the paper proves, which runs from $0.969481285147$ to $0.971027176735$. This text now rounds outward and says between $0.9694$ and $0.9711$.

No result of the paper changes. The other changes are small, such as a few words of explanation for technical terms, a pointer to the later paper, and one number rounded differently. One sentence about the checking program is removed, because the paper does not make that statement. The terms used here, and the theorems and hypotheses named in the status note above, are explained in the sections below.
