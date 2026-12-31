---
title: Molteplicità e tangenti
source: content/G7-algebraic-varieties/06-plane-curves/03-pcrv-multiplicity.md
source_hash: "d0445c7c"
translator: agent
reviewed_by: ""
---

## La parte più bassa

La curva $y^2 = x^3 - 3x + 2$ contiene il punto $(1, 0)$. Portiamo questo punto nell'origine. Con $f = y^2 - x^3 + 3x - 2$ otteniamo
$$ f(1 + x, y) = y^2 - (1 + x)^3 + 3(1 + x) - 2 = y^2 - 3x^2 - x^3 . $$
I termini di grado più basso sono $y^2 - 3x^2$. Quindi se $\operatorname{char} k \ne 2, 3$, ci aspettiamo due tangenti con pendenze $\pm\sqrt{3}$.

::: definition def:pcrv-multiplicity (Molteplicità e tangenti)
Sia $f \in k[x, y]$ non nullo e $p = (a, b) \in \mathbb{A}^2$. Ordina i termini di $f(a + x, b + y)$ per grado:
$$ f(a + x, b + y) = f_m(x, y) + f_{m + 1}(x, y) + \cdots , \qquad f_m \ne 0 , $$
dove $f_j$ è $0$ oppure una forma di grado $j$. Il numero $m_p(f) = m$ è la **molteplicità di un punto** $p$ sulla curva $f = 0$, e $f_m$ è la *parte più bassa* di $f$ in $p$. Se $m \ge 1$, allora $f_m$ è un prodotto di $m$ forme lineari $\ell_1, \dots, \ell_m$. Ogni retta $\ell_i(x - a, y - b) = 0$ è una **tangente alla curva**, qui a $f = 0$ in $p$. Il numero delle $\ell_i$ che definiscono questa retta è la *molteplicità della tangente*.

Sia $F$ una forma non nulla in $k[x, y, z]$ e $p \in \mathbb{P}^2$. Allora $m_p(F)$ e le tangenti di $F$ in $p$ sono quelli di una deomogeneizzazione di $F$ in un pezzo affine che contiene $p$.
:::

::: lean def:pcrv-multiplicity
:::

La fattorizzazione di $f_m$ esiste perché $k$ è algebricamente chiuso (@prop:pvar-line-hypersurface). La definizione vale per ogni $f$ non nullo, anche con fattori ripetuti. Vale $m_p(f) = 0$ esattamente quando $f(p) \ne 0$. La seconda parte richiede una dimostrazione, poiché $p$ appartiene a più di un pezzo affine (@prop:pcrv-invariant).

Un punto con $m_p(F) = 1$, $2$, $3$ è detto punto *semplice*, *doppio*, *triplo*. Un punto semplice ha una sola tangente.

::: definition def:pcrv-ordinary (Punto multiplo ordinario)
Sia $m \ge 2$. Un punto $p$ con $m_p(F) = m$ è un **punto multiplo ordinario** di $F$ se $F$ ha $m$ tangenti distinte in $p$. Un punto doppio ordinario è detto anche *nodo*.
:::

::: lean def:pcrv-ordinary
:::

::: example ex:pcrv-lemniscate (La lemniscata)
Sia $\operatorname{char} k \ne 2$ e $f = (x^2 + y^2)^2 - x^2 + y^2$. La parte più bassa nell'origine è $y^2 - x^2 = (y - x)(y + x)$. Quindi l'origine è un nodo con le tangenti $y = x$ e $y = -x$.

Sulla retta $z = 0$ di $F = (x^2 + y^2)^2 - x^2z^2 + y^2z^2$ abbiamo $x^2 + y^2 = 0$. Nel pezzo affine $x = 1$ poni $y = i + u$ con $i^2 = -1$. Allora $1 + y^2 = 2iu + u^2$, e la parte più bassa è $-4u^2 - 2z^2$. Quindi $[1 : i : 0]$ è un nodo anche lui, e allo stesso modo $[1 : -i : 0]$. Il disegno reale mostra un solo nodo su tre.
:::

::: example ex:pcrv-trefoil (Tre tangenti)
Sia $\operatorname{char} k \ne 2, 3$ e $f = (x^2 + y^2)^2 + 3x^2y - y^3$. La parte più bassa nell'origine è
$$ 3x^2y - y^3 = y\,(\sqrt{3}\,x - y)(\sqrt{3}\,x + y) . $$
L'origine è un punto triplo ordinario con le tangenti $y = 0$, $y = \sqrt{3}\,x$ e $y = -\sqrt{3}\,x$ (@fig:pcrv-trefoil).
:::

::: figure fig:pcrv-trefoil {fig=g7-pcrv-trefoil width=0.55}
La curva $(x^2 + y^2)^2 + 3x^2y = y^3$ e le sue tre tangenti nel punto triplo.
:::

## Indipendenza dalle coordinate

::: proposition prop:pcrv-invariant (Molteplicità e coordinate) {lean="none: the Lean files state the multiplicity in one affine piece, but the independence of the piece and of the coordinates needs the multiplicity under linear changes of variables, which Mathlib does not have"}
Sia $F \in S$ una forma non nulla e $p \in \mathbb{P}^2$.

1. Il numero $m_p(F)$ e le tangenti in $p$ con le loro molteplicità non dipendono dal pezzo affine usato per calcolarle.
2. Sia $T$ un cambio di coordinate di $\mathbb{P}^2$, dato da una matrice $A$. Allora $m_p(F \circ A) = m_{T(p)}(F)$, e $T$ trasforma le tangenti di $F \circ A$ in $p$ nelle tangenti di $F$ in $T(p)$, con le loro molteplicità.
3. Sia $f \in k[x, y]$ non nullo con parte più bassa $f_m$ nell'origine. Siano $X, Y \in k[[x, y]]$ serie di potenze senza termine costante le cui parti lineari $X_1, Y_1$ sono linearmente indipendenti. Allora la parte più bassa della serie di potenze $f(X, Y)$ è $f_m(X_1, Y_1)$. In particolare $f(X, Y)$ ha ordine $m$.
:::

::: proof
Dimostriamo qui le prime due parti e rimandiamo la terza all'@exr:pcrv-invariant.

Sia $p = [a]$ con $a \in k^3$. Descriviamo un pezzo affine con coordinate in cui $p$ è l'origine mediante un piano $W \subset k^3$ per $0$ con $a \notin W$ e una base di $W$. Il vettore $w \in W$ rappresenta il punto $[a + w]$. La deomogeneizzazione è la funzione polinomiale $w \mapsto F(a + w)$ su $W$. Sia $f_m$ la sua parte più bassa.

Un altro vettore per $p$ è $\mu a$ con $\mu \ne 0$. Sia $d$ il grado di $F$. Allora $F(\mu a + w) = \mu^d F(a + \mu^{-1}w)$, quindi la parte più bassa $f_m$ viene solo moltiplicata per la costante $\mu^{d - m}$. La molteplicità e le tangenti restano le stesse, e possiamo usare un solo $a$ per tutti i pezzi affini.

Prendi un secondo piano $W'$ con $a \notin W'$. Poiché $k^3 = W \oplus ka$, ogni $w' \in W'$ è $w' = \varphi(w') + \lambda(w')a$ con applicazioni lineari $\varphi : W' \to W$ e $\lambda : W' \to k$. L'applicazione $\varphi$ è iniettiva perché $a \notin W'$, quindi è un isomorfismo. Allora $F(a + w) = \sum_{j = m}^{d} f_j(w)$, e
$$ F(a + w') = F\bigl((1 + \lambda(w'))a + \varphi(w')\bigr) = \sum_{j = m}^{d} (1 + \lambda(w'))^{d - j} f_j(\varphi(w')) . $$ {#eq:pcrv-two-charts}
L'ultimo passo usa $F(sa + w) = \sum_j s^{d - j} f_j(w)$, che vale perché $F$ è una forma di grado $d$. I termini di grado più basso a destra dell'@eq:pcrv-two-charts sono $f_m(\varphi(w'))$, e questo non è $0$. Quindi la molteplicità è $m$ nei due casi. Uno zero $w'$ di $f_m \circ \varphi$ corrisponde alla tangente per $a$ e $w'$. I vettori $a$ e $\varphi(w')$ generano lo stesso piano di $k^3$ generato da $a$ e $w'$. Quindi le tangenti coincidono, con le loro molteplicità.

Per la seconda parte, $w \mapsto F(Aa + Aw)$ è la funzione di $F$ in $T(p) = [Aa]$ sul piano $AW$. Nelle coordinate che $A$ porta da $W$ ad $AW$, è lo stesso polinomio della funzione di $F \circ A$ in $p$ su $W$.
:::

L'anello locale dà una seconda dimostrazione che la molteplicità non dipende dalle coordinate.

::: proposition prop:pcrv-local-ring (La molteplicità dell'anello locale) {lean="none: Mathlib has no Hilbert-Samuel multiplicity of a local ring, so the multiplicity e(A) has no statement there"}
Sia $f \in k[x, y]$ non nullo con $f(p) = 0$. Allora $m_p(f)$ è la molteplicità $e(A)$ dell'anello locale $A = \mathcal{O}_{\mathbb{A}^2, p}/(f)$. Se $f$ non ha fattori ripetuti, allora $A$ è l'anello locale della varietà $V(f)$ in $p$.
:::

::: proof
Porta $p$ nell'origine. Per la @prop:mrat-local-ring $\mathcal{O}_{\mathbb{A}^2, p}$ è $R = k[x, y]_{(x, y)}$, e la prima affermazione è la @prop:hsam-plane-curve per due variabili. Se $f$ non ha fattori ripetuti, allora $I(V(f)) = (f)$, quindi $k[V(f)] = k[x, y]/(f)$, e la localizzazione nel punto dà $R/(f)$.
:::

Per il @lem:hsam-lowest-form l'anello graduato associato di $A$ è $k[x, y]/(f_m)$. Quindi anche l'anello locale conosce le rette tangenti.

::: proposition prop:pcrv-simple (Punti semplici e lisci) {lean="none: Mathlib has no local ring of a plane curve at a point and no components through a point, so the equivalence of the three conditions has no statement there"}
Sia $F$ una curva di grado $d$ e $p \in V(F)$. Sono equivalenti.

1. $m_p(F) = 1$.
2. Non tutte le derivate parziali $\partial F/\partial x$, $\partial F/\partial y$, $\partial F/\partial z$ si annullano in $p$.
3. $p$ appartiene a una sola componente, questa componente non è ripetuta, e $p$ è un punto liscio della varietà $V(F)$.
:::

::: proof
Possiamo supporre $p = [a : b : 1]$. Sia $f = F(x, y, 1)$. La parte lineare di $f$ in $p$ ha coefficienti $\partial f/\partial x$ e $\partial f/\partial y$ in $(a, b)$. Questi sono i valori di $\partial F/\partial x$ e $\partial F/\partial y$ in $(a, b, 1)$. Se tutti e due sono $0$, allora l'identità di Eulero $x\,\partial F/\partial x + y\,\partial F/\partial y + z\,\partial F/\partial z = dF$ e $F(p) = 0$ danno $\partial F/\partial z = 0$ in $p$. Quindi 1 e 2 sono equivalenti.

Le molteplicità si sommano, $m_p(GH) = m_p(G) + m_p(H)$, perché il prodotto delle parti più basse non è $0$ (@exr:pcrv-product). Quindi 1 vale esattamente quando un fattore irriducibile $F_i$ ha molteplicità $1$ in $p$, il suo esponente è $1$, e nessun altro fattore si annulla in $p$. Allora vicino a $p$ la varietà $V(F)$ è $V(F_i)$, e il suo ideale è generato da $F_i$. È liscia in $p$ esattamente quando la parte lineare di $F_i$ non è $0$, per la @def:tspc-smooth, poiché $\dim V(F_i) = 1$.
:::

Chiamiamo $p$ un *punto liscio della curva* $F$ se $m_p(F) = 1$, e un *punto singolare* se $m_p(F) \ge 2$. Una curva è *liscia* se tutti i suoi punti sono lisci. Quindi tutti i punti di una componente ripetuta sono singolari. In un punto liscio la tangente è lo spazio tangente proiettivo di $V(F)$ della @def:tspc-projective.

## Un programma

::: algorithm alg:pcrv-multiplicity (Molteplicità e parte più bassa)
*Input:* i coefficienti di un $f \in k[x, y]$ non nullo e un punto $(a, b)$. *Output:* la molteplicità $m$ e la parte più bassa $f_m$.

1. Calcola i coefficienti di $f(a + x, b + y)$.
2. Per $m = 0, 1, 2, \dots$ esamina i coefficienti di $x^iy^{m - i}$ per $0 \le i \le m$. Fermati al primo $m$ per cui uno di loro non è $0$.
:::

```go file=examples/G7/curves/curves.go region=multiplicity
g := f.Shift(a, b, p) // f(a + x, b + y)
for m := 0; ; m++ {
    low := make([]int, m+1) // low[i] is the coefficient of x^i y^(m-i)
    found := false
    for i := range low {
        low[i] = g.at(i, m-i)
        found = found || low[i] != 0
    }
    if found {
        return m, low
    }
}
```

Il programma lavora su $\mathbb{F}_p$. Per la curva dell'@ex:pcrv-trefoil su $\mathbb{F}_{11}$ restituisce $m = 3$ e i coefficienti di $3x^2y - y^3$. Qui $5^2 = 3$, quindi le tangenti hanno pendenze $0$, $5$ e $6$.

::: check chk:pcrv-multiplicity
1. Trova la molteplicità e le tangenti di $x^2y^2 + x^3 - xy^2$ nell'origine, dove $\operatorname{char} k \ne 2$. L'origine è un punto triplo ordinario?
2. Quanto vale $m_p(L^3)$ per una retta $L$ e un suo punto $p$? Quali tangenti ha la curva $L^3$ in $p$?
3. Dimostra che una curva di grado $d$ ha $m_p(F) \le d$ in ogni punto. Quando si ha $m_p(F) = d$?
:::
