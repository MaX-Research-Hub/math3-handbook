---
title: Somme e multipli
source: content/A1-linear-algebra/01-vectors/02-sums-and-multiples.md
source_hash: "6e0a4bcb"
translator: agent
reviewed_by: ""
---

Percorri lo spostamento $\mathbf{u} = (2, 1)$ e poi lo spostamento $\mathbf{v} = (1, 3)$. Ti trovi $2 + 1 = 3$ unità a est e $1 + 3 = 4$ unità a nord rispetto al punto di partenza, in $(3, 4)$. Se percorri prima $\mathbf{v}$ e poi $\mathbf{u}$, arrivi nello stesso punto. La @fig:vector-sum-parallelogram disegna entrambi i percorsi. Insieme formano i lati di un parallelogramma, e il risultato è la sua diagonale.

::: figure fig:vector-sum-parallelogram {fig=a1-parallelogram width=0.6}
La regola del parallelogramma per $\mathbf{u} = (2, 1)$ e $\mathbf{v} = (1, 3)$. In (a) la coda di $\mathbf{v}$ è posta sulla punta di $\mathbf{u}$; in (b) l'ordine è invertito. Entrambi i percorsi terminano in $(3, 4)$. In (c) i due percorsi sono i lati di un parallelogramma e la sua diagonale è $\mathbf{u} + \mathbf{v}$.
:::

Ora percorri $\mathbf{v}$ due volte. Ti sposti di $2 \cdot 1 = 2$ verso est e $2 \cdot 3 = 6$ verso nord: la freccia mantiene la direzione e raddoppia la lunghezza. Percorrere $\mathbf{v}$ all'indietro dà $(-1, -3)$. In entrambi i casi si moltiplicano le componenti per un numero.

::: definition def:sum-and-multiple (Somma e multiplo scalare)
Siano $\mathbf{u} = (u_1, \dots, u_n)$ e $\mathbf{v} = (v_1, \dots, v_n)$ vettori in $\mathbb{R}^n$ e sia $c$ un numero reale. La somma di $\mathbf{u}$ e $\mathbf{v}$ e il **multiplo scalare** di $\mathbf{v}$ per $c$ sono i vettori
$$ \mathbf{u} + \mathbf{v} = (u_1 + v_1, \dots, u_n + v_n), \qquad c\mathbf{v} = (c v_1, \dots, c v_n). $$
:::

In algebra lineare un numero reale che moltiplica un vettore si chiama [scalare]{.idx}. Il vettore con tutte le componenti uguali a 0 è il **vettore nullo** $\mathbf{0}$; la sua freccia non ha né lunghezza né direzione. L'opposto di $\mathbf{v}$ è $-\mathbf{v} = (-1)\mathbf{v}$, e la differenza è $\mathbf{u} - \mathbf{v} = \mathbf{u} + (-\mathbf{v})$.

Anche la differenza ha un disegno. Poiché $\mathbf{v} + (\mathbf{u} - \mathbf{v}) = \mathbf{u}$, il vettore $\mathbf{u} - \mathbf{v}$ è lo spostamento dalla punta di $\mathbf{v}$ alla punta di $\mathbf{u}$. È di nuovo la regola della @sec:arrows-and-lists: la freccia da $P$ a $Q$ rappresenta $Q - P$.

::: example ex:sums-and-multiples (Somme e multipli)
Per $\mathbf{u} = (2, 1)$ e $\mathbf{v} = (1, 3)$:
$$ \mathbf{u} + \mathbf{v} = (3, 4), \quad \mathbf{u} - \mathbf{v} = (1, -2), \quad 2\mathbf{u} = (4, 2), \quad -\tfrac12 \mathbf{v} = (-\tfrac12, -\tfrac32). $$
In $\mathbb{R}^3$, $(1, 0, 2) + 3(0, 1, -1) = (1, 3, -1)$.
:::

La @fig:scalar-multiples mostra i multipli di un vettore. I multipli positivi hanno lo stesso verso, quelli negativi il verso opposto, e $0\mathbf{v} = \mathbf{0}$. Insieme, i multipli riempiono la retta per l'origine nella direzione di $\mathbf{v}$.

::: figure fig:scalar-multiples {fig=a1-scalar-multiples width=0.75}
I multipli $c\mathbf{v}$ di $\mathbf{v} = (2, 1)$ per $c = -2, -1, 0, \tfrac12, 1, 2, \tfrac52$. Ogni punta sta su una retta per l'origine; un valore negativo di $c$ rovescia la freccia.
:::

Non si possono sommare $(1, 2)$ e $(1, 2, 3)$: la definizione richiede due vettori con lo stesso numero di componenti, e $(1, 2)$ non ha una terza componente da sommare a 3.

## Le regole dell'aritmetica vettoriale

Le somme e i multipli si calcolano componente per componente, quindi soddisfano le regole dell'aritmetica dei numeri. Raccogliamo otto regole. Il Capitolo 4 prende queste otto regole come definizione di spazio vettoriale, quindi conviene conoscerle per nome.

::: proposition prop:vector-arithmetic (Regole dell'aritmetica vettoriale)
Siano $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ vettori in $\mathbb{R}^n$ e siano $c$, $d$ numeri reali. Allora:

1. $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$;
2. $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$;
3. $\mathbf{v} + \mathbf{0} = \mathbf{v}$;
4. $\mathbf{v} + (-\mathbf{v}) = \mathbf{0}$;
5. $1\mathbf{v} = \mathbf{v}$;
6. $(cd)\mathbf{v} = c(d\mathbf{v})$;
7. $c(\mathbf{u} + \mathbf{v}) = c\mathbf{u} + c\mathbf{v}$;
8. $(c + d)\mathbf{v} = c\mathbf{v} + d\mathbf{v}$.
:::

::: proof
Due vettori sono uguali quando le loro componenti coincidono in ogni posizione (@def:vector), quindi confrontiamo la componente $i$ dei due membri, per ogni $i$ da 1 a $n$. Per la regola 1, la componente $i$ di $\mathbf{u} + \mathbf{v}$ è $u_i + v_i$ e la componente $i$ di $\mathbf{v} + \mathbf{u}$ è $v_i + u_i$; i due numeri sono uguali perché l'addizione dei numeri reali è commutativa. Per la regola 7, la componente $i$ di $c(\mathbf{u} + \mathbf{v})$ è $c(u_i + v_i)$ e la componente $i$ di $c\mathbf{u} + c\mathbf{v}$ è $c u_i + c v_i$; i due numeri sono uguali per la proprietà distributiva dei numeri reali. Le altre sei regole si dimostrano allo stesso modo, ciascuna usando una proprietà dei numeri reali su ogni componente. La regola 2 usa l'associatività dell'addizione, la regola 3 usa $v_i + 0 = v_i$ e la regola 4 usa $v_i + (-v_i) = 0$. La regola 5 usa $1 \cdot v_i = v_i$, la regola 6 usa l'associatività della moltiplicazione e la regola 8 usa la proprietà distributiva $(c + d)v_i = c v_i + d v_i$.
:::

Lean verifica le otto regole in un unico enunciato, congiunte con il simbolo $\land$ per «e»:

::: lean prop:vector-arithmetic
:::

La regola 1 è il parallelogramma della @fig:vector-sum-parallelogram: i due percorsi lungo i suoi lati terminano nello stesso punto. La regola 7 dice che se si ingrandisce un parallelogramma di un fattore $c$, anche la sua diagonale si ingrandisce di un fattore $c$.

::: pitfall
Tra queste regole non ce n'è una per il prodotto di due vettori. La colonna $(u_1 v_1, \dots, u_n v_n)$ esiste, ma non ha significato per le frecce e non viene usata in questo capitolo. Il prodotto di vettori che conta è il prodotto scalare della @sec:dot-length-angle, il cui valore è un numero, non un vettore.
:::

::: pitfall
La somma di due frecce è la freccia del percorso che le mette una di seguito all'altra. Disegna $\mathbf{v}$ dalla punta di $\mathbf{u}$, poi unisci l'origine alla nuova punta. Se disegni entrambe le frecce dall'origine, la freccia dalla punta di $\mathbf{u}$ alla punta di $\mathbf{v}$ è $\mathbf{v} - \mathbf{u}$, non $\mathbf{u} + \mathbf{v}$.
:::

::: check chk:sums-and-multiples
1. Calcola $3(1, -1, 2) - 2(0, 1, 1)$.
2. Trova il vettore $\mathbf{x}$ tale che $2\mathbf{x} + (1, 4) = (5, 0)$.
3. Quale multiplo di $(2, 1)$ ha la punta in $(-3, -\tfrac32)$?
:::
