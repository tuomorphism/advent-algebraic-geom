---
title: Day 2 - Sheaves
publishDate: 2026-12-02
---

# Introduction

In the first part of the advent calendar (maybe we can call this the "AlgGeo Calendar" ?? :D), we defined a __presheaf__. We also saw an example of a presheaf of constant functions. In this part we define a __sheaf__ and note that the previous example does not fit into that definition, without any modifications.

# Sheaf

A sheaf $\mathcal{F}$ is a presheaf (obviously :D), with some additional requirements. Informally, a sheaf is a mapping of open sets to sets (or later as we see rings or groups) with the ability to "glue" functions together, and also the ability to "recognize" functions from small patches. Let $\{U_i\}_{i \in I}$ be an open cover of $U$. 

Formally, for a sheaf it must hold that:

$$
\begin{aligned}
\forall i \in I: \exists f_i \in \mathcal{F}(U_i) \text{ such that } f_i\vert_{U_i \cap U_j} = f_j\vert_{U_i \cap U_j} \text{ for all } i, j &\implies \text{ there exists a function } f \in \mathcal{F}(U) : \operatorname{res}_{U, U_i} f = f_i \text{ for all } i \in I. \\
f, g \in \mathcal{F}(U) \text{ and } f\vert_{U, U_i} = g\vert_{U, U_i}  \text{ for all } i \in I &\implies f = g.
\end{aligned}
$$

# Non-example

The presheaf from the previous part is not a sheaf, this can be found by considering that $X = (0, 1) \cup (1, 2)$ so a natural open cover is $U_1 = (0, 1), U_2 = (1, 2)$. 

Then if we have a section $f_1(x) = 0, f_2(x) = 1, f_1 \in \mathcal{F}(U_1), f_2 \in \mathcal{F}(U_2)$, we can observe that $f_1 \neq f_2$. This fails the "gluing" axiom of the sheaf, since we cannot glue together the different patches to create a function (a section) on the whole space.

# Hope for the future?

But maybe, in the next part, we can find some other example of a presheaf, which is actually a sheaf as well.