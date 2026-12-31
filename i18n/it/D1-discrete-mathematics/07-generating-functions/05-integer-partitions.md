---
title: Partizioni di interi
source: content/D1-discrete-mathematics/07-generating-functions/05-integer-partitions.md
source_hash: "1d0463bc"
translator: agent
reviewed_by: ""
---

In quanti modi possiamo scrivere 5 come somma di interi positivi, quando l'ordine dei termini non conta? Ce ne sono sette: $5$, $4 + 1$, $3 + 2$, $3 + 1 + 1$, $2 + 2 + 1$, $2 + 1 + 1 + 1$ e $1 + 1 + 1 + 1 + 1$. Questo è di nuovo il problema delle monete, con una moneta per ogni valore $1, 2, 3, \dots$. I dodici modi del Capitolo 2 hanno incontrato queste somme nelle caselle con palline identiche e scatole identiche (@fig:twelvefold-way).

::: definition def:integer-partition (Partizione di un intero)
Sia $n \ge 0$ un intero. Una **partizione di un intero** di $n$ è una lista finita $\lambda = (\lambda_1, \lambda_2, \dots, \lambda_\ell)$ di interi positivi con $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_\ell$ e $\lambda_1 + \dots + \lambda_\ell = n$. Le $\lambda_i$ sono le sue parti. Indichiamo con $p(n)$ il numero di partizioni di un intero di $n$.
:::

::: lean def:integer-partition
:::

Le parti sono elencate dalla più grande alla più piccola, così ogni modo di scrivere $n$ come somma, ignorando l'ordine, dà esattamente una lista. Scriviamo una partizione anche come somma, per esempio $3 + 1 + 1$. Il numero 0 ha una sola partizione, la lista vuota, quindi $p(0) = 1$. I primi valori sono
$$ p(0), p(1), \dots, p(12) = 1, 1, 2, 3, 5, 7, 11, 15, 22, 30, 42, 56, 77 . $$
Queste non sono le partizioni di insiemi di F1, Capitolo 6, che suddividono un insieme in blocchi; il Capitolo 8 confronta i due tipi.

Una partizione ha un disegno. Il suo diagramma di Ferrers ha una riga di $\lambda_i$ celle per la parte $\lambda_i$, con le righe dall'alto verso il basso e allineate a sinistra. La @fig:gf-ferrers mostra le sette partizioni di 5. Il Capitolo 8 legge i diagrammi per colonne, e questo dà una seconda partizione dello stesso numero.

::: figure fig:gf-ferrers {fig=d1-ferrers width=0.95}
I diagrammi di Ferrers delle sette partizioni di 5. Una partizione ha una riga di celle per ogni parte, con la parte più grande in alto. Ogni diagramma ha 5 celle.
:::

## Il prodotto di Eulero

Una partizione di $n$ è determinata dai numeri $m_k$ delle sue parti uguali a $k$, per $k = 1, 2, \dots$, e questi numeri soddisfano $1 \cdot m_1 + 2 \cdot m_2 + 3 \cdot m_3 + \dots = n$. Per le partizioni con parti al più $K$, la @prop:gf-change con i valori $1, \dots, K$ dà
$$ \sum_{n \ge 0} p_{\le K}(n) \, x^n = \prod_{k=1}^{K} \frac{1}{1 - x^k} , $$ {#eq:gf-partitions-at-most}
dove $p_{\le K}(n)$ è il numero di partizioni di $n$ con tutte le parti al più $K$. Una partizione di $n$ non ha parti più grandi di $n$. Quindi $p_{\le K}(n) = p(n)$ per ogni $K \ge n$, e il coefficiente di $x^n$ nell'@eq:gf-partitions-at-most non cambia più una volta che $K \ge n$.

Usiamo questo fatto per definire un prodotto infinito di serie. Siano $B_1(x), B_2(x), \dots$ delle serie e supponi che per ogni $n$ il coefficiente di $x^n$ in $B_1(x) \cdots B_K(x)$ sia lo stesso per tutti i $K$ abbastanza grandi. Allora $\prod_{k \ge 1} B_k(x)$ è la serie il cui coefficiente di $x^n$ è questo valore comune. Con questo significato, abbiamo dimostrato il teorema di Eulero.

::: theorem thm:euler-partition-product (Prodotto di Eulero per le partizioni)
La funzione generatrice dei numeri di partizione è
$$ \sum_{n \ge 0} p(n) \, x^n = \prod_{k \ge 1} \frac{1}{1 - x^k} = \frac{1}{(1 - x)(1 - x^2)(1 - x^3) \cdots} . $$ {#eq:gf-euler-product}
:::

::: lean thm:euler-partition-product
:::

Lo stesso ragionamento conta le partizioni con altre condizioni sulle parti. Se le parti devono appartenere a un insieme $S$ di interi positivi, teniamo solo i fattori $\frac{1}{1 - x^k}$ con $k \in S$. Se ogni parte può comparire al più una volta, una parte $k$ è usata $m_k = 0$ oppure $1$ volta. Allora il fattore per $k$ è $1 + x^k$, e
$$ \sum_{n \ge 0} q(n) \, x^n = \prod_{k \ge 1} (1 + x^k) , $$ {#eq:gf-distinct-product}
dove $q(n)$ conta le partizioni di $n$ in parti distinte. Il coefficiente di $x^n$ in $\prod_{k=1}^{K} (1 + x^k)$ di nuovo smette di cambiare quando $K \ge n$.

## Parti dispari e parti distinte

Le partizioni di 6 in parti dispari sono $5 + 1$, $3 + 3$, $3 + 1 + 1 + 1$ e $1 + 1 + 1 + 1 + 1 + 1$. Le partizioni di 6 in parti distinte sono $6$, $5 + 1$, $4 + 2$ e $3 + 2 + 1$. Ce ne sono quattro di ciascun tipo, e questo non è un caso.

::: theorem thm:odd-equals-distinct (Parti dispari e parti distinte)
Per ogni $n \ge 0$, il numero di partizioni di $n$ in parti dispari è uguale al numero di partizioni di $n$ in parti distinte.
:::

::: proof
Per ogni $k \ge 1$, $1 + x^k = \frac{1 - x^{2k}}{1 - x^k}$, perché $(1 + x^k)(1 - x^k) = 1 - x^{2k}$. Fissa $K \ge 1$ e moltiplica per $k = 1, \dots, K$:
$$ \prod_{k=1}^{K} (1 + x^k) = \frac{(1 - x^2)(1 - x^4) \cdots (1 - x^{2K})}{(1 - x)(1 - x^2) \cdots (1 - x^K)} . $$
Ogni fattore $1 - x^{j}$ del denominatore con $j$ pari si semplifica con il fattore $1 - x^{j}$ del numeratore, poiché $j \le K \le 2K$. Ciò che resta è
$$ \prod_{k=1}^{K} (1 + x^k) = \prod_{\substack{j \le K \\ j \text{ dispari}}} \frac{1}{1 - x^j} \cdot \prod_{K < 2k \le 2K} (1 - x^{2k}) . $$
L'ultimo prodotto è 1 più termini di grado maggiore di $K$. Confrontiamo i coefficienti di $x^n$ nei due membri per $n \le K$. Le partizioni di $n$ in parti distinte al più $K$ sono tante quante le partizioni di $n$ in parti dispari al più $K$. Poiché $n \le K$, il vincolo $K$ sulle parti non impone nulla, e il teorema segue.
:::

::: lean thm:odd-equals-distinct
:::

La dimostrazione è un calcolo con le serie e non dà alcun indizio su come trasformare una partizione di un tipo in una partizione dell'altro tipo. J. W. L. Glaisher trovò una biiezione di questo tipo nel 1883 [@glaisher1883]. Usa due fatti. Ogni intero positivo si può scrivere in uno e un solo modo come $m \cdot 2^j$ con $m$ dispari e $j \ge 0$, e in uno e un solo modo come somma di potenze distinte di 2, la sua forma binaria.

::: proof (Dimostrazione di Glaisher)
Sia $\lambda$ una partizione di $n$ in parti dispari, in cui la parte dispari $m$ compare $r_m$ volte. Scrivi $r_m$ in binario, come somma di potenze distinte $2^{j}$. Sostituisci le $r_m$ parti $m$ con le parti $m \cdot 2^{j}$, una per ogni potenza $2^j$ in $r_m$. La somma delle parti non cambia, poiché $\sum_j m 2^j = m r_m$. Le nuove parti sono distinte: due di esse sono $m 2^j$ e $m' 2^{j'}$ con $m$ e $m'$ dispari, e se sono uguali, allora $m = m'$ e $j = j'$. Viceversa, sia $\mu$ una partizione di $n$ in parti distinte. Scrivi ogni parte come $m 2^j$ con $m$ dispari e sostituiscila con $2^j$ parti $m$. Questo dà una partizione in parti dispari. Per ogni $m$ dispari, le parti $m 2^j$ di $\mu$ hanno esponenti $j$ distinti, quindi danno $r_m = \sum 2^j$ parti $m$, e la forma binaria di $r_m$ restituisce le stesse parti. Così le due applicazioni si annullano a vicenda e sono biiezioni.
:::

La @fig:gf-glaisher mostra l'applicazione sulla partizione $5 + 3 + 3 + 1 + 1 + 1 + 1$ di 15. La parte 5 compare una volta e resta. La parte 3 compare $2 = 2^1$ volte e diventa $3 \cdot 2 = 6$. La parte 1 compare $4 = 2^2$ volte e diventa $1 \cdot 4 = 4$. L'immagine è $6 + 5 + 4$.

::: figure fig:gf-glaisher {fig=d1-odd-distinct width=0.9}
La biiezione di Glaisher sulla partizione $5 + 3 + 3 + 1 + 1 + 1 + 1$ di 15 in parti dispari. Le parti uguali sono unite in gruppi le cui grandezze sono le potenze di 2 che compongono il loro numero: le due parti 3 formano una parte 6, e le quattro parti 1 formano una parte 4. L'immagine $6 + 5 + 4$ ha parti distinte.
:::

## Calcolo dei numeri di partizione

Il prodotto di Eulero dà anche un algoritmo. Si parte dalla serie 1 e si moltiplica per $\frac{1}{1 - x^k}$ per $k = 1, 2, \dots, n$, tenendo i coefficienti fino a $x^n$. La moltiplicazione per $\frac{1}{1 - x^k}$ è l'inversa della moltiplicazione per $1 - x^k$. Se $B(x) = \frac{A(x)}{1 - x^k}$, allora $B(x) = A(x) + x^k B(x)$, cioè $b_m = a_m + b_{m-k}$. Scorrendo $m = k, k + 1, \dots, n$ in ordine crescente, il valore $b_{m-k}$ è già noto quando serve. Così l'aggiornamento può sovrascrivere i coefficienti sul posto.

::: algorithm alg:partition-numbers (Numeri di partizione)
1. dato $n \ge 0$
2. poni $r_0 = 1$ e $r_m = 0$ per $1 \le m \le n$
3. per $k$ da 1 a $n$
4. | per $m$ da $k$ a $n$
5. | | poni $r_m = r_m + r_{m-k}$
6. restituisci $r_0, \dots, r_n$, che sono $p(0), \dots, p(n)$
:::

::: lean alg:partition-numbers
:::

Dopo il passaggio per $k$, il numero $r_m$ è $p_{\le k}(m)$, il numero di partizioni di $m$ con parti al più $k$, per l'@eq:gf-partitions-at-most. L'algoritmo esegue circa $n^2/2$ addizioni. I numeri crescono in fretta, così la versione Go in `examples/D1/partitions` usa gli interi grandi del pacchetto `math/big`:

```go file=examples/D1/partitions/partitions.go region=dp
row := make([]*big.Int, n+1)
for m := range row {
    row[m] = big.NewInt(0)
}
row[0].SetInt64(1) // the empty partition

// multiply by 1/(1 - x^k) for k = 1, ..., n
for k := 1; k <= n; k++ {
    for m := k; m <= n; m++ {
        row[m].Add(row[m], row[m-k]) // use the part k once more
    }
}
return row
```

Lo stesso pacchetto calcola $p(n)$ in un secondo modo, con la ricorrenza pentagonale di Eulero dell'@exr:gf-pentagonal, e i test verificano che i due modi coincidono per $n \le 1000$. Verificano anche il @thm:odd-equals-distinct per $n \le 200$, con lo stesso ciclo usando i fattori dell'@eq:gf-distinct-product e quelli delle parti dispari. L'esempio nel pacchetto stampa $p(100)$ e $p(200)$, poi $p(1000)$ e il suo numero di cifre:

```text
190569292 3972999029388
24061467864032622473692149727991 32
```

Quindi $p(n)$ cresce molto più lentamente di $2^n$, ma più in fretta di ogni potenza di $n$. G. H. Hardy e S. Ramanujan ne determinarono la crescita nel 1918 [@hardyramanujan1918]:
$$ p(n) \approx \frac{1}{4n\sqrt{3}} \, e^{\pi \sqrt{2n/3}} , $$
nel senso che il rapporto tra i due membri tende a 1. La @fig:gf-partition-growth confronta i due membri. Per $n = 1000$ il rapporto è circa $0.986$.

::: figure fig:gf-partition-growth {fig=d1-partition-growth width=0.85}
I numeri di partizione $p(n)$ per $n \le 200$, su scala logaritmica, come punti. La curva è la stima di Hardy e Ramanujan. Il rapporto tra $p(n)$ e la stima è compreso tra 0.9 e 1 per $100 \le n \le 200$ e tende a 1.
:::

::: check chk:gf-partitions
1. Elenca le partizioni di 7 in parti distinte e le partizioni di 7 in parti dispari.
2. Usa l'applicazione di Glaisher a $3 + 3 + 3 + 1 + 1$, e la sua inversa a $12 + 5$.
3. Usa l'@alg:partition-numbers a mano per trovare $p_{\le 2}(m)$ per $m \le 6$.
:::
