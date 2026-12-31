---
title: Intreccio
source: content/G9-differential-topology/04-oriented-intersection/08-oint-linking.md
source_hash: "7634c270"
translator: agent
reviewed_by: ""
---

Due anelli di una catena non si possono separare. Due curve nello spazio sono chiuse, disgiunte e di dimensione $1 + 1 < 3$, quindi non hanno numero d'intersezione. Ma se una curva limita un disco, l'altra può attraversare quel disco. Il numero di intersezioni con i segni non dipende dal disco. Lo definiamo con un grado, che non richiede alcun disco.

## Il numero

::: definition def:oint-linking-number (Numero di allacciamento) {lean="none: Mathlib has no degree of maps between manifolds"}
Siano $K$ e $L$ varietà compatte orientabili senza bordo, di dimensioni $k$ e $l$, con $k + l \geq 1$. Siano sottovarietà disgiunte di $\mathbb{R}^{k + l + 1}$. Il **numero di allacciamento** di $K$ e $L$ è il grado
$$ \operatorname{lk}(K, L) = \deg \lambda , \qquad \lambda \colon K \times L \to S^{k + l} , \quad \lambda(x, y) = \frac{y - x}{|y - x|} . $$ {#eq:oint-linking}
Qui $K \times L$ ha l'orientazione prodotto. Per due applicazioni continue disgiunte $K \to \mathbb{R}^{k + l + 1}$ e $L \to \mathbb{R}^{k + l + 1}$ il numero è definito dalla stessa formula.
:::

*È un invariante.* Se tutte e due le applicazioni si muovono in modo continuo e restano disgiunte tra loro, allora $\lambda$ varia per un'omotopia e il numero resta invariante. Una curva può anche intersecarsi durante il movimento.

*È quasi simmetrico.* L'applicazione $(y, x) \mapsto (x - y)/|x - y|$ è lo scambio dei fattori, seguito da $\lambda$ e dall'applicazione antipodale. Queste hanno segni $(-1)^{kl}$ e $(-1)^{k + l + 1}$ (@prop:drc-antipodal). Quindi
$$ \operatorname{lk}(L, K) = (-1)^{(k + 1)(l + 1)} \operatorname{lk}(K, L) . $$ {#eq:oint-linking-swap}
Per due curve in $\mathbb{R}^3$ il segno è $+1$.

::: proposition prop:oint-linking-bound (Allacciamento e una varietà che ha $K$ come bordo) {lean="none: Mathlib has no degree of maps between manifolds"}
Siano $K$ e $L$ come nella @def:oint-linking-number. Sia $W$ una varietà compatta orientabile di dimensione $k + 1$ con $\partial W = K$, e sia $F \colon W \to \mathbb{R}^{k + l + 1}$ un'applicazione liscia che è l'inclusione su $K$ e trasversale a $L$. Allora
$$ \operatorname{lk}(K, L) = (-1)^{k + 1} \sum_{F(w) \in L} \operatorname{sign}(w) , $$ {#eq:oint-linking-bound}
dove $\operatorname{sign}(w)$ è l'orientazione delle controimmagini: prima $dF(T_wW)$, poi $T L$. In particolare, se $K$ limita una varietà compatta orientabile $W \subset \mathbb{R}^{k + l + 1} \setminus L$, allora $\operatorname{lk}(K, L) = 0$.
:::

::: proof
Sia $\Psi \colon W \times L \to \mathbb{R}^{k + l + 1}$, $\Psi(w, y) = y - F(w)$. Tutti e due gli spazi hanno dimensione $k + l + 1$. Il bordo di $W \times L$ è $K \times L$ con l'orientazione prodotto, poiché il vettore uscente di $W$ viene per primo. Lì $\Psi$ non ha zeri, e $\Psi/|\Psi| = \lambda$. Gli zeri di $\Psi$ sono le coppie $(w, F(w))$ con $F(w) \in L$. Siano le colonne di $A$ e $C$ le immagini di basi positive di $T_wW$ e $T_yL$. Allora $d\Psi$ ha matrice $\begin{pmatrix} -A & C \end{pmatrix}$, e
$$ \det \begin{pmatrix} -A & C \end{pmatrix} = (-1)^{k + 1} \det \begin{pmatrix} A & C \end{pmatrix} . $$
Questo non è $0$, poiché $F \pitchfork L$. Il segno di $\det \begin{pmatrix} A & C \end{pmatrix}$ è $\operatorname{sign}(w)$. Quindi l'affermazione segue dal @lem:oint-direction per $\Psi$.
:::

Per una curva $K$ in $\mathbb{R}^3$ il fattore è $+1$: *il numero di allacciamento conta quante volte $L$ attraversa una superficie di bordo $K$, con i segni*. La @fig:oint-linking mostra un disco. Per la regola della mano destra, un attraversamento è positivo se $L$ va nella direzione del pollice mentre le dita seguono $K$.

::: figure fig:oint-linking {fig=g9-oint-linking width=0.95}
La curva $K$ limita un disco. (a) $L$ attraversa una volta il disco, con segno $+1$. Quindi $\operatorname{lk}(K, L) = 1$. (b) $L$ attraversa due volte, con segni $+1$ e $-1$. Quindi $\operatorname{lk}(K, L) = 0$, e qui $L$ può essere estratta.
:::

## L'integrale di Gauss

Un grado è un integrale per il @lem:oint-degree-homology. Per le curve questo dà una formula scritta da Gauss nel 1833.

Siano $K$ e $L$ curve chiuse in $\mathbb{R}^3$ con parametrizzazioni $x(s)$ e $y(t)$. La forma d'area di $S^2$ è $\sigma_u(a, b) = \det(u, a, b)$, e il suo integrale è $4\pi$. Sia $r = y(t) - x(s)$, quindi $\lambda = r/|r|$. Le derivate di $\lambda$ sono quelle di $r$ divise per $|r|$, più multipli di $r$, che non contano nel determinante. Quindi
$$ \lambda^* \sigma (\partial_s, \partial_t) = \frac{\det(r, \partial_s r, \partial_t r)}{|r|^3} = \frac{\det(y - x, -x', y')}{|y - x|^3} = \frac{\det(x - y, x', y')}{|x - y|^3} . $$
Perciò
$$ \operatorname{lk}(K, L) = \frac{1}{4\pi} \oint_K \oint_L \frac{\det \bigl( x(s) - y(t), \, x'(s), \, y'(t) \bigr)}{|x(s) - y(t)|^3} \, dt \, ds . $$ {#eq:oint-gauss}
Questo è l'**integrale di allacciamento di Gauss**. Il secondo membro è un intero, benché nulla nella formula lo mostri.

::: example ex:oint-hopf-link (Il link di Hopf)
Sia $K$ la circonferenza unitaria $x(s) = (\cos s, \sin s, 0)$ e sia $L$ la circonferenza $y(t) = (1 + \cos t, 0, \sin t)$ che passa per il suo centro. Sono disgiunte.

*Con il disco.* $K$ è il bordo del disco unitario con la base $(\mathbf{e}_1, \mathbf{e}_2)$. $L$ incontra il piano $z = 0$ in $t = 0$ nel punto $(2, 0, 0)$, fuori dal disco, e in $t = \pi$ nel punto $\mathbf{0}$. Lì $y'(\pi) = (0, 0, -1)$, quindi il segno è quello di $\det(\mathbf{e}_1, \mathbf{e}_2, -\mathbf{e}_3) = -1$. Per la @prop:oint-linking-bound $\operatorname{lk}(K, L) = -1$. Se $L$ è percorsa in senso opposto, il numero è $1$.

*Con l'integrale.* Un calcolo del determinante e della distanza dà
$$ \operatorname{lk}(K, L) = \frac{1}{4\pi} \int_0^{2\pi} \!\! \int_0^{2\pi} \frac{\cos t - \cos s - \cos s \cos t}{\bigl( 3 + 2\cos t - 2\cos s \, (1 + \cos t) \bigr)^{3/2}} \, dt \, ds . $$ {#eq:oint-hopf-integral}
La funzione è liscia e periodica, quindi la formula dei trapezi converge rapidamente. Con $64$ punti in ogni direzione il programma della Sezione 4.9 trova $-1.000000000000$.
:::

::: example ex:oint-spheres-link (Un punto e una sfera)
La definizione copre anche una sfera $K = S^{k}$ in $\mathbb{R}^{k + 1}$ con $l = 0$, quindi $L$ è un insieme finito di punti con segno. Per un punto $y$ con segno $+1$ nella palla aperta, la @prop:oint-linking-bound per la palla $W$ dà $\operatorname{lk}(S^k, y) = (-1)^{k + 1}$, e per $y$ esterno alla palla è $0$. Con l'altro ordine l'@eq:oint-linking-swap dà $\operatorname{lk}(y, S^k) = (-1)^{k+1}(-1)^{k + 1} = 1$. Questo è il numero di avvolgimento di $S^k$ attorno a $y$. Quindi il numero di avvolgimento è un caso di allacciamento, e la @def:mint-winding-number ne è il valore modulo $2$.
:::

::: pitfall pit:oint-linking (Una curva che attraversa l'altra)
Due curve in $\mathbb{R}^3$ devono restare disgiunte tra loro durante un movimento. Se un tratto di $L$ attraversa una volta $K$, allora $\operatorname{lk}(K, L)$ varia di $1$ o $-1$. Infatti $L$ guadagna o perde un'intersezione con un disco di bordo $K$. Per due curve l'ordine di $K$ e $L$ non conta. In altre dimensioni può contare, per il segno nell'@eq:oint-linking-swap, come per $S \cdot Z$ e $Z \cdot S$ nella @prop:oint-symmetry.
:::

Se due curve si possono separare, allora il loro numero di allacciamento è $0$. Il viceversa è falso, e la Sezione 4.9 mostra un esempio. Il Capitolo 8 usa numeri di allacciamento di dimensione superiore: l'invariante di Hopf di G5 è il numero di allacciamento di due controimmagini.

::: check chk:oint-linking
1. Siano $K$ e $L$ due circonferenze disgiunte in un piano. Quanto vale $\operatorname{lk}(K, L)$?
2. In quali dimensioni $k = l$ conta l'ordine di $K$ e $L$?
3. Sia $K$ la circonferenza $x^2 + y^2 = 1$, $z = 0$. Una curva $L$ percorre $3$ volte verso l'alto lungo l'asse $z$ e si chiude in lontananza. Quanto valgono $\operatorname{lk}(K, L)$ e $\operatorname{lk}(-K, L)$?
:::
