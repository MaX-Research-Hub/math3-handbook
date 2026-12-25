---
title: I primi sono infiniti
source: content/F1-proofs/09-primes-congruences/02-infinitely-many-primes.md
source_hash: "e9980963"
translator: agent
reviewed_by: ""
---

I primi si diradano man mano che i numeri crescono. Ci sono 25 primi fino a 100, poi 21 tra 100 e 200, e solo 14 tra 900 e 1000. Fino a 10000 ci sono 1229 primi, circa un numero su otto. A un certo punto i primi finiscono, e da lì in poi ogni numero è composto? Euclide rispose a questa domanda circa 2300 anni fa, e la sua dimostrazione è ancora quella che ogni matematico impara per prima.

## Il teorema di Euclide

L'enunciato «ci sono infiniti numeri primi» parla di un insieme infinito. Euclide lo mise in una forma che parla solo di liste finite: nessuna lista finita contiene tutti i primi.

::: theorem thm:infinitely-many-primes (Teorema di Euclide)
Ci sono infiniti numeri primi. Più precisamente, per ogni lista finita $p_1, \dots, p_k$ di primi esiste un primo che non è nella lista.
:::

::: lean thm:infinitely-many-primes
:::

Prima della dimostrazione, prova l'idea su una lista. Prendi la lista 2, 3, 5. Moltiplica e aggiungi 1: $N = 2 \cdot 3 \cdot 5 + 1 = 31$. Dividendo per 2, 3 o 5 il numero 31 lascia resto 1, quindi nessuno di essi lo divide. Ma 31 ha un divisore primo, qui 31 stesso, e quel primo non è nella lista.

::: proof
Sia $N = p_1 p_2 \cdots p_k + 1$. Allora $N \geq 2$, quindi $N$ ha un divisore primo $q$ (@ex:ind-prime-divisor). Supponiamo che $q$ sia nella lista, diciamo $q = p_i$. Allora $q$ divide il prodotto $p_1 \cdots p_k$, e divide $N$, quindi divide la differenza $N - p_1 \cdots p_k = 1$. Nessun primo divide 1. Quindi $q$ non è nella lista.
:::

La dimostrazione è una costruzione: da ogni lista costruisce un nuovo primo. Il nuovo primo può non essere $N$ stesso. Per la lista 2, 3, 5, 7, 11, 13, il numero $N = 30031 = 59 \cdot 509$ è composto, e la dimostrazione dà i nuovi primi 59 e 509.

::: example ex:pc-factorial-plus-one (Una seconda forma della dimostrazione)
Ecco una variante che incontrerai in Lean nell'@exr:pc-lean-euclid. Per ogni numero naturale $n$ esiste un primo $p > n$. Sia $p$ un divisore primo di $n! + 1$, che esiste poiché $n! + 1 \geq 2$. Se $p \leq n$, allora $p$ è uno dei fattori di $n! = 1 \cdot 2 \cdots n$, quindi $p \mid n!$, e allora $p \mid (n! + 1) - n! = 1$. Questo è impossibile, quindi $p > n$. Per $n = 4$: $4! + 1 = 25 = 5 \cdot 5$, e $5 > 4$.
:::

## Buchi tra i primi

I primi sono infiniti, ma non per questo sono frequenti. La proposizione seguente trova lunghi tratti della retta dei numeri senza nemmeno un primo.

::: proposition prop:pc-prime-gaps (Buchi lunghi)
Per ogni $n \geq 2$, gli $n - 1$ numeri consecutivi $n! + 2, n! + 3, \dots, n! + n$ sono tutti composti.
:::

::: proof
Sia $2 \leq k \leq n$. Allora $k \mid n!$ e $k \mid k$, quindi $k \mid n! + k$. Poiché $2 \leq k < n! + k$, il numero $n! + k$ è composto.
:::

Per $n = 5$ la proposizione dà i numeri composti 122, 123, 124 e 125. Sequenze più corte si trovano molto prima: 24, 25, 26, 27 e 28 sono cinque numeri composti di fila. La proposizione dà sequenze di ogni lunghezza, ma non la prima che si incontra.

Quanti primi ci sono fino a $x$? Gauss intuì dalle tavole che il numero è circa $x / \ln x$, e questa congettura, il teorema dei numeri primi, fu dimostrata nel 1896. Per $x = 10000$ la formula dà circa 1086, contro il valore vero 1229. La dimostrazione richiede analisi ed è ben oltre questo capitolo. Le note in fondo al capitolo danno un riferimento.

::: pitfall pit:pc-euclid-number-prime
La dimostrazione del @thm:infinitely-many-primes non afferma che $p_1 \cdots p_k + 1$ sia primo. Alcuni di questi numeri sono primi: 3, 7, 31, 211 e 2311 lo sono. Ma $30031 = 59 \cdot 509$ non lo è. La dimostrazione dice solo che ogni divisore primo del numero è nuovo. Una dimostrazione che afferma «$N$ è primo, perché nessun $p_i$ lo divide» è sbagliata, poiché $N$ può avere divisori primi che non sono nella lista.
:::

::: check chk:pc-infinite
1. Applica la dimostrazione alla lista 2, 7. Quali nuovi primi ottieni?
2. Dove la dimostrazione usa che $N \geq 2$?
3. Usa la @prop:pc-prime-gaps per trovare sei numeri composti di fila.
:::
