---
title: Riepilogo
source: content/P1-probability/09-generating-functions-and-transforms/summary.md
source_hash: "84cbaed9"
translator: agent
reviewed_by: ""
---

- La fgp di un conteggio $X$ è $G_X(s) = \mathbb{E}[s^X] = \sum_k \mathbb{P}(X = k) s^k$ (@def:pgf). Converge per $|s| \le 1$, i suoi coefficienti sono le probabilità e determina la legge. La media è $G'(1)$ e $\operatorname{Var}(X) = G''(1) + G'(1) - G'(1)^2$ (@prop:gf-pgf-moments).
- La fgp di una somma di conteggi indipendenti è il prodotto delle fgp (@thm:pgf-sum-independent). Una somma con un numero casuale $N$ di termini ha fgp $G_N \circ G_X$ (@prop:gf-random-sum).
- In un processo di ramificazione la generazione $n$ ha fgp $G_n$, la $n$-esima iterata della fgp della legge di discendenza (@def:branching-process). La probabilità di estinzione è il più piccolo punto fisso di $G$ in $[0, 1]$ ed è 1 esattamente quando $\mu \le 1$, se $p_1 < 1$ (@thm:extinction-probability).
- La fgm di una variabile aleatoria è $M_X(t) = \mathbb{E}[e^{tX}]$ (@def:mgf). Per una legge normale è $e^{\mu t + \sigma^2 t^2/2}$ (@prop:mgf-normal).
- Se la fgm è finita in un intorno di 0, allora è la serie $\sum_n \mathbb{E}[X^n] t^n / n!$ e $M_X^{(n)}(0) = \mathbb{E}[X^n]$ (@thm:mgf-moments).
- La fgm di una somma di variabili indipendenti è il prodotto delle fgm (@thm:mgf-sum-independent). Una fgm finita in un intorno di 0 determina la legge (@thm:mgf-uniqueness, dimostrata in P3). I momenti non determinano sempre una legge (@ex:gf-lognormal).
- La fgm maggiora le code: $\mathbb{P}(X \ge a) \le e^{-ta} M_X(t)$ per $t > 0$ (@sec:gf-forward).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $G_X(s)$ | la funzione generatrice delle probabilità di un conteggio $X$ | @sec:gf-pgf |
| $M_X(t)$ | la funzione generatrice dei momenti di $X$ | @sec:gf-mgf |
