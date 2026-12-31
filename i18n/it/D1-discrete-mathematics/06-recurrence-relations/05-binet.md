---
title: La formula di Binet e il rapporto aureo
source: content/D1-discrete-mathematics/06-recurrence-relations/05-binet.md
source_hash: "1213a52d"
translator: agent
reviewed_by: ""
---

La regola di Fibonacci $F_n = F_{n-1} + F_{n-2}$ ha come polinomio caratteristico $x^2 - x - 1$. Le sue radici, dalla formula risolutiva, sono $(1 \pm \sqrt{5})/2$. La maggiore ha un nome suo.

## Il rapporto aureo

::: definition def:golden-ratio (Rapporto aureo)
Il **rapporto aureo** è il numero $\phi = \frac{1 + \sqrt{5}}{2} \approx 1.618$. Scrivi $\psi = \frac{1 - \sqrt{5}}{2} \approx -0.618$ per l'altra radice di $x^2 - x - 1$.
:::

::: lean def:golden-ratio
:::

Le due radici di $x^2 - x - 1$ hanno somma 1 e prodotto $-1$, quindi
$$ \phi^2 = \phi + 1 , \qquad \psi^2 = \psi + 1 , \qquad \phi + \psi = 1 , \qquad \phi \psi = -1 , \qquad \phi - \psi = \sqrt{5} . $$ {#eq:rec-phi-facts}
In particolare $\psi = -1/\phi$, quindi $\lvert \psi \rvert < 1$. Il nome viene dalla geometria. Un rettangolo con lati $\phi$ e 1 ha una forma speciale. Taglia via un quadrato di lato 1. Quel che resta è un rettangolo con lati 1 e $\phi - 1 = 1/\phi$, che ha la stessa forma del primo. La @fig:rec-spiral mostra rettangoli formati da quadrati che hanno per lati i numeri di Fibonacci, le cui forme si avvicinano a questa.

::: figure fig:rec-spiral {fig=d1-golden-spiral width=0.7}
I quadrati di lato 1, 1, 2, 3, 5, 8 e 13 riempiono un rettangolo di 21 per 13. Ogni quadrato poggia su un lato lungo del rettangolo dei quadrati precedenti, e un quarto di cerchio in ogni quadrato disegna una spirale. Dopo $k$ quadrati il rettangolo ha per lati $F_k$ e $F_{k+1}$.
:::

## La formula di Binet

::: theorem thm:binet (Formula di Binet)
Per ogni $n \ge 0$,
$$ F_n = \frac{\phi^n - \psi^n}{\sqrt{5}} . $$ {#eq:rec-binet}
:::

::: proof
Le radici $\phi$ e $\psi$ di $x^2 - x - 1$ sono distinte. Per il @thm:distinct-roots-solution, $F_n = b_1 \phi^n + b_2 \psi^n$ per alcune costanti $b_1$ e $b_2$. I valori iniziali danno $b_1 + b_2 = F_0 = 0$ e $b_1 \phi + b_2 \psi = F_1 = 1$. Quindi $b_2 = -b_1$ e $b_1 (\phi - \psi) = 1$, cioè $b_1 = 1/\sqrt{5}$.
:::

::: lean thm:binet
:::

F1, Capitolo 7, dimostra la stessa formula per induzione forte (@exr:ind-binet), ma quella dimostrazione ha bisogno di conoscere già la formula. Qui la formula esce dal metodo. È una formula strana: il secondo membro ha radici quadrate di 5, eppure il suo valore è un intero per ogni $n$. Il secondo termine è piccolo, e questo dà una formula più semplice.

::: proposition prop:rec-fib-nearest (L'intero più vicino)
Per ogni $n \ge 0$, $F_n$ è l'intero più vicino a $\phi^n / \sqrt{5}$.
:::

::: proof
Dall'@eq:rec-binet, $F_n - \phi^n/\sqrt{5} = -\psi^n/\sqrt{5}$. Poiché $\lvert \psi \rvert < 1$ e $\sqrt{5} > 2$, questa differenza ha valore assoluto minore di $\frac12$.
:::

::: lean prop:rec-fib-nearest
:::

Quindi $F_n$ cresce come una potenza di $\phi$, con un fattore di circa 1.618 a ogni passo, come mostrava la @fig:rec-growth. In cifre decimali, $F_n$ ha circa $n \log_{10} \phi \approx 0.209 n$ cifre: $F_{100} = 354224848179261915075$ ne ha 21. Il quoziente tra due vicini si avvicina a $\phi$, come nella @fig:rec-ratio.

::: proposition prop:rec-fib-ratio (Quozienti tra vicini)
Per ogni $n \ge 0$, $F_{n+1} - \phi F_n = \psi^n$. Quindi per $n \ge 1$,
$$ \frac{F_{n+1}}{F_n} - \phi = \frac{\psi^n}{F_n} , $$
che è negativo per $n$ dispari, positivo per $n$ pari e in valore assoluto minore di $0.62^n$.
:::

::: proof
Dall'@eq:rec-binet, $\sqrt{5} (F_{n+1} - \phi F_n) = \phi^{n+1} - \psi^{n+1} - \phi^{n+1} + \phi \psi^n = \psi^n (\phi - \psi) = \sqrt{5} \, \psi^n$. Dividi per $F_n \ge 1$. Il segno è quello di $\psi^n$, e $\lvert \psi \rvert < 0.62$.
:::

::: lean prop:rec-fib-ratio
:::

::: figure fig:rec-ratio {fig=d1-fibonacci-ratio width=0.85}
I rapporti $F_{n+1}/F_n$ per $n$ da 1 a 12. Stanno sotto la linea tratteggiata a $\phi$ per $n$ dispari e sopra per $n$ pari. Da $n = 9$ in poi differiscono da $\phi$ per meno di 0.001.
:::

La differenza $\psi^n / F_n$ si riduce di un fattore di circa $\phi^2 \approx 2.6$ a ogni passo. Quindi i quozienti $F_{n+1}/F_n$ si avvicinano a $\phi$ quanto si vuole, e N1 direbbe che tendono a $\phi$.

## Raddoppio veloce

Come si calcola $F_n$ per un $n$ grande, diciamo $n = 10^6$? Il ciclo di F1 (@alg:fib-iter) fa $n$ addizioni. La @prop:rec-fib-nearest sembra più veloce, ma ha bisogno di $\phi$ con circa $0.209n$ cifre, mentre i numeri in virgola mobile ne hanno circa 16. Un terzo modo salta da $F_k$ a $F_{2k}$.

::: proposition prop:rec-doubling (Formule di raddoppio)
Per ogni $m \ge 1$ e $n \ge 0$, $F_{m+n} = F_m F_{n+1} + F_{m-1} F_n$. In particolare, per ogni $k \ge 0$,
$$ F_{2k} = F_k (2F_{k+1} - F_k) , \qquad F_{2k+1} = F_k^2 + F_{k+1}^2 . $$
:::

::: proof
Fissa $m \ge 1$ e usa l'induzione forte su $n$. Per $n = 0$ il secondo membro è $F_m \cdot 1 + F_{m-1} \cdot 0 = F_m$, e per $n = 1$ è $F_m + F_{m-1} = F_{m+1}$. Se la formula vale per $n$ e per $n + 1$, somma le due uguaglianze: i membri di sinistra danno $F_{m+n} + F_{m+n+1} = F_{m+n+2}$, e quelli di destra danno $F_m F_{n+3} + F_{m-1} F_{n+2}$. Questa è la formula per $n + 2$.

Per $m = n = k \ge 1$, la formula dà $F_{2k} = F_k F_{k+1} + F_{k-1} F_k = F_k (F_{k+1} + F_{k-1})$, e $F_{k-1} = F_{k+1} - F_k$. Per $m = k + 1$ e $n = k$, dà $F_{2k+1} = F_{k+1}^2 + F_k^2$. Entrambe valgono anche per $k = 0$, poiché $F_0 = 0$ e $F_1 = 1$.
:::

::: lean prop:rec-doubling
:::

Le formule di raddoppio portano la coppia $(F_k, F_{k+1})$ a $(F_{2k}, F_{2k+1})$, e poi una sola addizione dà $(F_{2k+1}, F_{2k+2})$. Scrivi $n$ in base 2 e leggi i suoi bit da sinistra. Se $k$ è il numero formato dai bit letti fin qui, il bit successivo $\beta$ trasforma $k$ in $2k + \beta$.

::: algorithm alg:fast-doubling (Raddoppio veloce)
1. dato $n \in \mathbb{N}$ con i bit $\beta_{\ell-1} \dots \beta_1 \beta_0$ in base 2
2. poni $(a, b) = (0, 1)$
3. per $i$ da $\ell - 1$ a 0
4. | poni $(c, d) = \bigl( a(2b - a), \; a^2 + b^2 \bigr)$
5. | se $\beta_i = 1$ poni $(a, b) = (d, c + d)$, altrimenti poni $(a, b) = (c, d)$
6. restituisci $a$
:::

::: lean alg:fast-doubling
:::

Prima di ogni giro, $(a, b) = (F_k, F_{k+1})$, dove $k$ è il numero formato dai bit letti fin qui; all'inizio $k = 0$. Per la @prop:rec-doubling il giro pone $(a, b) = (F_{2k+\beta_i}, F_{2k+\beta_i+1})$, e questo è l'invariante per il successivo $k$. Dopo l'ultimo giro $k = n$. Il ciclo si ripete $\ell \approx \log_2 n$ volte, con poche moltiplicazioni ogni volta. In Go, con i numeri interi grandi del pacchetto `math/big`:

```go file=examples/D1/fibonacci/fibonacci.go region=doubling
a, b := big.NewInt(0), big.NewInt(1) // a = F_k and b = F_{k+1}, for k = 0
for i := bits.Len(uint(n)) - 1; i >= 0; i-- {
    t := new(big.Int).Lsh(b, 1)
    t.Sub(t, a)
    c := new(big.Int).Mul(a, t) // F_{2k} = F_k (2 F_{k+1} - F_k)
    d := new(big.Int).Mul(a, a)
    d.Add(d, new(big.Int).Mul(b, b)) // F_{2k+1} = F_k^2 + F_{k+1}^2
    if n>>i&1 == 1 {
        c.Add(c, d) // F_{2k+2} = F_{2k} + F_{2k+1}
        c, d = d, c // now k becomes 2k + 1
    }
    a, b = c, d // k is now 2k or 2k + 1: the bits of n read so far
}
return a
```

I test di `examples/D1/fibonacci` confrontano il raddoppio veloce con il ciclo per $n \le 2000$ e controllano l'identità di Cassini per $n \le 300$. Calcolano anche $\phi^n/\sqrt{5}$ in `float64` e lo arrotondano, come nella @prop:rec-fib-nearest, e trovano il primo $n$ in cui il risultato è sbagliato. L'esempio nel pacchetto stampa $F_{100}$ e il numero di bit di $F_{300}$, poi quel $n$ con il vero $F_n$ e il valore arrotondato, e infine un periodo spiegato nell'@exr:rec-pisano:

```text
354224848179261915075 208
76 3416454622906707 3416454622906706
60
```

Quindi la formula in virgola mobile sbaglia per la prima volta a $n = 76$, dove $F_{76}$ ha 16 cifre. Un `float64` contiene 53 bit, circa 16 cifre decimali, e il piccolo errore nel valore memorizzato di $\phi$ cresce con la potenza. La formula è esatta, ma il calcolatore non la calcola in modo esatto.

::: check chk:rec-binet
1. Usa l'@eq:rec-phi-facts per calcolare $\phi^3$ e $\phi^4$ nella forma $a + b\phi$ con interi $a$ e $b$.
2. Usa la @prop:rec-fib-nearest e $\phi^{10} \approx 122.99$ per trovare $F_{10}$.
3. Calcola $F_{10}$, $F_{11}$, $F_{20}$ e $F_{21}$ a partire da $F_5 = 5$ e $F_6 = 8$ con le formule di raddoppio.
:::
