---
title: Colorazioni dei vertici e numero cromatico
source: content/D1-discrete-mathematics/13-colorings-planar/01-vertex-colorings.md
source_hash: "4bd9622c"
translator: agent
reviewed_by: ""
---

Una scuola organizza sei esami in una settimana: matematica, fisica, chimica, biologia, storia e arte. Due esami che hanno uno studente in comune non possono svolgersi nello stesso momento. Matematica ha uno studente in comune con ciascuno degli altri cinque esami. Gli altri cinque esami formano un anello di conflitti: fisica con chimica, chimica con biologia, biologia con storia, storia con arte, e arte con fisica. Di quante fasce orarie ha bisogno la scuola?

Costruisci un grafo con un vertice per ogni esame e un arco per ogni conflitto. Un orario settimanale è una colorazione di questo grafo, con le fasce come colori: i due estremi di ogni arco ricevono fasce diverse. Rispondiamo alla domanda nell'@ex:col-wheel.

## Colorazioni

::: definition def:coloring (Colorazione)
Sia $G$ un grafo con insieme dei vertici $V$, e sia $k \ge 1$ un intero. Una **colorazione** di $G$ con $k$ colori, o una $k$-colorazione, è una funzione $c \colon V \to \{1, \dots, k\}$ tale che $c(u) \ne c(v)$ per ogni arco $uv$ di $G$. Il grafo $G$ è $k$-colorabile se ammette una $k$-colorazione. Per ogni colore $i$, l'insieme $c^{-1}(i)$ dei vertici di colore $i$ è una classe di colore.
:::

::: lean def:coloring
:::

Alcuni libri chiamano le nostre colorazioni «colorazioni proprie» e ammettono come colorazione qualsiasi funzione $V \to \{1, \dots, k\}$. Una $k$-colorazione non deve per forza usare tutti i $k$ colori, quindi un grafo $k$-colorabile è anche $(k+1)$-colorabile.

Un grafo con $n$ vertici è $n$-colorabile, dato che possiamo assegnare a ogni vertice un colore tutto suo. Quindi il minimo $k$ della definizione seguente esiste.

::: definition def:chromatic-number (Numero cromatico)
Il **numero cromatico** $\chi(G)$ di un grafo $G$ con almeno un vertice è il minimo $k$ tale che $G$ sia $k$-colorabile.
:::

::: lean def:chromatic-number
:::

Per dimostrare che $\chi(G) = k$ si dà una colorazione con $k$ colori, il che mostra che $\chi(G) \le k$, e si dimostra che non esiste nessuna colorazione con $k - 1$ colori, il che mostra che $\chi(G) \ge k$.

::: example ex:col-first-values (Primi numeri cromatici)
1. Il grafo completo $K_n$ ha $\chi(K_n) = n$. Due vertici qualsiasi sono uniti da un arco, quindi hanno bisogno di colori diversi, e $n$ colori bastano.
2. Un grafo con almeno un vertice e nessun arco ha numero cromatico 1: basta un colore per tutti i vertici.
3. Un grafo con almeno un arco ha numero cromatico almeno 2, poiché i due estremi dell'arco hanno colori diversi.
4. La carta della @fig:map-coloring ha numero cromatico 4. La figura dà una colorazione con quattro colori, e la didascalia indica un ostacolo ai tre colori, che spieghiamo nell'@ex:col-wheel.
:::

::: example ex:col-not-coloring (Una funzione che non è una colorazione)
Numera i vertici del ciclo $C_4$ in ordine come $1, 2, 3, 4$, e assegna loro i colori $1, 1, 2, 2$. Questa è una funzione dai vertici a $\{1, 2\}$, ma non è una colorazione: l'arco dal vertice 1 al vertice 2 ha entrambi gli estremi di colore 1. I colori $1, 2, 1, 2$ danno una 2-colorazione, quindi $\chi(C_4) = 2$.
:::

## Clique e insiemi indipendenti

::: definition def:col-clique-independent (Clique e insiemi indipendenti)
Sia $G$ un grafo. Un insieme $S$ di vertici è una **clique** se due vertici qualsiasi di $S$ sono uniti da un arco. È un **insieme indipendente** se nessun arco unisce due vertici di $S$. Il **numero di clique** $\omega(G)$ è la massima dimensione di una clique, e il **numero di indipendenza** $\alpha(G)$ è la massima dimensione di un insieme indipendente.
:::

::: lean def:col-clique-independent
:::

Ogni classe di colore di una colorazione è un insieme indipendente, poiché un arco interno a una classe avrebbe due estremi dello stesso colore. Quindi una colorazione con $k$ colori è una partizione dei vertici in $k$ insiemi indipendenti, dove ammettiamo parti vuote.

::: proposition prop:col-lower-bounds (Due stime dal basso)
Sia $G$ un grafo con $n \ge 1$ vertici. Allora
$$ \chi(G) \ge \omega(G) \qquad \text{e} \qquad \chi(G) \ge \frac{n}{\alpha(G)} . $$ {#eq:col-lower-bounds}
:::

::: proof
Sia $c$ una colorazione con $k = \chi(G)$ colori. I vertici di una clique $S$ hanno colori a due a due diversi, quindi $c$ è iniettiva su $S$ e $\lvert S \rvert \le k$. Questo vale per una clique di massima dimensione, quindi $\omega(G) \le k$. Per la seconda stima, le $k$ classi di colore sono insiemi indipendenti, quindi ognuna ha al più $\alpha(G)$ vertici. Formano una partizione dell'insieme dei vertici, quindi $n \le k \, \alpha(G)$.
:::

::: lean prop:col-lower-bounds
:::

::: example ex:col-wheel (Gli esami della scuola)
Il grafo degli esami è la ruota $W_5$: un centro, la matematica, unito ai cinque vertici di un ciclo $C_5$. Un triangolo è una clique, e $W_5$ non ha clique di dimensione 4. Quindi $\omega(W_5) = 3$, e la prima stima dà $\chi(W_5) \ge 3$.

Possiamo fare di meglio. In $C_5$ un insieme indipendente ha al più 2 vertici, poiché tre vertici di un 5-ciclo contengono sempre due vicini. Quindi $\alpha(C_5) = 2$ e per l'@eq:col-lower-bounds il ciclo $C_5$ ha bisogno di almeno $5/2$, cioè 3, colori. Il centro è unito a tutti e cinque i vertici del ciclo, quindi ha bisogno di un colore che il ciclo non usa. Perciò $\chi(W_5) \ge 4$. Quattro colori bastano: colora il ciclo $1, 2, 1, 2, 3$ e il centro 4. La scuola ha bisogno di quattro fasce.
:::

Allo stesso modo, lo stato di colore 4 nella @fig:map-coloring è il centro di una ruota $W_5$, quindi la carta ha bisogno di quattro colori.

Un sottografo $H$ di $G$ non ha bisogno di più colori di $G$: una colorazione di $G$, ristretta ai vertici di $H$, è una colorazione di $H$. Quindi $\chi(H) \le \chi(G)$. In Lean con Mathlib, `SimpleGraph.Colorable.mono` dice questo per la colorabilità.

::: pitfall pit:col-clique-not-enough (Un numero cromatico grande non richiede una clique grande)
Un grafo può avere bisogno di molti colori senza una clique grande: la ruota $W_5$ ha $\omega(W_5) = 3$ ma $\chi(W_5) = 4$, e il divario può essere grande quanto vuoi. Nell'@exr:col-mycielski costruisci grafi senza triangoli, quindi con $\omega = 2$, e con qualsiasi numero cromatico tu voglia.
:::

::: check chk:col-colorings
1. Trova $\chi(C_6)$, con una colorazione e un ragionamento per la stima dal basso.
2. Trova $\omega$ e $\alpha$ del grafo bipartito completo $K_{3,4}$.
3. Un grafo ha 10 vertici e numero di indipendenza 3. Che cosa dice la @prop:col-lower-bounds sul suo numero cromatico?
:::
