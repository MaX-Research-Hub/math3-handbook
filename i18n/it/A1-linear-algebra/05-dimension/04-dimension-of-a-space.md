---
title: Dimensione
source: content/A1-linear-algebra/05-dimension/04-dimension-of-a-space.md
source_hash: "82184a30"
translator: agent
reviewed_by: ""
---

Uno spazio ha molte basi. Il piano $\mathbb{R}^2$ ha la base $\mathbf{e}_1, \mathbf{e}_2$ e la base $(1, 2), (3, 4)$, e infinite altre. Tutte hanno due vettori. Il lemma di scambio mostra che ciò vale in ogni spazio di dimensione finita, e quindi il numero di vettori di una base è una proprietà dello spazio.

::: theorem thm:dimension-well-defined (Tutte le basi hanno la stessa lunghezza)
Siano $\mathbf{u}_1, \dots, \mathbf{u}_m$ e $\mathbf{w}_1, \dots, \mathbf{w}_n$ due basi di uno spazio vettoriale $V$. Allora $m = n$.
:::

::: proof
I vettori $\mathbf{u}_i$ sono linearmente indipendenti e stanno nel sottospazio generato dai $\mathbf{w}_j$, che è $V$. Quindi $m \le n$ per il @thm:exchange. Lo stesso ragionamento con le due basi nei ruoli invertiti dà $n \le m$.
:::

::: definition def:dimension (Dimensione)
La **dimensione** di uno spazio vettoriale $V$ di dimensione finita è il numero di vettori di una base di $V$. La indichiamo con $\dim V$.
:::

Per il @thm:basis-exists ogni spazio di dimensione finita ha una base, e per il @thm:dimension-well-defined tutte le sue basi danno lo stesso numero. Lo spazio formato dal solo vettore nullo ha la base vuota, quindi $\dim \{\mathbf{0}\} = 0$.

::: example ex:dimensions (Dimensioni di spazi noti)
1. $\dim \mathbb{R}^n = n$, per la base canonica. Su un campo qualsiasi, $\dim \mathbb{F}^n = n$.
2. $\dim \mathcal{P}_n = n + 1$, per la base $1, x, \dots, x^n$. Il conteggio include il polinomio costante 1.
3. $\dim \mathbb{R}^{m \times n} = mn$, per la base $E_{ij}$ dell'@ex:bases.
4. Il piano $x + y + z = 0$ ha dimensione 2, e ogni retta per $\mathbf{0}$ ha dimensione 1.
5. Il codice di Hamming della @sec:other-fields è un sottospazio di $\mathbb{F}_2^7$ di dimensione 4. Le sue 4 soluzioni speciali formano una base, e le $2^4 = 16$ combinazioni di esse sono le 16 parole di codice.
:::

L'ultimo esempio mostra un uso della dimensione su un campo finito. Un sottospazio di $\mathbb{F}_2^n$ di dimensione $d$ ha esattamente $2^d$ vettori, perché per la @prop:unique-combination ogni vettore è un'unica combinazione dei $d$ vettori di base, con pesi 0 o 1.

## Dimensione e rango

La @sec:bases ha trovato una base dello spazio nullo e dello spazio delle colonne di una matrice: le soluzioni speciali e le colonne con pivot. Ci sono $n - r$ soluzioni speciali e $r$ colonne con pivot, dove $r = \operatorname{rank} A$. Quindi per una matrice $m \times n$
$$ \dim C(A) = \operatorname{rank} A , \qquad \dim N(A) = n - \operatorname{rank} A . $$ {#eq:dim-column-null}
Il @thm:rank-nullity ora si scrive $\dim C(A) + \dim N(A) = n$. Questa forma usa solo gli spazi $C(A)$ e $N(A)$. Il Capitolo 2 contava i pivot, e il conteggio avrebbe potuto dipendere dall'ordine delle operazioni per righe; il @thm:rref-unique ha mostrato che non dipende. La dimensione dà una seconda spiegazione, poiché $\dim C(A)$ dipende solo dalle colonne.

## Sottospazi

Un sottospazio non può essere più grande dello spazio che lo contiene. La proposizione seguente rende preciso questo fatto.

::: proposition prop:subspace-dimension (Dimensione di un sottospazio)
Sia $W$ un sottospazio di uno spazio $V$ di dimensione finita. Allora $W$ è di dimensione finita e $\dim W \le \dim V$. Se $\dim W = \dim V$, allora $W = V$.
:::

::: proof
La @sec:bases ha mostrato che $W$ è di dimensione finita. Una base di $W$ è una lista indipendente in $V$, quindi per il @thm:basis-exists si estende a una base di $V$. Quindi $\dim W \le \dim V$. Se $\dim W = \dim V$, l'estensione non aggiunge alcun vettore, quindi la base di $W$ genera $V$, e $W = V$.
:::

L'@rem:subspaces-of-r3 ha elencato i sottospazi di $\mathbb{R}^3$ allora noti: $\{\mathbf{0}\}$, le rette e i piani per $\mathbf{0}$, e $\mathbb{R}^3$. Ora sappiamo che non ce ne sono altri. Un sottospazio di $\mathbb{R}^3$ ha dimensione 0, 1, 2 o 3. Un sottospazio di dimensione 1 è il sottospazio generato da un vettore non nullo, una retta. Un sottospazio di dimensione 2 è il sottospazio generato da due vettori indipendenti, un piano. Un sottospazio di dimensione 3 è $\mathbb{R}^3$ per la @prop:subspace-dimension. La @fig:subspace-lattice mostra una catena dei quattro tipi.

::: figure fig:subspace-lattice {fig=a1-subspace-lattice width=0.95}
Una catena di sottospazi di $\mathbb{R}^3$, uno per ogni dimensione. (a) Il solo vettore nullo, dimensione 0. (b) Una retta, dimensione 1. (c) Un piano che contiene la retta, dimensione 2. (d) L'intero spazio, dimensione 3. Per la @prop:subspace-dimension la dimensione cresce ogni volta che cresce il sottospazio.
:::

## Basta contare

In uno spazio di dimensione nota $n$, una lista di $n$ vettori richiede una sola delle due proprietà di una base. Questo dimezza il lavoro.

::: corollary cor:n-vectors-basis (Verificare una base con un conteggio)
Sia $\dim V = n$ e siano $\mathbf{v}_1, \dots, \mathbf{v}_n$ $n$ vettori di $V$.

1. Se sono linearmente indipendenti, formano una base di $V$.
2. Se generano $V$, formano una base di $V$.
:::

::: proof
Per il punto 1, estendiamo la lista a una base per il @thm:basis-exists. La base ha $n$ vettori per il @thm:dimension-well-defined, quindi l'estensione non aggiunge alcun vettore, e la lista è una base. Per il punto 2, la lista contiene una base per il @thm:basis-exists. Quella base ha $n$ vettori, quindi coincide con l'intera lista.
:::

Insieme al @thm:exchange questo dà tre regole per uno spazio di dimensione $n$. Più di $n$ vettori sono linearmente dipendenti. Meno di $n$ vettori non generano lo spazio. Ed esattamente $n$ vettori formano una base quando sono indipendenti, oppure quando generano lo spazio. Per $\mathbb{R}^n$ la terza regola riprende una parte del @thm:invertible-elementary: quando le $n$ colonne di una matrice quadrata $A$ sono indipendenti, $A$ è invertibile, e quindi $A\mathbf{x} = \mathbf{b}$ ha una soluzione per ogni $\mathbf{b}$.

::: example ex:counting (Basi tramite il conteggio)
1. I vettori $(1, 2, 3)$, $(0, 1, 2)$ e $(0, 0, 1)$ formano una base di $\mathbb{R}^3$. Sono indipendenti: in una relazione di dipendenza $a(1, 2, 3) + b(0, 1, 2) + c(0, 0, 1) = \mathbf{0}$ la prima componente dà $a = 0$, poi la seconda dà $b = 0$, poi la terza dà $c = 0$.
2. I polinomi $1$, $1 + x$ e $(1 + x)^2$ formano una base di $\mathcal{P}_2$. Hanno gradi 0, 1 e 2, e con lo stesso ragionamento dal grado più alto verso il basso risultano indipendenti.
3. Le matrici $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$ generano lo spazio delle matrici simmetriche $2 \times 2$, e sono indipendenti. Quindi quello spazio ha dimensione 3, e qualsiasi 3 matrici simmetriche $2 \times 2$ indipendenti formano una base.
:::

La libreria Lean di questo libro definisce $\dim V$ come `Module.finrank` di Mathlib, la lunghezza di una base. Dimostra il @thm:dimension-well-defined dal suo @thm:exchange, e dimostra la @prop:subspace-dimension e il @cor:n-vectors-basis dai fatti di Mathlib su `finrank`.

::: lean def:dimension
:::

::: check chk:dimension
1. Qual è la dimensione dello spazio delle matrici triangolari superiori $3 \times 3$?
2. I vettori $(1, 1, 0, 0)$, $(0, 1, 1, 0)$ e $(0, 0, 1, 1)$ generano $\mathbb{R}^4$?
3. Un sottospazio $W$ di $\mathcal{P}_3$ contiene $1$, $x$, $x^2$ e $x^3 + x$. Che cosa è $W$?
:::
