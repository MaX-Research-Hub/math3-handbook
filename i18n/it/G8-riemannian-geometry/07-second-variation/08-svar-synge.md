---
title: Curvatura sezionale positiva
source: content/G8-riemannian-geometry/07-second-variation/08-svar-synge.md
source_hash: "5d508577"
translator: agent
reviewed_by: ""
---

Nel @thm:svar-bonnet-myers la spinta deve essere $0$ agli estremi, e questo ha un costo. Su una geodetica chiusa un campo parallelo non costa nulla.

## Il teorema di Synge

::: lemma lem:svar-synge (Geodetiche chiuse)
Sia $M$ a curvatura sezionale positiva e sia $\gamma \colon [0, L] \to M$ una geodetica chiusa di velocità unitaria, $\gamma'(L) = \gamma'(0)$. Sia $E$ un campo unitario parallelo lungo $\gamma$ con $E \perp \gamma'$ e $E(L) = E(0)$. Allora per $s \ne 0$ sufficientemente piccolo i lacci $c_s(t) = \exp(sE(t))$ sono più corti di $\gamma$. Sono liberamente omotopi a $\gamma$.
:::

::: proof
L'applicazione $f(s, t) = \exp(sE(t))$ è un'omotopia di lacci. Le curve $s \mapsto f(s, t)$ sono geodetiche, quindi $Z = 0$. Poiché $E' = 0$, la derivata prima della lunghezza $L(c_s)$ in $s = 0$ è $0$. Per l'@eq:svar-length
$$ \frac{d^2}{ds^2} L(c_s) \Big|_{s=0} = I(E, E) = -\int_0^L K(E, \gamma') \, dt < 0 . $$ {#eq:svar-synge}
Quindi $L(c_s) < L$ per $s \ne 0$ sufficientemente piccolo.
:::

La @fig:svar-synge mostra questi lacci su uno sferoide.

::: figure fig:svar-synge {fig=g8-svar-synge width=1.0}
(a) L'equatore dello sferoide con semiassi $1$, $1$, $0.6$ e i lacci $\exp(sE)$ per $s = \pm 0.2$ e $\pm 0.4$, dove $E$ punta a nord. (b) La lunghezza dei lacci. È $6.283$ per $s = 0$, $5.957$ per $s = 0.2$ e $5.153$ per $s = 0.4$. La parabola tratteggiata ha derivata seconda $-2\pi K = -17.45$, con $K = \frac{1}{0.36}$ sull'equatore.
:::

::: theorem thm:svar-synge (Synge)
Sia $M$ una varietà riemanniana compatta e connessa di dimensione $n$ con curvatura sezionale positiva.

1. Se $n$ è pari e $M$ è orientabile, allora $M$ è semplicemente connessa.
2. Se $n$ è dispari, allora $M$ è orientabile.
:::

Questo è il **teorema di Synge**.

::: proof
*Idea: se l'affermazione fosse falsa, ci sarebbe una classe di lacci con un laccio minimo. La parità di $n$ dà un campo parallelo che si chiude, quindi il laccio non è minimo.*

*Trasporto e orientamento.* Lungo un laccio $c$, il trasporto parallelo è un'applicazione ortogonale di $T_{c(0)}M$. Diciamo che $c$ inverte l'orientamento se il suo determinante è $-1$. Un orientamento trasportato lungo $c$ è un sollevamento di $c$ al rivestimento doppio delle orientamento (@prop:stk-double-cover), e $c$ inverte l'orientamento esattamente quando questo sollevamento non si chiude. Per il sollevamento delle omotopie, questo dipende solo dalla classe di omotopia libera di $c$. Se nessun laccio inverte l'orientamento, il trasporto da un punto dà un orientamento di $M$.

*La classe.* Supponi che il teorema sia falso. Nel caso 1 esiste un laccio non liberamente omotopo a un laccio costante. Nel caso 2 esiste un laccio che inverte l'orientamento, quindi nemmeno questo è liberamente omotopo a un laccio costante. Sia $\mathcal{C}$ la sua classe. Per il @thm:hori-closed-geodesic $\mathcal{C}$ contiene un laccio minimo $\gamma$, che è una geodetica chiusa. Le diamo velocità unitaria.

*Il vettore fisso.* Sia $P$ il trasporto parallelo lungo $\gamma$. Fissa $\gamma'(0)$. Sia $Q$ la sua restrizione a $\gamma'(0)^\perp$, che ha dimensione $n - 1$. Nel caso 1 $\det P = 1$, e nel caso 2 $\det P = -1$. Quindi in tutti e due i casi
$$ \det Q = \det P = (-1)^n . $$ {#eq:svar-parity}
Supponi che $1$ non sia un autovalore dell'applicazione ortogonale $Q$. Allora i suoi autovalori sono $-1$ e coppie $e^{\pm i\theta}$ con prodotto $1$. Quindi il numero di autovalori $-1$ ha la parità di $n - 1$, e $\det Q = (-1)^{n-1}$, in contraddizione con l'@eq:svar-parity. Quindi esiste un versore $e \perp \gamma'(0)$ con $Qe = e$. Il campo parallelo $E$ con $E(0) = e$ si chiude. Per il @lem:svar-synge esiste un laccio più corto in $\mathcal{C}$. Questa è una contraddizione.
:::

::: corollary cor:svar-even (Dimensione pari)
Sia $M$ compatta e connessa con curvatura sezionale positiva e sia $n$ pari. Allora $\pi_1(M)$ è banale o ha due elementi.
:::

::: proof
Se $M$ è orientabile, è semplicemente connessa per il @thm:svar-synge. Se non lo è, il suo rivestimento doppio degli orientamenti $\tilde{M} \to M$ è connesso, compatto e orientabile, e ha $K > 0$ nella metrica della @prop:rmet-covering-metric. Per il @thm:svar-synge $\tilde{M}$ è semplicemente connessa. Il rivestimento ha due fogli, quindi $\pi_1(M)$ ha due elementi (@thm:covr-deck-group).
:::

::: example ex:svar-projective-product (Spazi proiettivi e loro prodotti)
Per $n$ pari lo spazio $\mathbb{R}P^n$ ha un gruppo con due elementi e non è orientabile. Per $n$ dispari è orientabile (@prop:stk-projective), come richiede la parte 2. La parte 1 richiede dimensione pari: $\mathbb{R}P^3$ ha $K = 1$, è orientabile e non è semplicemente connesso.

La varietà $\mathbb{R}P^2 \times \mathbb{R}P^2$ ha un gruppo fondamentale con quattro elementi (@cor:covr-rpn, @prop:fgrp-product). Quindi per il @cor:svar-even non ha una metrica con curvatura sezionale positiva, benché la metrica prodotto abbia $\operatorname{Ric} > 0$. Su $S^2 \times S^2$ il teorema di Synge non dice niente. Hopf si chiese se questa varietà ha una metrica con curvatura sezionale positiva. La questione è ancora aperta [@ziller2014].
:::

## Il teorema di Frankel

Due circonferenze massime su $S^2$ si incontrano sempre. Questo ha una forma generale.

::: theorem thm:svar-frankel (Frankel)
Sia $M$ una varietà riemanniana completa, connessa, di dimensione $n$ con curvatura sezionale positiva. Siano $A, B \subseteq M$ [[totally-geodesic-submanifold|sottovarietà totalmente geodetiche]] regolari e compatte, non vuote, con $\dim A + \dim B \ge n$. Allora $A \cap B \ne \emptyset$.
:::

Questo è il **teorema di Frankel**.

::: proof
Supponi che $A \cap B = \emptyset$. Gli insiemi compatti $A$ e $B$ hanno una distanza $\ell > 0$, ed esistono $p \in A$ e $q \in B$ con $d(p, q) = \ell$. Per il @thm:hori-hopf-rinow esiste una geodetica minima $\gamma \colon [0, \ell] \to M$ di velocità unitaria da $p$ a $q$. Nessuna curva da $A$ a $B$ è più corta, quindi $\gamma$ è ortogonale ad $A$ e $B$ (@cor:rgeo-perpendicular).

Sia $P \colon T_pM \to T_qM$ il trasporto parallelo lungo $\gamma$. Sia $P(T_pA)$ sia $T_qB$ sono contenuti in $\gamma'(\ell)^\perp$, che ha dimensione $n - 1$. La somma delle loro dimensioni è almeno $n$. Quindi esiste un versore comune. Questo significa che esiste un campo unitario parallelo $E \perp \gamma'$ lungo $\gamma$ con $E(0) \in T_pA$ e $E(\ell) \in T_qB$.

Sia $c_s(t) = \exp(sE(t))$. Poiché $A$ e $B$ sono totalmente geodetiche, $c_s(0) \in A$ e $c_s(\ell) \in B$ per $s$ sufficientemente piccolo. Le curve $s \mapsto c_s(t)$ sono geodetiche, quindi $Z = 0$. La variazione prima è $0$, poiché $E \perp \gamma'$. Per l'@eq:svar-length la seconda è $-\int_0^\ell K(E, \gamma') \, dt < 0$. Quindi $c_s$ è più corta di $\ell$ per $s \ne 0$ abbastanza piccolo, e questa è una contraddizione.
:::

::: example ex:svar-frankel (Sottospazi proiettivi)
In $\mathbb{C}P^n$ i sottospazi $\mathbb{C}P^a$ e $\mathbb{C}P^b$ sono componenti connesse di insiemi di punti fissi di isometrie, quindi sono totalmente geodetici (@prop:rgeo-fixed-set). Si incontrano se $a + b \ge n$, come mostra anche l'algebra lineare. In $S^2 \times S^2$ con la metrica prodotto $S^2 \times \{x\}$ e $S^2 \times \{y\}$ sono disgiunti per $x \ne y$, e le loro dimensioni sommano a $4$. Lì $K$ ha degli zeri. Quindi in una metrica con $K > 0$ su $S^2 \times S^2$ queste due sfere non possono essere tutte e due totalmente geodetiche.
:::

::: check chk:svar-synge
1. Dove fallisce la dimostrazione del @lem:svar-synge per una geodetica chiusa di un toro piatto?
2. Qual è l'applicazione $Q$ per una circonferenza massima di $S^n$, e per la geodetica chiusa minima di $\mathbb{R}P^n$?
3. Una varietà compatta $M$ di dimensione $4$ con $K > 0$ può contenere due superfici totalmente geodetiche disgiunte?
:::
