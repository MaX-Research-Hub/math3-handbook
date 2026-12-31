---
title: Esercizi
source: content/G17-geometric-group-theory/04-hyperbolic-groups/exercises.md
source_hash: "ebb64f35"
translator: agent
reviewed_by: ""
---

::: exercise exr:hypg-cycle {level=1}
Il grafo di Cayley di $\mathbb{Z}/6$ rispetto al generatore $1$ è una circonferenza di lunghezza $6$. Dimostra che è $\delta$-iperbolico per $\delta = \frac32$ e per nessun $\delta$ più piccolo.
:::

::: exercise exr:hypg-three-words {level=1}
Siano $g = ab^2a^{-1}$, $h = aba$ e $k = ba$ in $F(a, b)$. Calcola $(g \mid h)_1$, $(h \mid k)_1$, $(g \mid k)_1$ e $(1 \mid h)_g$ dalle parole ridotte, e verifica il primo e l'ultimo con la definizione.
:::

::: exercise exr:hypg-two-words {level=1}
Usa l'algoritmo di Dehn in $\langle a, b, c, d \mid [a, b][c, d] \rangle$ per decidere quale di queste due parole di lunghezza $10$ è uguale a $1$:
$$ d\,b^{-1}c\,d\,c^{-1}d^{-1}a\,b\,a^{-1}d^{-1} , \qquad a\,b\,a^{-1}b^{-1}c\,d\,c^{-1}d\,c^{-1}d^{-1} . $$
:::

::: exercise exr:hypg-four-groups {level=1}
Quali tra i gruppi $\mathbb{Z}$, $\mathbb{Z} \times \mathbb{Z}/2$, $\mathbb{Z}^2$ e $F_2 \times \mathbb{Z}$ sono iperbolici?
:::

::: exercise exr:hypg-tree-morse {level=2}
Sia $\gamma \colon [a, b] \to T$ una quasi-geodetica con le costanti $(L, C)$ in un albero $T$, e sia $p \in [\gamma(a), \gamma(b)]$. Dimostra che per ogni $\epsilon > 0$ esiste un $\gamma(t)$ entro $\frac12(C + \epsilon)$ da $p$. Mostra con un esempio che $\frac12 C$ non può essere sostituito con un numero più piccolo.
:::

::: exercise exr:hypg-finite-index {level=2}
Sia $G$ un gruppo finitamente generato. Dimostra che un sottogruppo di indice finito è iperbolico esattamente quando lo è $G$. Mostra la stessa cosa per un quoziente $G/N$ rispetto a un sottogruppo normale finito $N$.
:::

::: exercise exr:hypg-bs {level=2}
Siano $m, n \geq 1$. Dimostra che $BS(m, n)$ non è isomorfo a un sottogruppo di un gruppo iperbolico. Fai agire $a$ su $\mathbb{R}$ come $u \mapsto u + 1$ e $t$ come $u \mapsto \frac nm u$, e considera i casi $m \neq n$ e $m = n$.
:::

::: exercise exr:hypg-index {level=2}
Dimostra che $a = \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix}$ e $b = \begin{pmatrix} 1 & 0 \\ 3 & 1 \end{pmatrix}$ sono una base di un gruppo libero $F$. L'indice di $F$ in $SL(2, \mathbb{Z})$ è finito? Considera i vettori $(n, n + 1)$, che stanno fuori sia da $|x| > 1.4 |y|$ sia da $|y| > 1.4 |x|$ per $n \geq 3$.
:::

::: exercise exr:hypg-fixed-points {level=3}
Sia $g$ un elemento di ordine infinito di un gruppo iperbolico $G$. Dimostra che $g$ fissa esattamente due punti di $\partial G$. Per un terzo punto fisso con il raggio $r$ da $1$, usa il @lem:hypg-broken per i punti $r(s)$, $1$, $g^N$, $g^Nr(s)$.
:::

::: exercise exr:hypg-free-product {level=3}
Siano $A$ e $B$ gruppi finiti non banali e non tutti e due di ordine $2$. Dimostra che $A * B$ è iperbolico e che $\partial(A * B)$ è un insieme di Cantor.
:::

::: exercise exr:hypg-conjugacy {level=3}
Sia $G$ $\delta$-iperbolico, e siano $u, v \in G$ coniugati. Poni $c = 4\delta + 3\max(|u|, |v|)$. Dimostra che $u = x^{-1}vx$ per qualche $x$ più corto del numero di elementi di $B(c)$. Deduci che esiste un algoritmo che decide se due parole qualsiasi sono coniugate in $G$.
:::

::: exercise exr:hypg-cone-types {level=4 source=cannon1984}
Sia $G$ $\delta$-iperbolico rispetto a $S$. Il tipo di cono di $g \in G$ è l'insieme di tutti gli $h \in G$ tali che $|gh| = |g| + |h|$.

1. Sia $k \geq 2\delta + 3$ un intero. Dimostra che il tipo di cono di $g$ è determinato dall'insieme di tutti gli $h \in B(k)$ con $|gh| < |g|$. Quindi $G$ ha solo un numero finito di tipi di cono.
2. Sia $s_n$ il numero di elementi di lunghezza $n$. Dimostra che $\sum_n s_nt^n$ è una funzione razionale. Scegli una parola geodetica per ogni elemento, la prima nell'ordine lessicografico, e fai leggere queste parole a una macchina con un numero finito di stati.
:::

::: exercise exr:hypg-octagon-constant {level=2 compute=true}
Calcola la costante dell'@alg:hypg-four-points per le palle $B(1)$ e $B(2)$ del gruppo ottagonale con gli otto accoppiamenti di lati come generatori. Trova quattro punti che la realizzano. Poi fai $B(3)$, che ha $457$ punti. Che cosa ci dicono questi numeri sull'intero gruppo?
:::

::: exercise exr:hypg-lean-sinh {level=2 lean=true}
Dimostra in Lean che $\sinh(\log(1 + \sqrt2)) = 1$, l'equazione alla base della costante della @prop:hypg-plane.
:::

## Approfondimenti

1. Spiega senza formule perché un camminatore su un piano iperbolico che prende una direzione sbagliata finisce lontano dall'obiettivo. Confrontalo con una città a griglia.
2. Disegna un grande triangolo in un albero, su una griglia e in una tassellazione a ottagoni. Quale punto di un lato è più lontano dagli altri due lati? Come cresce la sua distanza al variare del triangolo?
