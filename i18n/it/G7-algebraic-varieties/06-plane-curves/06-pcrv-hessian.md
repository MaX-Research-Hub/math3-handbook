---
title: Flessi e la curva hessiana
source: content/G7-algebraic-varieties/06-plane-curves/06-pcrv-hessian.md
source_hash: "55533963"
translator: agent
reviewed_by: ""
---

## Tangenti che aderiscono troppo bene

In un punto liscio la retta tangente incontra la curva con ordine almeno $2$ (@prop:pcrv-lines). Sulla cubica $y = x^3 - 3x$ la tangente in $(a, b)$ ha pendenza $3a^2 - 3$, e lungo la tangente si ottiene
$$ (a + t)^3 - 3(a + t) - b - (3a^2 - 3)t = 3at^2 + t^3 . $$
Per $a \ne 0$ l'ordine è $2$, se $\operatorname{char} k \ne 3$. Per $a = 0$ è $3$.

Un *flesso* di una curva $F$ è un punto liscio $p$ di $F$ la cui retta tangente $L$ incontra $F$ in $p$ con ordine almeno $3$, oppure è una componente di $F$. Se $F$ non ha fattori ripetuti, questo significa $\operatorname{ord}_p(L) \ge 3$.

Le derivate seconde di $F$ formano una matrice simmetrica. Con $x_1, x_2, x_3$ al posto di $x, y, z$ scriviamo
$$ H(F) = \left( \frac{\partial^2 F}{\partial x_i\,\partial x_j} \right)_{1 \le i, j \le 3} , \qquad h_F = \det H(F) . $$

::: definition def:pcrv-hessian (Curva hessiana)
Sia $F$ una curva di grado $d \ge 2$. Il polinomio $h_F$ è $0$ oppure una forma di grado $3(d - 2)$. Se non è costante, definisce la **curva hessiana** di $F$.
:::

::: lean def:pcrv-hessian
:::

Sotto un cambio di coordinate $A$ la regola della catena dà $H(F \circ A) = A^{\mathsf{T}}\,(H(F) \circ A)\,A$. Quindi
$$ h_{F \circ A} = (\det A)^2 \; h_F \circ A , $$ {#eq:pcrv-hessian-change}
e la curva hessiana si muove insieme a $F$.

::: theorem thm:pcrv-hessian (Flessi e Hessiana) {lean="none: Mathlib has the Euler identity, but not the flexes of a plane curve as points where the tangent meets with order at least 3, so their relation to the Hessian has no statement there"}
Sia $F$ una curva di grado $d \ge 2$ e sia $2(d - 1) \ne 0$ in $k$. Questo vale se $\operatorname{char} k = 0$ oppure $\operatorname{char} k > d$.

1. Un punto liscio $p$ di $F$ è un flesso esattamente quando $h_F(p) = 0$.
2. In ogni punto singolare di $F$ l'hessiana $h_F$ è $0$.
:::

::: proof
Sia $p = [a]$, sia $H$ la matrice $H(F)$ calcolata in $a$ e sia $\nabla F$ la riga delle derivate prime in $a$. Queste derivate sono forme di grado $d - 1$, quindi l'identità di Eulero dice
$$ a^{\mathsf{T}} H = (d - 1)\,\nabla F . $$ {#eq:pcrv-euler-second}
Se $p$ è singolare, allora $\nabla F = 0$. Quindi $a^{\mathsf{T}}H = 0$ con $a \ne 0$, e $\det H = 0$. Questa è la parte 2.

Sia $p$ liscio. La retta tangente è formata dai punti $[v]$ con $\nabla F \cdot v = 0$. Contiene $a$, poiché $\nabla F \cdot a = dF(a) = 0$. Scegli $v_0$ in modo che $a, v_0$ sia una base di questo piano in $k^3$, e un vettore $w$ fuori da questo piano. Allora $\beta = (d - 1)\,\nabla F \cdot w \ne 0$. Per l'@eq:pcrv-euler-second si ha $a^{\mathsf{T}}Ha = 0$, $a^{\mathsf{T}}Hv_0 = 0$ e $a^{\mathsf{T}}Hw = \beta$. Sia $B$ la matrice con colonne $a, v_0, w$. Con $\gamma = v_0^{\mathsf{T}}Hv_0$ si ottiene
$$ B^{\mathsf{T}}HB = \begin{pmatrix} 0 & 0 & \beta \\ 0 & \gamma & * \\ \beta & * & * \end{pmatrix} , \qquad (\det B)^2 \det H = -\beta^2\gamma . $$
Quindi $h_F(p) = 0$ esattamente quando $\gamma = 0$.

Sulla retta tangente, la formula di Taylor al grado $2$ è
$$ F(a + tv_0) = F(a) + t\,\nabla F \cdot v_0 + \tfrac{1}{2}t^2\,v_0^{\mathsf{T}}Hv_0 + \cdots = \tfrac{1}{2}\gamma t^2 + (\text{termini di grado almeno } 3) . $$
Quindi $\gamma = 0$ significa che $F$ si annulla sulla retta tangente in $p$ con ordine almeno $3$, oppure identicamente.
:::

::: corollary cor:pcrv-flex (Esistenza dei flessi) {lean="none: Mathlib has no flexes of plane curves and no Bezout's theorem, which the existence of a flex needs"}
Sia $F$ una curva liscia di grado $d \ge 3$ e sia $2(d - 1) \ne 0$ in $k$. Allora $F$ ha un flesso.
:::

::: proof
Se $h_F = 0$, ogni punto è un flesso. Altrimenti $h_F$ è una forma di grado $3(d - 2) \ge 3$. Due forme di grado positivo in tre variabili hanno uno zero comune in $\mathbb{P}^2$ (@cor:vdim-many-equations). Uno zero comune di $F$ e $h_F$ è un punto liscio di $F$, quindi è un flesso.
:::

::: example ex:pcrv-fermat (Nove flessi)
Sia $\operatorname{char} k \ne 2, 3$ e $F = x^3 + y^3 + z^3$. Le derivate $3x^2, 3y^2, 3z^2$ non hanno uno zero comune, quindi $F$ è liscia. La matrice $H(F)$ è diagonale e $h_F = 216\,xyz$. Quindi i flessi sono i punti della curva con $xyz = 0$. Per $x = 0$ sono i punti $[0 : 1 : -\varepsilon]$ con $\varepsilon^3 = 1$. Lo stesso vale per $y = 0$ e $z = 0$, e nessun punto ha due coordinate nulle. Si ottengono nove flessi. La curva hessiana è un triangolo, e ogni lato ne contiene tre.

Tre flessi sono reali: $[0 : 1 : -1]$, $[1 : 0 : -1]$ e $[1 : -1 : 0]$. Stanno sulla retta $x + y + z = 0$.
:::

Nella @fig:pcrv-hessian la curva hessiana non è un triangolo.

::: figure fig:pcrv-hessian {fig=g7-pcrv-hessian width=0.68}
Una cubica liscia della famiglia $x^3 + y^3 + z^3 + 3\lambda xyz$ e la sua curva hessiana, tratteggiata, in un pezzo affine reale. Si incontrano nei tre flessi reali, che stanno su una retta. Gli altri sei flessi non sono reali.
:::

Sia $\operatorname{char} k \ne 2, 3$ e sia $F = x^3 + y^3 + z^3 + 3\lambda xyz$ la cubica della @fig:pcrv-hessian. La sua hessiana appartiene alla stessa famiglia:
$$ h_F = -54\lambda^2(x^3 + y^3 + z^3) + 54(4 + \lambda^3)\,xyz . $$ {#eq:pcrv-hesse-family}
Su $F$ si ha $x^3 + y^3 + z^3 = -3\lambda xyz$, quindi lì $h_F = 216(1 + \lambda^3)\,xyz$. Per $\lambda^3 \ne -1$ i punti comuni sono di nuovo i nove punti dell'@ex:pcrv-fermat.

::: pitfall pit:pcrv-small-characteristic (L'hessiana in caratteristica piccola)
Sia $\operatorname{char} k = 3$ e $F = yz^3 - x^2z^2 - x^4$, la curva di $y = x^2 + x^4$. Qui $d = 4$, quindi $d - 1 = 0$ in $k$. La derivata $\partial F/\partial y = z^3$ ha derivate $0$, $0$ e $3z^2 = 0$. Quindi $H(F)$ ha una riga di zeri e $h_F = 0$. Ma nessun punto $(a, b)$ è un flesso: lungo la tangente i termini di grado $2$ sono $(1 + 6a^2)t^2 = t^2$. In caratteristica $2$ la matrice simmetrica $H(F)$ ha diagonale $0$ per ogni $F$, quindi $h_F = 0$ per ogni curva.
:::

::: check chk:pcrv-hessian
1. Dimostra con l'hessiana che una conica liscia non ha flessi se $\operatorname{char} k \ne 2$.
2. Trova i flessi di $yz^2 = x^3$ per $\operatorname{char} k \ne 2, 3$. La curva è liscia?
3. Una curva $F$ contiene la retta $L$ come componente. Perché $L$ divide $h_F$, se $2(d - 1) \ne 0$ in $k$?
:::
