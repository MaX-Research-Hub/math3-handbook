---
title: I numeri in un computer
source: content/C1-numerical-analysis/01-floating-point/01-flp-numbers.md
source_hash: "02ad87de"
translator: agent
reviewed_by: ""
---

In Go, dopo `a, b := 0.1, 0.2`, la riga `fmt.Println(a+b == 0.3, a+b)` stampa `false 0.30000000000000004`. Lo sviluppo binario $0.000110011001100\ldots$ di $0.1$ non termina, quindi il computer memorizza un numero vicino. I valori memorizzati sono
$$ \begin{aligned} \operatorname{fl}(0.1) &= 0.1000000000000000055511151231257827021181583404541015625 , \\ \operatorname{fl}(0.2) &= 0.200000000000000011102230246251565404236316680908203125 , \end{aligned} $$
entrambi leggermente troppo grandi. La somma esatta di questi due valori sta tra due numeri memorizzati, e il computer tiene quello superiore, $0.3000000000000000444\ldots$, mentre il $0.3$ memorizzato è quello inferiore, $0.2999999999999999888\ldots$. Questa sezione descrive i numeri memorizzati, e la successiva dimostra quanto possono essere lontani dai numeri reali che sostituiscono.

## Sistemi in virgola mobile

N1 ha descritto i numeri di `float64` (@def:num-float). Gli altri formati differiscono solo per quattro parametri, quindi definiamoli tutti insieme.

::: definition def:flp-system (Sistema in virgola mobile)
Siano $\beta \ge 2$ e $p \ge 1$ interi, e siano $e_{\min} < e_{\max}$ interi. Il sistema in virgola mobile $F(\beta, p, e_{\min}, e_{\max})$ è l'insieme dei numeri reali
$$ x = \pm (d_0 . d_1 d_2 \ldots d_{p - 1})_\beta \cdot \beta^{e} = \pm \Bigl( d_0 + \frac{d_1}{\beta} + \dots + \frac{d_{p - 1}}{\beta^{p - 1}} \Bigr) \beta^{e} , $$ {#eq:flp-system}
con cifre $d_i \in \{0, 1, \dots, \beta - 1\}$ e un esponente $e_{\min} \le e \le e_{\max}$. Il numero è normale se $d_0 \ne 0$. È subnormale se $d_0 = 0$ e $e = e_{\min}$. Il numero $0$ appartiene al sistema. L'intero $\beta$ è la base e $p$ è la precisione.
:::

::: lean def:flp-system
:::

Un numero normale $x$ soddisfa $\beta^{e} \le \lvert x \rvert < \beta^{e + 1}$. Scrivi $x = \pm M \beta^{e - p + 1}$ con l'intero $M = (d_0 d_1 \ldots d_{p - 1})_\beta$; allora $\beta^{p - 1} \le M < \beta^{p}$ se $x$ è normale e $0 < M < \beta^{p - 1}$ se è subnormale. In base 2 la prima cifra di un numero normale è 1 e non viene memorizzata.

::: example ex:flp-toy (Un sistema giocattolo)
Prendi $F(2, 3, -1, 2)$, il sistema della @fig:flp-opening. I numeri normali positivi $(1.d_1 d_2)_2 \cdot 2^{e}$ sono $1/2, 5/8, 3/4, 7/8$ per $e = -1$, poi $1, 5/4, 3/2, 7/4$, poi $2, 5/2, 3, 7/2$, e $4, 5, 6, 7$ per $e = 2$. I numeri subnormali $(0.d_1 d_2)_2 \cdot 2^{-1}$ sono $1/8, 1/4, 3/8$.
:::

::: example ex:flp-ieee (I formati IEEE in precisione singola e doppia)
Lo standard IEEE 754 [@ieee2019] fissa i formati usati da quasi tutti i computer. Entrambi hanno base 2.

| Formato | $p$ | $e_{\min}$ | $e_{\max}$ | numero massimo | normale minimo | subnormale minimo |
| --- | --- | --- | --- | --- | --- | --- |
| singola, `float32` | 24 | $-126$ | $127$ | $3.40 \cdot 10^{38}$ | $1.18 \cdot 10^{-38}$ | $1.40 \cdot 10^{-45}$ |
| doppia, `float64` | 53 | $-1022$ | $1023$ | $1.80 \cdot 10^{308}$ | $2.23 \cdot 10^{-308}$ | $4.94 \cdot 10^{-324}$ |

Il secondo formato è la **doppia precisione** IEEE, detta anche binary64, memorizzato in 64 bit: uno per il segno, 11 per l'esponente e 52 per $d_1, \dots, d_{52}$. È il tipo `float64` di Go e di N1, ed è il formato di questo libro a meno che una sezione non dica altrimenti. Il suo numero normale minimo è $2^{-1022}$ e il suo numero subnormale minimo è $2^{-1074}$.
:::

Un caso contrario: $0.1$ non appartiene a nessun sistema in base 2. Ogni elemento di un sistema di questo tipo è $M \cdot 2^{k}$ con $M$ e $k$ interi, mentre $1/10$ ha il fattore $5$ al denominatore. In base 10, come in alcune calcolatrici, $0.1$ è un numero in virgola mobile, ma $1/3$ non lo è.

## La distanza tra un numero e il successivo

In ogni intervallo $[\beta^{e}, \beta^{e + 1})$ i numeri del sistema sono equispaziati con passo $\beta^{e - p + 1}$, e il passo viene moltiplicato per $\beta$ da un intervallo al successivo.

::: definition def:flp-ulp (Unità nell'ultima cifra)
Sia $x$ un numero reale con $\lvert x \rvert \ge \beta^{e_{\min}}$, e sia $e$ l'intero tale che $\beta^{e} \le \lvert x \rvert < \beta^{e + 1}$. L'**unità nell'ultima cifra** di $x$ è $\operatorname{ulp}(x) = \beta^{e - p + 1}$. Per $\lvert x \rvert < \beta^{e_{\min}}$ è $\operatorname{ulp}(x) = \beta^{e_{\min} - p + 1}$.
:::

::: lean def:flp-ulp
:::

Quindi $\operatorname{ulp}(x)$ è la distanza tra due numeri vicini del sistema, intorno a $x$. In doppia precisione $\operatorname{ulp}(1) = 2^{-52}$ e $\operatorname{ulp}(10^{16}) = 2$; sopra $2^{53}$ la distanza supera 1, e $2^{53} + 1$ non viene memorizzato. Per un $x$ normale, $\beta^{-p} \lvert x \rvert < \operatorname{ulp}(x) \le \beta^{1 - p} \lvert x \rvert$: la spaziatura relativa è la stessa vicino a $10^{-300}$ che vicino a $10^{300}$, ed è questa la ragione del nome virgola mobile. La @fig:flp-spacing mostra i gradini formati da queste distanze.

::: figure fig:flp-spacing {fig=c1-flp-spacing width=0.95}
La distanza $\operatorname{ulp}(x)$ tra numeri vicini in doppia precisione. (a) Per $x$ da $1/4$ a $16$, in potenze di 2: la distanza è costante su ogni $[2^{e}, 2^{e + 1})$ e raddoppia a ogni potenza di 2. (b) L'intero intervallo, in potenze di 10: sopra $2^{-1022}$ la distanza è circa $2.2 \cdot 10^{-16} x$; al di sotto la distanza è $2^{-1074}$ (in colore).
:::

::: definition def:flp-unit-roundoff (Unità di arrotondamento)
La precisione di macchina di $F(\beta, p, e_{\min}, e_{\max})$ è $\varepsilon_{\mathrm{mach}} = \operatorname{ulp}(1) = \beta^{1 - p}$. L'**unità di arrotondamento** è
$$ u = \frac{1}{2} \beta^{1 - p} = \frac{\varepsilon_{\mathrm{mach}}}{2} . $$ {#eq:flp-u}
:::

::: lean def:flp-unit-roundoff
:::

Questo coincide con la [[machine-epsilon|precisione di macchina]] di A2 (@def:nla-machine-epsilon). In doppia precisione $u = 2^{-53} \approx 1.11 \cdot 10^{-16}$, e in precisione singola $u = 2^{-24} \approx 5.96 \cdot 10^{-8}$. Un formato conserva circa $-\log_{10} u$ cifre decimali: 16 in doppia precisione e 7 in precisione singola. In Go, `math.Nextafter(x, y)` è il primo numero dopo `x` in direzione di `y`, e da qui si ricava la distanza:

```go file=examples/C1/floating/floating.go region=ulp
x = math.Abs(x)
if math.IsInf(x, 0) || math.IsNaN(x) {
    return math.NaN()
}
if x == math.MaxFloat64 { // no larger number: use the gap below
    return x - math.Nextafter(x, 0)
}
return math.Nextafter(x, math.Inf(1)) - x
```

Le chiamate `Ulp(1)`, `Ulp(1e16)` e `Ulp(0)` stampano

```text
2.220446049250313e-16 2 5e-324
```

e l'ultimo valore è $2^{-1074}$, il numero subnormale minimo.

## Numeri subnormali, overflow e valori speciali

Un **numero subnormale** è un elemento non nullo dell'@eq:flp-system con $d_0 = 0$ e $e = e_{\min}$. I numeri subnormali riempiono lo spazio tra $0$ e $\beta^{e_{\min}}$ con spaziatura $\beta^{e_{\min} - p + 1}$; in doppia precisione sono $k \cdot 2^{-1074}$ per $k = 1, \dots, 2^{52} - 1$. Grazie a loro, $x - y = 0$ vale solo se $x = y$ (@exr:flp-exact). Hanno meno cifre significative, quindi nel loro intervallo vale solo il limite $2^{-1075}$ sull'errore assoluto.

Lo standard ha anche valori speciali [@overton2001, Capitoli 4 e 7]. Un risultato superiore al numero massimo va in overflow e diventa $\pm\infty$, e $1/0 = +\infty$. Un risultato non definito, come $0/0$ o $\sqrt{-1}$, dà NaN, «not a number». Il numero $0$ ha un segno, quindi $1/(-0) = -\infty$. Un NaN è diverso da tutto, compreso se stesso, quindi `x != x` è vero esattamente quando `x` è NaN. Un calcolo lungo può continuare dopo un'eccezione e controllare il risultato alla fine.

::: pitfall pit:flp-go-constants
In Go un'espressione costante viene calcolata esattamente e arrotondata solo quando viene memorizzata. Quindi `fmt.Println(0.1+0.2 == 0.3)` stampa `true`, mentre il test con variabili dà `false`. Nei test sul codice in virgola mobile usa le variabili.
:::

::: pitfall pit:flp-decimal-print
Un numero stampato è una stringa decimale, non il numero memorizzato. Go stampa la stringa più breve che viene riletta come lo stesso numero, quindi `0.1` viene stampato come `0.1`. Non concludere dalle cifre stampate che un numero è esatto.
:::

::: check chk:flp-numbers
1. Elenca i numeri positivi di $F(2, 2, -1, 1)$, normali e subnormali.
2. Calcola $\operatorname{ulp}(x)$ in doppia precisione per $x = 3$, $x = 1000$ e $x = 2^{-1030}$.
3. Qual è il più piccolo intero positivo che la precisione singola non può memorizzare?
:::
