---
title: L'indice di un equilibrio
source: content/N4-ordinary-differential-equations/11-phase-plane/06-phpl-equilibrium-index.md
source_hash: "56bfc8da"
translator: agent
reviewed_by: ""
---

Una piccola circonferenza attorno a un equilibrio isolato ha un indice che non dipende dal raggio. Per gli equilibri dei tipi lineari è $+1$ oppure $-1$, e l'indice di una curva chiusa grande è la somma degli indici degli equilibri che contiene. Insieme all'indice $1$ di un'orbita chiusa, questo dà un criterio che esclude le orbite chiuse.

::: definition def:phpl-index-equilibrium (Indice di un equilibrio)
Sia $\mathbf{p}$ un equilibrio di $\mathbf{f}$ e sia $r_0 > 0$ tale che il disco chiuso di raggio $r_0$ centrato in $\mathbf{p}$ sia contenuto in $W$ e non contenga altri equilibri. L'**indice di un equilibrio** $\mathbf{p}$ è $I_{\mathbf{f}}(\mathbf{p}) = I_{\mathbf{f}}(\gamma_r)$, dove $\gamma_r(s) = \mathbf{p} + r(\cos 2\pi s, \sin 2\pi s)$ e $0 < r \le r_0$.
:::

::: lean def:phpl-index-equilibrium
:::

Per la parte 1 del @thm:phpl-index-homotopy, con $H(s, \lambda) = \gamma_{r + \lambda(r' - r)}(s)$, l'indice non dipende da $r$. La stessa definizione in un punto $\mathbf{p}$ con $\mathbf{f}(\mathbf{p}) \ne \mathbf{0}$ dà $0$, per il @cor:phpl-index-disc.

::: proposition prop:phpl-index-types (Indice di un equilibrio semplice)
Sia $\mathbf{p}$ un equilibrio tale che $A = D\mathbf{f}(\mathbf{p})$ abbia $\det A \ne 0$. Allora $\mathbf{p}$ è isolato e $I_{\mathbf{f}}(\mathbf{p}) = \operatorname{sign} \det A$. Quindi un punto di sella ha indice $-1$, mentre un nodo, un fuoco o un centro del sistema lineare ha indice $+1$.
:::

::: proof
Sia $m = \min \{ \lVert A\mathbf{u} \rVert : \lVert \mathbf{u} \rVert = 1 \}$, che è positivo. Poiché $\mathbf{f}(\mathbf{p} + \mathbf{u}) = A\mathbf{u} + o(\lVert \mathbf{u} \rVert)$, esiste un $r > 0$ tale che $\lVert \mathbf{f}(\mathbf{p} + \mathbf{u}) - A\mathbf{u} \rVert < m \lVert \mathbf{u} \rVert \le \lVert A\mathbf{u} \rVert$ per $0 < \lVert \mathbf{u} \rVert \le r$. Allora $\mathbf{f}(\mathbf{p} + \mathbf{u}) \ne \mathbf{0}$ in questo intorno, quindi $\mathbf{p}$ è isolato. Per il @lem:phpl-dog, applicato alle curve $\mathbf{f}(\gamma_r(s))$ e $A(\gamma_r(s) - \mathbf{p})$, l'indice di $\mathbf{p}$ è l'indice della circonferenza goniometrica $\mathbf{u}(\varphi) = (\cos\varphi, \sin\varphi)$ per il campo lineare $A\mathbf{u}$.

Per questo campo vale l'@eq:phpl-index-integral. Con $F + iG = A\mathbf{u}$ si ha $F G' - G F' = \det(A\mathbf{u}, A\mathbf{u}') = \det A \cdot \det(\mathbf{u}, \mathbf{u}') = \det A$, poiché $\mathbf{u}' = (-\sin\varphi, \cos\varphi)$. Quindi
$$ I = \frac{\det A}{2\pi} \int_0^{2\pi} \frac{d\varphi}{\lVert A\mathbf{u}(\varphi) \rVert^2} . $$
Qui $\lVert A\mathbf{u} \rVert^2 = \mathbf{u}^T M \mathbf{u}$ con $M = A^T A$, matrice definita positiva con $\det M = (\det A)^2$. Per il teorema spettrale $M = R \operatorname{diag}(\mu_1, \mu_2) R^T$ con una rotazione $R$, e una rotazione trasla $\varphi$ di una costante, il che non cambia l'integrale su un periodo. Quindi l'integrale vale
$$ \int_0^{2\pi} \frac{d\varphi}{\mu_1 \cos^2\varphi + \mu_2 \sin^2\varphi} = 4 \int_0^{\infty} \frac{dt}{\mu_1 + \mu_2 t^2} = \frac{2\pi}{\sqrt{\mu_1 \mu_2}} = \frac{2\pi}{|\det A|} , $$
con $t = \tan\varphi$ su ciascun quarto di periodo. Quindi $I = \det A / |\det A|$. Il determinante è negativo per una sella e positivo per gli altri tipi del @thm:lsys-classification.
:::

La @fig:phpl-index-types mostra i quattro casi. Per una sella il campo compie un giro orario mentre il punto percorre una volta la circonferenza in senso antiorario. Un equilibrio con $\det A = 0$ può avere qualsiasi indice: il campo $z^n$ ha indice $n$ in $0$ e $\bar z^n$ ha indice $-n$, come si vede dal calcolo della @fig:phpl-index-curve.

::: figure fig:phpl-index-types {fig=n4-phpl-index-types panels=4 cols=4 width=1.0}
Il campo su una circonferenza attorno a quattro equilibri lineari, con alcune orbite in grigio. (a) La sella $(x, -y)$ ha indice $-1$. (b) Il nodo $(-x, -2y)$, (c) il fuoco $(-x/4 - y, \, x - y/4)$ e (d) il centro $(-y, x)$ hanno indice $+1$.
:::

## La somma degli indici

::: theorem thm:phpl-index-sum (L'indice di una curva è la somma degli indici interni)
Sia $\mathbf{f}$ di classe $C^2$ e sia $\gamma$ una curva chiusa semplice a tratti di classe $C^1$, percorsa in senso antiorario, tale che $\gamma$ e il suo interno siano contenuti in $W$. Sia $\mathbf{f}$ privo di zeri su $\gamma$ e con gli zeri $\mathbf{p}_1, \dots, \mathbf{p}_k$ all'interno di $\gamma$. Allora
$$ I_{\mathbf{f}}(\gamma) = \sum_{j=1}^k I_{\mathbf{f}}(\mathbf{p}_j) . $$
:::

::: proof
Sull'insieme $W_0$ dove $\mathbf{f} \ne \mathbf{0}$ sia $\omega = (f \, dg - g \, df)/(f^2 + g^2)$, la forma dell'@eq:phpl-index-integral. È il campo $\mathbf{A}(\mathbf{f})$ dell'@eq:green-angle-field composto con $\mathbf{f}$ e applicato a $d\mathbf{f}$. Intorno a ogni punto di $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$, il campo angolare è il gradiente di una funzione angolo $\Theta$ di classe $C^\infty$. Quindi intorno a ogni punto di $W_0$ la forma $\omega$ è il differenziale di $\Theta \circ \mathbf{f}$, funzione di classe $C^2$, e per la simmetria delle derivate seconde il suo rotore scalare è $0$.

Scegliamo raggi $r_j$ abbastanza piccoli che i dischi chiusi $D_j$ di raggio $r_j$ centrati in $\mathbf{p}_j$ siano contenuti all'interno di $\gamma$ e disgiunti tra loro. La regione $D$ compresa tra $\gamma$ e le circonferenze $\partial D_j$ è contenuta in $W_0$, e anche un insieme aperto che la contiene, poiché gli zeri di $\mathbf{f}$ formano un insieme chiuso. Per il @thm:green-general,
$$ \oint_\gamma \omega - \sum_{j=1}^k \oint_{\partial D_j} \omega = \iint_D 0 \, dA = 0 , $$
con tutte le curve percorse in senso antiorario. Dividiamo per $2\pi$ e usiamo l'@eq:phpl-index-integral.
:::

::: example ex:phpl-index-sum (Tre equilibri all'interno di una circonferenza)
Il sistema di Duffing smorzato @eq:phpl-duffing ha la sella $(0, 0)$ con indice $-1$ e i fuochi $(\pm 1, 0)$ con indice $+1$. Per il @thm:phpl-index-sum la circonferenza di raggio $2$ centrata nell'origine ha indice $1 + 1 - 1 = 1$, e la funzione `Index` restituisce $1$ per essa con $256$ punti. D'altra parte $\mathbf{f}$ si comporta come $(y, -x^3)$ per $(x, y)$ grandi, e su una circonferenza grande questo campo compie un giro, in accordo con il calcolo. La @fig:phpl-index-sum mostra il campo sulla circonferenza e su tre circonferenze piccole.
:::

::: figure fig:phpl-index-sum {fig=n4-phpl-index-sum width=0.9}
Il campo del sistema di Duffing smorzato @eq:phpl-duffing sulla circonferenza di raggio $2$ (frecce in colore) e su circonferenze di raggio $0.3$ attorno agli equilibri (frecce scure). Gli indici sono $+1$, $-1$ e $+1$ per le circonferenze piccole da sinistra a destra, e la loro somma $1$ è l'indice della circonferenza grande.
:::

## Orbite chiuse

Il campo lungo un'orbita chiusa è la velocità di una soluzione, quindi è tangente all'orbita. Il suo indice è il numero di giri della tangente di una curva chiusa semplice.

::: lemma lem:phpl-hopf (La tangente che ruota)
Sia $\gamma \colon [0, 1] \to \mathbb{R}^2$ una curva chiusa semplice di classe $C^1$ con $\gamma'(s) \ne \mathbf{0}$ e $\gamma'(0) = \gamma'(1)$. Allora il numero di avvolgimento di $\gamma'$ attorno a $\mathbf{0}$ è $+1$ se $\gamma$ è percorsa in senso antiorario e $-1$ se è percorsa in senso orario.
:::

Qui non dimostriamo il lemma. La dimostrazione, con l'applicazione delle secanti di Hopf, è l'@exr:phpl-hopf, e il volume G3 su curve e superfici lo dimostra nel secondo capitolo come teorema della tangente che ruota.

::: theorem thm:phpl-orbit-encloses (Un'orbita chiusa circonda equilibri)
Sia $\Gamma$ un'orbita chiusa dell'@eq:phpl-system, percorsa in senso antiorario, il cui interno sia contenuto in $W$. Allora $I_{\mathbf{f}}(\Gamma) = 1$. Se $\mathbf{f}$ è di classe $C^2$, allora l'interno di $\Gamma$ contiene un equilibrio e, se ne contiene un numero finito, la somma dei loro indici è $1$.
:::

::: proof
Sia $\mathbf{x}$ una soluzione su $\Gamma$ di periodo minimo $T$, e sia $\gamma(s) = \mathbf{x}(Ts)$. Allora $\gamma$ è una curva chiusa semplice di classe $C^1$ e $\gamma' = T \mathbf{f}(\gamma) \ne \mathbf{0}$, con $\gamma'(0) = \gamma'(1)$. Quindi $\mathbf{f} \circ \gamma$ è un multiplo positivo di $\gamma'$ e, per il @lem:phpl-hopf, il suo numero di avvolgimento è $\pm 1$, con il segno della direzione di $\gamma$. Se $\mathbf{x}$ gira in senso antiorario, si ha $I_{\mathbf{f}}(\Gamma) = 1$. Se gira in senso orario, il numero di avvolgimento è $-1$, e percorrere $\Gamma$ in senso antiorario inverte il segno, quindi di nuovo $I_{\mathbf{f}}(\Gamma) = 1$.

Sia $\mathbf{f}$ di classe $C^2$. Se non ci fosse alcun equilibrio all'interno di $\Gamma$, allora il @thm:phpl-index-sum con $k = 0$ darebbe $I_{\mathbf{f}}(\Gamma) = 0$. L'ultima affermazione è il @thm:phpl-index-sum.
:::

Quindi un'orbita chiusa non può stare, insieme al suo interno, in una regione priva di equilibri, e non può circondare solo una sella. Può però stare in una corona circolare privo di equilibri, purché il buco ne contenga uno.

::: example ex:phpl-lv-index (I cicli circondano il punto di coesistenza)
Nel @thm:phpl-lotka-volterra i cicli circondano $\mathbf{p} = (c/d, a/b)$. La matrice jacobiana in $\mathbf{p}$ è $\begin{pmatrix} 0 & -bc/d \\ ad/b & 0 \end{pmatrix}$ con determinante $ac > 0$, quindi $I_{\mathbf{f}}(\mathbf{p}) = 1$, in accordo con il @thm:phpl-orbit-encloses.
:::

::: example ex:phpl-competition-no-cycle (Le specie in competizione non oscillano)
Per le specie in competizione dell'@eq:phpl-competition, un'orbita chiusa non può intersecare gli assi, poiché sono invarianti e formati da orbite. Sta quindi nel quadrante aperto $Q$. Il complementare di $Q$ è connesso, illimitato e disgiunto dall'orbita, quindi sta all'esterno, e l'interno dell'orbita è contenuto in $Q$. L'unico equilibrio in $Q$ è la sella $(1, 1)$, con indice $-1$. Per il @thm:phpl-orbit-encloses non esiste un'orbita chiusa.
:::

::: check chk:phpl-equilibrium-index
1. Qual è l'indice dell'equilibrio $(0, 0)$ di $x' = 2x + y$, $y' = x - 3y$?
2. Un campo di classe $C^2$ ha esattamente due equilibri, entrambi selle. Può avere un'orbita chiusa?
3. Un'orbita chiusa circonda tre equilibri con $\det D\mathbf{f} \ne 0$. Quanti di essi possono essere selle?
:::
