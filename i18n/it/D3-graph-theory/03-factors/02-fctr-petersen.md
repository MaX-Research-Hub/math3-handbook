---
title: Ancora il teorema di Petersen
source: content/D3-graph-theory/03-factors/02-fctr-petersen.md
source_hash: "73e31698"
translator: agent
reviewed_by: ""
---

D1 ha dimostrato il teorema di Petersen: un grafo cubico senza ponti ha un accoppiamento perfetto (@thm:match-petersen). La dimostrazione conta gli archi tra un insieme $S$ e le componenti dispari di $G - S$. Lo stesso conteggio funziona per tutti i grafi regolari e dà un accoppiamento perfetto che evita alcuni archi scelti prima.

## Grafi regolari con alta connettività per archi

Come nel Capitolo 1, per un insieme $X$ di vertici, $[X, \overline{X}]$ è l'insieme degli archi con esattamente un estremo in $X$.

::: theorem thm:fctr-regular-edge-connected (Plesník) {lean="none: needs Tutte's theorem with a count of the edges from odd components; the proof is long"}
Sia $r \ge 2$ e sia $G$ un grafo $r$-regolare, $(r - 1)$-connesso per archi, con un numero pari di vertici. Allora per ogni insieme $F$ di al più $r - 1$ archi, il grafo $G - F$ ha un accoppiamento perfetto.
:::

::: proof
Verifichiamo la condizione del teorema di Tutte (@thm:gmat-tutte) per $G - F$. Sia $S$ un insieme di vertici e sia $q$ il numero delle componenti dispari di $G - F - S$. Sia $K$ l'insieme dei vertici di una di esse. La somma dei gradi in $G$ dei vertici di $K$ è $r \lvert K \rvert = 2 e(K) + \lvert [K, \overline{K}] \rvert$, dove $e(K)$ conta gli archi di $G$ interni a $K$. Poiché $\lvert K \rvert$ è dispari, $\lvert [K, \overline{K}] \rvert \equiv r \pmod 2$.

Poiché $n$ è pari e $\lvert K \rvert$ è dispari, $K \ne V(G)$. Quindi $[K, \overline{K}]$ separa $K$ dagli altri vertici, e per la connettività per archi si ha $\lvert [K, \overline{K}] \rvert \ge r - 1$. Per la parità, $\lvert [K, \overline{K}] \rvert \ge r$.

Un arco di $[K, \overline{K}]$ ha un estremo in $S$ oppure appartiene a $F$, altrimenti l'altro estremo starebbe in $K$. Un arco di $F$ appartiene ad al più due degli insiemi $[K, \overline{K}]$. Quindi almeno $rq - 2 \lvert F \rvert$ archi uniscono $S$ alle componenti dispari. I vertici di $S$ sono estremi di esattamente $r \lvert S \rvert$ archi, quindi
$$ rq - 2(r - 1) \le rq - 2 \lvert F \rvert \le r \lvert S \rvert . $$
Da questo segue $q \le \lvert S \rvert + 2 - 2/r < \lvert S \rvert + 2$. Il numero dei vertici di $G - F$ è pari, quindi $q \equiv \lvert S \rvert \pmod 2$, come nella @prop:gmat-deficiency-parity. Perciò $q \le \lvert S \rvert$ e il teorema di Tutte dà un accoppiamento perfetto di $G - F$.
:::

Entrambe le condizioni sono necessarie. Togliere tutti gli $r$ archi di un vertice lascia quel vertice isolato. Il grafo della @fig:tutte-odd di D1 è cubico e connesso, ma ha un ponte e non ha accoppiamenti perfetti. L'@exr:fctr-plesnik-sharp estende questo esempio a ogni $r$ dispari.

## Grafi cubici

Per $r = 3$ il teorema afferma che un grafo cubico senza ponti ha ancora un accoppiamento perfetto dopo che gli si tolgono due archi qualsiasi. Il risultato è di Schönberger.

::: theorem thm:fctr-schonberger (Schönberger) {lean="none: a long proof on cubic graphs without bridges"}
Sia $G$ un grafo cubico senza ponti e siano $e$ e $f$ due archi di $G$. Allora $G$ ha un accoppiamento perfetto che non contiene né $e$ né $f$.
:::

::: proof
Un grafo cubico soddisfa $3n = 2m$, quindi $n$ è pari, e lo stesso vale per ogni componente. Una componente senza ponti è 2-connessa per archi. Applica il @thm:fctr-regular-edge-connected con $r = 3$ a ogni componente $C$, con $F$ l'insieme degli archi di $C$ tra $e$ e $f$. L'unione degli accoppiamenti perfetti è un accoppiamento perfetto di $G$.
:::

Più di due archi non si possono chiedere: un accoppiamento perfetto di $K_4$ incontra ogni triangolo (@exr:fctr-small). Il teorema dà anche un accoppiamento perfetto che contiene un arco scelto a piacere, e così risolve di nuovo l'@exr:gmat-edge-through.

::: theorem thm:fctr-every-edge (Ogni arco in un accoppiamento perfetto) {lean="none: rests on thm:fctr-schonberger"}
In un grafo cubico senza ponti, ogni arco appartiene a un accoppiamento perfetto.
:::

::: proof
Sia $xy$ un arco e siano $e$ e $f$ gli altri due archi incidenti a $x$. Per il @thm:fctr-schonberger esiste un accoppiamento perfetto $M$ che evita $e$ e $f$. Copre $x$, quindi $xy \in M$.
:::

La @fig:fctr-every-edge illustra la dimostrazione sul grafo di Petersen.

::: figure fig:fctr-every-edge {fig=d3-fctr-every-edge width=0.38}
Il grafo di Petersen. Per inserire l'arco segnato $xy$ in un accoppiamento perfetto, evita i due archi tratteggiati incidenti a $x$. Gli archi spessi formano un accoppiamento perfetto di questo tipo.
:::

Se $M$ è un accoppiamento perfetto di un grafo cubico $G$, allora $G - M$ è 2-regolare, quindi è un 2-fattore. Quindi un grafo cubico senza ponti si divide in un 1-fattore e un 2-fattore. Quando il 2-fattore ha solo cicli pari, si divide a sua volta in due 1-fattori e $G$ è 1-fattorizzabile. Ciò avviene, per esempio, quando $G$ ha un ciclo hamiltoniano (@exr:fctr-hamiltonian-cubic).

## Ponti

Un ponte ha l'effetto opposto: sta per forza in ogni accoppiamento perfetto.

::: proposition prop:fctr-bridge-no-matching (Ponti nei grafi cubici) {lean="none: needs the parity of the two sides of a bridge in a cubic graph; the proof is long"}
Sia $G$ un grafo cubico con un ponte $e$. Allora ogni accoppiamento perfetto di $G$ contiene $e$. Quindi $G$ non ha 1-fattorizzazioni.
:::

::: proof
Sia $X$ l'insieme dei vertici della componente di $G - e$ che contiene un estremo di $e$. Allora $[X, \overline{X}] = \{e\}$ e $3 \lvert X \rvert = 2 e(X) + 1$. Quindi $\lvert X \rvert$ è dispari. Un accoppiamento perfetto $M$ accoppia i vertici di $X$, quindi un vertice di $X$ è accoppiato con un vertice esterno a $X$, e $e \in M$. I tre fattori di una 1-fattorizzazione sono accoppiamenti perfetti a due a due disgiunti e non possono contenere tutti $e$.
:::

La @fig:fctr-bridged-cubic mostra un grafo cubico con un ponte. Ammette un accoppiamento perfetto, come promette il @cor:gmat-petersen-again, ma non ha 1-fattorizzazioni. Con tre ponti incidenti a un vertice, come nella @fig:tutte-odd, il grafo non ha nessun accoppiamento perfetto.

::: figure fig:fctr-bridged-cubic {fig=d3-fctr-bridged-cubic width=0.55}
Un grafo cubico con un ponte $z z'$. Ogni lato ha cinque vertici, un numero dispari, quindi ogni accoppiamento perfetto usa il ponte. Gli archi spessi ne formano uno.
:::

::: check chk:fctr-petersen
1. Dove, nella dimostrazione del @thm:fctr-regular-edge-connected si usa che $\lvert F \rvert \le r - 1$? Dove si usa la connettività per archi?
2. Nella @fig:fctr-bridged-cubic, con quali vertici il vertice $z$ può essere accoppiato?
3. Trova un accoppiamento perfetto del grafo di Petersen della @fig:fctr-every-edge che contenga l'arco $0\,1$.
:::
