---
title: Prove che non esiste alcun ciclo
source: content/D3-graph-theory/04-hamiltonicity/05-ham-obstructions.md
source_hash: "afb2dad3"
translator: agent
reviewed_by: ""
---

I teoremi visti finora danno condizioni sufficienti. Per dimostrare che un grafo non ha un ciclo hamiltoniano, occorre un argomento che escluda l'esistenza di ogni ciclo. Questa sezione presenta tre argomenti di questo tipo: un conteggio sui due lati di un grafo bipartito, un'analisi dei casi e una formula per i grafi piani.

## Grafi bipartiti

Un ciclo in un grafo bipartito alterna i due lati, quindi ha lo stesso numero di vertici su ciascun lato. Per un cammino i due numeri differiscono al più di uno.

::: proposition prop:ham-bipartite-count
Sia $G$ bipartito con lati di dimensioni $a$ e $b$. Se $G$ è hamiltoniano, allora $a = b$. Se $G$ è tracciabile, allora $\lvert a - b \rvert \le 1$.
:::

::: lean prop:ham-bipartite-count
:::

La proposizione è un caso particolare del @thm:ham-tough-necessary. Se $a < b$, togliendo il lato con $a$ vertici restano $b$ vertici isolati, quindi $t(G) \le a/b < 1$. Il grafo di Herschel della @fig:ham-opening è l'esempio standard. Ha 11 vertici, 18 archi e lati di 5 e 6 vertici, quindi non ha un ciclo hamiltoniano. È planare e 3-connesso, quindi è il grafo di un poliedro. Ha un cammino hamiltoniano, come afferma la proposizione.

## Il grafo di Petersen

Il grafo di Petersen non è bipartito ed è $4/3$-tenace. I test finora non si applicano, e usiamo un'analisi dei casi. Numeriamo i suoi vertici come nella @fig:ham-petersen: il ciclo esterno è $u_0 u_1 u_2 u_3 u_4$, tra i vertici interni $v_i$ è adiacente a $v_{i+2}$, e i raggi sono gli archi $u_i v_i$. Tutti gli indici sono modulo 5.

::: theorem thm:ham-petersen {lean="none: D1 has the Petersen graph, but a check with decide is too slow and a proof by hand is long"}
Il grafo di Petersen non è hamiltoniano.
:::

::: proof
Supponiamo che $C$ sia un ciclo hamiltoniano. I cinque raggi sono tutti gli archi tra i vertici esterni e quelli interni. Un ciclo passa da un insieme all'altro un numero pari di volte, e almeno una volta deve passare, quindi $C$ contiene due o quattro raggi.

Supponiamo che $C$ contenga due raggi. Allora i vertici esterni formano un cammino di $C$, e questo cammino è il ciclo esterno meno un arco $u_j u_{j+1}$. I suoi estremi sono $u_j$ e $u_{j+1}$, quindi $C$ contiene i raggi $u_j v_j$ e $u_{j+1} v_{j+1}$. I vertici interni formano allora un cammino da $v_j$ a $v_{j+1}$ che passa per tutti e cinque. Il grafo interno è il 5-ciclo $v_0 v_2 v_4 v_1 v_3$, e un cammino che passa per tutti i suoi vertici ha estremi adiacenti. Ma $v_j$ e $v_{j+1}$ non sono adiacenti. Questa è una contraddizione.

Supponiamo che $C$ contenga quattro raggi. Il grafo ha una rotazione che porta $u_i$ in $u_{i+1}$ e $v_i$ in $v_{i+1}$, quindi possiamo supporre che $u_0 v_0$ sia il raggio non appartenente a $C$. Ogni vertice ha grado 3 in $G$ e grado 2 su $C$. Quindi $C$ contiene gli archi $u_0 u_1$, $u_0 u_4$, $v_0 v_2$ e $v_0 v_3$. Il vertice $u_1$ ha il raggio $u_1 v_1$ e l'arco $u_0 u_1$, quindi $u_1 u_2$ non appartiene a $C$. Allo stesso modo, $v_3$ ha il suo raggio e $v_0 v_3$, quindi $v_1 v_3$ non appartiene a $C$. Allora $v_1$ deve usare il suo altro arco $v_1 v_4$. Ora $C$ contiene gli archi $u_0 u_1$, $u_1 v_1$, $v_1 v_4$, $v_4 u_4$ e $u_4 u_0$, un ciclo di lunghezza 5. Un ciclo hamiltoniano non può contenere un ciclo più breve. Questa è una contraddizione.
:::

::: figure fig:ham-petersen {fig=d3-ham-petersen width=0.5}
Il caso di quattro raggi, con $u_0 v_0$ non sul ciclo. Gli archi continui sono obbligati, e quelli colorati chiudono il 5-ciclo $u_0 u_1 v_1 v_4 u_4$. Gli archi tratteggiati non appartengono al ciclo.
:::

Il grafo di Petersen è quasi hamiltoniano. Tolto un vertice qualsiasi, resta un grafo hamiltoniano, ed è tracciabile (@exr:ham-petersen-minus e @exr:ham-petersen-path).

## La formula di Grinberg

Sia $G$ un grafo piano con un ciclo hamiltoniano $C$. Il ciclo è una curva chiusa e suddivide le facce di $G$ nelle facce interne a $C$ e nelle facce esterne a $C$. Siano $f'_k$ e $f''_k$ i numeri di facce di lunghezza $k$ interne ed esterne.

::: theorem thm:ham-grinberg (Grinberg) {lean="none: needs the faces of plane graphs, which Mathlib does not have"}
Se $C$ è un ciclo hamiltoniano di un grafo piano $G$, allora
$$ \sum_{k \ge 3} (k - 2) (f'_k - f''_k) = 0 . $$
:::

::: proof
Sia $n$ il numero dei vertici. Gli archi di $G$ interni a $C$ sono corde di $C$; sia $d'$ il loro numero. Le corde non si incrociano, e ogni corda suddivide una regione in due, quindi l'interno di $C$ contiene $d' + 1$ facce. Ogni arco di $C$ appartiene a una faccia interna, e ogni corda a due. Quindi la somma delle lunghezze delle facce interne è $n + 2d'$. Questo dà
$$ \sum_k (k - 2) f'_k = (n + 2d') - 2(d' + 1) = n - 2 . $$
Lo stesso conteggio vale all'esterno di $C$, inclusa la faccia esterna, quindi $\sum_k (k - 2) f''_k = n - 2$. La differenza è 0.
:::

Chiamiamo questa identità **formula di Grinberg** [@grinberg1968]. La @fig:ham-grinberg la verifica sul prisma pentagonale. La formula è utile come test: se nessuna suddivisione delle facce in due lati la soddisfa, allora $G$ non ha un ciclo hamiltoniano. L'aritmetica modulo un numero piccolo esclude spesso tutte le suddivisioni (@exr:ham-grinberg-mod3).

::: figure fig:ham-grinberg {fig=d3-ham-grinberg width=0.5}
La formula di Grinberg sul prisma pentagonale, con $n = 10$. All'interno del ciclo colorato stanno quattro facce di lunghezza 4, e $4 \cdot 2 = 8$. All'esterno stanno una faccia di lunghezza 4 e due di lunghezza 5, e $2 + 3 + 3 = 8$.
:::

All'origine della formula c'è una congettura di Tait. Secondo Tait ogni grafo planare 3-regolare e 3-connesso è hamiltoniano; da questo sarebbe seguito il teorema dei quattro colori. Tutte trovò un controesempio con 46 vertici [@tutte1946]. Il suo argomento è un'analisi dei casi su una parte del grafo attraverso la quale nessun ciclo hamiltoniano può passare nel modo necessario. La formula di Grinberg fornisce dimostrazioni brevi per altri controesempi di questo tipo.

::: check chk:ham-obstructions
1. Dimostra che la griglia $3 \times 3$, il grafo con i vertici $(i, j)$ per $1 \le i, j \le 3$ e archi tra punti a distanza 1, non è hamiltoniano.
2. Nella dimostrazione del @thm:ham-petersen, perché $C$ non può contenere esattamente un raggio, o tutti e cinque?
3. Il cubo $Q_3$ è un grafo piano con sei facce di lunghezza 4. Quante facce stanno all'interno di un ciclo hamiltoniano?
:::
