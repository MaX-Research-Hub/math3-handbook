---
title: Passeggiate, percorsi, cammini e cicli
source: content/D1-discrete-mathematics/10-connectivity/01-walks-trails-paths.md
source_hash: "ef4cc5b0"
translator: agent
reviewed_by: ""
---

Un viaggiatore in un grafo passa da un vertice a un suo vicino, poi a un vicino di questo, e così via. L'elenco dei vertici che attraversa è una passeggiata. Questa sezione dà un nome ai vari tipi di passeggiata, secondo ciò che può ripetere, e mostra che ogni passeggiata tra due vertici contiene un cammino tra essi.

## Quattro tipi di passeggiata

::: definition def:walk (Passeggiata)
Sia $G$ un grafo e $k \ge 0$. Una **passeggiata** di lunghezza $k$ in $G$ è un elenco $W = (v_0, v_1, \dots, v_k)$ di vertici tale che $v_{i-1} v_i$ è un arco per ogni $i = 1, \dots, k$. È una passeggiata da $v_0$ a $v_k$ e gli archi $v_{i-1} v_i$ sono i suoi passi. La passeggiata è [chiusa]{.idx} quando $v_k = v_0$.
:::

::: lean def:walk
:::

La lunghezza conta i passi, non i vertici. Una passeggiata di lunghezza 0 è un solo vertice e nessun passo. Una passeggiata può usare un arco più volte e può tornare indietro lungo l'arco che ha usato per ultimo.

::: definition def:trail (Percorso)
Un **percorso** è una passeggiata che non usa alcun arco due volte: gli archi $v_{i-1} v_i$ per $i = 1, \dots, k$ sono tutti distinti.
:::

::: lean def:trail
:::

::: definition def:path (Cammino)
Un **cammino** è una passeggiata i cui vertici $v_0, v_1, \dots, v_k$ sono tutti distinti.
:::

::: lean def:path
:::

::: definition def:cycle (Ciclo)
Un **ciclo** di lunghezza $k \ge 3$ è una passeggiata chiusa $(v_0, v_1, \dots, v_k = v_0)$ in cui $v_0, \dots, v_{k-1}$ sono tutti distinti.
:::

::: lean def:cycle
:::

Un cammino è un percorso: due passi uguali richiederebbero un vertice ripetuto. Un ciclo è un percorso chiuso, poiché la sua lunghezza è almeno 3. La @fig:walk-trail-path all'inizio del capitolo mostra i tre tipi in un grafo.

I vertici e gli archi di un cammino di lunghezza $k$ formano un sottografo di $G$ isomorfo al grafo cammino $P_{k+1}$ del Capitolo 9. Allo stesso modo un ciclo di lunghezza $k$ dà un sottografo isomorfo a $C_k$. Quindi «un cammino in $G$» e «un sottografo di $G$ che è un grafo cammino» significano la stessa cosa, e usiamo entrambe le prospettive. Un ciclo può iniziare da uno qualsiasi dei suoi vertici e procedere in entrambe le direzioni: i $2k$ elenchi che si ottengono così costituiscono un solo ciclo.

La lunghezza di un ciclo è almeno 3 perché una passeggiata chiusa $(u, v, u)$ non è un ciclo in nessun senso utile: va avanti e indietro lungo un solo arco. In un multigrafo, due archi tra $u$ e $v$ formano un ciclo di lunghezza 2, e un laccio è un ciclo di lunghezza 1. In questo capitolo i grafi sono semplici tranne nella @sec:eulerian-trails.

## Dalle passeggiate ai cammini

::: proposition prop:walk-contains-path (Le passeggiate contengono cammini)
Se un grafo ha una passeggiata da $u$ a $v$, allora ha un cammino da $u$ a $v$, i cui vertici e archi sono tra quelli della passeggiata. Il cammino ha lunghezza al più quella della passeggiata.
:::

::: proof
Tra tutte le passeggiate da $u$ a $v$ che usano solo vertici e archi della passeggiata data, prendine una di lunghezza minima, $W = (v_0, \dots, v_k)$. Supponi che due suoi vertici siano uguali, $v_i = v_j$ con $i < j$. Allora $(v_0, \dots, v_i, v_{j+1}, \dots, v_k)$ è una passeggiata da $u$ a $v$ di lunghezza $k - (j - i) < k$, poiché $v_i = v_j$ è adiacente a $v_{j+1}$. Usa solo i vertici e gli archi di $W$. Ciò contraddice la scelta di $W$, quindi i vertici di $W$ sono tutti distinti e $W$ è un cammino.
:::

::: lean prop:walk-contains-path
:::

La dimostrazione elimina la parte della passeggiata tra due passaggi nello stesso vertice. Ripeti l'eliminazione finché nessun vertice appare due volte. Per la passeggiata $(1, 2, 5, 2, 3)$ della @fig:walk-trail-path, il vertice 2 appare nelle posizioni 1 e 3, e l'eliminazione dà il cammino $(1, 2, 3)$.

La stessa idea trova cicli nelle passeggiate chiuse. Una passeggiata chiusa può non contenere alcun ciclo, come mostra $(u, v, u)$. Una passeggiata chiusa di lunghezza dispari è diversa.

::: proposition prop:conn-odd-closed-walk (Le passeggiate chiuse di lunghezza dispari contengono cicli di lunghezza dispari)
Ogni passeggiata chiusa di lunghezza dispari contiene un ciclo di lunghezza dispari: i vertici e gli archi del ciclo sono tra quelli della passeggiata.
:::

::: proof
Usiamo l'[[strong-induction|induzione forte]] sulla lunghezza $k$ della passeggiata chiusa $(v_0, \dots, v_k = v_0)$. La lunghezza è almeno 3, poiché una passeggiata chiusa di lunghezza 1 sarebbe un laccio. Se $v_0, \dots, v_{k-1}$ sono tutti distinti, la passeggiata è un ciclo di lunghezza dispari. Altrimenti prendi $v_i = v_j$ con $0 \le i < j \le k - 1$. La passeggiata si spezza in due passeggiate chiuse, $(v_i, v_{i+1}, \dots, v_j)$ di lunghezza $j - i$, e $(v_j, \dots, v_k = v_0, v_1, \dots, v_i)$ di lunghezza $k - (j - i)$. Le due lunghezze sommate danno il numero dispari $k$, quindi una di esse è dispari, ed è più corta di $k$ e almeno 1. Per induzione contiene un ciclo di lunghezza dispari.
:::

::: lean prop:conn-odd-closed-walk
:::

::: pitfall pit:conn-walk-length (La lunghezza conta gli archi)
Una passeggiata di lunghezza $k$ ha $k + 1$ voci nel suo elenco. Il grafo cammino $P_n$ ha $n$ vertici e lunghezza $n - 1$. Quando conti i passi di un cammino, non contare i suoi vertici.
:::

::: check chk:conn-walks
1. Nel grafo della @fig:walk-trail-path, $(1, 2, 3, 4, 5, 6, 1)$ è un ciclo? $(2, 3, 4, 5, 2, 1)$ è un percorso, un cammino, o nessuno dei due?
2. Riduci la passeggiata $(6, 5, 2, 1, 6, 5, 4)$ a un cammino con l'eliminazione della @prop:walk-contains-path.
3. Da' una passeggiata chiusa di lunghezza pari in $K_3$ che non sia un ciclo ma ne contenga uno.
:::
