---
title: Esercizi
source: content/G17-geometric-group-theory/11-cube-complexes/exercises.md
source_hash: "8da37394"
translator: agent
reviewed_by: ""
---

::: exercise exr:spcc-triangle {level=1}
Descrivi $A_\Gamma$ e $S_\Gamma$ se $\Gamma$ è un triangolo, e se $\Gamma$ è formato da tre vertici senza lati. Calcola $\chi(S_\Gamma)$ in tutti e due i casi.
:::

::: exercise exr:spcc-euler {level=1}
Sia $\Gamma$ un ciclo con cinque vertici. Calcola la caratteristica di Eulero di $S_\Gamma$ e il più grande $m$ tale che $\mathbb{Z}^m \leq A_\Gamma$.
:::

::: exercise exr:spcc-reduce {level=1}
Sia $\Gamma$ il cammino $a, b, c, d$. Trova una parola ridotta per ognuna delle parole $b\,a\,c\,a^{-1}b^{-1}c^{-1}$, $c\,a\,b\,d\,a^{-1}c^{-1}$ e $d\,a\,c\,b\,c^{-1}a^{-1}d^{-1}$. Quale di queste è coniugata a una parola con una sola lettera?
:::

::: exercise exr:spcc-corner {level=1}
Trova il link di un angolo nel cubo pieno $[0, 1]^3$, nella sua superficie, e nell'unione delle tre facce che si incontrano in quell'angolo. Quali link sono flag?
:::

::: exercise exr:spcc-abelian {level=2}
Dimostra che $A_\Gamma$ è abeliano esattamente quando due vertici qualsiasi di $\Gamma$ sono uniti.
:::

::: exercise exr:spcc-abelianization {level=2}
Dimostra che l'abelianizzazione di $A_\Gamma$ è $\mathbb{Z}^{|V|}$. Quindi due gruppi isomorfi $A_\Gamma$, $A_{\Gamma'}$ hanno grafi con lo stesso numero di vertici. Dimostra inoltre che ogni $A_\Gamma$ non banale ha un omomorfismo suriettivo su $\mathbb{Z}$.
:::

::: exercise exr:spcc-centre {level=2}
Dimostra che il centro di $A_\Gamma$ è generato dai vertici che sono uniti a tutti gli altri vertici. Per un elemento centrale $g$ e un vertice $u$, confronta le parole $u^kw$ e $w\,u^k$, dove $w$ è una parola ridotta di $g$ e $k$ è grande.
:::

::: exercise exr:spcc-tree {level=2}
Dimostra che in un albero finito ogni iperpiano è un punto. Sia $X$ un complesso cubico semplicemente connesso in cui ogni iperpiano è un punto. Dimostra che $X$ è un albero.
:::

::: exercise exr:spcc-powers {level=3}
Siano $u$ e $v$ due vertici di $\Gamma$ non uniti, e siano $m, n \geq 1$. Dimostra che $u^m$ e $v^n$ generano un gruppo libero $H$ di rango $2$, e che $H$ è separabile in $A_\Gamma$. Per quali $m, n$ il gruppo $H$ ha indice finito in $\langle u, v \rangle$?
:::

::: exercise exr:spcc-free-product {level=3}
Dimostra che $A_\Gamma$ è un prodotto libero di due gruppi non banali esattamente quando $\Gamma$ non è connesso. Per un $\Gamma$ connesso con un lato, considera i piani $g\langle u, v \rangle$ nel grafo di Cayley, dove $uv$ è un lato, e conta le estremità.
:::

::: exercise exr:spcc-retract {level=3}
Sia $G$ un gruppo residualmente finito, sia $H \leq G$, e sia $\rho \colon G \to H$ un omomorfismo con $\rho(h) = h$ per ogni $h \in H$. Dimostra che $H$ è separabile. Deduci che $A_\Delta$ è separabile in $A_\Gamma$ per ogni sottografo completo $\Delta$.
:::

::: exercise exr:spcc-coxeter {level=4 source=davisjanuszkiewicz2000}
Un *gruppo di Coxeter ad angoli retti* è dato da generatori di ordine $2$ e dalle relazioni secondo cui alcune coppie di essi commutano. Dimostra che $A_\Gamma$ è isomorfo a un sottogruppo di indice finito in un gruppo di Coxeter ad angoli retti. Usa gli automorfismi di $A_\Gamma$ che invertono un vertice.
:::

::: exercise exr:spcc-least-index {level=2 compute=true}
Sia $H = \langle a^2, b \rangle \leq F_2$. Per ogni parola ridotta $w$ con al più $5$ lettere che non sta in $H$, trova l'indice più piccolo di un sottogruppo $K \geq H$ con $w \notin K$. Quante volte compare ogni indice?
:::

::: exercise exr:spcc-lean-extend {level=2 lean=true}
Dimostra in Lean: un'applicazione iniettiva da una parte di un tipo finito in questo tipo si estende a una permutazione. Questo è il @thm:spcc-completion per una lettera.
:::

## Approfondimenti

1. Alcuni amici sono in fila, e due di loro possono scambiarsi di posto esattamente quando si conoscono. Che cosa c'entra una forma normale?
2. Una mappa di una città mostra solo alcune delle sue strade. Come puoi aggiungere strade in modo che ogni incrocio appaia uguale, e perché questo aiuta a dimostrare che due passeggiate finiscono in posti diversi?
