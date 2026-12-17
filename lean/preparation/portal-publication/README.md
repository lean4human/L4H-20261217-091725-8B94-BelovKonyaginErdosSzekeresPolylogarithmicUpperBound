# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Belov–Konyagin upper bound for the logarithm of the Erdős–Szekeres product extremum

## Original statement

    For each allowed exponent tuple, let its unit-circle maximum modulus be $M$. Let $F(n)$ be the infimum of these maxima over the allowed tuples of length $n$.
    
    $$
    M(a_1,\ldots,a_n)=\sup_{|z|=1}\left|\prod_{i=1}^{n}(1-z^{a_i})\right|,
    \qquad
    F(n)=\inf_{1\le a_1\le\cdots\le a_n}M(a_1,\ldots,a_n).
    $$
    
    The inner supremum is attained on the unit circle. Prove that there exist a real constant $C>0$ and an integer $N\ge 1$ such that every integer $n\ge N$ satisfies
    
    $$
    |\log F(n)|\le C(\log n)^4.
    $$

## Source or original work

    A. S. Belov and S. V. Konyagin, An estimate of the free term of a non-negative trigonometric polynomial with integer coefficients, Izvestiya: Mathematics 60 (6), 1996, 1123–1182. Printed p. 1129 (PDF p. 7), Corollary 0.3, following the comparison with the trigonometric-polynomial extremum and Theorem 0.5, part 2, equation (0.42).

## Definitions and assumptions

    Let $n\ge 1$ be an integer and let $z\in\mathbb C$. The exponents $a_1,\ldots,a_n$ are positive integers and may repeat. Any tuple can be sorted into nondecreasing order without changing the product. The logarithm is natural.
