---
title: Pari, dispari e consecutivi
source: content/S11-expressions-and-equations/02-writing-expressions/04-even-odd-consecutive.md
source_hash: "dcb102a1"
translator: agent
reviewed_by: ""
---

Metti 10 gettoni in coppie: ottieni 5 coppie e non avanza nessun gettone. Metti 11 gettoni in coppie: ottieni 5 coppie e un gettone in più. La @fig:wri-even-odd mostra le due file.

::: figure fig:wri-even-odd {fig=s11-wri-even-odd width=0.7}
Dieci gettoni formano 5 coppie, quindi $10 = 2 \cdot 5$. Undici gettoni formano 5 coppie e un gettone in più, quindi $11 = 2 \cdot 5 + 1$.
:::

Un numero è pari quando i suoi gettoni formano coppie senza avanzi. Allora il numero è il doppio del numero delle coppie. Un numero è dispari quando avanza un gettone. Con una lettera possiamo scrivere tutti i numeri pari e tutti i numeri dispari in un colpo solo. In questa sezione le lettere rappresentano numeri interi.

- Un numero pari è $2n$ con $n$ intero. Per $n = 0, 1, 2, 3$ si ottiene $0, 2, 4, 6$.
- Un numero dispari è $2n + 1$ con $n$ intero. Per $n = 0, 1, 2, 3$ si ottiene $1, 3, 5, 7$.

La lettera $n$ conta le coppie. Con $n$ negativo le stesse espressioni funzionano: $2 \cdot (-3) = -6$ è pari e $2 \cdot (-3) + 1 = -5$ è dispari.

::: example ex:wri-next-even (I vicini dei numeri pari e dispari)
Passo 1. Il numero pari dopo $2n$ è 2 in più, quindi è $2n + 2$. Per $n = 5$ si ottengono 10 e 12.

Passo 2. Il numero dispari dopo $2n + 1$ è $2n + 3$. Per $n = 5$ si ottengono 11 e 13.

Passo 3. Il numero dopo il numero pari $2n$ è $2n + 1$, che è dispari. Quindi sulla retta dei numeri i pari e i dispari si alternano.
:::

## La somma di due numeri dispari

Prendi due numeri dispari, 7 e 5. Ciascuno è fatto di coppie e un gettone in più. Nella @fig:wri-odd-sum i due gettoni singoli si uniscono e formano una nuova coppia. Quindi la somma ha solo coppie ed è pari. Con le lettere trasformiamo questo disegno in una dimostrazione valida per tutti i numeri dispari.

::: figure fig:wri-odd-sum {fig=s11-wri-odd-sum width=0.75}
Il numero dispari $7 = 2a + 1$ con $a = 3$ e il numero dispari $5 = 2b + 1$ con $b = 2$. I due gettoni singoli formano una nuova coppia, quindi la somma $12$ è fatta di $6$ coppie.
:::

::: proposition prop:wri-odd-sum (La somma di due numeri dispari è pari)
Se sommi due numeri dispari, la somma è pari.
:::

::: proof
I due numeri dispari possono essere diversi, quindi usiamo due lettere diverse. Scriviamo il primo come $2a + 1$ e il secondo come $2b + 1$, con $a$ e $b$ interi. La somma è $2a + 1 + 2b + 1$. Le coppie di gettoni danno $2a + 2b$, e i due gettoni singoli formano un'altra coppia, cioè 2. Quindi la somma è $2a + 2b + 2$, che è $2(a + b + 1)$. Il numero $a + b + 1$ è un intero, quindi la somma è 2 volte un intero. Cioè la somma è pari.
:::

::: lean prop:wri-odd-sum
:::

::: pitfall pit:wri-one-letter (Una lettera per due numeri)
Alcuni scrivono entrambi i numeri dispari come $2n + 1$. Allora la somma è $(2n + 1) + (2n + 1) = 4n + 2$. Questo mostra che un numero dispari più lo stesso numero dispari è pari, come $7 + 7$. Non dice nulla su $7 + 5$. Usa una lettera nuova per ogni numero che può cambiare in modo indipendente dagli altri.
:::

## Numeri interi consecutivi

I numeri 4, 5 e 6 si susseguono sulla retta dei numeri. Ciascuno è 1 in più del precedente.

::: definition def:wri-consecutive (Numeri interi consecutivi) {lean="none: a name for the numbers n, n + 1, n + 2; the book states facts about them in propositions"}
Degli interi sono **numeri interi consecutivi** quando ciascuno è 1 in più del precedente. Se il primo di tre interi consecutivi è $n$, i tre numeri sono $n$, $n + 1$ e $n + 2$.
:::

Somma tre interi consecutivi: $4 + 5 + 6 = 15$, $10 + 11 + 12 = 33$, $99 + 100 + 101 = 300$. Ogni somma è un multiplo di 3. La @fig:wri-consecutive mostra perché, con $4 + 5 + 6$. Sposta il quadratino in cima alla colonna 6 sulla colonna 4. Allora tutte e tre le colonne hanno 5 quadratini, il numero centrale.

::: figure fig:wri-consecutive {fig=s11-wri-consecutive width=0.75}
(a) Tre colonne di $4$, $5$ e $6$ quadratini. Il quadratino in cima all'ultima colonna si sposta sulla prima. (b) Ora ogni colonna ha $5$ quadratini, quindi la somma è $3 \cdot 5 = 15$.
:::

::: proposition prop:wri-three-consecutive (Tre interi consecutivi)
La somma di tre interi consecutivi è 3 volte quello centrale. Quindi la somma è un multiplo di 3.
:::

::: proof
Chiamiamo il primo intero $n$. Allora i tre interi sono $n$, $n + 1$ e $n + 2$, e la loro somma è $n + (n + 1) + (n + 2)$. Sposta 1 dall'ultimo numero al primo numero, come nella @fig:wri-consecutive. Ciascuno dei tre numeri diventa $n + 1$, e la somma non cambia. Quindi la somma è $3(n + 1)$. Il numero centrale è $n + 1$, quindi la somma è 3 volte quello centrale. Poiché $n + 1$ è un intero, la somma è un multiplo di 3.
:::

::: lean prop:wri-three-consecutive
:::

::: example ex:wri-middle (Cinque interi consecutivi)
Scrivi cinque interi consecutivi, con $m$ al centro, e trova la loro somma.

Passo 1. I numeri. I due numeri prima di $m$ sono $m - 2$ e $m - 1$. I due numeri dopo $m$ sono $m + 1$ e $m + 2$.

Passo 2. Accoppia i numeri. Il primo e l'ultimo formano $(m - 2) + (m + 2) = 2m$. Il secondo e il quarto formano $(m - 1) + (m + 1) = 2m$.

Passo 3. La somma. È $2m + 2m + m = 5m$, che è 5 volte il numero centrale. Verifica: $1 + 2 + 3 + 4 + 5 = 15 = 5 \cdot 3$.
:::

I numeri 3, 4 e 6 non sono interi consecutivi, perché 6 non è 1 in più di 4. La loro somma è 13, che non è un multiplo di 3. La proposizione non dice nulla su questi numeri. Neanche i numeri 2, 4 e 6 sono interi consecutivi. Sono numeri pari consecutivi, $2n$, $2n + 2$ e $2n + 4$.

::: check chk:wri-consecutive
1. Scrivi il numero pari prima di $2n$ e il numero dispari prima di $2n + 1$.
2. Tre numeri interi consecutivi hanno somma 51. Trovali.
3. Scrivi quattro numeri interi consecutivi che iniziano con $n$. Conta le copie di $n$ e le unità per scrivere la loro somma.
4. Ben scrive «$(2n + 1) + (2n + 1) = 4n + 2$, quindi la somma di due numeri dispari è pari». Che cosa manca nella sua dimostrazione?
:::
