---
title: Liste lunghe quanto i gradi
source: content/D3-graph-theory/07-list-coloring/03-lcol-degree.md
source_hash: "405553c8"
translator: agent
reviewed_by: ""
---

La colorazione golosa richiede una lista di dimensione $d(v) + 1$ in ogni vertice $v$. Quando una lista di dimensione $d(v)$ è sufficiente? Il teorema di Brooks risponde alla domanda per liste uguali. In questa sezione la risposta per le liste è la stessa, e la dimostrazione è più breve di quella del teorema di Brooks nel Capitolo 5, su cui si appoggia.

## Un vertice con margine

Un grafo $G$ è [selezionabile per grado]{.idx} se $G$ è $L$-colorabile per ogni assegnazione di liste $L$ con $|L(v)| \ge d(v)$ per ogni $v$. Il primo risultato afferma che un vertice con una lista più lunga è sufficiente.

::: lemma lem:lcol-slack (Una lista più lunga basta) {lean="none: Mathlib has no list coloring; the induction is long"}
Sia $G$ un grafo connesso e sia $L$ un'assegnazione di liste con $|L(v)| \ge d(v)$ per ogni $v$ e $|L(r)| > d(r)$ per un qualche vertice $r$. Allora $G$ è $L$-colorabile.
:::

::: proof
Ordina i vertici per distanza decrescente da $r$, in modo che $r$ venga per ultimo, e colorali in modo goloso secondo questo ordine. Sia $v \ne r$. Un cammino minimo da $v$ a $r$ inizia con un vicino di $v$ meno distante da $r$, e questo vicino viene dopo $v$. Quindi al più $d(v) - 1$ vicini di $v$ hanno un colore quando $v$ viene colorato, e la lista di $v$ contiene un colore libero. Il vertice $r$ ha $d(r)$ vicini colorati e più di $d(r)$ colori nella sua lista.
:::

Questa è la dimostrazione della @prop:col-brooks-nonregular in D1, con le liste al posto dei colori. Il caso difficile del teorema di Brooks è quello di un grafo regolare, dove nessun vertice ha margine.

## Grafi selezionabili per grado

Due tipi di grafi non sono selezionabili per grado. Nel grafo completo $K_n$ le liste $\{1, \dots, n - 1\}$ hanno dimensione $d(v) = n - 1$, e $K_n$ non ha colorazione con $n - 1$ colori. In un ciclo dispari le liste $\{1, 2\}$ hanno dimensione $d(v) = 2$, e un ciclo dispari non è 2-colorabile. Ricorda dal Capitolo 5 che un albero di Gallai è un grafo connesso in cui ogni blocco è completo o un ciclo dispari.

::: theorem thm:lcol-degree-choosable (Grafi selezionabili per grado) {lean="none: needs Gallai trees and list coloring; the proof is long"}
Un grafo connesso è selezionabile per grado se e solo se non è un albero di Gallai. In particolare, un grafo 2-connesso che non è né completo né un ciclo dispari è selezionabile per grado.
:::

Erdős, Rubin e Taylor dimostrarono questo risultato [@erdos1979], e O. V. Borodin lo trovò indipendentemente. Dimostriamo la seconda frase, per i grafi 2-connessi. Il caso generale incolla i blocchi scegliendo con attenzione i colori nei vertici di taglio, e le liste cattive di un albero di Gallai si ottengono incollando quelle dei suoi blocchi.

::: proof
Sia $G$ 2-connesso, non completo né un ciclo dispari, e sia $|L(v)| \ge d(v)$ per ogni $v$. Possiamo accorciare le liste, quindi supponi $|L(v)| = d(v)$ per ogni $v$.

Supponi dapprima che qualche arco $uv$ abbia $L(u) \ne L(v)$. Allora una delle due liste contiene un colore che manca nell'altra. Chiamiamo gli estremi in modo che $\alpha \in L(u) \setminus L(v)$. Assegna a $u$ il colore $\alpha$ e togli $\alpha$ dalle liste dei vicini di $u$. In $G - u$ ogni vicino $w$ di $u$ ha perso al più un colore ed esattamente un arco, quindi $|L(w) \setminus \{\alpha\}| \ge d_{G-u}(w)$. Gli altri vertici conservano le loro liste e i loro gradi. Il vertice $v$ non perde alcun colore, poiché $\alpha \notin L(v)$, ma perde l'arco $uv$. Quindi $v$ ha una lista più lunga del suo grado in $G - u$. Il grafo $G - u$ è connesso, perché $G$ è 2-connesso. Per il @lem:lcol-slack con $r = v$, il grafo $G - u$ ha una colorazione con le nuove liste, e ponendo $c(u) = \alpha$ si ottiene una $L$-colorazione di $G$.

Supponi ora che $L(u) = L(v)$ per ogni arco $uv$. Poiché $G$ è connesso, tutte le liste coincidono con un unico insieme $S$. Allora $d(v) = |S|$ per ogni $v$, quindi $G$ è un grafo $k$-regolare con $k = |S|$, e una $L$-colorazione è una colorazione propria con i $k$ colori di $S$. Per il teorema di Brooks (@thm:vcol-brooks) una tale colorazione esiste, perché $G$ è connesso, non è completo e non è un ciclo dispari.
:::

La dimostrazione si divide in base alle liste. Liste diverse lungo qualche arco danno un vertice con margine. Liste uguali ovunque formano un'unica tavolozza, e qui interviene il teorema di Brooks. La versione con liste del teorema di Brooks segue dal teorema.

::: corollary cor:lcol-list-brooks (Teorema di Brooks per le liste) {lean="none: rests on thm:lcol-degree-choosable"}
Sia $G$ un grafo connesso che non è né completo né un ciclo dispari. Allora $\operatorname{ch}(G) \le \Delta(G)$.
:::

::: proof
Supponi che tutte le liste abbiano dimensione $\Delta = \Delta(G) \ge d(v)$. Se qualche vertice ha $d(v) < \Delta$, allora il @lem:lcol-slack fornisce una colorazione. Supponi quindi che $G$ sia $\Delta$-regolare. Per il @thm:lcol-degree-choosable basta mostrare che $G$ non è un albero di Gallai. Supponi che lo sia, con almeno due blocchi. Un blocco foglia $B$ contiene un vertice di taglio $z$. Gli altri vertici di $B$ hanno tutti i loro vicini in $B$, e $z$ ha vicini anche fuori da $B$. Se $B$ è un grafo completo $K_t$, i vertici di $B$ diversi da $z$ hanno grado $t - 1$ e $z$ ha grado maggiore. Se $B$ è un ciclo dispari, vale lo stesso con grado 2. In entrambi i casi si contraddice la regolarità. Quindi un albero di Gallai regolare ha un solo blocco, ed è completo o un ciclo dispari. Il grafo $G$ non è nessuno dei due.
:::

La dimostrazione del corollario usa il teorema nella sua forma completa, che abbiamo enunciato senza dimostrazione per i grafi con vertici di taglio. Per i grafi 2-connessi è completa così com'è.

::: check chk:lcol-degree
1. Trova delle liste con $|L(v)| = d(v)$ sul cammino $P_3$ che non ammettono colorazione. Perché questo è coerente con il @thm:lcol-degree-choosable?
2. Quali tra $K_4$, $K_4 - e$, $C_5$ e il grafo di Petersen sono selezionabili per grado?
3. Nel primo caso della dimostrazione del @thm:lcol-degree-choosable, perché $G - u$ è connesso, e perché è importante?
:::
