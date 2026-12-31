---
title: Embedding con divisori di grado grande
source: content/G6-riemann-surfaces/08-algebraic-curves/03-acrv-embedding.md
source_hash: "f31aca42"
translator: agent
reviewed_by: ""
---

Per il @thm:divl-linear-system-map un divisore $D$ con $l(D) = n + 1 \geq 1$ dà un'applicazione olomorfa $\varphi_D \colon X \to \mathbb{P}^n$, e per la parte 3 il pullback di un iperpiano è un divisore in $|D|$, se il sistema non ha punti base. Così la geometria di $\varphi_D$ si può leggere dalle dimensioni.

::: definition def:acrv-very-ample (Divisore molto ampio) {lean="none: a holomorphic embedding into projective space needs a complex manifold structure on projective space, which Mathlib does not have"}
Un divisore $D$ su una superficie di Riemann compatta è un **divisore molto ampio** se $l(D) \geq 1$, $|D|$ è privo di punti base e $\varphi_D$ è un embedding.
:::

La condizione sui punti base non si può omettere. Se $p$ è un punto base di $|D|$, allora $\varphi_D = \varphi_{D - p}$, quindi $\varphi_D$ può essere un embedding mentre gli iperpiani non tagliano i divisori in $|D|$.

::: proposition prop:acrv-separate (Separazione di punti e tangenti) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
Sia $D$ un divisore con $l(D) \geq 1$ su una superficie di Riemann compatta $X$. Allora $D$ è molto ampio se e solo se
$$ l(D - p - q) = l(D) - 2 \quad \text{per ogni } p, q \in X, \text{ con } p = q \text{ ammesso} . $$ {#eq:acrv-separate}
:::

::: proof
Sia $f_0, \dots, f_n$ una base di $L(D)$. Togliere un punto abbassa $l$ di $0$ o di $1$ (@thm:divl-dimension-bound).

*Supponi @eq:acrv-separate.* Allora tutti e due i passaggi da $D$ a $D - p$ e da $D - p$ a $D - p - q$ abbassano la dimensione di $1$. Il primo passaggio mostra che $|D|$ è privo di punti base (@eq:divl-base-point-free). Sia $p \neq q$. Esiste una funzione $f = \sum_j a_j f_j$ in $L(D - q)$ che non sta in $L(D - p - q)$. Per la parte 3 del @thm:divl-linear-system-map l'iperpiano $\sum_j a_j X_j = 0$ contiene $\varphi_D(q)$ e non contiene $\varphi_D(p)$. Quindi $\varphi_D$ è iniettiva. Sia $p = q$, sia $z$ una carta centrata in $p$ e sia $F_j = z^{D(p)} f_j$. Queste funzioni sono olomorfe in un intorno di $p$, e qualche $F_k(p) \neq 0$, poiché $p$ non è un punto base. Esiste una funzione $f = \sum_j a_j f_j$ in $L(D - p)$ che non sta in $L(D - 2p)$. Quindi $\sum_j a_j F_j$ ha uno zero semplice in $p$, e così anche $\sum_j a_j F_j/F_k$. Perciò qualche rapporto $F_j/F_k$ ha derivata non nulla in $p$, e $\varphi_D$ è un'immersione in $p$.

*Supponi che $D$ sia molto ampio.* Allora $l(D - p) = l(D) - 1$ per ogni $p$. Sia $p \neq q$. Esiste un iperpiano che contiene $\varphi_D(q)$ e non contiene $\varphi_D(p)$. Dà una funzione in $L(D - q)$ che non sta in $L(D - p - q)$, quindi $l(D - p - q) = l(D) - 2$. Sia $p = q$, e sia $F_j/F_k$ con derivata non nulla in $p$, con $F_k(p) \neq 0$. Per $c = F_j(p)/F_k(p)$ la funzione $F_j - c F_k = F_k (F_j/F_k - c)$ ha uno zero semplice in $p$. Quindi $f_j - c f_k$ sta in $L(D - p)$ e non in $L(D - 2p)$, e $l(D - 2p) = l(D) - 2$.
:::

La @fig:acrv-separate mostra i due casi. Per $p \neq q$ la condizione separa due punti, e per $p = q$ trova un iperpiano per $\varphi_D(p)$ che non è tangente alla curva.

::: figure fig:acrv-separate {fig=g6-acrv-separate width=0.95}
Le due condizioni della @prop:acrv-separate per una curva nel piano, con una retta tratteggiata come iperpiano. (a) Una retta per $\varphi(q)$ che non passa per $\varphi(p)$ viene da una funzione in $L(D - q)$ fuori da $L(D - p - q)$. (b) Una retta che incontra la curva in $\varphi(p)$ viene da una funzione in $L(D - p)$ fuori da $L(D - 2p)$. La linea punteggiata è la tangente.
:::

::: theorem thm:acrv-very-ample (Divisori di grado almeno 2g + 1) {lean="none: the proof uses the Riemann-Roch theorem and embeddings into projective space, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g$, e sia $D$ un divisore con $\deg D \geq 2g + 1$. Allora $D$ è molto ampio, e $\varphi_D$ è un embedding di $X$ in $\mathbb{P}^n$ con $n = \deg D - g$. In particolare $X$ ha un embedding in $\mathbb{P}^{g + 1}$.
:::

::: proof
Per la @prop:rroc-large-degree, $l(D) = \deg D + 1 - g \geq g + 2$, e vale l'@eq:acrv-separate. Quindi $D$ è molto ampio per la @prop:acrv-separate, e $n = l(D) - 1 = \deg D - g$. Il divisore $D = (2g + 1) p$ dà $n = g + 1$.
:::

L'applicazione $\varphi_D$ è continua e iniettiva, e $X$ è compatta. Quindi $\varphi_D$ è un omeomorfismo sulla sua immagine, che è chiusa in $\mathbb{P}^n$. Per $g = 0$ e $\deg D = 1$ l'applicazione è biolomorfa su $\mathbb{P}^1$. Per $g = 1$ e $\deg D = 3$ è la cubica piana della Sezione 8.1.

La soglia $2g + 1$ è la migliore che dipende solo dal grado. Sia $g \geq 1$ e $D = K + p + q$, di grado $2g$. Allora $l(D) = g + 1$ e $l(D - p - q) = l(K) = g$ per la @prop:rroc-canonical, quindi $D$ non è molto ampio. L'applicazione $\varphi_D$ manda $p$ e $q$ nello stesso punto, oppure ha derivata $0$ in $p$ se $p = q$.

::: proposition prop:acrv-genus-two-space (Genere 2 nello spazio) {lean="none: the proof uses the theorem that a divisor of degree at least 2g + 1 is very ample, which rests on the Riemann-Roch theorem that Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $2$, e sia $\deg D = 5$. Allora $\varphi_D$ è un embedding di $X$ in $\mathbb{P}^3$. L'immagine non sta in nessun piano, e ogni piano la incontra in $5$ punti, contati con le molteplicità del divisore @eq:divl-hyperplane-divisor.
:::

::: proof
Qui $2g + 1 = 5$ e $\deg D - g = 3$, quindi la prima affermazione è il @thm:acrv-very-ample. Le altre sono la parte 3 del @thm:divl-linear-system-map, poiché i divisori in $|D|$ hanno grado $5$.
:::

Per $y^2 = x^5 - 1$ e $D = 5 \infty$ questa è l'applicazione $(1 : x : x^2 : y)$ dell'@ex:acrv-genus-two. Il piano $\alpha + \beta x + \gamma x^2 + \delta y = 0$ con $\delta \neq 0$ incontra l'immagine dove $\delta^2 (x^5 - 1) = (\alpha + \beta x + \gamma x^2)^2$, un'equazione polinomiale di grado $5$ in $x$.

::: check chk:acrv-embedding
1. Su $\mathbb{P}^1$, per quali $D$ il divisore $D$ è molto ampio?
2. Su un toro sia $\deg D = 2$. Trova $l(D - p - q)$ quando $D \sim p + q$, e concludi che $D$ non è molto ampio.
3. Trova il più piccolo $n$ che il @thm:acrv-very-ample dà per una superficie di genere $3$, e il grado della curva in $\mathbb{P}^n$.
:::
