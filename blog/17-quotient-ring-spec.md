---
title: "Day 17 - Quotient ring spectrum"
publishDate: 2026-12-18
---

# Introduction

We will continue with our example quotient ring from the previous part $\mathbb{C}[x, y]/(x^3-y^2+x-3) = R$, let $h = x^3-y^2+x-3, I = (h)$.

Previously, we saw what the elements of that ring look like and established a relationship between the prime ideals of a ring $A$ containing $I$ and the quotient ring prime ideals of $A/I$.

In this part, we will examine $\mathrm{Spec} \ R$.

# Spectrum

As the definition of a spectrum is the set of prime ideals, we need to find the prime ideals of this quotient ring. Using the correspondence, those are the prime ideals of $\mathbb{C}[x, y]$ which contain the prime ideal $\mathfrak{p}$. Those are exactly the prime ideals which contain $h(x, y) = x^3-y^2+x-3$.


First, let's check the zero ideal $(0)_{\mathbb{C}[x,y]} \subset \mathbb{C}[x, y]$. Since $h(x, y) = x^3 - y^2 + x - 3$ is not the zero polynomial, we have $h \notin (0)_{\mathbb{C}[x,y]}$, so it does not contain $I$. By the Correspondence Theorem, $(0)_{\mathbb{C}[x,y]}$ is thrown out and does not give a prime ideal of $R$.

Next, let $\mathfrak{p} = (f)$ be a principal prime ideal of $\mathbb{C}[x, y]$, where $f \in \mathbb{C}[x, y]$ is an irreducible polynomial. For $(f)$ to contain $I = (h)$, we must have $h \in (f)$, which means$$h(x, y) = f(x, y)\,q(x, y)$$ for some polynomial $q(x, y) \in \mathbb{C}[x, y]$. 

Because $h(x, y)$ is itself irreducible, its only non-unit divisors are nonzero constant multiples of $h$ (units times $h$). Thus $(f) = (h) = I$.So the only principal prime ideal of $\mathbb{C}[x, y]$ containing $I$ is $\mathfrak{p} = I$ itself. Under the canonical map $\pi : \mathbb{C}[x, y] \to R$, this ideal maps to the zero ideal of the quotient ring:$$\pi(I) = (\bar{0}) \subset R.$$

Note the difference between the first two sections, in the first part, we considered the zero ideal of the polynomial ring $\mathbb{C}[x, y]$ and in the second section we note that the generator of any irreducible polynomial generates the zero ideal in the quotient ring.

We then need to finally consider ideals of form $(x - a, y - b)$. To find out if they contain $h(x, y)$, we note that

$$
\begin{align*}
h(x, y) \in (x - a, y - b) \iff h(a, b) = 0 &\iff a^3 - b^2 + a - 3 = 0 \\
&\iff b^2 = a^3 + a -3
\end{align*}
$$ 

Each of those  solutions (a, b), under the canonical map $\pi$ corresponds to an prime ideal of $R$ of form $(\bar{x} - a, \bar{y} - b) \subset R$.

Putting it all together, we find that the spectrum of $R$ are 

$$
\begin{align*}
\mathrm{Spec} &\ \mathbb{C}[x, y]/(x^3-y^2+x-3) = \\
\set{(0)} &\cup \set{(\bar{x} - a, \bar{y} - b) : (a, b) \in \mathbb{C}^2, b^2 = a^3 + a -3} 
\end{align*}
$$

# Next

In the next part, we can take a look at the Zarinski topology of this quotient ring.