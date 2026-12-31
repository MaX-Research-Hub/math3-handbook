---
title: Grafi perfetti e grafi cordali
source: content/D3-graph-theory/05-vertex-coloring/07-vcol-perfect.md
source_hash: "b7131674"
translator: agent
reviewed_by: ""
---

Le Sezioni 5.3 e 5.4 mostrano che $\chi(G)$ può essere molto maggiore di $\omega(G)$. Questa sezione studia i grafi per cui la stima con le clique è esatta in ogni sottografo indotto.

::: definition def:vcol-perfect (Grafo perfetto)
Un grafo $G$ è **perfetto** se $\chi(H) = \omega(H)$ per ogni sottografo indotto $H$ di $G$.
:::

::: lean def:vcol-perfect
:::

L'unione disgiunta di $K_4$ e $C_5$ ha $\chi = \omega = 4$, ma non è perfetto: il suo sottografo indotto $C_5$ ha $\chi = 3$ e $\omega = 2$. Nessun grafo perfetto contiene un ciclo dispari $C_{2r+1}$ con $r \ge 2$ come sottografo indotto.

I grafi bipartiti sono perfetti, poiché un sottografo indotto $H$ è bipartito, con $\chi(H) = \omega(H) \le 2$. Anche i loro complementi sono perfetti.

::: corollary cor:vcol-bipartite-complement (Complementi di grafi bipartiti) {lean="none: Mathlib has no perfect graphs; the proof needs Kőnig's theorem on edge covers"}
Se $H$ è bipartito, allora $\overline{H}$ è perfetto.
:::

::: proof
Un sottografo indotto di $\overline{H}$ è il complemento di un sottografo indotto di $H$, che è di nuovo bipartito. Quindi basta mostrare che $\chi(\overline{H}) = \omega(\overline{H})$ per ogni $H$ bipartito con $n$ vertici.

Una clique di $\overline{H}$ è un insieme indipendente di $H$, quindi $\omega(\overline{H}) = \alpha(H)$. Una classe di colore di $\overline{H}$ è una clique di $H$. Poiché $H$ non ha triangoli, ogni classe è formata da un singolo vertice o dai due estremi di un arco di $H$. Una colorazione con $j$ classi di dimensione 2 usa $n - j$ colori, e gli $j$ archi formano un accoppiamento di $H$. Viceversa, un accoppiamento con $j$ archi dà una tale colorazione. Quindi $\chi(\overline{H}) = n - \nu(H)$. Per il teorema di Kőnig (@thm:konig), $\nu(H) = \beta(H)$, e per le identità di Gallai (@thm:gmat-gallai-identities), $n - \beta(H) = \alpha(H)$. Insieme, $\chi(\overline{H}) = \alpha(H) = \omega(\overline{H})$.
:::

Quindi il teorema di Kőnig è un enunciato su un grafo perfetto.

## Grafi cordali

Una [corda]{.idx} di un ciclo $C$ in $G$ è un arco di $G$ che unisce due vertici di $C$ non consecutivi su $C$.

::: definition def:vcol-chordal (Grafo cordale)
Un grafo è **cordale** se ogni ciclo di lunghezza almeno 4 al suo interno ha una corda. Un vertice $v$ è **simpliciale** se i suoi vicini formano una clique. Un **ordine di eliminazione perfetta** di $G$ è un ordine $v_1, \dots, v_n$ dei suoi vertici in cui ogni $v_i$ è simpliciale nel sottografo indotto $G[\{v_i, \dots, v_n\}]$.
:::

::: lean def:vcol-chordal
:::

Quindi in un ordine di eliminazione perfetta, i vicini successivi di ogni vertice formano una clique. Ogni sottografo indotto di un grafo cordale è cordale. Gli alberi e i grafi completi sono cordali, così come i grafi di intervalli della Sezione 5.1 (@exr:vcol-interval-chordal). Il ciclo $C_n$ con $n \ge 4$ non è cordale.

Siano $a$ e $b$ due vertici non adiacenti di un grafo connesso. Un insieme $S$ di vertici, senza $a$ e $b$, è un [separatore $a$-$b$]{.idx} se $a$ e $b$ appartengono a componenti diverse di $G - S$. È un separatore $a$-$b$ minimale se nessun sottoinsieme proprio di $S$ lo è.

::: lemma lem:vcol-separator-clique (I separatori minimali sono clique) {lean="none: Mathlib has no chordal graphs and no minimal separators; the proof is long"}
In un grafo cordale, ogni separatore $a$-$b$ minimale è una clique.
:::

::: proof
Sia $S$ un separatore $a$-$b$ minimale di un grafo cordale $G$. Siano $A$ e $B$ le componenti di $G - S$ che contengono $a$ e $b$. Ogni $s \in S$ ha un vicino in $A$. Altrimenti $S \setminus \{s\}$ separerebbe ancora $a$ da $b$, poiché ogni cammino da $a$ a $b$ che passa per $s$ deve entrare in $s$ da un vertice di $A$, oppure incontrare $S \setminus \{s\}$ prima. Allo stesso modo, ogni $s \in S$ ha un vicino in $B$.

Supponi che $x, y \in S$ non siano adiacenti. Sia $P$ un cammino minimo da $x$ a $y$ con tutti i vertici interni in $A$, e sia $Q$ un tale cammino con i suoi vertici interni in $B$. Ciascuno ha almeno due archi. I due cammini insieme formano un ciclo di lunghezza almeno 4. Non ha corde: $P$ e $Q$ sono minimi, nessun arco unisce $A$ a $B$, e $xy$ non è un arco. Questo contraddice l'ipotesi che $G$ sia cordale.
:::

::: lemma lem:vcol-dirac-simplicial (Lemma di Dirac) {lean="none: Mathlib has no chordal graphs and no simplicial vertices; the proof is long"}
Ogni grafo cordale ha un vertice simpliciale. Se non è completo, ha due vertici simpliciali non adiacenti.
:::

::: proof
Procediamo per induzione sul numero $n$ di vertici. In un grafo completo, ogni vertice è simpliciale. Sia $G$ cordale e non completo. Se $G$ non è connesso, applica l'induzione a due componenti. Quindi sia $G$ connesso, con vertici non adiacenti $a$ e $b$. Sia $S$ un separatore $a$-$b$ minimale, e siano $A$ e $B$ le componenti di $G - S$ che contengono $a$ e $b$.

Il grafo cordale $G_A = G[A \cup S]$ ha meno vertici di $G$. Se è completo, ogni vertice di $A$ è simpliciale in esso. Altrimenti, ha due vertici simpliciali non adiacenti per induzione. Per il @lem:vcol-separator-clique, $S$ è una clique, quindi almeno uno di essi appartiene ad $A$. Tutti i vicini di un vertice di $A$ appartengono ad $A \cup S$. Quindi un vertice di $A$ che è simpliciale in $G_A$ è simpliciale in $G$. Allo stesso modo, $B$ contiene un vertice simpliciale di $G$. Nessun arco unisce $A$ a $B$, quindi i due vertici non sono adiacenti.
:::

G. A. Dirac dimostrò il lemma nel 1961 [@dirac1961].

::: theorem thm:vcol-chordal-peo (Grafi cordali e ordini di eliminazione) {lean="none: Mathlib has no chordal graphs and no perfect elimination orders; the proof is long"}
Un grafo è cordale se e solo se ha un ordine di eliminazione perfetta.
:::

::: proof
Sia $G$ cordale. Per il @lem:vcol-dirac-simplicial, $G$ ha un vertice simpliciale $v_1$. Il grafo $G - v_1$ è cordale e per induzione ha un ordine di eliminazione perfetta $v_2, \dots, v_n$. Allora $v_1, \dots, v_n$ è un ordine di eliminazione perfetta per $G$.

Viceversa, sia $v_1, \dots, v_n$ un ordine di eliminazione perfetta e sia $C$ un ciclo di lunghezza almeno 4. Sia $v_i$ il vertice di $C$ che compare per primo nell'ordine. I suoi due vicini su $C$ vengono dopo, quindi sono adiacenti. Non sono consecutivi su $C$, poiché $C$ ha lunghezza almeno 4. Quindi il loro arco è una corda di $C$.
:::

::: theorem thm:vcol-chordal-perfect (I grafi cordali sono perfetti) {lean="none: Mathlib has no perfect graphs and no greedy coloring in a given order"}
Sia $v_1, \dots, v_n$ un ordine di eliminazione perfetta di $G$. La colorazione golosa nell'ordine $v_n, v_{n-1}, \dots, v_1$ usa $\omega(G)$ colori. In particolare, ogni grafo cordale è perfetto.
:::

::: proof
Quando la colorazione golosa assegna un colore a $v_i$, i vicini colorati di $v_i$ sono i suoi vicini successivi nell'ordine di eliminazione. Formano una clique insieme a $v_i$, quindi sono al più $\omega(G) - 1$. Quindi un colore tra $1, \dots, \omega(G)$ è libero per $v_i$. Perciò $\chi(G) \le \omega(G)$, e vale l'uguaglianza. Ogni sottografo indotto di un grafo cordale è cordale, quindi lo stesso vale per esso.
:::

## Visita in ampiezza lessicografica

Per trovare rapidamente un ordine di eliminazione perfetta, D. J. Rose, R. E. Tarjan e G. S. Lueker usarono una visita in ampiezza con una regola per i casi di parità [@rose1976].

::: algorithm alg:vcol-lexbfs (Visita in ampiezza lessicografica)
**Input:** un grafo $G$ con $n$ vertici.

**Output:** un ordine $\sigma_1, \dots, \sigma_n$ dei vertici.

1. Assegna a ogni vertice l'etichetta vuota.
2. Per $i = n, n - 1, \dots, 1$: scegli un vertice $v$ non ancora scelto la cui etichetta è la maggiore nell'ordine lessicografico. Sia $\sigma_{n+1-i} = v$. Aggiungi il numero $i$ all'etichetta di ogni vicino di $v$ non ancora scelto.
:::

Un'etichetta è una lista decrescente di numeri. Un vertice i cui vicini sono stati scelti prima ha l'etichetta maggiore, quindi si visitano i vertici come fa una visita in ampiezza.

```go file=examples/D3/coloring/coloring.go region=lexbfs
n := g.N()
label := make([][]int, n)
done := make([]bool, n)
order := make([]int, 0, n)
for i := n; i > 0; i-- {
    best := -1 // a vertex left with the largest label
    for v := 0; v < n; v++ {
        if !done[v] && (best < 0 || slices.Compare(label[v], label[best]) > 0) {
            best = v
        }
    }
    done[best] = true
    order = append(order, best)
    for _, w := range g.Neighbors(best) {
        if !done[w] {
            label[w] = append(label[w], i)
        }
    }
}
return order
```

::: theorem thm:vcol-lexbfs (Rose, Tarjan e Lueker) {lean="none: a statement about the output of the LexBFS algorithm, and Mathlib has no model of it"}
Un grafo $G$ è cordale se e solo se l'inverso dell'ordine prodotto dall'@alg:vcol-lexbfs è un ordine di eliminazione perfetta.
:::

La direzione «se» è il @thm:vcol-chordal-peo, e omettiamo l'altra. Con una struttura dati migliore, la visita e la verifica dell'ordine richiedono tempo $O(n + m)$. Il programma richiede tempo $O(n^2)$. La funzione `Chordal` esegue la visita e verifica l'ordine, e `ChordalColor` colora in modo goloso nell'ordine della visita, come nella @fig:vcol-chordal.

::: figure fig:vcol-chordal {fig=d3-vcol-chordal width=1.0}
Un grafo cordale con otto vertici. (a) I numeri danno un ordine di eliminazione perfetta, l'inverso dell'ordine prodotto dall'@alg:vcol-lexbfs. I vicini successivi di ogni vertice formano una clique. (b) La colorazione golosa nell'ordine della visita usa quattro colori, tanti quanti sono i vertici della clique al centro.
:::

## I teoremi sui grafi perfetti

Enunciamo due teoremi senza dimostrazione. C. Berge li congetturò entrambi nel 1961 [@berge1961].

::: theorem thm:vcol-perfect-graph (Teorema sui grafi perfetti) {lean="none: the perfect graph theorem is not in Mathlib; the proof is long"}
Un grafo è perfetto se e solo se il suo complemento è perfetto.
:::

L. Lovász lo dimostrò nel 1972 [@lovasz1972b]. Un ciclo dispari indotto $C_{2r+1}$ con $r \ge 2$ si chiama [buco dispari]{.idx}, e il suo complemento è un [antibuco dispari]{.idx}. Un grafo perfetto non contiene né l'uno né l'altro, per l'osservazione dopo la @def:vcol-perfect e per il teorema sui grafi perfetti.

::: theorem thm:vcol-strong-perfect (Teorema forte sui grafi perfetti) {lean="none: the strong perfect graph theorem is not in Mathlib; its proof has about 150 pages"}
Un grafo è perfetto se e solo se non contiene alcun buco dispari e alcun antibuco dispari.
:::

M. Chudnovsky, N. Robertson, P. Seymour e R. Thomas lo dimostrarono nel 2006, in un articolo di 179 pagine [@chudnovsky2006].

::: check chk:vcol-perfect
1. La ruota $W_5$ è perfetta? E $W_6$, con un bordo di sei vertici?
2. Quali vertici di un albero sono simpliciali? Descrivi un ordine di eliminazione perfetta di un albero.
3. Dimostra che un grafo in cui ogni vertice è simpliciale è unione disgiunta di grafi completi.
:::
