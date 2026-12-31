---
title: Grafi di Moore
source: content/D3-graph-theory/11-strongly-regular/05-srg-moore.md
source_hash: "f4b088f2"
translator: agent
reviewed_by: ""
---

Il [diametro]{.idx} di un grafo connesso è la massima distanza tra due dei suoi vertici (@def:graph-distance). Una rete con pochi archi in ogni nodo e cammini brevi tra tutti i nodi è un grafo con grado massimo piccolo e diametro piccolo. Quanti vertici può avere un grafo di questo tipo?

::: theorem thm:srg-moore-bound (Stima di Moore) {lean="none: the bound is short, but the case of equality with girth 5 is long"}
Sia $G$ un grafo con grado massimo $k \ge 2$ e diametro 2. Allora $n \le k^2 + 1$. L'uguaglianza vale se e solo se $G$ è $k$-regolare e ha calibro 5.
:::

::: proof
Fissa un vertice $v$. Ogni altro vertice è un vicino di $v$ oppure un vicino di un vicino. Ci sono al più $k$ vicini, e ciascuno ha al più $k - 1$ vicini diversi da $v$. Quindi $n \le 1 + k + k(k - 1) = k^2 + 1$.

L'uguaglianza vale in $v$ esattamente quando $v$ e i suoi vicini hanno grado $k$, due vicini di $v$ non sono mai adiacenti, e i $k(k - 1)$ vertici a distanza 2 sono distinti. Le ultime due condizioni dicono che nessun triangolo e nessun 4-ciclo passa per $v$. Se $n = k^2 + 1$, questo vale per ogni $v$, quindi $G$ è $k$-regolare senza cicli di lunghezza 3 o 4. Un ciclo $C$ di lunghezza minima ha lunghezza al più 5. Altrimenti prendi due vertici a distanza 3 su $C$. Li unisce un cammino di lunghezza al più 2, e $C$ insieme a questo cammino contiene un ciclo più breve. Quindi il calibro è 5. Viceversa, se $G$ è $k$-regolare con calibro 5, allora l'uguaglianza vale in ogni vertice.
:::

La @fig:srg-moore-tree mostra il conteggio per il grafo di Petersen, con $k = 3$ e $n = 10 = 3^2 + 1$.

::: figure fig:srg-moore-tree {fig=d3-srg-moore-tree width=0.6}
Il grafo di Petersen visto dal vertice $v$. I suoi 3 vicini e i loro altri 6 vicini riempiono tutti i $1 + 3 + 6 = 10$ vertici, quindi la stima di Moore vale con uguaglianza. Gli archi rimanenti, disegnati tratteggiati, uniscono i 6 vertici a distanza 2 in un 6-ciclo.
:::

::: definition def:srg-moore-graph (Grafo di Moore)
Un grafo con diametro 2 e calibro 5 è un **grafo di Moore**.
:::

::: lean def:srg-moore-graph
:::

::: theorem thm:srg-moore-srg (I grafi di Moore sono fortemente regolari) {lean="none: Mathlib has no Moore graphs; the proof is long"}
Un grafo di Moore è $k$-regolare per un certo $k \ge 2$. Ha $k^2 + 1$ vertici ed è fortemente regolare con parametri $(k^2 + 1, k, 0, 1)$.
:::

::: proof
Sia $G$ un grafo di Moore. Due vertici non adiacenti hanno un vicino comune, poiché il diametro è 2, e al più uno, poiché non c'è un 4-ciclo. Due vertici adiacenti non hanno alcun vicino comune, poiché non c'è un triangolo.

Siano $u$ e $v$ non adiacenti, con il vicino comune $w$. Ogni $x \in N(u)$ diverso da $w$ non è adiacente a $v$, quindi $x$ e $v$ hanno un unico vicino comune $\phi(x)$ in $N(v)$. Allora $\phi(x) \ne w$, poiché $u, x, w$ formerebbero un triangolo. Se $\phi(x) = \phi(x')$ per $x \ne x'$, allora $u, x, \phi(x), x'$ formano un 4-ciclo. Quindi $\phi$ manda $N(u) \setminus \{w\}$ in $N(v) \setminus \{w\}$ in modo iniettivo, e $\deg u \le \deg v$. Per simmetria i gradi sono uguali.

Quindi il grado è costante lungo ogni arco del complemento $\bar G$. Supponi che $\bar G$ sia disconnesso, con una componente $X$ e il resto $Y$. In $G$ ogni vertice di $X$ è adiacente a ogni vertice di $Y$. Due vertici in ognuna delle due parti darebbero un 4-ciclo, quindi una parte è un solo vertice $w$. L'altra parte non ha archi, poiché un arco formerebbe un triangolo con $w$. Allora $G$ è una stella e non ha cicli, il che è falso. Quindi $\bar G$ è connesso, e $G$ è $k$-regolare. Il calibro è 5, quindi $k \ge 2$, e il @thm:srg-moore-bound dà $n = k^2 + 1$.
:::

Il ciclo $C_5$ è il grafo di Moore con $k = 2$, e il grafo di Petersen ne è uno con $k = 3$. Gli autovalori decidono quali altri gradi sono possibili.

::: theorem thm:srg-hoffman-singleton (Teorema di Hoffman-Singleton) {lean="none: rests on the eigenvalues and multiplicities of strongly regular graphs"}
Un grafo di Moore ha grado $k \in \{2, 3, 7, 57\}$.
:::

::: proof
Per il @thm:srg-moore-srg il grafo ha parametri $(k^2 + 1, k, 0, 1)$. Quindi $a - c = -1$ e $\Delta = 1 + 4(k - 1) = 4k - 3$. Per l'@eq:srg-multiplicities, $(f - g)\sqrt\Delta = k^2 - 2k$.

Se $f = g$, allora $k^2 = 2k$ e $k = 2$. Se $f \ne g$, allora per il @thm:srg-integrality $\Delta = d^2$ per un intero $d$, e $k = (d^2 + 3)/4$. Allora
$$ k^2 - 2k = \frac{(d^2 + 3)(d^2 - 5)}{16} , \qquad \text{quindi} \qquad 16(f - g)d = d^4 - 2d^2 - 15 . $$
Il primo membro e $d^4 - 2d^2$ sono multipli di $d$, quindi $d$ divide 15. Quindi $d \in \{1, 3, 5, 15\}$ e $k \in \{1, 3, 7, 57\}$. Il valore $k = 1$ è escluso, poiché $k \ge 2$.
:::

Per $k = 3$ la dimostrazione del @thm:srg-moore-bound dice di più: costruisce il grafo.

::: corollary cor:srg-petersen-unique (Il grafo di Petersen è unico) {lean="none: needs an isomorphism to the Petersen graph; the proof is long"}
Ogni grafo di Moore di grado 3 è isomorfo al grafo di Petersen.
:::

::: proof
Fissa un vertice $v$ con i vicini $x_1, x_2, x_3$. Ciascun $x_i$ ha altri due vicini, e questi sei vertici sono tutti distinti e riempiono il resto del grafo. Ciascuno dei sei ha grado 3, e un solo arco risale al suo genitore $x_i$. Non ha alcun arco verso un altro $x_j$, poiché ciò formerebbe un 4-ciclo per $v$. Quindi i sei vertici inducono un grafo 2-regolare. Non ha triangoli, quindi è un 6-ciclo. Due figli dello stesso $x_i$ non sono adiacenti su di esso, poiché ciò formerebbe un triangolo. Non sono a distanza 2 su di esso, poiché ciò formerebbe un 4-ciclo. Quindi sono opposti sul 6-ciclo. Ciò determina il grafo a meno dei nomi dei vertici, e il grafo di Petersen è un grafo di Moore di grado 3.
:::

Per $k = 7$ esiste esattamente un grafo di Moore [@hoffmansingleton1960]. È il **grafo di Hoffman-Singleton**, con 50 vertici. Prendi cinque pentagoni $P_0, \dots, P_4$ e cinque pentagrammi $Q_0, \dots, Q_4$, ciascuno sui vertici $0, \dots, 4$. In $P_h$ il vertice $j$ è adiacente a $j \pm 1$, e in $Q_i$ a $j \pm 2$. Unisci il vertice $j$ di $P_h$ con il vertice $hi + j$ di $Q_i$, modulo 5 (@fig:srg-hoffman-singleton). Ogni vertice ha 2 vicini nel proprio pentagono o pentagramma e 5 nell'altra riga, quindi il grado è 7. I test in `examples/D3/srg` verificano che questo grafo ha parametri $(50, 7, 0, 1)$, calibro 5 e lo spettro della tabella nella @sec:srg-eigenvalues.

::: figure fig:srg-hoffman-singleton {fig=d3-srg-hoffman-singleton width=0.95}
Il grafo di Hoffman-Singleton. La riga in alto contiene i pentagoni $P_0, \dots, P_4$, e quella in basso i pentagrammi $Q_0, \dots, Q_4$. Il vertice $j$ di $P_h$ è adiacente al vertice $hi + j$ di $Q_i$. Sono disegnati solo i 5 archi dal vertice 0 di $P_1$ al vertice $i$ di $Q_i$, su 125.
:::

::: check chk:srg-moore
1. Trova le molteplicità $f$ e $g$ per un grafo di Moore di grado 57, e il suo numero di vertici.
2. Perché la dimostrazione del @thm:srg-hoffman-singleton esclude $k = 4$?
3. Nel grafo di Hoffman-Singleton, trova il vicino comune del vertice 0 di $P_0$ e del vertice 0 di $P_1$.
:::
