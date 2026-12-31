---
title: Forme di grado superiore
source: content/G8-riemannian-geometry/12-bochner-method/07-boch-forms.md
source_hash: "50eba1d7"
translator: agent
reviewed_by: ""
---

Per le $1$-forme il termine di curvatura è $\operatorname{Ric}$. Che cosa lo sostituisce per le $k$-forme? La stessa dimostrazione dà una risposta, e l'operatore di curvatura della Sezione 4.4 la rende leggibile.

## Il termine di curvatura

Ogni $\Xi \in \Lambda^2 T_pM$ agisce su $T_pM$ come un'applicazione antisimmetrica, e per la regola del prodotto agisce sulle forme:
$$ (x \wedge y) w = \langle y, w \rangle x - \langle x, w \rangle y , \qquad (\Xi\omega)(Y_1, \dots, Y_k) = -\sum_j \omega(Y_1, \dots, \Xi Y_j, \dots, Y_k) . $$ {#eq:boch-action}
Allora $\langle \Xi w, z \rangle = \langle \Xi, z \wedge w \rangle$. Quindi l'@eq:rcur-operator dice $R(x, y) = \hat{R}(x \wedge y)$, come applicazioni di $T_pM$ e di forme. Sulle forme $\Xi$ è anch'esso antisimmetrico, e
$$ (e_a \wedge e_b) \omega = e^a \wedge i_{e_b}\omega - e^b \wedge i_{e_a}\omega , $$ {#eq:boch-basis-action}
poiché tutti e due i membri soddisfano la regola del prodotto e coincidono sulle $1$-forme.

::: proposition prop:boch-forms (Formula di Weitzenböck per le $k$-forme)
Per ogni $k$-forma $\omega$
$$ \Delta_H\omega = \nabla^*\nabla\omega + \mathcal{R}(\omega) , \qquad \mathcal{R}(\omega) = \sum_{i,j} e^i \wedge i_{e_j} \big( R(e_j, e_i)\omega \big) . $$ {#eq:boch-forms}
Sia $\Xi_\alpha$ una base ortonormale di $\Lambda^2 T_pM$ tale che $\hat{R} \, \Xi_\alpha = \lambda_\alpha \Xi_\alpha$. Allora in $p$
$$ \langle \mathcal{R}(\omega), \omega \rangle = \sum_\alpha \lambda_\alpha \, |\Xi_\alpha\omega|^2 . $$ {#eq:boch-operator-term}
:::

::: proof
Scegli un riferimento parallelo in $p$. Per il @lem:boch-d e l'@eq:boch-codifferential
$$ d\delta\omega = -\sum_{i,j} e^i \wedge i_{e_j} \nabla^2_{ij}\omega , \qquad \delta d\omega = -\sum_{i,j} i_{e_j} \big( e^i \wedge \nabla^2_{ji}\omega \big) . $$
Poiché $i_{e_j}(e^i \wedge \beta) = \delta_{ij}\beta - e^i \wedge i_{e_j}\beta$, la seconda somma è $\nabla^*\nabla\omega + \sum e^i \wedge i_{e_j} \nabla^2_{ji}\omega$. Con l'@eq:boch-commute la somma delle due è l'@eq:boch-forms.

In $\mathcal{R}(\omega)$ scambia $i$ e $j$ e prendi la media. Per l'@eq:boch-basis-action
$$ \mathcal{R}(\omega) = \tfrac12 \sum_{i,j} (e_i \wedge e_j) \hat{R}(e_j \wedge e_i) \omega = -\sum_{i<j} (e_i \wedge e_j) \hat{R}(e_i \wedge e_j) \omega = -\sum_\alpha \Xi_\alpha \hat{R}(\Xi_\alpha) \omega . $$ {#eq:boch-casimir}
L'ultimo passaggio vale perché la somma su una base ortonormale di $\Lambda^2 T_pM$ non dipende dalla base. Quindi $\langle \mathcal{R}(\omega), \omega \rangle = -\sum \lambda_\alpha \langle \Xi_\alpha\Xi_\alpha\omega, \omega \rangle$, e $\Xi_\alpha$ è antisimmetrico.
:::

Per $k = 1$ l'@eq:boch-forms è l'@eq:boch-weitzenbock, per l'@eq:boch-ricci-term. Sulla sfera unitaria $\hat{R} = 1$. Allora l'@eq:boch-casimir ha un valore semplice. Applica $e_a \wedge e_b$ due volte a $e^1 \wedge \dots \wedge e^k$. Se esattamente uno tra $a, b$ è tra $1, \dots, k$, il risultato è $-e^1 \wedge \dots \wedge e^k$. Altrimenti è $0$. Ci sono $k(n-k)$ coppie del primo tipo, quindi
$$ -\sum_\alpha \Xi_\alpha\Xi_\alpha\omega = k(n-k) \, \omega , \qquad \sum_\alpha |\Xi_\alpha\omega|^2 = k(n-k) \, |\omega|^2 $$ {#eq:boch-sphere-term}
per ogni $k$-forma. Quindi $\mathcal{R}(\omega) = k(n-k)\omega$ su $S^n$. Per $k = 1$ questo dà $\operatorname{Ric} = n - 1$.

## Operatori di curvatura positivi

::: theorem thm:boch-meyer (Meyer; Gallot e Meyer)
Sia $M$ una varietà riemanniana compatta e connessa di dimensione $n$ il cui operatore di curvatura non ha autovalore negativo in nessun punto.

1. Ogni forma armonica è parallela. Quindi $\dim \mathcal{H}^k(M) \le \binom{n}{k}$ e $b_k(M) \le \binom{n}{k}$.
2. Se tutti gli autovalori sono positivi in un punto, allora $\mathcal{H}^k(M) = 0$ e $b_k(M) = 0$ per $0 < k < n$.
:::

Come prima, gli enunciati su $b_k$ usano la parte indicata del @thm:boch-hodge.

::: proof
Supponi $\Delta_H\omega = 0$. Prendi il prodotto scalare dell'@eq:boch-forms con $\omega$ e integra. Per la @prop:boch-rough e l'@eq:boch-operator-term
$$ \int_M |\nabla\omega|^2 \, dV_g + \int_M \sum_\alpha \lambda_\alpha |\Xi_\alpha\omega|^2 \, dV_g = 0 . $$ {#eq:boch-meyer}
Tutte e due le funzioni integrande sono $\ge 0$, quindi $\omega$ è parallela e la seconda è $0$ ovunque. Una forma parallela è determinata dal suo valore in un punto. Nel punto della parte 2 tutti i $\lambda_\alpha > 0$, quindi tutti $\Xi_\alpha\omega = 0$. Per l'@eq:boch-sphere-term lì $k(n-k)|\omega|^2 = 0$. Quindi $\omega = 0$ in questo punto, e quindi ovunque.
:::

La condizione è più forte di un segno di $K$. Per $x, y$ ortonormali si ha $K(x, y) = \langle \hat{R}(x \wedge y), x \wedge y \rangle$. Quindi $\hat{R} > 0$ implica $K > 0$. Il viceversa è falso, e lo spazio proiettivo complesso mostra che $K > 0$ non basta per la parte 2.

::: example ex:boch-cpn (Spazio proiettivo complesso)
Sia $J$ la moltiplicazione per $i$ sugli spazi tangenti di $\mathbb{C}P^n$, $n \ge 2$, con $1 \le K \le 4$. Per una base ortonormale $e_1, Je_1, \dots, e_n, Je_n$ sia $\Omega = \sum e_j \wedge Je_j$ e $J(x \wedge y) = Jx \wedge Jy$. L'operatore di curvatura è
$$ \hat{R}(\xi) = \xi + J\xi + 2 \langle \xi, \Omega \rangle \Omega . $$ {#eq:boch-cpn}
Infatti $\langle x \wedge y, \Omega \rangle = \langle Jx, y \rangle$, quindi il secondo membro dà $K = 1 + \langle Jx, y \rangle^2 + 2\langle Jx, y \rangle^2$, come nel @cor:rcur-cpn. Con $a_{xy} = \langle Jx, y \rangle$ gli ultimi due termini danno $a_{xz}a_{yw} - a_{xw}a_{yz} + 2a_{xy}a_{zw}$, la cui somma ciclica su $x, y, w$ è $0$. Quindi la prima identità di Bianchi vale, e la @prop:rcur-sectional-determines dà l'uguaglianza.

Su $\Lambda^2$ si ha $J^2 = 1$. Quindi $\hat{R}$ è $0$ dove $J\xi = -\xi$, per esempio per $\xi = e_1 \wedge e_2 - Je_1 \wedge Je_2$. È $2$ dove $J\xi = \xi$ e $\xi \perp \Omega$, e $2n + 2$ su $\Omega$. Per $\mathbb{C}P^2$ gli autovalori sono $0, 0, 2, 2, 2, 6$. Quindi $\hat{R}$ è solo non negativo, benché $K \ge 1$.

Esiste una $2$-forma parallela, $\omega(X, Y) = \langle JX, Y \rangle$. L'applicazione $[z_0 : z'] \mapsto [z_0 : -z']$ è un'isometria con un punto fisso $p$, lascia invariata $\omega$, e agisce su $T_p$ come $-1$. Quindi $(\nabla\omega)_p$, una forma in tre vettori, è uguale a $-(\nabla\omega)_p$, ed è $0$. Il gruppo di isometrie è transitivo, quindi $\nabla\omega = 0$. Le potenze $\omega, \omega \wedge \omega, \dots, \omega^n$ sono parallele, quindi sono armoniche, e $\omega^n \ne 0$. Quindi $b_{2j}(\mathbb{C}P^n) \ge 1$ per $0 \le j \le n$, per la @prop:boch-shortest. Con il @thm:boch-meyer nessuna metrica su $\mathbb{C}P^n$, $n \ge 2$, ha un operatore di curvatura non negativo ovunque e positivo in un punto.
:::

Quindi l'ipotesi nella parte 2 non si può indebolire a $K > 0$. Ma si può indebolire in un altro modo. Petersen e Wink hanno dimostrato che $b_k = 0$ per $1 \le k \le \frac{n}{2}$ se la somma dei $n - k$ autovalori più piccoli è positiva (@exr:boch-lowest).

::: check chk:boch-forms
1. Quanto vale $\mathcal{R}(\omega)$ per $k = n$? Usa l'@eq:boch-operator-term.
2. Trova le $2$-forme armoniche di $S^2 \times S^2$. Confronta con il limite del @thm:boch-meyer.
3. $S^1 \times S^3$ può avere una metrica come nella parte 2 del @thm:boch-meyer?
:::
