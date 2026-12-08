# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    OEIS A396798 and its fifth compositional iterate modulo 8

## Original statement

    Let $A(X)=\sum_{n\ge 1} a_nX^n\in\mathbb Z[[X]]$ be the unique series with zero constant term satisfying
    $$
    A(X)=X+A^{\circ 4}(X)\,A^{\circ 5}(X).
    $$
    Prove that the coefficient $[X^n]A^{\circ 5}(X)$ has residues $5,1,1,5$ modulo $8$, in that order and repeating from $n=2$. Equivalently, for every integer $j\ge0$, the degrees $4j+2,4j+3,4j+4,4j+5$ have residues $5,1,1,5$, respectively.

## Source or original work

    Paul D. Hanna, OEIS A396798, June 2026. The %C clause for the fifth iterate, “repeating (mod 8) for n > 1”, and %F, first paragraph and (1.a). Goyal proved the fifth-iterate statement in Corollary 3.2.

## Definitions and assumptions

    Here $A^{\circ 0}(X)=X$ and $A^{\circ(k+1)}(X)=A^{\circ k}(A(X))$. The dot implicit in the recurrence is ordinary formal power series multiplication. The coefficient index $n$ is its degree. The frozen Lean series takes each coefficient after it stabilizes under repeated application of the right-hand side, starting at the zero series.
