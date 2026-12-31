---
title: Grafi critici
source: content/D3-graph-theory/05-vertex-coloring/05-vcol-critical.md
source_hash: "c9d017a4"
translator: agent
reviewed_by: ""
---

Togli archi e vertici da un grafo con $\chi(G) = k$ finché il numero cromatico resta $k$. Il risultato ha una struttura rigida, e molte dimostrazioni sulle colorazioni partono da essa. G. A. Dirac iniziò lo studio di questi grafi nel 1952 [@dirac1952b].

::: definition def:vcol-critical (Grafo critico)
Sia $k \ge 1$. Un grafo $G$ è $k$-critico, cioè un **grafo critico** con $k$ colori, se $\chi(G) = k$ e $\chi(H) < k$ per ogni sottografo proprio $H$ di $G$.
:::

::: lean def:vcol-critical
:::

Il grafo 1-critico è $K_1$, e il grafo 2-critico è $K_2$. Un grafo 3-critico contiene un ciclo dispari per il @thm:col-two-colorable, quindi è un ciclo dispari. Per $k \ge 4$ non si conosce un elenco analogo. Il grafo $K_k$ è $k$-critico, e la @fig:vcol-critical mostra tre grafi 4-critici.

::: figure fig:vcol-critical {fig=d3-vcol-critical width=1.0}
Tre grafi 4-critici: (a) $K_4$, (b) la ruota $W_5$ e (c) la ruota $W_7$, ciascuno con una colorazione con quattro colori. Un controllo di tutte le colorazioni mostra che ogni grafo ha $\chi = 4$ e che ciascuno perde questa proprietà quando si toglie un arco.
:::

Ogni ruota dispari $W_{2r+1}$ è 4-critica. Il suo bordo è un ciclo dispari che richiede tre colori, e il mozzo vede tutti e tre. Se togliamo il raggio che arriva in un vertice $v$ del bordo, coloriamo il bordo con tre colori in modo che solo $v$ abbia il colore 3, e poi diamo al mozzo il colore 3. Se togliamo un arco del bordo, il bordo diventa un cammino a due colori, e il mozzo prende il terzo colore.

Un grafo $k$-critico è connesso, altrimenti una componente dovrebbe richiedere $k$ colori (@exr:vcol-critical-connected). Ogni grafo $G$ con $\chi(G) = k$ contiene un sottografo $k$-critico: tra i sottografi con numero cromatico $k$, prendine uno con il minor numero di vertici più archi. Quindi una stima su $\chi$ che vale per i grafi critici vale per tutti i grafi.

## Grado minimo e clique separanti

::: theorem thm:vcol-critical-degree (I grafi critici hanno grado minimo elevato)
Ogni grafo $k$-critico $G$ soddisfa $\delta(G) \ge k - 1$.
:::

::: proof
Supponi che un vertice $v$ abbia grado al più $k - 2$. Il grafo $G - v$ è un sottografo proprio, quindi ha una colorazione propria con $k - 1$ colori. I vicini di $v$ usano al più $k - 2$ di questi colori, quindi un colore è libero per $v$. Così coloriamo $G$ con $k - 1$ colori, il che è impossibile.
:::

::: lean thm:vcol-critical-degree
:::

Un insieme $S$ di vertici [separa]{.idx} un grafo connesso $G$ se $G - S$ non è connesso. Una [clique separante]{.idx} è un insieme separante che è una clique. Un vertice di taglio è una clique separante di dimensione 1.

::: proposition prop:vcol-critical-no-cut (Nessuna clique separante) {lean="none: Mathlib has no critical graphs; to glue colorings over a clique is long"}
Un grafo $k$-critico non ha clique separanti. In particolare, un grafo $k$-critico con $k \ge 3$ è 2-connesso.
:::

::: proof
Sia $S$ una clique di un grafo $k$-critico $G$ tale che $G - S$ non sia connesso. Dividi le componenti di $G - S$ in due gruppi non vuoti con insiemi di vertici $A$ e $B$. Sia $G_1 = G[A \cup S]$ e $G_2 = G[B \cup S]$. Ciascun $G_i$ omette un vertice di $G$, quindi ha una colorazione propria $c_i$ con $k - 1$ colori. I vertici di $S$ sono adiacenti a due a due, quindi ricevono colori diversi sia in $c_1$ che in $c_2$. Rinomina i colori di $c_2$ in modo che $c_2(s) = c_1(s)$ per ogni $s \in S$. Nessun arco di $G$ unisce $A$ a $B$, quindi $c_1$ e $c_2$ insieme danno una colorazione propria di $G$ con $k - 1$ colori. Questo è impossibile.

Per la seconda affermazione, un vertice di taglio è una clique separante di dimensione 1.
:::

## Connettività per archi

Un grafo $k$-critico è anche difficile da tagliare per archi [@dirac1952b]. La dimostrazione unisce due colorazioni attraverso un taglio, e il teorema di Kőnig fa corrispondere i loro colori.

::: theorem thm:vcol-dirac-edge-connected (Teorema di Dirac sulla connettività per archi) {lean="none: needs critical graphs and edge cuts; the proof is long"}
Ogni grafo $k$-critico con $k \ge 2$ è $(k - 1)$-connesso per archi.
:::

::: proof
Sia $G$ un grafo $k$-critico, e supponi che un insieme $F$ di al più $k - 2$ archi disconnetta $G$. Sia $X$ l'insieme dei vertici di una componente di $G - F$ e $Y = V(G) \setminus X$. Entrambi sono non vuoti, e ogni arco tra $X$ e $Y$ appartiene a $F$. I grafi $G[X]$ e $G[Y]$ sono sottografi propri, quindi ammettono colorazioni proprie con i colori $1, \dots, k - 1$. Siano $X_1, \dots, X_{k-1}$ e $Y_1, \dots, Y_{k-1}$ le loro classi di colore, alcune forse vuote.

Vogliamo una permutazione $\pi$ dei colori tale che nessun arco di $F$ unisca $X_i$ a $Y_{\pi(i)}$. Allora il colore $i$ su $X_i$ e il colore $i$ su $Y_{\pi(i)}$ danno una colorazione propria di $G$ con $k - 1$ colori, una contraddizione. Sia $H$ il grafo bipartito con lati $\{X_1, \dots, X_{k-1}\}$ e $\{Y_1, \dots, Y_{k-1}\}$, con $X_i$ adiacente a $Y_j$ quando nessun arco di $F$ unisce $X_i$ a $Y_j$. Ci serve un accoppiamento perfetto di $H$.

Ogni arco di $F$ esclude al più una coppia $(X_i, Y_j)$, quindi al più $k - 2$ coppie non sono archi di $H$. Supponi che $H$ non abbia un accoppiamento perfetto. Per il teorema di Kőnig (@thm:konig), $H$ ha una copertura di vertici con $a$ vertici nel lato $X$ e $b$ nel lato $Y$, dove $a + b \le k - 2$. Le $k - 1 - a \ge 1$ classi $X_i$ fuori dalla copertura e le $k - 1 - b \ge 1$ classi $Y_j$ fuori dalla copertura non hanno archi di $H$ tra loro. Quindi almeno
$$ (k - 1 - a)(k - 1 - b) \ge (k - 1 - a) + (k - 1 - b) - 1 = 2k - 3 - (a + b) \ge k - 1 $$
coppie non sono archi di $H$. Qui abbiamo usato $st \ge s + t - 1$ per $s, t \ge 1$, che equivale a $(s - 1)(t - 1) \ge 0$. Questo contraddice la stima $k - 2$.
:::

La stima è esatta per $K_k$, che è $(k - 1)$-connesso per archi ma non $k$-connesso per archi.

## La struttura dei grafi critici

Enunciamo altri due teoremi senza dimostrazione. Il primo riguarda i vertici di grado minimo $k - 1$. Un [albero di Gallai]{.idx} è un grafo connesso in cui ogni blocco è un grafo completo o un ciclo dispari.

::: theorem thm:vcol-gallai-low (Teorema di Gallai sui vertici di grado minimo) {lean="none: needs Gallai trees and list coloring; the proof is long"}
Sia $G$ un grafo $k$-critico con $k \ge 4$, e sia $L$ l'insieme dei vertici di grado $k - 1$. Allora ogni componente di $G[L]$ è un albero di Gallai.
:::

T. Gallai dimostrò questo risultato nel 1963 [@gallai1963]. I blocchi sono quelli del teorema di Brooks.

Il secondo teorema costruisce tutti i grafi con $\chi \ge k$. Siano $G_1$ e $G_2$ grafi disgiunti, con un arco $x_1 y_1$ di $G_1$ e un arco $x_2 y_2$ di $G_2$. L'[unione di Hajós]{.idx} di $G_1$ e $G_2$ toglie i due archi, fonde $x_1$ e $x_2$ in un unico vertice, e aggiunge l'arco $y_1 y_2$. La @fig:vcol-hajos mostra l'unione di due copie di $K_4$.

::: figure fig:vcol-hajos {fig=d3-vcol-hajos width=0.8}
L'unione di Hajós di due copie di $K_4$. (a) Le copie condividono il vertice $x$, e gli archi tratteggiati $x y_1$ e $x y_2$ vengono tolti. (b) Il nuovo arco $y_1 y_2$ completa l'unione. Il risultato è il fuso di Moser, con 7 vertici e 11 archi. È 4-critico.
:::

::: proposition prop:vcol-hajos-join (L'unione conserva $k$ colori) {lean="none: Mathlib has no Hajós join; the proof is long"}
Se $\chi(G_1) \ge k$ e $\chi(G_2) \ge k$, allora la loro unione di Hajós $G$ soddisfa $\chi(G) \ge k$.
:::

::: proof
Supponi che $G$ abbia una colorazione propria $c$ con $k - 1$ colori, e sia $x$ il vertice fuso. La restrizione di $c$ alla parte che proviene da $G_1$ è una colorazione propria di $G_1 - x_1 y_1$. Se fosse $c(x) \ne c(y_1)$, sarebbe una colorazione propria di $G_1$ con $k - 1$ colori. Quindi $c(x) = c(y_1)$. Allo stesso modo, $c(x) = c(y_2)$. Allora $c(y_1) = c(y_2)$, ma $y_1 y_2$ è un arco.
:::

::: theorem thm:vcol-hajos (Teorema di Hajós) {lean="none: Hajós's theorem is not in Mathlib; the proof is long"}
Un grafo ha numero cromatico almeno $k$ se e solo se contiene un sottografo che si può costruire da copie di $K_k$ con unioni di Hajós e fusioni di due vertici non adiacenti in un unico vertice.
:::

G. Hajós dimostrò questo risultato nel 1961 [@hajos1961]. La direzione «se» segue dalla @prop:vcol-hajos-join, poiché la fusione di due vertici non adiacenti non può abbassare $\chi$. La direzione «solo se» è la parte difficile.

::: check chk:vcol-critical
1. Dimostra che $C_5$ con un vertice in più adiacente a due vertici consecutivi del ciclo non è 3-critico.
2. Quali grafi sono 3-critici e 3-regolari?
3. Perché il fuso di Moser ha $\chi = 4$? Usa la @prop:vcol-hajos-join.
:::
