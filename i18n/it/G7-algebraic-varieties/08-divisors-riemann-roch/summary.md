---
title: Riepilogo
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/summary.md
source_hash: "33a6204d"
translator: agent
reviewed_by: ""
---

- Ogni applicazione razionale da una curva proiettiva liscia a una varietà proiettiva è un morfismo (@prop:cdiv-extend). Ogni campo finitamente generato di grado di trascendenza $1$ su $k$ è il campo delle funzioni di una curva proiettiva liscia, a meno di isomorfismo (@thm:cdiv-model).
- Un morfismo non costante di grado $n$ ha $n$ punti in ogni fibra, contati con gli indici di ramificazione (@thm:cdiv-degree). Quindi il divisore di una funzione ha grado $0$ (@cor:cdiv-degree-zero).
- Il difetto $\deg D + 1 - l(D)$ è limitato superiormente, e il suo valore massimo è il genere $g$. Per $\deg D$ sufficientemente grande il difetto è uguale a $g$ (@thm:cdiv-riemann).
- L'indice di specialità $i(D) = l(D) - \deg D - 1 + g$ è il numero di condizioni indipendenti sulle parti polari (@prop:cdiv-index). Le forme lineari sulle ripartizioni in $\Omega$ formano uno spazio di dimensione $1$ su $k(C)$ (@prop:cdiv-dual), e i loro divisori sono la classe canonica.
- Il teorema di Riemann-Roch: $l(D) - l(K - D) = \deg D + 1 - g$ (@thm:cdiv-riemann-roch). Quindi $l(K) = g$ e $\deg K = 2g - 2$, e $l(D) = \deg D + 1 - g$ se $\deg D \ge 2g - 1$ (@cor:cdiv-canonical-degree).
- Se $\deg D \ge 2g + 1$, allora $\varphi_D$ immerge la curva in uno spazio proiettivo (@prop:cdiv-large-degree). Le curve di genere $0$ sono isomorfe a $\mathbb{P}^1$, e le curve di genere $1$ alle cubiche piane lisce (@prop:cdiv-low-genus).
- In caratteristica $0$ i residui di un differenziale hanno somma $0$ (@prop:cdiv-residues), e i divisori dei differenziali non nulli sono i divisori canonici (@prop:cdiv-canonical).
- Una curva piana liscia di grado $d$ ha genere $(d - 1)(d - 2)/2$ (@thm:cdiv-plane-genus).
- In caratteristica $0$ un morfismo $C \to C'$ di grado $n \ge 1$ dà $2g(C) - 2 = n(2g(C') - 2) + \sum_p(e_p - 1)$ (@thm:cdiv-hurwitz).
- Su $\mathbb{C}$ il genere è il numero di manici della superficie di Riemann (@prop:cdiv-link).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{ord}_p f$ | l'ordine di $f$ nel punto $p$ | @sec:cdiv-curves |
| $\operatorname{div} f$ | il divisore della funzione $f$ | @sec:cdiv-degree |
| $n_p(D)$ | il coefficiente di $p$ nel divisore $D$ | @sec:cdiv-degree |
| $e_p$ | l'indice di ramificazione in $p$ | @sec:cdiv-degree |
| $D \sim E$ | $D - E$ è il divisore di una funzione | @sec:cdiv-degree |
| $\operatorname{Cl}(C)$ | il gruppo delle classi di divisori, con la parte $\operatorname{Cl}^0(C)$ di grado $0$ | @sec:cdiv-degree |
| $L(D)$ | lo spazio di Riemann-Roch: le funzioni $f$ con $\operatorname{div} f + D \ge 0$, e $0$ | @sec:cdiv-spaces |
| $l(D)$ | la dimensione di $L(D)$ | @sec:cdiv-spaces |
| $\lvert D\rvert$ | il sistema lineare dei divisori effettivi $E \sim D$ | @sec:cdiv-spaces |
| $\varphi_D$ | l'applicazione in uno spazio proiettivo data da una base di $L(D)$ | @sec:cdiv-spaces |
| $s(D)$ | il difetto $\deg D + 1 - l(D)$ | @sec:cdiv-riemann |
| $g$ | il genere | @sec:cdiv-riemann |
| $\mathcal{R}$ | le ripartizioni | @sec:cdiv-repartitions |
| $\mathcal{R}(D)$ | le ripartizioni i cui poli sono consentiti da $D$ | @sec:cdiv-repartitions |
| $i(D)$ | l'indice di specialità | @sec:cdiv-repartitions |
| $\Omega(D)$ | le forme lineari sulle ripartizioni che sono $0$ su $\mathcal{R}(D)$ e su $k(C)$ | @sec:cdiv-repartitions |
| $\Omega$ | l'unione degli spazi $\Omega(D)$ | @sec:cdiv-repartitions |
| $K$ | un divisore canonico | @sec:cdiv-repartitions |
| $\operatorname{Res}_p\omega$ | il residuo di $\omega$ in $p$ | @sec:cdiv-differentials |
