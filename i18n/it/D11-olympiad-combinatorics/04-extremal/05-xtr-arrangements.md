---
title: Disposizioni estremali
source: content/D11-olympiad-combinatorics/04-extremal/05-xtr-arrangements.md
source_hash: "e989c7b9"
translator: agent
reviewed_by: ""
---

Molti problemi chiedono una disposizione priva di difetti: un assetto senza liti, un accoppiamento senza incroci, un ordine senza coppie sbagliate. Le disposizioni sono in numero finito, quindi una di loro rende minima una quantità scelta. Se un difetto potesse sempre essere eliminato con una modifica locale che abbassa la quantità, allora la disposizione minima non avrebbe difetti. L'arte sta nel scegliere la quantità in modo che ogni rimedio la abbassi.

## La somma minima dei prodotti

::: example ex:xtr-rearrange (La somma minima dei prodotti)
Siano $a_1 < a_2 < \dots < a_n$ e $b_1, \dots, b_n$ numeri reali. Tra tutti gli ordini $c_1, \dots, c_n$ dei numeri $b_1, \dots, b_n$, quale ordine rende minima la somma $a_1 c_1 + a_2 c_2 + \dots + a_n c_n$?
:::

Gli ordini sono $n!$, quindi ne esiste uno minimo. Prendilo e supponi che abbia $c_i < c_j$ per qualche $i < j$. Scambia $c_i$ e $c_j$. Solo due termini della somma cambiano, e
$$ (a_i c_j + a_j c_i) - (a_i c_i + a_j c_j) = (a_i - a_j)(c_j - c_i) < 0 , $$
poiché $a_i < a_j$ e $c_i < c_j$. Lo scambio abbassa la somma, e questo è impossibile. Quindi in un ordine minimo, $i < j$ implica $c_i \ge c_j$. I $c$ sono in ordine decrescente: il $b$ più grande sta con l'$a$ più piccolo, e così via. Per $a = (1, 2, 3)$ e $b = (1, 2, 3)$ la somma minima è $1 \cdot 3 + 2 \cdot 2 + 3 \cdot 1 = 10$, e la somma massima, con i due elenchi nello stesso ordine, è $14$.

La dimostrazione ha usato un rimedio locale, lo scambio di due numeri, e una quantità, la somma, che ogni rimedio abbassa. Questo è lo schema della sezione. La dimostrazione mostra anche che ogni ordine minimo è decrescente, poiché un ordine minimo non può avere coppie sbagliate. Se alcuni dei $b$ sono uguali, più ordini sono decrescenti e tutti danno la stessa somma.

## Punti rossi e blu

::: example ex:xtr-putnam (Putnam 1979, Problema A4)
È dato un insieme di $2n$ punti nel piano, a tre a tre non allineati. Di essi, $n$ sono rossi e $n$ sono blu. Esistono sempre $n$ segmenti, senza punti in comune, ciascuno dei quali unisce un punto rosso a un punto blu?
:::

Il problema viene dal concorso Putnam del 1979 [@alexanderson1985]. Unisci ogni punto rosso a un punto blu, usando ogni punto blu una volta. Si ottiene un [[matching|accoppiamento]] dei punti rossi con i punti blu. Gli accoppiamenti sono $n!$ e ne vogliamo uno senza due segmenti che si incrociano. Non essendoci tre punti allineati, due segmenti di un accoppiamento possono incontrarsi solo in un punto interno a entrambi, quindi «nessun punto in comune» significa «nessun incrocio».

La quantità naturale è la lunghezza totale dei segmenti, e il rimedio è lo scambio della @fig:xtr-uncross.

::: figure fig:xtr-uncross {fig=d11-xtr-uncross}
Primo riquadro: i punti rossi $R_1$, $R_2$ (pieni) sono accoppiati con i punti blu $B_1$, $B_2$ (vuoti), e i segmenti si incrociano in $O$. Secondo riquadro: lo scambio accoppia $R_1$ con $B_2$ e $R_2$ con $B_1$. I nuovi segmenti non si incrociano e la loro lunghezza totale è $4.31$, contro $5.19$ dei precedenti.
:::

::: proposition prop:xtr-noncrossing (Un accoppiamento di lunghezza minima non ha incroci)
Siano dati $n$ punti rossi e $n$ punti blu nel piano, a tre a tre non allineati. Un accoppiamento di lunghezza totale minima non ha due segmenti che si incrociano. In particolare, la risposta all'@ex:xtr-putnam è sì.
:::

::: proof
Esiste un accoppiamento di lunghezza totale minima, poiché gli accoppiamenti sono $n!$. Prendine uno e supponi che i segmenti $R_1 B_1$ e $R_2 B_2$ si incrocino in un punto $O$. Sostituiscili con $R_1 B_2$ e $R_2 B_1$, e mantieni gli altri segmenti. Per la disuguaglianza triangolare,
$$ |R_1 B_2| \le |R_1 O| + |O B_2| , \qquad |R_2 B_1| \le |R_2 O| + |O B_1| . $$
Nessuna delle due è un'uguaglianza. La prima porrebbe $O$ sul segmento $R_1 B_2$, quindi $R_1$, $O$, $B_2$ sarebbero su una retta, e con essa la retta $R_1 B_1$ per $O$ conterrebbe $B_2$, contro l'ipotesi. Per la seconda vale lo stesso ragionamento. Sommando le due,
$$ |R_1 B_2| + |R_2 B_1| < |R_1 O| + |O B_1| + |R_2 O| + |O B_2| = |R_1 B_1| + |R_2 B_2| , $$
poiché $O$ appartiene a entrambi i segmenti precedenti. Il nuovo accoppiamento è più corto, e questo è impossibile. Quindi non ci sono due segmenti che si incrociano.
:::

Il rimedio non si ferma ai due segmenti che cambia. I nuovi segmenti possono incrociare altri segmenti dell'accoppiamento, che prima non incrociavano. Una dimostrazione che elimina gli incroci uno alla volta e li conta fallisce per questo motivo. Alla lunghezza totale questo non importa: cala a ogni rimedio, qualunque cosa accada al numero di incroci. Scegliere la lunghezza totale invece del numero di incroci è stato il passo 1 del metodo, ed era l'idea centrale.

## La stessa dimostrazione come processo

La dimostrazione può essere svolta come processo. Parti da un accoppiamento. Finché due segmenti si incrociano, scambia i loro estremi blu. Per la disuguaglianza della dimostrazione, ogni scambio abbassa la lunghezza totale, quindi la lunghezza totale è un [[monovariant|monovariante]] stretto. Gli accoppiamenti sono in numero finito, quindi nessun accoppiamento può ripresentarsi e il processo si ferma. Si ferma solo in un accoppiamento senza incroci. Questo è di nuovo il Capitolo 3, e il programma examples/D11/uncross lo esegue.

```go file=examples/D11/uncross/uncross.go region=uncross
steps := [][]int{append([]int(nil), m...)}
for {
    swapped := false
    for i := 0; i < len(m) && !swapped; i++ {
        for j := i + 1; j < len(m) && !swapped; j++ {
            if Cross(red[i], blue[m[i]], red[j], blue[m[j]]) {
                m[i], m[j] = m[j], m[i] // the total length falls
                swapped = true
            }
        }
    }
    if !swapped {
        return steps // no two segments cross
    }
    steps = append(steps, append([]int(nil), m...))
}
```

Qui il punto rosso $i$ è accoppiato con il punto blu $m_i$. La funzione `cross` usa il segno dell'area di un triangolo: due segmenti si incrociano quando gli estremi di ciascuno stanno da parti opposte della retta dell'altro. I test del programma eseguono il processo partendo da accoppiamenti casuali con al più 10 punti rossi e 10 punti blu. Verificano che ogni scambio abbassa la lunghezza e che l'accoppiamento finale non ha incroci.

Le due dimostrazioni danno cose diverse. La dimostrazione con l'estremo indica un buon accoppiamento, quello minimo, ma non dice come trovarlo se non provando tutti gli $n!$. In pratica il processo trova in fretta un buon accoppiamento, ma non è detto che sia quello minimo. La @fig:xtr-matching mostra un'esecuzione che si ferma a un accoppiamento senza incroci e di lunghezza totale $8.03$, mentre l'accoppiamento minimo ha lunghezza $6.51$.

::: figure fig:xtr-matching {fig=d11-xtr-matching}
Cinque punti rossi (pieni) e cinque punti blu (vuoti). Primo riquadro: l'accoppiamento in cui il processo si ferma. La disposizione iniziale accoppia i punti rossi da sinistra a destra con i punti blu da destra a sinistra, e in 5 scambi la lunghezza totale cala da 16.98 a 8.03. Secondo riquadro: l'accoppiamento di lunghezza totale minima, 6.51. Nessuno dei due ha incroci.
:::

::: check chk:xtr-arrangements
1. Per $a = (1, 2, 3, 4)$ e $b = (2, 3, 5, 7)$, trova il minimo e il massimo di $a_1 c_1 + \dots + a_4 c_4$ tra tutti gli ordini $c$ di $b$.
2. Trova quattro punti, due rossi e due blu, a tre a tre non allineati, con un accoppiamento che non ha incroci ma non è quello minimo.
3. Perché il processo di eliminazione degli incroci si ferma anche se il numero di incroci può aumentare con uno scambio?
:::
