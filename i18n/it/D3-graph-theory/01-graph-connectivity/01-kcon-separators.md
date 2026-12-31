---
title: Insiemi separanti e connettività
source: content/D3-graph-theory/01-graph-connectivity/01-kcon-separators.md
source_hash: "1ddcf916"
translator: agent
reviewed_by: ""
---

Un grafo $G$ è [[connected-graph|connesso]] quando ogni coppia di vertici è unita da una passeggiata (@def:connected). Per misurare quanto è ben connesso, contiamo i vertici o gli archi che bisogna togliere per disconnetterlo. Per un insieme $S$ di vertici, $G - S$ è il grafo che resta quando si tolgono i vertici di $S$ e tutti i loro archi. Per un insieme $F$ di archi, $G - F$ tiene tutti i vertici e perde gli archi di $F$.

## Connettività

::: definition def:kcon-separating-set (Insieme separante)
Un insieme $S \subseteq V(G)$ è un **insieme separante** di $G$ quando $G - S$ ha più di una [[connected-component|componente]]. Per due vertici $x$ e $y$ esterni a $S$, l'insieme $S$ [separa]{.idx} $x$ da $y$ quando $x$ e $y$ appartengono a componenti diverse di $G - S$.
:::

::: lean def:kcon-separating-set
:::

Un insieme che separa $x$ da $y$ incontra ogni cammino da $x$ a $y$, e vale anche il viceversa. Se $x$ e $y$ sono adiacenti, nessun insieme di altri vertici li separa. Nella @fig:kcon-opening l'insieme $\{d\}$ separa $a$ da $e$, e $\{a, c\}$ separa $b$ da $d$.

::: definition def:kcon-connectivity (Connettività)
La **connettività** $\kappa(G)$ di un grafo $G$ è la minima cardinalità di un insieme $S \subseteq V(G)$ tale che $G - S$ sia disconnesso o abbia un solo vertice.
:::

::: lean def:kcon-connectivity
:::

La seconda opzione serve per i grafi completi. Nessun insieme di vertici disconnette $K_n$, poiché $K_n - S$ è di nuovo un grafo completo, e $K_n$ si riduce a un vertice quando se ne tolgono $n - 1$. Quindi $\kappa(K_n) = n - 1$. Ogni altro grafo $G$ ha due vertici $x, y$ non adiacenti, e $V(G) \setminus \{x, y\}$ li separa. Quindi $\kappa(G) \le n - 2$, e $\kappa(G)$ è la minima cardinalità di un insieme separante.

::: definition def:kcon-k-connected (Grafo k-connesso)
Un grafo $G$ è un **grafo k-connesso** quando ha più di $k$ vertici e $G - S$ è connesso per ogni insieme $S$ di meno di $k$ vertici.
:::

::: lean def:kcon-k-connected
:::

Quindi $G$ è $k$-connesso esattamente quando $\kappa(G) \ge k$, e $\kappa(G)$ è il più grande $k$ per cui $G$ è $k$-connesso. Un grafo è 2-connesso quando ha almeno tre vertici e togliere un vertice qualsiasi non lo disconnette.

## Connettività per archi

Le strade possono chiudere come le città. Per un insieme $X$ di vertici con $\varnothing \ne X \ne V(G)$, il [taglio per archi]{.idx} $[X, \overline{X}]$ è l'insieme degli archi con un estremo in $X$ e l'altro estremo nel complemento $\overline{X} = V(G) \setminus X$. Senza $[X, \overline{X}]$ non resta nessun arco tra $X$ e $\overline{X}$, quindi disconnette $G$.

::: definition def:kcon-edge-connectivity (Connettività per archi)
La **connettività per archi** $\kappa'(G)$ di un grafo $G$ con almeno due vertici è la minima cardinalità di un insieme $F$ di archi tale che $G - F$ sia disconnesso. Un grafo è un **grafo k-connesso per archi** quando ha almeno due vertici e $G - F$ è connesso per ogni insieme $F$ di meno di $k$ archi.
:::

::: lean def:kcon-edge-connectivity
:::

Un insieme minimo $F$ che disconnette $G$ è un taglio per archi: se $X$ è l'insieme dei vertici di una componente di $G - F$, allora $[X, \overline{X}] \subseteq F$, e l'uguaglianza vale per la scelta di $F$. Un [[bridge|ponte]] è un taglio per archi di cardinalità 1, quindi un grafo connesso con almeno due vertici è 2-connesso per archi esattamente quando non ha ponti.

## Disuguaglianza di Whitney

Sia $\delta(G)$ il grado minimo. Gli archi incidenti a un vertice di grado $\delta(G)$ formano un taglio per archi, e toglierli lascia quel vertice isolato. Quindi $\kappa'(G) \le \delta(G)$ quando $G$ ha almeno due vertici. Un taglio di vertici non è mai più grande di un taglio per archi, come dice il prossimo teorema, di Whitney [@whitney1932].

::: theorem thm:kcon-whitney-inequality (Disuguaglianza di Whitney)
Ogni grafo $G$ con almeno due vertici soddisfa
$$ \kappa(G) \le \kappa'(G) \le \delta(G) . $$ {#eq:kcon-whitney}
:::

::: proof
La seconda disuguaglianza è stata dimostrata sopra. Per la prima, sia $[X, \overline{X}]$ un taglio per archi di cardinalità $k = \kappa'(G)$. Se ogni vertice di $X$ è adiacente a ogni vertice di $\overline{X}$, allora $k = a(n - a)$ con $a = \lvert X \rvert$, e $a(n - a) - (n - 1) = (a - 1)(n - a - 1) \ge 0$. Quindi $k \ge n - 1 \ge \kappa(G)$.

Altrimenti esistono $x \in X$ e $y \in \overline{X}$ non adiacenti. Costruisci un insieme $S$ con un vertice per ogni arco del taglio. Per un arco che esce da $x$ prendi il suo estremo in $\overline{X}$, e per ogni altro arco prendi il suo estremo in $X$. Allora $\lvert S \rvert \le k$. Né $x$ né $y$ appartengono a $S$, poiché $xy$ non è un arco. Un cammino da $x$ a $y$ attraversa il taglio con un arco $uv$ con $u \in X$, e $u \in S$ se $u \ne x$, mentre $v \in S$ se $u = x$. Quindi $S$ separa $x$ da $y$, e $\kappa(G) \le \lvert S \rvert \le k$.
:::

::: lean thm:kcon-whitney-inequality
:::

Entrambe le disuguaglianze possono essere strette. Nel grafo della @fig:kcon-whitney-strict, il vertice $v$ è da solo un insieme separante, quindi $\kappa = 1$. Ogni taglio per archi ha almeno due archi, quindi $\kappa' = 2$, e $\delta = 3$.

::: figure fig:kcon-whitney-strict {fig=d3-kcon-whitney-strict width=0.8}
Due copie di $K_4$ e un vertice $v$ con due vicini in ciascuna. Senza $v$ il grafo è disconnesso, quindi $\kappa = 1$. Gli archi tratteggiati formano un taglio per archi minimo, quindi $\kappa' = 2$. Ogni vertice ha grado almeno 3, quindi $\delta = 3$.
:::

## Alcuni valori

::: example
Il ciclo $C_n$ resta connesso quando si toglie un vertice, e due vertici non adiacenti su di esso lo separano. Quindi $\kappa(C_n) = 2$, anche per $C_3 = K_3$, e la disuguaglianza di Whitney dà $\kappa'(C_n) = 2$. Il cammino $P_n$ con $n \ge 3$ ha $\kappa(P_n) = \kappa'(P_n) = 1$.
:::

::: example
Sia $G = K_{m,n}$ con $1 \le m \le n$ e $n \ge 2$, con le parti $A$ e $B$. Se $S$ non contiene $a \in A$ e $b \in B$, allora $G - S$ è connesso, poiché ogni vertice è adiacente a $a$ o a $b$. Perciò un insieme separante contiene $A$ oppure $B$, e $A$ separa i vertici di $B$. Quindi $\kappa(K_{m,n}) = m$, e $\kappa'(K_{m,n}) = m$ per l'@eq:kcon-whitney, poiché $\delta = m$.
:::

Per l'[[hypercube-graph|ipercubo]] $Q_d$ e per il [[petersen-graph|grafo di Petersen]] la disuguaglianza dà $\kappa(Q_d) \le d$ e $\kappa \le 3$. In entrambi i casi vale l'uguaglianza. La Sezione 5 lo dimostra per il grafo di Petersen, e l'@exr:kcon-cube per $Q_d$. Un computer può provare tutti gli insiemi $S$ in ordine di cardinalità, ma sono circa $2^n$ prove.

::: check chk:kcon-separators
1. Trova $\kappa$ e $\kappa'$ del grafo formato da due triangoli con un vertice in comune.
2. Trova $\kappa(Q_3)$ provando gli insiemi di due vertici: perché nessuno di questi insiemi disconnette $Q_3$?
3. Perché un grafo $k$-connesso ha almeno $k + 1$ vertici e almeno $k(k + 1)/2$ archi?
:::
