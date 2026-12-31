---
title: Contare le tassellazioni
source: content/D11-olympiad-combinatorics/08-colouring-tiling/06-tile-counting.md
source_hash: "0d4a0991"
translator: agent
reviewed_by: ""
---

Nelle sezioni precedenti ci si è chiesto se una scacchiera possa essere ricoperta. Questa sezione si chiede quante sono le sue tassellazioni. Sia $T(m, n)$ il numero di tassellazioni a domino della scacchiera $m \times n$, con $T(m, 0) = 1$ per la scacchiera vuota.

## Due righe

Guarda il bordo sinistro di una tassellazione della scacchiera $2 \times n$, come nella @fig:tile-two-by-n. O un domino verticale copre la colonna 0, e il resto è una tassellazione di una scacchiera $2 \times (n - 1)$, oppure un domino orizzontale copre la casella $(0, 0)$. Nel secondo caso anche la casella $(0, 1)$ sopra di esso deve stare sotto un domino orizzontale, e il resto è una tassellazione di una scacchiera $2 \times (n - 2)$. Quindi
$$ T(2, n) = T(2, n - 1) + T(2, n - 2) \quad (n \ge 2), $$
con $T(2, 0) = T(2, 1) = 1$. Questi sono i numeri di [[fibonacci-number|Fibonacci]], spostati di uno: $T(2, n) = F_{n+1}$. È l'@exr:rec-domino-strip del Capitolo 6 di D1.

::: figure fig:tile-two-by-n {fig=d11-tile-two-by-n}
Tutte le tassellazioni a domino della scacchiera $2 \times n$ per $n$ da 1 a 5. Le tassellazioni ombreggiate iniziano con un domino verticale, e ce ne sono $T(2, n - 1)$. Le altre iniziano con due domino orizzontali, e ce ne sono $T(2, n - 2)$. I conteggi sono 1, 2, 3, 5 e 8.
:::

## Tre righe

La scacchiera $3 \times n$ ha $3n$ caselle, quindi $T(3, n) = 0$ per $n$ dispari. Per $n$ pari sul bordo sinistro ci sono più casi, e uno di essi lascia una scacchiera che non è un rettangolo. Contiamo quindi insieme due tipi di scacchiera. Sia $f(n) = T(3, n)$ e sia $g(n)$ il numero di tassellazioni a domino della scacchiera $3 \times n$ privata della casella in alto a sinistra $(0, 2)$.

::: proposition prop:tile-three-by-n (Tre righe)
Per $n \ge 2$, $f(n) = f(n - 2) + 2 g(n - 1)$, e per $n \ge 3$, $g(n) = f(n - 1) + g(n - 2)$, con $f(0) = 1$, $f(1) = 0$, $g(1) = 1$ e $g(2) = 0$. Quindi
$$ T(3, n) = 4 \, T(3, n - 2) - T(3, n - 4) \quad (n \ge 4), $$
e $T(3, 0), T(3, 2), T(3, 4), \dots$ sono $1, 3, 11, 41, 153, 571, 2131, \dots$
:::

::: proof
Guarda la colonna 0 della scacchiera intera, come nel primo riquadro della @fig:tile-three-by-n. Se tre domino orizzontali la coprono, coprono anche la colonna 1, e rimane una scacchiera piena di $n - 2$ colonne. Altrimenti un domino verticale copre due caselle della colonna 0, o le righe 0 e 1 oppure le righe 1 e 2. La terza casella sta sotto un domino orizzontale, e il resto è una scacchiera di $n - 1$ colonne meno una casella d'angolo, in alto o in basso. Una riflessione rispetto alla riga centrale porta l'angolo in basso in quello in alto, quindi entrambi i casi hanno $g(n - 1)$ tassellazioni. Questo dà la prima ricorrenza.

Ora considera la scacchiera privata della casella in alto a sinistra, come nel secondo riquadro della @fig:tile-three-by-n. La colonna 0 ha due caselle, nelle righe 0 e 1. O un domino verticale le copre, e rimane una scacchiera piena di $n - 1$ colonne, oppure due domino orizzontali le coprono insieme alle righe 0 e 1 della colonna 1. Allora la casella $(1, 2)$ può stare solo sotto un domino orizzontale con $(2, 2)$, e rimane una scacchiera di $n - 2$ colonne privata della casella in alto a sinistra. Questo dà la seconda ricorrenza. I valori iniziali vengono dalle scacchiere piccole: la scacchiera $3 \times 1$ meno una casella è un domino verticale, e la scacchiera $3 \times 2$ meno una casella ha 5 caselle.

La prima ricorrenza dà $2 g(n - 1) = f(n) - f(n - 2)$, e con $n - 2$ al posto di $n$ anche $2 g(n - 3) = f(n - 2) - f(n - 4)$. La seconda ricorrenza per $n - 1$ dà $2 g(n - 1) - 2 g(n - 3) = 2 f(n - 2)$. Sostituendo: $f(n) - 2 f(n - 2) + f(n - 4) = 2 f(n - 2)$, che è la ricorrenza per $T(3, n)$. I valori seguono da $f(0) = 1$ e $f(2) = 3$.
:::

::: lean prop:tile-three-by-n
:::

::: figure fig:tile-three-by-n {fig=d11-tile-three-by-n}
I casi della @prop:tile-three-by-n. Primo riquadro: i tre modi di coprire la colonna sinistra della scacchiera intera $3 \times n$, che lasciano $f(n - 2)$, $g(n - 1)$ e $g(n - 1)$ tassellazioni. Secondo riquadro: i due modi di coprire la colonna sinistra della scacchiera privata della casella in alto a sinistra, che lasciano $f(n - 1)$ e $g(n - 2)$ tassellazioni.
:::

La ricorrenza per $T(3, 2k)$ è una [[linear-recurrence|ricorrenza lineare]] in $k$ con polinomio caratteristico $x^2 - 4x + 1$, le cui radici sono $2 \pm \sqrt3$. Quindi $T(3, 2k)$ cresce come una costante per $(2 + \sqrt3)^k$, e l'@exr:tile-three-closed determina la costante. Ogni coppia di colonne aggiuntiva moltiplica il numero di tassellazioni per circa $3.73$.

## Un programma per ogni scacchiera

Con più righe i casi sul bordo sinistro si moltiplicano, e un programma può elencarli. Riempi la scacchiera una colonna alla volta, da sinistra a destra. Quando una colonna è completata, alcuni domino orizzontali sporgono nella colonna successiva. L'insieme delle righe in cui sporgono è il profilo, ed è tutto ciò di cui il resto del riempimento ha bisogno. Memorizza un profilo come un intero il cui bit $r$ vale 1 quando la riga $r$ è già coperta.

::: algorithm alg:tile-count (Tassellazioni a domino colonna per colonna)
1. Poni $\mathrm{ways}[0] = 1$ e $\mathrm{ways}[p] = 0$ per ogni altro profilo $p$
2. Per ciascuna delle $n$ colonne, comincia una nuova tabella $\mathrm{next}$ di zeri
3. Per ogni profilo $p$ con $\mathrm{ways}[p] > 0$, copri le caselle libere della colonna in ogni modo possibile con domino verticali e metà sinistre di domino orizzontali. Per ogni modo, sia $q$ l'insieme delle righe dei domino orizzontali, e aggiungi $\mathrm{ways}[p]$ a $\mathrm{next}[q]$
4. Sostituisci $\mathrm{ways}$ con $\mathrm{next}$
5. Restituisci $\mathrm{ways}[0]$, le tassellazioni in cui niente sporge oltre l'ultima colonna
:::

Il programma `examples/D11/tiling` esegue questo algoritmo. La funzione `Fill` elenca i profili $q$ che una colonna può lasciare quando il profilo $p$ entra, e il ciclo principale è

```go file=examples/D11/tiling/tiling.go region=count
ways := make([]int64, 1<<m)
ways[0] = 1
for col := 0; col < n; col++ {
    next := make([]int64, 1<<m)
    for p, w := range ways {
        if w == 0 {
            continue
        }
        for _, q := range Fill(m, p) {
            next[q] += w // fill this column from p, leaving q
        }
    }
    ways = next
}
return ways[0]
```

Ci sono $2^m$ profili, quindi il lavoro è circa $n \cdot 2^m$ volte il numero di modi per riempire una colonna. I test confrontano il programma con $T(2, n) = F_{n+1}$ per $n \le 40$ e con la @prop:tile-three-by-n per $n \le 30$. Verificano anche $T(m, n) = T(n, m)$ e la formula seguente per ogni $m \le 8$ e ogni $n \le 10$. La tabella $\mathrm{ways}$ passa da una colonna alla successiva per mezzo di un'applicazione lineare, e la matrice di questa applicazione è una matrice di trasferimento, che D2 studia.

## La formula di Kasteleyn, Temperley e Fisher

Nel 1961 P. W. Kasteleyn [@kasteleyn1961], e in modo indipendente H. N. V. Temperley e M. E. Fisher [@temperley1961], trovarono una formula chiusa per ogni scacchiera. Entrambi lavorarono sui dimeri, molecole che coprono due siti contigui di un cristallo, il nome che i fisici danno ai domino. La formula è
$$ T(m, n) = \prod_{j=1}^{\lceil m/2 \rceil} \prod_{k=1}^{\lceil n/2 \rceil} \left( 4 \cos^2 \frac{\pi j}{m + 1} + 4 \cos^2 \frac{\pi k}{n + 1} \right). $$ {#eq:tile-kasteleyn}
Ogni fattore è un numero reale e il prodotto è un intero, anche se i singoli fattori possono non esserlo. Per la scacchiera $8 \times 8$ dà $T(8, 8) = 12{,}988{,}816$ e il programma di questa sezione trova lo stesso numero. Le dimostrazioni scrivono $T(m, n)$ come un determinante, un metodo che va oltre questo capitolo. Per $m = 2$ la formula dà una forma prodotto dei numeri di Fibonacci, e l'@exr:tile-kasteleyn-two lo verifica per piccoli valori di $n$.

::: check chk:tile-counting
1. Calcola $T(2, 7)$ e $T(3, 8)$ dalle ricorrenze.
2. Elenca i profili che una colonna di altezza 3 può lasciare quando il profilo $\{1\}$ entra, cioè quando la riga centrale è già coperta.
3. Calcola l'@eq:tile-kasteleyn per $m = n = 2$.
:::
