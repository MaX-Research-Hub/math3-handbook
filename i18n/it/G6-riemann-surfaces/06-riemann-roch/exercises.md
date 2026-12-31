---
title: Esercizi
source: content/G6-riemann-surfaces/06-riemann-roch/exercises.md
source_hash: "fb7c5683"
translator: agent
reviewed_by: ""
---

Come nel testo, $X$ è una superficie di Riemann compatta di genere $g$ e $K$ un divisore canonico su $X$.

::: exercise exr:rroc-sphere-spaces {level=1}
Usa il @thm:rroc-riemann-roch per dimostrare che $l(D) = \max(0, \deg D + 1)$ per ogni divisore $D$ su $\mathbb{P}^1$.
:::

::: exercise exr:rroc-torus-terms {level=1}
Sia $X = \mathbb{C}/\Lambda$. Trova $l(K)$, $h^1(0)$, $h^1([0])$ e $h^1(-[0])$.
:::

::: exercise exr:rroc-sphere-gaps {level=1}
Sia $a \in \mathbb{C}$. Trova una base di $L(n [a])$ su $\mathbb{P}^1$ per $n \geq 0$. Deduci dalla @def:rroc-gap che in $[a]$ non ci sono lacune.
:::

::: exercise exr:rroc-h1-sphere {level=1}
1. Trova $h^1(n \infty)$ su $\mathbb{P}^1$ per ogni intero $n$.
2. Sia $D = -3 [0]$ su $\mathbb{P}^1$. Trova una base di $\Omega(D)$ e famiglie in $\mathcal{R}$ che rappresentano la base duale di $H^1(D)$.
:::

::: exercise exr:rroc-base-points {level=2}
1. Deduci $l(D) = \deg D + 1 - g$ per $\deg D > 2g - 2$ dal @thm:rroc-riemann-roch.
2. Sia $\deg D = 2g - 1$ e $p \in X$. Dimostra che $p$ è un punto base di $|D|$ se e solo se $D \sim K + p$. Supponi $g \geq 1$.
3. Deduci che la soglia $2g$ nella parte 2 della @prop:rroc-large-degree non può essere abbassato per $g \geq 1$.
:::

::: exercise exr:rroc-genus-one-degree-two {level=2}
Sia $g = 1$ e $p, q \in X$.

1. Dimostra che $X$ ammette una funzione meromorfa di grado $2$ i cui poli sono $p$ e $q$, o un polo doppio in $p$ se $p = q$.
2. Quanti punti di ramificazione ha una funzione di questo tipo?
:::

::: exercise exr:rroc-degree-one {level=2}
Sia $f$ una funzione meromorfa su $X$ con esattamente un polo $p$, di ordine $1$. Dimostra che $g = 0$ confrontando $l(np)$ con $\deg (np) + 1 - g$ per $n$ grande. Non usare il @cor:brc-simple-pole.
:::

::: exercise exr:rroc-gaps-seven {level=2}
Sia $X$ la superficie $y^2 = x^7 - 1$.

1. Trova le lacune e il peso in $\infty$ dagli ordini dei poli di $x$ e $y$.
2. Trova per ogni lacuna $n$ in $\infty$ un differenziale olomorfo di ordine $n - 1$ in $\infty$.
3. Trova le lacune in $(1, 0)$ e le lacune in $(0, i)$.
:::

::: exercise exr:rroc-genus-two-pairs {level=2}
Sia $g = 2$ e $p, q \in X$.

1. Dimostra che $l(p + q) = 2$ se $p + q$ è un divisore canonico, e $l(p + q) = 1$ altrimenti.
2. Per $y^2 = x^5 - 1$ descrivi tutte le coppie $p, q$ del primo tipo.
:::

::: exercise exr:rroc-torus-principal-parts {level=2}
Siano $a_1, \dots, a_k$ punti distinti di $\mathbb{C}/\Lambda$ e $c_1, \dots, c_k \in \mathbb{C}$.

1. Dimostra che esiste una funzione ellittica con parti principali $c_i/(z - a_i)$ e nessun altro polo se e solo se $c_1 + \dots + c_k = 0$.
2. Sia $a \in \mathbb{C}$ con $2a \notin \Lambda$. Trova i poli e le parti principali di
$$ \frac{\wp'(z) + \wp'(a)}{\wp(z) - \wp(a)} . $$
:::

::: exercise exr:rroc-exact-sequence {level=3}
Siano $D \leq E$ divisori su $X$.

1. Dimostra che le applicazioni naturali nella successione
$$ 0 \to L(D) \to L(E) \to \mathcal{R}(E)/\mathcal{R}(D) \to H^1(D) \to H^1(E) \to 0 $$
sono ben definite e che la successione è esatta: l'immagine di ogni applicazione è il nucleo della successiva.
2. Deduci il @thm:rroc-first-form da questa successione e da $h^1(0) = g$.
:::

::: exercise exr:rroc-period-proof {level=3}
Questa è una seconda dimostrazione del @thm:rroc-riemann-roch per un divisore effettivo $D$. Non usa $H^1(D)$. Siano $\tilde\sigma$ e $W(D)$ come nella Sezione 6.2.

1. Sia $\beta = \theta_1 + \bar\theta_2$ con $\theta_1, \theta_2 \in \Omega(X)$, e supponi che $\int_X \tilde\sigma \wedge \beta = 0$ per ogni $\sigma \in W(D)$. Dimostra che $\theta_2 = 0$.
2. Per $\theta \in \Omega(X)$ e $\sigma \in W(D)$ con primitive $G_i$ nei punti $p_i$, dimostra che $\int_X \tilde\sigma \wedge \theta = 2 \pi i \sum_i \operatorname{Res}_{p_i} (G_i \theta)$.
3. Deduci che l'immagine di $W(D)$ in $H^1(X; \mathbb{C})$ ha codimensione $\dim \Omega(D)$, e dimostra il teorema.
:::

::: exercise exr:rroc-genus-two-equation {level=3}
Sia $g = 2$ e sia $p$ un punto di Weierstrass di $X$.

1. Dimostra che esistono $x \in L(2p)$ e $y \in L(5p)$ con poli di ordine $2$ e $5$ rispettivamente, e con $y^2 = h(x)$ per un polinomio $h$ di grado $5$. Conta le funzioni in $L(10p)$.
2. Dimostra che $h$ ha radici distinte.
3. Dimostra che $X$ è biolomorfa alla superficie compatta $y^2 = h(x)$.
:::

::: exercise exr:rroc-clifford-cases {level=3}
Sia $g \geq 2$.

1. Dimostra che $l(D) \leq \frac{1}{2} \deg D + 1$ per ogni $D$ con $0 \leq \deg D \leq 2g - 2$, anche se $l(K - D) = 0$.
2. Sia $p$ un punto di ramificazione di un'applicazione olomorfa $X \to \mathbb{P}^1$ di grado $2$. Dimostra che $l(2kp) = k + 1$ per $0 \leq k \leq g - 1$.
3. Dimostra che $X$ è iperellittica se e solo se esiste un divisore $D$ su $X$ con $\deg D = 2$ e $l(D) = 2$.
4. Dimostra che una quartica piana liscia non è iperellittica. Confronta i pesi.
:::

::: exercise exr:rroc-weil {level=4 source=weil1938}
Weil dimostrò il teorema senza integrali né residui. In questo esercizio usa il @thm:rroc-first-form, ma non la Sezione 6.4 eccetto il @lem:rroc-functionals. Sia $\mathcal{W}$ l'insieme delle applicazioni lineari $\varphi \colon \mathcal{R} \to \mathbb{C}$ che sono $0$ su $\mathcal{M}(X)$ e su $\mathcal{R}(D)$ per qualche divisore $D$, che può dipendere da $\varphi$.

1. Dimostra che $\mathcal{W}$ è uno spazio vettoriale di dimensione $1$ sul campo $\mathcal{M}(X)$, con $(f \varphi)(r) = \varphi(f r)$.
2. Sia $\varphi \in \mathcal{W}$ non nulla e supponi che $\varphi = 0$ su $\mathcal{R}(D)$. Dimostra che $l(D) \leq g$, e deduci che $\deg D \leq 2g - 1$.
3. Dimostra che tra questi $D$ ce n'è uno massimo. Chiamalo $\operatorname{div} \varphi$, e dimostra che $\operatorname{div}(f \varphi) = \operatorname{div} f + \operatorname{div} \varphi$ per $f \neq 0$.
4. Sia $W = \operatorname{div} \varphi$. Dimostra che $h^1(D) = l(W - D)$ per ogni divisore $D$, e che $l(W) = g$ e $\deg W = 2g - 2$.
:::

::: exercise exr:rroc-brill-noether {level=4 source=brillnoether1874}
Brill e Noether studiarono i gruppi di punti che altre curve tagliano su una curva piana. Sia $D = p_1 + \dots + p_d$ con punti distinti, siano $\omega_1, \dots, \omega_g$ una base di $\Omega(X)$ con $g \geq 1$, sia $\omega_j = h_{ij} \, dz_i$ vicino a $p_i$, e sia $B$ la matrice dei numeri $h_{ij}(p_i)$.

1. Dimostra che $l(D) = d + 1 - \operatorname{rank} B$, quindi la disuguaglianza dell'@exr:divl-brill-noether è un'uguaglianza.
2. Sia $D + D' \sim K$. Dimostra la reciprocità $l(D) - l(D') = \frac{1}{2} (\deg D - \deg D')$.
3. Sia $C$ una quartica piana liscia. Trova $l(D)$ per tre punti distinti di $C$ che stanno su una retta, per tre che non vi stanno, e per i quattro punti di una retta che non è tangente a $C$.
:::

::: exercise exr:rroc-compute {level=2 compute=true}
Usa il pacchetto Go `riemannroch`, oppure un programma tuo dopo l'@alg:rroc-table.

1. Costruisci una tabella di $l(n \infty)$ su $y^2 = x^{2g + 1} - 1$ per $1 \leq g \leq 4$ e $0 \leq n \leq 4g$, e verifica il teorema in ogni riga.
2. Leggi le lacune dalla tabella e confrontale con $1, 3, \dots, 2g - 1$.
3. Per $g = 4$ trova il valore massimo di $l(n \infty) - (n + 1 - g)$ e il primo $n$ per cui è $0$.
:::

::: exercise exr:rroc-lean-count {level=2 lean=true}
Su $y^2 = x^5 - 1$ i monomi $x^i y^j$ con $j \leq 1$ e $2i + 5j \leq 10$ formano una base di $L(10 \infty)$. Dimostra in Lean che ce ne sono $9 = 10 + 1 - 2$.

```lean
import Mathlib.Data.Finset.Prod

example : ((Finset.range 6 ×ˢ Finset.range 2).filter
    (fun p => 2 * p.1 + 5 * p.2 ≤ 10)).card = 9 := by
  sorry
```
:::
