---
title: Grafi privi di triangoli con numero cromatico grande
source: content/D3-graph-theory/05-vertex-coloring/03-vcol-mycielski.md
source_hash: "f85bee98"
translator: agent
reviewed_by: ""
---

La stima con le clique $\chi(G) \ge \omega(G)$ è esatta per molti grafi, ed è naturale chiedersi se $\chi(G)$ sia sempre vicino a $\omega(G)$. I cicli dispari $C_5, C_7, \dots$ mostrano già che $\chi = 3$ è possibile con $\omega = 2$. Questa sezione mostra che non vale nessuna stima della forma $\chi(G) \le f(\omega(G))$: esistono grafi privi di triangoli con qualsiasi numero cromatico. La lunghezza dei cicli dà una scala utile per questi grafi.

::: definition def:vcol-girth (Calibro)
Il **calibro** $g(G)$ di un grafo $G$ che contiene un ciclo è la lunghezza di un ciclo più corto di $G$. Una foresta ha calibro $\infty$.
:::

::: lean def:vcol-girth
:::

Quindi un grafo è privo di triangoli se e solo se il suo calibro è almeno 4. Il grafo di Petersen ha calibro 5, il cubo $Q_3$ e $K_{3,3}$ hanno calibro 4, e $K_n$ ha calibro 3 per $n \ge 3$. Il programma `Girth` in `examples/D3/coloring` esegue una visita in ampiezza da ogni vertice $s$. Un arco $vw$ fuori dall'albero chiude un ciclo di lunghezza al più $\operatorname{dist}(s, v) + \operatorname{dist}(s, w) + 1$, e il minimo di questi valori su tutti gli $s$ e tutti gli archi $vw$ è il calibro.

## Costruzione di Mycielski

Mycielski trovò nel 1955 una costruzione che aumenta di uno il numero cromatico e mantiene il grafo privo di triangoli [@mycielski1955]. In D1 era l'argomento dell'@exr:col-mycielski. Ora ne dimostriamo le proprietà.

::: definition def:vcol-mycielskian (Grafo di Mycielski)
Sia $G$ un grafo con vertici $v_1, \dots, v_n$. Il **grafo di Mycielski** $M(G)$ ha i vertici $v_1, \dots, v_n$, i nuovi vertici $u_1, \dots, u_n$ e un ulteriore vertice $w$. I suoi archi sono gli archi di $G$, un arco $u_i v_j$ per ogni arco $v_i v_j$ di $G$, e gli archi $u_i w$ per ogni $i$.
:::

::: lean def:vcol-mycielskian
:::

Il vertice $u_i$ è una copia di $v_i$: tra $v_1, \dots, v_n$ ha gli stessi vicini di $v_i$. Le copie sono a due a due non adiacenti, e il vertice centrale $w$ è adiacente a tutte loro. Quindi $M(G)$ ha $2n + 1$ vertici e $3m + n$ archi. La @fig:vcol-mycielski disegna $M(C_5)$ su tre livelli.

::: figure fig:vcol-mycielski {fig=d3-vcol-mycielski width=0.6}
Il grafo di Mycielski $M(C_5)$. La riga inferiore è il ciclo $C_5$, la riga centrale contiene le copie $u_i$, ciascuna unita ai due vicini di $v_i$, e il vertice superiore $w$ è unito a tutte le copie. I colori sono quelli della prima parte della dimostrazione del @thm:vcol-mycielski: ogni $u_i$ ha il colore di $v_i$, e $w$ ha un nuovo colore.
:::

::: theorem thm:vcol-mycielski (Teorema di Mycielski) {lean="none: Mathlib has no Mycielski graph; the proof for the chromatic number is long"}
Sia $G$ un grafo con almeno un arco. Allora $\chi(M(G)) = \chi(G) + 1$ e $\omega(M(G)) = \omega(G)$. In particolare, se $G$ non ha triangoli, allora $M(G)$ non ha triangoli.
:::

::: proof
Sia $k = \chi(G)$ e sia $c$ una colorazione propria di $G$ con i colori $1, \dots, k$. Assegna a $v_i$ e $u_i$ il colore $c(v_i)$, e a $w$ il colore $k + 1$. Un arco $u_i v_j$ deriva da un arco $v_i v_j$, quindi $c(v_i) \ne c(v_j)$. Le copie non sono tra loro adiacenti e $w$ ha un colore tutto suo. Quindi questa è una colorazione propria con $k + 1$ colori, e $\chi(M(G)) \le k + 1$.

Supponi che $M(G)$ abbia una colorazione propria $c'$ con $k$ colori. Rinomina i colori in modo che $c'(w) = k$. Nessuna copia $u_i$ ha il colore $k$, poiché tutte le copie sono adiacenti a $w$. Definisci una colorazione $c''$ di $G$: poni $c''(v_i) = c'(u_i)$ se $c'(v_i) = k$, e $c''(v_i) = c'(v_i)$ altrimenti. Allora $c''$ usa solo i colori $1, \dots, k - 1$. Mostriamo che $c''$ è propria. Sia $v_i v_j$ un arco di $G$. Se nessuno dei due estremi aveva il colore $k$ rispetto a $c'$, allora $c''$ coincide con $c'$ in entrambi gli estremi. Entrambi gli estremi non possono avere il colore $k$, poiché $c'$ è propria. Se $c'(v_i) = k$ e $c'(v_j) \ne k$, allora $c''(v_i) = c'(u_i)$ e $c''(v_j) = c'(v_j)$, e questi differiscono perché $u_i v_j$ è un arco di $M(G)$. Quindi $G$ ha una colorazione propria con $k - 1$ colori, il che contraddice $k = \chi(G)$. Perciò $\chi(M(G)) = k + 1$.

Quanto alle clique, il grafo $M(G)$ contiene $G$, quindi $\omega(M(G)) \ge \omega(G)$. Sia $K$ una clique di $M(G)$. Se $w \in K$, allora gli altri vertici di $K$ sono copie, che sono a due a due non adiacenti, quindi $\lvert K \rvert \le 2 \le \omega(G)$. Se $w \notin K$, allora $K$ contiene al più una copia $u_i$. Se ne contiene una, allora $v_i \notin K$, poiché $u_i v_i$ non è un arco, e gli altri vertici di $K$ sono vicini di $v_i$. Sostituisci $u_i$ con $v_i$. Il risultato è una clique di $G$ della stessa dimensione. In tutti i casi $\lvert K \rvert \le \omega(G)$.
:::

::: corollary cor:vcol-triangle-free (Grafi privi di triangoli con molti colori) {lean="none: rests on Mycielski's theorem"}
Per ogni $k \ge 2$ esiste un grafo privo di triangoli con numero cromatico $k$.
:::

::: proof
Parti da $K_2$, che ha $\chi = 2$ e nessun triangolo, e applica $M$ più volte. Per il @thm:vcol-mycielski, $k - 2$ passi danno un grafo privo di triangoli con $\chi = k$.
:::

Il primo passo dà $M(K_2) = C_5$. Il secondo dà $M(C_5)$, il **grafo di Grötzsch** della @fig:vcol-opening, con 11 vertici e 20 archi. È il più piccolo grafo privo di triangoli con $\chi = 4$, fatto che non dimostriamo. In generale la costruzione dà $3 \cdot 2^{k-2} - 1$ vertici per $\chi = k$. I test in `examples/D3/coloring` verificano il @thm:vcol-mycielski su grafi piccoli casuali e sul grafo di Grötzsch.

I grafi di Mycielski da $M(C_5)$ in poi hanno calibro 4. In $M(C_5)$ i vertici $v_1, v_2, v_3, u_2$ formano un ciclo di lunghezza 4, perché $u_2$ è adiacente a $v_1$ e $v_3$, e ogni grafo successivo contiene quello precedente. La costruzione tiene lontani i triangoli, ma non i cicli di lunghezza 4. A. A. Zykov trovò un'altra costruzione sei anni prima [@zykov1949].

::: theorem thm:vcol-zykov (Costruzione di Zykov) {lean="none: the proof for the chromatic number of the construction is long"}
Siano $H_1, \dots, H_k$ grafi privi di triangoli a due a due disgiunti con $\chi(H_i) = i$. Per ogni scelta di vertici $x_1 \in H_1, \dots, x_k \in H_k$, aggiungi un nuovo vertice adiacente a $x_1, \dots, x_k$. Il risultato è privo di triangoli e ha numero cromatico $k + 1$.
:::

La dimostrazione è l'@exr:vcol-zykov. Entrambe le costruzioni producono cicli corti di lunghezza 4. Per togliere tutti i cicli corti in una volta, la sezione successiva usa il caso al posto di una costruzione.

::: check chk:vcol-mycielski
1. Disegna $M(K_2)$ e verifica che è $C_5$.
2. Quanto vale $M(K_1)$? Perché il @thm:vcol-mycielski suppone che $G$ abbia un arco?
3. Quanti vertici e quanti archi ha $M(M(C_5))$?
:::
