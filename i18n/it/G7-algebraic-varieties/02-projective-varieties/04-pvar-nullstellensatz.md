---
title: Il Nullstellensatz proiettivo
source: content/G7-algebraic-varieties/02-projective-varieties/04-pvar-nullstellensatz.md
source_hash: "df2ebca9"
translator: agent
reviewed_by: ""
---

## Quando è vuoto l'insieme degli zeri?

Nello spazio affine sul campo algebricamente chiuso $k$, un sistema di equazioni non ha soluzione solo quando l'ideale contiene $1$. In $\mathbb{P}^1$ le forme $x^2$ e $y^2$ non hanno uno zero comune, e $(x^2, y^2)$ non contiene $1$. Il loro unico zero comune nello spazio affine è l'origine, che non è un punto di $\mathbb{P}^1$. Il teorema seguente dice che questo è l'unico nuovo modo di non avere soluzioni.

::: theorem thm:pvar-nullstellensatz (Nullstellensatz proiettivo) {lean="none: Mathlib has the affine Nullstellensatz, but not the projective form with the irrelevant ideal and homogeneous ideals"}
Sia $J$ un ideale omogeneo di $S = k[x_0, \dots, x_n]$, con $k$ algebricamente chiuso.

1. $V(J) = \emptyset$ se e solo se $S_d \subseteq J$ per qualche $d \ge 0$. Allora $S_e \subseteq J$ per ogni $e \ge d$.
2. Se $V(J) \ne \emptyset$, allora $I(V(J)) = \operatorname{rad}(J)$.
:::

::: proof
Se $J = S$, allora $V(J) = \emptyset$ e $S_0 \subseteq J$, quindi supponi $J \ne S$. Per la @prop:pvar-cone, $V_{\mathrm{aff}}(J) = C(V(J))$. Il Nullstellensatz forte (A7, @thm:nlst-strong) dice che l'ideale di $V_{\mathrm{aff}}(J)$ in $S$ è $\operatorname{rad}(J)$.

1. $V(J)$ è vuoto esattamente quando $V_{\mathrm{aff}}(J) = \{0\}$. L'ideale del punto $0$ è $(x_0, \dots, x_n)$. Quindi se $V(J) = \emptyset$, allora $\operatorname{rad}(J) = (x_0, \dots, x_n)$, ed esiste un $m \ge 1$ tale che $x_i^m \in J$ per ogni $i$. Sia $d = (n + 1)(m - 1) + 1$. In un monomio di grado $d$ qualche variabile ha esponente almeno $m$, altrimenti il grado sarebbe al più $(n + 1)(m - 1)$. Quindi ogni monomio di grado $d$ sta in $J$, e $S_d \subseteq J$. Viceversa, sia $S_d \subseteq J$. Allora $x_i^d \in J$ per ogni $i$. In uno zero comune tutte le coordinate sono $0$, e questo non è un punto di $\mathbb{P}^n$. Se $S_d \subseteq J$, allora $J$ contiene tutti i monomi di grado $d + 1$, perché ognuno è una variabile per un monomio di grado $d$.
2. Sia $V(J) \ne \emptyset$. Per la @prop:pvar-cone, $I(V(J))$ è l'ideale della varietà affine $C(V(J)) = V_{\mathrm{aff}}(J)$, che è $\operatorname{rad}(J)$.
:::

Il teorema è il **Nullstellensatz proiettivo**. L'ideale $\mathfrak{m} = (x_0, \dots, x_n)$ ha insieme degli zeri $\emptyset$, e nessuna varietà proiettiva $X$ ha $I(X) = \mathfrak{m}$, poiché $I(\emptyset) = S$. Per questo motivo alcuni libri chiamano $\mathfrak{m}$ l'*ideale irrilevante*.

::: corollary cor:pvar-dictionary (Varietà proiettive e ideali) {lean="none: Mathlib has the affine Nullstellensatz, but not the projective form with the irrelevant ideal, so the bijection with homogeneous radical ideals is not there"}
Le applicazioni $X \mapsto I(X)$ e $J \mapsto V(J)$ sono biiezioni inverse tra le varietà proiettive in $\mathbb{P}^n$ e gli ideali omogenei radicali di $S$ diversi da $\mathfrak{m}$. Invertono le inclusioni, e le varietà irriducibili corrispondono agli ideali primi fra questi.
:::

::: proof
Sappiamo che $V(I(X)) = X$. L'ideale $I(X)$ è omogeneo (@exr:pvar-ideal-homogeneous) e radicale, poiché $f^m(a) = 0$ implica $f(a) = 0$. Se $I(X) = \mathfrak{m}$, allora $X = V(\mathfrak{m}) = \emptyset$ e $I(X) = S$, una contraddizione. Ora sia $J \ne \mathfrak{m}$ omogeneo e radicale. Se $V(J) \ne \emptyset$, allora $I(V(J)) = J$ per la parte 2 del teorema. Se $V(J) = \emptyset$, allora $J$ contiene una potenza di ogni variabile, quindi $\mathfrak{m} \subseteq \operatorname{rad}(J) = J$. Poiché $J \ne \mathfrak{m}$, si ha $J = S = I(\emptyset)$. L'enunciato sui primi fa parte dell'@exr:pvar-irreducible-cone.
:::

Il campo deve essere algebricamente chiuso. Su $\mathbb{R}$ la forma $x^2 + y^2 + z^2$ non ha uno zero in $\mathbb{P}^2(\mathbb{R})$, e i suoi multipli non contengono tutte le forme di alcun grado. Su $\mathbb{C}$ ha molti zeri, per esempio $[1 : i : 0]$.

## Una retta e un'ipersuperficie

Ecco il teorema fondamentale dell'algebra in forma proiettiva. Con i punti all'infinito non ci sono eccezioni.

::: proposition prop:pvar-line-hypersurface (Le rette incontrano le ipersuperfici) {lean="none: Mathlib has no factorization of a binary form over an algebraically closed field into linear forms, nor the zeros of a form on a line of P^n"}
1. Una forma non nulla $F(s, t)$ di grado $d \ge 1$ in due variabili su $k$ è un prodotto di $d$ forme lineari. Quindi $F$ ha almeno uno e al più $d$ zeri in $\mathbb{P}^1$, ed esattamente $d$ quando si conta ogni fattore lineare.
2. Sia $F$ una forma di grado $d \ge 1$ su $\mathbb{P}^n$, e sia $L$ una retta in $\mathbb{P}^n$. Allora $L \subseteq V(F)$, oppure $L$ incontra $V(F)$ in almeno un punto e al più $d$ punti.
:::

::: proof
1. Sia $t^e$ la più alta potenza di $t$ che divide $F$. Allora $F = t^eG$, dove $G$ ha grado $m = d - e$ e il coefficiente di $s^m$ in $G$ è un qualche $c \ne 0$. Il polinomio $G(s, 1)$ ha grado $m$, e si fattorizza come $c(s - \beta_1) \cdots (s - \beta_m)$, perché $k$ è algebricamente chiuso. Per l'@eq:pvar-scaling, $G(s, t) = t^mG(s/t, 1) = c(s - \beta_1t) \cdots (s - \beta_mt)$. Una forma lineare $\alpha s - \beta t \ne 0$ ha uno zero in $\mathbb{P}^1$, il punto $[\beta : \alpha]$.
2. Sia $L$ la retta per $[a]$ e $[b]$, con i punti $[sa + tb]$. Il polinomio $F(sa + tb)$ è $0$ oppure una forma di grado $d$ in $s$ e $t$. Nel primo caso $L \subseteq V(F)$. Nel secondo caso si applica la parte 1.
:::

Una retta e una conica che non la contengono si incontrano in due punti, oppure in un punto contato due volte. Nel piano affine reale possono anche non incontrarsi, per due ragioni. I punti possono avere coordinate fuori da $\mathbb{R}$, oppure possono trovarsi all'infinito. La retta $x = 1$ incontra la parabola $y = x^2$ in un punto affine $(1, 1)$. Ponendo $x = z$ in $x^2 = yz$ ottieni $z(z - y) = 0$: il secondo punto è $[0 : 1 : 0]$.

La dimostrazione della seconda parte fornisce anche una regola che usiamo spesso: una forma di grado $d$ con più di $d$ zeri su una retta si annulla su tutta la retta. Per questa regola il campo non deve essere algebricamente chiuso, poiché una forma non nulla in due variabili di grado $d$ ha al più $d$ zeri su ogni campo. Per vederlo, passa a un campo algebricamente chiuso che lo contenga. I punti distinti vi restano distinti.

::: check chk:pvar-nullstellensatz
1. Trova il più piccolo $d$ tale che $(x^3, y^2)$ contenga tutte le forme di grado $d$ in $k[x, y]$.
2. Qual è l'ideale della varietà proiettiva $V(x^2y, \, xy^2)$ in $\mathbb{P}^1$?
3. La retta $y = 0$ e la curva $y^2z = x^3 - xz^2$ della @fig:pvar-cone: in quali punti si incontrano?
:::
