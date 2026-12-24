---
title: "Schemi nei numeri di Fibonacci"
source: content/S20-sequences-and-series/07-recursion-fibonacci/04-rcs-patterns.md
source_hash: "50f8288f"
translator: agent
reviewed_by: ""
---

Scrivi in fila i numeri di Fibonacci e cerca schemi. Se ne trovano molti. Alcuni si dimostrano in poche righe dalla regola $F_{n+2} = F_{n+1} + F_n$ e da una somma telescopica. Altri richiedono il metodo del Capitolo 8.

## La somma dei primi termini

Somma i primi numeri di Fibonacci:
$$ 1, \quad 1 + 1 = 2, \quad 1 + 1 + 2 = 4, \quad 4 + 3 = 7, \quad 7 + 5 = 12, \quad 12 + 8 = 20. $$
Ciascuna delle somme 1, 2, 4, 7, 12, 20 è un numero di Fibonacci meno 1: 2, 3, 5, 8, 13, 21.

::: proposition prop:rcs-sum (La somma dei numeri di Fibonacci)
Per ogni $n \ge 1$,
$$ \sum_{k=1}^{n} F_k = F_{n+2} - 1. $$
:::

::: proof
Scriviamo la regola come $F_k = F_{k+2} - F_{k+1}$. Con $b_k = F_{k+1}$, ogni termine è $F_k = b_{k+1} - b_k$. Per il @thm:sig-telescope,
$$ \sum_{k=1}^{n} F_k = b_{n+1} - b_1 = F_{n+2} - F_2 = F_{n+2} - 1. $$
:::

Per $n = 10$ la somma è $F_{12} - 1 = 143$. Puoi verificarlo: $1 + 1 + 2 + 3 + 5 + 8 + 13 + 21 + 34 + 55 = 143$.

## La somma dei quadrati

Accosta quadrati di lato 1, 1, 2, 3, 5, 8, come nella @fig:rcs-squares. Parti da due quadrati di lato 1. Ogni nuovo quadrato si attacca al lato lungo del rettangolo già costruito, e il risultato è di nuovo un rettangolo. I lati dei rettangoli sono $1 \times 2$, $2 \times 3$, $3 \times 5$, $5 \times 8$ e $8 \times 13$.

::: figure fig:rcs-squares {fig=s20-rcs-squares width=0.55}
I quadrati di lato 1, 1, 2, 3, 5 e 8 riempiono un rettangolo $8 \times 13$. Quindi $1^2 + 1^2 + 2^2 + 3^2 + 5^2 + 8^2 = 8 \cdot 13 = 104$.
:::

L'area del rettangolo è la somma delle aree dei quadrati. Quindi la figura dice che $F_1^2 + F_2^2 + \dots + F_n^2 = F_n F_{n+1}$. Una somma telescopica lo dimostra per ogni $n$.

::: proposition prop:rcs-squares (La somma dei quadrati)
Per ogni $n \ge 1$,
$$ \sum_{k=1}^{n} F_k^2 = F_n F_{n+1}. $$
:::

::: proof
Usiamo $F_0 = 0$. Per ogni $k \ge 1$ la regola dà $F_{k+1} - F_{k-1} = F_k$, quindi
$$ F_k F_{k+1} - F_{k-1} F_k = F_k \left(F_{k+1} - F_{k-1}\right) = F_k^2. $$
Con $b_k = F_{k-1} F_k$, ogni termine è $F_k^2 = b_{k+1} - b_k$. Per il @thm:sig-telescope, la somma è $b_{n+1} - b_1 = F_n F_{n+1} - F_0 F_1 = F_n F_{n+1}$.
:::

## Pari e dispari

Segna i numeri di Fibonacci pari: 2, 8, 34, 144, 610 e 2584. Sono $F_3, F_6, F_9, F_{12}, F_{15}$ e $F_{18}$. La @fig:rcs-parity mostra lo schema.

::: figure fig:rcs-parity {fig=s20-rcs-parity width=0.8}
I numeri di Fibonacci da $F_1$ a $F_{18}$ in file di sei. Un punto pieno indica un numero pari e un punto vuoto indica un numero dispari. Lo schema dispari, dispari, pari si ripete, quindi i numeri pari riempiono la terza e la sesta colonna.
:::

::: proposition prop:rcs-parity (Un numero di Fibonacci ogni tre è pari)
$F_n$ è pari se 3 divide $n$, e $F_n$ è dispari se 3 non divide $n$.
:::

::: proof
Che $F_{n+2}$ sia pari o dispari dipende solo da $F_{n+1}$ e $F_n$: dispari più dispari è pari, dispari più pari è dispari, e pari più dispari è dispari. Sia $p_n$ la coppia di parole «dispari» o «pari» relativa a $F_n$ e $F_{n+1}$. Allora una regola fissa calcola $p_{n+1}$ da $p_n$. Le coppie iniziano con $p_1 = (\text{dispari}, \text{dispari})$, poi $p_2 = (\text{dispari}, \text{pari})$ e $p_3 = (\text{pari}, \text{dispari})$, e poi di nuovo $p_4 = (\text{dispari}, \text{dispari})$. Le successioni $(p_n)$ e $(p_{n+3})$ seguono la stessa regola e hanno lo stesso termine iniziale, quindi sono uguali per la @prop:rcs-same-start. Quindi lo schema dispari, dispari, pari si ripete con periodo 3.
:::

## Identità di Cassini

Moltiplica i due vicini di un numero di Fibonacci e confronta il prodotto con il suo quadrato:
$$ F_2 F_4 = 1 \cdot 3 = F_3^2 - 1, \qquad F_3 F_5 = 2 \cdot 5 = F_4^2 + 1, \qquad F_4 F_6 = 3 \cdot 8 = F_5^2 - 1. $$
La differenza è sempre 1, e il suo segno cambia a ogni passo.

::: theorem thm:rcs-cassini (Identità di Cassini)
Per ogni $n \ge 1$,
$$ F_{n+1} F_{n-1} - F_n^2 = (-1)^n. $$
:::

La tabella verifica l'identità da $n = 1$ a $8$. Una tabella non dimostra l'identità per ogni $n$. Il Capitolo 8 dà la dimostrazione per induzione [@graham1994, Sezione 6.6].

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| $F_{n+1} F_{n-1}$ | 0 | 2 | 3 | 10 | 24 | 65 | 168 | 442 |
| $F_n^2$ | 1 | 1 | 4 | 9 | 25 | 64 | 169 | 441 |
| differenza | $-1$ | 1 | $-1$ | 1 | $-1$ | 1 | $-1$ | 1 |

::: example ex:rcs-puzzle (Da dove viene il quadretto in più?)
Taglia un quadrato $8 \times 8$ in due triangoli e due trapezi, come nella @fig:rcs-puzzle. Ricomponi i quattro pezzi in un altro modo: sembrano riempire un rettangolo $5 \times 13$. Ma $8 \cdot 8 = 64$ e $5 \cdot 13 = 65$. L'identità di Cassini con $n = 6$ dice $F_7 F_5 - F_6^2 = 13 \cdot 5 - 64 = 1$. I pezzi non combaciano esattamente. Lungo la diagonale del rettangolo c'è una fessura sottile con area 1.
:::

::: figure fig:rcs-puzzle {fig=s20-rcs-puzzle width=0.8}
A sinistra: un quadrato $8 \times 8$ tagliato in quattro pezzi. A destra: gli stessi pezzi in un rettangolo $5 \times 13$. Le pendenze $\frac{3}{8}$ e $\frac{2}{5}$ non sono uguali, quindi i lati lunghi non stanno su una stessa retta. La fessura sottile tra loro ha area 1.
:::

::: check chk:rcs-patterns
1. Usa la @prop:rcs-sum per calcolare $F_1 + F_2 + \dots + F_{15}$.
2. Usa la @prop:rcs-squares per calcolare $1^2 + 1^2 + 2^2 + 3^2 + 5^2 + 8^2 + 13^2$.
3. $F_{100}$ è pari o dispari?
4. Verifica l'identità di Cassini per $n = 10$.
:::
