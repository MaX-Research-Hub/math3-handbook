---
title: Identità mediante il teorema binomiale
source: content/D1-discrete-mathematics/03-binomial/03-identities-by-algebra.md
source_hash: "83338087"
translator: agent
reviewed_by: ""
---

Il terzo significato di $\binom{n}{k}$ è quello di coefficiente. Quando un coefficiente binomiale si trova all'interno di un polinomio, gli strumenti dell'algebra si applicano ad esso: si possono assegnare valori a $x$, moltiplicare polinomi e derivare. Ciascuno di questi strumenti trasforma un'identità tra polinomi in molte identità tra numeri.

## Lo sviluppo di $(1 + x)^n$

::: proposition prop:bin-expansion (Lo sviluppo di una potenza di $1 + x$)
Per ogni $n \ge 0$, come polinomi in $x$,
$$ (1 + x)^n = \sum_{k=0}^{n} \binom{n}{k} x^k . $$ {#eq:bin-expansion}
:::

::: proof
Scrivi $(1 + x)^n$ come prodotto di $n$ fattori $(1 + x)$, numerati da 1 a $n$, e sviluppa il prodotto. Ciascun termine del prodotto sceglie da ogni fattore 1 oppure $x$, quindi i termini corrispondono ai sottoinsiemi $S$ di $[n]$, con $S$ l'insieme dei fattori che forniscono $x$. Il termine associato a $S$ è $x^{\lvert S \rvert}$. Quindi il coefficiente di $x^k$ è il numero dei sottoinsiemi di dimensione $k$ di $[n]$, cioè $\binom{n}{k}$ per il @thm:choose-counts-subsets.
:::

::: lean prop:bin-expansion
:::

Questo è il caso $a = x$, $b = 1$ del teorema binomiale di F1, Capitolo 7, e il caso a due lettere del teorema multinomiale nel @thm:sel-multinomial-theorem. La dimostrazione qui è per conteggio; quella in F1 è per induzione e con la regola di Tartaglia. In entrambi i casi, l'@eq:bin-expansion è un'identità tra polinomi, quindi vale per ogni numero reale $x$, e anche per $x$ in qualsiasi struttura dove i prodotti sono commutativi, come gli interi modulo $p$ della Sezione 6.

## Valori di $x$

Il valore $x = 1$ dà ancora una volta la somma di riga $\sum_k \binom{n}{k} = 2^n$ del @cor:bin-row-sum. Il valore $x = -1$ dà, per $n \ge 1$,
$$ \sum_{k=0}^{n} (-1)^k \binom{n}{k} = (1 - 1)^n = 0 . $$ {#eq:bin-alternating}
Questa è la @prop:cnt-even-odd del Capitolo 1: un insieme non vuoto ha tanti sottoinsiemi di cardinalità pari quanti di cardinalità dispari. Somma le due identità e dividi per 2; le voci di posto pari di una riga, $\binom{n}{0} + \binom{n}{2} + \binom{n}{4} + \dots$, danno $2^{n-1}$ quando $n \ge 1$.

::: example ex:bin-three-to-n (Potenze di 3)
Poni $x = 2$: $\sum_k \binom{n}{k} 2^k = 3^n$. Un conteggio lo spiega. Il secondo membro conta le parole di lunghezza $n$ sulle lettere $a, b, c$. Ordinale secondo l'insieme $S$ delle posizioni che non contengono $a$. Un insieme $S$ con $k$ posizioni dà $2^k$ parole, una per ogni modo di riempire quelle posizioni con $b$ o $c$, e ci sono $\binom{n}{k}$ insiemi di questo tipo.
:::

La somma alternata di una parte di una riga non è 0, ma ha una forma chiusa.

::: proposition prop:bin-partial-alternating (Somme parziali alternate)
Per $n \ge 1$ e $m \ge 0$,
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = (-1)^m \binom{n-1}{m} . $$
:::

::: proof
Per la regola di Tartaglia, $\binom{n}{k} = \binom{n-1}{k} + \binom{n-1}{k-1}$ per ogni $k$, con $\binom{n-1}{-1} = 0$. Quindi
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = \sum_{k=0}^{m} (-1)^k \binom{n-1}{k} - \sum_{k=0}^{m} (-1)^{k-1} \binom{n-1}{k-1} . $$
Poni $b_k = (-1)^k \binom{n-1}{k}$. La somma è $\sum_{k=0}^{m} (b_k - b_{k-1}) = b_m - b_{-1} = b_m$, poiché i termini si cancellano a coppie e $b_{-1} = 0$.
:::

::: lean prop:bin-partial-alternating
:::

Per $n = 6$ e $m = 2$: $1 - 6 + 15 = 10 = \binom{5}{2}$. Per $m \ge n$ il secondo membro è 0, che è di nuovo @eq:bin-alternating. Somme di questo tipo riappaiono nel Capitolo 5, dove i termini dell'inclusione e dell'esclusione si alternano di segno, e le somme parziali danno stime.

## Derivate

Un'identità tra polinomi resta vera quando si derivano entrambi i membri. La derivata di $x^k$ è $k x^{k-1}$, quindi la derivazione fa comparire un fattore $k$.

::: proposition prop:bin-moments (Somme di riga pesate)
Per $n \ge 1$,
$$ \sum_{k=0}^{n} k \binom{n}{k} = n \, 2^{n-1} , $$ {#eq:bin-first-moment}
e per $n \ge 2$,
$$ \sum_{k=0}^{n} k (k-1) \binom{n}{k} = n (n-1) \, 2^{n-2} . $$ {#eq:bin-second-moment}
:::

::: proof
La derivata dell'@eq:bin-expansion è $n (1 + x)^{n-1} = \sum_k k \binom{n}{k} x^{k-1}$. Ponendo $x = 1$ ottieni @eq:bin-first-moment. Derivando ancora una volta si ha $n(n-1)(1 + x)^{n-2} = \sum_k k(k-1) \binom{n}{k} x^{k-2}$, e $x = 1$ dà l'@eq:bin-second-moment.
:::

::: lean prop:bin-moments
:::

Un conteggio dimostra anche l'@eq:bin-first-moment. Entrambi i membri contano le coppie $(S, c)$ dove $S$ è un sottoinsieme di $[n]$ e $c \in S$ è il suo presidente. Ordinate per la cardinalità $k$ di $S$, ci sono $k \binom{n}{k}$ coppie; ordinate per il presidente, ci sono $n$ presidenti e $2^{n-1}$ sottoinsiemi degli elementi rimanenti da associare a ciascuno. Allo stesso modo @eq:bin-second-moment conta i sottoinsiemi con un presidente e un segretario.

Le due somme ci dicono come sono distribuite le voci di una riga. Dividi @eq:bin-first-moment per $2^n$: la cardinalità media di un sottoinsieme di $[n]$ è $n/2$. Sviluppa $(k - n/2)^2 = k(k-1) + k - n k + n^2/4$ e usa entrambe le somme con il @cor:bin-row-sum. Si ottiene
$$ \sum_{k=0}^{n} \Bigl(k - \frac{n}{2}\Bigr)^2 \binom{n}{k} = n(n-1) 2^{n-2} + n 2^{n-1} - n^2 2^{n-1} + \frac{n^2}{4} 2^n = n \, 2^{n-2} . $$
Quindi la media di $(k - n/2)^2$ su tutti i sottoinsiemi è $n/4$. Un sottoinsieme tipico differisce da $n/2$ in cardinalità di circa $\sqrt{n}/2$. La riga si allunga al crescere di $n$, ma la maggior parte del suo peso si concentra in una finestra di ampiezza circa $\sqrt{n}$ attorno al centro.

La @fig:binomial-rows mostra questo. Il riquadro (b) trasla ogni riga di $n/2$ e la riscala con $\sqrt{n}/2$, i due numeri che abbiamo trovato. Dopo il cambio di scala le righe quasi coincidono. Il limite comune è la curva a campana $e^{-t^2/2}/\sqrt{2\pi}$, che è il teorema di de Moivre-Laplace di P1, Capitolo 11.

::: figure fig:binomial-rows {fig=d1-binomial-rows width=0.95}
Righe del triangolo di Tartaglia come curve, per $n = 10, 40, 160$. (a) I punti $(k/n, \binom{n}{k}/2^n)$: ogni riga ha somma 1, il picco si trova in $k/n = 1/2$, e la curva diventa più bassa e più stretta al crescere di $n$. (b) Le stesse righe con $k$ trasformato in $t = (k - n/2)/(\sqrt{n}/2)$ e le altezze moltiplicate per $\sqrt{n}/2$. Le tre righe cadono quasi su un'unica curva a campana, disegnata tratteggiata.
:::

::: check chk:bin-algebra
1. Calcola $\sum_k \binom{7}{k}$, $\sum_k (-1)^k \binom{7}{k}$ e $\sum_k k \binom{7}{k}$.
2. Calcola $\binom{8}{0} - \binom{8}{1} + \binom{8}{2} - \binom{8}{3}$ in due modi.
3. Cosa dice $x = 10$ nell'@eq:bin-expansion sul numero $11^n$? Verifica che le cifre di $11^4$ sono la riga 4, e spiega perché le cifre di $11^5$ non sono la riga 5.
:::
