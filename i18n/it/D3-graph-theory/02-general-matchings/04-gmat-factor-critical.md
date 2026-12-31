---
title: Grafi fattor-critici
source: content/D3-graph-theory/02-general-matchings/04-gmat-factor-critical.md
source_hash: "178c6715"
translator: agent
reviewed_by: ""
---

Nella @fig:gmat-opening ogni componente dispari ha un vertice di troppo per avere un accoppiamento perfetto, e si può togliere uno qualsiasi dei suoi vertici. Questi grafi sono i mattoni del teorema strutturale della @sec:gmat-gallai-edmonds.

## Grafi fattor-critici e orecchie dispari

::: definition def:gmat-factor-critical (Grafo fattor-critico)
Un grafo $G$ è **fattor-critico** quando $G - v$ ha un accoppiamento perfetto per ogni vertice $v$ di $G$.
:::

::: lean def:gmat-factor-critical
:::

Il grafo $K_1$, i cicli dispari e i grafi completi $K_{2k+1}$ sono fattor-critici. Un grafo fattor-critico ha un numero dispari di vertici. È anche connesso. Se $G$ avesse due componenti $K$ e $L$, allora $G - v$ con $v \in K$ avrebbe $\lvert L \rvert$ pari, e $G - u$ con $u \in L$ avrebbe $\lvert L \rvert$ dispari. Un grafo bipartito con almeno due vertici non è fattor-critico: togliendo un vertice del lato più piccolo restano due lati di dimensioni diverse.

Le orecchie descrivono questi grafi, come nel Capitolo 1 descrivono i grafi 2-connessi. Ricorda dalla @def:kcon-ear-decomposition che un'orecchia di un sottografo $H$ è un cammino con i due estremi in $H$ e i vertici interni fuori da $H$. Un'orecchia chiusa di $H$ è un ciclo con esattamente un vertice in $H$.

::: definition def:gmat-odd-ear (Decomposizione in orecchie dispari)
Una **decomposizione in orecchie dispari** di un grafo $G$ è una successione $P_0, P_1, \dots, P_k$ di sottografi la cui unione è $G$. Qui $P_0$ è un singolo vertice e ogni $P_i$ con $i \ge 1$ è un'orecchia o un'orecchia chiusa di $P_0 \cup \dots \cup P_{i-1}$ con un numero dispari di archi.
:::

::: lean def:gmat-odd-ear
:::

Un'orecchia con $\ell$ archi porta $\ell - 1$ vertici nuovi, un numero pari. Quindi un grafo con una decomposizione in orecchie dispari ha un numero dispari di vertici, e la decomposizione ha $m - n + 1$ orecchie dopo $P_0$. La @fig:gmat-odd-ears mostra una decomposizione in orecchie dispari con quattro orecchie.

::: figure fig:gmat-odd-ears {fig=d3-gmat-odd-ears width=0.45}
Una decomposizione in orecchie dispari: $P_0 = w$, l'orecchia chiusa $P_1 = w\,x\,y\,w$, l'orecchia $P_2 = x\,p\,q\,y$, l'orecchia chiusa $P_3 = w\,s\,t\,w$ e l'orecchia $P_4 = qs$. Ognuna ha un numero dispari di archi.
:::

::: theorem thm:gmat-factor-critical-ears (Teorema delle orecchie di Lovász) {lean="none: Mathlib has no odd ear decompositions; the proof is long"}
Un grafo è fattor-critico se e solo se ha una decomposizione in orecchie dispari. In tal caso per ogni vertice $w$ esiste una decomposizione in orecchie dispari con $P_0 = w$.
:::

::: proof
Aggiungere un'orecchia dispari, aperta o chiusa, a un grafo fattor-critico dà un grafo fattor-critico (@exr:gmat-factor-critical-ears). Per induzione sul numero di orecchie, un grafo con una decomposizione in orecchie dispari è fattor-critico, poiché $K_1$ lo è.

Per il viceversa, sia $G$ fattor-critico, sia $w$ un vertice e sia $M$ un accoppiamento perfetto di $G - w$. Chiama buono un sottografo $H$ quando ha una decomposizione in orecchie dispari con $P_0 = w$ e ogni arco di $M$ con un estremo in $H$ è un arco di $H$. Il sottografo $\{w\}$ è buono, poiché $w$ è libero. Sia $H$ un sottografo buono con il maggior numero di archi. Mostriamo che $H = G$.

Se un arco $uv$ di $G$ con $u, v \in H$ non appartiene a $H$, allora è un'orecchia di $H$ con un solo arco. Non appartiene a $M$, quindi $H + uv$ è buono, una contraddizione. Quindi se $H \ne G$, allora $G$ ha un vertice esterno a $H$ e, poiché $G$ è connesso, un arco $uv$ con $u \in H$ e $v \notin H$. Il vertice $v$ non è $w$, quindi $M$ lo copre. Sia $M'$ un accoppiamento perfetto di $G - v$.

Nella differenza simmetrica $M \triangle M'$ il vertice $v$ ha grado 1, poiché solo $M$ lo copre, e lo stesso vale per $w$. Ogni altro vertice ha grado 0 o 2. Quindi la componente di $v$ è un cammino $Q$ da $v$ a $w$ i cui archi appartengono alternatamente a $M$ e a $M'$. Sia $z$ il primo vertice di $Q$ in $H$. L'arco di $Q$ che entra in $z$ non appartiene a $M$, poiché $H$ è buono, quindi appartiene a $M'$. La parte di $Q$ da $v$ a $z$ inizia con un arco di $M$ e finisce con uno di $M'$, quindi ha un numero pari di archi.

Allora $P = u\,v\,Q[v, z]$ ha un numero dispari di archi, i suoi vertici interni stanno fuori da $H$, e i suoi estremi $u$ e $z$ stanno in $H$. È un'orecchia di $H$, oppure un'orecchia chiusa quando $u = z$. Ogni vertice nuovo ha il suo arco di $M$ su $P$, quindi $H \cup P$ è buono, una contraddizione.
:::

Il grafo della @fig:gmat-odd-ears è fattor-critico per il teorema. Per esempio $G - q$ ha l'accoppiamento perfetto $\{xp, wy, st\}$.

## Lemma di Gallai

Un vertice $v$ è lasciato libero da almeno un accoppiamento massimo di $G$ se e solo se $\nu(G - v) = \nu(G)$. In un grafo fattor-critico ogni vertice ha questa proprietà. Per i grafi connessi vale il viceversa. Questo lemma di Gallai fa passare dai singoli vertici alla struttura della @sec:gmat-gallai-edmonds.

::: lemma lem:gmat-gallai (Lemma di Gallai) {lean="none: Mathlib has no matching number; the proof is long"}
Sia $G$ connesso e supponi che ogni vertice di $G$ sia lasciato libero da almeno un accoppiamento massimo. Allora $G$ è fattor-critico.
:::

::: proof
Se un accoppiamento massimo lascia libero un solo vertice, allora $\nu(G) = (n - 1)/2$. Per ogni $v$, un accoppiamento massimo che lascia libero $v$ non lascia libero nessun altro vertice, quindi è un accoppiamento perfetto di $G - v$. Supponi quindi che ogni accoppiamento massimo lasci libero almeno due vertici.

Tra tutti gli accoppiamenti massimi $M$ e tutte le coppie $u, v$ di vertici lasciati liberi da $M$, scegline una con la distanza minima tra $u$ e $v$. Se $u$ e $v$ fossero adiacenti, $M + uv$ sarebbe un accoppiamento più grande, quindi la distanza è almeno 2. Sia $w$ il vicino di $u$ su un cammino minimo da $u$ a $v$. Allora $w$ è più vicino di $u$ a $v$. L'accoppiamento $M$ copre $w$, altrimenti $u$ e $w$ formerebbero una coppia più vicina.

Sia $N$ un accoppiamento massimo che lascia libero $w$, con il maggior numero possibile di archi in comune con $M$. Se $N$ lasciasse libero $u$ o $v$, allora $w$ con quel vertice formerebbe una coppia più vicina. Quindi $N$ copre $u$ e $v$. Gli accoppiamenti $M$ e $N$ lasciano liberi lo stesso numero di vertici. Due vertici lasciati liberi da $M$ sono coperti da $N$, quindi, oltre a $w$, un altro vertice $x$ è lasciato libero da $N$ e coperto da $M$.

In $M \triangle N$ il vertice $x$ ha grado 1. Quindi è un estremo di un cammino $P$ i cui archi appartengono alternatamente a $M$ e a $N$, a partire dall'arco di $M$ in $x$. Se $P$ terminasse con un arco di $M$, sarebbe un cammino aumentante per $N$, il che è impossibile. Quindi $P$ termina con un arco di $N$, in un vertice che $M$ lascia libero. Allora $P$ ha tanti archi di $M$ quanti di $N$, e $N' = N \triangle P$ è un accoppiamento massimo. Il vertice $w$ non sta su $P$: ha grado 1 e non è né $x$ né l'estremo di $P$ che $M$ lascia libero. Quindi $N'$ lascia libero $w$ e ha più archi in comune con $M$ di $N$, una contraddizione.
:::

::: check chk:gmat-factor-critical
1. Dai una decomposizione in orecchie dispari di $C_5$ e di $K_5$.
2. Trova un accoppiamento perfetto di $G - w$ e di $G - t$ per il grafo della @fig:gmat-odd-ears.
3. Un grafo ha un vertice di grado 1 e almeno tre vertici. Dimostra che non è fattor-critico.
:::
