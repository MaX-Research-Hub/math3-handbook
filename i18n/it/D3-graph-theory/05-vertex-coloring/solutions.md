---
title: Soluzioni
source: content/D3-graph-theory/05-vertex-coloring/solutions.md
source_hash: "fb851ecd"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:vcol-degeneracy
1. $K_n$ è $(n - 1)$-regolare, quindi la sua degenerazione è $n - 1$ e $\operatorname{col}(K_n) = n$. La ruota $W_n$ ha $\delta = 3$, e ogni sottografo indotto ha un vertice del bordo di grado al più 3, quindi la sua degenerazione è 3 e $\operatorname{col} = 4$. Il grafo di Petersen è 3-regolare: degenerazione 3 e $\operatorname{col} = 4$, mentre $\chi = 3$.
2. In un ordine con il più piccolo per ultimo ogni vertice ha al più $d$ vicini precedenti, e ogni arco è contato una volta, al suo estremo successivo.
3. Tre: il punto $3.5$ appartiene a tre intervalli, nessun punto appartiene a quattro, e la @prop:vcol-interval si applica.
:::

::: answer chk:vcol-brooks
1. Solo $y$ e $z$ non adiacenti possono condividere un colore, e questo risparmia un colore in $x$. Ogni vertice diverso da $x$ ha bisogno di un vicino successivo, lungo un cammino verso $x$ che evita $y$ e $z$.
2. Con i lati $\{a_1, a_2, a_3\}$ e $\{b_1, b_2, b_3\}$, prendi $x = a_1$, $y = b_1$, $z = b_2$. L'ordine $b_1, b_2, a_2, a_3, b_3, a_1$ dà i colori $1, 1, 2, 2, 1, 2$.
3. I cicli dispari sono esclusi nel caso $\Delta \le 2$. I grafi completi sono esclusi nel lemma, che richiede un vertice con due vicini non adiacenti.
:::

::: answer chk:vcol-mycielski
1. Il grafo $M(K_2)$ ha gli archi $v_1 v_2$, $u_1 v_2$, $u_2 v_1$, $u_1 w$ e $u_2 w$. Formano il ciclo $v_1 v_2 u_1 w u_2 v_1$.
2. Il grafo $M(K_1)$ ha i vertici $v_1$, $u_1$ e $w$ e il singolo arco $u_1 w$. Il suo numero di clique è 2, mentre $\omega(K_1) = 1$. La dimostrazione della proprietà sulla clique stima una clique che contiene $w$ con $2 \le \omega(G)$, e ciò richiede un arco in $G$.
3. Il grafo $M(C_5)$ ha 11 vertici e 20 archi, quindi $M(M(C_5))$ ha $2 \cdot 11 + 1 = 23$ vertici e $3 \cdot 20 + 11 = 71$ archi.
:::

::: answer chk:vcol-erdos-girth
1. Nella stima $\mathbb{P}(X \ge n/2) \le 2g \, n^{\theta g - 1}$. Tende a 0 solo se $\theta g < 1$.
2. Un insieme indipendente di $G - F$ per un insieme $F$ di archi può non essere indipendente in $G$. Quindi togliere archi può rendere grande $\alpha$, e la stima di $\chi$ si perde. Se invece si tolgono vertici, ogni insieme indipendente di $G'$ è indipendente in $G$.
3. La dimostrazione richiede un grafo che eviti entrambi gli eventi sfavorevoli. La probabilità che uno di essi si verifichi è al più la somma delle due probabilità, quindi questa somma deve essere minore di 1.
:::

::: answer chk:vcol-critical
1. Il grafo richiede tre colori a causa di $C_5$, e tre colori bastano: il nuovo vertice evita i due colori dei suoi vicini. Il suo sottografo proprio $C_5$ ha anch'esso $\chi = 3$, quindi il grafo non è 3-critico.
2. Nessuno. I grafi 3-critici sono i cicli dispari, che sono 2-regolari.
3. È l'unione di Hajós di due copie di $K_4$, quindi $\chi \ge 4$ per la @prop:vcol-hajos-join. Ha $\Delta = 4$ e non è completo, quindi $\chi \le 4$ per il teorema di Brooks.
:::

::: answer chk:vcol-chromatic-polynomial
1. $P(K_{1,3}, k) = k (k - 1)^3$, come per ogni albero. In $K_4 - e$, i due vertici di grado 3 ammettono $k (k - 1)$ colorazioni e gli altri $k - 2$ ciascuno, quindi $P = k (k - 1)(k - 2)^2$.
2. No. Ha $n = 4$, $m = 3$ e $c_1 = 0$, quindi per l'@exr:vcol-components il grafo ha almeno due componenti. Allora è un triangolo e un vertice, con polinomio $k^4 - 3k^3 + 2k^2$.
3. $P(C_4, -1) = 14$: tutte le 16 orientazioni tranne i due cicli orientati.
:::

::: answer chk:vcol-perfect
1. Il bordo di $W_5$ è un $C_5$ indotto, quindi $W_5$ non è perfetto. $W_6$ è perfetto: un sottografo indotto senza il mozzo è bipartito, e uno con il mozzo è il mozzo unito a un grafo bipartito $H'$, con $\chi = \omega(H') + 1 = \omega$.
2. Le foglie, poiché due vicini di un vertice non sono mai adiacenti. L'inverso di un ordine di visita in ampiezza è un ordine di eliminazione perfetta.
3. Se $uv$ e $vw$ sono archi e $v$ è simpliciale, allora $uw$ è un arco. Quindi in una componente non ci sono due vertici a distanza 2, e ogni componente è completa.
:::

## Esercizi

::: solution exr:vcol-degeneracy-small
L'ottaedro è 4-regolare: degenerazione 4, $\operatorname{col} = 5$, e $\chi = 3$ con le coppie di vertici opposti come classi di colore. In un sottografo della griglia, il vertice più in alto della prima colonna ha al più due vicini, e la griglia contiene un 4-ciclo: degenerazione 2, $\operatorname{col} = 3$, $\chi = 2$. Per l'@ex:vcol-degeneracy-values, $K_{3,5}$ ha degenerazione 3, $\operatorname{col} = 4$ e $\chi = 2$.
:::

::: solution exr:vcol-mycielski-path
Il grafo $M(P_3)$ ha $2 \cdot 3 + 1 = 7$ vertici e $3 \cdot 2 + 3 = 9$ archi: $v_1 v_2$, $v_2 v_3$, $u_1 v_2$, $u_2 v_1$, $u_2 v_3$, $u_3 v_2$ e $u_1 w$, $u_2 w$, $u_3 w$. Per il @thm:vcol-mycielski, $\chi = 3$ e $\omega = 2$. Il ciclo $w u_1 v_2 v_1 u_2 w$ ha lunghezza 5.
:::

::: solution exr:vcol-poly-small
In $K_4 - e$, sia $f$ l'arco che unisce i due vertici di grado 3. Allora $(K_4 - e) - f = C_4$ e $(K_4 - e)/f$ è un cammino con 3 vertici, quindi
$$ P(K_4 - e, k) = k (k - 1)(k^2 - 3k + 3) - k (k - 1)^2 = k (k - 1)(k - 2)^2 . $$
Nel grafo farfalla, sia $f$ un arco che non tocca il vertice comune. Allora $P = k (k - 1)^3 (k - 2) - k (k - 1)^2 (k - 2) = k (k - 1)^2 (k - 2)^2$.
:::

::: solution exr:vcol-petersen-girth
1. Tre coppie a due a due disgiunte richiedono 6 elementi. In un 4-ciclo $A B C D$, le coppie $B \ne D$ evitano entrambe $A \cup C$, che ha almeno 3 elementi, quindi sono contenute in un insieme di 2 elementi, una contraddizione. Il ciclo $\{1,2\}, \{3,4\}, \{5,1\}, \{2,3\}, \{4,5\}$ ha lunghezza 5.
2. Un vertice, i suoi 3 vicini e gli altri 6 vicini di questi sono a due a due distinti, poiché una coincidenza chiuderebbe un ciclo di lunghezza al più 4.
:::

::: solution exr:vcol-edges-bound
Sia $d = \max_H \delta(H)$, e sia $H$ un sottografo che lo raggiunge. Allora $H$ ha almeno $d + 1$ vertici di grado almeno $d$, quindi $m \ge d (d + 1)/2$. Con $x = d + 1 \ge \chi(G)$, si ha $x (x - 1)/2 \le m$, da cui $x \le \frac{1}{2} + \sqrt{2m + \frac{1}{4}}$. Per $K_n$ il secondo membro è $\frac{1}{2} + (n - \frac{1}{2}) = n = \chi$. L'uguaglianza richiede $\chi = d + 1$ e $m = d(d + 1)/2$, quindi $G$ è $K_{d+1}$ insieme a vertici isolati.
:::

::: solution exr:vcol-critical-connected
1. Il numero cromatico di un'unione disgiunta è il massimo tra quelli delle sue parti, quindi una parte sarebbe un sottografo proprio con $\chi = k$.
2. Entrambi sono sottografi propri, quindi $\chi \le k - 1$. Un nuovo colore per $v$, o per un estremo di $e$, estende una colorazione a $G$, quindi $\chi \ge k - 1$.
3. Il grafo è connesso e non è un ciclo dispari, poiché il suo grado è $k - 1 \ge 3$. Se non fosse completo, il teorema di Brooks darebbe $\chi \le k - 1$. Quindi è $K_k$.
:::

::: solution exr:vcol-wheel-polynomial
Il mozzo prende uno dei $k$ colori. Il bordo deve evitarlo ed è un ciclo colorato con $k - 1$ colori, quindi per l'@eq:vcol-cycle-polynomial esso ha $(k - 2)^n + (-1)^n (k - 2)$ colorazioni. Per $k = 3$, il valore è $3 (1 + (-1)^n)$. Quindi $\chi(W_n) = 3$ per $n$ pari e $\chi(W_n) = 4$ per $n$ dispari. Per esempio, $P(W_5, 4) = 120$ e $P(W_6, 3) = 6$.
:::

::: solution exr:vcol-components
1. Le parti sono colorate indipendentemente.
2. Per un albero, $c_1 = (-1)^{n-1}$. Altrimenti prendi $e$ su un ciclo. Allora $G - e$ e $G/e$ sono connessi, con $n$ e $n - 1$ vertici, e $(-1)^{n-1} c_1(G) = (-1)^{n-1} c_1(G - e) + (-1)^{n-2} c_1(G/e) > 0$ per induzione.
3. Il termine di grado più basso di un prodotto è il prodotto dei termini di grado più basso, e ogni componente contribuisce $c_1 k$.
:::

::: solution exr:vcol-critical-small
1. Il programma riporta $\chi = 4$ per entrambi i grafi, e $\chi = 3$ quando si toglie un arco qualsiasi. $W_5$ ha 10 archi e il fuso ne ha 11.
2. Nessuno dei due grafi ha vertici isolati. Un sottografo proprio che contiene tutti gli archi contiene tutti i vertici, quindi è il grafo intero. Ogni altro sottografo proprio è contenuto in $G - e$ per qualche arco $e$, e $\chi(G - e) = 3$.
3. Per l'@exr:vcol-wheel-polynomial, una ruota con bordo pari ha $\chi = 3$.
:::

::: solution exr:vcol-zykov
Un nuovo vertice ha i suoi vicini in grafi $H_i$ diversi, quindi sono a due a due non adiacenti. Con gli $H_i$ privi di triangoli, questo mostra che $G$ non ha triangoli. Colora $H_i$ con $1, \dots, i$ e i nuovi vertici con $k + 1$.

Supponi che $c$ colori $G$ con $k$ colori. Il grafo $H_i$ usa almeno $i$ colori, quindi dati $x_1, \dots, x_{i-1}$ con colori diversi, qualche $x_i \in H_i$ ha un colore che essi non hanno. Allora $x_1, \dots, x_k$ usano tutti i $k$ colori e il loro vicino comune non ha colori disponibili.
:::

::: solution exr:vcol-hajos-critical
Per la @prop:vcol-hajos-join, $\chi(G) \ge k$. Una colorazione di $G_i - x_i y_i$ con $k - 1$ colori dà a $x_i$ e $y_i$ lo stesso colore. Fai coincidere i colori in $x$ e dai a $y_2$ un nuovo colore: quindi $\chi(G) = k$.

Sia $f$ un arco. Se $f = y_1 y_2$, le due colorazioni con $k - 1$ colori si combinano. Se $f$ proviene da $G_1$, colora $G_1 - f$ con $k - 1$ colori, in modo che $x$ e $y_1$ siano diversi, e $G_2 - x_2 y_2$ in modo che $x$ e $y_2$ coincidano. Quindi $\chi(G - f) \le k - 1$. Nessun vertice di $G$ è isolato, poiché $\delta(G_i) \ge 2$, quindi gli archi bastano come nell'@exr:vcol-critical-small.
:::

::: solution exr:vcol-chordal-polynomial
1. Colora $v_n, \dots, v_1$ in quest'ordine. I vicini colorati di $v_i$ sono i suoi $d_i$ vicini successivi, che formano una clique e hanno quindi $d_i$ colori diversi. Quindi $v_i$ ha $k - d_i$ scelte.
2. I valori $d_i$ sono $0, 1, 1, 2, 2, 2, 2, 3$, quindi $P(G, k) = k (k - 1)^2 (k - 2)^4 (k - 3)$, come conferma il programma.
3. $P(C_4, k) = k (k - 1)(k^2 - 3k + 3)$ ha radici non reali.
:::

::: solution exr:vcol-interval-chordal
1. Se $J = [a', b']$ incontra $I = [a, b]$ e $b \le b'$, allora $J$ contiene $b$. Quindi i vicini di $I$ formano una clique. I sottografi indotti dei grafi di intervalli sono grafi di intervalli, quindi questo dà un ordine di eliminazione perfetta.
2. Un albero è cordale. Sia $c$ il centro, $m_1, m_2, m_3$ i suoi vicini e $\ell_2$ la foglia in $m_2$. Gli intervalli dei $m_i$ sono disgiunti; diciamo che $m_2$ sta tra gli altri due. L'intervallo di $c$ incontra quelli di $m_1$ e $m_3$, quindi contiene quello di $m_2$. Allora $\ell_2$ incontra $c$, il che è falso.
:::

::: solution exr:vcol-brooks-paper
Sia $H$ una componente di $G$. Se $\Delta(H) < \Delta$, l'algoritmo goloso colora $H$ con al più $\Delta$ colori. Se $\Delta(H) = \Delta \ge 3$, allora $H$ non è un ciclo dispari e non è completo, poiché un grafo completo di grado $\Delta$ è $K_{\Delta+1}$. Per il @thm:vcol-brooks, $\chi(H) \le \Delta$. Le componenti possono condividere i colori. Per $\Delta = 2$, il ciclo $C_5$ non contiene $K_3$ e ha $\chi = 3$.
:::

::: solution exr:vcol-lovasz-paper
1. Ogni vertice $v \ne x$ di $G - y - z$ ha il suo genitore come vicino successivo, quindi al più $\Delta - 1$ vicini sono colorati prima di esso. La radice $x$ viene per ultima, e $y, z$ condividono un colore.
2. Fai una visita da un vertice qualsiasi $r$. Un vertice $z$ a distanza 2, attraverso $x$, dà $y = r$. Altrimenti $r$ è adiacente a tutti i vertici, e un vertice $y$ di grado minore di $n - 1$ ha un non-vicino $z$; prendi $x = r$. Una seconda visita costruisce $T$.
:::

::: solution exr:vcol-mycielski-critical
Per il @thm:vcol-mycielski, $\chi(M(G)) = k + 1$. Poiché $M(G)$ non ha vertici isolati, basta colorare $M(G) - f$ con $k$ colori per ogni arco $f$. In ogni caso qui sotto, $c$ colora un sottografo di $G$ con $1, \dots, k - 1$.

*L'arco $u_i w$.* Sia $c$ una colorazione di $G - v_i$. Dai a $v_j$ e $u_j$ il colore $c(v_j)$ per $j \ne i$, e dai a $v_i$, $u_i$ e $w$ il colore $k$. Questi tre sono a due a due non adiacenti in $M(G) - f$.

*L'arco $v_i v_j$.* Sia $c$ una colorazione di $G - f$, quindi $c(v_i) = c(v_j) = a$. Dai a $v_l$ il colore $c(v_l)$. Dai a $u_l$ il colore $k$ se $c(v_l) = a$, e $c(v_l)$ altrimenti, e dai a $w$ il colore $a$.

*L'arco $u_i v_j$.* Sia $c$ una colorazione di $G - v_i v_j$. Dai a $v_i$ il colore $k$, agli altri $v_l$ il colore $c(v_l)$, a ogni $u_l$ il colore $c(v_l)$, e a $w$ il colore $k$. Un arco $u_l v_m$ di $M(G) - f$ ha $m = i$, oppure proviene da un arco $v_l v_m$ di $G - v_i v_j$.

Il programma conferma che il grafo di Grötzsch ha $\chi = 3$ quando si toglie uno qualsiasi dei suoi 20 archi.
:::

::: solution exr:vcol-erdos-independence
Fissa $\theta < 1/3$ con $1 - \theta < 2/3 + \varepsilon$. Applica la dimostrazione con $g = 3$ e $n = 2N$. Per $N$ abbastanza grande essa dà un grafo $G'$ privo di triangoli con più di $N$ vertici e
$$ \alpha(G') < a \le 3 (2N)^{1 - \theta} \ln (2N) + 1 . $$
Prendi $N$ dei suoi vertici. Il sottografo indotto è privo di triangoli, e il suo numero di indipendenza è al più $\alpha(G')$. Poiché $1 - \theta < 2/3 + \varepsilon$, la stima è minore di $N^{2/3 + \varepsilon}$ per $N$ abbastanza grande.
:::

::: solution exr:vcol-dirac-small
Se $\chi(G) = n - 1$, allora $\overline{G}$ ha un arco. Due disgiunti sugli archi $ab, cd$ di $\overline{G}$ darebbero le classi di colore $\{a, b\}$ e $\{c, d\}$, e un triangolo darebbe una classe di dimensione 3. In entrambi i casi $\chi \le n - 2$. Quindi gli archi di $\overline{G}$ si incontrano a due a due e non formano un triangolo: formano una stella con un centro $x$.

Sia $G$ un grafo $k$-critico con $k + 1$ vertici. Allora $\overline{G} - x$ non ha archi, quindi $G - x = K_k$ è un sottografo proprio con $\chi = k$, una contraddizione. La ruota $W_5$ è 4-critica con 6 vertici.
:::
