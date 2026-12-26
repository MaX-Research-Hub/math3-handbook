---
title: Equazioni di trasporto e metodo delle caratteristiche
source: content/N9-partial-differential-equations/02-transport-characteristics/index.md
source_hash: "cdc97762"
translator: agent
reviewed_by: ""
---

Una fabbrica emette un soffio di fumo e un vento costante di 3 m/s lo trasporta lungo una strada rettilinea. Una stazione situata 900 m più avanti lungo la strada misura la concentrazione del fumo. Misura adesso ciò che la fabbrica ha emesso 300 secondi fa. La concentrazione $u(x, t)$ dipende da due variabili e soddisfa un'equazione alle derivate parziali, $u_t + 3u_x = 0$. Ma un osservatore che si muove con il vento non vede alcuna variazione. La @fig:pfo-opening mostra entrambi i punti di vista.

::: figure fig:pfo-opening {fig=n9-pfo-opening width=0.95}
(a) Un profilo $g$ si muove verso destra con velocità $b = 1$ e mantiene la sua forma; gli istanti sono $0$, $1$ e $2$. (b) Il piano $(x, t)$. La soluzione $u(x, t) = g(x - bt)$ è costante lungo ogni retta $x = \xi + bt$, e la retta spessa trasporta il picco.
:::

In questo capitolo risolviamo equazioni del primo ordine in questo modo. Un'equazione di questo tipo prescrive la derivata di $u$ lungo una famiglia di curve, e su ogni curva si riduce a un'equazione differenziale ordinaria. N4 garantisce l'esistenza delle curve e la loro dipendenza liscia dal punto iniziale.

Ora supponi che la velocità dipenda da $u$ stessa: i valori grandi si muovono più velocemente dei valori piccoli. Le curve sono ancora rette, ma non sono più parallele e due di loro possono incontrarsi. Per il dato iniziale liscio $u(x, 0) = \frac{1}{1 + x^2}$ e per l'equazione $u_t + uu_x = 0$, una soluzione liscia esiste fino a $t = \frac{8}{3\sqrt3} = 1.5396$ e non oltre. Come si trova questo numero, e che cosa accade in quell'istante? Il teorema centrale del capitolo risponde a entrambe le domande.

## Obiettivi

Dopo questo capitolo potrai:

- risolvere $u_t + b \cdot \nabla u = f - cu$ con $b$ e $c$ costanti, e spiegare la formula seguendo un punto in movimento;
- risolvere un'equazione di trasporto con velocità variabile attraverso il flusso del campo di velocità;
- impostare il sistema caratteristico di un'equazione quasilineare e stabilire se i dati su una curva o su una superficie determinano una soluzione vicino a un punto;
- trovare l'istante in cui la soluzione di $u_t + a(u)u_x = 0$ si rompe, e dimostrare che nessuna soluzione $C^1$ sopravvive oltre;
- risolvere l'equazione di continuità con il determinante jacobiano di un flusso, e determinare il tasso di crescita di una popolazione per classi di età;
- dire in che senso $g(x - bt)$ risolve l'equazione di trasporto quando $g$ presenta salti;
- programmare lo schema upwind, dimostrare la sua stima d'errore e scegliere il passo di tempo.

## Prerequisiti

Dal Capitolo 1 ti servono i termini lineare e quasilineare (@def:pcl-order-linear) e la derivazione dell'equazione di trasporto a partire da una legge di conservazione (@sec:pcl-models).

Da N4 ti servono i flussi (@def:exu-flow, @thm:exu-flow), l'unicità per i problemi di Cauchy (@lem:exu-uniqueness) e la dipendenza liscia delle soluzioni dal dato iniziale (@cor:dep-ck). Serve inoltre la formula di Liouville (@thm:dep-liouville). Da N2 ti servono la regola della catena e il teorema della funzione inversa (@thm:inverse-function). La @sec:pfo-continuity usa il cambio di variabili di N6 (@thm:cvar-change-of-variables), e la @sec:pfo-generalized usa i [[mollifier|mollificatori]] (@prop:lsp-mollify). Si usano anche il teorema di Fubini, la convergenza dominata, la disuguaglianza di Grönwall e il @lem:li-differentiate-under.

I punti di $\mathbb{R}^n$ sono in corsivo semplice, come in tutti i volumi successivi, e $\nabla u$ è il gradiente solo nelle variabili spaziali $x$. Tutte le funzioni sono reali.

Diremo che $u$ è di classe $C^1$ su $\mathbb{R}^n \times [0, T)$ se tutte le sue derivate parziali prime esistono e sono continue lì, con la derivata in $t$ a destra in $t = 0$. Una funzione di questo tipo ha un prolungamento $C^1$ a $t < 0$, ponendo $u(x, -t) = 2u(x, 0) - u(x, t)$ per $0 < t < T$. Così la regola della catena vale fino a $t = 0$ incluso. Su $[0, \infty) \times [0, \infty)$ si intende lo stesso a entrambi i bordi.
