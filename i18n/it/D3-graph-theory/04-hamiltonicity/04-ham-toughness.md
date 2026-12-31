---
title: Tenacità
source: content/D3-graph-theory/04-hamiltonicity/04-ham-toughness.md
source_hash: "2b06aad1"
translator: agent
reviewed_by: ""
---

In D1 c'è un test che un grafo hamiltoniano deve superare (@prop:conn-hamilton-components): se si tolgono $k \ge 1$ vertici, restano al più $k$ componenti. Chvátal ha trasformato il test in un numero [@chvatal1973]. Per un grafo $H$, sia $c(H)$ il numero delle sue componenti.

::: definition def:ham-toughness (Tenacità)
Sia $G$ un grafo non completo. La **tenacità** di $G$ è
$$ t(G) = \min \frac{\lvert S \rvert}{c(G - S)} , $$
dove il minimo è preso su tutti gli insiemi $S$ di vertici con $c(G - S) \ge 2$. Per un grafo completo, $t(K_n) = \infty$. Un grafo è *$t$-tenace* se $t(G) \ge t$.
:::

::: lean def:ham-toughness
:::

Quindi $G$ è $t$-tenace quando, tolto un qualsiasi insieme $S$, restano al più $\lvert S \rvert / t$ componenti, oppure una sola. Un grafo non connesso ha $t(G) = 0$, con $S$ vuoto. Un insieme $S$ con $\lvert S \rvert = \kappa(G)$ che separa $G$ dà $t(G) \le \kappa(G)/2$.

::: theorem thm:ham-tough-necessary (I grafi hamiltoniani sono 1-tenaci)
Ogni grafo hamiltoniano è 1-tenace. Ogni grafo tracciabile soddisfa $c(G - S) \le \lvert S \rvert + 1$ per ogni insieme $S$ di vertici.
:::

::: proof
Sia $S$ un insieme di vertici con $c(G - S) \ge 2$. Allora $S$ non è vuoto, poiché un grafo hamiltoniano è connesso, e la @prop:conn-hamilton-components dà $c(G - S) \le \lvert S \rvert$. Quindi $\lvert S \rvert / c(G - S) \ge 1$. Per un grafo tracciabile, si tolgono i vertici di $S$ da un cammino hamiltoniano. Il cammino si spezza in al più $\lvert S \rvert + 1$ pezzi, e ogni componente di $G - S$ ne contiene almeno uno.
:::

::: lean thm:ham-tough-necessary
:::

La @fig:ham-toughness mostra un grafo che non supera il test. Tolti i due vertici colorati $s$ e $t$, restano tre componenti, quindi $t(G) \le 2/3$, e $G$ non ha un ciclo hamiltoniano. Ha invece un cammino hamiltoniano, in accordo con la seconda parte del teorema.

::: figure fig:ham-toughness {fig=d3-ham-toughness width=0.6}
Un grafo con $t(G) \le 2/3$. Tolto l'insieme $S = \{s, t\}$, restano tre componenti: il triangolo $abc$, l'arco $de$ e il vertice $f$. Quindi $G$ non è hamiltoniano, ma ha un cammino hamiltoniano.
:::

## Il grafo di Petersen

Il viceversa del @thm:ham-tough-necessary non vale, e il grafo di Petersen lo mostra. Prendi un insieme indipendente $S$ di 4 vertici, la massima dimensione possibile. Ogni vertice di $S$ ha tre vicini, e i $12$ archi uscenti da $S$ sono distinti. Gli altri $6$ vertici conservano $15 - 12 = 3$ archi. Ciascuno dei 6 vertici ne conserva almeno uno, poiché un vertice con tutti e tre i vicini in $S$ estenderebbe $S$ a un insieme indipendente di 5 vertici. Quindi i 3 archi formano un accoppiamento perfetto, e $c(G - S) = 3$. Questo dà $t \le 4/3$.

La funzione `Toughness` in `examples/D3/hamilton` esamina tutti i $2^{10}$ insiemi e non trova un rapporto minore, quindi la tenacità del grafo di Petersen è esattamente $4/3$. Il grafo è più che 1-tenace, eppure la @sec:ham-obstructions dimostra che non ha un ciclo hamiltoniano. Il tempo di esecuzione della funzione è proporzionale a $2^n (n + m)$, quindi è adatta solo a grafi piccoli.

## La congettura di Chvátal

Chvátal si è chiesto se un po' più di tenacità sia sufficiente.

::: remark rem:ham-chvatal-tough (La congettura di Chvátal)
Chvátal ha congetturato che esiste un numero $t_0$ tale che ogni grafo $t_0$-tenace con almeno tre vertici è hamiltoniano.
:::

La questione è aperta. Per molti anni $t_0 = 2$ è stata l'ipotesi naturale. Questo valore non funziona.

::: theorem thm:ham-bauer (Bauer, Broersma e Veldman) {lean="none: needs toughness and an explicit family of graphs; the proof is long"}
Per ogni $\varepsilon > 0$ esiste un grafo senza ciclo hamiltoniano la cui tenacità è almeno $9/4 - \varepsilon$.
:::

Non dimostriamo questo risultato. I grafi di [@bauer2000] sono costruiti con molte copie di un grafo piccolo. Le copie sono incollate in modo che un ciclo hamiltoniano dell'intero grafo dovrebbe attraversare una copia in un modo impossibile. Quindi se $t_0$ esiste, è almeno $9/4$.

La tenacità fornisce anche condizioni sufficienti per strutture più deboli. Per esempio, ogni grafo 1-tenace $G$ con un numero pari di vertici ha un accoppiamento perfetto. Verifichiamo la condizione del teorema di Tutte (@thm:gmat-tutte). Il grafo è connesso, quindi $\operatorname{odd}(G) = 0$. Per un insieme non vuoto $S$, oppure $G - S$ ha al più una componente, oppure $\operatorname{odd}(G - S) \le c(G - S) \le \lvert S \rvert$.

::: check chk:ham-toughness
1. Calcola $t(C_n)$ per $n \ge 4$, e $t(P_n)$ per $n \ge 3$.
2. Dimostra che $t(G) \le \delta(G)/2$ per un grafo non completo.
3. Trova un cammino hamiltoniano nel grafo della @fig:ham-toughness.
:::
