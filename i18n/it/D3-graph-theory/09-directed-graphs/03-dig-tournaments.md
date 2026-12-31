---
title: Tornei e cammini hamiltoniani
source: content/D3-graph-theory/09-directed-graphs/03-dig-tournaments.md
source_hash: "c0a6d29e"
translator: agent
reviewed_by: ""
---

Un girone all'italiana dà un grafo orientato con esattamente un arco tra due vertici qualsiasi. Questi grafi hanno una loro teoria, ricca, e occupano il resto della prima metà di questo capitolo.

::: definition def:dig-tournament (Torneo)
Un **torneo** è un'orientazione di un grafo completo $K_n$. Il [punteggio]{.idx} $s(v)$ di un vertice $v$ è il suo grado uscente, il numero di vertici che $v$ batte.
:::

::: lean def:dig-tournament
:::

Un torneo con $n$ vertici ha $\binom{n}{2}$ archi, quindi per la @prop:dig-degree-sum la somma dei punteggi è $\binom{n}{2}$. Su un insieme fissato di $n$ vertici ci sono $2^{\binom{n}{2}}$ tornei, uno per ogni scelta dei vincitori.

## Tornei transitivi

::: definition def:dig-transitive-tournament (Torneo transitivo)
Un **torneo transitivo** è un torneo in cui $u \to v$ e $v \to w$ implicano $u \to w$, dove $u \to v$ significa che $uv$ è un arco.
:::

::: lean def:dig-transitive-tournament
:::

Un ordine lineare $v_1, \dots, v_n$ dà un torneo transitivo: $v_i \to v_j$ quando $i < j$. La proposizione seguente dice che ogni torneo transitivo si ottiene così.

::: proposition prop:dig-transitive (Tornei transitivi) {lean="none: Mathlib has no tournaments, and its Digraph library has no walks or cycles"}
Per un torneo $T$ con $n$ vertici le seguenti condizioni sono equivalenti:

1. $T$ è transitivo;
2. $T$ è aciclico;
3. i punteggi di $T$ sono $0, 1, \dots, n - 1$ in qualche ordine.
:::

::: proof
Sia $T$ transitivo e supponi che $v_1, v_2, \dots, v_k, v_1$ sia un ciclo orientato. La transitività lungo $v_1 \to v_2 \to \dots \to v_k$ dà $v_1 \to v_k$, ma anche $v_k \to v_1$, e dei due archi ce n'è solo uno. Quindi 1 implica 2.

Sia $T$ aciclico. Per il @thm:dig-topological-order ha un ordine topologico $v_1, \dots, v_n$. Ogni coppia è unita da un arco, e ogni arco va in avanti, quindi $v_i$ batte esattamente i $n - i$ vertici che lo seguono. Quindi 2 implica 3.

Siano i punteggi $0, \dots, n - 1$. Il vertice $u$ con punteggio $n - 1$ batte tutti gli altri. In $T - u$ ogni altro vertice mantiene il suo punteggio, quindi i punteggi di $T - u$ sono $0, \dots, n - 2$. Per induzione su $n$, $T - u$ è transitivo, e poiché $u$ batte tutti, $T$ è transitivo. Quindi 3 implica 1.
:::

Quindi a meno di isomorfismo esiste esattamente un torneo transitivo con $n$ vertici, e su un insieme fissato di $n$ vertici ce ne sono $n!$, uno per ogni ordine. Un torneo è transitivo esattamente quando non ha un ciclo orientato di lunghezza 3 (@exr:dig-transitive-triangle).

## Cammini hamiltoniani

Un [cammino hamiltoniano]{.idx} di un grafo orientato è un cammino orientato che passa per tutti i suoi vertici, e un ciclo hamiltoniano è un ciclo orientato che passa per tutti i suoi vertici. Nel Capitolo 4 abbiamo visto quanto sia difficile trovarli nei grafi. Nei tornei un cammino esiste sempre. L. Rédei lo dimostrò nel 1934 [@redei1934].

::: theorem thm:dig-redei (Teorema di Rédei) {lean="none: Mathlib has no tournaments, and its Digraph library has no paths"}
Ogni torneo ha un cammino hamiltoniano.
:::

::: proof
Procediamo per induzione sul numero $n$ di vertici. Per $n = 1$ il cammino è un vertice. Sia $n \ge 2$, prendi un vertice $v$ e sia $v_1 \to v_2 \to \dots \to v_{n-1}$ un cammino hamiltoniano di $T - v$. Se $v \to v_1$, metti $v$ in testa. Se $v_{n-1} \to v$, metti $v$ in coda. Altrimenti $v_1 \to v$ e $v \to v_{n-1}$. Sia $i$ l'indice più piccolo con $v \to v_i$. Allora $i \ge 2$ e $v_{i-1} \to v$, quindi
$$ v_1 \to \dots \to v_{i-1} \to v \to v_i \to \dots \to v_{n-1} $$
è un cammino hamiltoniano di $T$.
:::

La @fig:dig-redei mostra il passo. Rédei dimostrò di più: il numero dei cammini hamiltoniani di un torneo è sempre dispari. Un torneo transitivo ne ha esattamente uno, per la @prop:dig-transitive e l'@exr:dig-unique-path.

::: figure fig:dig-redei {fig=d3-dig-redei width=0.8}
Il passo di inserimento. Il cammino $v_1 \to \dots \to v_5$ è in basso. Il nuovo vertice $v$ perde contro $v_1$ e $v_2$ e batte $v_3$, quindi va inserito tra $v_2$ e $v_3$. I due archi in $v$ che il nuovo cammino usa sono spessi.
:::

La dimostrazione ha bisogno solo di un posto $i$ con $v_{i-1} \to v \to v_i$, e una ricerca binaria lo trova in fretta. Tieni due posizioni $lo \le hi$ con la proprietà che $v$ perde contro il vertice subito prima di $lo$, oppure $lo$ è l'inizio, e $v$ batte il vertice in $hi$, oppure $hi$ è la fine. Prova il vertice nel mezzo e sposta una delle due posizioni su di esso.

::: algorithm alg:dig-tournament-path (Cammino hamiltoniano per inserimento binario)
Input: un torneo sui vertici $v_1, \dots, v_n$.

1. parti dal cammino vuoto
2. per $j = 1, \dots, n$: trova con una ricerca binaria un posto nel cammino in cui $v_j$ perde contro il vertice che lo precede e batte quello che lo segue, e inserisci $v_j$ lì
:::

Il vertice $v_j$ ha bisogno al massimo di $\lceil \log_2 j \rceil$ confronti per trovare il suo posto. Quindi l'algoritmo chiede al più $n \lceil \log_2 n \rceil$ volte chi ha vinto. Su un torneo transitivo è un ordinamento per inserimento binario, e il cammino è l'elenco ordinato. Quindi in generale nessun metodo può chiedere meno di $\log_2 n!$ volte (@exr:dig-insertion-count). In `examples/D3/digraph` la funzione `TournamentPath` interroga una funzione `beats`:

```go file=examples/D3/digraph/digraph.go region=insertion
for v := range n {
    // Keep: lo = 0 or path[lo-1] -> v, and hi = len(path) or v -> path[hi].
    lo, hi := 0, len(path)
    for lo < hi {
        mid := (lo + hi) / 2
        if beats(v, path[mid]) {
            hi = mid
        } else {
            lo = mid + 1
        }
    }
    path = slices.Insert(path, lo, v) // now path[lo-1] -> v -> path[lo+1]
}
```

## Cicli hamiltoniani

Un ciclo hamiltoniano passa per ogni vertice, quindi un torneo che ne ha uno è forte. P. Camion dimostrò il viceversa nel 1959 [@camion1959].

::: theorem thm:dig-camion (Teorema di Camion) {lean="none: Mathlib has no tournaments, and its Digraph library has no cycles and no strong connectivity"}
Un torneo con almeno tre vertici ha un ciclo hamiltoniano esattamente quando è forte.
:::

J. W. Moon dimostrò un risultato più forte nel 1966 [@moon1966]. Un grafo orientato con $n$ vertici è [panciclico per vertici]{.idx} se ogni vertice appartiene a un ciclo orientato di ogni lunghezza $3, 4, \dots, n$.

::: theorem thm:dig-moon (Teorema di Moon) {lean="none: Mathlib has no tournaments, and its Digraph library has no cycles and no strong connectivity"}
Ogni torneo forte con almeno tre vertici è panciclico per vertici.
:::

::: proof
Sia $T$ un torneo forte su $n \ge 3$ vertici e sia $v$ un vertice. Intanto $v$ appartiene a un ciclo orientato di lunghezza 3. Sia $O$ l'insieme dei vertici che $v$ batte e $I$ quello dei vertici che battono $v$. Entrambi non sono vuoti, poiché $v$ raggiunge ogni vertice e ogni vertice raggiunge $v$. Nessun arco va da $v$ a $I$. Se non andasse nessun arco da $O$ a $I$, allora $\{v\} \cup O$ non raggiungerebbe $I$. Quindi qualche $o \in O$ batte qualche $i \in I$, e $v \to o \to i \to v$ è un ciclo orientato.

Ora sia $C = v_0 \to v_1 \to \dots \to v_{k-1} \to v_0$ un ciclo orientato con $v_0 = v$ e $3 \le k < n$. Troviamo un ciclo orientato di lunghezza $k + 1$ che passi per $v$. Si presentano due casi.

Caso 1: qualche vertice $x$ fuori da $C$ batte un vertice di $C$ e ne perde contro un altro. Percorri $C$. Da qualche parte l'arco tra $x$ e $v_i$ entra in $x$ e l'arco tra $x$ e $v_{i+1}$ esce da $x$, con $v_k = v_0$. Allora $v_i \to x \to v_{i+1}$, e inseriamo $x$ in $C$ tra $v_i$ e $v_{i+1}$. Il nuovo ciclo contiene comunque $v$.

Caso 2: ogni vertice fuori da $C$ batte tutti i vertici di $C$ oppure perde contro tutti i vertici di $C$. Sia $A$ l'insieme di quelli che battono tutti i vertici di $C$ e $B$ l'insieme di quelli che perdono contro tutti i vertici di $C$. Tutti gli archi tra $C$ e $B$ puntano verso $B$, e $C$ raggiunge i vertici fuori da $C$, quindi $B$ non è vuoto. Allo stesso modo $A$ non è vuoto. Un cammino da $B$ a $C$ deve usare un arco da $B$ ad $A$, poiché nessun arco va da $B$ a $C$. Quindi qualche $b \in B$ batte qualche $a \in A$. Allora
$$ v_0 \to b \to a \to v_2 \to v_3 \to \dots \to v_{k-1} \to v_0 $$
è un ciclo orientato di lunghezza $k + 1$ che passa per $v$. Perde $v_1$ e guadagna $a$ e $b$.

Parti dal ciclo di lunghezza 3 e ripeti il passo $n - 3$ volte.
:::

Il caso $k = n$ del teorema dà la metà difficile del @thm:dig-camion, e l'@exr:dig-camion-direct chiede una dimostrazione diretta. La @fig:dig-camion mostra un ciclo hamiltoniano di un torneo forte. Ogni torneo si spezza in componenti forti, e la condensazione è aciclica per il @thm:dig-condensation. La condensazione di un torneo è a sua volta un torneo, quindi è transitiva per la @prop:dig-transitive. Quindi le componenti forti si dispongono in fila $T_1, T_2, \dots, T_k$, e ogni vertice di $T_i$ batte ogni vertice di $T_j$ per $i < j$. I cicli hamiltoniani delle componenti, aperti ciascuno togliendo un arco, si uniscono in un cammino hamiltoniano di $T$. Questa è una seconda dimostrazione del @thm:dig-redei.

::: figure fig:dig-camion {fig=d3-dig-camion width=0.42}
Un torneo forte su sei vertici. Gli archi spessi formano un ciclo hamiltoniano $0 \to 1 \to 2 \to 3 \to 4 \to 5 \to 0$, e gli archi sottili sono gli altri nove archi.
:::

::: check chk:dig-tournaments
1. Quanti tornei ci sono sull'insieme dei vertici $\{1, 2, 3\}$, e quanti di essi sono transitivi?
2. Inserisci il vertice $v$ nel cammino $1 \to 2 \to 3 \to 4$ quando $v$ batte solo i vertici 1 e 4. Quale posto trova l'inserimento binario, e quale trova la dimostrazione del @thm:dig-redei?
3. Un torneo con due vertici è forte?
:::
