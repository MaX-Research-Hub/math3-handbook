---
title: Grafi bipartiti vietati
source: content/D3-graph-theory/08-turan/05-tur-bipartite.md
source_hash: "56a0b87b"
translator: agent
reviewed_by: ""
---

Se $H$ è bipartito, il grafo di Turán $T_2(n)$ contiene $H$ per $n$ abbastanza grande, e le stime delle sezioni precedenti non dicono nulla. Questa sezione mostra che in tal caso $\operatorname{ex}(n, H)$ è molto più piccolo di $n^2$. Per il 4-ciclo determiniamo l'ordine esatto, $n^{3/2}$, con un grafo che viene da una geometria finita.

## La stima di Kővári-Sós-Turán

Ogni grafo bipartito $H$ è un sottografo di qualche $K_{s,t}$, quindi basta vietare $K_{s,t}$. La dimostrazione conta le stelle $K_{1,s}$ del grafo in due modi, come nella @fig:tur-kst.

::: figure fig:tur-kst {fig=d3-tur-kst width=0.65}
Il doppio conteggio per $s = 2$ e $t = 3$. (a) Un vertice di grado 4 è il centro di $\binom{4}{2} = 6$ stelle $K_{1,2}$. (b) Un insieme $\{x, y\}$ è l'insieme delle foglie di una stella per ogni vicino comune di $x$ e $y$. Senza $K_{2,3}$ ce ne sono al più due per ogni coppia.
:::

::: theorem thm:tur-kst (La stima di Kővári-Sós-Turán) {lean="none: Mathlib defines the Zarankiewicz numbers but does not have the Kővári-Sós-Turán bound; the proof is long"}
Sia $1 \le s \le t$. Allora
$$ \operatorname{ex}(n, K_{s,t}) \le \frac{1}{2} (t - 1)^{1/s}\, n^{2 - 1/s} + \frac{(s - 1)\, n}{2} . $$
:::

::: proof
Supponi che $G$ abbia $n$ vertici, $m$ archi e nessun $K_{s,t}$. Conta le coppie $(v, S)$ dove $S$ è un insieme di $s$ vicini di $v$. Un vertice $v$ compare in $\binom{\deg v}{s}$ coppie. Un insieme $S$ di $s$ vertici compare in al più $t - 1$ coppie, poiché $t$ vicini comuni di $S$ darebbero un $K_{s,t}$. Quindi
$$ \sum_v \binom{\deg v}{s} \le (t - 1) \binom{n}{s} \le \frac{(t - 1)\, n^s}{s!} . $$ {#eq:tur-kst-count}
Sia $y_v = \max(\deg v - s + 1, 0)$. Allora $\binom{\deg v}{s} \ge y_v^s / s!$, poiché entrambi i membri sono nulli quando $\deg v < s$, e altrimenti ciascuno degli $s$ fattori di $\deg v (\deg v - 1) \cdots (\deg v - s + 1)$ è almeno $y_v$. Sia $\bar y$ la media degli $y_v$. Se $\bar y = 0$, tutti i gradi sono minori di $s$ e la stima vale. Altrimenti la disuguaglianza di Bernoulli $(1 + h)^s \ge 1 + sh$ per $h \ge -1$ dà $y_v^s \ge \bar y^s + s \bar y^{s-1} (y_v - \bar y)$, e la somma su $v$ dà $\sum_v y_v^s \ge n \bar y^s$. Con l'@eq:tur-kst-count,
$$ n \bar y^s \le (t - 1)\, n^s , \qquad \text{quindi} \qquad \bar y \le (t - 1)^{1/s}\, n^{1 - 1/s} . $$
Ogni $\deg v \le y_v + s - 1$, quindi $2m/n \le \bar y + s - 1$, e si ottiene la stima.
:::

Quindi $\operatorname{ex}(n, K_{s,t}) = O(n^{2 - 1/s})$ per $s$ e $t$ fissi, e $\operatorname{ex}(n, H) = o(n^2)$ per ogni $H$ bipartito. Per $s = t = 2$ la stima diventa $\operatorname{ex}(n, C_4) \le \frac{1}{2} n^{3/2} + \frac{n}{2}$, poiché $K_{2,2} = C_4$.

## Una geometria senza 4-cicli

Una buona stima dal basso richiede un grafo in cui due vertici non abbiano mai due vicini comuni, ma la maggior parte delle coppie ne abbia uno. La geometria finita dà un grafo così. Per un primo $p$, gli interi modulo $p$ formano un campo $\mathbb{F}_p$ (la @def:field). L'unico punto da verificare riguarda gli inversi: se $a \not\equiv 0$, l'applicazione $x \mapsto ax$ è iniettiva sulle $p$ classi, poiché $p \mid a(x - y)$ implica $p \mid x - y$, quindi qualche $x$ soddisfa $ax \equiv 1$.

Il [piano proiettivo]{.idx} su $\mathbb{F}_p$ ha come punti le rette per l'origine in $\mathbb{F}_p^3$. Ogni punto è l'insieme dei multipli non nulli $\lambda x$ di un vettore non nullo $x$. Ci sono $p^3 - 1$ vettori non nulli e ogni punto ne contiene $p - 1$, quindi ci sono $p^2 + p + 1$ punti. I vettori $(1, y, z)$, $(0, 1, z)$ e $(0, 0, 1)$ indicano ogni punto una sola volta. La condizione $x \cdot y = x_1 y_1 + x_2 y_2 + x_3 y_3 = 0$ non cambia se $x$ o $y$ viene moltiplicato per uno scalare non nullo, quindi definisce una relazione tra punti.

::: definition def:tur-polarity-graph (Grafo di polarità)
Sia $p$ un primo. Il **grafo di polarità** $\operatorname{ER}_p$ ha come vertici i $p^2 + p + 1$ punti del piano proiettivo su $\mathbb{F}_p$, e due punti distinti $x$ e $y$ sono adiacenti quando $x \cdot y = 0$.
:::

::: lean def:tur-polarity-graph
:::

Un punto $x$ con $x \cdot x = 0$ sarebbe adiacente a se stesso, e omettiamo questi lacci. Questi punti si chiamano [punti assoluti]{.idx}. La @fig:tur-polarity mostra $\operatorname{ER}_3$.

::: figure fig:tur-polarity {fig=d3-tur-polarity width=0.48}
Il grafo di polarità $\operatorname{ER}_3$, con ogni punto indicato dalle sue coordinate. Ha 13 vertici e 24 archi. I quattro cerchietti vuoti sono i punti assoluti, di grado 3; gli altri hanno grado 4. Nessuna coppia di vertici ha due vicini comuni.
:::

::: theorem thm:tur-polarity (Il grafo di polarità) {lean="none: needs the projective plane over ZMod p and counts of its points; the proof is long"}
Sia $p$ un primo.

1. $\operatorname{ER}_p$ ha $p + 1$ vertici di grado $p$ e $p^2$ vertici di grado $p + 1$, quindi ha $\frac{1}{2} p (p + 1)^2$ archi.
2. $\operatorname{ER}_p$ non ha $C_4$.
:::

::: proof
Dimostriamo la parte 2; la parte 1 è l'@exr:tur-polarity. Un 4-ciclo ha due vertici opposti con due vicini comuni. Siano $x$ e $y$ due punti distinti. Un vicino comune $z$ soddisfa $x \cdot z = 0$ e $y \cdot z = 0$. I vettori $x$ e $y$ sono linearmente indipendenti, quindi queste due equazioni lineari hanno uno spazio delle soluzioni di dimensione $3 - 2 = 1$. Questo spazio è un singolo punto. Quindi $x$ e $y$ hanno al più un vicino comune.
:::

In `examples/D3/extremal` la funzione `Polarity` costruisce $\operatorname{ER}_p$ a partire dall'elenco dei punti:

```go file=examples/D3/extremal/extremal.go region=polarity
for i, x := range pts {
    for j := i + 1; j < len(pts); j++ {
        y := pts[j]
        if (x[0]*y[0]+x[1]*y[1]+x[2]*y[2])%p == 0 {
            mustAdd(g, i, j)
        }
    }
}
```

Il test verifica entrambe le parti del @thm:tur-polarity per $p = 2, 3, 5, 7, 11, 13$, con un conteggio dei vicini comuni su tutte le coppie di vertici.

::: theorem thm:tur-c4 (L'ordine di $\operatorname{ex}(n, C_4)$) {lean="none: an asymptotic result that needs the polarity graphs and primes in short intervals"}
Quando $n \to \infty$, $\operatorname{ex}(n, C_4) = \left(\frac{1}{2} + o(1)\right) n^{3/2}$.
:::

::: proof
La stima dall'alto è il @thm:tur-kst con $s = t = 2$. Per la stima dal basso, sia $p$ il più grande primo tale che $p^2 + p + 1 \le n$. Il grafo $\operatorname{ER}_p$ con $n - p^2 - p - 1$ vertici isolati aggiunti non ha $C_4$ e ha $\frac{1}{2} p (p+1)^2 > \frac{1}{2} p^3$ archi. Usiamo senza dimostrazione un fatto di teoria dei numeri: per ogni $\varepsilon > 0$ e ogni $x$ abbastanza grande, esiste un primo tra $(1 - \varepsilon) x$ e $x$. Quindi $p \ge (1 - o(1)) \sqrt{n}$, e il grafo ha almeno $(\frac{1}{2} - o(1))\, n^{3/2}$ archi.
:::

Brown costruì grafi senza $K_{3,3}$ con circa $\frac{1}{2} n^{5/3}$ archi a partire da sfere in $\mathbb{F}_p^3$ [@brown1966], quindi l'esponente del @thm:tur-kst è corretto per $s = 2$ e $s = 3$. Per $K_{4,4}$ e per il ciclo $C_8$ l'ordine del numero estremale è ignoto.

::: check chk:tur-bipartite
1. Che cosa dà il @thm:tur-kst per $s = 1$? Verifica il risultato sui grafi senza $K_{1,t}$.
2. Elenca i punti del piano proiettivo su $\mathbb{F}_2$ e disegna $\operatorname{ER}_2$.
3. Spiega perché i vettori di due punti distinti sono linearmente indipendenti.
:::
