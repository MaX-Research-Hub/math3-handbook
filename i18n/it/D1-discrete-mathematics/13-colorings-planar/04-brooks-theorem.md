---
title: Il teorema di Brooks
source: content/D1-discrete-mathematics/13-colorings-planar/04-brooks-theorem.md
source_hash: "6307f792"
translator: agent
reviewed_by: ""
---

I grafi completi e i cicli di lunghezza dispari raggiungono la stima del metodo goloso $\chi(G) \le \Delta(G) + 1$. R. L. Brooks dimostrò nel 1941 che nessun altro grafo connesso la raggiunge [@brooks1941]. Enunciamo il suo teorema e dimostriamo un caso speciale importante.

## L'enunciato

::: theorem thm:brooks (Teorema di Brooks) {lean="none: Brooks's theorem is not in Mathlib; the regular case is a long proof"}
Sia $G$ un grafo connesso. Se $G$ non è né un grafo completo né un ciclo di lunghezza dispari, allora
$$ \chi(G) \le \Delta(G) . $$ {#eq:col-brooks}
:::

## Un caso speciale

Quando qualche vertice ha grado minore di $\Delta(G)$, è facile trovare un buon ordine per il metodo goloso: colora per ultimo quel vertice, e colora ogni altro vertice quando almeno uno dei suoi vicini non è ancora colorato.

::: proposition prop:col-brooks-nonregular (Brooks per grafi non regolari) {lean="none: needs greedy coloring in the order of decreasing distance to r; the proof is long"}
Sia $G$ un grafo connesso con un vertice $r$ di grado minore di $\Delta(G)$. Allora $\chi(G) \le \Delta(G)$.
:::

::: proof
Sia $\Delta = \Delta(G)$ e sia $d(v)$ la distanza da $v$ a $r$, che è finita perché $G$ è connesso. Ordina i vertici per distanza decrescente, in modo che un vertice più lontano da $r$ venga prima, e metti $r$ per ultimo. Applica il metodo goloso in questo ordine.

Prendi un vertice $v \ne r$. Un cammino minimo da $v$ a $r$ inizia con un arco verso un vicino $u$ con $d(u) = d(v) - 1$. Questo $u$ viene dopo $v$ nell'ordine, quindi non è ancora colorato quando $v$ viene colorato. Quindi al più $\deg(v) - 1 \le \Delta - 1$ vicini di $v$ sono colorati prima di $v$, e il metodo goloso assegna a $v$ un colore al più $\Delta$. Il vertice $r$ viene per ultimo e ha $\deg(r) \le \Delta - 1$ vicini, quindi anch'esso riceve un colore al più $\Delta$.
:::

La stessa idea avvia la dimostrazione del teorema completo, dovuta a L. Lovász, che puoi leggere in [@west2001, Section 5.1] oppure in [@diestel2017, Section 5.2].

::: example ex:col-brooks-examples (Il teorema di Brooks in azione)
1. Il grafo di Petersen è connesso, 3-regolare, non completo e non è un ciclo. Quindi $\chi \le 3$ per il @thm:brooks, e contiene un 5-ciclo, quindi $\chi = 3$.
2. La ruota $W_5$ è connessa con $\Delta = 5$, e i suoi vertici sul bordo hanno grado $3 < 5$. La @prop:col-brooks-nonregular dà $\chi(W_5) \le 5$. Il valore esatto è 4, quindi la stima non è sempre la migliore.
3. Il grafo del cubo $Q_3$ è 3-regolare con $\chi = 2$, ben al di sotto di $\Delta = 3$.
:::

::: pitfall pit:col-brooks-connected (Leggi le ipotesi del teorema di Brooks)
Il teorema riguarda i grafi connessi. Un grafo con due componenti, un triangolo e un cammino lungo, ha $\Delta = 2$ e richiede 3 colori. Nessuna contraddizione: il triangolo è una componente completa. Inoltre l'eccezione è un ciclo di lunghezza dispari, non un grafo che ne contiene uno: la ruota $W_5$ contiene un 5-ciclo, eppure il teorema si applica ad essa.
:::

::: check chk:col-brooks
1. Che cosa afferma il @thm:brooks per un grafo connesso 4-regolare che non è $K_5$?
2. Perché la @prop:col-brooks-nonregular non si applica al ciclo $C_5$?
3. Da' un esempio di grafo connesso con $\Delta = 3$ e $\chi = 4$.
:::
