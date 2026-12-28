---
title: Day 19 - Localization of a ring
publishDate: 2026-12-28
---

# Introduction

For the next couple of parts, we need a notion of a __localization__ of a ring $R$. This is needed for us to be able to prove many things about the vanishing sets and non-vanishing sets of rings, alongside being very helpful in our movement towards general schemes.

# Definitions

A __multiplicative subset__ $S \subset R$ of ring $R$ is, well, a subset which is closed under multiplication! More formally, $S$ is one if for any $f, g \in S$ holds $fg \in S$. Also, we require that $1$, the multiplicative identity is contained in $S$.

Then, we define a ring $S^{-1}R$. The elements of that ring are of the form

$$
\frac{r}{s}, \ r \in R, s \in S
$$

for these, we can also define natural equivalence notion by considering two elements $r_1/s_1$ and $r_2/s_2$ the same if and only if there exists some $r \in R$ such that

$$
r(s_2r_1 - s_1r_2) = 0
$$

## Equivalence relation

One could ask why we need the additional $r$, since otherwise the notion is just the basic equivalence, we need it to handle the cases where the ring has non-zero zero-divisors. For example, if we take the quotient ring $R = \mathbb{C}[x, y] / (xy)$, then for the "traditional" equivalence we have $xy/x \sym 0/1$ and $0/1 \sym 0/x$ but not $xy/x \sym 0/x$, we can see that

$$
xy*x - 0*x = x^2y \not = 0
$$

therefore the naive fails to be transitive.

## Natural operations

There are also natural addition and multiplication operations defined on the formal fractions, these behave as "normal" fraction expressions.

# Canonical map

There exists also a natural map $\pi: R \to S^{-1}R$ which maps $r \mapsto \frac{r}{1}$. This map is _injective_ if and only if $S$ has no zero-divisors.

# Couple of specific $S$

We also define some notation for $R_f = S^{-1}R$ where $S = \set{1, f, f^2, \dots }$. And also $R_\mathfrak{p} = S^{-1}R$ for the __complement__ of prime ideal $\mathfrak{p}$, $S = R \setminus \mathfrak{p}$.
