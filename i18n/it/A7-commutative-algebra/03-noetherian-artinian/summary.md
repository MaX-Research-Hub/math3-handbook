---
title: Riepilogo
source: content/A7-commutative-algebra/03-noetherian-artinian/summary.md
source_hash: "1a3beceb"
translator: agent
reviewed_by: ""
---

- I quozienti, le localizzazioni, le algebre finitamente generate e i prodotti finiti di anelli noetheriani sono noetheriani (@prop:nart-stability). In un anello noetheriano, l'induzione noetheriana dimostra una proprietà per tutti gli ideali con un solo passo (@prop:nart-noetherian-induction).
- In un anello noetheriano una potenza di $\operatorname{rad}(I)$ è contenuta in $I$, e il nilradicale è nilpotente (@prop:nart-radical-power). Questa proprietà non vale in $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$.
- Teorema di Cohen: un anello è noetheriano quando i suoi ideali primi sono finitamente generati (@thm:nart-cohen). Un anello i cui ideali primi sono principali è un anello a ideali principali (@prop:nart-principal-primes).
- In un anello artiniano ogni ideale primo è massimale (@prop:nart-primes-maximal), gli ideali massimali sono in numero finito (@prop:nart-finite-maximal) e il nilradicale, cioè la loro intersezione, è nilpotente (@cor:nart-artinian-radical).
- Se un prodotto di ideali massimali è $0$, allora l'anello è noetheriano esattamente quando è artiniano, e in tal caso ha lunghezza finita (@lem:nart-chain-length).
- Teorema di Akizuki: un anello è artiniano esattamente quando è noetheriano e ogni ideale primo è massimale (@thm:nart-akizuki).
- Un anello artiniano è il prodotto delle sue localizzazioni nei suoi ideali massimali, che sono in numero finito, e questa scomposizione in anelli locali è unica (@thm:nart-structure). Ha $2^r$ idempotenti, dove $r$ è il numero degli ideali massimali.
- Un anello locale artiniano $(A, \mathfrak{m}, k)$ soddisfa $\mathfrak{m}^n = 0$ e $\ell(A) = \sum_i \dim_k \mathfrak{m}^i/\mathfrak{m}^{i + 1}$ (@prop:nart-local-length).
- Un'algebra finita su un campo $k$ ha $\dim_k A = \sum_i \ell(A_{\mathfrak{m}_i}) [A/\mathfrak{m}_i : k]$ (@prop:nart-finite-algebra).
- Un anello noetheriano è artiniano esattamente quando il suo spettro è finito e discreto (@cor:nart-discrete).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\ell(M)$ | la lunghezza di un modulo $M$, la lunghezza di una serie di composizione | @sec:nart-akizuki |
| $(P : a)$ | l'ideale degli $x$ tali che $xa$ sta in $P$ | @sec:nart-cohen |
| $(A, \mathfrak{m}, k)$ | un anello locale $A$ con ideale massimale $\mathfrak{m}$ e campo residuo $k$ | @sec:nart-local |
