---
title: Una galleria di funzioni
source: content/N1-calculus/05-continuity/06-cont-gallery.md
source_hash: "cf020d27"
translator: agent
reviewed_by: ""
---

L'idea di funzione continua come grafico tracciato senza staccare la penna è una buona guida per le funzioni che si vedono a scuola. La definizione con $\varepsilon$ e $\delta$ ammette funzioni molto più strane, e questa sezione ne mostra tre. Ognuna mette alla prova la definizione in modo diverso, e tutte ritornano più avanti nel libro.

La prima è la funzione di Dirichlet dell'@ex:cont-sequential-no-limit, con $D(x) = 1$ per $x$ razionale e $D(x) = 0$ per $x$ irrazionale. La @fig:cont-dirichlet cerca di disegnarla. Un disegno può mostrare solo un numero finito di punti, quindi si vedono due file di puntini. Nel grafico vero, su nessuna delle due file l'occhio potrebbe distinguere un'interruzione, perché ogni intervallo contiene punti di entrambi i tipi.

::: figure fig:cont-dirichlet {fig=n1-dirichlet width=0.8}
La funzione di Dirichlet su $[0, 1]$: il valore 1 nei razionali (qui le frazioni con denominatore al massimo 30) e 0 negli irrazionali (qui 120 multipli di $\sqrt2$, ridotti a $[0, 1]$). Ogni intervallo contiene punti di entrambe le linee, quindi la funzione non ha limite in nessun punto.
:::

::: proposition prop:cont-dirichlet (La funzione di Dirichlet non è continua in nessun punto)
La funzione di Dirichlet è discontinua in ogni numero reale.
:::

::: proof
L'@ex:cont-sequential-no-limit fornisce, per ogni $a$, successioni $x_n \to a$ di razionali e $y_n \to a$ di irrazionali, con $D(x_n) = 1$ e $D(y_n) = 0$ per ogni $n$. Al più una delle due successioni costanti tende a $D(a)$, quindi la condizione del @cor:cont-sequential non è soddisfatta.
:::

::: lean prop:cont-dirichlet
:::

Moltiplica $D$ per $x$: la funzione $x D(x)$ è continua nell'unico punto 0 e in nessun altro (@exr:cont-one-point). Una modifica più piccola dà una funzione continua in molti punti. Scrivi ogni numero razionale $x$ come frazione $p/q$ ridotta ai minimi termini con $q \ge 1$, e definisci la **funzione di Thomae** come
$$ T(x) = \begin{cases} 1/q & \text{se } x = p/q \text{ ridotta ai minimi termini}, \\ 0 & \text{se } x \text{ è irrazionale}. \end{cases} $$
Quindi $T(0) = T(1) = 1$, $T(\tfrac12) = \tfrac12$, $T(\tfrac13) = T(\tfrac23) = \tfrac13$, e $T(\tfrac{7}{10}) = \tfrac1{10}$. La @fig:cont-thomae mostra perché qualcuno la chiama «funzione popcorn». I valori grandi sono pochi: sopra qualsiasi livello $\varepsilon$ ci sono solo un numero finito di punti in $[0, 1]$.

::: figure fig:cont-thomae {fig=n1-thomae width=0.8}
La funzione di Thomae su $[0, 1]$, disegnata nelle frazioni con denominatore al massimo 40. Sopra il livello tratteggiato $\varepsilon = \tfrac15$ ci sono solo sette punti, le frazioni con $q \le 4$ (disegnate più grandi). Vicino a un punto $a$ diverso da questi sette, tutti i valori stanno sotto $\varepsilon$.
:::

::: proposition prop:cont-thomae (Funzione di Thomae)
Per ogni numero reale $a$, $\lim_{x \to a} T(x) = 0$. Quindi $T$ è continua in ogni numero irrazionale e discontinua in ogni numero razionale.
:::

::: proof
La funzione ha periodo 1, perché $p/q$ e $p/q + 1 = (p + q)/q$, ridotte ai minimi termini, hanno lo stesso denominatore. Quindi basta considerare $a$ con $0 < a < 1$; gli altri punti si trattano con piccole modifiche. Sia $\varepsilon > 0$ e scegliamo un intero $m$ con $1/m < \varepsilon$. Le frazioni in $[0, 1]$ con denominatore $q \le m$ sono in numero finito, al massimo $2 + 3 + \dots + (m + 1)$. Quindi tra quelle diverse da $a$ ce n'è una più vicina ad $a$, a una distanza $\delta > 0$. Ogni $x \ne a$ con $|x - a| < \delta$ è allora o irrazionale, con $T(x) = 0$, o una frazione con denominatore $q > m$, con $T(x) = 1/q < 1/m < \varepsilon$. Quindi $|T(x) - 0| < \varepsilon$, e il limite è 0.

Se $a$ è irrazionale, allora $T(a) = 0$ coincide con il limite, e $T$ è continua in $a$. Se $a = p/q$ è razionale, allora $T(a) = 1/q > 0$ differisce dal limite, e $T$ ha una discontinuità eliminabile in $a$.
:::

La funzione di Thomae è continua negli irrazionali e in nessun altro punto. Il caso opposto è impossibile: nessuna funzione è continua nei razionali e discontinua negli irrazionali. Questo è l'@exr:cont-thomae-volterra, al livello 4.

La terza funzione oscilla, ma sempre meno. Usa la funzione $\sin$, che il Capitolo 16 definisce; qui ci serve solo che $\sin$ sia definita su $\mathbb{R}$ e che $|\sin t| \le 1$. Sia
$$ g(x) = x \sin(1/x) \text{ per } x \ne 0 , \qquad g(0) = 0 . $$
Il grafico della @fig:cont-x-sin-inv-x attraversa l'asse nei punti $1/(k\pi)$, infinite volte vicino a 0. Incontra le rette $y = x$ e $y = -x$ infinite volte vicino a 0, dove $\sin(1/x) = \pm 1$, e non esce mai dalla regione compresa tra le due.

::: figure fig:cont-x-sin-inv-x {fig=n1-x-sin-inv-x width=0.8}
Il grafico di $x \sin(1/x)$ (il Capitolo 16 definisce $\sin$) tra le rette tratteggiate $y = x$ e $y = -x$. Le oscillazioni vicino a 0 sono infinite, ma la loro ampiezza diminuisce con $|x|$, quindi la funzione è continua in 0 con valore 0.
:::

::: example ex:cont-x-sin (Un'oscillazione che si smorza)
Poiché $|\sin(1/x)| \le 1$, si ha $-|x| \le g(x) \le |x|$. Le due funzioni esterne tendono a 0, quindi la @prop:cont-squeeze dà $\lim_{x \to 0} g(x) = 0 = g(0)$, e $g$ è continua in 0. Per $x \ne 0$ è continua per il @thm:continuity-algebra e il @thm:composition-continuous, dato che $\sin$ è continua, come si dimostra nel Capitolo 16. Confronta con $\sin(1/x)$ dell'@ex:cont-sequential-no-limit: non ha limite in 0, quindi nessun valore in 0 la rende continua. Il fattore $x$ schiaccia l'oscillazione verso 0.
:::

La galleria ritorna nei capitoli successivi. Il Capitolo 7 mostra che $x \sin(1/x)$ non ha derivata in 0, mentre $x^2 \sin(1/x)$ ce l'ha. Il Capitolo 10 mostra che la funzione di Thomae ha un integrale di Riemann e la funzione di Dirichlet non ce l'ha. Entrambi i fatti hanno la stessa origine: $T$ è piccola tranne che in pochi punti, mentre $D$ non è mai vicina a un singolo valore.

::: pitfall pit:cont-pen-picture
L'immagine di un grafico disegnato senza staccare la penna può trarre in inganno in entrambe le direzioni. La funzione di Thomae è continua in ogni irrazionale, ma nessuna parte del suo grafico si può disegnare con una penna. E $1/x$ su $\mathbb{R} \setminus \{0\}$ è una funzione continua il cui grafico richiede due tratti. La continuità è una proprietà dei singoli punti, definita con $\varepsilon$ e $\delta$. L'immagine della penna funziona per le funzioni su un intervallo, e il Capitolo 6 dimostra la parte che resta vera: il teorema dei valori intermedi.
:::

::: check chk:cont-gallery
1. Calcola $T(0.75)$, $T(\tfrac{6}{9})$ e $T(\sqrt2 - 1)$.
2. Per $\varepsilon = \tfrac14$, trova un $\delta$ che funzioni nella dimostrazione della @prop:cont-thomae in $a = 1/\sqrt2 \approx 0.7071$.
3. La funzione $x^2 D(x)$ è continua in 0? È continua in 1?
:::
