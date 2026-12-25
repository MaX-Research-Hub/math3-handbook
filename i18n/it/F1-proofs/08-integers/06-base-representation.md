---
title: Rappresentazione in base b
source: content/F1-proofs/08-integers/06-base-representation.md
source_hash: "1e54e547"
translator: agent
reviewed_by: ""
---

Quando scrivi 2026, intendi due migliaia, nessun centinaio, due decine e sei unità:
$$ 2026 = 2 \cdot 10^3 + 0 \cdot 10^2 + 2 \cdot 10 + 6 . $$
Ogni cifra è uno tra $0, 1, \dots, 9$, e la sua posizione indica quale potenza di 10 conta. Nulla in questa idea richiede il numero 10. Un computer usa potenze di 2 e solo le cifre 0 e 1; un orologio usa 60 per i minuti e i secondi. Questa sezione dimostra che ogni base $b \geq 2$ funziona, e che le cifre sono uniche, con l'algoritmo della divisione.

## Cifre in base b

::: definition def:base-representation (Rappresentazione in base b)
Sia $b \geq 2$ un intero, e sia $n \geq 1$. Una **rappresentazione in base** $b$ di $n$ è un'equazione
$$ n = d_k b^k + d_{k-1} b^{k-1} + \dots + d_1 b + d_0 $$
con interi $d_i$, le cifre, tali che $0 \leq d_i < b$ per ogni $i$ e $d_k \neq 0$. Scriviamo $n = (d_k d_{k-1} \dots d_0)_b$.
:::

La condizione $d_k \neq 0$ esclude gli zeri iniziali, che renderebbero le cifre non uniche. In base 10 omettiamo l'indice e scriviamo 2026. In base 2 le cifre sono 0 e 1, i bit. La @fig:base-two-blocks mostra 13 in base 2: con blocchi da 8, 4, 2 e 1, usa quelli da 8, da 4 e da 1, quindi $13 = (1101)_2$.

::: figure fig:base-two-blocks {fig=f1-base-two-blocks width=0.6}
Tredici in base 2. I blocchi hanno $2^3 = 8$, $2^2 = 4$, 2 e 1 quadratini; il blocco tratteggiato non è usato. Le cifre, da sinistra, sono 1, 1, 0 e 1, quindi $13 = 1 \cdot 8 + 1 \cdot 4 + 0 \cdot 2 + 1 \cdot 1 = (1101)_2$.
:::

Come si trovano le cifre? Guarda l'ultima. Tutti i termini della somma tranne $d_0$ sono multipli di $b$:
$$ n = (d_k b^{k-1} + \dots + d_1) \, b + d_0 , \qquad 0 \leq d_0 < b . $$
Questa è una divisione di $n$ per $b$, quindi per il @thm:division-algorithm l'ultima cifra $d_0$ è il resto $n \bmod b$, e il quoziente è il numero $(d_k \dots d_1)_b$ senza l'ultima cifra. Dividi di nuovo il quoziente per $b$ per ottenere $d_1$, e così via, finché il quoziente è 0.

::: example ex:div-to-base (Cambiare la base)
1. 13 in base 2: $13 = 6 \cdot 2 + 1$, $6 = 3 \cdot 2 + 0$, $3 = 1 \cdot 2 + 1$, $1 = 0 \cdot 2 + 1$. I resti, dall'ultimo al primo, danno $13 = (1101)_2$.
2. 100 in base 3: $100 = 33 \cdot 3 + 1$, $33 = 11 \cdot 3 + 0$, $11 = 3 \cdot 3 + 2$, $3 = 1 \cdot 3 + 0$, $1 = 0 \cdot 3 + 1$. Quindi $100 = (10201)_3$. Verifica: $81 + 0 + 18 + 0 + 1 = 100$.
3. 255 in base 16, con le cifre $0, \dots, 9, A, \dots, F$ per i numeri da 0 a 15: $255 = 15 \cdot 16 + 15$, quindi $255 = (FF)_{16}$.
4. 1000 in base 7: $1000 = 142 \cdot 7 + 6$, $142 = 20 \cdot 7 + 2$, $20 = 2 \cdot 7 + 6$, $2 = 0 \cdot 7 + 2$. Quindi $1000 = (2626)_7$.
:::

::: algorithm alg:to-base (Cifre in base b)
1. dati $n \in \mathbb{N}$ e una base $b \geq 2$
2. poni $d_0 = n \bmod b$, sostituisci $n$ con il quoziente di $n$ nella divisione per $b$, e poni $i = 0$
3. finché $n \neq 0$
4. | poni $i = i + 1$ e $d_i = n \bmod b$, e sostituisci $n$ con il quoziente di $n$ nella divisione per $b$
5. restituisci le cifre $d_i, d_{i-1}, \dots, d_0$
:::

La funzione Go `ToBase` segue l'algoritmo. Raccoglie le cifre da destra e le inverte alla fine.

```go file=examples/F1/base/base.go region=to-base
digits := []uint64{n % b}
for n >= b {
    n /= b
    digits = append(digits, n%b) // the next digit, from the right
}
// reverse, so that the most significant digit comes first
for i, j := 0, len(digits)-1; i < j; i, j = i+1, j-1 {
    digits[i], digits[j] = digits[j], digits[i]
}
return digits
```

La strada inversa, dalle cifre al numero, è la regola di Horner. Leggi le cifre da sinistra. Parti da 0 e per ogni cifra moltiplica per $b$ e aggiungi la cifra. Per $(1101)_2$ questo dà $0 \to 1 \to 3 \to 6 \to 13$. La regola usa $k$ moltiplicazioni per $k + 1$ cifre, e nessuna potenza di $b$.

```go file=examples/F1/base/base.go region=from-base
var n uint64
for _, d := range digits {
    n = n*b + d // shift one place left, then add the digit
}
return n
```

## Esistenza e unicità

Il Capitolo 7 ha dimostrato che ogni $n \geq 1$ è una somma di potenze distinte di 2 (@ex:ind-powers-of-two). Questa è l'esistenza della rappresentazione in base 2. Ecco il teorema completo, per ogni base.

::: proposition prop:base-representation-unique (Unicità della rappresentazione in base)
Sia $b \geq 2$. Ogni intero $n \geq 1$ ha esattamente una rappresentazione in base $b$.
:::

::: proof
Usiamo l'induzione forte su $n$ (@thm:strong-induction), a partire da $n = 1$. Sia $P(n)$ l'enunciato che $n$ ha esattamente una rappresentazione in base $b$.

Sia $n \geq 1$, e supponiamo $P(m)$ per ogni $m$ con $1 \leq m < n$. Dividiamo: $n = qb + r$ con $0 \leq r < b$. Poiché $b \geq 2$, si ha $0 \leq q \leq n/2 < n$.

Esistenza. Se $q = 0$, allora $n = r$ con $1 \leq r < b$, e $n = (r)_b$ è una rappresentazione con una cifra. Se $q \geq 1$, allora per l'ipotesi induttiva $q = (e_j \dots e_0)_b$, e
$$ n = qb + r = e_j b^{j+1} + \dots + e_0 b + r , $$
che è una rappresentazione $n = (e_j \dots e_0 r)_b$, poiché $0 \leq r < b$ e $e_j \neq 0$.

Unicità. Sia $n = (d_k \dots d_0)_b$ una qualsiasi rappresentazione. Come abbiamo visto sopra il teorema, $n = (d_k b^{k-1} + \dots + d_1) b + d_0$ con $0 \leq d_0 < b$, quindi per l'unicità nel @thm:division-algorithm, $d_0 = r$, e $d_k b^{k-1} + \dots + d_1 = q$. Se $k = 0$, allora $q = 0$. Se $k \geq 1$, allora $q = (d_k \dots d_1)_b$ è una rappresentazione di $q$, quindi $q \geq 1$. Per l'ipotesi induttiva $q$ ha una sola rappresentazione, quindi le cifre $d_k, \dots, d_1$ sono determinate da $q$. In entrambi i casi tutte le cifre sono determinate da $n$, quindi $n$ ha una sola rappresentazione.
:::

::: lean prop:base-representation-unique
:::

La dimostrazione non ha un caso base separato. Per $n = 1$, o qualsiasi $n < b$, l'ipotesi induttiva non viene usata: il quoziente è 0, e il ragionamento funziona direttamente.

Una conseguenza è una stima del numero di cifre. Il numero $n$ ha $k + 1$ cifre in base $b$ esattamente quando $b^k \leq n < b^{k+1}$. Il numero massimo con $k + 1$ cifre è $(b - 1)(b^k + \dots + b + 1) = b^{k+1} - 1$ per la somma geometrica (@prop:finite-geometric-sum), e il minimo è $(10 \dots 0)_b = b^k$. Quindi un numero con 30 cifre decimali ha circa $30 / \log_{10} 2 \approx 100$ cifre binarie. L'algoritmo di Euclide su numeri con $k$ cifre esegue al massimo circa $2 \log_2 10 \cdot k < 7k$ divisioni per la @prop:div-euclid-halving: il suo costo cresce con il numero di cifre, non con la grandezza dei numeri.

::: example ex:div-parity-last-digit (Leggere la divisibilità dalle cifre)
In base 10, $n = 10 m + d_0$ dove $m$ è il numero senza la sua ultima cifra. Poiché $2 \mid 10$ e $5 \mid 10$, il numero $n$ è divisibile per 2 se e solo se lo è $d_0$, per la @prop:divides-rules, punto 3; lo stesso vale per 5 e per 10. In base 2, l'ultima cifra è $n \bmod 2$, quindi $n$ è pari esattamente quando il suo ultimo bit è 0. Il Capitolo 9 trova i criteri per 3, 9 e 11 con le congruenze.
:::

::: pitfall pit:div-digit-order
Le divisioni ripetute dell'@alg:to-base producono le cifre da destra: il primo resto è l'ultima cifra. Scriverle nell'ordine in cui appaiono dà le cifre al contrario, e $13$ diventerebbe $(1011)_2 = 11$. Controlla inoltre che ogni cifra sia minore di $b$: «$(132)_3$» non è una rappresentazione in base 3, poiché 3 non è una cifra in base 3.
:::

::: check chk:div-bases
1. Scrivi 45 in base 2 e in base 5.
2. Converti $(2101)_3$ e $(777)_8$ in base 10 con la regola di Horner.
3. Quante cifre ha $2^{20}$ in base 2? In base 4?
:::
