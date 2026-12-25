---
title: Iterazione di punto fisso
source: content/N1-calculus/13-numerical/03-num-fixed-point.md
source_hash: "8df51220"
translator: agent
reviewed_by: ""
---

L'equazione $x^3 + x - 1 = 0$ ha una radice reale $p \approx 0.6823$. Scritta come $x(1 + x^2) = 1$, l'equazione dice che la radice è un punto fisso di $g(x) = 1/(1 + x^2)$ nel senso della @def:int-fixed-point. Il metodo più semplice per $x = g(x)$ rimette in ingresso ogni uscita: $x_{n+1} = g(x_n)$. Partendo da $x_0 = 0$ si ottiene la tabella seguente.

| $n$ | $x_n$ | $x_n - p$ |
| --- | --- | --- |
| 0 | $0$ | $-6.8 \cdot 10^{-1}$ |
| 1 | $1$ | $3.2 \cdot 10^{-1}$ |
| 4 | $0.6097560976$ | $-7.3 \cdot 10^{-2}$ |
| 10 | $0.6775383809$ | $-4.8 \cdot 10^{-3}$ |
| 30 | $0.6823272534$ | $-5.5 \cdot 10^{-7}$ |

Gli errori cambiano segno, e ogni errore è circa $0.64$ volte quello precedente. La stessa radice è un punto fisso di $h(x) = 1 - x^3$, ma l'iterazione di $h$ partendo da $x_0 = 0.5$ dà $0.875$, $0.330$, $0.964$, $0.104$, e dopo otto passi salta tra valori vicini a $0$ e a $1$. La differenza è la pendenza vicino a $p$: $g'(p) \approx -0.635$, mentre $h'(p) = -3p^2 \approx -1.397$.

Il diagramma a ragnatela della @fig:num-cobweb spiega il perché. Dal punto $(x_n, x_n)$ della diagonale vai in verticale fino al grafico, in $(x_n, g(x_n))$, poi in orizzontale di nuovo fino alla diagonale, in $(x_{n+1}, x_{n+1})$. Se il grafico è meno ripido della diagonale vicino al punto fisso, il percorso si avvicina ad esso; se è più ripido, il percorso si allontana.

::: figure fig:num-cobweb {fig=n1-cobweb width=0.85}
Diagrammi a ragnatela. (a) La funzione $g(x) = 1/(1 + x^2)$ partendo da $x_0 = 0$: la pendenza di $g$ vicino al punto fisso $p$ è compresa tra $-1$ e $0$, e il percorso a spirale converge. (b) La funzione $g(x) = (x^2 + 2)/3$ ha i punti fissi 1 e 2, con $g'(1) = 2/3$ e $g'(2) = 4/3$. Da $1.7$ il percorso è una scala discendente verso 1; da $2.1$ sale allontanandosi da 2.
:::

::: definition def:contraction (Contrazione)
Sia $I$ un intervallo. Una funzione $g : I \to I$ è una **contrazione** se esiste una costante $L$ con $0 \le L < 1$ tale che
$$ \lvert g(x) - g(y) \rvert \le L \lvert x - y \rvert \qquad \text{per ogni } x, y \in I . $$ {#eq:num-contraction}
Il numero $L$ è una costante di contrazione di $g$.
:::

Entrambe le condizioni sono necessarie. La funzione $x + 1/x$ su $[1, \infty)$ riduce tutte le distanze, ma per fattori che tendono a 1, e non ha punti fissi.

::: example ex:num-contraction (Una contrazione)
Prendi $g(x) = 1/(1 + x^2)$ su $I = [\tfrac12, 1]$. Decresce da $g(\tfrac12) = 0.8$ a $g(1) = 0.5$, quindi $g(I) \subseteq I$. Il valore massimo di $\lvert g'(x) \rvert = 2x/(1 + x^2)^2$ su $I$ è $3\sqrt 3/8 \approx 0.6495$, in $x = 1/\sqrt 3$. Per la @prop:num-derivative-contraction qui sotto, $g$ è una contrazione su $I$ con $L = 0.65$.
:::

::: theorem thm:contraction-fixed-point (Teorema delle contrazioni su un intervallo)
Sia $I$ un intervallo chiuso e $g : I \to I$ una contrazione con costante $L$. Allora:

1. $g$ ha esattamente un punto fisso $p$ in $I$;
2. per ogni $x_0 \in I$ la successione $x_{n+1} = g(x_n)$ converge a $p$;
3. la stima a priori $\lvert x_n - p \rvert \le \dfrac{L^n}{1 - L} \lvert x_1 - x_0 \rvert$ vale per ogni $n$;
4. la stima a posteriori $\lvert x_n - p \rvert \le \dfrac{L}{1 - L} \lvert x_n - x_{n-1} \rvert$ vale per ogni $n \ge 1$.
:::

::: proof
Per $n \ge 1$, l'@eq:num-contraction dà $\lvert x_{n+1} - x_n \rvert = \lvert g(x_n) - g(x_{n-1}) \rvert \le L \lvert x_n - x_{n-1} \rvert$, e per induzione $\lvert x_{n+1} - x_n \rvert \le L^n \lvert x_1 - x_0 \rvert$. Per la @prop:cpl-geometric-steps con $C = \lvert x_1 - x_0 \rvert$ e $r = L$, la successione ha un limite $p$, e $\lvert x_n - p \rvert \le L^n \lvert x_1 - x_0 \rvert / (1 - L)$. Questo è il punto 3.

L'intervallo $I$ è chiuso, quindi gli eventuali estremi di $I$ limitano tutti gli $x_n$, e per la @prop:limit-preserves-le si ha $p \in I$. Una contrazione è continua: dato $\varepsilon > 0$, prendiamo $\delta = \varepsilon$. Quindi per il @cor:cont-sequential si ha $g(x_n) \to g(p)$. Ma $g(x_n) = x_{n+1} \to p$, e un limite è unico, quindi $g(p) = p$. Questo dimostra il punto 2 e l'esistenza nel punto 1. Se $q \in I$ fosse un secondo punto fisso, allora $\lvert p - q \rvert = \lvert g(p) - g(q) \rvert \le L \lvert p - q \rvert$, e $L < 1$ impone $p = q$.

Per il punto 4, $\lvert x_n - p \rvert = \lvert g(x_{n-1}) - g(p) \rvert \le L \lvert x_{n-1} - p \rvert \le L \lvert x_{n-1} - x_n \rvert + L \lvert x_n - p \rvert$. Portiamo l'ultimo termine a sinistra e dividiamo per $1 - L$.
:::

::: lean thm:contraction-fixed-point
:::

La stima a priori dice, prima di fare i conti, quanti passi bastano. La stima a posteriori usa l'ultimo passo, quindi è una regola di arresto. Per $g(x) = 1/(1 + x^2)$ su $[\tfrac12, 1]$ partendo da $x_0 = \tfrac12$ si ha $\lvert x_1 - x_0 \rvert = 0.3$, e la stima a priori con $L = 0.65$ è minore di $10^{-6}$ per $n \ge 32$. La stima a posteriori scende sotto $10^{-6}$ per $n = 31$, e l'errore vero è minore di $10^{-6}$ da $n = 27$ in poi.

La costante $L$ si può ricavare dal teorema di Lagrange.

::: proposition prop:num-derivative-contraction (Una stima sulla derivata dà una contrazione)
Sia $g$ continua su un intervallo $I$ e derivabile nei punti interni di $I$, dove vale $\lvert g'(x) \rvert \le L$. Allora $\lvert g(x) - g(y) \rvert \le L \lvert x - y \rvert$ per ogni $x, y \in I$. Se inoltre $L < 1$ e $g(I) \subseteq I$, allora $g$ è una contrazione su $I$.
:::

::: proof
Per $x < y$ in $I$, il @thm:mean-value fornisce un $\xi \in (x, y)$ tale che $g(y) - g(x) = g'(\xi)(y - x)$, quindi $\lvert g(y) - g(x) \rvert \le L (y - x)$.
:::

Vicino a un punto fisso, basta la pendenza nel punto fisso stesso.

::: corollary cor:num-local-fixed-point (Punti fissi attrattivi)
Sia $g$ derivabile su un intervallo aperto attorno a un punto fisso $p$, con $g'$ continua in $p$ e $\lvert g'(p) \rvert < 1$. Allora esiste un $r > 0$ tale che per ogni $x_0 \in [p - r, p + r]$ l'iterazione $x_{n+1} = g(x_n)$ resta in questo intervallo e converge a $p$. Se $g'(p) \ne 0$, la convergenza è lineare e $(x_{n+1} - p)/(x_n - p) \to g'(p)$ quando $x_n \ne p$ per ogni $n$.
:::

::: proof
Poniamo $L = (1 + \lvert g'(p) \rvert)/2 < 1$. Per la continuità di $g'$ in $p$ esiste un $r > 0$ tale che $\lvert g'(x) \rvert \le L$ per $\lvert x - p \rvert \le r$. Su $I = [p - r, p + r]$, la @prop:num-derivative-contraction dà $\lvert g(x) - p \rvert = \lvert g(x) - g(p) \rvert \le L \lvert x - p \rvert \le r$, quindi $g(I) \subseteq I$ e $g$ è una contrazione su $I$. Il @thm:contraction-fixed-point dà la convergenza. Per il rapporto, il teorema di Lagrange dà $x_{n+1} - p = g(x_n) - g(p) = g'(\xi_n)(x_n - p)$ con $\xi_n$ compreso tra $x_n$ e $p$. Poiché $\xi_n \to p$, la continuità di $g'$ dà $g'(\xi_n) \to g'(p)$.
:::

Nella tabella i rapporti degli errori tendono a $g'(p) \approx -0.635$. Se $\lvert g'(p) \rvert > 1$, per il teorema di Lagrange si ha $\lvert x_{n+1} - p \rvert > \lvert x_n - p \rvert$ per $x_n \ne p$ vicino a $p$, e $p$ respinge l'iterazione. È il caso di $h(x) = 1 - x^3$, e del punto fisso 2 nella @fig:num-cobweb.

::: algorithm alg:fixed-point (Iterazione di punto fisso)
1. dati $g$, una costante di contrazione $L$ di $g$ su un intervallo chiuso $I$, un valore iniziale $x \in I$, una tolleranza $\tau > 0$ e un limite di passi $N$
2. per $n = 1, 2, \ldots, N$
3. | poni $y = g(x)$ e $B = L \lvert y - x \rvert / (1 - L)$
4. | poni $x = y$
5. | se $B \le \tau$ restituisci $x$ e $B$
6. segnala che è stato raggiunto il limite $N$
:::

Per il punto 4 del @thm:contraction-fixed-point, il valore $x$ restituito dista dal punto fisso al massimo $B \le \tau$, a parte gli arrotondamenti. Nella versione in Go è il chiamante a garantire le ipotesi su $g$ e su $L$.

```go file=examples/N1/fixedpoint/fixedpoint.go region=iterate
x = x0
for n = 1; n <= maxSteps; n++ {
    next := g(x)
    bound = L / (1 - L) * math.Abs(next-x) // |next - p| <= bound
    x = next
    if bound <= tol {
        return x, bound, n, nil
    }
}
```

Per $g(x) = 1/(1 + x^2)$, $L = 0.65$, $x_0 = 1$ e tolleranza $10^{-6}$, il test dell'esempio stampa questo risultato e il numero di passi previsto a priori.

```text
x = 0.6823279450 dopo 32 passi, |x - p| <= 6.7e-07
passi a priori: 33
```

L'errore vero è $1.4 \cdot 10^{-7}$.

::: pitfall pit:num-fixed-point-form (La forma dell'equazione conta)
Una stessa equazione ammette molte forme a punto fisso: per $x^3 + x - 1 = 0$ la forma $x = 1/(1 + x^2)$ funziona mentre $x = 1 - x^3$ fallisce. Prima di iterare, trova un intervallo che $g$ manda in sé stesso, e su quell'intervallo stima $\lvert g' \rvert$. Con $L$ vicino a 1, passi piccoli non significano errore piccolo: il fattore $L/(1 - L)$ nella stima a posteriori è grande.
:::

::: check chk:num-fixed-point
1. Dimostra che $g(x) = \cos x$ manda $[0, 1]$ in sé stesso e lì è una contrazione. Dai una costante $L$.
2. Per una contrazione con $L = 0.9$ e $\lvert x_1 - x_0 \rvert = 1$, quanti passi richiede la stima a priori per raggiungere $10^{-6}$?
3. Trova i punti fissi di $g(x) = x^2$. Quale di essi attrae l'iterazione e quale la respinge?
:::
