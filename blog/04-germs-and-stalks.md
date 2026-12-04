---
title: Day 4 - Germs and stalks
publishDate: 2026-12-04
---

# Introduction

Hello again! It is the 4th of December and we continue on our journey in algebraic geometry. So far we have defined (pre)sheaves as a mapping from open sets to sets of functions on them, so maybe we could examine these functions a bit more closely, near a single point.

# Germs

Following Vakil's notation, let $\mathcal{F}$ be a (pre)sheaf on $X$ and $p \in X$. Consider pairs

$$
(f, U), \quad p \in U, \ f \in \mathcal{F}(U),
$$

where $U$ is an open set containing $p$. Many different pairs describe the same behaviour near $p$, so we also endow these pairs with a relation: $(f, U) \sim (g, V)$ if there exists some open set $W \subseteq U \cap V$ with $p \in W$ such that $\operatorname{res}_{U,W} f = \operatorname{res}_{V,W} g$. In essence, two pairs are related if we can find some open set around $p$, contained in the intersection of their open sets, where the functions agree once we zoom in to that "smaller" open set. The equivalence class of $(f, U)$ is called a __germ__ of $\mathcal{F}$ at $p$.

# Stalks

Since usually we have many germs at $p$, we can examine the set of all germs of $\mathcal{F}$ at $p$ as one combined object, the __stalk__ $\mathcal{F}_p$:

$$
\mathcal{F}_p := \{(f, U) : \ f \in \mathcal{F}(U), \ p \in U \} / \sim
$$

Note that $\mathcal{F}_p$ only depends on what happens in arbitrarily small neighbourhoods of $p$, therefore it is tied to the "local neighbourhood" of $p$.

# Operations of germs

For the sheaf of continuous functions, we can also endow some operations on germs. Let's examine a simple example. Let $U = (-2, 1)$ and $V = (-1, 2)$ be our open sets in $\mathbb{R}$, which both contain the point $p = 0$. If we then pick two representatives $(f, U)$ and $(g, V)$ with $f(x) = \frac{1}{x - 1}$ and $g(x) = \sqrt{x + 1}$, both continuous on their domains, we can define their sum by summing the functions pointwise

$$
(f + g)(x) = \frac{1}{x - 1} + \sqrt{x + 1}
$$

on the intersection of the domains, $W = U \cap V = (-1, 1)$. Therefore, the sum of those germs is the germ of $(f + g, W)$. Choosing other representatives of the same germs does not change the result, since they agree with $f$ and $g$ near $p$ anyway. We can define the product of germs similarly, so the stalk $\mathcal{F}_p$ has the algebraic structure of a _ring_.

Moreover, for any germ $f$ with $f(p) \neq 0$, continuity gives a neighbourhood of $p$ where $f$ is non-zero, and there $1/f$ is continuous. So we can define an inverse germ $1/f$, meaning that the germs which don't vanish at $p$ are _invertible_. The germs that do vanish at $p$ cannot be invertible, since $f(p) g(p) = 0 \neq 1$ for any $g$. These non-invertible germs form an ideal $\mathfrak{m}_p$ (sums of germs vanishing at $p$ still vanish at $p$, and so do their multiples), which makes $\mathcal{F}_p$ a _local ring_ with the unique maximal ideal $\mathfrak{m}_p$.

# Moving forward

So the spaces of functions are no longer just simple sets, rather they have some structure when examined closely. In the next part, we will continue building on this idea.
