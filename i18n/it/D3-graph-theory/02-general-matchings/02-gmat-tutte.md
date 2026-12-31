---
title: Il teorema di Tutte
source: content/D3-graph-theory/02-general-matchings/02-gmat-tutte.md
source_hash: "6f9f3693"
translator: agent
reviewed_by: ""
---

D1 ha enunciato il teorema di Tutte e ha dimostrato che la sua condizione è necessaria. Qui dimostriamo che è anche sufficiente. La dimostrazione è quella di Lovász, nella forma che ne dà Diestel [@diestel2017, Sezione 2.2].

## La dimostrazione

::: theorem thm:gmat-tutte (Teorema di Tutte)
Un grafo $G$ ha un accoppiamento perfetto se e solo se $\operatorname{odd}(G - S) \le \lvert S \rvert$ per ogni insieme $S$ di vertici di $G$.
:::

::: lean thm:gmat-tutte
:::

La dimostrazione aggiunge archi a $G$ finché non appare un accoppiamento perfetto. Aggiungere archi non rovina la condizione. Sia $e$ un arco che unisce due componenti di $G - S$. Allora due componenti dispari ne formano una pari, una componente dispari e una pari ne formano una dispari, oppure due componenti pari ne formano una pari. Quindi $\operatorname{odd}(G + e - S) \le \operatorname{odd}(G - S)$ per ogni $S$.

::: proof
L'@eq:match-tutte-condition ha dato la necessità. Per il viceversa, supponi che $G$ soddisfi la condizione e che $G$ non abbia un accoppiamento perfetto. L'insieme $S = \emptyset$ dà $\operatorname{odd}(G) = 0$, quindi $n$ è pari. Aggiungi archi a $G$, uno alla volta, finché il grafo resta senza accoppiamento perfetto. Ottieni un grafo $G^*$ sui vertici di $G$ senza accoppiamento perfetto, a cui ogni nuovo arco ne darebbe uno. Per l'osservazione sopra, anche $G^*$ soddisfa la condizione. Sia $S$ l'insieme dei vertici di $G^*$ che sono adiacenti a tutti gli altri vertici.

Supponi prima che ogni componente di $G^* - S$ sia un grafo completo. Costruiamo un accoppiamento perfetto di $G^*$, una contraddizione. La condizione dà al più $\lvert S \rvert$ componenti dispari. Accoppia un vertice di ogni componente dispari a un vertice proprio di $S$; questo è possibile, poiché ogni vertice di $S$ è adiacente a tutti i vertici. Il resto di ogni componente ha un numero pari di vertici ed è completo, quindi ha un accoppiamento perfetto. I vertici di $S$ che restano liberi formano un grafo completo. Il loro numero $\lvert S \rvert - \operatorname{odd}(G^* - S)$ è pari per la @prop:gmat-deficiency-parity, quindi anche loro hanno un accoppiamento perfetto. La @fig:gmat-tutte-proof mostra questo caso.

::: figure fig:gmat-tutte-proof {fig=d3-gmat-tutte-proof width=0.6}
Il primo caso della dimostrazione. I cerchietti vuoti $s_1$ e $s_2$ formano $S$, e le componenti di $G^* - S$ sono complete. Gli archi spessi formano l'accoppiamento perfetto che la dimostrazione costruisce: $s_1$ prende $x$, $s_2$ prende $a$ dal triangolo, e il resto si accoppia all'interno delle componenti.
:::

Ora supponi che una componente $K$ di $G^* - S$ non sia completa. Allora $K$ ha due vertici a distanza 2, quindi esistono $a, b, c \in K$ tali che $ab$ e $bc$ sono archi e $ac$ non lo è. Poiché $b \notin S$, un certo vertice $d$ non è adiacente a $b$. I vertici $a$ e $c$ sono adiacenti a $b$, quindi $d \ne a, c$. Per la scelta di $G^*$, il grafo $G^* + ac$ ha un accoppiamento perfetto $M_1$, e $G^* + bd$ ha un accoppiamento perfetto $M_2$, con $ac \in M_1$ e $bd \in M_2$.

Parti da $d$ con il suo arco di $M_1$, poi prendi a turno gli archi di $M_2$ e di $M_1$, e fermati prima del primo arco che non sta in $G^*$. Ogni vertice ha un arco di $M_1$ e uno di $M_2$, quindi questa passeggiata segue un ciclo di $M_1 \cup M_2$, e non può tornare a $d$, poiché l'arco di $M_2$ in $d$ è $bd$. Quindi è un cammino $P$ di $G^*$, e l'arco dopo di esso è $ac$ oppure $bd$. Se è $bd$, allora $P$ termina in $b$ con un arco di $M_1$, e $C = P + bd$ è un ciclo. Se è $ac$, allora $P$ termina in un vertice $v \in \{a, c\}$ con un arco di $M_2$, e $C = P + vb + bd$ è un ciclo; qui $b \notin P$, poiché $bd$ è l'arco di $M_2$ in $b$.

In entrambi i casi $C$ è un ciclo i cui archi sono alternatamente in $M_2$ e fuori da $M_2$, e $bd$ è il suo unico arco fuori da $G^*$. Sostituisci gli archi di $M_2$ su $C$ con gli altri archi di $C$. Il risultato è un accoppiamento perfetto di $G^*$, una contraddizione.
:::

La dimostrazione non dà un modo veloce di trovare l'accoppiamento. La @sec:gmat-blossom ne dà uno. Anderson trovò un'altra dimostrazione breve, con il teorema di Hall (@exr:gmat-anderson).

## Di nuovo il teorema di Petersen

D1 ha dedotto il teorema di Petersen dal teorema di Tutte: un grafo cubico senza ponti ha un accoppiamento perfetto (@thm:match-petersen). Lo stesso conteggio funziona anche con due ponti.

::: corollary cor:gmat-petersen-again (Grafi cubici con pochi ponti) {lean="none: Mathlib has Tutte's theorem, but the count of the edges from odd components in a cubic graph is a long proof"}
Ogni grafo cubico con al più due ponti ha un accoppiamento perfetto.
:::

::: proof
Sia $S$ un insieme di vertici e sia $K$ una componente dispari di $G - S$ con $m_K$ archi verso $S$. Come nella dimostrazione del @thm:match-petersen, $m_K$ è dispari. Se $m_K = 1$, l'unico arco è un ponte, e componenti diverse danno ponti diversi. Quindi al più due componenti dispari hanno $m_K = 1$, e le altre hanno $m_K \ge 3$. I vertici di $S$ sono estremi di al più $3 \lvert S \rvert$ archi, quindi
$$ 3 \operatorname{odd}(G - S) - 4 \le \sum_K m_K \le 3 \lvert S \rvert . $$
Quindi $\operatorname{odd}(G - S) \le \lvert S \rvert + 4/3$, e $\operatorname{odd}(G - S) \le \lvert S \rvert + 1$. Un grafo cubico ha $3n = 2m$, quindi $n$ è pari, e la @prop:gmat-deficiency-parity rende $\operatorname{odd}(G - S) - \lvert S \rvert$ pari. Quindi $\operatorname{odd}(G - S) \le \lvert S \rvert$, e il @thm:gmat-tutte si applica.
:::

Tre ponti possono impedire un accoppiamento perfetto: il grafo della @fig:tutte-odd in D1 è cubico e non ne ha.

## Il teorema di Hall dal teorema di Tutte

Il teorema di Tutte contiene il teorema di Hall (@thm:hall).

::: proposition prop:gmat-hall-from-tutte (Hall da Tutte)
Sia $G$ bipartito con parti $X$ e $Y$, e sia $\lvert N(T) \rvert \ge \lvert T \rvert$ per ogni $T \subseteq X$. Allora $G$ ha un accoppiamento che copre $X$.
:::

::: proof
L'insieme $T = X$ dà $\lvert Y \rvert \ge \lvert X \rvert$. Aggiungi $\lvert Y \rvert - \lvert X \rvert$ nuovi vertici a $X$, ciascuno adiacente a tutti i vertici di $Y$. La condizione di Hall continua a valere, poiché un insieme con un vertice nuovo ha tutti i vertici di $Y$ come vicini. Quindi possiamo supporre $\lvert X \rvert = \lvert Y \rvert$. Sia $H$ il grafo $G$ con in più tutti gli archi fra vertici di $Y$, e sia $S$ un insieme di vertici di $H$.

In $H - S$ i vertici di $Y - S$ stanno in un'unica componente. Ogni altra componente è un singolo vertice $x \in X - S$ con $N(x) \subseteq S$. Sia $T$ l'insieme di questi vertici. Allora $N(T) \subseteq S \cap Y$, e la condizione di Hall dà $\lvert T \rvert \le \lvert S \rvert$. Quindi $\operatorname{odd}(H - S) \le \lvert S \rvert + 1$. Ora $H$ ha $2 \lvert X \rvert$ vertici, quindi la @prop:gmat-deficiency-parity dà $\operatorname{odd}(H - S) \le \lvert S \rvert$. Per il @thm:gmat-tutte, $H$ ha un accoppiamento perfetto. Nessun vertice di $X$ è accoppiato dentro $X$, quindi i $\lvert X \rvert$ vertici di $X$ usano tutti i vertici di $Y$. Perciò nessun arco interno a $Y$ è usato, e l'accoppiamento sta in $G$.
:::

::: lean prop:gmat-hall-from-tutte
:::

::: check chk:gmat-tutte
1. Dimostra che aggiungere un arco fra due componenti dispari di $G - S$ diminuisce $\operatorname{odd}(G - S)$ di 2.
2. Nella dimostrazione del @thm:gmat-tutte, perché l'arco di $M_1$ in $d$ è un arco di $G^*$?
3. Disegna un grafo cubico con esattamente un ponte e trova un suo accoppiamento perfetto.
:::
