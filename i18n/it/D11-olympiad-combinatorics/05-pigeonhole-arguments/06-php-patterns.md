---
title: Configurazioni monotone
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/06-php-patterns.md
source_hash: "7a482bcf"
translator: agent
reviewed_by: ""
---

Il teorema di Erdős-Szekeres del Capitolo 4 di D1 afferma che ogni successione di $rs + 1$ numeri reali distinti ha una sottosuccessione crescente di lunghezza $r + 1$ o una sottosuccessione decrescente di lunghezza $s + 1$ (@thm:erdos-szekeres). La sua dimostrazione era un solo uso del principio dei cassetti. Assegna a ogni termine la lunghezza della sottosuccessione crescente più lunga che termina in esso. Se nessuna etichetta supera $r$, allora $rs + 1$ termini condividono $r$ etichette, e qualche etichetta è condivisa da $s + 1$ termini. Due termini con la stessa etichetta non possono crescere da sinistra a destra, perché altrimenti il secondo avrebbe un'etichetta più grande. Quindi quei $s + 1$ termini decrescono.

Il teorema trova un ordine in qualsiasi successione abbastanza lunga. Questa sezione lo usa e poi dimostra una versione per punti nel piano, dove l'ordine riguarda le pendenze.

## Successioni in azione

::: example ex:php-points-chain (Una catena di punti)
Siano dati $n^2 + 1$ punti nel piano con ascisse tutte diverse e ordinate tutte diverse. Allora $n + 1$ di essi formano una catena crescente o una catena decrescente. Ordina i punti per ascissa e leggi le loro ordinate in quell'ordine. Ottieni una successione di $n^2 + 1$ numeri distinti, e il @thm:erdos-szekeres con $r = s = n$ fornisce una sottosuccessione crescente o decrescente di lunghezza $n + 1$.
:::

Il passaggio dalle successioni ai punti consiste nell'ordinare rispetto a una coordinata e leggere l'altra. Con più coordinate, applica di nuovo il teorema alla catena ottenuta. L'@exr:php-chain-space fa questo per punti nello spazio.

## Coppe e cappucci

Un insieme di punti è in posizione generale quando i suoi punti sono a tre a tre non allineati e hanno ascisse tutte diverse. Per punti di questo tipo, ordinati secondo $x$, una catena crescente è quella in cui ogni pendenza tra punti vicini è positiva. Ecco una configurazione più fine. Una $k$-coppa è un elenco di $k$ punti $p_1, \dots, p_k$, ordinati secondo $x$, in cui le pendenze dei segmenti $p_1 p_2, p_2 p_3, \dots, p_{k-1} p_k$ crescono. La linea si piega verso l'alto, come il grafico di $x^2$. Un $k$-cappuccio è un elenco in cui le pendenze decrescono, così che la linea si piega verso il basso. Due punti formano sia una 2-coppa sia un 2-cappuccio.

::: theorem thm:php-cups-caps (Coppe e cappucci)
Siano $k, l \ge 2$ e sia $f(k, l) = \binom{k + l - 4}{k - 2} + 1$. Allora ogni insieme di $f(k, l)$ punti in posizione generale contiene una $k$-coppa o un $l$-cappuccio [@erdos1935].
:::

Per $k = 2$ o $l = 2$, il numero $f(k, l)$ è 2, e due punti formano una 2-coppa e un 2-cappuccio. Per $k$ e $l$ maggiori, la regola del triangolo di Tartaglia dà $f(k - 1, l) + f(k, l - 1) - 1 = f(k, l)$, poiché
$$ \binom{k + l - 5}{k - 3} + \binom{k + l - 5}{k - 2} = \binom{k + l - 4}{k - 2} . $$

::: proof
Procediamo per induzione su $k + l$, e i casi con $k = 2$ o $l = 2$ sono verificati. Siano $k, l \ge 3$ e sia $S$ un insieme di $f(k, l)$ punti in posizione generale senza alcuna $k$-coppa e senza alcun $l$-cappuccio. Sia $T$ l'insieme dei punti di $S$ che sono l'ultimo punto di una qualche $(k - 1)$-coppa.

L'insieme $S \setminus T$ non contiene alcuna $(k - 1)$-coppa, perché l'ultimo punto di una tale coppa starebbe in $T$. Non contiene nemmeno un $l$-cappuccio. Quindi $\lvert S \setminus T \rvert < f(k - 1, l)$ per l'ipotesi induttiva, cioè $\lvert S \setminus T \rvert \le f(k - 1, l) - 1$. Allora
$$ \lvert T \rvert \ge f(k, l) - f(k - 1, l) + 1 = f(k, l - 1) . $$
Per l'ipotesi induttiva, $T$ contiene una $k$-coppa o un $(l - 1)$-cappuccio. Una $k$-coppa è esclusa, quindi $T$ contiene un $(l - 1)$-cappuccio $q_1, q_2, \dots, q_{l-1}$, ordinato per $x$.

Il punto $q_1$ sta in $T$, quindi è l'ultimo punto di una $(k - 1)$-coppa $p_1, \dots, p_{k-2}, q_1$. Confronta la pendenza $a$ di $p_{k-2} q_1$ con la pendenza $b$ di $q_1 q_2$. Sono diverse, perché i punti sono a tre a tre non allineati. Se $a < b$, allora $p_1, \dots, p_{k-2}, q_1, q_2$ è una $k$-coppa. Se $a > b$, allora $p_{k-2}, q_1, q_2, \dots, q_{l-1}$ è un $l$-cappuccio. Entrambi sono esclusi, e questa contraddizione dimostra il teorema.
:::

Il principio dei cassetti è il passaggio che divide $S$ in $T$ e $S \setminus T$: una delle due parti deve essere grande. La dimostrazione unisce una coppa che termina in $q_1$ con un cappuccio che inizia in $q_1$, e una delle due configurazioni si allunga di un punto.

Il conteggio è esatto: per ogni $k$ e $l$ esistono insiemi di $f(k, l) - 1$ punti in posizione generale senza alcuna $k$-coppa e senza alcun $l$-cappuccio. Per $k = l = 4$ il conteggio è $\binom42 + 1 = 7$, e la @fig:php-patterns mostra sei punti senza 4-coppe e senza 4-cappucci.

## Poligoni convessi

Una coppa, unita in ordine e chiusa dal segmento che porta dall'ultimo punto al primo, è un poligono convesso, poiché piega sempre dalla stessa parte. Lo stesso vale per un cappuccio. Con $k = l = n$, il @thm:php-cups-caps dà il corollario seguente. Se i punti sono solo a tre a tre non allineati, ruota leggermente il piano in modo che le ascisse siano tutte diverse.

::: corollary cor:php-convex-polygon (Poligoni convessi)
Tra $\binom{2n - 4}{n - 2} + 1$ punti qualsiasi del piano, a tre a tre non allineati, vi sono $n$ punti che sono i vertici di un poligono convesso.
:::

Per $n = 4$ il corollario richiede 7 punti, ma 5 sono sufficienti. Era la domanda di Esther Klein, da cui è nato tutto.

::: proposition prop:php-klein (Cinque punti)
Tra cinque punti qualsiasi del piano, a tre a tre non allineati, quattro sono i vertici di un quadrilatero convesso.
:::

::: proof
Il più piccolo poligono convesso che contiene i cinque punti ha alcuni di essi come vertici. Se ne ha quattro o cinque, quattro di quei vertici formano un quadrilatero convesso. Altrimenti è un triangolo $ABC$, e gli altri due punti $P$ e $Q$ stanno al suo interno. La retta $PQ$ non passa per nessun vertice, quindi lascia due vertici da una parte, diciamo $A$ e $B$, e il terzo dall'altra parte. Dimostriamo che nessuno dei punti $A$, $B$, $P$, $Q$ sta nel triangolo formato dagli altri tre. Il triangolo $ABQ$ interseca la retta $PQ$ solo in $Q$, quindi non contiene $P$, e allo stesso modo $ABP$ non contiene $Q$. Il triangolo $BPQ$ sta in $ABC$, e un vertice di $ABC$ non è compreso tra altri due punti di $ABC$. Quindi $BPQ$ contiene $A$ solo se $A$ è uno tra $B$, $P$, $Q$, e non lo è. Allo stesso modo $APQ$ non contiene $B$. Quindi i quattro punti sono i vertici di un quadrilatero convesso.
:::

::: figure fig:php-patterns {fig=d11-php-patterns}
Primo riquadro: cinque punti, tre sul triangolo che li circonda e due all'interno. La retta per i due punti interni lascia due vertici da una parte, e questi quattro punti formano il quadrilatero convesso ombreggiato. Secondo riquadro: sei punti senza 4-coppe e senza 4-cappucci. La linea continua è una 3-coppa e quello tratteggiato è un 3-cappuccio.
:::

La domanda di Klein porta a chiedere qual è il numero minimo di punti che garantisce un $n$-gono convesso. La risposta è 5 per $n = 4$, per la @prop:php-klein, e 9 per $n = 5$. Il corollario dà la stima dall'alto $\binom{2n-4}{n-2} + 1$, ben lontano dal valore esatto, che per $n$ grandi è ancora sconosciuto.

::: check chk:php-patterns
1. Trova la sottosuccessione crescente e la sottosuccessione decrescente più lunghe di $3, 1, 4, 5, 9, 2, 6, 8, 7$, e confronta le loro lunghezze con il @thm:erdos-szekeres.
2. Dimostra che i punti $(0, 0)$, $(1, 1)$, $(2, 4)$, $(3, 9)$ formano una 4-coppa. Quali elenchi di punti formano un $n$-cappuccio per ogni $n$?
3. Nella dimostrazione del @thm:php-cups-caps, perché $T$ non è vuoto?
:::
