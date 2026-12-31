---
title: Il teorema di Thomassen
source: content/D3-graph-theory/07-list-coloring/04-lcol-thomassen.md
source_hash: "bd887f06"
translator: agent
reviewed_by: ""
---

In D1 abbiamo dimostrato che ogni grafo planare è 5-colorabile (@thm:five-color). La dimostrazione ricolora una catena di Kempe, e una ricolorazione di questo tipo richiede gli stessi colori ovunque. Con le liste non funziona. Thomassen trovò nel 1994 una dimostrazione per induzione [@thomassen1994] che non richiede ricolorazioni. Il trucco consiste nel dimostrare un enunciato più forte, le cui condizioni aggiuntive fanno funzionare l'induzione.

## Quasi-triangolazioni

Usiamo i grafi piani come in D1 (@def:plane-graph, @def:face), e alcuni fatti che il Capitolo 12 spiega in dettaglio. Ogni grafo planare semplice con almeno tre vertici è un sottografo ricoprente di una triangolazione piana, cioè un grafo piano semplice in cui ogni faccia è delimitata da un triangolo. Un ciclo di un grafo piano è un poligono o una curva chiusa, e per il teorema della curva di Jordan (@thm:col-jordan) ha un interno e un esterno.

::: definition def:lcol-near-triangulation (Quasi-triangolazione) {lean="none: needs the faces of plane graphs, which Mathlib does not have"}
Una **quasi-triangolazione** è un grafo piano con almeno tre vertici in cui ogni faccia diversa da quella esterna è delimitata da un triangolo. La sua faccia esterna deve essere delimitata da un ciclo $C$, il [ciclo esterno]{.idx}. I vertici non su $C$ sono i vertici interni. Una [corda]{.idx} di $C$ è un arco che unisce due vertici di $C$ e non è un arco di $C$.
:::

Una triangolazione piana è una quasi-triangolazione il cui ciclo esterno è un triangolo. La @fig:lcol-near-triangulation mostra una quasi-triangolazione con sette vertici sul ciclo esterno e tre vertici interni. Ha una corda.

::: figure fig:lcol-near-triangulation {fig=d3-lcol-near-triangulation width=0.42}
Una quasi-triangolazione. Il ciclo esterno $v_1 v_2 \dots v_7$ è spesso, i vertici interni sono $a$, $b$ e $c$, e ogni faccia interna è un triangolo. I vertici $v_1$ e $v_2$ hanno già dei colori. L'arco tratteggiato $v_3 v_6$ è una corda.
:::

L'induzione usa due fatti che seguono dal teorema della curva di Jordan. Li usiamo senza una dimostrazione completa.

1. Una corda $xy$ sta all'interno di $C$. Divide $C$ in due cammini da $x$ a $y$, e ogni cammino forma un ciclo con $xy$. La parte di $G$ che sta su ciascuno di questi due cicli o al suo interno è una quasi-triangolazione. Le due parti condividono solo $x$, $y$ e l'arco $xy$, e nessun arco unisce il resto di una parte al resto dell'altra.
2. Sia $C$ privo di corde, e sia $w$ un vertice di $C$ con i vicini $p$ e $q$ su $C$. Allora i vicini di $w$, nel loro ordine attorno a $w$, sono $p, u_1, \dots, u_m, q$ con vertici interni $u_i$, e quelli consecutivi sono adiacenti, poiché le facce in $w$ all'interno di $C$ sono triangoli. Se $G$ ha più di tre vertici, il grafo $G - w$ è una quasi-triangolazione il cui ciclo esterno è $C$ con $w$ sostituito dal cammino $p u_1 \dots u_m q$.

## L'enunciato più forte

::: theorem thm:lcol-thomassen (Teorema di Thomassen) {lean="none: needs the faces of plane graphs, which Mathlib does not have"}
Sia $G$ una quasi-triangolazione con ciclo esterno $C = v_1 v_2 \dots v_k$. Sia $L$ un'assegnazione di liste con queste proprietà:

- $v_1$ e $v_2$ hanno già colori diversi, $\alpha$ e $\beta$;
- $|L(v)| \ge 3$ per ogni altro vertice $v$ di $C$;
- $|L(v)| \ge 5$ per ogni vertice interno $v$.

Allora i colori di $v_1$ e $v_2$ si estendono a una $L$-colorazione di $G$.
:::

::: proof
Procediamo per induzione sul numero $n$ di vertici. Se $n = 3$, allora $G$ è il triangolo $v_1 v_2 v_3$. La lista di $v_3$ ha almeno tre colori, quindi ha un colore diverso da $\alpha$ e $\beta$.

Sia $n \ge 4$. Ci sono due casi.

**Caso 1: $C$ ha una corda $xy$.** La corda divide $G$ in due quasi-triangolazioni per il fatto 1. Sia $G_1$ quella il cui ciclo esterno contiene l'arco $v_1 v_2$, e $G_2$ l'altra, come nella @fig:lcol-thomassen-chord. A ogni parte manca un vertice di $C$, quindi ciascuna ha meno vertici di $G$. La parte $G_1$ soddisfa le condizioni del teorema: il suo ciclo esterno è formato da vertici di $C$ e contiene $v_1 v_2$, e i suoi vertici interni sono vertici interni di $G$. Per induzione, i colori di $v_1$ e $v_2$ si estendono a una $L$-colorazione $c_1$ di $G_1$. Ora $x$ e $y$ hanno colori $c_1(x) \ne c_1(y)$, e sono adiacenti sul ciclo esterno di $G_2$. Quindi anche $G_2$, con $x$ e $y$ al posto di $v_1$ e $v_2$, soddisfa le condizioni, e per induzione ha una $L$-colorazione $c_2$ che coincide con $c_1$ in $x$ e $y$. Le due parti condividono solo $x$ e $y$, e nessun arco unisce il resto di $G_1$ al resto di $G_2$. Quindi $c_1$ e $c_2$ insieme formano una $L$-colorazione di $G$.

**Caso 2: $C$ non ha corde.** Considera $v_k$, il vicino di $v_1$ su $C$ diverso da $v_2$. Per il fatto 2 i suoi vicini in ordine sono $v_1, u_1, \dots, u_m, v_{k-1}$, con vertici interni $u_i$, e il grafo $G' = G - v_k$ è una quasi-triangolazione con ciclo esterno
$$ C' = v_1 v_2 \dots v_{k-1} u_m \dots u_1 . $$
La lista di $v_k$ ha almeno tre colori, quindi ha due colori $\gamma$ e $\delta$ diversi da $\alpha$. Li teniamo da parte per $v_k$. Definiamo nuove liste su $G'$: $L'(u_i) = L(u_i) \setminus \{\gamma, \delta\}$ per $i = 1, \dots, m$, e $L'(v) = L(v)$ per tutti gli altri vertici. Gli $u_i$ sono vertici interni di $G$, quindi $|L'(u_i)| \ge 5 - 2 = 3$. Ora $G'$ con $L'$ soddisfa le condizioni del teorema. I vertici $v_1$ e $v_2$ mantengono i loro colori, e i vertici di $C'$ hanno liste di dimensione almeno 3. I vertici interni di $G'$ sono vertici interni di $G$ con le loro vecchie liste. Per induzione, $G'$ ha una $L'$-colorazione $c'$.

Resta da colorare $v_k$. I suoi vicini sono $v_1$, con il colore $\alpha \notin \{\gamma, \delta\}$, i vertici $u_i$, i cui colori non sono $\gamma$ né $\delta$, e $v_{k-1}$, che ha un colore. Quindi $v_{k-1}$ blocca al più uno tra $\gamma$ e $\delta$, e $v_k$ prende l'altro. La @fig:lcol-thomassen-no-chord mostra questo caso.
:::

::: figure fig:lcol-thomassen-chord {fig=d3-lcol-thomassen-chord width=0.8}
Caso 1 della dimostrazione, per la quasi-triangolazione della @fig:lcol-near-triangulation. Primo riquadro: la parte $G_1$ sotto la corda $v_3 v_6$ contiene $v_1 v_2$, e l'induzione la colora per prima. Secondo riquadro: la parte $G_2$ sopra la corda, con $v_3$ e $v_6$ ora colorati, svolge il ruolo dell'intero grafo, con $v_3$ e $v_6$ al posto di $v_1$ e $v_2$.
:::

::: figure fig:lcol-thomassen-no-chord {fig=d3-lcol-thomassen-no-chord width=0.8}
Caso 2 della dimostrazione. Primo riquadro: il ciclo esterno non ha corde, e $v_k$ ha i vicini $v_1, u_1, u_2, u_3, v_{k-1}$, con archi tratteggiati verso quelli interni. Secondo riquadro: $G - v_k$, il cui ciclo esterno passa per $u_1, u_2, u_3$. Questi vertici perdono i due colori $\gamma, \delta$ che $v_k$ tiene da parte, quindi hanno liste di dimensione almeno 3.
:::

L'induzione funziona perché l'enunciato è più forte del risultato che vogliamo. Nel Caso 2 i vertici $u_i$ passano sul ciclo esterno con liste di dimensione 3, e nel Caso 1 la seconda parte inizia con due vertici colorati. Un enunciato con liste di dimensione 5 ovunque non reggerebbe a nessuno dei due passaggi.

::: theorem thm:lcol-five-choosable (I grafi planari sono 5-selezionabili) {lean="none: rests on Thomassen's theorem on near-triangulations"}
Ogni grafo planare è 5-selezionabile.
:::

::: proof
Sia $G$ planare, con liste di dimensione 5. Un grafo con al più due vertici ha una colorazione con esse, quindi supponi che $G$ abbia almeno tre vertici. Disegna $G$ nel piano, e aggiungi archi finché diventa una triangolazione piana $T$. La sua faccia esterna è un triangolo $v_1 v_2 v_3$, quindi $T$ è una quasi-triangolazione. Assegna a $v_1$ un colore $\alpha$ della sua lista e a $v_2$ un colore $\beta \ne \alpha$ della sua lista. Tutte le altre liste hanno dimensione 5, quindi il @thm:lcol-thomassen dà una $L$-colorazione di $T$. È una $L$-colorazione di $G$, che ha meno archi.
:::

Con tutte le liste uguali a $\{1, \dots, 5\}$ questa è una nuova dimostrazione del teorema dei cinque colori di D1.

## L'algoritmo

La dimostrazione è un algoritmo ricorsivo. Il programma necessita del grafo piano come [sistema di rotazione]{.idx}: per ogni vertice, la lista dei suoi vicini nel loro ordine ciclico attorno a esso. Il Capitolo 12 studia i sistemi di rotazione. Qui essi danno l'ordine $v_1, u_1, \dots, u_m, v_{k-1}$ del Caso 2.

::: algorithm alg:lcol-thomassen (Induzione di Thomassen)
Input: una quasi-triangolazione con il suo sistema di rotazione, il ciclo esterno $v_1 \dots v_k$, liste come nel @thm:lcol-thomassen, e colori in $v_1$ e $v_2$.

1. se $G$ è un triangolo, assegna a $v_3$ un colore della sua lista diverso da quelli di $v_1$ e $v_2$, e fermati
2. se $C$ ha una corda $xy$, dividi $G$ lungo la corda; risolvi la parte con $v_1 v_2$, poi l'altra parte con $x$ e $y$ come suoi due vertici colorati
3. altrimenti leggi dall'ordine di rotazione i vicini $v_1, u_1, \dots, u_m, v_{k-1}$ di $v_k$, tieni da parte due colori $\gamma, \delta$ di $L(v_k) \setminus \{c(v_1)\}$, toglili dalle liste degli $u_i$, e risolvi $G - v_k$ con ciclo esterno $v_1 \dots v_{k-1} u_m \dots u_1$
4. assegna a $v_k$ il colore tra $\gamma, \delta$ che $v_{k-1}$ non ha
:::

In `examples/D3/listcolor` la funzione `Thomassen` esegue questo algoritmo. Segna come attivi i vertici della parte corrente, e trova la parte determinata da una corda con una ricerca che non attraversa $x$ né $y$. Legge il Caso 2 dall'ordine di rotazione in $v_k$:

```go file=examples/D3/listcolor/listcolor.go region=nochord
v1, vk, vk1 := outer[0], outer[k-1], outer[k-2]
var ring []int // the alive neighbours of vk in their cyclic order, starting at v1
r := rot[vk]
at := 0
for i, x := range r {
    if x == v1 {
        at = i
    }
}
for i := range r {
    if x := r[(at+i)%len(r)]; alive[x] {
        ring = append(ring, x)
    }
}
if ring[1] == vk1 { // the inner neighbours lie on the other side
    ring = append([]int{v1}, reverse(ring[1:])...)
}
inner := ring[1 : len(ring)-1]  // u_1, ..., u_m from v1 to v_{k-1}
ab := without(L[vk], c[v1])[:2] // two colors of vk kept in reserve
L2 := append([][]int(nil), L...)
for _, u := range inner {
    L2[u] = without(L[u], ab...)
}
alive[vk] = false
thomassen(g, rot, alive, append(append([]int{}, outer[:k-1]...), reverse(inner)...), L2, c)
alive[vk] = true
c[vk] = ab[0]
for _, w := range g.Neighbors(vk) {
    if alive[w] && c[w] == ab[0] {
        c[vk] = ab[1] // at most one neighbour, v_{k-1}, can have a color in ab
    }
}
```

I test costruiscono triangolazioni piane casuali con le loro rotazioni, tolgono alcuni vertici esterni per rendere il ciclo esterno più lungo, e verificano il risultato per liste casuali di dimensione 3 e 5. Ogni passaggio toglie un vertice o divide il grafo dopo una ricerca sulla parte, quindi il tempo di esecuzione è $O(n^2)$.

::: check chk:lcol-thomassen
1. Nel Caso 2 della dimostrazione, perché $\gamma$ e $\delta$ devono essere diversi dal colore di $v_1$, ma non da quello di $v_{k-1}$?
2. Perché il teorema richiede che $v_1$ e $v_2$ siano adiacenti?
3. Esegui la dimostrazione a mano sulla ruota $W_4$, un 4-ciclo $v_1 v_2 v_3 v_4$ con un mozzo $z$. I vertici $v_1, v_2$ abbiano i colori 1 e 2, $v_3, v_4$ la lista $\{1, 2, 3\}$ e $z$ la lista $\{1, 2, 3, 4, 5\}$.
:::
