---
title: L'inviluppo convesso
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/01-cgeo-hull.md
source_hash: "b06962df"
translator: agent
reviewed_by: ""
---

Un insieme di punti del piano è **convesso** quando contiene il segmento tra due qualsiasi dei suoi punti. Un disco, un triangolo e un semipiano sono convessi. Un poligono è convesso quando il suo interno, insieme ai lati, è un insieme convesso. In questo capitolo un insieme finito di punti è in **posizione generale** quando i suoi punti sono a tre a tre non allineati. Il Capitolo 5 chiedeva anche che due punti qualsiasi non avessero la stessa coordinata $x$; qui non ne abbiamo bisogno.

## Vertici di un insieme finito

Sia $S$ un insieme finito di punti. Un punto $p$ di $S$ è un **vertice** di $S$ quando esiste una retta per $p$ che ha tutti gli altri punti di $S$ strettamente da una parte. Il punto di $S$ con la coordinata $x$ minima, e tra questi quello con la coordinata $y$ minima, è sempre un vertice. Per vederlo, ruota di poco la retta verticale che passa per il punto, in modo che i punti della verticale sopra di lui passino a destra.

I vertici di $S$, uniti nel loro ordine attorno all'insieme, formano un poligono convesso che contiene $S$. Questo poligono è l'**inviluppo convesso** di $S$, e i suoi vertici sono i vertici di $S$. La @fig:cgeo-hull mostra un insieme e il suo inviluppo. Un elastico teso attorno a chiodi nei punti di $S$ prende la forma dell'inviluppo. Usiamo questi fatti senza dimostrarli tutti: la catena monotona qui sotto costruisce l'inviluppo e così mostra che esiste.

::: figure fig:cgeo-hull {fig=d11-cgeo-hull}
Primo riquadro: dodici punti e il loro inviluppo convesso. I vertici sono i punti pieni; ogni punto vuoto sta all'interno di un triangolo di tre vertici. Secondo riquadro: la catena inferiore della catena monotona, costruita da sinistra a destra. Per arrivare al nuovo punto $r$ dopo l'ultimo lato si svolta a destra, quindi il punto $q$ esce dalla catena (lati tratteggiati), e la catena prosegue verso $r$.
:::

Un punto interno a un triangolo di altri punti di $S$ non è un vertice. Per punti in posizione generale vale anche il viceversa, e questo dà un test che usa solo triangoli.

::: proposition prop:cgeo-corner (Vertici e triangoli)
Sia $S$ un insieme finito di punti in posizione generale e sia $p$ un punto di $S$. Allora $p$ è un vertice di $S$ se e solo se $p$ non appartiene a nessun triangolo i cui vertici sono altri tre punti di $S$.
:::

::: proof
Supponi dapprima che $p$ stia nel triangolo $abc$, dove $a$, $b$ e $c$ sono altri punti di $S$. Sia $\ell$ una retta per $p$. Se $a$, $b$ e $c$ stessero strettamente da una parte di $\ell$, quel semipiano aperto conterrebbe l'intero triangolo, poiché è convesso. Ma $p$ sta su $\ell$. Quindi nessuna retta per $p$ ha tutti gli altri punti da una parte, e $p$ non è un vertice.

Ora supponi che $p$ non sia un vertice e prendi un altro punto $a$ di $S$. Nessun terzo punto di $S$ sta sulla retta $pa$. Supponi che tutti i punti diversi da $p$ e $a$ stessero strettamente da una parte di questa retta. Allora potremmo ruotare leggermente la retta attorno a $p$, in modo che $a$ passi dalla stessa parte e nessun altro punto attraversi la retta. Allora $p$ sarebbe un vertice. Quindi ci sono punti di $S$ da entrambe le parti della retta $pa$.

Misura l'angolo di ogni raggio da $p$ in senso antiorario a partire dal raggio verso $a$. I punti a sinistra della retta da $p$ ad $a$ hanno angoli compresi tra $0°$ e $180°$, e i punti a destra hanno angoli compresi tra $180°$ e $360°$. Sia $b$ il punto a sinistra con l'angolo $\beta$ massimo, e sia $c$ il punto a destra con l'angolo $\gamma$ minimo. Tutti i punti hanno angoli in $[0°, \beta]$ oppure in $[\gamma, 360°)$.

Se $\gamma - \beta \ge 180°$, tutti i raggi da $p$ stanno in un angolo di $360° - (\gamma - \beta) \le 180°$, da $\gamma$ a $\beta$. L'uguaglianza porrebbe $b$, $p$ e $c$ su una retta, e la posizione generale lo esclude. Quindi tutti i raggi stanno in un angolo minore di $180°$, e una retta per $p$ esterna a questo angolo ha tutti gli altri punti da una parte. Allora $p$ sarebbe un vertice, e questo è falso. Perciò $\gamma - \beta < 180°$.

I tre angoli tra i raggi verso $a$, $b$ e $c$ sono $\beta$, $\gamma - \beta$ e $360° - \gamma$, e ciascuno è minore di $180°$. Tre raggi da $p$ con tutti e tre gli angoli tra loro minori di $180°$ non stanno in un semipiano con il bordo passante per $p$, quindi $p$ sta all'interno del triangolo $abc$.
:::

Un insieme finito è in **posizione convessa** quando ogni suo punto è un vertice. Un vertice di $S$ è anche un vertice di ogni sottoinsieme di $S$ che lo contiene, poiché va bene la stessa retta. Quindi la @prop:cgeo-corner dà un test con quattro punti.

::: corollary cor:cgeo-four (Quattro punti decidono)
Un insieme finito in posizione generale è in posizione convessa se e solo se quattro suoi punti qualsiasi sono sempre in posizione convessa.
:::

::: proof
Se l'insieme è in posizione convessa, lo è ogni suo sottoinsieme. Se un punto $p$ non è un vertice, la @prop:cgeo-corner dà altri tre punti $a$, $b$, $c$ con $p$ nel triangolo $abc$. Allora i quattro punti $a$, $b$, $c$, $p$ non sono in posizione convessa.
:::

Quindi un poligono convesso con $n$ vertici è nascosto in un insieme esattamente quando $n$ dei suoi punti non hanno alcun punto interno a un triangolo di altri tre. Il Capitolo 5 ha dimostrato che cinque punti in posizione generale contengono sempre un quadrilatero convesso (@prop:php-klein), e che $\binom{2n-4}{n-2} + 1$ punti contengono un $n$-gono convesso (@cor:php-convex-polygon). L'esempio seguente usa una scelta estremale nello stile del Capitolo 4.

::: example ex:cgeo-empty-triangle (Un triangolo vuoto)
Ogni insieme di $n \ge 3$ punti in posizione generale ha tre punti il cui triangolo non contiene alcun altro punto dell'insieme.

I triangoli sono in numero finito, e ciascuno ha area positiva, poiché i punti sono a tre a tre non allineati. Prendi un triangolo $abc$ di area minima. Se un punto $d$ dell'insieme vi stesse dentro, il triangolo $abd$ starebbe dentro $abc$ e avrebbe area minore. Quindi $abc$ è vuoto.
:::

## La catena monotona

Per calcolare l'inviluppo ci serve un test per il verso di una svolta. Per i punti $o$, $a$, $b$ sia

$$\operatorname{cross}(o, a, b) = (a_x - o_x)(b_y - o_y) - (a_y - o_y)(b_x - o_x).$$ {#eq:cgeo-cross}

È il doppio dell'area orientata del triangolo $oab$. È positivo quando il cammino $o \to a \to b$ svolta a sinistra, cioè in senso antiorario, negativo quando svolta a destra, e nullo quando i tre punti sono allineati. Il test usa solo prodotti e differenze, quindi con coordinate intere è esatto.

La catena monotona di A. M. Andrew ordina i punti da sinistra a destra e costruisce prima la parte inferiore dell'inviluppo e poi quella superiore [@andrew1979].

::: algorithm alg:cgeo-hull (La catena monotona)
1. Ordina i punti per $x$, e per $y$ quando le coordinate $x$ sono uguali
2. Catena inferiore: prendi i punti in questo ordine. Prima di aggiungere un punto $r$, togli l'ultimo punto della catena finché la catena ha due punti $q'$, $q$ in fondo e $\operatorname{cross}(q', q, r) \le 0$. Poi aggiungi $r$
3. Catena superiore: prendi i punti in ordine inverso e continua la stessa catena con la stessa regola, ma non togliere mai un punto della catena inferiore
4. L'ultimo punto della catena è di nuovo il primo punto; scartalo. La catena elenca i vertici in senso antiorario
:::

Nella catena inferiore un punto $q$ esce quando $q'$, $q$, $r$ svoltano a destra o sono allineati. Allora $q$ sta sul segmento $q'r$ o sopra di esso, tra $q'$ e $r$ da sinistra a destra. Ogni retta per $q$ non verticale ha $q'$ o $r$ sopra di sé o sotto. Quindi nessuna di queste rette ha tutti i punti letti finora strettamente sopra di essa, e $q$ non è un vertice della parte inferiore. I punti che restano svoltano sempre a sinistra, e la catena è il bordo inferiore dell'inviluppo dei punti letti finora. L'@exr:cgeo-chain-proof chiede i dettagli, e la @fig:cgeo-hull mostra un punto che viene tolto. Il programma examples/D11/hull segue l'algoritmo.

```go file=examples/D11/hull/hull.go region=chain
var h []Point
for _, a := range p {
    for len(h) >= 2 && Cross(h[len(h)-2], h[len(h)-1], a) <= 0 {
        h = h[:len(h)-1]
    }
    h = append(h, a)
}
lower := len(h) + 1
for i := len(p) - 2; i >= 0; i-- {
    a := p[i]
    for len(h) >= lower && Cross(h[len(h)-2], h[len(h)-1], a) <= 0 {
        h = h[:len(h)-1]
    }
    h = append(h, a)
}
```

Ogni punto entra nella catena al massimo due volte, una in ciascuna parte, e ogni uscita annulla un ingresso. Quindi il lavoro dopo l'ordinamento è lineare in $n$, e l'ordinamento richiede $O(n \log n)$ passi. I test del programma confrontano i vertici con il test dei triangoli della @prop:cgeo-corner su insiemi casuali in posizione generale.

::: check chk:cgeo-hull
1. Sia $S$ l'insieme dei punti $(0, 0)$, $(4, 0)$, $(4, 4)$, $(0, 4)$, $(1, 2)$, $(3, 2)$. Quali punti sono vertici? Per ogni altro punto, indica un triangolo di tre punti di $S$ che lo contiene.
2. Esegui la catena inferiore dell'@alg:cgeo-hull su $(0, 0)$, $(1, 2)$, $(2, 1)$, $(3, 3)$, $(4, 0)$. Quali punti toglie, e quando?
3. Cinque punti sono in posizione generale. È possibile che esattamente tre siano vertici? E esattamente due?
4. Perché la dimostrazione dell'@ex:cgeo-empty-triangle richiede la posizione generale?
:::
