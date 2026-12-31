---
title: Ciò che le coordinate non possono eliminare
source: content/G8-riemannian-geometry/04-curvature/01-rcur-opening.md
source_hash: "1bae4bc8"
translator: agent
reviewed_by: ""
---

Fissa un punto $p$ di una varietà riemanniana di dimensione $n$ e una carta $x$ con $x(p) = 0$. Confrontiamo i coefficienti di Taylor in $p$ in carte diverse.

## Valori e derivate prime

Una nuova carta $y$ ha $x^i = a^i_k y^k + \frac{1}{2} b^i_{kl} y^k y^l + \frac{1}{6} c^i_{klm} y^k y^l y^m + \dots$ con $b$ e $c$ simmetrici negli indici inferiori, e $\tilde{g}_{kl} = \frac{\partial x^i}{\partial y^k} \frac{\partial x^j}{\partial y^l} \, g_{ij}$.

*I valori.* Ci sono $\frac{1}{2} n(n + 1)$ valori $g_{ij}(0)$. Con una matrice $a$ opportuna, cioè con una base ortonormale di $T_pM$, $\tilde{g}(0)$ è la matrice identità. D'ora in poi poni $g_{ij}(0) = \delta_{ij}$ e $a = 1$.

*Le derivate prime.* Ce ne sono $n \cdot \frac{1}{2} n(n + 1)$. Lo stesso numero di coefficienti $b^i_{kl}$ è libero. Con $b^i_{kl} = -\Gamma^i_{kl}(0)$ tutte le derivate prime di $\tilde{g}$ in $0$ si annullano. Infatti $\partial_m \tilde{g}_{kl}(0) = \partial_m g_{kl}(0) + b^l_{km} + b^k_{lm}$ per la regola del prodotto, e $\partial_m g_{kl} = \Gamma^l_{mk} + \Gamma^k_{ml}$ in $0$, poiché la connessione è metrica.

## Derivate seconde

Ci sono $\frac{1}{2} n(n+1) \cdot \frac{1}{2} n(n+1)$ derivate seconde $\partial_k \partial_l g_{ij}(0)$. Per conservare ciò che abbiamo, possiamo usare solo i coefficienti $c^i_{klm}$. Ce ne sono $n \cdot \binom{n+2}{3}$. La differenza è
$$ \frac{n^2 (n+1)^2}{4} - \frac{n^2 (n+1)(n+2)}{6} = \frac{n^2 (n+1)}{12} \big( 3(n+1) - 2(n+2) \big) = \frac{n^2(n^2 - 1)}{12} . $$ {#eq:rcur-count}
Quindi almeno questo numero di parametri resta a ogni scelta di coordinate. Per $n = 1$ è $0$: ogni curva ha un parametro di velocità unitaria, quindi è localmente isometrica alla retta. Per $n = 2, 3, 4$ è $1$, $6$ e $20$.

Per $n = 2$ conosci questo numero. Per il @thm:egr-theorema-egregium la curvatura gaussiana di una superficie in $\mathbb{R}^3$ dipende solo dalla metrica. In una carta con $g_{ij} = \delta_{ij}$ e $\partial_k g_{ij} = 0$ in $p$, la formula di Brioschi (@thm:egr-brioschi) diventa
$$ K(p) = \partial_1 \partial_2 g_{12} - \tfrac{1}{2} \, \partial_1 \partial_1 g_{22} - \tfrac{1}{2} \, \partial_2 \partial_2 g_{11} . $$ {#eq:rcur-brioschi}

La sezione successiva trova un tensore le cui componenti sono le giuste combinazioni di derivate seconde. Le sue simmetrie lasciano esattamente $\frac{1}{12} n^2(n^2-1)$ componenti libere (@prop:rcur-dimension).

::: check chk:rcur-opening
1. Calcola i tre numeri dell'@eq:rcur-count (derivate seconde, coefficienti $c$, differenza) per $n = 2$.
2. Dimostra che $c$ non modifica la combinazione di derivate seconde nell'@eq:rcur-brioschi.
:::
