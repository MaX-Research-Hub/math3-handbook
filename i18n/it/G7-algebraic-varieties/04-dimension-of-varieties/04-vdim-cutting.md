---
title: Tagliare con un'ipersuperficie
source: content/G7-algebraic-varieties/04-dimension-of-varieties/04-vdim-cutting.md
source_hash: "bce11e53"
translator: agent
reviewed_by: ""
---

## Un'equazione

Taglia la sfera $x^2 + y^2 + z^2 = 1$ con un piano, con una superficie di grado $2$ e con una di grado $3$. Ogni volta si ottengono delle curve (@fig:vdim-cut). Il grado cambia la forma e il numero delle curve, ma non la dimensione.

::: figure fig:vdim-cut {fig=g7-vdim-cut width=0.95}
La sfera $x^2 + y^2 + z^2 = 1$ tagliata da superfici di grado $1$, $2$ e $3$: $z = \tfrac{3}{10}$, $z^2 = \tfrac14$ e $4z^3 - 3z = \tfrac12(4x^3 - 3x)$. In una figura reale il piano $z = 2$ non incontra la sfera. Su $\mathbb{C}$ la taglia nella curva $x^2 + y^2 = -3$.
:::

::: theorem thm:vdim-hypersurface (Tagliare con un'ipersuperficie) {lean="none: Mathlib has Krull's principal ideal theorem, but not its form for the components of V(f) in an irreducible variety with their dimension r - 1"}
1. Sia $X$ una varietà quasi-proiettiva irriducibile di dimensione $r$ e sia $f \in \mathcal{O}_X(X)$ con $f \ne 0$. Allora ogni componente di $V(f) = \{ p \in X : f(p) = 0 \}$ ha dimensione $r - 1$. Se $X$ è affine, allora $V(f)$ è vuoto solo se $f$ è un'unità di $k[X]$.
2. Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva irriducibile di dimensione $r$ e sia $F$ una forma di grado almeno $1$ che non si annulla su tutta $X$. Se $r \ge 1$, allora $X \cap V(F)$ non è vuoto e ha dimensione pura $r - 1$. Se $r = 0$, allora è vuoto.
:::

::: proof
*Parte 1.* Sia $W$ una componente di $V(f)$ e scegli un insieme aperto affine $U$ che incontra $W$. Allora $W \cap U$ è una componente di $V(f) \cap U$ per l'@eq:vdim-open-chains, e ha la stessa dimensione di $W$. Poiché $U$ è denso in $X$, la funzione $f$ non è $0$ su $U$ (@lem:mrat-continuous). Quindi possiamo supporre $X = U$ affine. La componente $W$ appartiene a un ideale primo $\mathfrak{p}$ del dominio $k[X]$ che è minimale su $(f)$. Qui $f$ non è né $0$ né un'unità. Per il teorema dell'ideale principale di Krull l'altezza di $\mathfrak{p}$ è $1$ (A7, @prop:kpit-principal-prime). Ora $\operatorname{ht} \mathfrak{p} + \dim k[X]/\mathfrak{p} = \dim k[X]$ (A7, @prop:nlst-catenary), quindi $\dim W = r - 1$. L'ultimo enunciato è il Nullstellensatz: se $V(f) = \emptyset$, allora $f$ non appartiene a nessun ideale massimale.

*Parte 2, la dimensione.* Sia $W$ una componente di $X \cap V(F)$ e $x_j$ una coordinata che non è $0$ su tutta $W$. Su $X \setminus V(x_j)$ la funzione $F/x_j^{\deg F}$ è regolare e non è $0$, e il suo insieme degli zeri è $(X \cap V(F)) \setminus V(x_j)$. Dalla parte 1 ottieni $\dim W = r - 1$.

*Parte 2, non vuoto.* Il cono $C(X) \subseteq \mathbb{A}^{n + 1}$ è irriducibile e la sua dimensione è $r + 1$ (@lem:vdim-cone). Il polinomio $F$ è una funzione su $C(X)$ che si annulla nell'origine, ma non ovunque. Sia $W$ una componente del suo insieme degli zeri che contiene l'origine. Per la parte 1 la sua dimensione è $r$. Se $r \ge 1$, allora $W$ ha un punto diverso dall'origine, e questo dà un punto di $X \cap V(F)$. Se $r = 0$, allora $X$ è un punto e $F$ non è $0$ lì.
:::

La dimostrazione della parte 1 richiede che tutte le catene massimali di primi in $k[X]$ abbiano la stessa lunghezza. Il teorema dell'ideale principale dice che $W$ è il più *grande* possibile sotto $X$. Solo l'uguaglianza delle lunghezze delle catene trasforma questo nel numero $\dim W$.

::: corollary cor:vdim-many-equations (Diverse equazioni) {lean="none: Mathlib has the height bound of Krull, but not its form for the components of V(f_1, ..., f_m) in an irreducible variety"}
Sia $X$ irriducibile di dimensione $r$.

1. Se $X$ è quasi-proiettiva e $f_1, \dots, f_m \in \mathcal{O}_X(X)$, allora ogni componente di $V(f_1, \dots, f_m) \subseteq X$ ha dimensione almeno $r - m$.
2. Se $X \subseteq \mathbb{P}^n$ è proiettiva e $F_1, \dots, F_m$ sono forme di grado almeno $1$, allora ogni componente di $X \cap V(F_1, \dots, F_m)$ ha dimensione almeno $r - m$. Se $m \le r$, questo insieme non è vuoto.
:::

::: proof
Per induzione su $m$; non c'è niente da dimostrare per $m = 0$. Sia $W$ una componente dell'insieme degli zeri comuni di $m$ equazioni. Appartiene a una componente $W'$ dell'insieme degli zeri delle prime $m - 1$ equazioni, e $\dim W' \ge r - m + 1$. Ora $W$ è una componente dell'insieme degli zeri dell'ultima equazione su $W'$. Quindi $W = W'$, oppure $\dim W = \dim W' - 1$ per il @thm:vdim-hypersurface. Questo è il limite in tutte e due le parti. Se $X$ è proiettiva e $m \le r$, allora esiste una $W'$ per induzione, e $\dim W' \ge 1$. Quindi l'ultima forma ha uno zero su $W'$.
:::

Per $X = \mathbb{P}^n$ questo dice che $n$ forme di grado positivo in $n + 1$ variabili hanno sempre uno zero comune diverso da $0$. Per esempio, due curve $V(F)$ e $V(G)$ in $\mathbb{P}^2$ si incontrano sempre. Questo dà anche un limite inferiore per il numero di equazioni: una curva in $\mathbb{P}^3$ o in $\mathbb{A}^3$ ne richiede almeno due.

## Due sottovarietà

In algebra lineare due sottospazi di dimensioni $r$ e $s$ in $k^n$ si incontrano in dimensione almeno $r + s - n$. Per le varietà vale lo stesso limite. Un trucco sostituisce la coppia $X$, $Y$ con un'unica varietà: l'intersezione $X \cap Y$ coincide con l'intersezione di $X \times Y$ con la diagonale. La @fig:vdim-diagonal mostra questo per insiemi finiti su una retta.

::: figure fig:vdim-diagonal {fig=g7-vdim-diagonal width=0.55}
Due sottoinsiemi finiti di una retta, rappresentati come sottoinsiemi $X$ e $Y$ dei due assi. I punti di $X \times Y$ sulla diagonale corrispondono ai punti di $X \cap Y$.
:::

::: theorem thm:vdim-intersection (Dimensione di un'intersezione) {lean="none: Mathlib has no reduction to the diagonal for varieties and no dimension of a product, so the dimension of an intersection has no statement there"}
Siano $X$ e $Y$ sottoinsiemi chiusi irriducibili di $\mathbb{A}^n$, o di $\mathbb{P}^n$, con $\dim X = r$ e $\dim Y = s$.

1. Ogni componente di $X \cap Y$ ha dimensione almeno $r + s - n$.
2. In $\mathbb{P}^n$, se $r + s \ge n$, allora $X \cap Y$ non è vuoto.
:::

::: proof
*Parte 1 in $\mathbb{A}^n$.* L'applicazione $p \mapsto (p, p)$ è un isomorfismo da $X \cap Y$ al sottoinsieme di $X \times Y \subseteq \mathbb{A}^{2n}$ definito dalle $n$ equazioni $x_1 - y_1 = 0, \dots, x_n - y_n = 0$. Per la @prop:vdim-product la varietà $X \times Y$ è irriducibile di dimensione $r + s$. Quindi l'enunciato segue dal @cor:vdim-many-equations.

*Parte 1 in $\mathbb{P}^n$.* Una componente $W$ di $X \cap Y$ incontra qualche $U_j \cong \mathbb{A}^n$. Lì $W \cap U_j$ è una componente dell'intersezione di $X \cap U_j$ e $Y \cap U_j$. Questi due insiemi sono irriducibili e chiusi in $U_j$, di dimensioni $r$ e $s$.

*Parte 2.* I coni $C(X)$ e $C(Y)$ in $\mathbb{A}^{n + 1}$ sono irriducibili di dimensioni $r + 1$ e $s + 1$, e tutti e due contengono l'origine. Per la parte 1 una componente di $C(X) \cap C(Y)$ che contiene l'origine ha dimensione almeno $(r + 1) + (s + 1) - (n + 1) \ge 1$. Quindi contiene un altro punto, e questo dà un punto di $X \cap Y$.
:::

::: pitfall pit:vdim-ambient (Lo spazio circostante conta)
La parte 2 non vale in $\mathbb{A}^n$: pensa a due rette parallele. Non vale nemmeno se si sostituisce $\mathbb{P}^2$ con la superficie $\mathbb{P}^1 \times \mathbb{P}^1$, dove le rette $\{ p \} \times \mathbb{P}^1$ e $\{ q \} \times \mathbb{P}^1$ sono disgiunte per $p \ne q$. Quindi $\mathbb{P}^1 \times \mathbb{P}^1$ non è isomorfa a $\mathbb{P}^2$. Anche la parte 1 può fallire in una varietà con un punto cattivo (@exr:vdim-two-surfaces).
:::

Il limite non è sempre un'uguaglianza. I due piani $z = 0$ e $w = 0$ in $\mathbb{P}^3$ si incontrano in una retta, come dice il limite. Se $Y = X$, allora la dimensione di $X \cap Y$ è $r$, e il limite dà solo $2r - n$.

::: check chk:vdim-cutting
1. Sia $X = V(xy) \subseteq \mathbb{A}^2$ e $f = x$. Qual è la dimensione di $V(f) \subseteq X$? Quale ipotesi del @thm:vdim-hypersurface manca?
2. Sia $X$ irriducibile, proiettiva e di dimensione $2$, e siano $F$ e $G$ forme di grado positivo. Può $X \cap V(F, G)$ essere vuoto? Può essere una curva?
3. Due superfici irriducibili in $\mathbb{P}^4$ hanno un punto comune. Può essere questo il loro unico punto comune? Due superfici irriducibili in $\mathbb{P}^3$ possono avere un solo punto comune?
:::
