---
title: La chiusura
source: content/D3-graph-theory/04-hamiltonicity/02-ham-closure.md
source_hash: "cb0460f6"
translator: agent
reviewed_by: ""
---

La dimostrazione del teorema di Ore aggiunge archi finché il grafo sta per diventare hamiltoniano. Bondy e Chvátal hanno rovesciato questa idea [@bondy1976]. Aggiungono archi che non possono cambiare la risposta e osservano il grafo finale.

## Un arco alla volta

Il lemma dell'incrocio dà più del teorema di Ore. Dice che un arco tra due vertici con somma dei gradi grande non fa differenza.

::: theorem thm:ham-closure (Bondy e Chvátal) {lean="none: rests on the crossing lemma"}
Sia $G$ un grafo con $n \ge 3$ vertici e siano $u$ e $v$ due vertici non adiacenti con $\deg(u) + \deg(v) \ge n$. Allora $G$ è hamiltoniano se e solo se $G + uv$ è hamiltoniano.
:::

::: proof
Se $G$ è hamiltoniano, lo è anche $G + uv$. Viceversa, sia $C$ un ciclo hamiltoniano di $G + uv$. Se $C$ non usa $uv$, è un ciclo hamiltoniano di $G$. Altrimenti $C - uv$ è un cammino hamiltoniano di $G$ da $u$ a $v$ e il @lem:ham-crossing fornisce un ciclo hamiltoniano di $G$.
:::

Possiamo quindi aggiungere questi archi e poi aggiungere altri archi usando i nuovi gradi, finché ce ne sono.

::: definition def:ham-closure (Chiusura)
Sia $G$ un grafo con $n$ vertici. Aggiungi un arco $uv$ tra due vertici non adiacenti con $\deg(u) + \deg(v) \ge n$, calcolando i gradi nel grafo corrente, finché esiste una tale coppia. Il risultato è la **chiusura del grafo** $G$, indicata con $\operatorname{cl}(G)$.
:::

::: lean def:ham-closure
:::

La definizione lascia libero l'ordine degli archi. La proposizione seguente mostra che il risultato non ne dipende.

::: proposition prop:ham-closure-unique (La chiusura è ben definita) {lean="none: Mathlib has no Hamiltonian closure; the proof that it is unique is long"}
Ogni ordine di aggiunta degli archi produce lo stesso grafo $\operatorname{cl}(G)$.
:::

::: proof
Supponiamo che due ordini aggiungano gli archi $e_1, \dots, e_r$ e $f_1, \dots, f_s$ e siano $G_1 = G + \{e_1, \dots, e_r\}$ e $G_2 = G + \{f_1, \dots, f_s\}$ i grafi finali. Mostriamo che ogni $e_i$ appartiene a $G_2$. Se non fosse così, sia $e_i = uv$ il primo che non vi appartiene. Allora $G + \{e_1, \dots, e_{i-1}\}$ è un sottografo di $G_2$. Nel primo grafo si ha $\deg(u) + \deg(v) \ge n$, poiché il primo ordine ha aggiunto $uv$. I gradi in $G_2$ sono almeno altrettanto grandi, quindi $u$ e $v$ non sono adiacenti in $G_2$ e hanno somma dei gradi almeno $n$. Allora il secondo ordine avrebbe potuto aggiungere $uv$, e non sarebbe finito. Questa è una contraddizione. Quindi $G_1 \subseteq G_2$ e, nello stesso modo, $G_2 \subseteq G_1$.
:::

Ogni passo aggiunge un arco che soddisfa la condizione del @thm:ham-closure, quindi il teorema si estende a tutta la catena.

::: corollary cor:ham-dirac-again (Criterio di chiusura) {lean="none: rests on thm:ham-closure"}
Un grafo $G$ con $n \ge 3$ vertici è hamiltoniano se e solo se $\operatorname{cl}(G)$ è hamiltoniano. In particolare, $G$ è hamiltoniano se $\operatorname{cl}(G) = K_n$.
:::

Con la condizione di Ore, tutte le coppie non adiacenti si possono aggiungere subito, quindi $\operatorname{cl}(G) = K_n$. Il teorema di Ore e il teorema di Dirac sono casi particolari. La @fig:ham-closure mostra un grafo per cui nessuno dei due si applica e la cui chiusura è comunque completa.

::: figure fig:ham-closure {fig=d3-ham-closure width=1.0}
La chiusura di un grafo $G$ con 7 vertici. Ogni punto porta scritto il suo grado. (a) Il grafo $G$, con 11 archi. (b), (c), (d) Ogni giro aggiunge, a colori, ogni coppia non adiacente con somma dei gradi almeno 7 nel riquadro precedente. I giri aggiungono 3, 4 e 3 archi e la chiusura è $K_7$. Quindi $G$ è hamiltoniano.
:::

## L'algoritmo

La chiusura è facile da calcolare. La funzione `Closure` in `examples/D3/hamilton` segue la definizione.

::: algorithm alg:ham-closure (La chiusura)
1. copia $G$
2. ripeti: per ogni coppia $u, v$ non adiacente, aggiungi $uv$ se $\deg(u) + \deg(v) \ge n$
3. fermati dopo un passaggio che non aggiunge archi e restituisci il grafo
:::

```go file=examples/D3/hamilton/hamilton.go region=closure
n := g.N()
c := graphs.New(n)
for _, e := range g.Edges() {
    _ = c.AddEdge(e[0], e[1])
}
for added := true; added; {
    added = false
    for u := 0; u < n; u++ {
        for v := u + 1; v < n; v++ {
            if !c.HasEdge(u, v) && c.Degree(u)+c.Degree(v) >= n {
                _ = c.AddEdge(u, v)
                added = true
            }
        }
    }
}
return c
```

Un passaggio richiede un tempo proporzionale a $n^2$ e ogni passaggio tranne l'ultimo aggiunge un arco, quindi il tempo è al più proporzionale a $n^4$. Il test verifica il @cor:ham-dirac-again su 2000 grafi casuali con al più 10 vertici: la ricerca esaustiva della @sec:ham-algorithms trova un ciclo hamiltoniano in $G$ esattamente quando lo trova in $\operatorname{cl}(G)$.

## La condizione di Chvátal

La condizione di Ore guarda coppie di vertici. Chvátal ha trovato una condizione che guarda solo la lista dei gradi [@chvatal1972b]. Ordina i gradi di $G$ come $d_1 \le d_2 \le \dots \le d_n$.

::: theorem thm:ham-chvatal-degree (Teorema di Chvátal) {lean="none: rests on the closure theorem and a long count of degrees"}
Sia $G$ un grafo con $n \ge 3$ vertici e gradi $d_1 \le \dots \le d_n$. Supponiamo che per ogni $i$ con $1 \le i < n/2$,
$$ d_i \le i \implies d_{n-i} \ge n - i . $$
Allora $G$ è hamiltoniano.
:::

::: proof
Mostriamo che $H = \operatorname{cl}(G)$ è completo. Anzitutto, $G$ non ha vertici isolati. Se $d_1 = 0$, la condizione per $i = 1$ dà $d_{n-1} \ge n - 1$, quindi due vertici sono adiacenti a tutti gli altri, anche a quello isolato. Questo è impossibile.

Supponiamo che $H$ non sia completo. Tra le coppie di vertici non adiacenti in $H$, scegli $u, v$ con $\deg_H(u) + \deg_H(v)$ il più grande possibile e con $\deg_H(u) \le \deg_H(v)$. Poiché $H$ è chiuso, $\deg_H(u) + \deg_H(v) \le n - 1$. Sia $i = \deg_H(u)$. Allora $1 \le i \le (n - 1)/2 < n/2$.

Ogni vertice $w \ne v$ non adiacente a $v$ ha $\deg_H(w) \le \deg_H(u) = i$, per la scelta della coppia. Questi vertici sono $n - 1 - \deg_H(v) \ge i$. Quindi almeno $i$ vertici hanno grado al più $i$ in $H$ e quindi in $G$, poiché $G \subseteq H$. Questo dà $d_i \le i$ e la condizione dà $d_{n-i} \ge n - i$.

Nello stesso modo, ogni vertice $w \ne u$ non adiacente a $u$ ha $\deg_H(w) \le \deg_H(v) \le n - 1 - i$. Anche questi vertici sono almeno $n - 1 - \deg_H(u) = n - 1 - i$. Insieme a $u$ stesso, il cui grado è $i \le n - 1 - i$, almeno $n - i$ vertici hanno grado al più $n - 1 - i$ in $H$ e quindi in $G$. Questo dà $d_{n-i} \le n - 1 - i$, una contraddizione. Quindi $H = K_n$ e il @cor:ham-dirac-again completa la dimostrazione.
:::

La @fig:ham-degree-sequence legge la condizione su un grafico dei gradi. Una colonna $i$ che non supera la scala a gradini $d = i$ ha bisogno di una compagna: la colonna $n - i$ deve raggiungere l'altezza $n - i$.

::: figure fig:ham-degree-sequence {fig=d3-ham-degree-sequence width=0.7}
I gradi $2, 3, 3, 4, 6, 6, 7, 7, 8, 8$ di un grafo con 10 vertici. Le colonne $3$ e $4$ non superano la scala a gradini tratteggiata, quindi le colonne $7$ e $6$ devono raggiungere le altezze $7$ e $6$, e lo fanno. Ogni grafo con questi gradi è hamiltoniano. La condizione di Ore non vale per nessuno di essi: il vertice di grado 2 non è adiacente a 7 vertici e almeno uno di questi ha grado al più 7.
:::

La funzione `Chvatal` verifica la condizione in un tempo proporzionale a $n \log n$, per l'ordinamento.

```go file=examples/D3/hamilton/hamilton.go region=chvatal
d := g.Degrees()
slices.Sort(d)
n := len(d)
for i := 1; 2*i < n; i++ {
    if d[i-1] <= i && d[n-i-1] < n-i {
        return false
    }
}
return true
```

Il test conferma che la chiusura di ogni grafo che supera `Chvatal` è completa. Il viceversa non vale. Il grafo della @fig:ham-closure ha gradi $2, 3, 3, 3, 3, 4, 4$. Per $i = 3$, $d_3 = 3$ e $d_4 = 3 < 4$, quindi la condizione di Chvátal non è soddisfatta, ma la chiusura è completa.

La condizione di Chvátal è la migliore possibile del suo genere. Se una successione non la soddisfa, esiste un grafo non hamiltoniano i cui gradi sono, termine a termine, almeno grandi quanto quelli della successione [@chvatal1972b]. Una condizione precedente di Pósa [@posa1962] è un caso particolare.

::: corollary cor:ham-posa (Teorema di Pósa) {lean="none: rests on Chvátal's theorem"}
Sia $G$ un grafo con $n \ge 3$ vertici. Supponiamo che per ogni $k$ con $1 \le k < (n - 1)/2$, meno di $k$ vertici abbiano grado al più $k$ e che al più $(n - 1)/2$ vertici abbiano grado al più $(n - 1)/2$. Allora $G$ è hamiltoniano.
:::

L'@exr:ham-posa la deduce dal @thm:ham-chvatal-degree.

::: check chk:ham-closure
1. Calcola la chiusura del cammino $P_4$ e del ciclo $C_5$.
2. Sia $G$ il grafo $K_{3,3}$ privato di un arco. Calcola $\operatorname{cl}(G)$.
3. La successione $2, 2, 4, 4, 4, 4$ soddisfa la condizione di Chvátal? E la successione $3, 3, 3, 3, 3, 3, 3, 3$?
:::
