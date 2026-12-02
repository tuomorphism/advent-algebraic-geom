---
title: Day 2 - Sheaves
publishDate: 2026-12-02
---

# Introduction

In the first part of the advent calendar (maybe we can call this the "AlgGeo Calendar" ?? :D), we defined a __presheaf__. We also saw an example of a presheaf of constant functions. In this part we define a __sheaf__ and note that the previous example does not fit into that definition, without any modifications.

# Sheaf

A sheaf $\mathcal{F}$ is a presheaf (obviously :D), with some additional requirements. Informally, a sheaf is a mapping of open sets to sets (or later as we see rings or groups) with the ability to "glue" functions together, and also the ability to "recognize" functions from small patches. Let $\{U_i\}_{i \in I}$ be an open cover of $U$. 

Below, $f|_{V}$ is shorthand for the restriction $\operatorname{res}_{U,V}(f)$. Formally, a sheaf must satisfy two axioms.

**Identity.** Sections that agree on every patch are equal: if $f, g \in \mathcal{F}(U)$, then

$$
f|_{U_i} = g|_{U_i} \text{ for all } i \in I \implies f = g.
$$

**Gluing.** Sections that agree on the overlaps can be glued: for every family $f_i \in \mathcal{F}(U_i)$ with

$$
f_i|_{U_i \cap U_j} = f_j|_{U_i \cap U_j} \text{ for all } i, j \in I,
$$

there exists $f \in \mathcal{F}(U)$ with $f|_{U_i} = f_i$ for all $i \in I$.

# Non-example

The presheaf from the previous part is not a sheaf, this can be found by considering that $X = (0, 1) \cup (1, 2)$ so a natural open cover is $U_1 = (0, 1), U_2 = (1, 2)$. 

Take the sections $f_1 = 0 \in \mathcal{F}(U_1)$ and $f_2 = 1 \in \mathcal{F}(U_2)$. Since $U_1 \cap U_2 = \emptyset$, they trivially agree on the overlap, so the gluing axiom demands a section $f \in \mathcal{F}(X)$ with $f|_{U_1} = 0$ and $f|_{U_2} = 1$. The only function doing this is $0$ on $(0, 1)$ and $1$ on $(1, 2)$, which is not constant, so it is not in $\mathcal{F}(X)$. The "gluing" axiom fails: the patches glue to a function, just not to a section.

# Hope for the future?

But maybe, in the next part, we can find some other example of a presheaf, which is actually a sheaf as well.