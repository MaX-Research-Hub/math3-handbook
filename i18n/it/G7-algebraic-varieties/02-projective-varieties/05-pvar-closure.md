---
title: Chiusura proiettiva
source: content/G7-algebraic-varieties/02-projective-varieties/05-pvar-closure.md
source_hash: "7520f633"
translator: agent
reviewed_by: ""
---

## Omogeneizzazione

Una varietà affine in $\mathbb{A}^n \cong U_0$ ha una chiusura in $\mathbb{P}^n$. Per trovare le sue equazioni, ci servono le forme dalla dimostrazione della @prop:pvar-pieces.

::: definition def:pvar-homogenization (Omogeneizzazione)
Sia $f \in k[x_1, \dots, x_n]$ non nullo di grado $d$. L'**omogeneizzazione** di $f$ è la forma
$$ f^{\mathrm{h}} = x_0^d \, f\!\left( \frac{x_1}{x_0}, \dots, \frac{x_n}{x_0} \right) \in S_d . $$
La **deomogeneizzazione** di una forma $F \in S$ è il polinomio $F(1, x_1, \dots, x_n)$.
:::

::: lean def:pvar-homogenization
:::

In pratica, moltiplica ogni monomio di $f$ per una potenza di $x_0$ che ne porta il grado a $d$. Per $f = x_2 - x_1^2$ ottieni $f^{\mathrm{h}} = x_0x_2 - x_1^2$. Nel piano con le lettere $x, y, z$ la variabile in più è $z$, e l'omogeneizzazione di $y^2 - x^3 + x$ è $y^2z - x^3 + xz^2$.

::: lemma lem:pvar-homogenization (Regole per l'omogeneizzazione) {lean="none: the rules for homogenization and dehomogenization need the degrees of the terms of products of multivariate polynomials, which Mathlib does not give as a short proof"}
Siano $f$ e $g$ polinomi non nulli in $k[x_1, \dots, x_n]$, e sia $F \ne 0$ una forma in $S$.

1. La deomogeneizzazione di $f^{\mathrm{h}}$ è $f$, e $x_0$ non divide $f^{\mathrm{h}}$.
2. Se $f$ è la deomogeneizzazione di $F$, allora $F = x_0^e f^{\mathrm{h}}$, dove $x_0^e$ è la più alta potenza di $x_0$ che divide $F$.
3. $(fg)^{\mathrm{h}} = f^{\mathrm{h}} g^{\mathrm{h}}$.
:::

::: proof
L'@exr:pvar-homogenize-product dimostra la parte 3.

1. Poni $x_0 = 1$ nella definizione. Un monomio di $f$ di grado $d$ non contiene il fattore $x_0$, quindi $x_0 \nmid f^{\mathrm{h}}$.
2. Scrivi $F = \sum_j x_0^j F_j$, dove $F_j$ è una forma di grado $\deg F - j$ in $x_1, \dots, x_n$. Le $F_j$ hanno gradi diversi, quindi $f = \sum_j F_j$ non è $0$, e $\deg f = \deg F - e$ con $e$ il più piccolo indice tale che $F_e \ne 0$. Questo $x_0^e$ è la più alta potenza di $x_0$ in $F$. Ora $f^{\mathrm{h}} = \sum_j x_0^{\deg f - (\deg F - j)} F_j = \sum_j x_0^{j - e} F_j$, e $x_0^e f^{\mathrm{h}} = F$.
:::

## La chiusura di una varietà affine

::: definition def:pvar-closure (Chiusura proiettiva)
Sia $X \subseteq \mathbb{A}^n$ una varietà affine. Con $\mathbb{A}^n = U_0 \subseteq \mathbb{P}^n$, la **chiusura proiettiva** $\overline{X}$ di $X$ è la chiusura di $X$ in $\mathbb{P}^n$. I punti di $\overline{X}$ con $x_0 = 0$ sono i *punti all'infinito* di $X$.
:::

::: lean def:pvar-closure
:::

::: theorem thm:pvar-closure (Equazioni della chiusura) {lean="none: Mathlib has no projective closure of an affine variety and no homogenization of an ideal, so the equations of the closure have no statement there"}
Sia $X \subseteq \mathbb{A}^n$ una varietà affine, e sia $J \subseteq S$ l'ideale generato da tutti gli $f^{\mathrm{h}}$ con $f \in I(X)$, $f \ne 0$. Allora $I(\overline{X}) = J$ e $\overline{X} = V(J)$. Inoltre $\overline{X} \cap \mathbb{A}^n = X$.
:::

::: proof
Sia $F \ne 0$ una forma con deomogeneizzazione $f$. Per il @lem:pvar-homogenization, $F = x_0^ef^{\mathrm{h}}$. In un punto $(a_1, \dots, a_n)$ di $\mathbb{A}^n$ la forma $F$ è nulla esattamente quando $f(a_1, \dots, a_n) = 0$. Quindi $F$ si annulla su $X$ se e solo se $f \in I(X)$. In tal caso $F \in J$. Viceversa ogni generatore $f^{\mathrm{h}}$ di $J$ si annulla su $X$. Quindi le forme in $J$ sono esattamente le forme che si annullano su $X$.

La chiusura di $X$ è l'intersezione di tutti gli insiemi chiusi $V(T)$ che contengono $X$. Sono gli insiemi per cui tutte le forme in $T$ si annullano su $X$, cioè $T \subseteq J$. Il più piccolo di essi è $V(J)$, quindi $\overline{X} = V(J)$. Una forma che si annulla su $X$ si annulla su $\overline{X}$, poiché il suo insieme degli zeri è chiuso. Quindi $\overline{X}$ e $X$ hanno le stesse forme, quelle di $J$. $I(\overline{X})$ e $J$ sono tutti e due generati da forme, quindi $I(\overline{X}) = J$.

Infine sia $a \in \mathbb{A}^n$ un punto di $V(J)$. Allora $f(a) = f^{\mathrm{h}}(1, a_1, \dots, a_n) = 0$ per ogni $f \in I(X)$, e $a \in X$, perché $X$ è l'insieme degli zeri di $I(X)$.
:::

Con una sola equazione non succede niente di strano, e i punti all'infinito vengono dai termini di grado più alto.

::: corollary cor:pvar-hypersurface-closure (Chiusura di un'ipersuperficie) {lean="none: Mathlib has no projective closure of an affine variety, so the closure of a hypersurface and its points at infinity have no statement there"}
Sia $f \in k[x_1, \dots, x_n]$ di grado $d \ge 1$, e sia $f_d$ la sua parte omogenea di grado $d$. La chiusura proiettiva di $V(f)$ è $V(f^{\mathrm{h}})$. I suoi punti all'infinito sono i punti $[0 : a_1 : \dots : a_n]$ con $f_d(a_1, \dots, a_n) = 0$.
:::

::: proof
Sia $f = c\,p_1^{m_1} \cdots p_r^{m_r}$ con $p_i$ irriducibili distinti, e sia $g = p_1 \cdots p_r$. Allora $I(V(f)) = (g)$ per la @prop:avar-hypersurface. Ogni elemento non nullo di $(g)$ è $hg$, con omogeneizzazione $h^{\mathrm{h}}g^{\mathrm{h}}$. Quindi l'ideale $J$ del teorema è $(g^{\mathrm{h}})$. Per la regola del prodotto $f^{\mathrm{h}} = c\,(p_1^{\mathrm{h}})^{m_1} \cdots (p_r^{\mathrm{h}})^{m_r}$ ha gli stessi zeri di $g^{\mathrm{h}} = p_1^{\mathrm{h}} \cdots p_r^{\mathrm{h}}$. Ponendo $x_0 = 0$ in $f^{\mathrm{h}}$, restano solo i termini senza $x_0$, e la loro somma è $f_d$.
:::

::: example ex:pvar-closures (Tre chiusure nel piano)
Qui la retta all'infinito è $z = 0$.

- La parabola $y = x^2$ ha chiusura $x^2 = yz$. Per $z = 0$ ottieni $x^2 = 0$, quindi l'unico punto all'infinito è $[0 : 1 : 0]$, la direzione dell'asse.
- L'iperbole $xy = 1$ ha chiusura $xy = z^2$. Per $z = 0$ ottieni $xy = 0$. I punti all'infinito sono $[1 : 0 : 0]$ e $[0 : 1 : 0]$, le direzioni dei due asintoti.
- La cubica $y = x^3$ ha chiusura $yz^2 = x^3$. Per $z = 0$ ottieni $x^3 = 0$, e l'unico punto all'infinito è di nuovo $[0 : 1 : 0]$.
:::

La parabola e la cubica hanno lo stesso punto all'infinito, ma vicino a quel punto appaiono diverse. Nel pezzo $y \ne 0$ questo punto è l'origine. Con $y = 1$ la parabola diventa $z = x^2$, un arco liscio. La cubica diventa $z^2 = x^3$, una curva con un punto acuminato, una *cuspide* (@fig:pvar-cubic-infinity). Il Capitolo 5 spiega che cosa significa che un punto è liscio, e mostra che una cuspide non lo è.

::: figure fig:pvar-cubic-infinity {fig=g7-pvar-cubic-infinity width=0.92}
La curva $yz^2 = x^3$ in due pezzi. (a) Il pezzo $z = 1$: il grafico di $y = x^3$. (b) Il pezzo $y = 1$: la curva $z^2 = x^3$ vicino al punto all'infinito $[0 : 1 : 0]$, dove ha una cuspide. I numeri sono i valori di $t$ dei punti $[t : t^3 : 1]$, che sono $(t^{-2}, t^{-3})$ in (b).
:::

::: example ex:pvar-two-ellipses (Due ellissi)
Su $\mathbb{C}$ prendiamo $x^2 + 4y^2 = 4$ e $4x^2 + y^2 = 4$. Quattro volte la prima meno la seconda dà $15y^2 = 12$, quindi $y^2 = \tfrac45$, e allora $x^2 = 4 - \tfrac{16}{5} = \tfrac45$. Le ellissi si incontrano nei quattro punti con $x^2 = y^2 = \tfrac45$. All'infinito servono $x^2 + 4y^2 = 0$ e $4x^2 + y^2 = 0$. Questo dà $x = y = 0$, che non è un punto. Quindi le chiusure si incontrano in quattro punti, tutti punti reali del piano affine.
:::

## I generatori non bastano

Il @thm:pvar-closure richiede le omogeneizzazioni di *tutti* gli elementi di $I(X)$. Quando $I(X)$ ha più generatori, le loro omogeneizzazioni possono definire un insieme più grande.

::: example ex:pvar-extra-line (Una retta che non ci appartiene)
Sia $X = \{ (t, t^2, t^3) : t \in k \}$ in $\mathbb{A}^3$. L'ideale $I(X)$ è generato da $x_2 - x_1^2$ e $x_3 - x_1^3$: modulo questi due elementi ogni polinomio è un polinomio in $x_1$, e un polinomio che si annulla per ogni $x_1 = t$ è $0$. Omogeneizza i generatori:
$$ x_0x_2 - x_1^2 , \qquad x_0^2x_3 - x_1^3 . $$ {#eq:pvar-two-generators}
Se $x_0 = 0$, tutte e due le equazioni dicono $x_1 = 0$. Quindi l'insieme degli zeri contiene tutta la retta $x_0 = x_1 = 0$, che non appartiene alla chiusura di $X$. Il polinomio $x_1x_3 - x_2^2$ appartiene anche lui a $I(X)$, poiché $t \cdot t^3 = (t^2)^2$, ed è già una forma. Sulla retta $x_0 = x_1 = 0$ dice $x_2 = 0$. Quindi la chiusura ha al più un punto all'infinito, $[0 : 0 : 0 : 1]$. La @prop:pvar-twisted-cubic dimostra che questo punto appartiene alla chiusura e che la chiusura è l'insieme degli zeri di tre forme di grado $2$.
:::

L'algoritmo che trova abbastanza generatori di $I(X)$ usa una base di Gröbner rispetto a un ordine che confronta prima i gradi [@coxlittleoshea2015, Capitolo 8].

::: check chk:pvar-closure
1. Omogeneizza $y^2 = x^3 + x^2$ e trova i punti all'infinito.
2. Quale curva affine è la chiusura di $y = x^4$ nel pezzo $y \ne 0$?
3. Dai una forma $F$ tale che $V(F)$ non sia la chiusura di $V(F) \cap \mathbb{A}^2$.
:::
