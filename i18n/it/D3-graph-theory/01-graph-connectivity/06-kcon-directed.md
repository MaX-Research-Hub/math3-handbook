---
title: Grafi orientati e cammini aumentanti
source: content/D3-graph-theory/01-graph-connectivity/06-kcon-directed.md
source_hash: "c849fcf7"
translator: agent
reviewed_by: ""
---

La dimostrazione di Menger del teorema di Menger è breve, ma non dice come trovare i cammini. D1 ha trovato un accoppiamento massimo di un grafo bipartito con [[augmenting-path|cammini aumentanti]] (@alg:bipartite-matching). La stessa idea trova anche i cammini disgiunti, e funziona meglio sui grafi orientati.

## Grafi orientati

::: definition def:kcon-directed-graph (Grafo orientato)
Un **grafo orientato** $D$ è formato da un insieme finito $V(D)$ di vertici e da un insieme $A(D)$ di [archi]{.idx} (orientati), ciascuno dei quali è una coppia ordinata $(u, v)$ di vertici distinti, scritta $uv$. L'arco $uv$ va dalla sua [coda]{.idx} $u$ alla sua [testa]{.idx} $v$. Il **grado uscente** $\deg^{+}(v)$ di un vertice $v$ è il numero di archi con coda $v$, e il **grado entrante** $\deg^{-}(v)$ è il numero di archi con testa $v$.
:::

::: lean def:kcon-directed-graph
:::

Ogni arco ha una coda e una testa, quindi
$$ \sum_{v} \deg^{+}(v) = \sum_{v} \deg^{-}(v) = \lvert A(D) \rvert , $$ {#eq:kcon-directed-handshake}
la forma orientata del lemma delle strette di mano (@thm:handshake). Un [cammino orientato]{.idx} da $s$ a $t$ è una sequenza di vertici distinti $s = v_0, v_1, \dots, v_k = t$ in cui ogni $v_{i-1}v_i$ è un arco. Due cammini orientati sono [disgiunti sugli archi]{.idx} quando nessun arco appartiene a entrambi.

::: theorem thm:kcon-menger-directed (Teorema di Menger per i grafi orientati) {lean="none: needs directed paths and flows, and the Digraph library of Mathlib has no walks"}
Siano $s \ne t$ due vertici di un grafo orientato $D$. Il numero massimo di cammini orientati disgiunti sugli archi da $s$ a $t$ è uguale al numero minimo di archi da togliere per non lasciare nessun cammino orientato da $s$ a $t$. Inoltre il minimo è raggiunto dall'insieme di tutti gli archi da $X$ a $V(D) \setminus X$, per un certo insieme $X$ che contiene $s$ e non contiene $t$.
:::

Una disuguaglianza vale come nella Sezione 5, e l'altra viene da un algoritmo.

## Flussi unitari e grafo residuo

Durante l'algoritmo un cammino può cedere un arco a un altro, quindi l'algoritmo ricorda solo l'insieme degli archi in uso. Un [flusso unitario]{.idx} da $s$ a $t$ è un insieme $F$ di archi tale che in ogni vertice diverso da $s$ e $t$ entrano tanti archi di $F$ quanti ne escono. Il suo [valore]{.idx} è il numero di archi di $F$ che escono da $s$ meno il numero di quelli che entrano in $s$. L'unione di $k$ cammini disgiunti sugli archi da $s$ a $t$ è un flusso unitario di valore $k$, e vale anche il viceversa.

::: lemma lem:kcon-flow-paths (Un flusso unitario contiene i propri cammini) {lean="none: needs network flows and their split into directed paths, which Mathlib does not have"}
Un flusso unitario di valore $k$ contiene $k$ cammini orientati disgiunti sugli archi da $s$ a $t$.
:::

::: proof
Usiamo l'induzione su $k$. Sia $k \ge 1$ e cammina da $s$ lungo gli archi di $F$, senza usare mai un arco due volte. In un vertice $v \notin \{s, t\}$ la passeggiata è entrata in $v$ una volta più di quante ne è uscita, quindi un arco non usato di $F$ esce da $v$. In $s$ esce un arco non usato, poiché gli archi di $F$ che escono da $s$ sono più di quelli che vi entrano. Quindi la passeggiata si ferma in $t$ e contiene un cammino orientato $P$ da $s$ a $t$. Gli archi di $F$ non appartenenti a $P$ formano un flusso unitario di valore $k - 1$.
:::

::: definition def:kcon-residual-graph (Grafo residuo)
Sia $F$ un flusso unitario in $D$. Il **grafo residuo** $D_F$ ha i vertici di $D$ e un arco per ogni arco $uv$ di $D$: l'arco $uv$ se $uv \notin F$, e l'arco inverso $vu$ se $uv \in F$. Un [cammino aumentante]{.idx} per $F$ è un cammino orientato da $s$ a $t$ in $D_F$.
:::

::: lean def:kcon-residual-graph
:::

Ogni arco di $D_F$ ricorda l'arco di $D$ da cui viene. Un arco inverso in un cammino aumentante significa che un cammino di $F$ cede l'arco $uv$ e prende un'altra strada.

::: algorithm alg:kcon-augment (Cammini disgiunti con cammini aumentanti)
1. poni $F = \varnothing$
2. ripeti:
3. $\quad$ visita $D_F$ in ampiezza a partire da $s$
4. $\quad$ se la visita non raggiunge $t$: fermati e restituisci $F$ e l'insieme $X$ dei vertici raggiunti
5. $\quad$ per ogni arco del cammino trovato fino a $t$: se viene da un arco $a \notin F$, aggiungi $a$ a $F$; altrimenti togli $a$ da $F$
:::

La dimostrazione seguente mostra che l'algoritmo è corretto e dimostra così il @thm:kcon-menger-directed.

::: proof
Dopo ogni passo $F$ è un flusso unitario e il suo valore cresce di uno. Infatti prendi un arco $uv$ del cammino. Aggiungendo $uv$ a $F$, oppure togliendo $vu$ da esso, il bilancio «archi uscenti meno archi entranti» cresce di uno in $u$ e cala di uno in $v$. Quindi il bilancio cambia solo in $s$ e $t$.

Ora supponi che la visita si fermi con l'insieme $X$, quindi $s \in X$ e $t \notin X$. Un arco $uv$ di $D$ con $u \in X$ e $v \notin X$ appartiene a $F$, altrimenti $D_F$ avrebbe l'arco $uv$ e la visita raggiungerebbe $v$. Un arco $vu$ di $D$ con $v \notin X$ e $u \in X$ non appartiene a $F$, per lo stesso motivo, con l'arco $uv$ di $D_F$. Somma il bilancio su $X$: conta solo $s$ e gli archi interni a $X$ si cancellano. Quindi il valore $k$ di $F$ è il numero di archi di $D$ che escono da $X$. Questi archi incontrano ogni cammino orientato da $s$ a $t$ e, per il @lem:kcon-flow-paths, $F$ contiene $k$ cammini disgiunti sugli archi.
:::

Ogni passo trova un cammino in tempo proporzionale a $n + m$ e i passi sono al più $\deg^{+}(s)$, poiché ogni cammino esce da $s$ per un arco proprio. Quindi l'algoritmo richiede un tempo proporzionale a $\deg^{+}(s)(n + m)$. La @fig:kcon-augment mostra un'esecuzione con due passi.

::: figure fig:kcon-augment {fig=d3-kcon-augment width=1.0}
Primo riquadro: il primo cammino aumentante $s\,a\,b\,t$. Secondo: il suo grafo residuo, in cui gli archi del cammino sono invertiti; il secondo cammino aumentante $s\,c\,b\,a\,d\,t$ usa l'arco inverso da $b$ a $a$. Terzo: il risultato, i due cammini disgiunti sugli archi $s\,a\,d\,t$ e $s\,c\,b\,t$.
:::

::: example
Nella @fig:kcon-augment gli archi sono $sa$, $sc$, $ab$, $ad$, $cb$, $bt$ e $dt$. La visita trova prima $s\,a\,b\,t$ e nessun cammino di $D$ evita i suoi archi, quindi un metodo goloso si ferma a un cammino. Il secondo passo usa l'arco $ba$ di $D_F$, quindi $ab$ esce da $F$, e $F$ contiene i due cammini del terzo riquadro. La terza visita raggiunge solo $s$, quindi $X = \{s\}$, con i due archi $sa$ e $sc$ che escono da esso.
:::

La funzione `MaxPaths` in `examples/D3/flow` esegue l'@alg:kcon-augment. Memorizza ogni arco $a$ di $D$ accanto al suo inverso, l'arco $a \oplus 1$. Ciascuno ha una capacità residua: 1 e 0 per un arco non usato, 0 e 1 per uno usato. Gli archi di $D_F$ sono quelli con capacità 1.

```go file=examples/D3/flow/flow.go region=augment
for flow < limit {
    via := make([]int, n) // via[v] is the arc along which the search reached v
    for v := range via {
        via[v] = -1
    }
    seen := make([]bool, n)
    seen[s] = true
    queue := []int{s}
    for len(queue) > 0 && !seen[t] { // breadth-first search in the residual graph
        u := queue[0]
        queue = queue[1:]
        for _, a := range d.out[u] {
            if v := d.head[a]; d.cap[a] > 0 && !seen[v] {
                seen[v], via[v] = true, a
                queue = append(queue, v)
            }
        }
    }
    if !seen[t] {
        break // no augmenting path: the vertices in seen give a cut of size flow
    }
    for v := t; v != s; v = d.head[via[v]^1] { // go back from t along the path
        d.cap[via[v]]--   // use the arc
        d.cap[via[v]^1]++ // and let a later path send the unit back
    }
    flow++
}
```

## Calcolo della connettività

Il teorema per i grafi orientati dà tutte e due le forme per i grafi non orientati. Per il @thm:kcon-menger-edge, sostituisci ogni arco $uv$ di $G$ con i due archi $uv$ e $vu$. I cammini disgiunti sugli archi in $G$ danno cammini orientati disgiunti sugli archi. Viceversa, prendi il flusso unitario $F$ dell'algoritmo. Se usa sia $uv$ sia $vu$, togli entrambi; così si ottiene un flusso unitario dello stesso valore. Allora i cammini del @lem:kcon-flow-paths usano ogni arco di $G$ al più una volta. Gli archi che escono da $X$ corrispondono agli archi del taglio $[X, \overline{X}]$ di $G$, che separa $x$ da $y$ e ha $k$ archi. Questo dimostra il @thm:kcon-menger-edge.

Per i cammini internamente disgiunti, dividi ogni vertice $v$ di $G$ in un ingresso $v^{-}$ e un'uscita $v^{+}$, uniti dall'arco $v^{-}v^{+}$, e sostituisci ogni arco $uv$ con gli archi $u^{+}v^{-}$ e $v^{+}u^{-}$. Un cammino orientato da $x^{+}$ a $y^{-}$ passa per ogni altro vertice $v$ con l'arco $v^{-}v^{+}$, quindi i cammini disgiunti sugli archi di questo grafo sono cammini internamente disgiunti di $G$. La funzione `Local` costruisce questo grafo, con $v^{-} = 2v$ e $v^{+} = 2v + 1$, ed esegue `MaxPaths`.

- $\kappa(G) = n - 1$ se $G$ è completo. Altrimenti un insieme separante minimo separa due vertici non adiacenti $x$ e $y$, quindi $\kappa(G)$ è il minimo del numero locale su tutte queste coppie. La funzione `Kappa` prende questo minimo, con al più $n^2/2$ esecuzioni di `Local`.
- Un taglio per archi minimo $[X, \overline{X}]$ ha il vertice $0$ da una parte e un vertice $t$ dall'altra. Quindi $\kappa'(G)$ è il minimo numero di cammini disgiunti sugli archi da $0$ a $t$, tra le $n - 1$ scelte di $t$, e `EdgeKappa` lo calcola.

`Kappa` richiede un tempo proporzionale a $n^3(n + m)$ e `EdgeKappa` un tempo proporzionale a $n\,m(n + m)$. I test le confrontano con una ricerca su tutti gli insiemi in 600 grafi casuali.

Se ogni arco $a$ può trasportare fino a $c(a)$ unità, gli stessi cammini aumentanti trovano un flusso massimo, e gli archi uscenti da $X$ danno un taglio della stessa capacità. Questo è il teorema del flusso massimo e taglio minimo di Ford e Fulkerson, trattato in C7 Ottimizzazione combinatoria.

::: check chk:kcon-directed
1. Orienta gli archi di $C_4$ in modo che ogni vertice abbia $\deg^{+}(v) = \deg^{-}(v) = 1$ e verifica l'@eq:kcon-directed-handshake.
2. Togli l'arco $dt$ dal grafo della @fig:kcon-augment. Esegui l'@alg:kcon-augment e indica l'insieme $X$ che restituisce.
3. Perché `EdgeKappa` ha bisogno solo delle coppie $(0, t)$, mentre `Kappa` ha bisogno di tutte le coppie non adiacenti?
:::
