---
title: Riepilogo
source: content/A8-representations-of-finite-groups/07-burnside-paqb/summary.md
source_hash: "94e47b5b"
translator: agent
reviewed_by: ""
---

- Un intero algebrico è una radice di un polinomio monico in $\mathbb{Z}[x]$. Un numero lo è esattamente quando la moltiplicazione per esso manda in sé uno $\mathbb{Z}$-modulo finitamente generato che contiene $1$ (@def:bpq-algebraic-integer, @prop:bpq-module-criterion).
- Gli interi algebrici formano un anello, un intero algebrico razionale è un intero, e i valori dei caratteri sono interi algebrici (@thm:bpq-ring, @prop:bpq-rational, @prop:bpq-character-values).
- I caratteri centrali $\omega_\chi(C) = |C|\chi(g)/\chi(1)$ sono interi algebrici, quindi $\chi(1)$ divide $|G|$, e anche $[G : Z(G)]$ (@prop:bpq-central-integral, @thm:bpq-degree-divides, @cor:bpq-center-degree).
- Le somme sulle radici dell'unità primitive sono intere, e una media di radici dell'unità le cui compagne sono interi algebrici è $0$ oppure ha valore assoluto $1$ (@prop:bpq-primitive-sums, @lem:bpq-average).
- Se $\gcd(|C|, \chi(1)) = 1$, allora $\chi(g) = 0$ oppure $|\chi(g)| = \chi(1)$ (@thm:bpq-class-lemma). Un gruppo con una classe di dimensione $p^k > 1$ non è semplice (@thm:bpq-prime-power-class).
- Ogni gruppo di ordine $p^aq^b$ è risolubile (@thm:bpq-burnside).
- Il nucleo di un gruppo di Frobenius è un sottogruppo normale con il complemento $H$, ottenuto come intersezione dei nuclei dei caratteri $\theta_\psi$ (@thm:bpq-frobenius-kernel).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{Z}[\alpha]$ | l'anello dei numeri $f(\alpha)$ con $f$ polinomio a coefficienti interi | @sec:bpq-integers |
| $\omega_\chi(C)$ | lo scalare per cui la somma di classe di $C$ agisce nella rappresentazione di $\chi$, cioè la dimensione di $C$ per $\chi(g)/\chi(1)$ | @sec:bpq-degrees |
| $r_n(k)$ | la somma delle potenze $k$-esime delle radici primitive $n$-esime dell'unità | @sec:bpq-class-lemma |
| $\alpha_j$ | una compagna di una media $\alpha$ di radici dell'unità, con ogni radice elevata alla potenza $j$ | @sec:bpq-class-lemma |
| $\theta_\psi$ | il carattere irriducibile di un gruppo di Frobenius che estende il carattere $\psi$ del complemento | @sec:bpq-frobenius |
