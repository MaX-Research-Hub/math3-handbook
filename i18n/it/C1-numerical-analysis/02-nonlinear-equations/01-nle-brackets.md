---
title: Racchiudere una radice
source: content/C1-numerical-analysis/02-nonlinear-equations/01-nle-brackets.md
source_hash: "a8003bee"
translator: agent
reviewed_by: ""
---

Prendi $f(x) = x^3 - 2x - 5$ su $[2, 3]$. I valori $f(2) = -1$ e $f(3) = 16$ ci dicono che la radice è molto più vicina a 2 che a 3. La [[bisection-method|bisezione]] ignora questo fatto e prende il punto medio $2.5$. Questa sezione usa i valori per scegliere il punto successivo e a ogni passo mantiene un intervallo di ricerca, cioè un intervallo ai cui estremi $f$ ha segni opposti.

## Ripasso della bisezione

La bisezione dimezza l'intervallo a ogni passo, quindi per la @prop:bisection-rate il punto medio dopo $n$ dimezzamenti dista da una radice al massimo $(b - a)/2^{n + 1}$. In virgola mobile raggiunge la radice entro $\eta/\mu$, dove $\eta$ limita l'errore dell'$f$ calcolata e $\mu$ limita inferiormente $\lvert f' \rvert$ (@prop:num-bisection-rounding). La funzione Go `Bisect` si ferma quando il punto medio coincide con un estremo. Su $[2, 3]$ servono 52 punti medi e si ferma a un'unità nell'ultima cifra da $p$; vedi la prima riga dell'output qui sotto.

## La regula falsi

::: definition def:nle-regula-falsi (Regula falsi)
Sia $f$ continua su $[a, b]$ con $f(a) f(b) < 0$. La **regula falsi** prende lo zero della corda per $(a, f(a))$ e $(b, f(b))$,
$$ x = b - f(b) \frac{b - a}{f(b) - f(a)} = \frac{a f(b) - b f(a)}{f(b) - f(a)} , $$ {#eq:nle-chord}
e mette $x$ al posto dell'estremo in cui $f$ ha lo stesso segno di $f(x)$. Il metodo si ferma quando $f(x) = 0$ o quando è soddisfatto un criterio come quelli descritti più avanti.
:::

::: lean def:nle-regula-falsi
:::

Il nuovo punto appartiene a $(a, b)$, quindi l'intervallo resta un intervallo di ricerca. In Go:

```go file=examples/C1/roots/bracket.go region=regula-falsi
x := b - fb*(b-a)/(fb-fa) // the zero of the chord
fx := f(x)
```

Per $x^3 - 2x - 5$ la prima corda da $[2, 3]$ dà $x_1 = 2.0588235294117645$ e la seconda dà $x_2 = 2.0812636598450229$. Entrambi sono a sinistra di $p$ e l'estremo destro $3$ non viene mai sostituito. La @fig:nle-regula-falsi mostra le corde.

::: figure fig:nle-regula-falsi {fig=c1-nle-regula-falsi width=0.85}
Regula falsi su $x^3 - 2x - 5$ da $[2, 3]$. La funzione è convessa, quindi ogni corda parte da $(3, 16)$ e ogni punto è a sinistra della radice. La corda tratteggiata del metodo dell'Illinois parte da $(3, 8)$ e taglia l'asse in $2.0979$, a destra della radice.
:::

L'estremo fisso rende la regula falsi lineare, come mostra la prossima proposizione.

::: proposition prop:nle-regula-falsi-linear (La regula falsi è lineare) {lean="none: the proof needs the mean value theorem at each step and a limit of the error ratios, and it is long"}
Sia $f$ di classe $C^2$ su $[a, b]$ con $f'' > 0$ e $f(a) < 0 < f(b)$. Allora $f$ ha esattamente una radice $p$ in $(a, b)$. La regula falsi da $[a, b]$ mantiene l'estremo $b$, i suoi punti crescono verso $p$ e i loro errori $e_n = x_n - p$ soddisfano
$$ \frac{e_{n + 1}}{e_n} \to 1 - \frac{f'(p) (b - p)}{f(b)} \in (0, 1) . $$ {#eq:nle-falsi-rate}
:::

::: proof
Per il @thm:intermediate-value $f$ ha una radice $p$. Per $x > p$ scrivi $p = \lambda a + (1 - \lambda) x$ con $\lambda \in (0, 1)$. La convessità dà $0 \le \lambda f(a) + (1 - \lambda) f(x)$, quindi $f(x) > 0$. Allo stesso modo $f < 0$ su $[a, p)$ e $p$ è l'unica radice.

Sia $f(x_n) < 0$. La corda da $(x_n, f(x_n))$ a $(b, f(b))$ sta sopra il grafico su $(x_n, b)$, quindi nel suo zero $x_{n + 1}$ si ha $f(x_{n + 1}) < 0$. Per induzione ogni punto appartiene a $(a, p)$, l'estremo $b$ viene mantenuto e $x_{n + 1} > x_n$. La successione crescente ha un limite $L \le p$. Passando al limite per $n \to \infty$ nell'@eq:nle-chord ottieni $f(L)(b - L) = 0$, quindi $L = p$.

Per il teorema del valor medio $f(x_n) = f'(\xi_n) e_n$ con $\xi_n$ compreso tra $x_n$ e $p$. Sottraendo $p$ dall'@eq:nle-chord con $a = x_n$ si ha
$$ e_{n + 1} = e_n \Bigl( 1 - \frac{f'(\xi_n)(b - x_n)}{f(b) - f(x_n)} \Bigr) , $$
e il fattore tra parentesi tende al limite dell'@eq:nle-falsi-rate. La stretta convessità dà $f(b) = f(b) - f(p) > f'(p)(b - p) > 0$, quindi il limite appartiene a $(0, 1)$.
:::

Per $x^3 - 2x - 5$ si ha $f'(p) = 11.1614$ e $b - p = 0.9054$, quindi il tasso è $1 - 10.106/16 = 0.3684$. È meglio del tasso $\tfrac12$ della bisezione e la regula falsi ha bisogno di 33 punti invece di 52. Ma l'intervallo $[x_n, 3]$ non diventa mai più corto di $0.905$.

Un caso contrario: la regula falsi non è sempre più veloce della bisezione. Per $x^{10} - 1$ su $[0, 1.3]$ il tasso dell'@eq:nle-falsi-rate è $1 - 10 \cdot 0.3/12.79 = 0.765$ e $x_{41}$ è ancora a $1.8 \cdot 10^{-4}$ dalla radice.

## Il metodo dell'Illinois

Il rimedio è impedire all'estremo fisso di tirare verso di sé ogni corda. Il metodo dell'Illinois dimezza il valore memorizzato $f(b)$ quando l'estremo $b$ viene mantenuto per la seconda volta di seguito, e tratta l'estremo $a$ nello stesso modo:

```go file=examples/C1/roots/bracket.go region=illinois
if (fx < 0) == (fa < 0) {
    a, fa = x, fx // b is kept
    if illinois && side == 1 {
        fb /= 2 // b was kept twice: halve its value
    }
    side = 1
} else {
    b, fb = x, fx // a is kept
    if illinois && side == -1 {
        fa /= 2
    }
    side = -1
}
```

Nella @fig:nle-regula-falsi il valore dimezzato $8$ sposta il terzo punto oltre la radice, così finalmente si muove anche l'altro estremo. Il metodo mantiene un intervallo di ricerca e M. Dowell e P. Jarratt hanno dimostrato che il suo ordine è $3^{1/3} \approx 1.442$ [@dowell1971]. L'esempio Go esegue i tre metodi e stampa il numero di punti, l'ultimo punto, il tasso della regula falsi e gli errori del metodo dell'Illinois:

```text
bisection    52 2.094551481542327
regula falsi 33 2.0945514815423261 rate 0.3684
Illinois     8 2.0945514815423265
 -3.6e-02 -1.3e-02 3.3e-03 -2.5e-05 -4.6e-08 4.6e-08 -8.9e-16 0.0e+00
```

## Criteri di arresto

Un metodo può fermarsi con uno di questi tre test, e ciascuno può ingannare.

1. Il test sul passo $\lvert x_{n + 1} - x_n \rvert \le \tau$. Per un metodo lineare con tasso $C$ l'errore è circa $C/(1 - C)$ volte il passo, ed è grande quando $C$ è vicino a 1.
2. Il test sul residuo $\lvert f(x_n) \rvert \le \tau$. Dipende dalla scala di $f$: l'errore è circa $\lvert f(x_n) \rvert / \lvert f'(p) \rvert$, ed è grande se $f$ è piatta.
3. Il test sull'intervallo $b - a \le \tau$. È sicuro, poiché la radice appartiene all'intervallo, ma la regula falsi non lo supera mai.

Un buon programma usa l'intervallo quando ce l'ha, una tolleranza relativa come $\tau = 4u \lvert x \rvert + t$ e un limite sul numero di passi.

::: pitfall pit:nle-residual
Un residuo piccolo non significa un errore piccolo. Per $f(x) = (x - 1)^{10}$ ogni $x$ con $\lvert x - 1 \rvert < 0.063$ ha $\lvert f(x) \rvert < 10^{-12}$.
:::

::: check chk:nle-brackets
1. Esegui un passo della regula falsi per $x^2 - 2$ da $[1, 2]$.
2. Perché la regula falsi mantiene fisso un estremo per una funzione convessa crescente?
3. Quale dei tre test di arresto un metodo con intervallo può usare sempre e perché è sicuro?
:::
