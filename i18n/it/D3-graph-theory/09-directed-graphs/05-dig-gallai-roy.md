---
title: Cammini e colorazioni
source: content/D3-graph-theory/09-directed-graphs/05-dig-gallai-roy.md
source_hash: "f021834b"
translator: agent
reviewed_by: ""
---

Il teorema di Rédei dice che ogni orientazione di $K_n$ ha un cammino orientato con $n$ vertici. Il numero $n$ è il numero cromatico di $K_n$, e questo non è un caso. Per un grafo orientato $D$, sia $\ell(D)$ la lunghezza massima di un cammino orientato in $D$, misurata in archi.

## Il teorema di Gallai-Roy

::: theorem thm:dig-gallai-roy (Teorema di Gallai-Roy) {lean="none: the Digraph library of Mathlib has no directed paths; the proof is long"}
Per ogni grafo $G$,
$$ \chi(G) = 1 + \min_{D} \ell(D) , $$
dove $D$ varia su tutte le orientazioni di $G$. Quindi ogni orientazione di $G$ ha un cammino orientato con $\chi(G)$ vertici, e qualche orientazione non ne ha uno più lungo.
:::

::: proof
Troviamo prima un'orientazione con $\ell(D) \le \chi(G) - 1$. Prendi una colorazione propria di $G$ con i colori $1, \dots, k$, dove $k = \chi(G)$, e orienta ogni arco dal colore minore a quello maggiore. Lungo un cammino orientato i colori crescono, quindi un cammino ha al più $k$ vertici.

Sia ora $D$ un'orientazione di $G$. Coloriamo $G$ con $\ell(D) + 1$ colori. Scegli un insieme $A$ di archi di $D$ che non contiene alcun ciclo orientato ed è il più grande possibile. Sia $D_A$ il grafo orientato formato dagli archi in $A$. Per un vertice $v$, sia $c(v)$ il numero di vertici di un cammino orientato di lunghezza massima in $D_A$ che termina in $v$. Un cammino di $D_A$ è un cammino di $D$, quindi $1 \le c(v) \le \ell(D) + 1$.

In $D_A$ ogni passeggiata orientata è un cammino, poiché una passeggiata che ripete un vertice contiene un ciclo orientato. Sia $uv$ un arco di $D$ e sia $P$ un cammino di lunghezza massima di $D_A$ che termina in $u$. Se $uv \in A$, allora $P$ seguito da $v$ è una passeggiata di $D_A$, quindi è un cammino, e $c(v) \ge c(u) + 1$. Se $uv \notin A$, allora aggiungere $uv$ ad $A$ crea un ciclo orientato, per la scelta di $A$. Quindi $D_A$ ha un cammino orientato $Q$ da $v$ a $u$. Ora un cammino di lunghezza massima di $D_A$ che termina in $v$, seguito da $Q$, è una passeggiata, quindi è un cammino, e $c(u) \ge c(v) + 1$. In entrambi i casi $c(u) \ne c(v)$. Quindi $c$ è una colorazione propria con al più $\ell(D) + 1$ colori, e $\chi(G) \le \ell(D) + 1$.
:::

B. Roy nel 1967 e T. Gallai nel 1968 dimostrarono il teorema indipendentemente [@roy1967; @gallai1968]. La @fig:dig-gallai-roy mostra la metà facile su una ruota. Per $K_n$ il teorema dà di nuovo il teorema di Rédei.

::: corollary cor:dig-redei-again (Di nuovo il teorema di Rédei) {lean="none: rests on the Gallai-Roy theorem"}
Ogni torneo con $n$ vertici ha un cammino hamiltoniano.
:::

::: proof
Un torneo $T$ è un'orientazione di $K_n$, e $\chi(K_n) = n$. Per il @thm:dig-gallai-roy, $\ell(T) \ge n - 1$, quindi $T$ ha un cammino orientato con $n$ vertici.
:::

::: figure fig:dig-gallai-roy {fig=d3-dig-gallai-roy width=0.5}
La ruota $W_5$: un mozzo unito a un 5-ciclo. Ha $\chi = 4$. La colorazione usa i colori da 1 a 4, indicati dai numeri, e ogni arco punta dal colore minore a quello maggiore. Il cammino spesso $1 \to 2 \to 3 \to 4$ è un cammino orientato di lunghezza massima, con quattro vertici.
:::

Il teorema è una formula minimax, ma non fornisce un modo veloce per calcolare $\chi(G)$, perché il minimo varia su $2^m$ orientazioni. Il test in `examples/D3/digraph` verifica entrambe le metà su grafi piccoli. Esamina tutte le orientazioni, calcola $\ell(D)$ per quelle acicliche con `LongestPath` e confronta con $\chi(G)$ ottenuto dal polinomio cromatico del Capitolo 5.

## Orientazioni acicliche

L'orientazione ottenuta da una colorazione nella dimostrazione è aciclica. Viceversa, un'orientazione aciclica $D$ determina la colorazione $c$ della dimostrazione con $A$ l'insieme di tutti gli archi. Nel Capitolo 5 abbiamo enunciato il teorema di Stanley (@thm:vcol-stanley): il numero $a(G)$ di orientazioni acicliche di un grafo $G$ con $n$ vertici è $(-1)^n P(G, -1)$. Ora possiamo dimostrarlo. Ricorda che $G/e$ fonde gli estremi di $e$ e mantiene un arco dove due archi diventano paralleli.

::: proposition prop:dig-acyclic-recursion (Orientazioni acicliche per eliminazione e contrazione) {lean="none: needs acyclic orientations and edge contraction, which Mathlib does not have"}
Per ogni arco $e$ di un grafo $G$, $a(G) = a(G - e) + a(G / e)$.
:::

::: proof
Sia $e = uv$ e sia $O$ un'orientazione aciclica di $G - e$. Aggiungere l'arco $uv$ a $O$ crea un ciclo orientato esattamente quando $O$ ha un cammino orientato da $v$ a $u$. Aggiungere $vu$ ne crea uno esattamente quando $O$ ha un cammino da $u$ a $v$. Le due cose non possono succedere insieme, poiché i due cammini insieme formerebbero una passeggiata chiusa in $O$. Quindi $O$ si estende a un'orientazione aciclica di $G$ in uno o due modi, e in due modi esattamente quando $O$ non ha alcun cammino orientato tra $u$ e $v$ in nessuna delle due direzioni.

Un $O$ di questo tipo dà un'orientazione di $G/e$. Sia $w$ il vertice fuso. Se $x$ è adiacente sia a $u$ sia a $v$, i due archi diventano un solo arco $wx$, e $O$ li orienta allo stesso modo: altrimenti $O$ avrebbe il cammino $u \to x \to v$ oppure $v \to x \to u$. L'orientazione di $G/e$ è aciclico, poiché un ciclo orientato passante per $w$ verrebbe da un cammino orientato di $O$ tra $u$ e $v$, oppure da un ciclo orientato di $O$. Viceversa, un'orientazione aciclica di $G/e$ restituisce $O$. Questo $O$ è aciclico e non ha alcun cammino orientato tra $u$ e $v$, poiché un ciclo orientato di $O$ o un cammino di questo tipo diventerebbe una passeggiata chiusa in $G/e$. Quindi le orientazioni $O$ che si estendono in due modi corrispondono alle orientazioni acicliche di $G/e$, e $a(G) = a(G - e) + a(G/e)$.
:::

Ora il @thm:vcol-stanley segue per induzione sul numero di archi. Un grafo senza archi ha un sola orientazione aciclica, e $(-1)^n P(\overline{K_n}, -1) = (-1)^n (-1)^n = 1$. Per un arco $e$, l'@eq:vcol-deletion-contraction dà
$$ (-1)^n P(G, -1) = (-1)^n P(G - e, -1) + (-1)^{n-1} P(G/e, -1) , $$
poiché $G/e$ ha $n - 1$ vertici. Per induzione il secondo membro è $a(G - e) + a(G/e) = a(G)$. Il test di `examples/D3/digraph` conta le orientazioni acicliche di grafi piccoli casuali e confronta il conteggio con il polinomio cromatico.

::: check chk:dig-gallai-roy
1. Trova un'orientazione del 5-ciclo con $\ell(D) = 2$. Perché nessuna orientazione ha $\ell(D) = 1$?
2. Conta le orientazioni acicliche di $C_4$ con il @thm:vcol-stanley, sapendo che $P(C_4, k) = (k - 1)^4 + (k - 1)$.
3. Un grafo $G$ ha un'orientazione in cui ogni vertice è una sorgente o un pozzo. Che cosa dice il @thm:dig-gallai-roy per $G$?
:::
