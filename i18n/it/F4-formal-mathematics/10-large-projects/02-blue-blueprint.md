---
title: Blueprint
source: content/F4-formal-mathematics/10-large-projects/02-blue-blueprint.md
source_hash: "f7f6a89c"
translator: agent
reviewed_by: ""
---

La Sezione 9.1 ha rappresentato gli enunciati di un capitolo come un grafo e ha scelto un ordine per un file. Un progetto di più persone ha bisogno dello stesso grafo, ma in una forma che tutti possano leggere e modificare e che mostri in ogni momento che cosa è fatto. Questa forma è il blueprint.

## Blueprint e grafi delle dipendenze

::: definition def:blue-blueprint (Blueprint) {lean="none: a document about a Lean project, not a Lean object"}
Un **blueprint** di una formalizzazione è un testo in linguaggio matematico che suddivide il lavoro in nodi. Ogni nodo è una definizione o un enunciato con un'etichetta. Un nodo dà i nomi Lean che lo formalizzano, le etichette dei nodi che il suo enunciato usa e le etichette dei nodi che la sua dimostrazione usa. Un nodo può portare due contrassegni: uno quando il suo enunciato è in Lean, e uno quando la sua dimostrazione lo è.
:::

Un blueprint è un articolo le cui dimostrazioni sono suddivise in molti brevi lemmi, più di quanti ne stamperebbe una rivista. Ogni lemma dovrebbe essere abbastanza piccolo da poter essere completato da una persona in pochi giorni. Il blueprint è scritto prima del codice Lean, e cambia mentre il lavoro prosegue.

::: definition def:blue-dependency-graph (Grafo delle dipendenze) {lean="none: a graph built from a document, not a Lean object"}
Il **grafo delle dipendenze** di un blueprint è il grafo orientato i cui vertici sono i nodi, con un arco da $u$ a $v$ quando l'enunciato o la dimostrazione di $v$ usa $u$. Un blueprint è corretto solo quando il suo grafo delle dipendenze non ha cicli orientati.
:::

Un ciclo significherebbe che qualche nodo è usato, attraverso una catena di altri nodi, nella propria dimostrazione. Ricorda (la @def:dig-topological-order) che un grafo orientato senza cicli ha un ordine topologico, un ordine dei suoi vertici in cui ogni arco va in avanti. Qui, un ordine di questo tipo elenca ogni nodo dopo tutti i nodi che usa. Una persona potrebbe fare l'intero progetto in questo ordine, e i file del progetto possono seguirlo.

## Gli stati di un nodo

In questo capitolo un nodo si trova in uno di quattro stati. È *dimostrato* quando la sua dimostrazione è in Lean. È *pronto* quando non è dimostrato e tutti i nodi che usa sono dimostrati, che il suo enunciato sia in Lean oppure no. È *enunciato* quando non è pronto, ma il suo enunciato è in Lean. Altrimenti *attende*. La @fig:blue-colours mostra i quattro stati nei colori di questo libro.

::: figure fig:blue-colours {fig=f4-blue-colours width=1.0}
I quattro stati di un nodo. Grigio: il nodo attende nodi che usa. Blu: tutti i nodi che usa sono dimostrati, quindi il lavoro su di esso può iniziare. Contorno verde acqua: il suo enunciato è in Lean, ma non è pronto. Pieno verde acqua: la sua dimostrazione è in Lean.
:::

Lo strumento `leanblueprint` di Patrick Massot costruisce un blueprint da un file LaTeX [@massot2021]. Il suo comando `leanblueprint web` crea una pagina web con il grafo, `leanblueprint pdf` crea un PDF, e `leanblueprint checkdecls` controlla che ogni nome Lean del blueprint esista. Nel file LaTeX, un nodo è un teorema con alcuni comandi aggiuntivi. Ecco il nodo del lemma di Euclide (il @thm:euclid-lemma) in un blueprint di F1.

```latex
\begin{lemma}[Euclid's lemma]\label{thm:euclid-lemma}
  \lean{Nat.Prime.dvd_mul} \leanok \uses{def:prime}
  If a prime $p$ divides $ab$, then $p \mid a$ or $p \mid b$.
\end{lemma}
\begin{proof}
  \leanok \uses{lem:div-coprime-divides}
  If $p \nmid a$, then $p$ and $a$ are coprime. Cancel $a$.
\end{proof}
```

Il comando `\lean` nomina la dichiarazione Lean. Un `\leanok` nell'enunciato dice che l'enunciato è in Lean, e uno nella dimostrazione dice che la dimostrazione lo è. Il comando `\uses` elenca gli archi entranti nel nodo. Il grafo di `leanblueprint` ha più colori del nostro. La sua differenza principale: chiama una dimostrazione pronta quando i nodi che la dimostrazione usa sono *enunciati*, non dimostrati. In Lean si può usare un lemma la cui dimostrazione è ancora `sorry`, quindi il lavoro su una dimostrazione può iniziare prima che i lemmi sottostanti siano completati.

## La frontiera

I nodi pronti formano la frontiera del lavoro. Due nodi pronti non si usano mai tra loro, quindi due persone possono lavorarci contemporaneamente. La frontiera non è mai vuota finché resta del lavoro da fare.

::: proposition prop:blue-ready-nodes (Nodi pronti) {lean="none: a fact about finite graphs; Exercise exr:blue-ready-lean formalizes it"}
Sia $G$ un grafo orientato finito senza cicli, e sia $D$ un insieme di vertici, i nodi completati. Un vertice è pronto quando non è in $D$ e tutti i suoi predecessori sono in $D$. Allora nessun arco unisce due vertici pronti. Se $D$ non è l'intero insieme dei vertici, allora qualche vertice è pronto.
:::

::: proof
Se $u \to v$ è un arco e $v$ è pronto, allora $u \in D$, quindi $u$ non è pronto. Per la seconda affermazione, parti da un vertice qualsiasi $v_0 \notin D$. Se $v_0$ non è pronto, ha un predecessore $v_1 \notin D$. Se $v_1$ non è pronto, ha un predecessore $v_2 \notin D$, e così via. I vertici $v_0, v_1, v_2, \dots$ sono distinti, poiché un vertice ripetuto chiuderebbe un ciclo. Il grafo è finito, quindi il cammino si ferma a un vertice pronto.
:::

Quindi un progetto con un blueprint corretto non si blocca mai. Ogni giorno, ogni lavoratore può prendere un nodo pronto, finché tutti i nodi non sono completati. Il seguente algoritmo pianifica questo lavoro per $k$ lavoratori quando ogni nodo richiede un giorno.

::: algorithm alg:blue-frontier (Pianificare il lavoro su un blueprint)
1. Dato un grafo delle dipendenze $G$ e un numero $k$ di lavoratori
2. Trova un ordine topologico di $G$; se non esiste, segnala un ciclo e fermati
3. Per ogni nodo $v$, sia $h(v)$ il numero di nodi sul cammino più lungo che parte da $v$
4. Sia $D$ vuoto
5. Finché $D$ non è tutto $G$
6. | sia $F$ l'insieme dei nodi pronti, ordinati per $h$ dal più grande al più piccolo
7. | i lavoratori prendono i primi $k$ nodi di $F$, e questi entrano in $D$ alla fine del giorno
:::

Il programma `examples/F4/blueprint` fa questo in Go. La frontiera e un giorno del piano sono queste righe.

```go file=examples/F4/blueprint/blueprint.go region=frontier
// Ready returns the frontier: the nodes that are not done and whose uses are all done, in the order of the file.
func Ready(g *Graph, done map[string]bool) []string {
    var front []string
    for _, v := range g.Nodes {
        if done[v] {
            continue
        }
        ok := true
        for _, u := range g.Uses[v] {
            ok = ok && done[u]
        }
        if ok {
            front = append(front, v)
        }
    }
    return front
}

// Simulate gives the work to k workers. Each day each worker takes one node of the frontier and proves it by the
// end of the day. The nodes with the longest chain of nodes above them go first. Simulate returns the nodes of each
// day; it assumes that the graph has no cycle.
func Simulate(g *Graph, k int) [][]string {
    height := Heights(g)
    done := map[string]bool{}
    var days [][]string
    for len(done) < len(g.Nodes) {
        front := Ready(g, done)
        sort.SliceStable(front, func(i, j int) bool { return height[front[i]] > height[front[j]] })
        if len(front) > k {
            front = front[:k]
        }
        for _, v := range front {
            done[v] = true
        }
        days = append(days, front)
    }
    return days
}
```

Un nodo con un $h$ grande avvia una lunga catena di lavoro, quindi viene prima. Il cammino più lungo di $G$ è un limite inferiore per il numero di giorni, qualunque sia il numero di lavoratori. La @fig:blue-frontier mostra la frontiera su un blueprint del teorema fondamentale dell'aritmetica (il @thm:fundamental-theorem-arithmetic) con i 13 nodi di F1 che la sua dimostrazione richiede. Il suo cammino più lungo ha 7 nodi. A un lavoratore servono 13 giorni, a due ne servono 8 e a tre ne servono 7.

::: figure fig:blue-frontier {fig=f4-blue-frontier width=1.0}
Un blueprint del teorema fondamentale dell'aritmetica da F1, Capitoli 7-9, con archi da ogni nodo ai nodi che lo usano. In alto: dopo due giorni di due lavoratori. In basso: dopo quattro giorni. La linea tratteggiata è la frontiera: a sinistra i nodi sono dimostrati, e i nodi blu su di essa sono pronti. Si sposta verso destra man mano che il lavoro prosegue.
:::

::: check chk:blue-blueprint
1. Nella @fig:blue-frontier, in alto, quali nodi sono pronti?
2. Perché un blueprint corretto non può avere un ciclo?
3. Può un nodo del blueprint essere pronto nei colori di `leanblueprint` ma attendere negli stati di questo capitolo? Fa' un esempio.
:::
