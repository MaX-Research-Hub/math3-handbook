---
title: Cammini minimi
source: content/D1-discrete-mathematics/16-asymptotics/06-shortest-paths.md
source_hash: "e32bc44f"
translator: agent
reviewed_by: ""
---

Una carta stradale è un grafo i cui archi hanno una lunghezza. Per trovare il tragitto più breve da una città a tutte le altre, la visita in ampiezza non basta: conta gli archi, e un tragitto con più archi può essere più breve. Nel 1956 E. W. Dijkstra trovò un metodo che risolve questo problema, e lo pubblicò nel 1959 [@dijkstra1959].

## Distanze con pesi

Sia $G$ un grafo in cui ogni arco $e$ ha un peso $w(e) \ge 0$, come nei grafi pesati del Capitolo 11. La lunghezza di una passeggiata è la somma dei pesi dei suoi archi, ciascun arco contato tante volte quante la passeggiata lo usa. La distanza $d_w(s, v)$ è la lunghezza minima di una passeggiata da $s$ a $v$, e $d_w(s, v) = \infty$ quando nessuna passeggiata da $s$ raggiunge $v$. Quando tutti i pesi sono 1, questa è la distanza della @def:graph-distance.

Una lunghezza minima esiste. Una passeggiata da $s$ a $v$ contiene un cammino da $s$ a $v$ (@prop:walk-contains-path), i cui archi sono alcuni degli archi della passeggiata. Poiché i pesi sono non negativi, il cammino non è più lungo della passeggiata. I cammini sono in numero finito, quindi uno di essi ha la lunghezza minima, e nessuna passeggiata è più breve. Un cammino di questo tipo si dice cammino minimo.

I cammini minimi hanno una proprietà utile: ogni parte di un cammino minimo è un cammino minimo tra i suoi estremi. Se una parte potesse essere sostituita da una passeggiata più breve, l'intero cammino diventerebbe più breve. In particolare, se l'ultimo arco di un cammino minimo da $s$ a $v$ è $uv$, allora
$$ d_w(s, v) = d_w(s, u) + w(uv) . $$ {#eq:asy-last-edge}

## L'algoritmo

L'algoritmo di Dijkstra trova i vertici nell'ordine delle loro distanze da $s$. Mantiene un insieme $F$ di vertici conclusi, le cui distanze sono note, e per ogni altro vertice $v$ una distanza provvisoria $D(v)$: la lunghezza della migliore passeggiata verso $v$ trovata finora. In ogni passaggio conclude il vertice non concluso con la distanza provvisoria minima, e poi esamina gli archi uscenti da questo vertice.

::: algorithm alg:dijkstra (Algoritmo di Dijkstra)
In ingresso: un grafo con pesi $w(e) \ge 0$ e un vertice $s$.

1. poni $D(s) = 0$, e $D(v) = \infty$ per $v \ne s$; poni $F = \emptyset$
2. finché qualche vertice $v \notin F$ ha $D(v) < \infty$:
3. $\quad$ scegli fra questi il vertice $u$ con il più piccolo $D(u)$, e aggiungi $u$ a $F$
4. $\quad$ per ogni arco $uv$ con $v \notin F$:
5. $\quad\quad$ se $D(u) + w(uv) < D(v)$: poni $D(v) = D(u) + w(uv)$ e $P(v) = u$
6. restituisci $D$ e $P$
:::

::: lean alg:dijkstra
:::

La riga 5 si dice rilassamento dell'arco $uv$: la passeggiata verso $u$ trovata finora, seguita dall'arco $uv$, è una passeggiata migliore verso $v$. Il vertice $P(v)$ è il vertice che precede $v$ in questa passeggiata. La @fig:dijkstra-steps mostra un'esecuzione su un grafo con sei vertici.

::: figure fig:dijkstra-steps {fig=d1-dijkstra-steps width=1.0}
L'algoritmo di Dijkstra a partire da $s$ in quattro momenti. I vertici conclusi sono riempiti, e ogni vertice porta la sua distanza provvisoria $D$. Gli archi da $P(v)$ a $v$ sono disegnati più spessi, e una distanza che è diminuita rispetto al momento precedente è colorata. (a) Dopo che $s$ è stato concluso. (b) Dopo $b$: la distanza di $a$ scende da 4 a 3. (c) Dopo $a$ e $c$. (d) Alla fine; gli archi spessi formano un albero dei cammini minimi.
:::

Nell'esecuzione, l'algoritmo conclude $s$ (0), $b$ (1), $a$ (3), $c$ (8), $d$ (10) e $t$ (13). Quattro distanze provvisorie diminuiscono. Quando $b$ viene concluso, $D(a)$ passa da 4 a 3, e quando $a$ viene concluso, $D(c)$ passa da 9 a 8. Quando $c$ viene concluso, $D(d)$ passa da 11 a 10, e quando $d$ viene concluso, $D(t)$ passa da 14 a 13. Il cammino che da $t$ risale lungo $P$ è $t, d, c, a, b, s$, di lunghezza $3 + 2 + 5 + 2 + 1 = 13$.

::: theorem thm:dijkstra-correct (L'algoritmo di Dijkstra è corretto)
Sia $G$ un grafo finito con pesi $w(e) \ge 0$, e $s$ un vertice. Quando l'algoritmo di Dijkstra si ferma, $D(v) = d_w(s, v)$ per ogni vertice $v$. Per ogni $v \ne s$ con $D(v) < \infty$, la passeggiata che risale da $v$ lungo $P$ raggiunge $s$, e invertita è un cammino minimo da $s$ a $v$.
:::

::: proof
Chiamiamo $F$-passeggiata una passeggiata da $s$ a $v$ i cui vertici, ad eccezione al più di $v$, appartengono tutti a $F$. Mostriamo che l'algoritmo conserva tre invarianti.

(I1) Se $D(v) < \infty$, allora $D(v)$ è la lunghezza di una passeggiata da $s$ a $v$; per $v \ne s$, termina con l'arco da $P(v)$ a $v$, e $D(v) = D(P(v)) + w(P(v) v)$ con $P(v) \in F$. In particolare $D(v) \ge d_w(s, v)$.

(I2) $D(u) = d_w(s, u)$ per ogni $u \in F$.

(I3) Per $v \notin F$ con $F \ne \emptyset$, $D(v)$ è la lunghezza minima di una $F$-passeggiata da $s$ a $v$, oppure $\infty$ se non ce ne sono.

All'inizio $F$ è vuoto, $D(s) = 0$ è la lunghezza della passeggiata senza archi, e tutte e tre valgono. Considera un passaggio in cui $u$ viene aggiunto a $F$.

Innanzitutto, $D(u) = d_w(s, u)$. Nel primo passaggio $u = s$ e $D(s) = 0$. In un passaggio successivo, prendi una qualsiasi passeggiata $W$ da $s$ a $u$. Inizia in $F$, poiché $s$ è stato concluso per primo, e termina fuori da $F$. Sia $y$ il suo primo vertice fuori da $F$. La parte di $W$ da $s$ a $y$ è una $F$-passeggiata, quindi per (I3) la sua lunghezza è almeno $D(y)$, e $D(y) \ge D(u)$ per la scelta di $u$ alla riga 3. Il resto di $W$ ha lunghezza almeno 0, poiché i pesi sono non negativi. Quindi $W$ ha lunghezza almeno $D(u)$, e per (I1) $D(u)$ è la lunghezza di una passeggiata. Quindi $D(u) = d_w(s, u)$, e (I2) vale per $F \cup \{u\}$.

L'@exr:asy-dijkstra-invariant mostra che (I3) vale anche dopo il passaggio, e che le passeggiate che risalgono lungo $P$ sono cammini minimi quando il ciclo termina.
:::

::: lean thm:dijkstra-correct
:::

::: pitfall pit:asy-negative-weights (Pesi negativi)
La dimostrazione usa $w(e) \ge 0$ dove afferma che il resto di $W$ non è negativo. Senza questa ipotesi l'algoritmo può fallire. Considera i vertici $s$, $a$, $b$ e i pesi $w(sa) = 2$, $w(sb) = 3$ e $w(ab) = -2$. L'algoritmo conclude $s$, poi $a$ con $D(a) = 2$, poi $b$ con $D(b) = 0$. Ma il cammino $s, b, a$ ha lunghezza $3 - 2 = 1 < 2$. (In questo grafo la passeggiata $a, b, a, b, \dots$ ha perfino lunghezza arbitrariamente negativa, quindi $d_w$ non è definita.)
:::

## Il tempo di esecuzione

Supponi che il grafo abbia $n$ vertici e $m$ archi. Il ciclo viene eseguito al massimo $n$ volte. Se la riga 3 esamina tutti i vertici non conclusi, richiede al massimo $n$ passi per ogni giro. Nell'intera esecuzione, le righe 4 e 5 esaminano ogni arco al massimo due volte, una da ciascun estremo. Quindi questa versione semplice richiede $O(n^2 + m) = O(n^2)$ passi, poiché $m \le \binom{n}{2}$.

Per un grafo con pochi archi, come una carta stradale, è utile un metodo più rapido per trovare il più piccolo $D(u)$. Un [heap binario]{.idx} mantiene le coppie $(D(v), v)$ in un albero binario riempito livello per livello. Ogni vertice dell'albero contiene una coppia con un $D$ al più uguale a quelli dei suoi figli, quindi la radice contiene la più piccola. Inserire una coppia e togliere la radice sposta le coppie solo lungo un cammino dalla radice a una foglia. Un albero binario con $N$ vertici, riempito livello per livello, ha altezza $\lfloor \log_2 N \rfloor$ (confronta la @prop:tree-binary-height), quindi ciascuna di queste operazioni richiede $O(\log N)$ passi. La funzione `ShortestPaths` di `examples/D1/dijkstra` usa lo heap della libreria di Go. Quando $D(v)$ diminuisce, inserisce una nuova coppia, e ignora le vecchie coppie dei vertici conclusi.

Ogni rilassamento alla riga 5 inserisce una coppia, quindi lo heap riceve al massimo $1 + 2m$ coppie e ogni coppia viene tolta una volta. Con $\log(2m + 1) = O(\log n)$, il tempo di esecuzione è $O((n + m) \log n)$. Per una carta stradale con un milione di città e qualche milione di strade, si tratta di qualche migliaio di volte $10^7$ passi invece di $10^{12}$.

::: check chk:asy-dijkstra
1. Nella @fig:dijkstra-steps, cambia il peso dell'arco $bc$ da 8 a 4. Quali distanze cambiano, e in quale ordine l'algoritmo conclude i vertici?
2. Perché l'algoritmo non cambia mai $D(v)$ per un vertice concluso $v$?
3. Con tutti i pesi uguali a 1, in quale ordine l'algoritmo di Dijkstra conclude i vertici? Confronta con la visita in ampiezza.
:::
