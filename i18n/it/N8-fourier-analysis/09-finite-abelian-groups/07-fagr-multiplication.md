---
title: Moltiplicazione rapida
source: content/N8-fourier-analysis/09-finite-abelian-groups/07-fagr-multiplication.md
source_hash: "420c5f89"
translator: agent
reviewed_by: ""
---

Siano $a(x) = \sum_{i=0}^{r-1} a_i x^i$ e $b(x) = \sum_{j=0}^{s-1} b_j x^j$ polinomi con $r$ e $s$ coefficienti. Il loro prodotto ha i $r + s - 1$ coefficienti
$$ c_l = \sum_{i + j = l} a_i b_j , \qquad l = 0, \dots, r + s - 2 . $$ {#eq:fagr-coefficients}
Il metodo diretto richiede $rs$ moltiplicazioni. Ma l'@eq:fagr-coefficients ha l'aspetto di una convoluzione, e la trasformata cambia una convoluzione in un prodotto.

Allunga i due elenchi fino alla lunghezza $N$ aggiungendo zeri, e siano $A_k$ e $B_k$ le loro somme senza fattore su $\mathbb{Z}/N\mathbb{Z}$. Moltiplicale:
$$ A_k B_k = \sum_{i, j} a_i b_j \, \omega_N^{-(i + j)k} . $$
Quindi i numeri $A_k B_k$ sono le somme senza fattore dell'elenco con gli elementi $\sum a_i b_j$ su tutti gli $i, j$ con $i + j \equiv l \pmod N$. Questo elenco è $N$ volte la convoluzione della Sezione 9.3. Coincide con $c_l$ se nessuna somma $i + j$ supera $N - 1$, cioè se $N \ge r + s - 1$. Se $N$ è più piccolo, gli ultimi coefficienti si sommano ai primi.

::: corollary cor:fagr-multiplication (Moltiplicazione con tre trasformate) {lean="none: Mathlib has no fast Fourier transform and no fast multiplication"}
Sia $N = 2^n \ge r + s - 1$. Allora i coefficienti di $a(x) b(x)$ sono
$$ c_l = \frac1N \sum_{k=0}^{N-1} A_k B_k \, \omega_N^{lk} , \qquad 0 \le l \le r + s - 2 . $$ {#eq:fagr-product-coefficients}
Tre trasformate in base 2 e i $N$ prodotti $A_k B_k$ li calcolano con $\frac{3N}{2} \log_2 N + N$ moltiplicazioni complesse, e $N$ divisioni per $N$. Per due polinomi di grado $d \ge 2$ queste sono $O(d \log d)$ operazioni.
:::

::: proof
Per $0 \le i < r$ e $0 \le j < s$ vale $i + j \le r + s - 2 < N$. Quindi $i + j \equiv l \pmod N$ con $0 \le l < N$ vuol dire $i + j = l$, e i numeri $A_k B_k$ sono le somme senza fattore dell'elenco $c_0, \dots, c_{r+s-2}, 0, \dots, 0$. L'inversione dà l'@eq:fagr-product-coefficients. Per il @thm:fagr-fft le trasformate di $a$, di $b$ e la trasformata inversa richiedono ciascuna $\frac N2 \log_2 N$ moltiplicazioni. Per il grado $d$ vale $r = s = d + 1$, e la minima potenza di $2$ tale che $N \ge 2d + 1$ soddisfa $N < 2(2d + 1) \le 6d$.
:::

::: algorithm alg:fagr-multiply (Prodotto di polinomi)
1. in ingresso i coefficienti $a_0, \dots, a_{r-1}$ e $b_0, \dots, b_{s-1}$.
2. Sia $N$ la minima potenza di $2$ tale che $N \ge r + s - 1$. Allunga entrambi gli elenchi fino alla lunghezza $N$ aggiungendo zeri.
3. Calcola le trasformate $A$ e $B$ con l'@alg:fagr-fft, e sostituisci $A_k$ con $A_k B_k$.
4. Restituisci i primi $r + s - 1$ elementi della trasformata inversa di $A$.
:::

```go file=examples/N8/fft/fft.go region=multiply
size := len(a) + len(b) - 1
N := 1
for N < size {
    N *= 2
}
A, B := make([]complex128, N), make([]complex128, N)
copy(A, a)
copy(B, b)
InPlace(A)
InPlace(B)
for k := range A {
    A[k] *= B[k]
}
return Inverse(A)[:size]
```

::: example ex:fagr-multiply (Il prodotto di due polinomi e di due interi)
Sia $a(x) = 1 + 2x + 3x^2$ e $b(x) = 4 + 5x + x^2$. Il prodotto ha cinque coefficienti, quindi $N = 8$. La trasformata inversa di $A_k B_k$ dà $4, 13, 23, 17, 3$ e tre zeri (@fig:fagr-multiplication). Con $N = 4$ l'ultimo coefficiente $3$ si sommerebbe al primo, e il risultato sarebbe $7, 13, 23, 17$.

Ora poni $x = 10$. Allora $a(10) = 321$ e $b(10) = 154$, e $a(10) b(10)$ ha le «cifre» $4, 13, 23, 17, 3$ da destra. Riporta le decine: $4$; $13$ dà $3$ e riporto $1$; $24$ dà $4$ e riporto $2$; $19$ dà $9$ e riporto $1$; $4$. Quindi $321 \cdot 154 = 49434$.
:::

::: figure fig:fagr-multiplication {fig=n8-fagr-multiplication width=1.0}
Il prodotto di $1 + 2x + 3x^2$ e $4 + 5x + x^2$ con $N = 8$. In alto: i coefficienti dei due fattori e del prodotto. In basso: i moduli delle due trasformate e del loro prodotto $A_k B_k$, la cui trasformata inversa è l'elenco $c_j$ in alto.
:::

## Interi con 1000 cifre

Le cifre di un intero sono i coefficienti di un polinomio in $x = 10$. Per due interi con $1000$ cifre il polinomio prodotto ha $1999$ coefficienti, quindi $N = 2048$. Le tre trasformate richiedono $3 \cdot 11264 = 33792$ moltiplicazioni complesse, e i prodotti $A_k B_k$ ancora $2048$. Il metodo scolastico richiede $10^6$ prodotti di cifre.

Un computer esegue le trasformate con numeri approssimati. I coefficienti $c_l$ sono interi, quindi l'arrotondamento all'intero più vicino li restituisce esattamente purché ogni errore sia inferiore a $\frac12$. Qui $c_l \le 81 \cdot 1000$. Nella nostra prova con venti prodotti di questo tipo tutti gli errori sono stati inferiori a $10^{-9}$, con numeri di $53$ cifre binarie. La trasformata in base 2 è in generale accurata. Se le potenze di $\omega_N$ sono calcolate bene, l'errore relativo del vettore calcolato $A$ nella norma euclidea è al più una costante moltiplicata per $u \log_2 N$, dove $u = 2^{-53}$ è l'unità di arrotondamento [@higham2002, Sezione 24.1].

::: check chk:fagr-multiplication
1. Quale $N$ sceglie l'@alg:fagr-multiply per due polinomi di grado $100$?
2. Che cosa restituisce il metodo per $(1 + x)(1 - x)$ se si usa per errore $N = 2$?
3. Perché bisogna arrotondare i risultati prima dei riporti?
:::
