---
title: Un test di planarità
source: content/D3-graph-theory/12-kuratowski/05-kur-planarity-test.md
source_hash: "54e5ed31"
translator: agent
reviewed_by: ""
---

Un **test di planarità** è un algoritmo che decide se un grafo è planare. Un buon test dà anche una dimostrazione della sua risposta: un disegno quando il grafo è planare, e un sottografo di Kuratowski quando non lo è. Questa sezione presenta il test di G. Demoucron, Y. Malgrange e R. Pertuiset [@demoucron1964]. Disegna il grafo un cammino alla volta e non torna mai indietro.

## Frammenti

::: definition def:kur-fragment (Frammento)
Sia $H$ un sottografo di $G$. Un **frammento** di $G$ rispetto a $H$ è di uno di due tipi: un arco di $G$ che non sta in $H$ ma ha entrambi gli estremi in $H$, oppure una componente $D$ di $G - V(H)$ insieme agli archi da $D$ a $H$ e ai loro estremi. I vertici di un frammento che stanno in $H$ sono i suoi **attacchi**. Se $H$ è disegnato, una faccia di $H$ è [ammissibile]{.idx} per un frammento quando tutti gli attacchi del frammento stanno sul bordo della faccia.
:::

::: lean def:kur-fragment
:::

Ogni arco di $G$ esterno a $H$ sta in esattamente un frammento. In un disegno di $G$ che estende il disegno di $H$, un frammento $B$ incontra $H$ solo nei suoi attacchi, quindi $B$ sta in una faccia di $H$, e questa faccia è ammissibile per $B$. Due frammenti nella stessa faccia non devono ostacolarsi a vicenda. Sia $C$ un ciclo. Due frammenti rispetto a $C$ si [sovrappongono]{.idx} se hanno tre attacchi comuni, oppure se hanno attacchi alternati. Il secondo caso significa attacchi $a_1, b_1$ del primo e $a_2, b_2$ del secondo, quattro vertici distinti, nell'ordine $a_1, a_2, b_1, b_2$ attorno a $C$.

::: proposition prop:kur-fragments-conflict (Frammenti che si sovrappongono) {lean="none: needs plane drawings and the Jordan curve theorem"}
Sia $C$ un ciclo in un grafo piano. Due frammenti rispetto a $C$ che stanno entrambi dentro $C$ non si sovrappongono.
:::

::: proof
Supponi prima che gli attacchi si alternino come $a_1, a_2, b_1, b_2$. Il frammento $B_1$ ha un cammino $P_1$ da $a_1$ a $b_1$. Per il fatto 2 del @thm:kur-plane-facts, $P_1$ divide l'interno di $C$ nel disegno di $C \cup P_1$ in due facce, una con $a_2$ e una con $b_2$ sul bordo. Un cammino in $B_2$ da $a_2$ a $b_2$ evita $P_1$, quindi resta in una di queste facce e non può raggiungere entrambi gli estremi: una contraddizione.

Supponi poi che $B_1$ e $B_2$ abbiano tre attacchi comuni $a, b, c$. Nessuno dei due è un arco, quindi il @lem:kur-tripod dà un vertice $z_i$ di $B_i$ non su $C$ con tre cammini in $B_i$ verso $a$, $b$ e $c$ che si incontrano solo in $z_i$. Tieni nel disegno solo $C$, $B_1$ e $B_2$, e metti un nuovo vertice $z$ esterno a $C$, unito a $a$, $b$ e $c$. Il risultato è un grafo piano con una suddivisione di $K_{3,3}$, con i lati $\{a, b, c\}$ e $\{z_1, z_2, z\}$. Questo contraddice il @cor:col-k5-k33.
:::

Quindi in un disegno di $G$ i frammenti rispetto a un ciclo $C$ si dispongono su due lati, e i frammenti che si sovrappongono stanno su lati diversi. La @fig:kur-fragments mostra i due casi. In (b) tre frammenti si sovrappongono a coppie, e due lati non bastano.

::: figure fig:kur-fragments {fig=d3-kur-fragments width=0.8}
Frammenti rispetto a un esagono $C$. (a) Le corde $B_1$ e $B_2$ si sovrappongono, e il frammento $B_3$, con un vertice interno, non si sovrappone a nessuno. Un disegno mette $B_2$ fuori da $C$ e $B_1$, $B_3$ dentro. (b) Le tre diagonali lunghe si sovrappongono a coppie, quindi non esiste alcun disegno. Questo grafo è $K_{3,3}$.
:::

## L'algoritmo

Esaminiamo prima i grafi 2-connessi. Un grafo 2-connesso che non è un ciclo ha un ciclo e alcuni frammenti, e ogni frammento ha almeno due attacchi.

::: algorithm alg:kur-dmp (Il test di Demoucron, Malgrange e Pertuiset)
Input: un grafo 2-connesso $G$ con $n \ge 3$ vertici.

1. se $G$ ha più di $3n - 6$ archi, restituisci «non planare»
2. sia $H$ un ciclo di $G$, disegnato con due facce
3. finché $H \ne G$:
4. trova i frammenti di $G$ rispetto a $H$, e le facce ammissibili di ciascuno
5. se qualche frammento non ha facce ammissibili, restituisci «non planare»
6. se qualche frammento ha una sola faccia ammissibile, scegli quella faccia; altrimenti scegli un frammento qualsiasi $B$ e una faccia ammissibile qualsiasi $F$
7. scegli un cammino $P$ in $B$ tra due attacchi, disegna $P$ in $F$, e poni $H := H \cup P$
8. restituisci il disegno di $H$
:::

Il cammino $P$ nel passo 7 divide $F$ in due facce, i cui bordi conosciamo per il fatto 2 del @thm:kur-plane-facts. Quindi il programma non disegna mai nulla: tiene una lista di facce, ciascuna un ciclo di vertici, e sostituisce $F$ con due liste più corte. La @fig:kur-dmp mostra l'algoritmo sul cubo.

::: figure fig:kur-dmp {fig=d3-kur-dmp width=1.0}
L'@alg:kur-dmp sul cubo. Il grafo $H$ ha linee spesse, e il resto del cubo è tratteggiato. (a) $H$ è un 4-ciclo. L'unico frammento ha l'interno e l'esterno come facce ammissibili, e l'algoritmo sceglie l'interno. (b) Dopo un cammino, il frammento rimasto ha una sola faccia ammissibile, ombreggiata. (c) Il disegno finale.
:::

Il cuore del programma è il ciclo dei passi da 3 a 7. Qui `faces` contiene le facce di $H$ come liste di vertici, e la funzione `split` taglia una faccia lungo un cammino:

```go file=examples/D3/planarity/planarity.go region=dmp
for len(edgeH) < m {
    frags := fragments(adj, inH, edgeH)
    best, bestFaces := -1, []int(nil)
    for i, fr := range frags {
        var ok []int // the admissible faces of fr
        for j, f := range faces {
            if containsAll(f, fr.att) {
                ok = append(ok, j)
            }
        }
        if len(ok) == 0 {
            return nil, false // a fragment with no admissible face: G is not planar
        }
        if best == -1 || len(ok) == 1 && len(bestFaces) > 1 {
            best, bestFaces = i, ok
        }
    }
    fr, j := frags[best], bestFaces[0]
    p := fragmentPath(adj, inH, fr)
    f1, f2 := split(faces[j], p) // the path cuts face j into two faces
    faces[j] = f1
    faces = append(faces, f2)
    addPath(p)
}
```

::: theorem thm:kur-dmp (Correttezza del test) {lean="none: a statement about a planarity test algorithm"}
L'@alg:kur-dmp si ferma dopo meno di $m$ giri del ciclo. Restituisce un disegno di $G$ se $G$ è planare, e «non planare» altrimenti.
:::

::: proof
Ogni giro aggiunge almeno un arco a $H$, quindi il ciclo termina. Un disegno che l'algoritmo restituisce è un disegno di $G$, poiché alla fine $H = G$. Il passo 1 è corretto per la @prop:planar-edge-bound. Resta da mostrare che un $G$ planare non arriva mai alla risposta «non planare» nel passo 5.

Diciamo che un disegno di $H$ è «buono» se qualche disegno di $G$ ha le stesse facce su $H$. Il primo ciclo è buono, poiché ogni ciclo in un disegno ha l'interno e l'esterno. Supponi che $H$ sia buono, con un disegno $\tilde G$ di $G$. Ogni frammento sta allora in una faccia ammissibile in $\tilde G$, quindi il passo 5 non si ferma. Se $B$ ha una sola faccia ammissibile $F$, allora $B$ sta in $F$ in $\tilde G$, e $H \cup P$ è di nuovo buono. Se ogni frammento ha almeno due facce ammissibili, un frammento $B$ può stare in una faccia $F' \ne F$ in $\tilde G$. Allora si possono scambiare i frammenti di $\tilde G$ in $F$ e $F'$ che hanno entrambe come facce ammissibili. Questo sposta $B$ in $F$ e dà un disegno di $G$, e quindi $H \cup P$ è buono. I dettagli di questo scambio sono in [@bondymurty1976, Sezione 9.8].
:::

Un programma diretto ricalcola i frammenti a ogni giro. Con $m \le 3n - 6$ ci sono $O(n)$ giri, e ogni giro richiede $O(n^2)$ passi per confrontare gli attacchi con le facce, quindi il test richiede $O(n^3)$ passi. Con strutture dati più accurate bastano $O(n^2)$ passi. J. Hopcroft e R. Tarjan trovarono un test che richiede $O(n)$ passi [@hopcroft1974].

Un grafo è planare se e solo se ciascun suo blocco è planare. Infatti due disegni che condividono un vertice $x$ si possono incollare, come nella dimostrazione del @lem:kur-three-connected-reduction. Quindi la funzione `Embed` suddivide il grafo in blocchi, esegue il test su ciascun blocco e unisce i disegni nei vertici di taglio.

## Un certificato per la risposta «non planare»

Un disegno dato dalle sue facce è facile da verificare: percorri le facce e verifica la formula di Eulero, come nella @def:kur-rotation-system. La risposta «non planare» richiede anch'essa una dimostrazione, e per il teorema di Kuratowski una dimostrazione esiste sempre.

::: corollary cor:kur-certificate (I sottografi di Kuratowski si possono trovare) {lean="none: rests on Kuratowski's theorem"}
Sia $G$ un grafo non planare. Togli gli archi di $G$ uno alla volta e rimetti subito ciascuno se il resto è planare. Gli archi che restano formano un sottografo di Kuratowski di $G$.
:::

::: proof
Sia $K$ il sottografo che resta. Non è planare, poiché dopo ogni passo il grafo è ancora non planare. Per ogni arco $e$ di $K$, quando è arrivato il turno di $e$ il grafo senza $e$ era planare, e $K - e$ è un sottografo di quel grafo. Quindi $K - e$ è planare per ogni arco $e$ di $K$. Per il @thm:kur-kuratowski, $K$ ha un sottografo di Kuratowski $K'$. Se a $K'$ mancasse un arco $e$ di $K$, allora $K'$ sarebbe un sottografo del grafo planare $K - e$. Quindi $K'$ ha tutti gli archi di $K$.
:::

::: algorithm alg:kur-certificate (Un sottografo di Kuratowski)
Input: un grafo $G$ non planare.

1. per ogni arco $e$ di $G$: se $G - e$ non è planare, poni $G := G - e$
2. restituisci gli archi di $G$
:::

Questo richiede $m$ esecuzioni del test, e il ciclo occupa tre righe in `examples/D3/planarity`:

```go file=examples/D3/planarity/planarity.go region=certificate
for _, e := range g.Edges() {
    k := [2]int{min(e[0], e[1]), max(e[0], e[1])}
    delete(keep, k)
    if planar() {
        keep[k] = true // e is needed: without it the rest is planar
    }
}
```

I test eseguono il programma su tutti i grafi con al più 6 vertici. A meno di isomorfismo ci sono 156 grafi con 6 vertici, e 142 di essi sono planari. Ogni risposta arriva con il suo certificato, e i test lo verificano: le facce di ogni disegno soddisfano la formula di Eulero, e ogni sottografo di Kuratowski è una suddivisione di $K_5$ o $K_{3,3}$. Per il grafo di Petersen il programma trova una suddivisione di $K_{3,3}$, come nella @fig:kur-subdivision.

::: check chk:kur-planarity-test
1. Quali frammenti ha $K_4$ rispetto a un 4-ciclo, e quante facce ammissibili ha ciascuno?
2. Perché ogni frammento di un grafo 2-connesso ha almeno due attacchi?
3. Quante esecuzioni del test richiede l'@alg:kur-certificate per $K_{3,3}$ con un arco in più?
:::
