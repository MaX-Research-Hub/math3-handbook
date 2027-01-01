---
title: L'algoritmo di Lloyd
source: content/C5-data-analysis/07-k-means/03-kmc-lloyd.md
source_hash: "c442ee81"
translator: agent
reviewed_by: ""
---

La @sec:kmc-problem divide il problema k-means in due metà facili. Il metodo più antico per l'intero problema prende le due metà a turno.

::: definition def:kmc-lloyd (L'algoritmo di Lloyd)
**L'algoritmo di Lloyd** parte da centri $M = (m_1, \dots, m_k)$ e ripete due passi. Il passo di assegnazione colloca ogni punto nel cluster del centro più vicino. Un punto mantiene la sua etichetta quando il suo vecchio centro è tra quelli più vicini, altrimenti prende l'indice minore tra quelli più vicini. Il passo di aggiornamento sposta ogni centro alla media del suo cluster, e il centro di un cluster vuoto resta dov'è. L'algoritmo si ferma quando un passo di assegnazione non cambia nessuna etichetta.
:::

::: lean def:kmc-lloyd
:::

La regola per le parità conta per la dimostrazione qui sotto: un punto cambia cluster solo quando un altro centro è strettamente più vicino.

::: algorithm alg:kmc-lloyd (L'algoritmo di Lloyd)
1. $\ell \leftarrow$ le etichette della partizione di Voronoi dei punti per $M$ (@def:kmc-voronoi)
2. ripeti:
3. | per $j = 1, \dots, k$: se $C_j = \{ i : \ell_i = j \}$ non è vuoto, $m_j \leftarrow \bar x_{C_j}$
4. | $\ell'_i \leftarrow$ l'etichetta di un centro più vicino di $x_i$, con $\ell'_i = \ell_i$ quando $m_{\ell_i}$ è tra quelli più vicini
5. | se $\ell' = \ell$: restituisci $\ell$ e $M$
6. | $\ell \leftarrow \ell'$
:::

Ogni passo costa $O(nkp)$ operazioni, per le $nk$ distanze nel passo di assegnazione. La funzione `Lloyd` del pacchetto `cluster` esegue le righe da 1 a 6.

```go file=examples/C5/cluster/kmeans.go region=kmc-lloyd
M = M0
lab = Assign(X, M, nil)
for t := 1; t <= iters; t++ {
    M = Means(X, lab, M) // the update step
    trace = append(trace, WCSS(X, lab, M))
    next := Assign(X, M, lab) // the assignment step, which keeps a label on a tie
    same := true
    for i := range lab {
        if next[i] != lab[i] {
            same = false
        }
    }
    if same {
        return lab, M, trace, t
    }
    lab = next
}
```

La @fig:kmc-lloyd esegue l'algoritmo su 90 punti simulati in tre gruppi circolari, partendo da una situazione sfavorevole con tutti e tre i centri a sinistra.

::: figure fig:kmc-lloyd {fig=c5-kmc-lloyd width=0.95}
Quattro passi dell'algoritmo di Lloyd su 90 punti, 30 attorno a ciascuno di $(0, 0)$, $(4, 0)$ e $(2, 3.4)$, dai centri $(-1, -1)$, $(-1, 0)$ e $(-1, 1)$. Il riquadro $t$ mostra i cluster dopo il passo di assegnazione $t$, e una freccia da ogni centro prima dell'aggiornamento (punto vuoto) alla media del suo cluster dopo (punto pieno). L'obiettivo dopo l'aggiornamento scende da 294.04 a 89.22, 65.93 e 64.14. La quarta assegnazione non cambia nessuna etichetta, e i cluster finali sono i tre gruppi.
:::

## L'algoritmo si ferma

::: theorem thm:kmc-lloyd-terminates (L'algoritmo di Lloyd si ferma in un minimo locale)
Esegui l'@alg:kmc-lloyd da centri qualsiasi, e sia $W^t = W(\mathcal{C}^t, M^t)$ l'obiettivo dopo il passo di aggiornamento $t$.

1. $W^{t+1} \le W^t$ per ogni $t$, e $W^{t+1} < W^t$ quando il passo di assegnazione tra i due cambia un'etichetta.
2. L'algoritmo si ferma dopo al più $k^n$ passi, in una partizione che nessun passo cambia.
3. Sia $M$ l'insieme dei centri finali. Se nessun punto ha due centri più vicini in $M$, allora $M$ è un minimo locale di $\varphi$ dell'@eq:kmc-phi, nel senso della @def:local-minimum con la distanza $\max_j \lVert m'_j - m_j \rVert$ al posto di $\lvert x - c \rvert$. Se inoltre nessun cluster è vuoto, allora $\varphi(M') > \varphi(M)$ per ogni $M' \ne M$ vicino a $M$.
:::

::: proof
Sia $\ell^t$ l'insieme delle etichette usate dal passo di aggiornamento $t$, e $\mathcal{C}^t$ la loro partizione. Il passo di aggiornamento mette la media di ogni cluster non vuoto di $\mathcal{C}^t$ in $M^t$, quindi $W^t = W(\mathcal{C}^t)$. I centri dei cluster vuoti non aggiungono nulla a $W(\mathcal{C}^t, M^t)$.

Il passo di assegnazione successivo confronta i termini di ogni punto. Un punto che mantiene la sua etichetta mantiene il suo termine. Un punto che cambia etichetta si sposta verso un centro strettamente più vicino, per la regola delle parità. Quindi $W(\mathcal{C}^{t+1}, M^t) \le W^t$, con disuguaglianza stretta se una o più etichette cambiano. Il passo di aggiornamento successivo sostituisce i centri con le medie, e la @prop:kmc-mean, applicata a ogni cluster, dà $W^{t+1} = W(\mathcal{C}^{t+1}) \le W(\mathcal{C}^{t+1}, M^t)$. Insieme queste dimostrano la parte 1.

Per la parte 2, supponi che le etichette cambino a ogni passo $1, \dots, t$. Per la parte 1 i valori $W(\mathcal{C}^1) > W(\mathcal{C}^2) > \dots$ sono strettamente decrescenti, quindi nessuna etichettatura si ripete. Ci sono $k^n$ etichettature, quindi $t \le k^n$, e l'algoritmo si ferma. Alla fermata il passo di assegnazione restituisce le stesse etichette, e un passo di aggiornamento con queste etichette dà le stesse medie. Quindi nessun passo cambia la partizione.

Per la parte 3, sia $\mathcal{C}$ la partizione finale. Ogni punto appartiene al cluster di un centro più vicino, e per ipotesi questo centro è l'unico più vicino. Sia $\delta > 0$ il divario minimo, su tutti i punti, tra la distanza dal centro più vicino e quella dal secondo più vicino. Sia $M'$ tale che $\lVert m'_j - m_j \rVert < \delta / 2$ per ogni $j$. Per la disuguaglianza triangolare ogni distanza cambia di meno di $\delta / 2$, quindi ogni punto ha ancora $m'_{\ell_i}$ come unico centro più vicino in $M'$. Quindi $\varphi(M') = W(\mathcal{C}, M')$. Ogni cluster non vuoto ha la sua media in $M$, e la @prop:kmc-mean dà
$$ \varphi(M') = W(\mathcal{C}) + \sum_{j : C_j \ne \emptyset} |C_j| \, \lVert m'_j - m_j \rVert^2 \ge W(\mathcal{C}) = \varphi(M) . $$
Se nessun cluster è vuoto, la somma è positiva per $M' \ne M$.
:::

::: lean thm:kmc-lloyd-terminates
:::

La stima $k^n$ è di gran lunga troppo grande. Nella @fig:kmc-lloyd l'algoritmo si ferma dopo quattro passi.

Il teorema non dice niente sulla qualità della fermata. La partizione finale è un punto fisso dei due passi: ogni cluster è contenuto nella cella di Voronoi della propria media. Molte partizioni hanno questa proprietà. La parte 3 ha bisogno della sua ipotesi. Un punto alla stessa distanza da due centri può passare dall'uno all'altro senza costo, e un piccolo spostamento di quel centro abbassa allora $\varphi$ (@exr:kmc-lloyd-ties).

## Cattivi minimi locali e ripartenze

La @fig:kmc-local-min mostra un punto fisso lontano dalla partizione migliore. Dopo un passo i due gruppi di destra formano un unico cluster, con la sua media nello spazio vuoto tra loro. Ogni punto dei gruppi di destra è più vicino a questa media che a qualsiasi altro centro, quindi nessun passo di assegnazione lo sposta. I due centri nel gruppo in basso a sinistra condividono il gruppo, e nessun passo allontana nessuno dei due.

::: figure fig:kmc-local-min {fig=c5-kmc-local-min width=0.95}
L'algoritmo di Lloyd su 100 punti, 25 attorno a ogni angolo del rettangolo con angoli $(0, 0)$ e $(6, 5)$. Nel primo riquadro: dalla partenza $(0, -0.5)$, $(0, 0.5)$, $(0, 5)$, $(6, 2.5)$ l'algoritmo si ferma dopo un passo con $W = 377.35$. Due centri dividono il gruppo in basso a sinistra, e un cluster contiene entrambi i gruppi di destra (quadrati grigi). Nel secondo riquadro: un cluster per ogni gruppo, con $W = 76.67$, il valore minimo che qualsiasi esecuzione trova. I punti grandi sono i centri finali.
:::

Il rimedio è ripartire. Da 200 partenze con $k$ punti distinti scelti uniformemente dai dati, 133 esecuzioni raggiungono i quattro gruppi, con $W = 76.67$. Le altre 67 si fermano tra 364.21 e 529.88. La funzione `KMeans` esegue l'algoritmo da più partenze e tiene l'esecuzione con il $W$ più piccolo. Se ogni esecuzione fallisce con probabilità $67/200$, in modo indipendente, allora dieci esecuzioni falliscono tutte con probabilità $(67/200)^{10} \approx 1.8 \cdot 10^{-5}$.

Le ripartenze funzionano quando un'esecuzione buona è comune. Con molti cluster di dimensioni diverse, una partenza uniforme spesso mette due centri in un gruppo grande e nessuno in uno piccolo, e allora la maggior parte delle esecuzioni fallisce. La @sec:kmc-plusplus sceglie la partenza con più cura.

::: check chk:kmc-lloyd
1. Esegui a mano un passo di assegnazione e un passo di aggiornamento per i punti 0, 1, 4 e 6 sulla retta, dai centri 0 e 1.
2. Perché la dimostrazione del @thm:kmc-lloyd-terminates ha bisogno della regola che un punto mantiene la sua etichetta in caso di pareggio?
3. Un'esecuzione dell'algoritmo di Lloyd si ferma con un cluster vuoto. I suoi centri finali possono essere un minimo locale stretto di $\varphi$?
:::
