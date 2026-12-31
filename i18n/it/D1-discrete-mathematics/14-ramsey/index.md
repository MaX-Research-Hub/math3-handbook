---
title: Un po' di teoria di Ramsey
source: content/D1-discrete-mathematics/14-ramsey/index.md
source_hash: "b22896b9"
translator: agent
reviewed_by: ""
---

Sei persone si incontrano a una festa. Due qualsiasi di loro o si conoscono già oppure no. Allora tre di loro si conoscono tutte a vicenda, oppure tre di loro non si conoscono affatto. Con cinque persone questo può non accadere. L'enunciato vale per ogni festa di sei persone, chiunque siano e chiunque conosca chi. La @fig:k6-coloring mostra il motivo in un'immagine: le persone sono i vertici di un grafo completo, e ogni arco prende uno di due colori.

::: figure fig:k6-coloring {fig=d1-k6-coloring width=0.9}
Il problema della festa. (a) Una colorazione degli archi di $K_6$ in rosso e blu. In tutte le immagini di questo capitolo, gli archi rossi sono continui e quelli blu sono tratteggiati. (b) La dimostrazione nel vertice $v$: tre dei suoi cinque archi hanno lo stesso colore, qui rosso, verso $a$, $b$ e $c$. Il triangolo $abc$ non ha archi rossi, quindi è un triangolo blu. Un suo arco rosso darebbe un triangolo rosso con $v$.
:::

Questo è il primo caso di un teorema di F. P. Ramsey del 1930. In una struttura abbastanza grande, il disordine completo è impossibile: una sua parte è regolare. Le dimostrazioni in questo capitolo usano sempre lo stesso strumento, il principio dei cassetti del Capitolo 4. Un vertice ha molti archi, quindi molti di loro hanno lo stesso colore, e noi guardiamo dentro l'insieme dei loro estremi.

La Sezione 1 risolve il problema della festa. La Sezione 2 definisce il numero di Ramsey $R(s, t)$, il numero minimo di invitati per cui ci sono sempre $s$ persone tutte amiche fra loro o $t$ persone tutte sconosciute fra loro. Dimostra che questi numeri esistono e che $R(s, t) \le \binom{s + t - 2}{s - 1}$. La Sezione 3 ammette più di due colori. La Sezione 4 dimostra una stima dal basso di P. Erdős: $R(k, k) > 2^{k/2}$. La sua dimostrazione conta le colorazioni e mostra che la maggior parte è buona, senza descriverne nemmeno una. La Sezione 5 applica la teoria ai numeri: se coloriamo i numeri interi $1, \dots, N$ con pochi colori e $N$ è grande, allora qualche $x$, $y$ e $x + y$ hanno lo stesso colore. La Sezione 6 colora le coppie di un insieme infinito e trova un insieme infinito con tutte le sue coppie dello stesso colore.

I numeri di Ramsey esatti sono difficili da calcolare. Nessuno conosce $R(5, 5)$: si trova tra 43 e 46. Le stime di questo capitolo sono semplici, e la distanza tra loro è ampia. Lo studio di questa distanza è una parte importante della combinatoria moderna.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che ogni colorazione degli archi di $K_6$ con due colori ha un triangolo di un solo colore, e dare una colorazione di $K_5$ che non ne ha;
- esporre la definizione dei numeri di Ramsey $R(s, t)$, dimostrare che esistono e stimarli dall'alto con $R(s, t) \le R(s - 1, t) + R(s, t - 1)$ e con coefficienti binomiali;
- estendere il ragionamento a più colori e stimare $R(3, 3, 3)$;
- dimostrare la stima dal basso di Erdős $R(k, k) > 2^{k/2}$ contando le colorazioni;
- dimostrare il teorema di Schur sull'equazione $x + y = z$ dal teorema di Ramsey;
- dimostrare il teorema di Ramsey infinito per le coppie, e metterlo in relazione con le successioni monotone;
- cercare colorazioni buone con un programma di backtracking.

## Prerequisiti

Ti servono il principio dei cassetti nella sua forma generale (@thm:pigeonhole-general) e nella sua forma infinita (@thm:pigeonhole-infinite) del Capitolo 4, e i [[binomial-coefficient|coefficienti binomiali]] con la regola di Tartaglia (@def:binomial-coefficient, @thm:choose-counts-subsets). Dal Capitolo 9 ti servono i [[simple-graph|grafi]], i [[complete-graph|grafi completi]] (@def:graph-complete-path-cycle) e i complementari (@def:complement-graph). Dal Capitolo 13 ti servono le [[clique|clique]] e gli [[independent-set|insiemi indipendenti]] (@def:col-clique-independent). La Sezione 4 usa la regola del prodotto (@thm:product-rule) e la stima $\binom{n}{k} \le n^k / k!$. La Sezione 6 usa le successioni monotone della @prop:pig-infinite-monotone come esempio.
