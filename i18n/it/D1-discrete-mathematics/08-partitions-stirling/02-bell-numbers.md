---
title: I numeri di Bell
source: content/D1-discrete-mathematics/08-partitions-stirling/02-bell-numbers.md
source_hash: "c34eb7cf"
translator: agent
reviewed_by: ""
---

I quattro amici dell'inizio del capitolo potevano sedersi in 15 modi in tutto. Questo numero conta le partizioni di un insieme di 4 elementi con un numero qualsiasi di blocchi.

::: definition def:bell-number (Numero di Bell)
Per un intero $n \ge 0$, il **numero di Bell** $B_n$ è il numero di partizioni di $[n]$. Per la regola della somma,
$$ B_n = \sum_{k=0}^{n} S(n, k) . $$
:::

::: lean def:bell-number
:::

Le somme delle righe della @fig:ptn-stirling-triangle danno
$$ B_0, B_1, \dots, B_{10} = 1, 1, 2, 5, 15, 52, 203, 877, 4140, 21147, 115975 . $$
Il valore $B_3 = 5$ è il conteggio di F1, Capitolo 6 (@ex:rel-partitions-small). Per il @thm:equivalence-partition, $B_n$ è anche il numero di relazioni di equivalenza su un insieme di $n$ elementi.

::: example ex:ptn-rhymes (Schemi di rime)
Una poesia ha quattro versi. Lo schema delle rime indica quali versi fanno rima tra loro, come $abab$ oppure $aabb$. Fare rima è una relazione di equivalenza sui versi, quindi uno schema di rime è una partizione di $[4]$: $abab$ è $13|24$, e $aabb$ è $12|34$. Esistono $B_4 = 15$ schemi di rime per quattro versi, e $B_{14} = 190\,899\,322$ per un sonetto di quattordici versi.
:::

## Una ricorrenza

I numeri di Bell soddisfano una loro ricorrenza, con coefficienti binomiali come pesi.

::: proposition prop:ptn-bell-recurrence (La ricorrenza per $B_n$)
Per ogni $n \ge 0$,
$$ B_{n+1} = \sum_{k=0}^{n} \binom{n}{k} B_k . $$ {#eq:ptn-bell-rule}
:::

::: proof
Classifica le partizioni di $[n + 1]$ secondo il blocco $T$ che contiene $n + 1$. Supponi che $T \setminus \{n + 1\}$ abbia $n - k$ elementi. Ci sono $\binom{n}{n-k} = \binom{n}{k}$ modi di scegliere questi elementi in $[n]$. Gli altri blocchi formano una partizione dei restanti $k$ elementi di $[n]$, e ce ne sono $B_k$. Quindi la regola del prodotto dà $\binom{n}{k} B_k$ partizioni per ogni $k$, e la regola della somma le addiziona.
:::

::: lean prop:ptn-bell-recurrence
:::

Ad esempio, $B_5 = \binom{4}{0} \cdot 1 + \binom{4}{1} \cdot 1 + \binom{4}{2} \cdot 2 + \binom{4}{3} \cdot 5 + \binom{4}{4} \cdot 15 = 1 + 4 + 12 + 20 + 15 = 52$. Il Capitolo 7 ha trovato la stessa regola dalla funzione generatrice esponenziale dei numeri di Bell (@exr:gf-bell-egf).

## Il triangolo di Bell

La ricorrenza richiede una riga del triangolo di Tartaglia per ogni nuovo numero. Un triangolo trovato da C. S. Peirce nel 1880 richiede solo addizioni. Si chiama spesso triangolo di Bell. Le sue righe si costruiscono con due regole:

1. la riga 0 è l'unico numero 1, e ogni riga successiva inizia con l'ultimo numero della riga precedente;
2. ogni voce successiva di una riga è la voce alla sua sinistra più la voce sopra di essa.

Scrivi $A(n, k)$ per la voce $k$ della riga $n$, per $0 \le k \le n$. Le regole dicono $A(0, 0) = 1$, $A(n, 0) = A(n - 1, n - 1)$ per $n \ge 1$, e $A(n, k) = A(n, k - 1) + A(n - 1, k - 1)$ per $1 \le k \le n$. La @fig:ptn-bell-triangle mostra le righe da 0 a 6.

::: figure fig:ptn-bell-triangle {fig=d1-bell-triangle width=0.8}
Il triangolo di Bell, righe da 0 a 6. Ogni riga inizia con l'ultima voce della riga precedente, e ogni voce successiva è la voce alla sua sinistra più la voce sopra di essa, come $37 = 27 + 10$. La prima colonna, ombreggiata, contiene i numeri di Bell $B_0, \dots, B_6$, e l'ultima voce della riga $n$ è $B_{n+1}$.
:::

::: proposition prop:ptn-bell-triangle (Il triangolo di Bell)
Per $0 \le k \le n$,
$$ A(n, k) = \sum_{j=0}^{k} \binom{k}{j} B_{n-k+j} . $$
In particolare $A(n, 0) = B_n$ e $A(n, n) = B_{n+1}$.
:::

::: proof
Procediamo per induzione su $n$. Per $n = 0$ entrambi i membri valgono 1. Sia $n \ge 1$ e supponi la formula per la riga $n - 1$. Allora $A(n, 0) = A(n - 1, n - 1) = \sum_j \binom{n-1}{j} B_j = B_n$ per l'@eq:ptn-bell-rule, che è la formula per $k = 0$.

Ora sia $1 \le k \le n$ e supponi la formula per $A(n, k - 1)$. Per la regola del triangolo e le due formule,
$$ A(n, k) = \sum_{j} \binom{k-1}{j} B_{n-k+1+j} + \sum_{j} \binom{k-1}{j} B_{n-k+j} = \sum_{j} \Bigl( \binom{k-1}{j-1} + \binom{k-1}{j} \Bigr) B_{n-k+j} , $$
dove la prima somma è stata traslata da $j$ a $j - 1$. La regola di Tartaglia @eq:bin-pascal-rule trasforma la parentesi in $\binom{k}{j}$. Questo dimostra la formula per $k$. Per $k = n$ essa dà $A(n, n) = \sum_j \binom{n}{j} B_j = B_{n+1}$, di nuovo per l'@eq:ptn-bell-rule.
:::

::: lean prop:ptn-bell-triangle
:::

Il triangolo richiede circa $n^2/2$ addizioni per $B_0, \dots, B_n$ e conserva una sola riga alla volta. I numeri di Bell crescono rapidamente: $B_{25}$ sta ancora in 64 bit, ma $B_{26}$ no. La versione Go in `examples/D1/stirling` usa gli interi grandi di `math/big`:

```go file=examples/D1/stirling/stirling.go region=triangle
B := []*big.Int{big.NewInt(1)}
row := []*big.Int{big.NewInt(1)}
for len(B) <= n {
    next := []*big.Int{row[len(row)-1]}
    for _, a := range row {
        next = append(next, new(big.Int).Add(next[len(next)-1], a))
    }
    B = append(B, next[0])
    row = next
}
return B
```

Il test nel pacchetto confronta i numeri del triangolo con le somme delle righe dei numeri di Stirling fino a $n = 100$, e l'esempio stampa il primo numero di Bell maggiore di $2^{64}$:

```text
26 4638590332229999353 49631246523618756274
846749014511809332450147
```
La prima riga dà $n = 26$, $B_{25}$ e $B_{26}$, e la seconda riga dà $B_{30}$.

::: check chk:ptn-bell
1. Calcola la riga 7 del triangolo di Bell dalla riga 6 nella @fig:ptn-bell-triangle, e ricava $B_7$ e $B_8$.
2. Quante relazioni di equivalenza ha un insieme di 5 elementi?
3. Quante delle 15 partizioni di $[4]$ hanno 1 e 4 nello stesso blocco?
:::
