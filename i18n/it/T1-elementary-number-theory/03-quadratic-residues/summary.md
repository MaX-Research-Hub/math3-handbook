---
title: Riepilogo
source: content/T1-elementary-number-theory/03-quadratic-residues/summary.md
source_hash: "057d795c"
translator: agent
reviewed_by: ""
---

- Un elemento invertibile $a$ modulo un primo dispari $p$ è un residuo quadratico se $x^2 \equiv a$ ha una soluzione, e un non residuo altrimenti. Esattamente metà degli elementi invertibili sono residui (@prop:qres-half): le potenze pari di una radice primitiva.
- Il simbolo di Legendre $\left(\frac{a}{p}\right)$ vale $1$, $-1$ oppure $0$. Il criterio di Eulero dà $\left(\frac{a}{p}\right) \equiv a^{(p-1)/2} \pmod p$ (@thm:qres-euler-criterion), quindi il simbolo richiede circa $2 \log_2 p$ moltiplicazioni (@alg:qres-legendre), e $\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$ (@prop:qres-multiplicative).
- $-1$ è un residuo esattamente quando $p \equiv 1 \pmod 4$, e $2$ esattamente quando $p \equiv \pm 1 \pmod 8$ (@thm:qres-supplements). Il lemma di Gauss dà il simbolo come $(-1)^{\mu}$ con un conteggio di multipli (@thm:qres-gauss-lemma). Esistono infiniti primi $p \equiv 1 \pmod 4$ (@prop:qres-primes-4k1).
- Per $p \equiv 3 \pmod 4$, $a^{(p+1)/4}$ è una radice quadrata di $a$. L'algoritmo di Tonelli-Shanks calcola le radici quadrate modulo ogni primo dispari con circa $(\log_2 p)^2$ moltiplicazioni, dato un non residuo (@thm:qres-tonelli-shanks).
- Completando il quadrato si risolve $ax^2 + bx + c \equiv 0$ con $1 + \left(\frac{D}{p}\right)$ soluzioni. Le radici si sollevano a $p^k$, e un $d$ dispari è un quadrato modulo $2^k$, $k \geq 3$, esattamente quando $d \equiv 1 \pmod 8$ (@prop:qres-mod-2k). Il numero di radici modulo $n$ è un prodotto sulle potenze di primi (@prop:qres-mod-n-count).
- $\sum_x \left(\frac{x^2 + a}{p}\right) = -1$ per $p \nmid a$ (@prop:qres-quadratic-sum), quindi $x^2 + y^2 \equiv a$ ha $p - \left(\frac{-1}{p}\right)$ soluzioni (@prop:qres-circle-count). Il più piccolo non residuo è un primo minore di $\sqrt p + 1$ (@prop:qres-least-nonresidue).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\left(\frac{a}{p}\right)$ | il simbolo di Legendre di $a$ modulo un primo dispari $p$, 1 per un residuo, $-1$ per un non residuo, 0 quando $p$ divide $a$ | @sec:qres-euler |
