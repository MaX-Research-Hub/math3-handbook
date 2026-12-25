---
title: Buoni ordinamenti
source: content/F3-set-theory/03-well-orders-ordinals/01-wo-well-orders.md
source_hash: "102bc993"
translator: agent
reviewed_by: ""
---

Scrivi i numeri naturali in fila: $0, 1, 2, 3$ e così via. Ora metti un nuovo punto $\infty$ in fondo alla fila, dopo tutti. Il nuovo ordine ha comunque un primo elemento, e ogni elemento tranne l'ultimo ne ha uno successivo. Ogni parte non vuota ha un elemento minimo, come in $\mathbb{N}$. Quindi l'ordine si comporta come $\mathbb{N}$, ma è più lungo. Questa sezione definisce gli ordini con questa proprietà, i buoni ordinamenti, e dà i primi esempi.

## Ordini lineari stretti

In F1, Sezione 6.6, un ordine parziale (@def:partial-order) è una relazione $\le$ riflessiva, antisimmetrica e transitiva. In questo capitolo è più comodo lavorare con la relazione stretta $<$.

Un *ordine lineare stretto* su un insieme $W$ è una relazione $<$ su $W$ con tre proprietà, per ogni $x, y, z \in W$:

1. è irreflessiva: $x \not< x$;
2. è transitiva: se $x < y$ e $y < z$, allora $x < z$;
3. due elementi qualsiasi sono confrontabili: $x < y$ oppure $x = y$ oppure $y < x$.

Da un ordine totale $\le$ di F1 (@def:total-order) si ottiene un ordine lineare stretto: $x < y$ quando $x \le y$ e $x \ne y$. Nella direzione opposta, $x \le y$ quando $x < y$ oppure $x = y$. Quindi le due forme contengono la stessa informazione, e noi usiamo entrambe. Per l'irreflessività e la transitività, vale al più uno dei tre casi della proprietà 3.

## Buoni ordinamenti

::: definition def:wo-well-order (Buon ordinamento)
Un **buon ordinamento** su un insieme $W$ è un ordine lineare stretto $<$ su $W$ tale che ogni sottoinsieme non vuoto di $W$ ha un elemento minimo. La coppia $(W, <)$ è allora un *insieme ben ordinato*.
:::

::: lean def:wo-well-order
:::

L'elemento minimo di un sottoinsieme $S$ è un elemento $m \in S$ con $m \le s$ per ogni $s \in S$ (@def:least-element). Per la confrontabilità è lo stesso di un elemento $m \in S$ tale che nessun $s \in S$ è minore di $m$. L'elemento minimo di $S$ è unico.

::: example ex:wo-first-examples (Buoni ordinamenti)
1. Ogni ordine lineare stretto su un insieme finito è un buon ordinamento. Un sottoinsieme finito non vuoto ha un elemento minimo: confronta i suoi elementi uno alla volta.
2. L'insieme $\mathbb{N}$ con il suo ordine usuale è un buon ordinamento. Questo è il principio del buon ordinamento di F1 (@thm:well-ordering).
3. Sia $W = \mathbb{N} \cup \{\infty\}$, dove $n < \infty$ per ogni $n \in \mathbb{N}$. Un sottoinsieme non vuoto $S$ di $W$ contiene un numero naturale, e allora il suo minimo naturale è il suo elemento minimo, oppure $S = \{\infty\}$. Quindi $W$ è un buon ordinamento.
4. Sia $W = \{0, 1\} \times \mathbb{N}$, dove $(i, m) < (j, n)$ quando $i < j$, oppure $i = j$ e $m < n$. Sono due copie di $\mathbb{N}$, una dopo l'altra. Un sottoinsieme non vuoto $S$ ha un elemento minimo: se $S$ interseca la prima copia, prendi l'elemento minimo lì; altrimenti prendi l'elemento minimo di $S$ nella seconda copia.
:::

Disegniamo un buon ordinamento come una fila di punti che va da sinistra a destra. Una copia di $\mathbb{N}$ si disegna ponendo il punto $n$ nella posizione $1 - 2^{-n}$ di un intervallo di lunghezza 1. I punti si affollano verso l'estremità destra dell'intervallo, e ogni punto ne ha uno successivo. La @fig:wo-opening all'inizio del capitolo disegna quattro buoni ordinamenti in questo modo. Sono $\mathbb{N}$, poi $\mathbb{N}$ con un punto dopo, poi due copie di $\mathbb{N}$, e infine una copia di $\mathbb{N}$ per ogni numero naturale, una dopo l'altra.

## Ordini che non sono buoni ordinamenti

::: example ex:wo-not-well (Ordini che non sono buoni ordinamenti)
1. Gli interi $\mathbb{Z}$ con l'ordine usuale. L'insieme degli interi negativi non ha elemento minimo: sotto $-n$ c'è $-n - 1$.
2. I numeri razionali in $[0, 1]$ con l'ordine usuale. L'insieme $\{1, \tfrac{1}{2}, \tfrac{1}{4}, \tfrac{1}{8}, \dots\}$ non ha elemento minimo. Qui l'insieme intero ha un elemento minimo, 0, ma un sottoinsieme no.
3. L'insieme $\mathbb{N}$ con l'ordine inverso, in cui $m$ viene prima di $n$ quando $m > n$. L'insieme intero non ha elemento minimo in questo ordine.
:::

La @fig:wo-not-well disegna i primi due esempi.

::: figure fig:wo-not-well {fig=f3-wo-not-well width=0.95}
Due ordini lineari che non sono buoni ordinamenti. In alto: in $\mathbb{Z}$ gli interi negativi, in colore, non hanno elemento minimo. In basso: nei razionali di $[0, 1]$ i punti $1, \tfrac{1}{2}, \tfrac{1}{4}$ e così via, in colore, si affollano verso 0 e non hanno elemento minimo, benché 0 sia l'elemento minimo dell'insieme intero.
:::

L'Esempio 2 mostra che non basta controllare l'insieme intero: la definizione richiede un elemento minimo per ogni sottoinsieme non vuoto.

::: pitfall
Un buon ordinamento non è la stessa cosa di un ordine in cui ogni elemento ha solo un numero finito di elementi prima di sé. In $\mathbb{N} \cup \{\infty\}$, l'elemento $\infty$ ha infiniti elementi prima di sé, e l'ordine è comunque un buon ordinamento. Ciò che un buon ordinamento vieta è una discesa infinita, non una salita infinita.
:::

## Fatti sui buoni ordinamenti

::: proposition prop:wo-basic-facts (Fatti sui buoni ordinamenti)
Sia $(W, <)$ un insieme ben ordinato.

1. Ogni sottoinsieme $A$ di $W$ è ben ordinato dalla restrizione di $<$ ad $A$.
2. Se $W$ è non vuoto, ha un elemento minimo.
3. Ogni elemento $x$ che non è il massimo di $W$ ha un successore immediato: un elemento $x' > x$ senza elementi strettamente compresi tra $x$ e $x'$.
4. Non esiste una successione $x_0 > x_1 > x_2 > \dots$ in $W$.
:::

::: proof
1. La restrizione è un ordine lineare stretto, e un sottoinsieme non vuoto di $A$ è un sottoinsieme non vuoto di $W$, quindi ha un elemento minimo.
2. Prendiamo $S = W$ nella definizione.
3. L'insieme $\{y \in W : y > x\}$ è non vuoto, poiché $x$ non è il massimo. Il suo elemento minimo $x'$ è maggiore di $x$, e un elemento $y$ con $x < y < x'$ starebbe nell'insieme e sarebbe minore del suo elemento minimo.
4. L'insieme $\{x_0, x_1, x_2, \dots\}$ avrebbe un elemento minimo $x_k$, e $x_{k+1} < x_k$ starebbe anch'esso nell'insieme.
:::

::: lean prop:wo-basic-facts
:::

Il punto 3 non ha un corrispondente per i predecessori. In $\mathbb{N} \cup \{\infty\}$, l'elemento $\infty$ non ha un predecessore immediato: sotto di esso ci sono i numeri naturali, e tra essi non c'è un massimo. Punti di questo genere sono gli ordinali limite della @sec:wo-burali-forti.

Anche il viceversa del punto 4 è vero: un ordine lineare senza successioni decrescenti infinite è un buon ordinamento. La sua dimostrazione sceglie i termini di una successione decrescente uno dopo l'altro, e usa una forma debole dell'assioma della scelta, che il Capitolo 7 enuncia (@exr:wo-descending).

## Prodotti lessicografici

L'Esempio 4 qui sopra è un caso di una regola generale. Siano $(A, <_A)$ e $(B, <_B)$ ordini lineari stretti. L'*ordine lessicografico* su $A \times B$ è
$$ (a, b) < (a', b') \iff a <_A a', \text{ oppure } a = a' \text{ e } b <_B b' . $$ {#eq:wo-lex}
Confronta le prime coordinate, e guarda le seconde solo quando le prime coincidono, come fa un dizionario con le lettere di due parole.

::: proposition prop:wo-lex-product (Prodotti di buoni ordinamenti)
Se $A$ e $B$ sono ben ordinati, allora $A \times B$ con l'ordine lessicografico è ben ordinato.
:::

::: proof
L'ordine è un ordine lineare stretto: ogni proprietà segue dall'analoga proprietà di $<_A$ e $<_B$. Sia $S \subseteq A \times B$ non vuoto. Sia $a_0$ l'elemento minimo dell'insieme delle prime coordinate $\{a : (a, b) \in S \text{ per un certo } b\}$. Sia $b_0$ l'elemento minimo di $\{b : (a_0, b) \in S\}$, che è non vuoto. Allora $(a_0, b_0) \in S$. Ogni $(a, b) \in S$ ha $a_0 \le a$, e se $a = a_0$, allora $b_0 \le b$. Quindi $(a_0, b_0)$ è l'elemento minimo di $S$.
:::

::: lean prop:wo-lex-product
:::

Per $\mathbb{N} \times \mathbb{N}$, l'ordine attraversa tutta la fila di $(0, n)$ prima di arrivare a $(1, 0)$, come mostra la @fig:wo-lex-plane. Il punto $(1, 0)$ ha infiniti punti prima di sé, e ogni punto $(m, 0)$ con $m \ge 1$ non ha un predecessore immediato. Questa è la quarta riga della @fig:wo-opening.

::: figure fig:wo-lex-plane {fig=f3-wo-lex-plane width=0.8}
L'insieme $\mathbb{N} \times \mathbb{N}$ nell'ordine lessicografico. La coppia $(m, n)$ si trova nella colonna $n$ della riga $m$. L'ordine percorre la riga 0 attraverso infiniti punti, e solo poi passa alla riga 1, lungo la freccia tratteggiata. Ogni riga è una copia di $\mathbb{N}$, e le righe vengono una dopo l'altra.
:::

## Verificare un buon ordinamento finito

Per una relazione su un insieme finito, la definizione dà un controllo. Un ordine lineare stretto su un insieme finito elenca i suoi elementi in ordine crescente, e un buon ordinamento fa lo stesso. Quindi cerchiamo un elemento minimo, lo togliamo, e ripetiamo.

::: algorithm alg:wo-check (Una relazione finita è un buon ordinamento?)
1. sia $R$ una relazione sull'insieme finito $W$, e sia $L$ una lista vuota
2. finché $W$ è non vuoto
3. | trova $x \in W$ con $x \mathrel{R} y$ e non $y \mathrel{R} x$ per ogni $y \in W$ con $y \ne x$, e non $x \mathrel{R} x$
4. | se non esiste un tale $x$: restituisci "non è un buon ordinamento"
5. | aggiungi $x$ a $L$, e rimuovi $x$ da $W$
6. restituisci $L$, gli elementi in ordine crescente
:::

Se l'algoritmo restituisce una lista, allora $R$ vale esattamente da ogni elemento della lista a ogni elemento successivo: è l'ordine della lista, che è un buon ordinamento. Se $R$ è un buon ordinamento, allora il passo 3 trova l'elemento minimo di ciò che resta, quindi l'algoritmo restituisce una lista. Ogni ciclo controlla al più $n^2$ coppie, quindi il tempo è al più $n^3$ passi per $n$ elementi. Il pacchetto `examples/F3/wellorder` conserva una relazione su $\{0, 1, \dots, N - 1\}$ come una tabella `Less` di booleani. Il ciclo è:

```go file=examples/F3/wellorder/wellorder.go region=check
rest := make([]int, r.N)
for i := range rest {
    rest[i] = i
}
var list []int
for len(rest) > 0 {
    x, ok := r.least(rest)
    if !ok {
        return nil, false // this nonempty set has no least element
    }
    list = append(list, x)
    next := rest[:0]
    for _, y := range rest {
        if y != x {
            next = append(next, y)
        }
    }
    rest = next
}
```

La posizione di un elemento nella lista $L$ è il numero degli elementi minimi di esso. La @sec:wo-order-types chiama questo numero il tipo d'ordine del segmento sotto l'elemento.

::: check chk:wo-well-orders
1. L'insieme $\{1 - \tfrac{1}{n} : n \ge 1\}$ con l'ordine usuale di $\mathbb{Q}$ è un buon ordinamento? E $\{\tfrac{1}{n} : n \ge 1\}$?
2. In $\{0, 1\} \times \mathbb{N}$ con l'ordine lessicografico, quale elemento è il successore immediato di $(0, 5)$? Quali elementi non hanno un predecessore immediato?
3. Esegui a mano l'@alg:wo-check sulla relazione $2 \mathrel{R} 0$, $2 \mathrel{R} 1$, $0 \mathrel{R} 1$ su $\{0, 1, 2\}$.
:::
