---
title: Rette reali e superfici speciali
source: content/G7-algebraic-varieties/11-cubic-surfaces/08-cubs-real.md
source_hash: "4f032f5b"
translator: agent
reviewed_by: ""
---

## Superfici sui numeri reali

Sia $F$ una forma di grado $3$ a coefficienti reali che è liscia su $\mathbb{C}$. La superficie ha $27$ rette complesse. Quante di queste hanno equazioni reali?

::: theorem thm:cubs-real (Rette reali) {lean="none: Mathlib has no real lines on real cubic surfaces with the topology of the space of these surfaces, so this count has no statement there"}
Una superficie cubica liscia a coefficienti reali ha $27$, $15$, $7$ oppure $3$ rette reali. Tutti e quattro i numeri si ottengono.
:::

Segre studiò queste superfici in dettaglio [@segre1942]. L'@exr:cubs-real-lines dà una dimostrazione che non esistono altri numeri. Mostriamo qui che i quattro numeri si ottengono. Prendi sei punti in posizione generale per le cubiche, in modo che $r$ coppie di questi siano scambiate dalla coniugazione complessa e gli altri $6 - 2r$ siano reali. Punti di questo tipo esistono, perché le condizioni di posizione generale escludono solo gli zeri di un numero finito di polinomi non nulli. Lo spazio $W$ delle cubiche per questi punti ammette una base a coefficienti reali. Quindi la superficie ha un'equazione reale. La coniugazione agisce sulla notazione di Schläfli come la permutazione dei sei punti. Le rette reali sono $6 - 2r$ rette $a_i$, altrettante $b_i$, e le $c_{ij}$ con due punti reali o con una coppia scambiata. In tutti i casi si ha
$$ 2(6 - 2r) + \binom{6 - 2r}{2} + r = 27, \ 15, \ 7, \ 3 \qquad \text{per } r = 0, 1, 2, 3 . $$ {#eq:cubs-real-count}

::: example ex:cubs-real-family (Una famiglia per i quattro numeri)
Per $\alpha, \gamma \ne 0$ reali considera la superficie
$$ \alpha(x^3 + y^3) + \gamma(z^3 + w^3) = (x + y + z + w)^3 . $$ {#eq:cubs-real-family}
contiene la retta $x + y = z + w = 0$. Un programma trova le altre rette con i cinque piani della @sec:cubs-planes. Le coppie $(\alpha, \gamma) = (1, 1)$, $(\frac{1}{2}, 3)$, $(2, 5)$, $(5, 5)$ danno $27$, $15$, $7$ e $3$ rette reali (@fig:cubs-real).
:::

::: figure fig:cubs-real {fig=g7-cubs-real width=0.85}
Quattro superfici cubiche reali della famiglia dell'@eq:cubs-real-family con tutte le loro rette reali: $27$, $15$, $7$ e $3$. Viene disegnata solo la parte contenuta in una palla.
:::

## La superficie di Clebsch

La superficie con $(\alpha, \gamma) = (1, 1)$ ha una forma più simmetrica con cinque coordinate.

::: definition def:cubs-clebsch (Superficie diagonale di Clebsch)
Sia $\operatorname{char} k \ne 3, 5$. La **superficie diagonale di Clebsch** è l'insieme dei punti $[x_0 : \dots : x_4] \in \mathbb{P}^4$ con
$$ x_0 + x_1 + x_2 + x_3 + x_4 = 0 , \qquad x_0^3 + x_1^3 + x_2^3 + x_3^3 + x_4^3 = 0 . $$ {#eq:cubs-clebsch}
:::

::: lean def:cubs-clebsch
:::

La prima equazione descrive un $\mathbb{P}^3$, quindi questa è una superficie cubica. È liscia: in un punto singolare le derivate $3x_i^2$ della seconda equazione sono tutte uguali, quindi $x_i = \pm 1$ a meno di scala. La somma di cinque segni è $\pm 1$, $\pm 3$ oppure $\pm 5$, e non è $0$ in $k$. In caratteristica $5$ il punto $[1 : 1 : 1 : 1 : 1]$ è singolare, e in caratteristica $3$ la seconda equazione è il cubo della prima.

::: proposition prop:cubs-clebsch (Le rette della superficie di Clebsch) {lean="none: the 27 lines of the Clebsch surface need the solution of the equations of a line in the surface, a computation that Mathlib does not give as a short proof"}
Sia $\rho \in k$ con $\rho^2 + \rho = 1$. Le $27$ rette della superficie diagonale di Clebsch sono

- le $15$ rette $x_i + x_j = x_k + x_l = x_m = 0$, dove $i, j, k, l, m$ sono i cinque indici in qualche ordine;
- le $12$ rette che si ottengono dalla retta con $x_{i - 1} + x_{i + 1} = \rho x_i$ per ogni $i$ (indici modulo $5$) con una permutazione delle coordinate.

Su $\mathbb{R}$ tutte le $27$ rette sono reali.
:::

::: proof
Su una retta del primo tipo le coordinate e i loro cubi si cancellano a coppie. Ci sono $5 \cdot 3 = 15$ rette di questo tipo. Sia $\zeta \ne 1$ una quinta radice di $1$. Allora $\zeta + \zeta^{-1}$ è una radice di $\rho^2 + \rho = 1$, e scegli $\zeta$ in modo che sia $\rho$. I punti con $x_i = s\zeta^i + t\zeta^{-i}$ formano una retta con $x_{i - 1} + x_{i + 1} = \rho x_i$. Vale $\sum_i \zeta^{ni} = 0$ se $5$ non divide $n$. La prima equazione lo richiede per $n = \pm 1$. I cubi $(s\zeta^i + t\zeta^{-i})^3$ contengono solo le potenze $\zeta^{\pm 3i}$ e $\zeta^{\pm i}$, quindi vale anche la seconda equazione.

Una permutazione mette i cinque indici su una circonferenza in un altro ordine. Ci sono $5!/10 = 12$ circonferenze di questo tipo a meno di rotazione e riflessione. Due coordinate qualsiasi non sono proporzionali su una retta così, quindi non è del primo tipo. La retta determina la circonferenza: i vicini di $i$ sono l'unica coppia $j, k$ con $x_j + x_k = \rho x_i$. Per gli altri due indici la somma è $-(1 + \rho)x_i$, e $-(1 + \rho) \ne \rho$ perché $\operatorname{char} k \ne 5$. Se solo $j$ è un vicino di $i$, allora $x_j + x_k = \rho x_i$ rende $x_k$ uguale alla coordinata dell'altro vicino, ma due coordinate qualsiasi non sono proporzionali. Quindi si hanno $15 + 12 = 27$ rette. La radice $\rho = (-1 + \sqrt{5})/2$ è reale.
:::

## Punti di Eckardt

::: proposition prop:cubs-eckardt (Punti di Eckardt delle due superfici) {lean="none: the Eckardt points of the Fermat and the Clebsch surfaces need all lines of these surfaces, a computation that Mathlib does not give as a short proof"}
La superficie di Fermat ha $18$ punti di Eckardt se $\operatorname{char} k \ne 2, 3$, e $45$ se $\operatorname{char} k = 2$. La superficie diagonale di Clebsch ne ha $10$ se $\operatorname{char} k \ne 2, 3, 5$: i punti con coordinate $1, -1, 0, 0, 0$ in qualche ordine.
:::

::: proof
*Fermat.* Le permutazioni delle coordinate e le moltiplicazioni delle coordinate per le radici cubiche di $1$ portano ogni retta in ogni altra delle $27$ (@exr:cubs-fermat-group). Quindi basta considerare la retta $l$ dell'@ex:cubs-fermat-planes. Per l'@eq:cubs-fermat-conic la conica residua incontra $l$ dove $\lambda x^2 + \mu z^2 = 0$. Le tre rette di un piano tritangente passano per un punto esattamente quando questo è un solo punto. Se $\operatorname{char} k \ne 2$, questo vale solo per $\lambda = 0$ e $\mu = 0$. Allora $l$ contiene due punti di Eckardt e il loro numero è $27 \cdot 2/3 = 18$. In caratteristica $2$ si ha un solo punto in ognuno dei cinque piani. Questi cinque punti di $l$ sono distinti e il numero è $27 \cdot 5/3 = 45$.

*Clebsch.* Sia $l$ la retta $u = v = 0$ con $u = x_0 + x_1$ e $v = x_2 + x_3$. Allora $x_4 = -u - v$, e la somma dei cubi è
$$ u(u^2 - 3x_0x_1) + v(v^2 - 3x_2x_3) - (u + v)^3 . $$
Su $l$ si ha $x_1 = -x_0$ e $x_3 = -x_2$. Quindi come prima la conica residua del piano $\mu u = \lambda v$ incontra $l$ dove $\lambda x_0^2 + \mu x_2^2 = 0$. Quindi $l$ contiene esattamente due punti di Eckardt, con $x_0 = 0$ e con $x_2 = 0$. Sono nell'elenco. Lo stesso vale per tutte le $15$ rette del primo tipo.

Resta da vedere che ogni piano tritangente contiene una retta del primo tipo. I piani $u = 0$, $v = 0$ e $x_4 = 0$ per $l$ contengono, oltre a $l$, sei rette del primo tipo. Le altre otto rette del primo tipo non incontrano $l$, poiché un punto comune avrebbe solo coordinate nulle. Quindi tre piani per $l$ contengono tre rette del primo tipo, e due piani ne contengono una. Questo dà $15 \cdot 3/3 + 15 \cdot 2 = 45$ piani. Per la @prop:cubs-numbers questi sono tutti.
:::

## Una superficie singolare

::: example ex:cubs-cayley (La superficie di Cayley)
Considera la superficie
$$ xyz + xyw + xzw + yzw = 0 $$ {#eq:cubs-cayley}
in qualsiasi caratteristica. In un punto singolare le quattro derivate $yz + yw + zw$, e così via, sono uguali a $0$. Se nessuna coordinata è $0$, sia $e$ la somma dei quattro numeri $1/x$, $1/y$, $1/z$, $1/w$. L'equazione dice che $e = 0$, mentre la prima derivata dice che $e - 1/x = 0$. Questa è una contraddizione. Se $x = 0$, allora le altre tre derivate danno $zw = yw = yz = 0$, quindi altre due coordinate sono $0$. Quindi i punti singolari sono i quattro punti coordinati. Intorno a $[0 : 0 : 0 : 1]$ l'equazione è $xy + xz + yz + xyz = 0$ e per il @lem:cubs-conic la sua parte quadratica non è un prodotto. Quindi lì la superficie somiglia a un cono su una conica liscia. Le sei rette per due dei punti stanno sulla superficie, insieme alla retta $x + y = z + w = 0$ e alle due rette degli altri accoppiamenti. Non ci sono altre rette (@exr:cubs-cayley-lines), quindi sono $9$ e non $27$ (@fig:cubs-cayley).
:::

::: figure fig:cubs-cayley {fig=g7-cubs-cayley width=0.72}
La superficie di Cayley con i suoi quattro punti singolari e le sue nove rette. Sei rette sono gli spigoli del tetraedro con questi punti come vertici. Le altre tre stanno su un piano.
:::

::: check chk:cubs-real
1. Quali delle rette della @prop:cubs-clebsch hanno equazioni a coefficienti razionali?
2. Quanti punti di Eckardt della superficie di Fermat hanno coordinate reali?
3. Su quale piano stanno le tre rette della superficie di Cayley che non sono spigoli del tetraedro?
:::
