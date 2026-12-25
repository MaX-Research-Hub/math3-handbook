---
title: Riepilogo
source: content/N1-calculus/02-sequences/summary.md
source_hash: "4045667f"
translator: agent
reviewed_by: ""
---

- Una successione è una funzione sui numeri naturali. Le sue code decidono se converge, e un numero finito di termini non ne cambia il limite.
- $a_n \to L$ significa: per ogni $\varepsilon > 0$ esiste un $N$ tale che $\lvert a_n - L \rvert < \varepsilon$ per ogni $n \ge N$ (@def:sequence-limit). Per dimostrare che $a_n \to L$ non vale, trova un $\varepsilon$ per cui nessun $N$ funziona.
- Il limite è unico (@thm:limit-unique) e una successione convergente è limitata (@prop:convergent-bounded).
- I limiti rispettano somme, prodotti e quozienti con denominatore di limite non nullo (@thm:limit-algebra). Le regole richiedono che i limiti delle parti esistano.
- I limiti conservano le disuguaglianze deboli, non quelle strette (@prop:limit-preserves-le). Una successione compresa tra due successioni con lo stesso limite ha quel limite (@thm:squeeze).
- $r^n \to 0$ per $\lvert r \rvert < 1$ (@prop:geometric-sequence-limit), $\sqrt[n]{c} \to 1$, $\sqrt[n]{n} \to 1$ e $n^k/r^n \to 0$ per $r > 1$. La disuguaglianza di Bernoulli e il teorema binomiale danno le stime.
- $a_n \to \infty$ significa che ogni soglia $M$ viene superata definitivamente (@def:tends-to-infinity). Una successione non limitata non tende per forza all'infinito, e per $\infty - \infty$ e $0 \cdot \infty$ non esiste una regola.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lim_{n \to \infty} a_n$ | il limite di una successione convergente | @sec:seq-limit-definition |
| $(a_n) \to L$ | tende a: la successione tende al suo limite | @sec:seq-limit-definition |
| $\infty$ | infinito, nel limite di una successione che tende all'infinito; non è un numero reale | @sec:seq-infinity |
