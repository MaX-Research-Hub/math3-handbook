---
title: Curvatura di Ricci e scomposizione
source: content/G8-riemannian-geometry/04-curvature/04-rcur-ricci.md
source_hash: "19d6a86b"
translator: agent
reviewed_by: ""
---

::: definition def:rcur-ricci (Curvatura di Ricci e scalare)
La **curvatura di Ricci** è la forma bilineare $\operatorname{Ric}(Y, Z) = \operatorname{tr} \big( X \mapsto R(X, Y) Z \big)$, e la **curvatura scalare** è la sua traccia. In una base ortonormale di $T_pM$
$$ \operatorname{Ric}(Y, Z) = \sum_i \langle R(e_i, Y) Z, e_i \rangle , \qquad \operatorname{scal} = \sum_j \operatorname{Ric}(e_j, e_j) . $$ {#eq:rcur-ricci}
Una **metrica di Einstein** è una metrica con $\operatorname{Ric} = \lambda g$ per una costante $\lambda$.
:::

Per la parte 3 della @prop:rcur-symmetries la forma $\operatorname{Ric}$ è simmetrica. Se $e_1 = v$ è un versore, allora
$$ \operatorname{Ric}(v, v) = \sum_{i \ge 2} K(e_i, v) , \qquad \operatorname{scal} = \sum_{i \ne j} K(e_i, e_j) . $$ {#eq:rcur-averages}
Quindi $\operatorname{Ric}(v, v)$ è $n - 1$ volte la media di $K$ sui piani che contengono $v$, e la curvatura scalare è una somma su tutte le coppie. Per $n = 2$ si ha $\operatorname{Ric} = K g$ e $\operatorname{scal} = 2K$. Per curvatura costante $k$ ottieni $\operatorname{Ric} = (n-1) k \, g$ e $\operatorname{scal} = n(n-1) k$.

::: example ex:rcur-einstein-product (Una metrica di Einstein con piani diversi)
In $S^2 \times S^2$ prendi una base ortonormale $e_1, e_2, f_1, f_2$ dei due fattori. Solo i piani di $e_1, e_2$ e di $f_1, f_2$ hanno curvatura $1$, e i quattro altri hanno $0$. Quindi $\operatorname{Ric}(e_i, e_i) = \operatorname{Ric}(f_i, f_i) = 1$. Anche i termini misti si annullano, perché $R$ è la somma dei tensori dei fattori. Quindi $\operatorname{Ric} = g$. La metrica è di Einstein, ma la curvatura sezionale assume tutti i valori da $0$ a $1$. Per $n = 3$ questo non può accadere (@exr:rcur-einstein-three).
:::

## La seconda identità di Bianchi

Le derivate $\nabla R$ e $\nabla \operatorname{Ric}$ sono definite dalla regola del prodotto della @prop:lcc-induced. Quindi $(\nabla_X R)(Y, Z)W$ è $\nabla_X (R(Y, Z) W)$ meno i tre termini con $\nabla_X$ su $Y$, su $Z$ e su $W$. La divergenza di $\operatorname{Ric}$ è la $1$-forma $(\operatorname{div} \operatorname{Ric})(Z) = \sum_i (\nabla_{e_i} \operatorname{Ric})(e_i, Z)$.

::: theorem thm:rcur-bianchi (Seconda identità di Bianchi)
Per tutti i vettori $X, Y, Z, W$ in un punto
$$ (\nabla_X R)(Y, Z) W + (\nabla_Y R)(Z, X) W + (\nabla_Z R)(X, Y) W = 0 . $$ {#eq:rcur-bianchi}
Quindi $\operatorname{div} \operatorname{Ric} = \frac{1}{2} \, d \operatorname{scal}$.
:::

::: proof
Scegli coordinate normali in $p$ (@prop:rgeo-normal-coordinates). Lì $g_{ij} = \delta_{ij}$ e $\nabla_i \partial_j = 0$ in $p$. Per linearità siano $X, Y, Z, W$ uguali a $\partial_i, \partial_j, \partial_k, \partial_l$. In $p$ i tre termini aggiuntivi in $\nabla R$ si annullano, quindi
$$ (\nabla_i R)(\partial_j, \partial_k) \partial_l = \nabla_i \nabla_j \nabla_k \partial_l - \nabla_i \nabla_k \nabla_j \partial_l \quad \text{in } p . $$
Somma i due termini ciclici e raggruppa i sei termini secondo l'ultimo indice. I due che terminano con $\nabla_k$ danno $\nabla_i \nabla_j \nabla_k \partial_l - \nabla_j \nabla_i \nabla_k \partial_l = R(\partial_i, \partial_j)(\nabla_k \partial_l)$. Questo vale $0$ in $p$, perché $R$ è un tensore e $\nabla_k \partial_l = 0$ in $p$. Le altre due coppie si annullano per lo stesso motivo.

Per la seconda affermazione indica con $R_{ijkl;m}$ le componenti di $\nabla_{\partial_m} R$ in $p$. Per l'@eq:rcur-ricci, $\operatorname{Ric}_{jk} = \sum_i R_{ijki}$. In $R_{jkli;i} + R_{kili;j} + R_{ijli;k} = 0$ poni $l = k$ e somma su $i$ e $k$. La derivata covariante commuta con le tracce, perché $\nabla g = 0$. Per le simmetrie $\sum_k R_{jkki} = \operatorname{Ric}_{ji}$, $\sum_{i,k} R_{kiki} = -\operatorname{scal}$ e $\sum_i R_{ijki} = \operatorname{Ric}_{jk}$. Quindi $\sum_i \operatorname{Ric}_{ij;i} - \partial_j \operatorname{scal} + \sum_k \operatorname{Ric}_{jk;k} = 0$. Le due somme sono uguali, e ognuna è la componente $j$-esima di $\operatorname{div} \operatorname{Ric}$.
:::

Per $n \ge 3$ il fattore $\lambda$ è costante anche se si chiede solo una funzione. Questo è il **teorema di Schur sulla curvatura**.

::: theorem thm:rcur-schur (Teorema di Schur)
Sia $M$ connessa con $n \ge 3$.

1. Se $\operatorname{Ric} = \lambda g$ per una funzione $\lambda \colon M \to \mathbb{R}$, allora $\lambda$ è costante e $g$ è una metrica di Einstein.
2. Se in ogni punto tutti i piani hanno la stessa curvatura sezionale $k(p)$, allora $k$ è costante.
:::

::: proof
Per la parte 1, prendi le tracce: $\operatorname{scal} = n\lambda$. Poiché $\nabla g = 0$, vale $(\operatorname{div}(\lambda g))(Z) = \sum_i (e_i \lambda) \langle e_i, Z \rangle = d\lambda(Z)$. Quindi il @thm:rcur-bianchi dà $d\lambda = \frac{n}{2} \, d\lambda$. Per $n \ne 2$ questo implica $d\lambda = 0$, e su una varietà connessa $\lambda$ è costante.

Per la parte 2, il @cor:rcur-constant dà $\operatorname{Ric} = (n-1) k \, g$. Per la parte 1 la funzione $(n-1)k$ è costante.
:::

Tutte e due le condizioni sono necessarie. Per $n = 2$ l'ipotesi della parte 2 è vuota. Su due sfere disgiunte di raggi diversi $k$ non è costante.

## L'operatore di curvatura

Per le simmetrie 1 e 3 esiste un'unica applicazione lineare $\hat{R} \colon \Lambda^2 T_pM \to \Lambda^2 T_pM$ tale che
$$ \langle \hat{R}(x \wedge y), z \wedge w \rangle = R(x, y, w, z) , \qquad \langle x \wedge y, z \wedge w \rangle = \langle x, z \rangle \langle y, w \rangle - \langle x, w \rangle \langle y, z \rangle . $$ {#eq:rcur-operator}
Questo è l'**operatore di curvatura**. È simmetrico, quindi ha una base ortonormale di autovettori. Per $x, y$ ortonormali si ha $K(x, y) = \langle \hat{R}(x \wedge y), x \wedge y \rangle$. Quindi le curvature sezionali in $p$ sono comprese tra il più piccolo e il più grande autovalore di $\hat{R}$. Per curvatura costante $\hat{R} = k \cdot 1$. In $S^2 \times S^2$ gli autovalori sono $1, 1, 0, 0, 0, 0$. Per $n \ge 4$ non ogni elemento unitario di $\Lambda^2 T_pM$ è un prodotto $x \wedge y$, quindi le curvature sezionali possono non raggiungere i due autovalori estremi.

## Tre parti del tensore

Quanto sa $\operatorname{Ric}$ di $R$? Per forme bilineari simmetriche $h, k$ su $V$ poni
$$ (h \odot k)(x, y, z, w) = h(x, w) k(y, z) + h(y, z) k(x, w) - h(x, z) k(y, w) - h(y, w) k(x, z) . $$ {#eq:rcur-odot}
Questa forma appartiene a $\mathcal{R}(V)$. Avere curvatura costante $c$ significa $R = \frac{c}{2} \, g \odot g$.

::: proposition prop:rcur-decomposition (Parte scalare, parte di Ricci e parte di Weyl)
Sia $n \ge 3$. Esiste esattamente una forma simmetrica $P$ e una $W \in \mathcal{R}(T_pM)$ con forma di Ricci nulla, tali che
$$ R = P \odot g + W , \qquad P = \frac{1}{n-2} \Big( \operatorname{Ric} - \frac{\operatorname{scal}}{2(n-1)} \, g \Big) . $$ {#eq:rcur-decomposition}
Le forme $W$ di questo tipo formano uno spazio di dimensione $\frac{1}{12} n(n+1)(n+2)(n-3)$. È $0$ per $n = 3$ e $10$ per $n = 4$.
:::

::: proof
Sia $\operatorname{Ric}(T)$ la forma di Ricci di $T \in \mathcal{R}(T_pM)$. Per $h$ simmetrica, poni $x = w = e_i$ in $h \odot g$ e somma. Si ottiene
$$ \operatorname{Ric}(h \odot g) = (\operatorname{tr} h) \, g + n h - h - h = (\operatorname{tr} h) \, g + (n-2) h . $$ {#eq:rcur-ricci-odot}
Se questa è $0$, allora la sua traccia $(2n - 2) \operatorname{tr} h$ è $0$, quindi $\operatorname{tr} h = 0$ e $h = 0$ per $n \ge 3$. Quindi $h \mapsto \operatorname{Ric}(h \odot g)$ è un'applicazione lineare iniettiva dalle forme simmetriche a se stesse, ed è biiettiva. Quindi esiste esattamente una $P$ tale che $\operatorname{Ric}(P \odot g) = \operatorname{Ric}$, e allora $W = R - P \odot g$. La $P$ data ha $\operatorname{tr} P = \frac{\operatorname{scal}}{2(n-1)}$, e l'@eq:rcur-ricci-odot lo conferma.

L'applicazione $\operatorname{Ric}$ da $\mathcal{R}(T_pM)$ alle forme simmetriche è quindi suriettiva. Il suo nucleo ha dimensione $\frac{1}{12} n^2(n^2 - 1) - \frac{1}{2} n(n+1) = \frac{1}{12} n(n+1)(n^2 - n - 6)$, e $n^2 - n - 6 = (n+2)(n-3)$.
:::

La parte $W$ è il **tensore di curvatura di Weyl**. Si può scomporre $P$ ancora una volta, in un multiplo di $g$ e una forma di traccia $0$. Con $\operatorname{Ric}_0 = \operatorname{Ric} - \frac{\operatorname{scal}}{n} \, g$
$$ R = \frac{\operatorname{scal}}{2n(n-1)} \, g \odot g + \frac{1}{n-2} \operatorname{Ric}_0 \odot \, g + W . $$ {#eq:rcur-three-parts}
Una metrica è di Einstein esattamente quando la seconda parte è $0$ e $\operatorname{scal}$ è costante. Per $n = 3$ si ha $W = 0$, quindi $\operatorname{Ric}$ determina $R$. Per $n \ge 4$ non è così: $S^2 \times S^2$ e una sfera del raggio giusto hanno tutte e due $\operatorname{Ric} = g$. La Sezione 4.7 mostra che il cambio $g \mapsto e^{2u} g$ moltiplica $W$ soltanto per $e^{2u}$.

::: check chk:rcur-ricci
1. Calcola $\operatorname{Ric}$ e $\operatorname{scal}$ di $S^2 \times \mathbb{R}$. È di Einstein?
2. Quale raggio ha una sfera $S^4(r)$ con $\operatorname{Ric} = g$?
3. Dove nella dimostrazione del @thm:rcur-schur si usa $n \ne 2$?
:::
