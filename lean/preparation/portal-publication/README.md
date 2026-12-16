# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 889 on divergence of the maximum number of new prime factors

## Original statement

    Does $v_0(n)\to+\infty$ as $n\to\infty$? For each fixed bound, does every sufficiently large starting integer have an offset whose count exceeds the bound?

## Source or original work

    Paul Erdős and John L. Selfridge, Some problems on the prime factors of consecutive integers, Illinois Journal of Mathematics 11 (1967), no. 3, pp. 428–430. DOI 10.1215/ijm/1256054564. Printed p. 428, the conjecture immediately following the definition of the maximum over nonnegative offsets.

## Definitions and assumptions

    Let $n$ be a positive integer and $k$ a nonnegative integer. Let $v(n,k)$ count the distinct prime divisors of $n+k$ that divide none of the $n+i$ with $0\le i<k$. Equivalently, they are the prime divisors $p$ of $n+k$ with $p>k$. Put $v_0(n)=\max_{k\ge 0}v(n,k)$.
