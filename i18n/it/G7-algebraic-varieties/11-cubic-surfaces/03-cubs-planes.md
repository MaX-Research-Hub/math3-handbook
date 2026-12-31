---
title: Cinque piani
source: content/G7-algebraic-varieties/11-cubic-surfaces/03-cubs-planes.md
source_hash: "ffc48d97"
translator: agent
reviewed_by: ""
---

## I piani per una retta

Sia $S = V(F)$ una superficie cubica liscia. Per il @thm:grsm-lines-surfaces contiene una retta $l$. Un piano $H$ per $l$ taglia $S$ in $l$ e in una conica, per la @prop:cubs-plane-sections. Ruotando $H$ attorno a $l$, la conica cambia. Per quali piani è una coppia di rette?

Scegli coordinate $x, y, z, w$ tali che $l$ sia $z = w = 0$. Poiché $F = 0$ su $l$, ogni termine di $F$ contiene $z$ oppure $w$. Ordiniamo secondo le potenze di $x$ e $y$:
$$ F = ax^2 + bxy + cy^2 + dx + ey + f . $$ {#eq:cubs-sorted}
Qui $a, \dots, f \in k[z, w]$ sono $0$ oppure forme, con $a, b, c$ di grado $1$, $d, e$ di grado $2$ e $f$ di grado $3$. I piani per $l$ sono gli insiemi
$$ H_{[\lambda : \mu]} = \{ [x : y : \lambda s : \mu s] \} , \qquad [\lambda : \mu] \in \mathbb{P}^1 , $$ {#eq:cubs-pencil}
e $[x : y : s]$ sono coordinate in $H_{[\lambda : \mu]}$, con $l$ come retta $s = 0$. La sezione è
$$ F(x, y, \lambda s, \mu s) = s \, (ax^2 + bxy + cy^2 + dxs + eys + fs^2) , $$ {#eq:cubs-section}
dove $a, \dots, f$ indicano ora i valori in $(\lambda, \mu)$. Il fattore tra parentesi è la *conica residua* di $H_{[\lambda : \mu]}$.

::: lemma lem:cubs-conic (Quando una conica è una coppia di rette) {lean="none: Mathlib does not have the criterion that a ternary quadratic form is a product of two linear forms exactly when this determinant vanishes, in every characteristic"}
Sia $q = ax^2 + bxy + cy^2 + dxs + eys + fs^2$ una forma a coefficienti in $k$, e sia
$$ \Delta(q) = 4acf + bde - ae^2 - cd^2 - fb^2 . $$ {#eq:cubs-delta}
Allora $\Delta(q) = 0$ se e solo se $q$ è prodotto di due forme lineari. Questo vale in ogni caratteristica.
:::

::: proof
*Cambio di coordinate.* Sia $q'$ la forma ottenuta da $q$ con una sostituzione lineare di matrice $M$. Allora $\Delta(q') = (\det M)^2\Delta(q)$. Questa è un'identità tra polinomi a coefficienti interi in $a, \dots, f$ e negli elementi di $M$. Su $\mathbb{Q}$ vale, perché $2\Delta(q)$ è il determinante della matrice simmetrica
$$ \begin{pmatrix} 2a & b & d \\ b & 2c & e \\ d & e & 2f \end{pmatrix} . $$ {#eq:cubs-hessian}
Quindi vale su ogni campo.

*Un prodotto.* Se $q$ è prodotto di due forme lineari, allora in coordinate opportune $q = xy$ oppure $q = ax^2$. In tutti e due i casi $\Delta(q) = 0$.

*Il viceversa.* Sia $\Delta(q) = 0$. Basta trovare un punto $p$ dove $q$ e le sue tre derivate sono nulle. Poi portiamo $p$ in $[0 : 0 : 1]$. Lì $d = e = f = 0$, quindi $q$ è una forma solo in $x$ e $y$, ed è $0$ oppure prodotto di due forme lineari (@prop:pvar-line-hypersurface).

La matrice dell'@eq:cubs-hessian manda $(x, y, s)$ nelle tre derivate di $q$. Se $\operatorname{char} k \ne 2$, il suo determinante è $0$, quindi esiste un punto $p$ dove le derivate sono nulle. La formula di Eulero $2q = xq_x + yq_y + sq_s$ dà $q(p) = 0$.

Sia $\operatorname{char} k = 2$. Se $b = d = e = 0$, allora $q = ax^2 + cy^2 + fs^2$ è il quadrato di una forma lineare, perché $k$ contiene radici quadrate. Altrimenti sia $p = [e : d : b]$. Le tre derivate $by + ds$, $bx + es$, $dx + ey$ sono nulle in $p$. Inoltre $q(e, d, b) = ae^2 + cd^2 + fb^2 + 3bde = \Delta(q) = 0$.
:::

Per le coniche residue, $\Delta$ è una funzione del piano. Per i gradi di $a, \dots, f$, ognuno dei suoi cinque termini è $0$ oppure una forma di grado $5$ in $\lambda$ e $\mu$. Per esempio il grado di $acf$ è $1 + 1 + 3$, e quello di $bde$ è $1 + 2 + 2$. Quindi se $\Delta \ne 0$, ci sono al massimo cinque piani con $\Delta = 0$. Altre coordinate con la stessa retta $l$ cambiano $\Delta$ solo con una sostituzione lineare di $\lambda, \mu$ e un fattore costante, per la dimostrazione del @lem:cubs-conic.

La @fig:cubs-five-planes mostra quello che stiamo per dimostrare.

::: definition def:cubs-tritangent (Piano tritangente)
Un **piano tritangente** di una superficie cubica liscia $S$ è un piano che taglia $S$ in tre rette.
:::

::: lean def:cubs-tritangent
:::

Se le tre rette non passano per uno stesso punto, allora il piano è il piano tangente nei tre punti dove due di queste si incontrano. Questa è la ragione del nome.

::: theorem thm:cubs-five-planes (Cinque piani per una retta) {lean="none: Mathlib has no tritangent planes of a smooth cubic surface with their parameters as zeros of a quintic, so this theorem has no statement there"}
Sia $l$ una retta su una superficie cubica liscia $S$.

1. Esistono esattamente cinque piani tritangenti $H_1, \dots, H_5$ che contengono $l$. I loro parametri sono gli zeri di $\Delta$, e ogni zero è semplice.
2. Siano $l_i$ e $l_i'$ le altre due rette di $S$ in $H_i$. Le dieci rette $l_1, l_1', \dots, l_5, l_5'$ sono distinte, incontrano $l$, e ogni retta di $S$ che incontra $l$ e diversa da $l$ è una di queste.
3. Se $i \ne j$, allora $l_i$ e $l_i'$ non incontrano $l_j$ né $l_j'$.
:::

::: proof
*Parte 1.* Per il @lem:cubs-conic e la @prop:cubs-plane-sections, i piani tritangenti per $l$ sono i piani con $\Delta = 0$. La forma $\Delta$ è $0$, oppure ha uno zero in $\mathbb{P}^1$. Quindi esiste un piano $H$ con $\Delta = 0$. Scegli le coordinate in modo che $H$ sia $w = 0$, cioè $[\lambda : \mu] = [1 : 0]$. Diciamo che il coefficiente di $\lambda^4\mu$ in $\Delta$ non è $0$. Allora $\Delta \ne 0$ e lo zero è semplice. Poiché questo vale per ogni zero, ce ne sono cinque.

Il piano $H$ contiene $l$ e altre due rette $m$ e $n$ di $S$. In $H$ la retta $l$ è $z = 0$. Scriviamo $F = F_H(x, y, z) + wQ$. Contiamo modulo $\mu^2$ con $\lambda = 1$, cioè con $z = 1$ e modulo $w^2$.

*Primo caso: $l$, $m$, $n$ non passano per uno stesso punto.* Allora possiamo scegliere $x$ e $y$ in modo che $m$ sia $x = 0$ e $n$ sia $y = 0$ in $H$. Dopo una divisione per una costante, $F = xyz + wQ$. Quindi $b = z + b_1w$ con una costante $b_1$, e $w$ divide $a$, $c$, $d$, $e$ e $f$. Ogni termine di $\Delta$ diverso da $fb^2$ ha due fattori che $w$ divide. Perciò
$$ \Delta \equiv -f_1\lambda^4\mu \pmod{\mu^2} , $$
dove $f_1$ è il coefficiente di $z^2w$ in $F$. Il punto $[0 : 0 : 1 : 0]$ appartiene a $S$. Le derivate di $F$ rispetto a $x$, $y$, $z$ in quel punto sono $0$, mentre la derivata rispetto a $w$ è $f_1$. Poiché $F$ è liscia, $f_1 \ne 0$.

*Secondo caso: $l$, $m$, $n$ passano per un punto $p$.* Scegli $x$ e $y$ tali che $p = [0 : 1 : 0 : 0]$, e tali che $m$ sia $x = 0$ e $n$ sia $x = z$ in $H$. Allora $F = xz(x - z) + wQ$. Quindi $a = z + a_1w$ e $d = -z^2 + w(\cdots)$, e $w$ divide $b$, $c$, $e$ e $f$. L'unico termine di $\Delta$ senza fattore $w^2$ è $cd^2$. Quindi
$$ \Delta \equiv -c_1\lambda^4\mu \pmod{\mu^2} , $$
dove $c_1$ è il coefficiente di $y^2w$ in $F$. In $p$ le derivate di $F$ rispetto a $x$, $y$, $z$ sono nulle, e la derivata rispetto a $w$ è $c_1$. Quindi $c_1 \ne 0$.

*Parte 2.* Due piani $H_i$ e $H_j$ hanno in comune solo $l$. Quindi le dieci rette sono distinte, e ognuna incontra $l$, perché sta in un piano con $l$. Sia $m \ne l$ una retta di $S$ che incontra $l$. Il piano $H$ per $l$ e $m$ taglia $S$ in $l$, in $m$ e in una terza retta. Quindi $H$ è uno degli $H_i$, e $m$ è $l_i$ oppure $l_i'$.

*Parte 3.* Un punto comune di $l_i$ e $l_j$ appartiene a $H_i \cap H_j = l$. Allora $l$, $l_i$ e $l_j$ sono tre rette di $S$ per un punto. Per la @prop:cubs-three-lines stanno in un piano, ma $H_i \ne H_j$. Lo stesso vale per le altre coppie.
:::

::: figure fig:cubs-five-planes {fig=g7-cubs-five-planes width=0.85}
Una retta $l$ di una superficie cubica liscia, disegnata al centro, e i suoi cinque piani tritangenti. Ogni piano contiene altre due rette della superficie. La superficie stessa non è disegnata. Rette in piani diversi non si incontrano.
:::

Quindi ogni retta di $S$ ne incontra esattamente dieci altre.

::: example ex:cubs-fermat-planes (Una retta della superficie di Fermat)
Sia $\operatorname{char} k \ne 3$, e sia $l$ la retta $x + y = z + w = 0$ della superficie di Fermat. Usiamo $u = x + y$ e $v = z + w$ al posto di $y$ e $w$. Poiché $x^3 + y^3 = u(3x^2 - 3ux + u^2)$, il piano $u = \lambda s$, $v = \mu s$ ha conica residua
$$ \lambda(3x^2 - 3\lambda xs + \lambda^2s^2) + \mu(3z^2 - 3\mu zs + \mu^2s^2) = 0 $$ {#eq:cubs-fermat-conic}
nelle coordinate $x$, $z$, $s$. Con $a = 3\lambda$, $b = 0$, $c = 3\mu$, $d = -3\lambda^2$, $e = -3\mu^2$ e $f = \lambda^3 + \mu^3$ si ottiene
$$ \Delta = 36\lambda\mu(\lambda^3 + \mu^3) - 27\lambda\mu^4 - 27\lambda^4\mu = 9\lambda\mu(\lambda^3 + \mu^3) . $$
Questa forma ha cinque zeri semplici: $\lambda = 0$, $\mu = 0$ e $\lambda = -\omega\mu$ con $\omega^3 = 1$. Il piano $\mu = 0$ è $z + w = 0$. Contiene $l$ e le rette $x + \omega y = z + w = 0$ per le due altre radici cubiche $\omega \ne 1$.
:::

Una volta che sappiamo che $H$ taglia $S$ in tre rette distinte, la dimostrazione usa la liscezza di $S$ solo con una derivata in un punto. Se $S$ ha un punto singolare fuori da $l$, allora $\Delta$ è $0$ oppure ha uno zero multiplo (@exr:cubs-multiple-root).

::: check chk:cubs-planes
1. Sia $l$ la retta dell'@ex:cubs-fermat-planes. Per quali dei suoi cinque piani le tre rette passano per un punto, se $\operatorname{char} k \ne 2$?
2. La superficie $xyz = w^3$ contiene la retta $x = w = 0$. Calcola la forma $\Delta$ per questa retta. Che cosa dice il risultato?
3. In un piano tritangente, due delle tre rette possono essere uguali?
:::
