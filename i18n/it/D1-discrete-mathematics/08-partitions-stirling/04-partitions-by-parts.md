---
title: Partizioni di un intero per numero di parti
source: content/D1-discrete-mathematics/08-partitions-stirling/04-partitions-by-parts.md
source_hash: "e60ebac6"
translator: agent
reviewed_by: ""
---

Il Capitolo 7 ha definito le partizioni di un intero $n$, ovvero le liste $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_\ell \ge 1$ con somma $n$ (@def:integer-partition), e le ha contate tutte con il prodotto di Eulero. Una partizione dell'insieme $[n]$ dimentica l'ordine dei suoi blocchi. Una partizione di un intero dimentica ancora di più: conserva solo le dimensioni dei blocchi. La partizione $13|24$ di $[4]$ ha blocchi di dimensioni $2 + 2$, e così anche $12|34$ e $14|23$. Questa sezione conta le partizioni di $n$ per numero di parti, come i numeri di Stirling contano le partizioni di un insieme per numero di blocchi.

## Partizioni in $k$ parti

Come nel Capitolo 2, $p_k(n)$ è il numero di partizioni di $n$ in esattamente $k$ parti. Quindi $p_0(0) = 1$, $p_0(n) = 0$ per $n \ge 1$, $p_k(n) = 0$ per $k > n$, e $p(n) = \sum_k p_k(n)$. Poni anche $p_k(n) = 0$ per $n < 0$.

::: proposition prop:ptn-parts-recurrence (La ricorrenza per $p_k(n)$)
Per tutti gli interi $n, k \ge 1$,
$$ p_k(n) = p_{k-1}(n - 1) + p_k(n - k) . $$ {#eq:ptn-parts-rule}
:::

::: proof
Ordiniamo le partizioni di $n$ in $k$ parti per la loro parte minima $\lambda_k$.

Se $\lambda_k = 1$, togli questa parte. Il risultato è una partizione di $n - 1$ in $k - 1$ parti. Aggiungere una parte 1 annulla questa operazione, quindi ci sono $p_{k-1}(n - 1)$ partizioni di questo tipo.

Se $\lambda_k \ge 2$, sottrai 1 da ciascuna delle $k$ parti. Le parti restano positive e in ordine, quindi il risultato è una partizione di $n - k$ in $k$ parti. Aggiungere 1 a ogni parte annulla questa operazione, quindi ci sono $p_k(n - k)$ partizioni di questo tipo. Se $n < k$, non ce ne sono, il che è coerente con $p_k(n - k) = 0$.
:::

::: lean prop:ptn-parts-recurrence
:::

La ricorrenza ha la stessa forma di quelle per $S(n, k)$ e $c(n, k)$, con un salto di $k$ nel secondo termine. Le righe per $n \le 10$ sono:

| $n$ | $p_1$ | $p_2$ | $p_3$ | $p_4$ | $p_5$ | $p_6$ | $p_7$ | $p_8$ | $p_9$ | $p_{10}$ | $p(n)$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | | | | | | | | | | 1 |
| 2 | 1 | 1 | | | | | | | | | 2 |
| 3 | 1 | 1 | 1 | | | | | | | | 3 |
| 4 | 1 | 2 | 1 | 1 | | | | | | | 5 |
| 5 | 1 | 2 | 2 | 1 | 1 | | | | | | 7 |
| 6 | 1 | 3 | 3 | 2 | 1 | 1 | | | | | 11 |
| 7 | 1 | 3 | 4 | 3 | 2 | 1 | 1 | | | | 15 |
| 8 | 1 | 4 | 5 | 5 | 3 | 2 | 1 | 1 | | | 22 |
| 9 | 1 | 4 | 7 | 6 | 5 | 3 | 2 | 1 | 1 | | 30 |
| 10 | 1 | 5 | 8 | 9 | 7 | 5 | 3 | 2 | 1 | 1 | 42 |

L'ultima colonna ripete i numeri $p(n)$ del Capitolo 7. La colonna $p_2$ è $\lfloor n/2 \rfloor$: una partizione $a + b$ di $n$ con $a \ge b \ge 1$ è determinata da $b$, e $1 \le b \le n/2$. Verso la fine di ogni riga le voci sono $1, 1, 2, 3, 5, 7, \dots$ lette al contrario, cioè i numeri $p(m)$ stessi (@exr:ptn-parts-small).

## La partizione coniugata

Il Capitolo 7 ha disegnato una partizione come diagramma di Ferrers: una riga di $\lambda_i$ celle per ogni parte, allineate a sinistra, con la riga più lunga in alto (@fig:gf-ferrers). Leggi lo stesso diagramma per colonne invece che per righe, come nella @fig:ptn-conjugate. Anche le colonne diventano più corte da sinistra a destra, quindi le loro lunghezze formano una partizione dello stesso numero.

::: definition def:conjugate-partition (Partizione coniugata)
Sia $\lambda = (\lambda_1, \dots, \lambda_\ell)$ una partizione di $n$. La sua **partizione coniugata** $\lambda'$ ha le parti
$$ \lambda'_j = \text{numero degli } i \text{ con } \lambda_i \ge j , \qquad j = 1, 2, \dots, \lambda_1 . $$
Il suo diagramma di Ferrers è il diagramma di $\lambda$ riflesso rispetto alla diagonale che parte dall'angolo in alto a sinistra, così che le righe diventino colonne.
:::

::: lean def:conjugate-partition
:::

::: figure fig:ptn-conjugate {fig=d1-conjugate-partition width=0.75}
La partizione $5 + 3 + 3 + 1$ e la sua coniugata $4 + 3 + 3 + 1 + 1$. La prima colonna del primo diagramma, ombreggiata, ha 4 celle e diventa la prima riga del secondo. Ogni diagramma ha 12 celle.
:::

Per $\lambda = 5 + 3 + 3 + 1$, quattro parti sono almeno 1, tre sono almeno 2, tre almeno 3, una almeno 4 e una almeno 5. Quindi $\lambda' = 4 + 3 + 3 + 1 + 1$, come nella @fig:ptn-conjugate.

::: theorem thm:conjugate-partition (Coniugazione)
Sia $\lambda$ una partizione di $n$ con $\ell$ parti e parte massima $\lambda_1$.

1. $\lambda'$ è una partizione di $n$ con $\lambda_1$ parti e parte massima $\ell$.
2. $(\lambda')' = \lambda$, quindi la coniugazione è una biiezione dell'insieme delle partizioni di $n$ in sé.
3. Siano $n, k \ge 0$. Le partizioni di $n$ in esattamente $k$ parti sono tante quante le partizioni di $n$ con parte massima esattamente $k$. Le partizioni di $n$ in al più $k$ parti sono tante quante quelle con tutte le parti al più $k$.
:::

::: proof
1. Ciascun $\lambda'_j$ con $j \le \lambda_1$ è almeno 1, poiché $\lambda_1 \ge j$. Se $\lambda_i \ge j + 1$ allora $\lambda_i \ge j$, quindi $\lambda'_j \ge \lambda'_{j+1}$. La somma $\sum_j \lambda'_j$ conta le coppie $(i, j)$ con $1 \le j \le \lambda_i$, cioè le celle del diagramma, quindi vale $n$. Le parti di $\lambda'$ sono $\lambda'_1, \dots, \lambda'_{\lambda_1}$, e la massima è $\lambda'_1 = \ell$.

2. Le parti sono in ordine decrescente, quindi gli $i$ con $\lambda_i \ge j$ sono esattamente $1, \dots, \lambda'_j$. Quindi $\lambda_i \ge j$ vale esattamente quando $\lambda'_j \ge i$. La cella $(i, j)$ appartiene al diagramma di $\lambda$ esattamente quando la cella $(j, i)$ appartiene al diagramma di $\lambda'$, e il diagramma di $(\lambda')'$ è il diagramma di $\lambda$. Un'applicazione che è l'inversa di sé stessa è una biiezione.

3. Per le parti 1 e 2, la coniugazione è una biiezione dalle partizioni con $k$ parti a quelle con parte massima $k$. Somma sul numero di parti da 0 a $k$ per la seconda affermazione.
:::

::: lean thm:conjugate-partition
:::

Il teorema fornisce le funzioni generatrici delle partizioni per numero di parti. Per il Capitolo 7 (@eq:gf-partitions-at-most), le partizioni con parti al più $k$ hanno la serie $\prod_{j=1}^{k} \frac{1}{1 - x^j}$, e per la parte 3 lo stesso vale per le partizioni in al più $k$ parti. Una partizione con parte massima esattamente $k$ è una parte $k$ insieme a una partizione di $n - k$ in parti al più $k$. Quindi
$$ \sum_{n \ge 0} p_k(n) \, x^n = \frac{x^k}{(1 - x) (1 - x^2) \cdots (1 - x^k)} . $$ {#eq:ptn-parts-series}
Per $k = 2$ ottieni $x^2 / ((1 - x)(1 - x^2))$, e la scomposizione in fratti semplici dà di nuovo $\lfloor n/2 \rfloor$.

::: example ex:ptn-self-conjugate (Partizioni autoconiugate)
Una partizione è autoconiugata quando $\lambda' = \lambda$, cioè quando il suo diagramma è simmetrico rispetto alla diagonale. Tra le partizioni di 8 queste sono $4 + 2 + 1 + 1$ e $3 + 3 + 2$. Scomponi il diagramma di $4 + 2 + 1 + 1$ in uncini, ciascuno formato dalla prima riga e dalla prima colonna rimanenti: gli uncini hanno $7$ e $1$ celle. Per $3 + 3 + 2$ gli uncini hanno $5$ e $3$ celle. Un uncino simmetrico ha un numero dispari di celle, e gli uncini diventano via via più piccoli. L'@exr:ptn-self-conjugate trasforma questo in una biiezione con le partizioni in parti dispari distinte.
:::

::: check chk:ptn-parts
1. Trova la coniugata di $4 + 2 + 1$.
2. Usa l'@eq:ptn-parts-rule e la tabella per calcolare $p_3(11)$.
3. Quante partizioni di 6 hanno parte massima 2? Elencale.
:::
