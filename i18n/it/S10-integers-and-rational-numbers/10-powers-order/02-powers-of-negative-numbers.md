---
title: Potenze di numeri negativi
source: content/S10-integers-and-rational-numbers/10-powers-order/02-powers-of-negative-numbers.md
source_hash: "5cc2c65e"
translator: agent
reviewed_by: ""
---

La [[base-of-power|base]] di una potenza può essere negativa. Allora $(-2)^{2} = (-2) \times (-2) = 4$ e $(-2)^{3} = (-2) \times (-2) \times (-2) = -8$. Moltiplicando ancora una volta per $-2$ si ottiene $16$, poi $-32$. La @fig:pwr-negative mostra queste potenze sulla retta dei numeri. Ogni nuovo fattore $-2$ raddoppia la distanza da 0 e porta il numero dalla parte opposta. Quindi i segni si alternano: negativo, positivo, negativo, positivo.

::: figure fig:pwr-negative {fig=s10-pwr-negative width=0.95}
Le potenze $(-2)^{1} = -2$, $(-2)^{2} = 4$, $(-2)^{3} = -8$ e $(-2)^{4} = 16$. Ogni arco moltiplica per $-2$ e scavalca lo 0.
:::

::: proposition prop:pwr-sign (Il segno di una potenza di un numero negativo)
Sia $a$ un numero negativo e $n \ge 1$ un numero naturale. Se $n$ è pari, allora $a^{n}$ è positivo. Se $n$ è dispari, allora $a^{n}$ è negativo. In entrambi i casi $\lvert a^{n} \rvert = \lvert a \rvert^{n}$.
:::

::: proof
La potenza $a^{n}$ è un prodotto di $n$ fattori, e tutti sono negativi. Nel Capitolo 5 abbiamo visto che un prodotto è positivo quando il numero dei suoi fattori negativi è pari, e negativo quando quel numero è dispari. Qui il numero dei fattori è $n$. Il valore assoluto di un prodotto è il prodotto dei valori assoluti, quindi $\lvert a^{n} \rvert$ è il prodotto di $n$ fattori $\lvert a \rvert$, cioè $\lvert a \rvert^{n}$.
:::

Le potenze di $-1$ sono il caso più semplice. Sono $-1, 1, -1, 1, \ldots$, quindi $(-1)^{n} = 1$ se $n$ è pari e $(-1)^{n} = -1$ se $n$ è dispari. Per esempio, $(-1)^{100} = 1$ e $(-1)^{101} = -1$.

::: example ex:pwr-negative (Potenze di numeri negativi e frazioni)
1. $(-3)^{2} = 9$: l'esponente 2 è pari.
2. $(-3)^{3} = -27$: l'esponente 3 è dispari.
3. $(-10)^{4} = 10{,}000$ e $(-10)^{5} = -100{,}000$.
4. $(-\tfrac{1}{2})^{3} = -\tfrac{1}{8}$ e $(-\tfrac{2}{3})^{2} = \tfrac{4}{9}$.
5. $(-0.1)^{2} = 0.01$ e $(-0.1)^{3} = -0.001$.
:::

Per le frazioni c'è una regola semplice. Il prodotto $\tfrac{a}{b} \times \tfrac{a}{b} \times \cdots$ con $n$ fattori è $\tfrac{a \times a \times \cdots}{b \times b \times \cdots}$, per la regola del prodotto di frazioni del Capitolo 9. Quindi $(\tfrac{a}{b})^{n} = \tfrac{a^{n}}{b^{n}}$. Per esempio, $(\tfrac{2}{3})^{3} = \tfrac{8}{27}$.

::: example ex:pwr-negative-non (Un controesempio)
Leo dice che $(-2)^{4} = -16$, perché «la base è negativa, quindi la potenza è negativa». Ma l'esponente 4 è pari. Il prodotto $(-2) \times (-2) \times (-2) \times (-2)$ ha quattro fattori negativi, quindi è positivo: $(-2)^{4} = 16$. Una base negativa dà una potenza negativa solo quando l'esponente è dispari.
:::

## Un metodo per una potenza di una frazione negativa

::: example ex:pwr-method-negative (Una potenza di una frazione negativa)
Calcola $(-\tfrac{3}{2})^{5}$.

Passo 1. Stabilisci il segno. La base è negativa e l'esponente 5 è dispari, quindi la potenza è negativa.

Passo 2. Calcola la potenza del valore assoluto: $(\tfrac{3}{2})^{5} = \tfrac{3^{5}}{2^{5}}$.

Passo 3. Calcola: $3^{5} = 243$ e $2^{5} = 32$.

Passo 4. Quindi $(-\tfrac{3}{2})^{5} = -\tfrac{243}{32} = -7\tfrac{19}{32}$.
:::

::: pitfall pit:pwr-square-sign (Un quadrato non è mai negativo)
Il quadrato di un numero positivo è positivo, e anche il quadrato di un numero negativo è positivo. Il quadrato di 0 è 0. Quindi nessun numero razionale ha un quadrato negativo. Se nei tuoi calcoli trovi $a^{2} = -9$, cerca un errore nei segni.
:::

::: check chk:pwr-powers-of-negative-numbers
1. Calcola $(-5)^{2}$, $(-5)^{3}$ e $(-1)^{7}$.
2. Senza calcolare, stabilisci il segno di $(-7)^{12}$ e di $(-\tfrac{1}{3})^{9}$.
3. Calcola $(-\tfrac{3}{4})^{2}$ e $(-0.2)^{3}$.
4. Quali numeri hanno quadrato 49?
:::
