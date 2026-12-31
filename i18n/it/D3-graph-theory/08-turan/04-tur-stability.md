---
title: Stabilità
source: content/D3-graph-theory/08-turan/04-tur-stability.md
source_hash: "fefb5a84"
translator: agent
reviewed_by: ""
---

Il teorema di Mantel dice che un grafo senza triangoli ha al più $n^2/4$ archi e che un solo grafo raggiunge questo massimo. Un grafo senza triangoli con quasi $n^2/4$ archi è vicino a $K_{n/2, n/2}$? Nel Capitolo 5 abbiamo costruito grafi senza triangoli e con numero cromatico grande (@cor:vcol-triangle-free), quindi un grafo di questo tipo può essere lontano dall'essere bipartito. Questa sezione mostra che un grado minimo grande esclude questi casi.

## Una condizione sul grado

::: theorem thm:tur-andrasfai (Andrásfai, Erdős e Sós per i triangoli)
Sia $G$ un grafo con $n$ vertici senza triangoli e con grado minimo $\delta(G) > 2n/5$. Allora $G$ è bipartito.
:::

::: proof
Supponi che $G$ non sia bipartito. Per il @thm:bipartite-odd-cycle esso contiene un ciclo dispari. Sia $C$ un ciclo dispari di lunghezza minima, di lunghezza $\ell = 2k + 1$. Poiché $G$ non ha triangoli, $\ell \ge 5$.

Innanzitutto, $C$ non ha corde. Una corda spezzerebbe $C$ in due cicli più corti e, poiché la somma delle loro lunghezze è $\ell + 2$, uno di essi è dispari. Quindi ogni vertice di $C$ ha esattamente due vicini su $C$.

In secondo luogo, ogni vertice $w$ esterno a $C$ ha al più due vicini su $C$. Siano $a$ e $b$ due vicini di $w$ su $C$. Spezzano $C$ in due cammini di lunghezze $p$ e $q$ con $p + q = \ell$, quindi uno tra $p$ e $q$ è dispari e l'altro è pari. Il cammino dispari e il cammino $a w b$ formano un ciclo dispari, più lungo di 2 del cammino dispari. Questo ciclo non è più corto di $C$, quindi il cammino dispari ha lunghezza almeno $\ell - 2$ e quello pari ha lunghezza al più 2. Non può essere 0, quindi è 2: due vicini qualsiasi di $w$ su $C$ distano 2 lungo $C$. Tre vertici di $C$ a distanza 2 a due a due lungo $C$ richiederebbero $\ell = 6$, che è pari. Quindi $w$ ha al più due vicini su $C$.

Ora conta gli archi nei vertici di $C$:
$$ \sum_{v \in C} \deg v \le 2\ell + 2(n - \ell) = 2n . $$
Ma ogni grado è maggiore di $2n/5$, quindi la somma è maggiore di $\ell \cdot 2n/5 \ge 2n$. Questa contraddizione dimostra il teorema.
:::

::: lean thm:tur-andrasfai
:::

## La soglia è esatta

::: proposition prop:tur-blowup (Il blow-up di $C_5$)
Sia $t \ge 1$. Sostituisci ogni vertice del 5-ciclo con un insieme indipendente di $t$ vertici e collega ogni vertice di un insieme a ogni vertice dell'insieme successivo lungo il ciclo. Il grafo ha $n = 5t$ vertici, non ha triangoli e ogni grado è $2t = 2n/5$. Non è bipartito.
:::

::: proof
Due vertici sono adiacenti solo se i loro insiemi provengono da vertici adiacenti di $C_5$. Un triangolo deriverebbe da tre vertici a due a due adiacenti di $C_5$, ma $C_5$ non ne ha. Ogni vertice ha $t$ vicini in ciascuno dei due insiemi adiacenti. Un vertice da ogni insieme dà un 5-ciclo, quindi il grafo non è bipartito.
:::

::: lean prop:tur-blowup
:::

Il grafo è il [blow-up]{.idx} di $C_5$, disegnato nella @fig:tur-blowup. Quindi la costante $2/5$ nel @thm:tur-andrasfai non può essere abbassata. Osserva che cosa dice il teorema in termini di archi. Un grafo con $\delta > 2n/5$ ha più di $n^2/5$ archi, ben lontano dagli $n^2/4$ di Mantel. Una condizione sul grado minimo è più forte di una condizione sul numero di archi e determina esattamente la struttura.

::: figure fig:tur-blowup {fig=d3-tur-blowup width=0.4}
Il blow-up di $C_5$ con parti di dimensione 2. Ogni vertice è adiacente ai quattro vertici delle due parti vicine, quindi $\delta = 4 = 2n/5$. Il grafo non ha triangoli e il 5-ciclo spesso mostra che non è bipartito.
:::

## L'enunciato generale

Lo stesso articolo tratta $K_{r+1}$ per ogni $r$ [@andrasfai1974].

::: remark rem:tur-andrasfai-general (Andrásfai, Erdős e Sós)
Sia $r \ge 2$. Un grafo con $n$ vertici senza $K_{r+1}$ e con
$$ \delta(G) > \frac{3r - 4}{3r - 1}\, n $$
è $r$-colorabile. Per $r = 2$ la costante è $2/5$. Prendi il blow-up di $C_5$ con parti di dimensione $a$ e il grafo $T_{r-2}(3a(r-2))$, e collega ogni vertice di uno a ogni vertice dell'altro. Questo grafo è regolare di grado $(3r-4)a$ su $(3r-1)a$ vertici, non ha $K_{r+1}$ e richiede $r + 1$ colori. Quindi la costante è esatta.
:::

Un secondo tipo di stabilità conta gli archi, non i gradi. Erdős e Simonovits dimostrarono che un grafo senza $K_{r+1}$ e con $t_r(n) - o(n^2)$ archi può essere trasformato in $T_r(n)$ aggiungendo e togliendo $o(n^2)$ archi. Quindi i grafi con quasi il massimo numero di archi sono vicini al grafo estremale. D7 Combinatoria estremale, Capitolo 1, lo dimostra con una stima esplicita del numero di modifiche.

::: check chk:tur-stability
1. Perché la dimostrazione del @thm:tur-andrasfai richiede un ciclo dispari di lunghezza minima e non un ciclo dispari qualsiasi?
2. Dimostra che il grafo di Petersen non ha triangoli e non è bipartito. Perché questo non contraddice il @thm:tur-andrasfai?
3. Trova un grafo su 6 vertici senza triangoli, con $\delta = 2$ e non bipartito.
:::
