---
title: Anelli noetheriani
source: content/A7-commutative-algebra/03-noetherian-artinian/02-nart-noetherian.md
source_hash: "294a201f"
translator: agent
reviewed_by: ""
---

Il teorema della base di Hilbert (@thm:noeth-hilbert-basis) rende noetheriana la maggior parte degli anelli dell'algebra e della geometria. La proposizione seguente raccoglie i modi per costruire anelli noetheriani nuovi a partire da quelli già noti.

::: proposition prop:nart-stability (Anelli noetheriani nuovi da anelli vecchi)
Sia $A$ un anello noetheriano.

1. Per ogni ideale $I$, l'anello $A/I$ è noetheriano.
2. Per ogni insieme moltiplicativo $S$, l'anello $S^{-1}A$ è noetheriano.
3. Ogni $A$-algebra finitamente generata $B = A[b_1, \dots, b_n]$ è noetheriana.
4. Se anche $A'$ è noetheriano, allora anche $A \times A'$ lo è.
:::

::: proof
Il punto 1 è la @prop:noeth-quotient, e il punto 2 è la @prop:lclz-noetherian. Per il punto 3, l'applicazione $A[x_1, \dots, x_n] \to B$ con $x_i \mapsto b_i$ è suriettiva. L'anello dei polinomi è noetheriano per il @cor:noeth-polynomials, quindi $B$ è noetheriano per il punto 1. Per il punto 4, ogni ideale di $A \times A'$ ha la forma $I \times I'$, poiché contiene $(1, 0)(a, a') = (a, 0)$ per ogni suo elemento $(a, a')$. Una catena crescente $I_n \times I'_n$ si arresta quando si arrestano entrambe le catene $I_n$ e $I'_n$.
:::

::: lean prop:nart-stability
:::

Quindi $\mathbb{Z}[i]$, $k[x, y]/(xy)$, $\mathbb{Z}[\tfrac12]$ e $\mathbb{Z}[x]_{(2, x)}$ sono noetheriani. Un sottoanello di un anello noetheriano può non essere noetheriano (@pit:noeth-subring).

## Induzione noetheriana

La forma massimale della condizione della catena fornisce un metodo per dimostrare enunciati su tutti gli ideali in un colpo solo.

::: definition def:nart-noetherian-induction (Induzione noetheriana)
Sia $A$ un anello e $P$ una proprietà degli ideali di $A$. Dimostrare $P$ per ogni ideale mediante **induzione noetheriana** significa dimostrare un passo: se $P$ vale per ogni ideale che contiene strettamente $I$, allora vale per $I$.
:::

::: lean def:nart-noetherian-induction
:::

Il passo include il caso $I = A$, dove nessun ideale contiene strettamente $I$, quindi $P(A)$ deve essere dimostrato direttamente. È l'analogo dell'induzione forte su $\mathbb{N}$, applicata discendendo dall'ideale più grande. Spesso il passo è enunciato per ideali propri, e $P(A)$ si verifica a parte.

::: proposition prop:nart-noetherian-induction (L'induzione noetheriana funziona)
Sia $A$ un anello noetheriano. Se il passo della @def:nart-noetherian-induction vale per $P$, allora $P$ vale per ogni ideale di $A$.
:::

::: proof
Supponiamo che l'insieme $\Sigma$ degli ideali che non hanno $P$ non sia vuoto. Poiché $A$ è noetheriano, $\Sigma$ ha un elemento massimale $I$. Ogni ideale che contiene strettamente $I$ sta fuori da $\Sigma$, quindi ha $P$. Per il passo, $I$ ha $P$, una contraddizione.
:::

::: lean prop:nart-noetherian-induction
:::

Lo stesso ragionamento funziona per gli insiemi chiusi di uno spazio noetheriano con elementi minimali. Quella era la parte di esistenza della dimostrazione del @thm:prsp-components. L'@exr:nart-product-primes dà un altro uso: in un anello noetheriano ogni ideale proprio contiene un prodotto di primi che lo contengono.

## Radicali e loro potenze

In un anello generale il radicale di $I$ può essere lontano da $I$. In un anello noetheriano una potenza fissata del radicale sta dentro $I$.

::: proposition prop:nart-radical-power (Una potenza del radicale)
Sia $A$ un anello noetheriano e $I$ un ideale. Allora $\operatorname{rad}(I)^N \subseteq I$ per un opportuno $N \ge 1$. In particolare il nilradicale $\operatorname{nil}(A)$ è nilpotente.
:::

::: lean prop:nart-radical-power
:::

La dimostrazione è l'@exr:nart-radical-power. L'ideale $\operatorname{rad}(I)$ ha un numero finito di generatori, ciascuno ha una potenza in $I$, e una potenza elevata dell'ideale è una somma di prodotti in cui un generatore compare molte volte. Il caso $I = 0$ dà la seconda affermazione, poiché $\operatorname{rad}(0) = \operatorname{nil}(A)$.

::: example ex:nart-staircase (Una scalinata nel piano)
Sia $I = (x^2, xy, y^3)$ in $k[x, y]$. Poiché $x^2$ e $y^3$ appartengono a $I$, $\operatorname{rad}(I) = (x, y)$. I quattro monomi $x^3$, $x^2 y$, $x y^2$, $y^3$ di grado $3$ appartengono a $I$, quindi $(x, y)^3 \subseteq I$. Ma $y^2 \notin I$, quindi $(x, y)^2 \not\subseteq I$, e il minimo $N$ è $3$. La @fig:nart-staircase disegna i monomi di $I$ e i quattro monomi $1, x, y, y^2$ esterni ad esso.
:::

::: figure fig:nart-staircase {fig=a7-nart-staircase width=0.6}
Il monomio $x^a y^b$ sta in $(a, b)$. I punti vuoti appartengono a $I = (x^2, xy, y^3)$, e i punti cerchiati sono i suoi generatori. I quattro punti pieni sono i monomi esterni a $I$. La linea tratteggiata, di grado $3$, passa solo per punti vuoti.
:::

La condizione noetheriana è necessaria. In $A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ ogni $x_i$ è nilpotente, e $\operatorname{nil}(A) = (x_1, x_2, \dots)$, poiché il quoziente per questo ideale è $k$. Tuttavia $x_1 x_2 \cdots x_n \neq 0$ appartiene a $\operatorname{nil}(A)^n$ per ogni $n$. Quindi il nilradicale non è nilpotente.

::: check chk:nart-noetherian
1. Dimostra che $\mathbb{Z}[\sqrt{2}, \tfrac13]$ è noetheriano.
2. Trova il minimo $N$ tale che $\operatorname{rad}(I)^N \subseteq I$ per $I = (72)$ in $\mathbb{Z}$.
3. Perché $x_1 x_2 \cdots x_n$ non è $0$ in $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$?
:::
