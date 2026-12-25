---
title: Dimostrazione diretta con interi pari e dispari
source: content/F1-proofs/03-proofs/02-direct-proof.md
source_hash: "41978d7a"
translator: agent
reviewed_by: ""
---

I punti della @fig:pf-even-odd danno l'idea. Per trasformarli in una dimostrazione servono le parole per «coppie di punti» e «un punto spaiato». Le parole sono nelle due definizioni seguenti.

::: definition def:even (Intero pari)
Un intero $n$ è un **intero pari** se esiste un intero $k$ tale che $n = 2k$.
:::

::: definition def:odd (Intero dispari)
Un intero $n$ è un **intero dispari** se esiste un intero $k$ tale che $n = 2k + 1$.
:::

Ogni definizione è un enunciato con «esiste», come nella @sec:for-all-there-exists. Quindi per dimostrare che un numero è pari si fornisce un testimone $k$. Il numero 14 è pari, con testimone $k = 7$. Il numero 0 è pari, con $k = 0$, e $-6$ è pari, con $k = -3$. Il numero 7 è dispari, con $k = 3$, poiché $7 = 2 \cdot 3 + 1$. Il numero $-3$ è dispari, con $k = -2$, poiché $-3 = 2 \cdot (-2) + 1$.

Un esempio che non va: $\frac12 \cdot 2 = 1$ è una dimostrazione che 1 è pari? No. Il testimone deve essere un intero, e $\frac12$ non lo è. Le definizioni parlano solo di interi, quindi una frazione come $\frac32$ non è né pari né dispari.

::: proposition prop:even-or-odd (Pari o dispari)
Ogni intero è pari o dispari, e nessun intero è entrambi.
:::

::: proof
Sia $n$ un intero. La divisione con resto fornisce interi $q$ e $r$ con $n = 2q + r$ e $r = 0$ oppure $r = 1$. Se $r = 0$, allora $n = 2q$ è pari. Se $r = 1$, allora $n = 2q + 1$ è dispari.

Ora supponi che $n$ sia sia pari sia dispari. Allora $n = 2k$ e $n = 2l + 1$ per alcuni interi $k$ e $l$. Quindi $2k = 2l + 1$, e $k - l = \frac12$. Ma $k - l$ è un intero, mentre $\frac12$ non lo è. Questo è impossibile, quindi nessun intero è sia pari sia dispari.
:::

::: lean prop:even-or-odd
:::

Per la @prop:even-or-odd, «$n$ non è pari» significa «$n$ è dispari», e «$n$ non è dispari» significa «$n$ è pari». Lo usiamo spesso.

## Il metodo

Una **dimostrazione diretta** di «se $P$, allora $Q$» suppone $P$ e raggiunge $Q$ attraverso una catena di passi. In pratica è formata da tre parti:

1. Scrivi ciò che dice l'ipotesi, svolgendo le definizioni.
2. Scrivi ciò che dice la tesi, svolgendo le definizioni. Così sai quale obiettivo raggiungere.
3. Collega le due cose con l'algebra.

Ecco la dimostrazione iniziale, in questa forma.

::: proposition prop:sum-of-odds-even (Dispari più dispari)
La somma di due interi dispari è pari.
:::

::: proof
Siano $m$ e $n$ interi dispari. Per la @def:odd esistono interi $k$ e $l$ con $m = 2k + 1$ e $n = 2l + 1$. Allora
$$ m + n = 2k + 1 + 2l + 1 = 2k + 2l + 2 = 2(k + l + 1) . $$
Il numero $k + l + 1$ è un intero, perché la somma di interi è un intero. Quindi $m + n = 2j$ con l'intero $j = k + l + 1$, e $m + n$ è pari per la @def:even.
:::

Confronta la dimostrazione con la @fig:pf-even-odd. Il «$+1$» in $2k + 1$ è il punto spaiato, e i due «$+1$» insieme formano la coppia «$+2$». L'algebra dice la stessa cosa del disegno, ma lo dice per tutti gli interi dispari in una volta sola.

::: proposition prop:pf-odd-product (Dispari per dispari)
Il prodotto di due interi dispari è dispari.
:::

::: proof
Siano $m = 2k + 1$ e $n = 2l + 1$ con interi $k$ e $l$. Allora
$$ mn = (2k + 1)(2l + 1) = 4kl + 2k + 2l + 1 = 2(2kl + k + l) + 1 . $$
Qui $2kl + k + l$ è un intero, quindi $mn$ è dispari.
:::

Con $m = n$ la proposizione afferma che il quadrato di un intero dispari è dispari. Allo stesso modo, il prodotto di un intero pari per un intero qualsiasi è pari: se $m = 2k$, allora $mn = 2(kn)$.

::: example ex:pf-scratch (La brutta copia)
Affermazione: se $n$ è dispari, allora $n^2 - 1$ è un multiplo di 8. Prova prima alcuni numeri: $3^2 - 1 = 8$, $5^2 - 1 = 24$ e $7^2 - 1 = 48$. Questa è la brutta copia. Suggerisce l'affermazione, ma non è la dimostrazione.

Dimostrazione. Sia $n = 2k + 1$ con un intero $k$. Allora
$$ n^2 - 1 = 4k^2 + 4k = 4k(k + 1) . $$
Uno dei due interi $k$ e $k + 1$ è pari, quindi $k(k + 1) = 2j$ per un intero $j$. (La @sec:proof-by-cases dimostra questo passo in modo completo.) Quindi $n^2 - 1 = 8j$.
:::

::: pitfall pit:pf-same-letter (Una lettera per due numeri)
«Siano $m$ e $n$ dispari, diciamo $m = 2k + 1$ e $n = 2k + 1$.» Questo è sbagliato: rende $m$ e $n$ uguali. Il testimone per $m$ e il testimone per $n$ possono essere diversi, quindi hanno bisogno di lettere diverse, come $k$ e $l$. Una dimostrazione con una sola lettera prova l'affermazione solo nel caso $m = n$.
:::

::: check chk:pf-direct
1. Dai un testimone che dimostri che $-11$ è dispari, e uno che dimostri che 100 è pari.
2. Dimostra che la somma di un intero pari e un intero dispari è dispari.
3. Nella dimostrazione della @prop:sum-of-odds-even, quale passo usa il fatto che la somma di interi è un intero? Perché questo passo è necessario?
:::
