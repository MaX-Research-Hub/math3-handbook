---
title: Zeri di un campo vettoriale
source: content/G9-differential-topology/04-oriented-intersection/05-oint-index.md
source_hash: "b78ac7ef"
translator: agent
reviewed_by: ""
---

Un campo vettoriale su una varietà è un'applicazione verso uno spazio che varia da punto a punto. Nelle vicinanze di uno zero si usa una carta, e il campo diventa un'applicazione verso $\mathbb{R}^m$. La sua direzione su una sfera piccola ha un grado.

## L'indice

::: definition def:oint-index (Indice di uno zero) {lean="none: Mathlib has no degree of maps between spheres of higher dimension"}
Sia $V$ un campo vettoriale continuo su una varietà $M$ di dimensione $m \geq 1$. Sia $p \in M \setminus \partial M$ uno zero isolato di $V$. In una carta in $p$ il campo è un'applicazione $v$ da un sottoinsieme aperto di $\mathbb{R}^m$ in $\mathbb{R}^m$. Sia $B$ una palla chiusa attorno all'immagine di $p$ in cui $v$ non ha altri zeri. L'**indice di uno zero isolato**, qui di $p$, è
$$ \operatorname{ind}_p(V) = \deg \Bigl( \frac{v}{|v|} \colon \partial B \to S^{m-1} \Bigr) . $$ {#eq:oint-index}
Uno zero è *non degenere* se $V$ è liscio vicino a $p$ e la derivata $dv$ nel punto è invertibile. Su una varietà di dimensione $0$ ogni punto è uno zero, e ha indice $1$.
:::

Il raggio non conta, per la parte 1 del @lem:oint-direction. Per $m = 1$ la sfera $S^0$ è fatta di due punti. L'indice è $1$ se $v$ passa da negativo a positivo, $-1$ se passa da positivo a negativo, e $0$ se non cambia segno. Non serve un'orientazione di $M$. Se si riflette la carta, allora sia la sfera $\partial B$ sia il codominio $S^{m-1}$ vengono riflessi, e il grado resta invariante. Ma un cambio di carte non è per forza lineare, quindi serve una dimostrazione.

::: lemma lem:oint-index-diffeo (L'indice non dipende dalla carta) {lean="none: Mathlib has no degree of maps between spheres of higher dimension"}
Sia $p$ uno zero isolato di un campo continuo $V$ su un aperto $U \subseteq \mathbb{R}^m$, $m \geq 1$.

1. Se $p$ è non degenere, allora $\operatorname{ind}_p(V)$ è il segno di $\det dV_p$.
2. Sia $\phi \colon U \to U'$ un diffeomorfismo verso un aperto di $\mathbb{R}^m$, e sia $\phi_*V$ il campo con $(\phi_*V)(\phi(x)) = d\phi_x(V(x))$. Allora $\operatorname{ind}_{\phi(p)}(\phi_*V) = \operatorname{ind}_p(V)$, anche se $\phi$ inverte l'orientazione.
:::

::: proof
La parte 1 è la parte 2 del @lem:oint-direction. Per la parte 2 supponi dapprima che $p$ sia non degenere. Deriviamo $(\phi_*V) \circ \phi = d\phi(V)$ in $p$. Il termine con le derivate seconde di $\phi$ contiene il fattore $V(p) = \mathbf{0}$. Quindi
$$ d(\phi_*V)_{\phi(p)} = d\phi_p \circ dV_p \circ d\phi_p^{-1} . $$ {#eq:oint-conjugate}
Le due derivate hanno lo stesso determinante, e la parte 1 dà la tesi.

In generale sia $B \subset U$ una palla chiusa attorno a $p$ senza altri zeri, e sia $\delta > 0$ il minimo di $|V|$ su $\partial B$. Scegli una funzione liscia $G$ vicino a $B$ con $|G - V| < \delta$ su $B$ che ha $\mathbf{0}$ come valore regolare: approssima $V$ e sottrai un piccolo valore regolare (@thm:pou-sard). Siano $p_1, \dots, p_r$ gli zeri di $G$ in $B$. Sono interni e non degeneri. I campi $(1 - t)V + tG$ non hanno zeri su $\partial B$. Quindi per il @lem:oint-direction
$$ \operatorname{ind}_p(V) = \sum_i \operatorname{sign} \det dG_{p_i} . $$ {#eq:oint-split}
Ora trasportiamo tutto in $U'$. L'insieme $\phi(B)$ è una varietà compatta con bordo in $\mathbb{R}^m$. I campi $\phi_*((1 - t)V + tG)$ non hanno zeri su $\partial \phi(B)$. Per la parte 1 del @lem:oint-direction la direzione di $\phi_*V$ su $\partial \phi(B)$ ha grado $\operatorname{ind}_{\phi(p)}(\phi_*V)$. Per l'omotopia e la parte 2 di quel lemma questo grado è la somma dei segni di $\det d(\phi_*G)$ nei punti $\phi(p_i)$. Per l'@eq:oint-conjugate è la somma dell'@eq:oint-split.
:::

::: example ex:oint-powers (Campi nel piano)
Su $\mathbb{C} = \mathbb{R}^2$ sia $k \geq 1$. Il campo $z^k$ è $e^{iks}$ nel punto $e^{is}$ della circonferenza unitaria, quindi ha indice $k$ in $0$. Il campo coniugato $\bar{z}^k$ ha indice $-k$. Il campo $(x^2, y)$ ha uno zero isolato in $\mathbf{0}$. Non ha mai direzione $(-1, 0)$, quindi il suo indice è $0$. La @fig:oint-indices mostra sei di questi campi. Per leggere l'indice da un disegno, segui la freccia mentre il punto percorre una volta la circonferenza.
:::

::: figure fig:oint-indices {fig=g9-oint-indices width=0.95}
Sei campi con uno zero isolato al centro e con indici da $-2$ a $3$. La freccia ruota tante volte in senso antiorario quante indica l'indice, mentre il suo piede percorre una volta la circonferenza in senso antiorario.
:::

::: example ex:oint-height (Campi di altezza)
Sia $f$ una funzione liscia su una varietà riemanniana, e $p$ un punto critico con matrice hessiana invertibile $H$. Il gradiente è $v = g^{-1} \nabla f$ in coordinate, con la matrice definita positiva $g$ della metrica. Quindi $dv_p = g^{-1}H$, e l'indice è il segno di $\det H$. È $(-1)^\lambda$ dove $\lambda$ è il numero di autovalori negativi.

*La sfera.* L'altezza su $S^2$ ha un massimo con $\lambda = 2$ e un minimo con $\lambda = 0$. Gli indici sono $1$ e $1$, con somma $2$.

*Il toro.* Il toro posto in piedi ha altezza $f(s, t) = (2 + \cos t) \cos s$. I punti critici sono $s, t \in \{0, \pi\}$. Lì la matrice hessiana è diagonale con elementi $-(2 + \cos t)\cos s$ e $-\cos t \cos s$. Il suo determinante è $(2 + \cos t) \cos t$, che vale $3$ per $t = 0$ e $-1$ per $t = \pi$. Quindi il vertice superiore e quello inferiore hanno indice $1$, e i due punti di sella hanno indice $-1$. La somma è $0$.
:::

## La somma degli indici

Uno zero degenere può spezzarsi. Il campo $(x^2 - \varepsilon, y)$ ha due zeri con indici $1$ e $-1$ per $\varepsilon > 0$, e nessuno per $\varepsilon < 0$. La somma è sempre l'indice $0$ di $(x^2, y)$. Il teorema seguente è la forma generale di ciò. Consente varietà non orientabili.

::: theorem thm:oint-index-sum (La somma degli indici) {lean="none: Mathlib has no index of a zero of a vector field"}
Sia $M$ una varietà compatta con o senza bordo. Siano $V_0$ e $V_1$ campi vettoriali continui su $M$ con $V_0 = V_1$ su $\partial M$. Supponi che non abbiano zeri su $\partial M$ e che abbiano un numero finito di zeri in $M$. Allora
$$ \sum_{p} \operatorname{ind}_p(V_0) = \sum_{p} \operatorname{ind}_p(V_1) . $$ {#eq:oint-index-sum}
:::

Per $m = 0$ tutte e due le somme sono il numero di punti. Sia $m \geq 1$, e fissa una norma sugli spazi $T_xM$ da una metrica riemanniana.

::: proof (Passo 1. Campi lisci con zeri non degeneri)
Sia $V_t = (1 - t)V_0 + tV_1$. L'insieme degli zeri di $V_t$ per tutti i $t \in [0, 1]$ è compatto in $M \times [0, 1]$, e non incontra $\partial M \times [0, 1]$. Quindi esiste un compatto $K \subset M \setminus \partial M$ il cui interno contiene tutti questi zeri e anche palle chiuse disgiunte $B_i$ attorno agli zeri di $V_0$, e analogamente per $V_1$. Sia $\delta > 0$ minore di $|V_t|$ all'esterno dell'interno di $K$, minore di $|V_0|$ all'esterno degli interni delle sue palle, e minore di $|V_1|$ all'esterno degli interni delle sue palle.

Approssima $V_0$ in carte e incolla i pezzi con una partizione dell'unità. Si ottiene un campo liscio $W$ con $|W - V_0| < \delta/2$. In una carta attorno a $B_i$ sia $c$ un piccolo valore regolare di $W$, e sia $\beta$ una funzione di taglio che vale $1$ vicino a $B_i$ e $0$ all'esterno di una palla leggermente più grande. Sostituisci $W$ con $W - \beta c$ lì, per ogni $i$. Se i valori $c$ sono piccoli, il nuovo campo $W_0$ soddisfa $|W_0 - V_0| < \delta$. I suoi zeri stanno dentro le palle $B_i$, e sono non degeneri. Per l'omotopia $(1 - t)V_0 + tW_0$ su $\partial B_i$ e per il @lem:oint-direction, gli indici di $W_0$ nelle $B_i$ hanno somma $\operatorname{ind}(V_0)$ al centro. Allo stesso modo ottieni $W_1$ da $V_1$. All'esterno dell'interno di $K$ il campo $W_t = (1 - t)W_0 + tW_1$ differisce da $V_t$ di meno di $\delta$, quindi non ha zeri lì.
:::

::: proof (Passo 2. Gli zeri di un'omotopia formano una curva)
Sia $U = M \setminus \partial M$ e $X = U \times [0, 1]$. Per un ricoprimento finito di $K$ per carte esistono campi lisci $w_1, \dots, w_r$ con supporto compatto in $U$ che generano $T_xM$ in ogni $x \in K$. Per $s$ in una piccola palla $S \subset \mathbb{R}^r$ attorno a $\mathbf{0}$ sia
$$ F(x, t, s) = W_t(x) + t(1 - t) \sum_i s_i w_i(x) \in T_xM . $$ {#eq:oint-field-family}
Per $S$ piccola gli zeri di $F$ hanno $x \in K$. Uno zero di un campo è un punto in cui il campo, come applicazione verso $TU$, incontra la sezione nulla. È non degenere esattamente quando il campo è trasversale alla sezione nulla in quel punto. Quindi $F$ è trasversale alla sezione nulla per $t = 0$ e per $t = 1$. Per $0 < t < 1$ è anch'essa trasversale, poiché le derivate nelle direzioni $s_i$ generano $T_xM$. Per il @thm:trnv-parametric esiste un $s$ tale che $F_s = F(\cdot, \cdot, s) \colon X \to TU$ è trasversale alla sezione nulla, su $X$ e su $\partial X$. Per il @thm:trnv-preimage-boundary il suo insieme degli zeri $L$ è una varietà di dimensione $1$ con $\partial L = L \cap \partial X$. È un sottoinsieme chiuso di $K \times [0, 1]$, quindi è compatto.
:::

::: proof (Passo 3. Segni senza un'orientazione di $M$)
Sia $q = (x, t) \in L$. In una carta la derivata di $F_s$ in $q$ è un'applicazione $D$ da $T_xM \oplus \mathbb{R} \partial_t$ su $T_xM$ con nucleo $T_qL$. Non dipende dalla carta poiché $F_s(q) = \mathbf{0}$. Scegli un'orientazione di $T_xM$. Come nella @def:oint-preimage-orientation, $D$ orienta ogni complemento $H$ di $T_qL$, e orientiamo $T_qL$ con $H \oplus T_qL = T_xM \oplus \mathbb{R}\partial_t$. L'altra orientazione di $T_xM$ cambia l'orientazione di $H$ e quella della somma, per cui quella di $T_qL$ resta invariata. Questo è il motivo per cui $M$ non deve essere orientabile. Quindi $L$ è una varietà compatta orientata di dimensione $1$.

In un estremo $q$ di $L$ sia $A$ la derivata di $W_1$ o $W_0$ in $x$, e sia $e$ un vettore positivo di $T_qL$. Possiamo prendere $H = T_xM$ con $D|_H = A$. Quindi $H$ ha l'orientazione di $T_xM$ esattamente se $\det A > 0$, e $dt(e)$ ha il segno di $\det A$, cioè l'indice di $x$. Per $t = 1$ il vettore $\partial_t$ punta fuori da $X$, e per $t = 0$ dentro $X$. Quindi $q$ ha segno $\operatorname{ind}_x(W_1)$ o $-\operatorname{ind}_x(W_0)$ come punto di $\partial L$. Per l'@eq:oint-sum-zero le due somme degli indici sono uguali, e il Passo 1 dà la tesi per $V_0$ e $V_1$.
:::

Se $M$ non ha bordo, la somma è la stessa per tutti i campi con un numero finito di zeri. È un numero che sta in $M$. Gli esempi suggeriscono quale sia: $2$ per la sfera e $0$ per il toro. Se $M$ è un dominio compatto in $\mathbb{R}^m$, allora per il @lem:oint-direction la somma è il grado di $V/|V|$ su $\partial M$.

::: check chk:oint-index
1. Qual è l'indice dello zero di $-V$ se $V$ ha indice $i$ su una varietà di dimensione $m$?
2. Un campo sul disco chiuso coincide con $z^3$ sulla circonferenza unitaria e ha solo zeri non degeneri. Qual è il numero minimo possibile di zeri? Fai un esempio.
3. Il campo $z^2$ su $\mathbb{C}$ si esprime nella coordinata $w = 1/z$ vicino a $z = \infty$. Che campo si ottiene, e ha uno zero in $w = 0$? Qui un campo $a(z)\partial_z$ diventa $-w^2 a(1/w) \partial_w$.
:::
