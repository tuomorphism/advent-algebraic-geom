---
title: Day 3 - A true sheaf
publishDate: 2026-12-03
---

# Introduction

In this third part of our advent calendar, let's find a true sheaf. In the previous parts, we defined a __presheaf__ and a __sheaf__, and noticed that not all presheaves are sheaves. However, by definition, a sheaf is always a presheaf.

# True example

Without beating around the bush, here is an actual example of a sheaf. Let our base space be $X = (0, 1) \cup (1, 2) \subseteq \mathbb{R}$ with the standard Euclidean topology. This time, instead of constant functions, let's take the _continuous functions_ as our sections. Formally, if we set $\mathcal{F}(U) = \{ f : U \to \mathbb{R} \mid f \text{ is continuous on } U\}$, then $\mathcal{F}$ is a sheaf!

Note that this fixes the problem from the previous part: the function which is $0$ on $(0, 1)$ and $1$ on $(1, 2)$ is continuous on $X$, so the two patches now glue to a section.

# Proof

Before you take my word for it, let's test that claim. We take the restriction map to be the usual restriction of a function, $\operatorname{res}_{U, V}(f) := f|_V$, where the right hand side means the same function on the smaller domain $V$. A continuous function stays continuous on a smaller open set, so this map really goes $\mathcal{F}(U) \to \mathcal{F}(V)$. It is almost trivial to see that the presheaf axioms hold: restricting $f$ to $U$ itself does nothing, and restricting first to $V$ and then to $W$ is the same as restricting directly to $W$. Therefore, $\mathcal{F}$ is at least a presheaf.

The more interesting part is the sheaf axioms. Let $\{U_i\}_{i \in I}$ be an open cover of $U$.

**Identity.** Let $f, g \in \mathcal{F}(U)$ with $f|_{U_i} = g|_{U_i}$ for all $i \in I$. If $x \in U$, then by definition of an open cover, there exists at least one $i \in I$ such that $x \in U_i$. The functions $f$ and $g$ agree on that particular open set, so $f(x) = g(x)$. There was nothing special about $x$, so $f(x) = g(x)$ for every $x \in U$, and $f = g$. This is the identity axiom.

**Gluing.** Let $f_i \in \mathcal{F}(U_i)$ be continuous functions that agree on the overlaps,

$$
f_i|_{U_i \cap U_j} = f_j|_{U_i \cap U_j} \quad \text{for all } i, j \in I.
$$

Let's first construct the glued function $f: U \to \mathbb{R}$ pointwise. Pick any $x \in U$. Again by definition of an open cover, there exists at least one $i \in I$ with $x \in U_i$, and we define $f(x) := f_i(x)$. This is well-defined: if $x$ also lies in some $U_j$, then $x \in U_i \cap U_j$, where $f_i$ and $f_j$ agree, so $f_i(x) = f_j(x)$ and the choice of $i$ does not matter. For the same reason, $f|_{U_i} = f_i$ for every $i \in I$.

Then, we must also check that this $f$ belongs to $\mathcal{F}(U)$, in other words, that it is _continuous_. By the topological definition of continuity, $f$ is continuous if the preimage of every open set under $f$ is open. Let $V \subseteq \mathbb{R}$ be open; we want $f^{-1}(V)$ to be open in $U$. Since the $U_i$ cover $U$ and $f|_{U_i} = f_i$,

$$
f^{-1}(V) = \bigcup_{i \in I} \left( f^{-1}(V) \cap U_i \right) = \bigcup_{i \in I} f_i^{-1}(V).
$$

Since each $f_i$ is continuous on $U_i$, the set $f_i^{-1}(V)$ is open in $U_i$, so it is of the form $W \cap U_i$ for some $W$ open in $U$. As $U_i$ is also open in $U$, this is an intersection of two open sets, so $f_i^{-1}(V)$ is open in $U$. A union of open sets is open, so $f^{-1}(V)$ is open in $U$, and $f$ is continuous. This is the gluing axiom, so $\mathcal{F}$ is a sheaf.

# Moving forward

Now that we have some idea about what presheaves and sheaves are, in the next part we will do some further examination of what these spaces of functions actually look like.
