---
title: Riepilogo
source: content/F5-computability/13-hilberts-tenth-problem/summary.md
source_hash: "668470c1"
translator: agent
reviewed_by: ""
---

- Un insieme diofanteo è l'insieme dei parametri per cui un'equazione polinomiale a coefficienti interi ammette una soluzione in $\mathbb{N}$. Tali insiemi sono chiusi rispetto a $\vee$, $\wedge$ ed $\exists$ (@def:mrdp-diophantine, @prop:mrdp-closure, @fig:mrdp-examples).
- Gli insiemi diofantei sono r.e. e il teorema MRDP dà il viceversa. Quindi il decimo problema di Hilbert non ha un algoritmo, ed esistono un'equazione universale e un polinomio per i primi (@thm:mrdp-ce, @thm:mrdp-mrdp, @thm:mrdp-tenth, @prop:mrdp-primes).
- Le soluzioni di $x^2 - (a^2 - 1) y^2 = 1$ sono le successioni di Pell. Le loro congruenze e il lemma di discesa permettono di recuperare un indice dai resti (@def:mrdp-pell-sequence, @thm:mrdp-pell-solutions, @prop:mrdp-congruences, @prop:mrdp-step-down).
- $y = y_k(a)$ e $m = n^k$ sono relazioni diofantee, e lo sono anche i coefficienti binomiali, i fattoriali, i prodotti e $\preceq$ (@thm:mrdp-exponential, @prop:mrdp-binomial).
- Il teorema cinese dei resti racchiude un $\forall$ limitato in un solo numero (@thm:mrdp-bounded, @cor:mrdp-bounded).
- Due dimostrazioni del teorema MRDP: per induzione sulle formule limitate, e tramite le cifre dell'esecuzione di una macchina a registri (@prop:mrdp-register, @alg:mrdp-arithmetize).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $x_n(a)$, $y_n(a)$ | le successioni di Pell, $x_n + y_n \sqrt{a^2 - 1} = (a + \sqrt{a^2 - 1})^n$ | @sec:mrdp-pell |
| $a \preceq b$ | ogni cifra binaria $1$ di $a$ è una cifra $1$ di $b$ | @sec:mrdp-exponential |
