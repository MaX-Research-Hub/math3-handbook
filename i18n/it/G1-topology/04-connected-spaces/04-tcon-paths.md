---
title: Cammini
source: content/G1-topology/04-connected-spaces/04-tcon-paths.md
source_hash: "e5d14367"
translator: agent
reviewed_by: ""
---

Un cammino in uno spazio topologico $X$ è un'applicazione continua $\gamma \colon [0, 1] \to X$. Unisce il suo punto iniziale $\gamma(0)$ al suo punto finale $\gamma(1)$. Questa è la @def:mcon-path-connected con uno spazio topologico al posto di uno spazio metrico.

::: definition def:tcon-path-connected (Spazio connesso per archi)
Uno spazio topologico $X$ è **connesso per archi** quando due punti qualsiasi di $X$ sono uniti da un cammino in $X$.
:::

::: lean def:tcon-path-connected
:::

Ogni sottoinsieme convesso di $\mathbb{R}^n$ è connesso per archi, con i segmenti. Lo spazio di Sierpiński $\{ 0, 1 \}$, con gli insiemi aperti $\varnothing$, $\{ 1 \}$ e $\{ 0, 1 \}$, è connesso per archi. L'applicazione $\gamma$ con $\gamma(0) = 0$ e $\gamma(t) = 1$ per $t > 0$ è continua, poiché $\gamma^{-1}(\{ 1 \}) = (0, 1]$ è aperto in $[0, 1]$.

::: definition def:tcon-path-component (Componente per archi)
Sia $X$ uno spazio topologico. Per $x, y \in X$, scrivi $x \simeq y$ quando un cammino in $X$ unisce $x$ a $y$. Le classi di questa relazione sono le **componenti per archi** di $X$.
:::

::: lean def:tcon-path-component
:::

La relazione è una relazione di equivalenza (@exr:tcon-path-relation). Un cammino costante unisce $x$ a $x$, il cammino $t \mapsto \gamma(1 - t)$ percorre $\gamma$ in senso inverso, e due cammini con un estremo comune si uniscono con il lemma di incollamento (@thm:tmap-pasting).

::: theorem thm:tcon-paths (Cammini e connessione)
1. Uno spazio connesso per archi è connesso.
2. Ogni componente per archi di $X$ è contenuta in una componente di $X$.
3. L'immagine continua di uno spazio connesso per archi è connessa per archi.
:::

::: proof
Per la parte 1, sia $X$ connesso per archi e non vuoto, e fissa $a \in X$. Per ogni $x \in X$ un cammino $\gamma_x$ unisce $a$ a $x$, e la sua immagine è connessa per il @thm:tcon-image, poiché $[0, 1]$ è connesso. Tutte queste immagini contengono $a$, e la loro unione è $X$, quindi $X$ è connesso per il @thm:tcon-union. Ne segue la parte 2, poiché una componente per archi è connessa per archi. Per la parte 3, se $\gamma$ unisce $x$ a $y$ in $X$, allora $f \circ \gamma$ unisce $f(x)$ a $f(y)$.
:::

::: lean thm:tcon-paths
:::

Il viceversa della parte 1 non vale. La curva sinusoidale del topologo della @fig:tcon-opening è connessa ma non connessa per archi (@prop:mcon-sine-curve). Le sue componenti per archi sono il grafico $G$ e il segmento $J$, e l'unica componente è l'intero spazio. La componente per archi $G$ non è chiusa. Quindi le componenti per archi, a differenza delle componenti, possono non essere chiuse.

Lo spazio pettine dà un secondo esempio, con una lezione diversa. Sia $B = [0, 1] \times \{ 0 \}$, la base, e siano $T_0 = \{ 0 \} \times [0, 1]$ e $T_n = \{ 1/n \} \times [0, 1]$ per $n \ge 1$, i denti. Lo spazio pettine è $K = B \cup T_0 \cup \bigcup_{n \ge 1} T_n$.

::: proposition prop:tcon-comb (Lo spazio pettine)
1. Lo spazio pettine $K$ è connesso per archi.
2. Il pettine ridotto $D = K \setminus (\{ 0 \} \times (0, 1))$ è connesso ma non connesso per archi.
:::

::: proof
Per la parte 1, ogni punto di $K$ appartiene a un dente, e il dente scende fino alla base. Quindi un cammino che scende lungo il dente e poi lungo la base lo unisce a $(0, 0)$. Per la parte 2, $D = A \cup \{ (0, 1) \}$ con $A = B \cup \bigcup_{n \ge 1} T_n$. Questo è lo spazio $C$ dell'@exr:mcon-comb, che mostra che $A$ è connesso per archi, che $D$ è connesso e che nessun cammino in $D$ unisce $(0, 1)$ a un punto di $A$.
:::

La @fig:tcon-comb mostra tutti e due gli spazi. Le componenti per archi di $D$ sono $\{ (0, 1) \}$ e $A$.

::: figure fig:tcon-comb {fig=g1-tcon-comb width=0.95}
(a) Lo spazio pettine $K$: la base, il dente $T_0$ in $0$ e i denti $T_n$ in $1/n$. Un cammino scende lungo un dente e poi lungo la base. (b) Il pettine ridotto $D$: del dente $T_0$ restano solo i due estremi. Nessun cammino esce dal punto $(0, 1)$.
:::

::: check chk:tcon-paths
1. Dimostra che la circonferenza $S^1$ è connessa per archi.
2. L'unione dei due assi del piano è connessa per archi? E l'unione delle due semirette aperte $\{ (x, 0) : x > 0 \}$ e $\{ (0, y) : y > 0 \}$?
3. Dimostra che uno spazio connesso per archi con due o più punti non è discreto.
:::
