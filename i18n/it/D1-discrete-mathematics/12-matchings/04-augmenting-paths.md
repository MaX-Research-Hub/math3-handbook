---
title: Cammini aumentanti
source: content/D1-discrete-mathematics/12-matchings/04-augmenting-paths.md
source_hash: "be113842"
translator: agent
reviewed_by: ""
---

L'accoppiamento goloso $\{x_1 y_1, x_2 y_3, x_3 y_2\}$ del @pit:match-greedy non può crescere di un arco. Ma può crescere se prima spostiamo alcuni archi. Questa sezione mostra come trovare questi spostamenti e come conducono a un algoritmo.

## Cammini alternati e aumentanti

Sia $M$ un accoppiamento in un grafo $G$. Un [cammino alternato]{.idx} è un cammino (@def:path) i cui archi appartengono alternativamente a $M$ e al resto di $G$.

::: definition def:augmenting-path (Cammino aumentante)
Sia $M$ un accoppiamento in un grafo $G$. Un **cammino aumentante** per $M$ è un cammino alternato con almeno un arco i cui due estremi sono liberi.
:::

::: lean def:augmenting-path
:::

Il primo e l'ultimo arco di un cammino aumentante non appartengono a $M$, poiché i loro estremi sono liberi. Quindi un cammino aumentante ha $k$ archi di $M$ e $k + 1$ archi fuori da $M$, per qualche $k \ge 0$. Un singolo arco i cui estremi sono entrambi liberi è un cammino aumentante con $k = 0$.

Nel primo riquadro della @fig:augmenting-path il cammino $(x_4, y_1, x_1, y_2, x_3, y_4)$ è aumentante per l'accoppiamento goloso. I suoi archi $x_4 y_1$, $x_1 y_2$ e $x_3 y_4$ sono fuori da $M$, gli archi $y_1 x_1$ e $y_2 x_3$ appartengono a $M$, e i suoi estremi $x_4$ e $y_4$ sono liberi. Togliamo i due archi di $M$ sul cammino e aggiungiamo gli altri tre. Il nuovo insieme ha quattro archi ed è l'accoppiamento della @fig:matching.

::: figure fig:augmenting-path {fig=d1-augmenting-path width=0.75}
Nel primo riquadro: l'accoppiamento goloso con tre archi, e un cammino aumentante da $x_4$ a $y_4$ (gli archi tratteggiati non appartengono all'accoppiamento). Nel secondo: l'accoppiamento dopo lo scambio lungo il cammino, con quattro archi.
:::

Per due insiemi di archi $A$ e $B$, la [differenza simmetrica]{.idx} $A \mathbin{\triangle} B$ è l'insieme degli archi che appartengono esattamente a uno dei due. Lo scambio lungo un cammino $P$ sostituisce $M$ con $M \mathbin{\triangle} E(P)$, dove $E(P)$ è l'insieme degli archi di $P$.

::: proposition prop:match-switch (Uno scambio produce un accoppiamento più grande)
Se $P$ è un cammino aumentante per un accoppiamento $M$, allora $M \mathbin{\triangle} E(P)$ è un accoppiamento con $\lvert M \rvert + 1$ archi.
:::

::: proof
Lo scambio toglie i $k$ archi di $M$ su $P$ e aggiunge gli altri $k + 1$ archi di $P$, quindi la dimensione cresce di uno. Un vertice interno di $P$ era coperto da un arco di $P$ in $M$, e dopo lo scambio è coperto dall'altro arco di $P$ incidente. I due estremi di $P$ erano liberi, e dopo lo scambio ciascuno è coperto da un arco di $P$. Un vertice fuori da $P$ mantiene il suo arco di $M$, se ne ha uno, e quell'arco non tocca $P$. Quindi nessun vertice è estremo di due archi del nuovo insieme.
:::

::: lean prop:match-switch
:::

## Teorema di Berge

Il viceversa è il fatto principale di questa sezione: se non esiste un cammino aumentante, allora l'accoppiamento è già massimo. Berge lo dimostrò nel 1957 per tutti i grafi [@berge1957].

::: theorem thm:berge (Teorema di Berge)
Un accoppiamento $M$ in un grafo $G$ è un accoppiamento massimo se e solo se $G$ non ha un cammino aumentante per $M$.
:::

::: proof
Se $G$ ha un cammino aumentante per $M$, allora la @prop:match-switch dà un accoppiamento più grande, quindi $M$ non è massimo.

Viceversa, supponi che $M$ non sia massimo, e sia $M'$ un accoppiamento con $\lvert M' \rvert > \lvert M \rvert$. Sia $H$ il grafo sui vertici di $G$ con insieme degli archi $M \mathbin{\triangle} M'$. Un vertice è estremo di al più un arco di $M$ e di al più un arco di $M'$, quindi ogni vertice ha grado al più 2 in $H$. Un grafo connesso con tutti i gradi al più 2 è un cammino o un ciclo: una passeggiata da un vertice di grado minimo può continuare finché non ritorna al punto di partenza o si ferma. Lungo ogni componente connessa di $H$ gli archi appartengono alternativamente a $M$ e a $M'$, poiché due archi dello stesso accoppiamento non hanno estremi comuni. Quindi ogni ciclo di $H$ ha lunghezza pari e tanti archi di $M$ quanti di $M'$.

L'insieme $M \mathbin{\triangle} M'$ ha più archi di $M'$ che di $M$, quindi qualche componente di $H$ ha anch'essa più archi di $M'$. Questa componente è un cammino $P$ che inizia e finisce con un arco di $M'$. Sia $v$ un estremo di $P$. Se $v$ fosse coperto da un arco $e$ di $M$, allora $e$ non apparterrebbe a $M'$, poiché l'arco di $M'$ incidente a $v$ sta su $P$ e non appartiene a $M$. Quindi $e$ sarebbe un arco di $H$ incidente a $v$, e $v$ avrebbe grado 2 in $H$. Questo è falso per un estremo di un cammino. Quindi entrambi gli estremi di $P$ sono liberi per $M$, e $P$ è un cammino aumentante per $M$.
:::

::: lean thm:berge
:::

Il teorema dà un metodo: parti da un accoppiamento, trova un cammino aumentante, esegui lo scambio, ripeti. Ogni scambio aggiunge un arco, quindi si fanno al più $n/2$ scambi in un grafo con $n$ vertici. La parte difficile è la ricerca di un cammino aumentante.

## L'algoritmo per i grafi bipartiti

Sia $G$ bipartito con lati $X$ e $Y$. Un cammino alternato da un vertice libero $u \in X$ va da $X$ a $Y$ lungo archi fuori da $M$, e da $Y$ di nuovo a $X$ lungo archi di $M$. Una visita in profondità (@alg:dfs) da $u$ con queste regole trova ogni vertice di $Y$ raggiungibile da un cammino alternato da $u$. Ogni vertice di $Y$ è visitato al più una volta.

::: algorithm alg:bipartite-matching (Accoppiamento massimo con i cammini aumentanti)
1. poni $M = \emptyset$
2. per ogni vertice $u \in X$:
3. $\quad$ cerca da $u$, da $X$ a $Y$ lungo archi fuori da $M$ e da $Y$ a $X$ lungo archi di $M$, visitando ogni vertice di $Y$ al più una volta
4. $\quad$ se la ricerca raggiunge un vertice libero di $Y$, esegui lo scambio su $M$ lungo il cammino da $u$ a esso
5. restituisci $M$
:::

::: lean alg:bipartite-matching
:::

La funzione `Max` di `examples/D1/matching` esegue questi passi. La funzione `try` cerca da un vertice $u$ di $X$. Un vicino $v$ è un estremo di un cammino aumentante se è libero. Altrimenti la ricerca continua dal partner di $v$. Quando la ricerca riesce, la ricorsione esegue lo scambio degli archi sul percorso di ritorno:

```go file=examples/D1/matching/matching.go region=augment
var seen []bool
var try func(u int) bool
try = func(u int) bool { // look for an augmenting path from the left vertex u
    for _, v := range g.Adj[u] {
        if seen[v] {
            continue
        }
        seen[v] = true
        if matchR[v] < 0 || try(matchR[v]) { // v is free, or its partner can move on
            matchL[u], matchR[v] = v, u
            return true
        }
    }
    return false
}
for u := 0; u < g.L; u++ {
    seen = make([]bool, g.R)
    if try(u) {
        size++
    }
}
```

Ogni ricerca esamina ogni arco al più una volta, quindi richiede tempo proporzionale a $n + m$ per $n$ vertici e $m$ archi. L'intero algoritmo richiede tempo proporzionale a $n (n + m)$.

::: theorem thm:match-bipartite-correct (L'algoritmo è corretto) {lean="none: needs the other direction of Berge's theorem and an invariant of the search in `matchBipartite`; the proof is long"}
Per un grafo bipartito, l'@alg:bipartite-matching restituisce un accoppiamento massimo.
:::

::: proof
Per la @prop:match-switch, $M$ resta un accoppiamento. Per il @thm:berge, basta mostrare che alla fine non esiste alcun cammino aumentante. Un cammino così unirebbe un vertice libero di $X$ a un vertice libero di $Y$, poiché un cammino con un numero dispari di archi in un grafo bipartito cambia lato. Un vertice di $X$ che è libero alla fine era libero quando la ricerca da quel vertice non è riuscita. Quindi basta mostrare quanto segue. Sia $M$ privo di cammini aumentanti che partono da $u \in X$, e sia $P$ un cammino aumentante da un altro vertice $x' \in X$ a $y' \in Y$. Allora il nuovo accoppiamento $M' = M \mathbin{\triangle} E(P)$ non ha cammini aumentanti che partono da $u$.

Supponi che $Q$ sia un cammino aumentante per $M'$ da $u$. Il cammino $Q$ interseca $P$, altrimenti tutti i suoi archi hanno lo stesso stato per $M$ e $M'$, e $Q$ sarebbe aumentante per $M$. Sia $w$ il primo vertice di $Q$ su $P$. Ogni vertice di $P$ è coperto da $M'$ con un arco di $P$. Se $w$ fosse in $X$, allora $Q$ entrerebbe in $w$ lungo l'arco di $M'$ incidente a $w$, che sta su $P$, e un vertice precedente di $Q$ starebbe su $P$. Quindi $w \in Y$, e $Q$ entra in $w$ lungo un arco fuori da $M'$ e fuori da $P$, quindi fuori da $M$. Se $w \ne y'$, l'arco di $P$ da $w$ verso $y'$ appartiene a $M$. Quindi la parte di $Q$ da $u$ a $w$, seguita dalla parte di $P$ da $w$ a $y'$, è un cammino alternato per $M$. Il suo estremo $y'$ è libero per $M$, e $u$ è libero per $M$, poiché $M'$ copre tutti i vertici che $M$ copre. Quindi è un cammino aumentante per $M$ da $u$, una contraddizione.
:::

Hopcroft e Karp trovarono nel 1973 un metodo più veloce [@hopcroft1973]. Ogni giro trova molti cammini aumentanti di lunghezza minima senza vertici comuni ed esegue lo scambio su tutti loro. Sono necessari solo circa $2 \sqrt{n}$ giri, quindi il tempo è proporzionale a $m \sqrt{n}$.

## Una copertura dall'ultima ricerca

Quando l'algoritmo si ferma, le ultime ricerche danno anche una dimostrazione che l'accoppiamento è massimo. Sia $Z$ l'insieme dei vertici raggiunti da un cammino alternato da qualche vertice libero di $X$, inclusi i vertici liberi di $X$. Sia
$$ C = (X \setminus Z) \cup (Y \cap Z) , \qquad S = X \cap Z . $$

::: proposition prop:match-cover-from-search (La ricerca dà una copertura e un insieme di Hall) {lean="none: needs the state of the last search of `matchBipartite`; the proof is long"}
Sia $M$ un accoppiamento massimo di un grafo bipartito. Allora $C$ è una copertura di vertici con $\lvert C \rvert = \lvert M \rvert$. Inoltre $N(S) = Y \cap Z$, e $\lvert S \rvert - \lvert N(S) \rvert$ è il numero dei vertici liberi di $X$.
:::

::: proof
Un vertice $y \in Y \cap Z$ è coperto da $M$, altrimenti il cammino che lo raggiunge sarebbe aumentante. Il suo partner è raggiunto successivamente, quindi appartiene a $Z$. Un vertice di $X \cap Z$ coperto da $M$ è raggiunto dal suo partner, poiché i cammini tornano a $X$ solo lungo archi di $M$. Quindi gli archi di $M$ mettono in corrispondenza $Y \cap Z$ con i vertici coperti di $S$, e $\lvert S \rvert - \lvert Y \cap Z \rvert$ è il numero dei vertici liberi di $X$.

Sia $xy$ un arco con $x \in S$. Se $xy \notin M$, allora il cammino che raggiunge $x$ continua verso $y$, quindi $y \in Z$. Se $xy \in M$, allora $y \in Z$ per il paragrafo precedente. Quindi ogni arco ha un estremo in $X \setminus Z$ o in $Y \cap Z$, e $C$ è una copertura di vertici. Inoltre $N(S) \subseteq Y \cap Z$, e l'altra inclusione vale poiché ogni vertice di $Y \cap Z$ è raggiunto da un vertice di $S$.

Ogni vertice libero di $X$ appartiene a $Z$, quindi ogni vertice di $C$ è coperto da $M$. Nessun arco di $M$ ha entrambi gli estremi in $C$, poiché il partner di un vertice di $Y \cap Z$ appartiene a $Z$. Quindi l'applicazione che manda ogni vertice di $C$ nel suo arco di $M$ è iniettiva, e $\lvert C \rvert \le \lvert M \rvert$, e la @prop:match-weak-duality dà l'uguaglianza.
:::

Quindi l'algoritmo dà una seconda dimostrazione del @thm:konig. Risponde anche al @pit:match-hall-all-sets: quando $M$ non copre $X$, l'insieme $S$ ha meno vicini di elementi. La funzione `Cover` di `examples/D1/matching` calcola $Z$ con una seconda visita in profondità da tutti i vertici liberi di $X$, e restituisce $C$.


Nella @fig:matching solo $x_5$ è libero in $X$. I cammini alternati da $x_5$ raggiungono $y_1$ e $y_3$, poi i loro partner $x_4$ e $x_2$, e nessun altro vertice. Quindi $S = \{x_2, x_4, x_5\}$, come nella @fig:hall-violator, e $C = \{x_1, x_3, y_1, y_3\}$, come nella @fig:konig-cover.

::: pitfall pit:match-odd-cycles (La ricerca richiede un grafo bipartito)
Il @thm:berge vale per tutti i grafi, ma la ricerca dell'@alg:bipartite-matching no. Considera il ciclo $(r, a, b, c, d)$, un vertice aggiuntivo $f$ adiacente ad $a$, e $M = \{ab, cd\}$. Il cammino $(r, d, c, b, a, f)$ è aumentante. Una ricerca da $r$ che visita prima $a$ prosegue verso $b$, $c$ e $d$, e poi si ferma, poiché $a$ è già stato visitato. In un ciclo dispari un vertice può essere raggiunto sia in una posizione dispari sia in una posizione pari di un cammino. Edmonds risolse il problema nel 1965: il suo algoritmo riduce un ciclo dispari così, chiamato [fiore]{.idx}, a un singolo vertice [@edmonds1965].
:::

::: check chk:match-augmenting
1. Nella @fig:augmenting-path, trova un secondo cammino aumentante per l'accoppiamento goloso, e l'accoppiamento dopo lo scambio lungo di esso.
2. Nel cammino $P_6 = (v_1, \dots, v_6)$ sia $M = \{v_2 v_3, v_4 v_5\}$. Trova un cammino aumentante, e dimostra che $M$ è massimale ma non massimo.
3. Esegui l'@alg:bipartite-matching su $K_{3,3}$ con i vertici di $X$ nell'ordine $x_1, x_2, x_3$ e ogni lista di vicini nell'ordine $y_1, y_2, y_3$. Quale accoppiamento restituisce?
:::
