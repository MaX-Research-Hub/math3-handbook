---
title: I criteri del rapporto e della radice
source: content/N1-calculus/04-series/04-series-ratio-root.md
source_hash: "930614ce"
translator: agent
reviewed_by: ""
---

La serie geometrica è il modello di una serie convergente: ogni termine è una frazione fissa $r$ del precedente. Molte serie si comportano così solo alla lunga. Prendi $a_n = n/2^n$. I suoi termini sono $\tfrac12, \tfrac24, \tfrac38, \tfrac4{16}, \tfrac5{32}, \dots$, e il rapporto tra termini consecutivi è
$$ \frac{a_{n+1}}{a_n} = \frac{n + 1}{2^{n+1}} \cdot \frac{2^n}{n} = \frac{n + 1}{2n} , $$
cioè $1$, $0.75$, $0.667$, $0.625$, $0.6$ per $n = 1, \dots, 5$ e tende a $\tfrac12$. Da $n = 2$ in poi il rapporto è al massimo $\tfrac34$, quindi ogni termine è al massimo $\tfrac34$ del precedente e i termini stanno sotto quelli di una serie geometrica di ragione $\tfrac34$. Quindi la serie converge. Il criterio del rapporto trasforma questo ragionamento in una regola generale.

::: theorem thm:ratio-test (Criterio del rapporto)
Sia $a_n > 0$ per ogni $n$ e sia $\dfrac{a_{n+1}}{a_n} \to q$, dove $q$ è un numero reale o $\infty$.

1. Se $q < 1$, la serie $\sum a_n$ converge.
2. Se $q > 1$ o $q = \infty$, la serie $\sum a_n$ diverge.
3. Se $q = 1$, il criterio non decide.
:::

::: proof
1. Scegliamo un numero $r$ con $q < r < 1$, per esempio $r = (q + 1)/2$. Poiché i rapporti tendono a $q$, esiste un $N$ tale che $a_{n+1}/a_n < r$ per ogni $n \ge N$. Allora $a_{N+1} < r a_N$, $a_{N+2} < r^2 a_N$ e per induzione $a_{N+k} < r^k a_N$ per $k \ge 1$. La serie $\sum_k a_N r^k$ è geometrica con $0 < r < 1$, quindi converge, e il @thm:comparison-test insieme alla @prop:ser-tail mostra che $\sum a_n$ converge.
2. Se $q > 1$, esiste un $N$ tale che $a_{n+1}/a_n > 1$ per $n \ge N$. Allora $a_n \ge a_N > 0$ per ogni $n \ge N$, quindi i termini non tendono a 0 e la serie diverge per la @prop:ser-terms-to-zero. Il caso $q = \infty$ è analogo.
3. Per $a_n = 1/n$ e per $a_n = 1/n^2$ i rapporti $n/(n + 1)$ e $n^2/(n + 1)^2$ tendono entrambi a 1. La prima serie diverge e la seconda converge.
:::

::: lean thm:ratio-test
:::

La @fig:ser-ratio-cases mostra i tre casi. Il criterio dà il meglio di sé quando i termini contengono fattoriali o potenze $c^n$, perché allora nel rapporto si semplifica quasi tutto.

::: figure fig:ser-ratio-cases {fig=n1-ratio-test-cases width=1}
I rapporti $a_{n+1}/a_n$ rispetto al livello 1 (retta tratteggiata). (a) $a_n = n/2^n$: i rapporti tendono a $\tfrac12$ e la serie converge. (b) $a_n = 1/n$ e $a_n = 1/n^2$: entrambi i rapporti tendono a 1 da sotto, eppure la prima serie diverge e la seconda converge. (c) $a_n = 2^n/n^2$: i rapporti tendono a 2 e i termini crescono.
:::

::: example ex:ser-ratio (Fattoriali e potenze)
1. Per $a_n = \frac{2^n}{n!}$, $\frac{a_{n+1}}{a_n} = \frac{2}{n + 1} \to 0$, quindi $\sum \frac{2^n}{n!}$ converge. Lo stesso vale per $\sum \frac{c^n}{n!}$ con qualsiasi $c > 0$. In particolare $c^n/n! \to 0$ per la @prop:ser-terms-to-zero: il fattoriale cresce più in fretta di qualsiasi potenza $c^n$.
2. Per $a_n = \frac{n!}{n^n}$,
$$ \frac{a_{n+1}}{a_n} = \frac{(n + 1)!}{(n + 1)^{n+1}} \cdot \frac{n^n}{n!} = \frac{n^n}{(n + 1)^n} = \frac{1}{(1 + 1/n)^n} . $$
Per la @prop:e-limit-exists il denominatore tende al numero $e \approx 2.718$, quindi il rapporto tende a $1/e < 1$ e $\sum \frac{n!}{n^n}$ converge.
3. Per $a_n = \frac{n^{10}}{3^n}$ il rapporto è $\tfrac13 (1 + \tfrac1n)^{10} \to \tfrac13$. La potenza $n^{10}$ non conta: $\sum n^{10}/3^n$ converge.
:::

::: example ex:ser-ratio-fails (Dove il criterio del rapporto tace)
Per ogni serie $p$, $\frac{a_{n+1}}{a_n} = \bigl(\frac{n}{n + 1}\bigr)^p \to 1$. Quindi il criterio del rapporto non distingue $\sum 1/n$ da $\sum 1/n^2$. Per termini che sono funzioni razionali di $n$, come $\frac{n + 1}{n^3 - 2}$, il rapporto tende sempre a 1 e il criterio di confronto asintotico con una serie $p$ (@prop:ser-limit-comparison) è lo strumento adatto.
:::

## Il criterio della radice

Il secondo criterio confronta direttamente la grandezza di $a_n$ con $r^n$, tramite la radice $n$-esima.

::: proposition prop:ser-root-test (Criterio della radice)
Sia $a_n \ge 0$ per ogni $n$ e sia $\sqrt[n]{a_n} \to q$. Se $q < 1$, la serie $\sum a_n$ converge. Se $q > 1$, diverge. Se $q = 1$, il criterio non decide.
:::

::: proof
Se $q < 1$, scegliamo $r$ con $q < r < 1$. Per $n \ge N$ si ha $\sqrt[n]{a_n} < r$, quindi $a_n < r^n$ e la serie converge per confronto con la serie geometrica. Se $q > 1$, allora $\sqrt[n]{a_n} > 1$ e quindi $a_n > 1$ per $n \ge N$, e i termini non tendono a 0. Per $q = 1$ le serie $p$ danno di nuovo entrambi i risultati: $\sqrt[n]{n} \to 1$ (@exr:ser-nth-root-n), quindi le radici di $1/n$ e di $1/n^2$ tendono entrambe a 1.
:::

::: example ex:ser-root (Potenze $n$-esime)
Per $a_n = \bigl(\frac{n}{2n + 1}\bigr)^n$ la radice è $\frac{n}{2n + 1} \to \tfrac12$, quindi la serie converge. Per $a_n = \bigl(1 - \frac1n\bigr)^{n^2}$ la radice è $(1 - \frac1n)^n$, che tende a $1/e$ (Capitolo 16), quindi anche questa serie converge.
:::

Il criterio della radice decide in tutti i casi in cui decide il criterio del rapporto, e anche in qualche caso in più (@exr:ser-root-stronger). Il criterio del rapporto è spesso più facile da applicare.

## Somme con un errore garantito

Un criterio dice se una serie converge. Per calcolare la somma bisogna anche sapere quanto può allontanarsi da essa una somma parziale. Lo dice la dimostrazione del criterio del rapporto. Supponiamo che $a_{k+1} \le q\,a_k$ per ogni $k \ge m$, con $0 < q < 1$. Per $n \ge m$, la coda dopo $n$ soddisfa
$$ 0 \le L - s_n = a_{n+1} + a_{n+2} + \dots \le a_{n+1}(1 + q + q^2 + \cdots) = \frac{a_{n+1}}{1 - q} . $$ {#eq:ser-ratio-tail}
Quindi si aggiungono termini finché la stima $a_{n+1}/(1 - q)$ scende sotto la tolleranza voluta.

::: algorithm alg:series-sum (Somma con stima del rapporto)
1. dati: termini $a_k > 0$, un numero $q < 1$ e un indice $m$ con $a_{k+1} \le q\,a_k$ per ogni $k \ge m$, e una tolleranza $\tau > 0$
2. poni $s = 0$
3. per $n = 1, 2, 3, \dots$
4. | aggiungi $a_n$ a $s$
5. | se $n \ge m$ e $a_{n+1}/(1 - q) \le \tau$, restituisci $s$ e la stima $a_{n+1}/(1 - q)$
:::

Il ciclo si ferma, perché i termini tendono a 0. Per l'@eq:ser-ratio-tail la somma $L$ soddisfa $s \le L \le s + \tau$. La funzione Go `RatioSum` è questo algoritmo.

```go file=examples/N1/series/series.go region=ratio
for n = 1; ; n++ {
    s += a(n)
    if n < m {
        continue
    }
    if bound = a(n+1) / (1 - q); bound <= tol {
        return s, bound, n
    }
}
```

::: example ex:ser-e-digits (Calcolo di $e$)
Nel Capitolo 16 mostriamo che $e = \sum_{k=0}^\infty \frac{1}{k!}$. Scrivi i termini come $a_k = 1/(k - 1)!$ per $k \ge 1$. Allora $a_{k+1}/a_k = 1/k \le \tfrac12$ per $k \ge 2$, quindi $q = \tfrac12$ e $m = 2$. La funzione restituisce questi valori:

| tolleranza | $n$ | somma parziale $s$ | stima $a_{n+1}/(1 - q)$ | errore reale $e - s$ |
|---|---|---|---|---|
| $10^{-2}$ | 6 | 2.716666666667 | $2.8 \times 10^{-3}$ | $1.6 \times 10^{-3}$ |
| $10^{-4}$ | 8 | 2.718253968254 | $5.0 \times 10^{-5}$ | $2.8 \times 10^{-5}$ |
| $10^{-6}$ | 10 | 2.718281525573 | $5.5 \times 10^{-7}$ | $3.0 \times 10^{-7}$ |
| $10^{-10}$ | 14 | 2.718281828447 | $2.3 \times 10^{-11}$ | $1.2 \times 10^{-11}$ |

Quattordici termini danno dieci decimali esatti. L'errore reale è circa la metà della stima, perché i rapporti $1/k$ sono molto minori di $q = \tfrac12$ per $k$ grandi. Un $q$ più piccolo, valido a partire da un $m$ più grande, dà una stima più stretta.
:::

::: pitfall pit:ser-ratio-below-one
Il criterio del rapporto richiede che il limite $q$ sia minore di 1, non solo che ogni rapporto lo sia. Per $a_n = 1/n$ ogni rapporto $n/(n + 1)$ è minore di 1, ma i rapporti si avvicinano a 1 quanto vuoi e la serie diverge. Il ragionamento richiede un $r < 1$ fisso che stia sopra i rapporti da un certo indice in poi.
:::

::: check chk:ser-ratio-root
1. Applica il criterio del rapporto a $\sum \frac{n^2}{2^n}$, $\sum \frac{3^n}{n!}$ e $\sum \frac{n!}{2^n}$.
2. Applica il criterio della radice a $\sum \bigl(\frac{2n}{3n + 1}\bigr)^n$.
3. Per $\sum \frac{1}{2^n}$ con $q = \tfrac12$ e $m = 1$, dopo quanti termini l'@alg:series-sum si ferma con $\tau = 10^{-3}$?
:::
