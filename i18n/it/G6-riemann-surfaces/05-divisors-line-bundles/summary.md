---
title: Riepilogo
source: content/G6-riemann-surfaces/05-divisors-line-bundles/summary.md
source_hash: "e1f56c12"
translator: agent
reviewed_by: ""
---

- Un divisore è una somma finita di punti con coefficienti interi, e il suo grado è la somma dei coefficienti. Il divisore di una funzione non nulla su una superficie compatta ha grado $0$, e determina la funzione a meno di un fattore costante (@def:divl-divisor, @def:divl-degree, @def:divl-principal, @thm:divl-principal-degree).
- Due divisori sono linearmente equivalenti se differiscono per il divisore di una funzione. I divisori canonici formano una sola classe, di grado $2g - 2$ (@def:divl-linear-equivalence, @def:divl-canonical).
- Su $\mathbb{P}^1$ un divisore è principale esattamente quando il suo grado è $0$. Su $\mathbb{C}/\Lambda$ i suoi punti devono anche avere somma $0$, e $\operatorname{Cl}^0(\mathbb{C}/\Lambda)$ è isomorfo a $\mathbb{C}/\Lambda$ (@prop:divl-sphere-classes, @prop:divl-torus-classes).
- $L(D)$ è lo spazio delle funzioni $f$ tali che $\operatorname{div} f + D \geq 0$. La sua dimensione $l(D)$ dipende solo dalla classe di $D$, è $0$ per $\deg D < 0$ e al più $\deg D + 1$ per $\deg D \geq 0$ (@def:divl-space, @thm:divl-dimension-bound).
- Per $\deg D = d > 0$, $l(D)$ è $d + 1$ sulla sfera e $d$ su un toro. Su $y^2 = h(x)$ con $\deg h = 2g + 1$ le funzioni $x^i y^j$ con $j \leq 1$ e $2i + (2g + 1) j \leq n$ formano una base di $L(n \infty)$ (@prop:divl-sphere-spaces, @prop:divl-torus-spaces, @prop:divl-hyperelliptic-basis, @alg:divl-basis, @alg:divl-divisor).
- Il fibrato in rette $O(D)$ ha come funzioni di transizione i rapporti $f_i/f_j$ di equazioni locali. Le sue sezioni olomorfe sono $L(D)$, e $O(D) \cong O(E)$ esattamente quando $D \sim E$ (@def:divl-line-bundle, @def:divl-bundle-of-divisor, @thm:divl-bundle-divisor).
- Ogni fibrato in rette olomorfo su una superficie compatta ammette una sezione meromorfa non nulla, quindi è un fibrato $O(D)$. L'enunciato è dato senza dimostrazione (@thm:divl-meromorphic-section).
- Le sezioni di $K_X$ sono i differenziali. Su $\mathbb{P}^1$ il fibrato tautologico è $O(-1)$ e il fibrato canonico è $O(-2)$ (@prop:divl-canonical-bundle, @ex:divl-tautological, @ex:divl-canonical-sphere).
- Il grado di un fibrato in rette con una sezione meromorfa non nulla è $\frac{i}{2 \pi} \int_X \bar{\partial} \partial \log h$ per ogni metrica hermitiana $h$. La metrica di Fubini-Study dà $\deg O(1) = 1$ (@def:divl-bundle-degree, @thm:divl-degree-curvature, @prop:divl-fubini-study).
- Una base di $L(D)$ con $l(D) = n + 1 \geq 1$ definisce un'applicazione olomorfa $\varphi_D$ in $\mathbb{P}^n$. Se $|D|$ è privo di punti base, i pullback degli iperpiani sono i divisori di $|D|$. Su un toro $|3 [0]|$ dà un embedding come cubica liscia (@def:divl-linear-system, @thm:divl-linear-system-map, @prop:divl-torus-cubic).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Div}(X)$ | il gruppo dei divisori su $X$ | @sec:divl-divisors |
| $\deg(D)$ | il grado del divisore $D$, scritto anche $\deg D$; $\deg L$ è il grado di un fibrato in rette $L$ | @sec:divl-divisors |
| $D \ge E$ | il divisore $D - E$ non ha coefficienti negativi | @sec:divl-divisors |
| $\operatorname{div} f$ | il divisore di una funzione, di un differenziale o di una sezione di un fibrato in rette | @sec:divl-divisors |
| $D \sim E$ | $D$ ed $E$ sono linearmente equivalenti | @sec:divl-divisors |
| $\operatorname{Cl}(X)$ | il gruppo delle classi di divisori; $\operatorname{Cl}^0(X)$ è la parte di grado $0$ | @sec:divl-divisors |
| $K$ | un divisore canonico | @sec:divl-divisors |
| $S(D)$ | la somma dei punti di un divisore su $\mathbb{C}/\Lambda$ | @sec:divl-divisors |
| $L(D)$, $l(D)$ | lo spazio delle funzioni $f$ tali che $\operatorname{div} f + D \geq 0$, e la sua dimensione | @sec:divl-spaces |
| $O(D)$ | il fibrato in rette di $D$; su $\mathbb{P}^1$, $O(n) = O(n \infty)$ | @sec:divl-bundles |
| $K_X$ | il fibrato canonico di $X$ | @sec:divl-bundles |
| $\Theta$ | la curvatura $\bar{\partial} \partial \log h_i$ di una metrica hermitiana | @sec:divl-degree |
| $\lvert D \rvert$ | il sistema lineare completo di $D$ | @sec:divl-linear-systems |
| $\varphi_D$ | l'applicazione nello spazio proiettivo definita da una base di $L(D)$ | @sec:divl-linear-systems |
