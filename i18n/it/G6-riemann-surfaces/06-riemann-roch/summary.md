---
title: Riepilogo
source: content/G6-riemann-surfaces/06-riemann-roch/summary.md
source_hash: "e3247176"
translator: agent
reviewed_by: ""
---

- Per un divisore effettivo $D$, i differenziali a residui nulli e con poli di ordine al più $D(p) + 1$ formano uno spazio di dimensione $\deg D + g$. Le $2g$ condizioni di periodo danno la disuguaglianza di Riemann $l(D) \geq \deg D + 1 - g$ (@lem:rroc-second-kind, @thm:rroc-riemann-inequality).
- $H^1(D)$ è lo spazio delle code di Laurent modulo le code delle funzioni meromorfe. Quando si aggiunge un punto a $D$, oppure $l$ cresce di $1$ oppure $h^1$ cala di $1$ (@def:rroc-laurent-tail, @def:rroc-h1, @lem:rroc-add-point).
- $h^1(0) = g$. Una funzione con parti principali date esiste esattamente quando la somma dei residui di $r_p \, \omega$ è $0$ per ogni differenziale olomorfo $\omega$ (@prop:rroc-h1-zero, @cor:rroc-mittag-leffler).
- Riemann-Roch, prima forma: $h^1(D)$ è finito, e $l(D) - h^1(D) = \deg D + 1 - g$ (@thm:rroc-first-form).
- Dualità di Serre: attraverso i residui, lo spazio $\Omega(D)$ dei differenziali con $\operatorname{div} \omega \geq D$ è duale di $H^1(D)$. Quindi $h^1(D) = l(K - D)$ (@def:rroc-residue-pairing, @thm:rroc-serre-duality).
- Il teorema di Riemann-Roch: $l(D) - l(K - D) = \deg D + 1 - g$ per ogni divisore $D$ (@thm:rroc-riemann-roch).
- $l(K) = g$. Se $\deg D > 2g - 2$, allora $l(D) = \deg D + 1 - g$ (@prop:rroc-canonical, @prop:rroc-large-degree).
- Ogni superficie compatta di genere $0$ è biolomorfa a $\mathbb{P}^1$. Ogni superficie compatta di genere $1$ è biolomorfa a una cubica piana liscia $y^2 = x^3 + Ax + B$ (@thm:rroc-genus-zero, @prop:rroc-genus-one-cubic).
- Su una curva piana liscia di grado $d \geq 3$ tutti i differenziali olomorfi sono della forma $P \, dx/f_y$ con $\deg P \leq d - 3$. Nessuna di queste curve è $\mathbb{P}^1$ (@prop:rroc-plane-differentials, @prop:rroc-cubic-genus).
- Teorema di Clifford: se $l(D) > 0$ e $l(K - D) > 0$, allora $2(l(D) - 1) \leq \deg D$ (@prop:rroc-clifford).
- In ogni punto ci sono $g$ lacune, e $n$ è una lacuna esattamente quando un differenziale olomorfo ha ordine $n - 1$ in quel punto. I pesi dei punti di Weierstrass hanno somma $g^3 - g$ (@def:rroc-gap, @prop:rroc-gaps, @def:rroc-weierstrass-point, @thm:rroc-weierstrass-weight, @alg:rroc-semigroup).
- Su una superficie iperellittica i punti di Weierstrass sono i $2g + 2$ punti di ramificazione dell'applicazione in $\mathbb{P}^1$, ognuno di peso $g(g - 1)/2$. La quartica di Fermat ha $12$ punti di Weierstrass di peso $2$, e la quartica di Klein $24$ di peso $1$ (@prop:rroc-hyperelliptic-weierstrass, @ex:rroc-fermat, @ex:rroc-klein).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $W(D)$ | per $D \geq 0$, i differenziali a residui nulli e con poli di ordine al più $D(p) + 1$ nei punti di $D$ | @sec:rroc-inequality |
| $r(D)$ | il rango dei periodi dei differenziali in $W(D)$ | @sec:rroc-inequality |
| $\mathcal{M}(X)$ | il campo delle funzioni meromorfe su $X$ | @sec:rroc-laurent-tails |
| $\mathcal{R}$, $\mathcal{R}(D)$ | le famiglie di germi di funzioni meromorfe, e quelle con $\operatorname{ord}_p r_p \geq -D(p)$ | @sec:rroc-laurent-tails |
| $\mathcal{T}(D)$ | lo spazio dei divisori di code di Laurent per $D$ | @sec:rroc-laurent-tails |
| $H^1(D)$, $h^1(D)$ | la prima coomologia di $D$, e la sua dimensione | @sec:rroc-laurent-tails |
| $\Omega(D)$ | i differenziali con $\operatorname{div} \omega \geq D$, e $0$ | @sec:rroc-serre-duality |
| $\langle r, \omega \rangle$ | la somma dei residui di $r_p \, \omega$ | @sec:rroc-serre-duality |
| $w(p)$ | il peso del punto $p$ | @sec:rroc-weierstrass |
| $W_z$ | il wronskiano di una base di $\Omega(X)$ nella carta $z$ | @sec:rroc-weierstrass |
