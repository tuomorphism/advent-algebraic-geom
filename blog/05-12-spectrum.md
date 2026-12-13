---
title: Days 5th to 12th - Ringed spaces and spectrum of a ring.
publishDate: 2026-12-13
---

# Introduction

Hello again! Christmas is getting nearer and our adventure in Algebraic Geometry as well. Unfortunately I have fallen of the wagon, so here in this one posting we will go through the days 5.12. - 12.12.

To recap, in the previous parts we have seen the definition of a germ and a stalk, we also saw how germs have natural operations on them and that a stalk is a local ring.
Now we will examine the germ and stalk as a sheaf, then talk about how we can inverse the process of spaces and functions. By this inversion, I mean that previously we have looked at a space and then found the appropriate functions on that space, the big idea soon will be to first look at some functions, namely polynomials, and then defining the space based on them.

# Sheaves of rings

Let $\mathcal{F}$ be a sheaf of rings on some base space $X$. Then for each $\mathcal{F}(U)$ we have a ring and the restriction maps are a ring homomorphisms.
For example, we could have the ring of smooth functions, with ring operations defined pointwise on the functions.

# Ringed spaces

For a topological space $X$ a sheaf of rings on $\mathcal{O}_X$ that space, we can define a __ringed space__ $(X, \mathcal{O}_X)$. For example, for $\mathbb{R}^n$ we can examine the smooth functions on that. For a ringed space, we say that $\mathcal{O}_X$ is the __structure sheaf__ of that space. The sections of that space are known as __functions__ of that space.

# Spectrum of a ring

We define the __spectrum__ of a ring, denoted as $\text{Spec } R$ as the set (later we will endow with a topology) of prime ideals of ring $R$. Also, we will now call elements $a \in R$ _functions_ on $\text{Spec} A$ and the value of a function at point $[p] \in \text{Spec} R$ is defined as $a \ (\text{mod } p)$. Note that we denote by $[p]$ the prime ideal $p$, when it is an element of the spectrum, since $p$ is just the prime ideal of $R$, to hopefully avoid confusion.

# Ideals, prime ideals and maximal ideals

Maybe a quick recap of rings, ideals, and specific types of ideals could be in order before we go any further.

A ring $R$ is an algebraic object with a base set, and two binary operations, let's call these operations $+$ and $*$ respectively. A ring by definition acts as an Abelian group under $+$ and furthermore it is a _monoid_ under $*$, namely fulfilling these axioms

$$
\begin{align*}
(f * g) * h &= f * (g * h) \ ( \text{associativity under } * ) \\
e_* * f = f * e_* &= f \ \text{ for some multiplicative identity element } e_* \\
(f + g) * h = (f * h) + (g * h)&, \ f * (g + h) = (f * g) + (f * h)
\end{align*}
$$

for all $f, g, h \in R$. Note that in general, the identity elements for the operations are different.

An ideal $I \subseteq R$ is a subset of ring $R$, which is a subgroup of $R$ under the additive operation and is closed under (left)multiplication by any element $r \in R$. These also imply that $0 \in I$ for any ideal. A __prime ideal__ is an ideal $p \subsetneq R$ which has the property that if $f*g \in p$, then either $f \in p$ or $g \in p$. Note that a prime ideal cannot be the whole ring. A maximal ideal $M \subseteq R$ is simply the one containing any other proper ideal with the same elements, in other words, you could not add elements to $M$ without it being no longer a proper ideal.

# Zarinski topology.

Okay, so before we go into examples, we should finally endow the space $\text{Spec } R$ with some topology. Let us first define a set of vanishing points

$$
V(S) = \set{[p] \in \text{Spec } R \vert \ S \subset p}
$$
for set subset $S$ of ring $R$. Note that this means that the set is those points of $S$ which belong to some prime ideal $p \subset R$.

We can then define a topology on the spectrum of a ring $R$ by defining that $V(S)$ is closed for all subsets $S$ of the ring. In other words, the topology on the spectrum is formed by considering all those sets closed which are formed by vanishing points. This topology is known as the __Zarinski topology__.

# Recap

So now we have defined this set of prime ideals, and given it some structure, In the next part, we will examine examples and start to actually do computations.