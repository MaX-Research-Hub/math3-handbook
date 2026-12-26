---
title: Riepilogo
source: content/A5-galois-theory/08-radicals/summary.md
source_hash: "03d92aed"
translator: agent
reviewed_by: ""
---

- La formula di Cardano esprime una radice di $x^3 + px + q$ come $u + v$, dove $u^3 = -q/2 + d$ con $d^2 = q^2/4 + p^3/27$, e $v = -p/(3u)$ (@prop:kumm-cardano, @alg:kumm-cardano). Per $x^3 - 15x - 4$ la radice 4 è $(2 + i) + (2 - i)$, una somma di radici cubiche di $2 \pm 11i$ (@ex:kumm-bombelli).
- Ogni passo di una torre radicale aggiunge una radice $n$-esima di un elemento del passo precedente. Un polinomio $f$ è risolubile per radicali su $K$ quando un campo di spezzamento di $f$ è contenuto nella cima di una torre radicale (@def:kumm-radical-extension, @def:kumm-solvable-radicals). La chiusura normale di un'estensione radicale è radicale (@prop:kumm-radical-galois-closure).
- Se $K$ contiene una radice primitiva $n$-esima dell'unità, allora aggiungere una radice di $x^n - a$ dà un'estensione di Galois. Il suo gruppo si immerge in $\mathbb{Z}/n$, quindi è ciclico di ordine che divide $n$ (@thm:kumm-pure). Una tale estensione è un'estensione di Kummer (@def:kumm-kummer). Su $\mathbb{Q}$, il gruppo di $x^5 - 2$ è $F_{20}$, il gruppo delle applicazioni $k \mapsto ak + b$ di $\mathbb{Z}/5$ (@prop:kumm-x5-minus-2).
- La risolvente di Lagrange $(\zeta, \theta) = \sum_k \zeta^k\sigma^k(\theta)$ viene moltiplicata per $\zeta^{-1}$ sotto $\sigma$, quindi la sua potenza $n$-esima appartiene a $K$ (@def:kumm-resolvent). Con l'indipendenza dei caratteri questo dimostra il viceversa: un'estensione ciclica di grado $n$ di un campo che contiene le radici $n$-esime dell'unità è $K(\beta)$ con $\beta^n \in K$ (@thm:kumm-cyclic).
- In un'estensione di Galois la norma è il prodotto delle coniugate (@prop:kumm-norm-product). Teorema 90 di Hilbert: in un'estensione ciclica con generatore $\sigma$, un elemento ha norma 1 esattamente quando è $\gamma/\sigma(\gamma)$ (@thm:kumm-hilbert90). Per $\mathbb{Q}(i)$ ciò dà tutti i punti razionali della circonferenza goniometrica e tutte le terne pitagoriche (@prop:kumm-pythagorean).
- In caratteristica $p$ le estensioni cicliche di grado $p$ sono generate da radici di $x^p - x - a$, le estensioni di Artin-Schreier (@prop:kumm-artin-schreier).
- Criterio di Galois: in caratteristica 0, $f$ è risolubile per radicali esattamente quando il gruppo di Galois del suo campo di spezzamento è risolubile (@thm:kumm-criterion). Ogni polinomio di grado al più 4 è risolubile per radicali.
- Per il polinomio di terzo grado le risolventi $r_1, r_2$ soddisfano $r_1r_2 = -3p$ e $r_1^3 + r_2^3 = -27q$, e i passi della formula di Cardano seguono $S_3 \supset A_3 \supset 1$ (@thm:kumm-cubic). Per il polinomio di quarto grado le somme a coppie $s_i$ hanno quadrati $-\theta_i$, le radici del polinomio di terzo grado $R$, e i passi seguono $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$ (@thm:kumm-quartic, @alg:kumm-ferrari).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $N_{L/K}(\beta)$ | la norma di $\beta$, il determinante della moltiplicazione per $\beta$ | @sec:kumm-hilbert90 |
