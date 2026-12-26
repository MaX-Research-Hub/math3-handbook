---
title: Soluzioni
source: content/A2-advanced-linear-algebra/03-duality/solutions.md
source_hash: "13b501eb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dual-functionals
1. $x_1 - 2x_3$ e $0$ sono funzionali. $x_1 x_2$ non lo è, poiché raddoppiando il vettore il suo valore si moltiplica per 4. $x_2 + 1$ non lo è, poiché il suo valore nel vettore nullo è 1.
2. $\varphi(x, y) = 3x - y$, quindi $\varphi(2, 5) = 6 - 5 = 1$. Il nucleo è la retta $3x - y = 0$, generata da $(1, 3)$.
3. Per $p = a + bx + cx^2$ il valore è $(a + b + c) + b = a + 2b + c$, quindi la riga è $(1, 2, 1)$.
:::

::: answer chk:dual-basis
1. La matrice con colonne $b_1, b_2$ è $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, con inversa $\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix}$. Le sue righe danno $\varphi_1 = x - y$ e $\varphi_2 = y$.
2. $\varphi_1(v) = 2$ e $\varphi_2(v) = 3$. Infatti $2(1, 0) + 3(1, 1) = (5, 3)$.
3. Per l'@eq:dual-expansions, $\varphi = 2\varphi_1 + 0 \varphi_2 - \varphi_3 = 2\varphi_1 - \varphi_3$.
:::

::: answer chk:dual-double-dual
1. $\operatorname{ev}_v(\varphi) = \varphi(1, 2) = 3 - 2 = 1$.
2. La dimostrazione usa $\dim V^{**} = \dim V$, che deriva dal @thm:dual-basis. Per $F[x]$ i funzionali coordinata non generano $V^{*}$: il funzionale $p \mapsto p(1)$, cioè la somma di tutti i coefficienti, non è una combinazione finita di essi. Quindi il conteggio della dimensione non funziona e, per la @prop:dual-double-dual-infinite, nemmeno la conclusione vale.
3. Sì: $(\operatorname{ev}_v + \operatorname{ev}_w)(\varphi) = \varphi(v) + \varphi(w) = \varphi(v + w)$. Questo dice che $E$ preserva le somme, metà della linearità di $E$.
:::

::: answer chk:dual-annihilators
1. $W$ ha dimensione 2, quindi $W^0$ ha dimensione 1. Il funzionale $x - 2y + z$ è nullo su $W$, quindi è una base di $W^0$.
2. I due vettori sono indipendenti, quindi $\dim W = 2$ e $\dim W^0 = 4 - 2 = 2$. Una base è $x_1 - x_3$, $x_2 - x_4$.
3. $\{0\}^0 = V^{*}$, poiché ogni funzionale è nullo in 0, e $V^0 = \{0\}$. La formula dà $0 + n = n$ e $n + 0 = n$.
:::

::: answer chk:dual-map
1. $T'(\psi)(x, y) = (2x - y) + (x + 3y) = 3x + 2y$.
2. L'applicazione $x \mapsto Ax$ va da $F^5$ a $F^3$, quindi l'applicazione duale va da $(F^3)^{*}$ a $(F^5)^{*}$. Per il @thm:dual-map-matrix la sua matrice è la matrice $5 \times 3$ $A^{\mathsf T}$.
3. $T'(\psi) = \psi \circ 0 = 0$ per ogni $\psi$, quindi $T' = 0$.
:::

::: answer chk:dual-rank
1. Per il teorema del rango il rango è $6 - 3 = 3$, quindi lo spazio delle righe ha dimensione 3. La matrice $A^{\mathsf T}$ è $6 \times 4$ con rango 3, quindi il suo spazio nullo ha dimensione $4 - 3 = 1$.
2. Lo spazio nullo della matrice è generato da $(1, -1, 1)$. Per il @thm:dual-map-rank le combinazioni delle righe sono i funzionali nulli su di esso. Poiché $x - y$ assume il valore $1 + 1 = 2$ in $(1, -1, 1)$, non è una combinazione delle righe.
3. Per l'@eq:dual-kernel, $\ker T' = (\operatorname{im} T)^0 = W^0 = \{0\}$.
:::

::: answer chk:dual-interpolation
1. $l_0 = 1 - x$ e $l_1 = x$. Poiché $p(0) = 3$ e $p(1) = 8$, si ha $p = 3 l_0 + 8 l_1$.
2. Per l'@eq:dual-lagrange-expansions i coefficienti sono $l_0(2) = -1$ e $l_1(2) = 2$, quindi $p(2) = -p(0) + 2p(1)$. Per $p = 3 + 5x$ entrambi i lati valgono 13.
3. $w_0 = \int_0^1 (1 - x) \, dx = \frac12$ e $w_1 = \int_0^1 x \, dx = \frac12$. Questa è la [[trapezoidal-rule>|regola dei trapezi]] su un singolo intervallo.
:::

## Esercizi

::: solution exr:dual-basis-r2
La matrice $B$ con colonne $b_1, b_2$ ha determinante $4 - 6 = -2$, e
$$ B^{-1} = \begin{pmatrix} -2 & \frac32 \\ 1 & -\frac12 \end{pmatrix} . $$
Quindi $\varphi_1 = -2x + \frac32 y$ e $\varphi_2 = x - \frac12 y$. I valori sono $\varphi_1(b_1) = -2 + 3 = 1$, $\varphi_1(b_2) = -6 + 6 = 0$, $\varphi_2(b_1) = 1 - 1 = 0$ e $\varphi_2(b_2) = 3 - 2 = 1$. Le coordinate di $(5, 6)$ sono $\varphi_1(5, 6) = -1$ e $\varphi_2(5, 6) = 2$, e infatti $-(1, 2) + 2(3, 4) = (5, 6)$.
:::

::: solution exr:dual-basis-r3
La base duale è $\varphi_1 = x - y$, $\varphi_2 = y - z$, $\varphi_3 = z$. Per esempio $\varphi_2$ assume i valori 0, 1, 0 sui tre vettori. Il funzionale $x + y + z$ assume i valori 1, 2, 3 sulla base, quindi per l'@eq:dual-expansions è $\varphi_1 + 2\varphi_2 + 3\varphi_3$. Sviluppando si ottiene $x - y + 2y - 2z + 3z = x + y + z$.
:::

::: solution exr:dual-annihilator-compute
1. Il funzionale $ax + by + cz$ è nullo su $(1, 2, 3)$ esattamente quando $a + 2b + 3c = 0$. Una base delle soluzioni è $(-2, 1, 0)$, $(-3, 0, 1)$, quindi $L^0$ ha base $-2x + y$, $-3x + z$.
2. Il funzionale $x + y + z$ è nullo sul piano, e l'annullatore di un piano ha dimensione $3 - 2 = 1$. Quindi $x + y + z$ è una base.
3. In entrambi i casi $1 + 2 = 3$ e $2 + 1 = 3$.
:::

::: solution exr:dual-functionals-polys
Scrivi $p = a + bx + cx^2$.

1. Un funzionale: $p(2) = a + 2b + 4c$, con riga $(1, 2, 4)$.
2. Non è un funzionale: $p = 1$ dà 1, mentre $2p$ dà 4.
3. Un funzionale: $p'(1) = b + 2c$, con riga $(0, 1, 2)$.
4. Un funzionale: $\int_0^1 (ax + bx^2 + cx^3) \, dx = \frac{a}{2} + \frac{b}{3} + \frac{c}{4}$, con riga $(\frac12, \frac13, \frac14)$.
5. Non è un funzionale: $\deg x = 1$ e $\deg 2x = 1$, non 2.
:::

::: solution exr:dual-derivative
1. $D'(\operatorname{ev}_1)(p) = p'(1) = a_1 + 2a_2 + 3a_3$ per $p = a_0 + a_1 x + a_2 x^2 + a_3 x^3$. Quindi $D'(\operatorname{ev}_1) = \varphi_1 + 2\varphi_2 + 3\varphi_3$.
2. $D'(\varphi_k)(x^j) = \varphi_k(j x^{j - 1})$, che vale $j$ quando $j = k + 1$ e 0 altrimenti. Quindi $D'(\varphi_k) = (k + 1) \varphi_{k + 1}$ per $k \le 2$, e $D'(\varphi_3) = 0$. La matrice di $D'$ ha gli elementi 1, 2, 3 sotto la diagonale. La matrice di $D$ li ha sopra la diagonale, quindi le due matrici sono trasposte l'una dell'altra.
3. Le immagini $\varphi_1, 2\varphi_2, 3\varphi_3$ sono indipendenti, quindi il rango di $D'$ è 3 e $\ker D'$ è generato da $\varphi_3$. D'altra parte, $\operatorname{im} D = \mathcal{P}_2$, e $\mathcal{P}_2^0$ è generato da $\varphi_3$, come afferma l'@eq:dual-kernel.
:::

::: solution exr:dual-lagrange-nodes
1. Per l'@eq:dual-lagrange, $l_{-1} = \frac{x(x - 1)}{2}$, $l_0 = 1 - x^2$ e $l_1 = \frac{x(x + 1)}{2}$.
2. $p = 2 l_{-1} + l_0 + 4 l_1 = (x^2 - x) + (1 - x^2) + (2x^2 + 2x) = 2x^2 + x + 1$. Esso assume i valori 2, 1, 4 in $-1, 0, 1$.
3. I coefficienti sono i valori del funzionale sugli $l_i$. Poiché $l_{-1}'(0) = -\frac12$, $l_0'(0) = 0$ e $l_1'(0) = \frac12$, si ottiene $p'(0) = \frac{p(1) - p(-1)}{2}$. Questo è il rapporto differenziale centrale, che è esatto su $\mathcal{P}_2$.
:::

::: solution exr:dual-onto-injective
Per il @thm:dual-map-rank, $\operatorname{im} T' = (\ker T)^0$. Per l'@eq:dual-annihilator-dimension, $\dim (\ker T)^0 = \dim V - \dim \ker T$. Quindi $T'$ è suriettiva su $V^{*}$, di dimensione $\dim V$, esattamente quando $\dim \ker T = 0$, cioè quando $T$ è iniettiva.
:::

::: solution exr:dual-rules
1. Per $\psi$ in $W^{*}$ e $v$ in $V$, $(S + T)'(\psi)(v) = \psi(Sv + Tv) = \psi(Sv) + \psi(Tv)$, che è $(S'\psi + T'\psi)(v)$. Allo stesso modo $\psi(cTv) = c \psi(Tv)$ dà $(cT)' = cT'$.
2. La parte 1 afferma che $T \mapsto T'$ preserva somme e multipli.
3. Sia $T' = 0$. Allora $\psi(Tv) = 0$ per ogni $\psi$ e ogni $v$. Per la @prop:dual-evaluation-injective, applicata a $W$, ogni $Tv$ è 0, quindi $T = 0$. In dimensione finita entrambi gli spazi hanno dimensione $\dim V \cdot \dim W$, quindi l'applicazione è un isomorfismo. In basi è $A \mapsto A^{\mathsf T}$, per il @thm:dual-map-matrix.
:::

::: solution exr:dual-quadrature-compute
Il programma dà i pesi $\frac38, \frac98, \frac98, \frac38$. Per esempio $l_0 = -\frac16 (x - 1)(x - 2)(x - 3)$ ha integrale $-\frac16 \cdot (-\frac94) = \frac38$. Questa è la regola di Simpson dei tre ottavi. Su $x^3$ la regola dà $\frac{9 + 72 + 81}{8} = \frac{81}{4}$, che è $\int_0^3 x^3 \, dx$. Su $x^4$ dà $\frac{9 + 144 + 243}{8} = \frac{99}{2}$, mentre l'integrale è $\frac{243}{5}$. L'errore è $\frac{9}{10}$.
:::

::: solution exr:dual-lean
```lean
import Mathlib

open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

example {ι : Type*} [DecidableEq ι] [Finite ι] (b : Basis ι K V) (i j : ι) :
    b.dualBasis i (b j) = if j = i then 1 else 0 :=
  b.dualBasis_apply_self i j

example (f : V →ₗ[K] W) (ψ : Dual K W) (v : V) :
    f.dualMap ψ v = ψ (f v) :=
  rfl

example [FiniteDimensional K V] (U : Subspace K V) :
    finrank K U + finrank K U.dualAnnihilator = finrank K V :=
  U.finrank_add_finrank_dualAnnihilator_eq
```
La prima affermazione è l'@eq:dual-delta. La seconda è la definizione di applicazione duale, quindi `rfl` la dimostra. La terza è l'@eq:dual-annihilator-dimension.
:::

::: solution exr:dual-annihilator-basis-proof
Per $j > k$ il funzionale $\varphi_j$ è nullo su $b_1, \dots, b_k$, quindi è nullo sul loro sottospazio $W$, e appartiene a $W^0$. I $\varphi_j$ sono indipendenti, poiché fanno parte di una base di $V^{*}$. Generano $W^0$: se $\psi$ appartiene a $W^0$, allora per l'@eq:dual-expansions $\psi = \sum_i \psi(b_i) \varphi_i$, e $\psi(b_i) = 0$ per $i \le k$. Quindi $\dim W^0 = n - k$.
:::

::: solution exr:dual-trace-form
Per una matrice $A$ sia $\tau_A(X) = \operatorname{tr}(AX)$. Ogni $\tau_A$ è un funzionale, e $A \mapsto \tau_A$ è lineare. L'elemento $(r, s)$ di $A E_{ji}$ è $a_{rj}$ quando $s = i$ e 0 altrimenti, quindi $\tau_A(E_{ji}) = a_{ij}$. Quindi $\tau_A = 0$ solo per $A = 0$. Sia $F^{n \times n}$ sia il suo duale hanno dimensione $n^2$, quindi $A \mapsto \tau_A$ è un isomorfismo.

Ora sia $f$ tale che $f(XY) = f(YX)$, e scrivi $f = \tau_A$. Allora $\operatorname{tr}(AXY) = \operatorname{tr}(AYX) = \operatorname{tr}(XAY)$, quindi $\tau_{AX - XA}(Y) = 0$ per ogni $Y$. Quindi $AX = XA$ per ogni $X$. Con $X = E_{ij}$ per $i \neq j$, l'elemento $(i, j)$ dà $a_{ii} = a_{jj}$, e l'elemento $(k, j)$ per $k \neq i$ dà $a_{ki} = 0$. Quindi $A = cI$ e $f = c \operatorname{tr}$.
:::

::: solution exr:dual-gauss-two-point
1. L'esattezza su 1 dà $w_0 + w_1 = 2$. L'esattezza su $x$ dà $s(w_1 - w_0) = 0$, quindi $w_0 = w_1 = 1$.
2. Entrambi i membri sono lineari, quindi la regola è esatta su $\mathcal{P}_3$ esattamente quando è esatta su $1, x, x^2, x^3$. Su $x^3$ entrambi i membri valgono 0, poiché la funzione è dispari e i nodi sono simmetrici. Su $x^2$ la regola dà $2s^2$ e l'integrale è $\frac23$. Quindi $s^2 = \frac13$.
3. Il polinomio $q = (x - t_0)^2 (x - t_1)^2$ ha grado 4 ed è nullo in entrambi i nodi, quindi la regola dà 0. Ma $q \ge 0$, e $q$ è positivo lontano dai nodi, quindi $\int_{-1}^{1} q > 0$.
:::

::: solution exr:dual-intersection-annihilator
Un funzionale nullo su $W_1$ è nullo su $W_1 \cap W_2$, quindi $W_1^0 \subseteq (W_1 \cap W_2)^0$. Lo stesso vale per $W_2$, e un sottospazio contiene la somma di due suoi sottospazi. Quindi $W_1^0 + W_2^0 \subseteq (W_1 \cap W_2)^0$. Sia $n = \dim V$ e $d_i = \dim W_i$. Per la prima formula e l'@eq:dual-annihilator-dimension,
$$ \dim(W_1^0 + W_2^0) = (n - d_1) + (n - d_2) - \big(n - \dim(W_1 + W_2)\big) = n - \dim(W_1 \cap W_2) , $$
dove l'ultimo passo usa $\dim(W_1 + W_2) = d_1 + d_2 - \dim(W_1 \cap W_2)$. Questo è $\dim (W_1 \cap W_2)^0$, quindi l'inclusione è un'uguaglianza.
:::

::: solution exr:dual-span-criterion
Se $\varphi = \sum_i c_i \varphi_i$, allora $\varphi$ è nullo dove tutti i $\varphi_i$ sono nulli. Viceversa, il nucleo di $\Phi$ è $\ker \varphi_1 \cap \dots \cap \ker \varphi_m$, quindi $\ker \Phi \subseteq \ker \varphi$. Definisci $\lambda$ su $\operatorname{im} \Phi$ ponendo $\lambda(\Phi(v)) = \varphi(v)$. Questa definizione è ben posta: se $\Phi(v) = \Phi(w)$, allora $v - w$ appartiene a $\ker \Phi$, quindi $\varphi(v) = \varphi(w)$. È lineare. Estendi una base di $\operatorname{im} \Phi$ a una base di $F^m$ e poni $\lambda$ uguale a 0 sui nuovi vettori. Allora $\lambda$ è un funzionale su $F^m$, quindi $\lambda(y) = \sum_i c_i y_i$. Quindi $\varphi(v) = \lambda(\Phi(v)) = \sum_i c_i \varphi_i(v)$.
:::

::: solution exr:dual-erdos-kaplansky
1. La restrizione $\psi \mapsto \psi|_B$ è lineare. È iniettiva, poiché un'applicazione lineare è determinata dai suoi valori su una base. È suriettiva per il @thm:fld-free-on-basis, poiché ogni funzione su $B$ si estende a un'applicazione lineare.
2. Ogni vettore è una combinazione di un sottoinsieme finito $S$ di una base $B$. Ci sono $|B|$ sottoinsiemi finiti, poiché $B$ è infinito, e ciascuno dà al massimo $\max(|F|, \aleph_0)$ vettori. Quindi $|V| \le |B| \cdot \max(|F|, \aleph_0) = \max(|F|, |B|)$. Viceversa $V$ contiene $B$, e contiene i multipli $cb$ di un vettore della base, quindi $|V| \ge \max(|F|, |B|)$.
3. Siano $a_1, \dots, a_k$ distinti e sia $\sum_j c_j u_{a_j} = 0$. Le prime $k$ coordinate danno un sistema lineare la cui matrice è la matrice di Vandermonde degli $a_j$. È invertibile, quindi tutti i $c_j = 0$. Quindi $\dim F^B \ge |F|$. Anche le successioni unità sono indipendenti, quindi $F^B$ ha dimensione infinita. Per la parte 2, $|F^B| = \max(|F|, \dim F^B) = \dim F^B$. Ma $|F^B| = |F|^{\aleph_0}$, quindi $\dim V^{*} = \dim F^B = |F|^{\aleph_0} \ge 2^{\aleph_0} > \aleph_0 = \dim V$.
:::

::: solution exr:dual-trace-form-field
1. La moltiplicazione per $c = a + b\sqrt 2$ manda $1$ in $a + b\sqrt 2$ e $\sqrt 2$ in $2b + a\sqrt 2$. La sua matrice è $\begin{pmatrix} a & 2b \\ b & a \end{pmatrix}$, con traccia $2a$.
2. Per $c = u + v\sqrt 2$ e $x = a + b\sqrt 2$, il prodotto $cx$ ha parte razionale $ua + 2vb$, quindi $\operatorname{Tr}(cx) = 2ua + 4vb$. L'applicazione $c \mapsto \operatorname{Tr}(c \, \cdot)$ da $K$ al suo duale è lineare. È iniettiva: se $\operatorname{Tr}(cx) = 0$ per ogni $x$, allora $x = 1$ dà $u = 0$ e $x = \sqrt 2$ dà $v = 0$. Entrambi gli spazi hanno dimensione 2, quindi è un isomorfismo. Per il funzionale $a + b\sqrt 2 \mapsto b$ servono $2u = 0$ e $4v = 1$, quindi $c = \frac{\sqrt 2}{4}$.
3. La moltiplicazione per $s$ ha matrice $\begin{pmatrix} 0 & t \\ 1 & 0 \end{pmatrix}$ nella base $1, s$, con traccia 0. La moltiplicazione per $a$ in $F$ ha traccia $2a = 0$, poiché $2 = 0$ in $F$. Quindi $\operatorname{Tr}$ è nullo su $K$, e $x \mapsto \operatorname{Tr}(cx)$ è nullo per ogni $c$. I funzionali non nulli di $K$ non sono di questa forma. I campi in cui ciò accade si dicono estensioni inseparabili.
:::
