---
title: Insiemi aperti e chiusi
source: content/N2-multivariable-calculus/02-open-sets-continuity/01-top-open-sets.md
source_hash: "7919786c"
translator: agent
reviewed_by: ""
---

Sulla retta, un intervallo aperto ha spazio su entrambi i lati di ciascuno dei suoi punti, e un intervallo chiuso contiene i suoi estremi. In $\mathbb{R}^n$ gli intervalli diventano palle, e gli estremi diventano il bordo di un insieme.

::: definition def:open-ball (Palla aperta e palla chiusa)
Sia $\mathbf{a} \in \mathbb{R}^n$ e $r > 0$. La **palla aperta** di centro $\mathbf{a}$ e raggio $r$ è l'insieme
$$ B(\mathbf{a}, r) = \{ \mathbf{x} \in \mathbb{R}^n : \lVert \mathbf{x} - \mathbf{a} \rVert < r \} , $$
e la **palla chiusa** è $\overline{B}(\mathbf{a}, r) = \{ \mathbf{x} \in \mathbb{R}^n : \lVert \mathbf{x} - \mathbf{a} \rVert \le r \}$.
:::

::: lean def:open-ball
:::

In $\mathbb{R}$ la palla aperta $B(a, r)$ è l'intervallo $(a - r, a + r)$. In $\mathbb{R}^2$ è un disco privo della sua circonferenza, e in $\mathbb{R}^3$ una palla piena priva della sua sfera. La definizione usa la norma euclidea. Una palla rispetto alla norma del massimo è un quadrato o un cubo, e per il @thm:norms-equivalent ogni palla di una norma contiene una palla dell'altra norma con lo stesso centro. Quindi tutte le nozioni di questo capitolo, che richiedono solo l'esistenza di una palla interna a un insieme, sono le stesse per ogni norma su $\mathbb{R}^n$.

::: definition def:open-set (Insieme aperto)
Un insieme $U \subseteq \mathbb{R}^n$ è **aperto** se per ogni $\mathbf{a} \in U$ esiste un $r > 0$ tale che $B(\mathbf{a}, r) \subseteq U$.
:::

::: lean def:open-set
:::

::: definition def:closed-set (Insieme chiuso)
Un insieme $F \subseteq \mathbb{R}^n$ è **chiuso** se il suo complementare $\mathbb{R}^n \setminus F$ è aperto.
:::

::: lean def:closed-set
:::

Il raggio $r$ può dipendere dal punto. Vicino al bordo di un disco aperto il raggio deve essere piccolo, ma non è mai 0.

::: proposition prop:top-balls-open (Le palle aperte sono aperte e le palle chiuse sono chiuse)
Per ogni $\mathbf{a} \in \mathbb{R}^n$ e $r > 0$, la palla $B(\mathbf{a}, r)$ è aperta e la palla $\overline{B}(\mathbf{a}, r)$ è chiusa.
:::

::: proof
Sia $\mathbf{x} \in B(\mathbf{a}, r)$ e $s = r - \lVert \mathbf{x} - \mathbf{a} \rVert > 0$. Per $\mathbf{y} \in B(\mathbf{x}, s)$ la disuguaglianza triangolare dà
$$ \lVert \mathbf{y} - \mathbf{a} \rVert \le \lVert \mathbf{y} - \mathbf{x} \rVert + \lVert \mathbf{x} - \mathbf{a} \rVert < s + \lVert \mathbf{x} - \mathbf{a} \rVert = r , $$
quindi $B(\mathbf{x}, s) \subseteq B(\mathbf{a}, r)$. Per la palla chiusa, sia $\mathbf{x}$ un punto del complementare, quindi $\lVert \mathbf{x} - \mathbf{a} \rVert > r$, e sia $s = \lVert \mathbf{x} - \mathbf{a} \rVert - r > 0$. Per $\mathbf{y} \in B(\mathbf{x}, s)$,
$$ \lVert \mathbf{y} - \mathbf{a} \rVert \ge \lVert \mathbf{x} - \mathbf{a} \rVert - \lVert \mathbf{x} - \mathbf{y} \rVert > \lVert \mathbf{x} - \mathbf{a} \rVert - s = r . $$
Quindi $B(\mathbf{x}, s)$ sta nel complementare, e il complementare è aperto.
:::

::: lean prop:top-balls-open
:::

::: example ex:top-open-closed-sets (Aperto, chiuso, o nessuno dei due)
1. Il semipiano $\{(x, y) : y > 0\}$ è aperto: per un punto $(a, b)$ con $b > 0$, la palla $B((a, b), b)$ vi appartiene, poiché ogni suo punto soddisfa $|y - b| < b$.
2. Il semipiano $\{(x, y) : y \ge 0\}$ è chiuso, poiché il suo complementare $\{y < 0\}$ è aperto con lo stesso ragionamento.
3. L'insieme $\{(x, y) : 0 < x \le 1\}$ non è né aperto né chiuso. Ogni palla intorno a $(1, 0)$ contiene punti con $x > 1$, quindi l'insieme non è aperto. Ogni palla intorno a $(0, 0)$, un punto del complementare, contiene punti dell'insieme, quindi il complementare non è aperto.
4. Un singolo punto $\{\mathbf{a}\}$ è chiuso, poiché il suo complementare è aperto: per $\mathbf{x} \ne \mathbf{a}$ la palla $B(\mathbf{x}, \lVert \mathbf{x} - \mathbf{a} \rVert)$ non contiene $\mathbf{a}$.
5. L'intero spazio $\mathbb{R}^n$ e l'insieme vuoto $\varnothing$ sono sia aperti sia chiusi. L'insieme vuoto è aperto perché non ha punti da verificare.
:::

::: pitfall
«Chiuso» non è l'opposto di «aperto». Un insieme può essere aperto, chiuso, entrambi o nessuno dei due, come mostra l'@ex:top-open-closed-sets. Per dimostrare che un insieme è chiuso, mostra che il suo complementare è aperto, oppure usa il criterio con le successioni della @sec:top-sequences.
:::

::: proposition prop:top-unions-intersections (Unioni e intersezioni)
1. L'unione di qualsiasi famiglia di insiemi aperti è aperta, e l'intersezione di un numero finito di insiemi aperti è aperta.
2. L'intersezione di qualsiasi famiglia di insiemi chiusi è chiusa, e l'unione di un numero finito di insiemi chiusi è chiusa.
:::

::: proof
1. Se $\mathbf{a}$ sta nell'unione, appartiene a uno degli insiemi $U$, e una palla $B(\mathbf{a}, r) \subseteq U$ sta nell'unione. Se $\mathbf{a}$ appartiene a $U_1 \cap \dots \cap U_m$, esistono palle $B(\mathbf{a}, r_i) \subseteq U_i$. La palla di raggio minimo $r = \min(r_1, \dots, r_m) > 0$ sta in ogni $U_i$.
2. Il complementare di un'intersezione è l'unione dei complementari, e il complementare di un'unione è l'intersezione dei complementari, per le leggi di De Morgan (@prop:sets-de-morgan-families). Applichiamo il punto 1 ai complementari.
:::

::: lean prop:top-unions-intersections
:::

La parola «finito» è essenziale. Le palle aperte $B(\mathbf{0}, 1/k)$ per $k = 1, 2, 3, \dots$ hanno intersezione $\{\mathbf{0}\}$, che non è aperto. Le palle chiuse $\overline{B}(\mathbf{0}, 1 - 1/k)$ hanno unione $B(\mathbf{0}, 1)$, che non è chiuso.

## Interno, chiusura e bordo

Ogni insieme $A$ ha un più grande insieme aperto al suo interno e un più piccolo insieme chiuso che lo contiene. I punti di $\mathbb{R}^n$ si dividono allora in tre categorie, come nella @fig:top-interior-boundary.

::: definition def:interior (Interno)
Un punto $\mathbf{a}$ è un [punto interno]{.idx} di un insieme $A \subseteq \mathbb{R}^n$ se una palla $B(\mathbf{a}, r)$ sta in $A$. L'**interno** $\operatorname{int} A$ è l'insieme dei punti interni di $A$.
:::

::: lean def:interior
:::

::: definition def:closure (Chiusura)
La **chiusura** $\overline{A}$ di un insieme $A \subseteq \mathbb{R}^n$ è l'insieme dei punti $\mathbf{a}$ tali che ogni palla $B(\mathbf{a}, r)$ contiene un punto di $A$.
:::

::: lean def:closure
:::

::: definition def:boundary (Bordo)
Il **bordo** di un insieme $A \subseteq \mathbb{R}^n$ è l'insieme $\partial A = \overline{A} \setminus \operatorname{int} A$. Un punto $\mathbf{a}$ appartiene a $\partial A$ quando ogni palla $B(\mathbf{a}, r)$ contiene un punto di $A$ e un punto del complementare di $A$.
:::

::: lean def:boundary
:::

::: figure fig:top-interior-boundary {fig=n2-interior-boundary width=0.6}
Un insieme $A$ del piano e tre punti. Un piccolo disco intorno al punto interno $\mathbf{a}$ sta in $A$. Ogni disco intorno al punto di bordo $\mathbf{b}$ interseca $A$ e il suo complementare. Un piccolo disco intorno al punto $\mathbf{c}$ non incontra $A$, quindi $\mathbf{c}$ non appartiene alla chiusura.
:::

Per il disco aperto unitario $D = B(\mathbf{0}, 1)$ del piano, $\operatorname{int} D = D$, la chiusura è il disco chiuso $\overline{B}(\mathbf{0}, 1)$ e il bordo è la circonferenza unitaria. Il disco chiuso ha lo stesso interno, la stessa chiusura e lo stesso bordo. Un insieme può anche avere un bordo grande. Sia $A$ l'insieme dei punti del piano con due coordinate razionali. Ogni palla contiene punti di $A$ e punti non in $A$, per la densità dei razionali (@thm:reals-rationals-dense). Quindi $\operatorname{int} A = \varnothing$, $\overline{A} = \mathbb{R}^2$ e $\partial A = \mathbb{R}^2$.

::: proposition prop:top-interior-closure (Interno e chiusura)
Sia $A \subseteq \mathbb{R}^n$. Allora:

1. $\operatorname{int} A$ è aperto, e ogni insieme aperto contenuto in $A$ sta in $\operatorname{int} A$;
2. $\overline{A}$ è chiuso, e ogni insieme chiuso che contiene $A$ contiene $\overline{A}$;
3. $A$ è aperto esattamente quando $A = \operatorname{int} A$, e chiuso esattamente quando $A = \overline{A}$.
:::

::: proof
1. Sia $\mathbf{a} \in \operatorname{int} A$, con $B(\mathbf{a}, r) \subseteq A$. Ogni punto $\mathbf{x}$ di $B(\mathbf{a}, r)$ ha una palla $B(\mathbf{x}, s) \subseteq B(\mathbf{a}, r) \subseteq A$ per la @prop:top-balls-open, quindi $\mathbf{x} \in \operatorname{int} A$. Dunque $B(\mathbf{a}, r) \subseteq \operatorname{int} A$ e $\operatorname{int} A$ è aperto. Se $U \subseteq A$ è aperto, ogni punto di $U$ ha una palla in $U$, quindi in $A$, così $U \subseteq \operatorname{int} A$.
2. Un punto non appartiene a $\overline{A}$ esattamente quando una palla attorno a esso non incontra $A$, cioè sta nel complementare $A^c$. Quindi il complementare di $\overline{A}$ è $\operatorname{int}(A^c)$, che è aperto per il punto 1, e $\overline{A}$ è chiuso. Se $F \supseteq A$ è chiuso, allora $F^c$ è un insieme aperto contenuto in $A^c$, quindi $F^c \subseteq \operatorname{int}(A^c)$ per il punto 1, e $\overline{A} \subseteq F$.
3. Se $A$ è aperto, il punto 1 con $U = A$ dà $A \subseteq \operatorname{int} A$, e $\operatorname{int} A \subseteq A$ vale sempre. Viceversa, se $A = \operatorname{int} A$, allora $A$ è aperto per il punto 1. L'enunciato sugli insiemi chiusi segue allo stesso modo dal punto 2.
:::

::: lean prop:top-interior-closure
:::

::: check chk:top-open-sets
1. L'insieme $\{(x, y) : x^2 + y^2 < 1, \ x \ne 0\}$ è aperto? È chiuso?
2. Trova l'interno, la chiusura e il bordo dell'intervallo $[0, 1) \times \{0\}$ in $\mathbb{R}^2$.
:::
