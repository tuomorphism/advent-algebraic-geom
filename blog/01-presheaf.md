---
title: Day 1 - Presheaves
publishDate: 2026-12-01
---

# Introduction

I thought that I could do a quick advent calendar style writeup of very introductory Algebraic Geometry. Every day, at least hopefully, I will write some new thing here.

I am currently following _The Rising Sea_ by Ravi Vakil, an excellent resource for anyone interested in learning about this classically opaque sub-field.

Since this is the first of many, let's keep this very simple and down-to-earth. Let's define first what presheaves are and see a small example.

# Presheaf definition

Let $X$ be a topological space with topology $\tau$, then a presheaf $\mathcal{F}$ is a mapping from an open set $U$ to $\mathcal{F}(U)$ which is a set of functions defined on that particular open set. So intuitively, for each open set, we have a collection of functions which are defined on that set.

To make the definition a bit more informative, a presheaf is just a mapping like this with the extra condition that whenever the open set $V \subseteq U$, there is a restriction map $\operatorname{res}_{U,V}: \mathcal{F}(U) \to \mathcal{F}(V)$, and these maps satisfy

$$
\begin{aligned}
\operatorname{res}_{U,U} &= \operatorname{id}_{\mathcal{F}(U)}, \\
\operatorname{res}_{V,W} \circ \operatorname{res}_{U,V} &= \operatorname{res}_{U,W}
\end{aligned}
$$

for all open sets $W \subseteq V \subseteq U$. In words: restricting to the same set does nothing, and restricting in two steps is the same as restricting directly.

# Example

For example, take our base space to be $X = (0, 1) \cup (1, 2) \subseteq \mathbb{R}$ with the Euclidean topology. If $U = (0, 1)$ and $V = (1/2, 1)$, then it holds that $V \subseteq U$. As stated, the elements of $\mathcal{F}(U)$, called __sections__, are constant functions $\mathcal{F}(U) = \{f: U \to \mathbb{R} \ \vert \ f \text{ is constant} \}$.

Then if we define the restriction map to just evaluate the same functions on the smaller set $V \subseteq U$, then $\mathcal{F}$ is a presheaf.
