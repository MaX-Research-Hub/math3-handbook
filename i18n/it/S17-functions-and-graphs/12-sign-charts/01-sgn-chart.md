---
title: Il segno di un prodotto
source: content/S17-functions-and-graphs/12-sign-charts/01-sgn-chart.md
source_hash: "1b2b81bf"
translator: agent
reviewed_by: ""
---

Il numero $(-3) \cdot (-5) \cdot 7 \cdot (-2)$ è positivo o negativo? Non dobbiamo moltiplicare per saperlo. Tre dei quattro fattori sono negativi. Ogni coppia di fattori negativi dà un prodotto positivo, quindi resta un fattore negativo e il prodotto è negativo. In questa sezione usiamo questa regola per espressioni con $x$. Un fattore di primo grado cambia segno in un solo punto. Quindi un prodotto di fattori di primo grado mantiene il suo segno tra questi punti, e una breve tabella mostra il segno ovunque.

## Prodotti e quozienti

Ogni numero reale è positivo, negativo oppure 0: questo è il suo segno. Il segno di 0 è 0.

::: proposition prop:sgn-product (Il segno di un prodotto)
Siano $a_1, a_2, \ldots, a_n$ numeri diversi da 0, e sia $m$ il numero di quelli negativi. Allora il prodotto $a_1a_2\cdots a_n$ è positivo se $m$ è pari, e negativo se $m$ è dispari.
:::

::: proof
Per la @prop:abs-cases, $a_i = \lvert a_i \rvert$ se $a_i > 0$, e $a_i = -\lvert a_i \rvert$ se $a_i < 0$. Quindi
$$ a_1a_2\cdots a_n = (-1)^m \, \lvert a_1 \rvert \, \lvert a_2 \rvert \cdots \lvert a_n \rvert. $$
I numeri $\lvert a_i \rvert$ sono positivi, quindi il loro prodotto è positivo. Il numero $(-1)^m$ vale 1 se $m$ è pari e $-1$ se $m$ è dispari. Quindi il prodotto ha il segno di $(-1)^m$.
:::

Se uno dei fattori è 0, il prodotto è 0. Se nessun fattore è 0, il prodotto non è 0. È la legge di annullamento del prodotto di S15 (@thm:zp-zero-product). Un quoziente segue la stessa regola di un prodotto.

::: proposition prop:sgn-quotient (Il segno di un quoziente)
Siano $a$ e $b$ numeri con $b \ne 0$. Allora $\frac{a}{b}$ e $ab$ hanno lo stesso segno. In particolare, $\frac{a}{b} > 0$ esattamente quando $ab > 0$, e $\frac{a}{b} < 0$ esattamente quando $ab < 0$.
:::

::: proof
Poiché $b \ne 0$, il numero $b^2$ è positivo, e
$$ \frac{a}{b} = \frac{ab}{b^2}. $$
Dividere per un numero positivo non cambia l'ordine (@prop:ine-moves). Quindi $ab > 0$ dà $\frac{ab}{b^2} > 0$, e $ab < 0$ dà $\frac{ab}{b^2} < 0$. Se $ab = 0$, allora $\frac{a}{b} = 0$.
:::

Quindi, per il segno di un quoziente, contiamo insieme i fattori negativi nel numeratore e nel denominatore. Per esempio, $\frac{(-2)(-7)}{(-3) \cdot 5}$ ha tre fattori negativi, quindi è negativo.

## Fattori di primo grado

::: lemma lem:sgn-linear (Il segno di un fattore di primo grado)
Siano $a \ne 0$ e $b$ numeri, e sia $r = -\frac{b}{a}$. Allora $ax + b = a(x - r)$. Per $x > r$ il numero $ax + b$ ha il segno di $a$. Per $x < r$ ha il segno opposto, e in $x = r$ vale 0.
:::

::: proof
Si ha $a(x - r) = ax + a \cdot \frac{b}{a} = ax + b$. Se $x > r$, allora $x - r > 0$, quindi $a(x - r)$ ha il segno di $a$ per la @prop:sgn-product. Se $x < r$, allora $x - r < 0$, e il prodotto ha il segno opposto. Se $x = r$, allora $x - r = 0$.
:::

Per esempio, $2x - 6 = 2(x - 3)$ è negativo per $x < 3$ e positivo per $x > 3$. Invece $6 - 2x = -2(x - 3)$ è positivo per $x < 3$ e negativo per $x > 3$, poiché il suo coefficiente $-2$ è negativo. La @fig:sgn-factors mostra le due rette.

::: figure fig:sgn-factors {fig=s17-sgn-factors width=0.8}
Le rette $y = 2x - 6$ e $y = 6 - 2x$. Entrambe intersecano l'asse $x$ in 3. La prima sta sotto l'asse a sinistra di 3 e sopra a destra. La seconda fa il contrario.
:::

## Segno costante tra le radici

Il teorema seguente è la base dell'intero capitolo. Le radici possono anche ripetersi.

::: theorem thm:sgn-constant (Un prodotto mantiene il suo segno tra le radici)
Sia
$$ f(x) = c(x - r_1)(x - r_2)\cdots(x - r_n), $$
dove $c \ne 0$ e $r_1 \le r_2 \le \cdots \le r_n$. Poniamo $r_0 = -\infty$ e $r_{n+1} = \infty$. Allora per ogni $k$ da 0 a $n$, in ogni punto dell'intervallo $(r_k, r_{k+1})$, il numero $f(x)$ ha il segno di $(-1)^{n-k}c$. In particolare, $f(x)$ ha il segno di $c$ su $(r_n, \infty)$.
:::

::: proof
Sia $x$ un numero in $(r_k, r_{k+1})$, quindi $r_k < x < r_{k+1}$. Per $i \le k$ si ha $r_i \le r_k < x$, quindi $x - r_i > 0$. Per $i \ge k + 1$ si ha $x < r_{k+1} \le r_i$, quindi $x - r_i < 0$. Quindi esattamente $n - k$ tra i fattori $x - r_1, \ldots, x - r_n$ sono negativi, e nessuno è 0. Per la @prop:sgn-product, il loro prodotto ha il segno di $(-1)^{n-k}$. Allora $f(x)$, che è questo prodotto moltiplicato per $c$, ha il segno di $(-1)^{n-k}c$. Per $k = n$ l'esponente è 0, e il segno è quello di $c$.
:::

Se due radici sono uguali, diciamo $r_k = r_{k+1}$, allora l'intervallo $(r_k, r_{k+1})$ è vuoto, e il teorema non ne dice nulla. La Sezione 2 esamina queste radici ripetute.

::: corollary cor:sgn-alternate (I segni si alternano alle radici semplici)
Se le radici del @thm:sgn-constant sono tutte diverse, $r_1 < r_2 < \cdots < r_n$, allora $f$ ha il segno di $c$ su $(r_n, \infty)$ e il suo segno cambia a ogni radice.
:::

::: proof
Passando dall'intervallo $(r_k, r_{k+1})$ all'intervallo $(r_{k-1}, r_k)$ alla sua sinistra, l'esponente $n - k$ aumenta di 1. Quindi il segno di $(-1)^{n-k}c$ cambia.
:::

Quindi, per conoscere il segno di un prodotto di fattori di primo grado, non servono punti di prova. Il segno su ogni intervallo si trova contando i fattori.

## Schema dei segni

::: definition def:sgn-chart (Schema dei segni)
Sia data un'espressione che è un prodotto o un quoziente di fattori di cui conosciamo i segni. Uno **schema dei segni** dell'espressione è una tabella. La sua prima riga elenca, in ordine crescente, i punti in cui un fattore vale 0, e gli intervalli aperti tra questi punti. Ogni riga successiva dà il segno di un fattore su ogni intervallo e in ogni punto. L'ultima riga dà il segno dell'espressione intera.
:::

In un punto in cui un fattore di un denominatore vale 0, nell'ultima riga si scrive «indefinito», poiché l'espressione non ha valore in quel punto. Per risolvere una disequazione, leggiamo lo schema: le soluzioni di $f(x) > 0$ sono gli intervalli con $+$ nell'ultima riga, e le soluzioni di $f(x) \ge 0$ comprendono anche i punti con 0.

::: example ex:sgn-chart-cubic (Lo schema dell'inizio del capitolo)
Risolvi $(x + 2)(x - 1)(x - 3) > 0$ e $(x + 2)(x - 1)(x - 3) \le 0$.

I fattori valgono 0 in $-2$, 1 e 3. Per il @lem:sgn-linear, ogni fattore è negativo a sinistra del suo zero e positivo a destra. La @fig:sgn-chart mostra lo schema. L'ultima riga ha i segni $-$, $+$, $-$, $+$ da sinistra a destra, come dice il @cor:sgn-alternate. Quindi l'insieme delle soluzioni della prima disequazione è
$$ (-2, 1) \cup (3, \infty). $$
La seconda disequazione richiede $-$ oppure 0, quindi il suo insieme delle soluzioni è $(-\infty, -2] \cup [1, 3]$. Le radici vi appartengono, poiché $\le$ ammette il valore 0.
:::

::: figure fig:sgn-chart {fig=s17-sgn-chart width=0.85}
Lo schema dei segni di $(x + 2)(x - 1)(x - 3)$. Le linee tratteggiate sono negli zeri $-2$, 1 e 3. Ogni riga dà il segno di un fattore. Nell'ultima riga, ogni intervallo ha $+$ o $-$, e ogni zero ha 0.
:::

::: example ex:sgn-chart-constant (Una costante negativa)
Risolvi $-2x(x + 1)(x - 4) \ge 0$.

Gli zeri sono $-1$, 0 e 4, e la costante è $c = -2$. Ecco lo schema.

| | $(-\infty, -1)$ | $-1$ | $(-1, 0)$ | $0$ | $(0, 4)$ | $4$ | $(4, \infty)$ |
|---|---|---|---|---|---|---|---|
| $-2$ | $-$ | $-$ | $-$ | $-$ | $-$ | $-$ | $-$ |
| $x$ | $-$ | $-$ | $-$ | $0$ | $+$ | $+$ | $+$ |
| $x + 1$ | $-$ | $0$ | $+$ | $+$ | $+$ | $+$ | $+$ |
| $x - 4$ | $-$ | $-$ | $-$ | $-$ | $-$ | $0$ | $+$ |
| prodotto | $+$ | $0$ | $-$ | $0$ | $+$ | $0$ | $-$ |

Su $(4, \infty)$ il segno è quello di $c$, cioè $-$, e andando verso sinistra i segni si alternano. L'insieme delle soluzioni è $(-\infty, -1] \cup [0, 4]$. Come verifica, in $x = 1$ il valore è $-2 \cdot 1 \cdot 2 \cdot (-3) = 12 > 0$.
:::

::: example ex:sgn-chart-sum (Controesempio: una somma non è un prodotto)
Sia $g(x) = x(x - 2) + 1$. Uno schema con i fattori $x$ e $x - 2$ dà il segno di $x(x - 2)$: è negativo su $(0, 2)$. Ma non dice nulla su $g$, poiché $g$ è una somma e non un prodotto. Infatti $g(1) = -1 + 1 = 0$, e
$$ g(x) = x^2 - 2x + 1 = (x - 1)^2 \ge 0 $$
per ogni $x$. Prima di costruire uno schema, dobbiamo scrivere l'espressione intera come un unico prodotto o un unico quoziente.
:::

::: pitfall pit:sgn-reversed-factor (Un fattore della forma $r - x$)
Nello schema di $(3 - x)(x + 2)$, un errore comune è scrivere $-$ a sinistra di 3 e $+$ a destra di 3 nella riga di $3 - x$, come per $x - 3$. Invece $3 - x$ è positivo per $x < 3$ e negativo per $x > 3$, come nella @fig:sgn-factors. Usa il @lem:sgn-linear con $a = -1$. Oppure scrivi $3 - x = -(x - 3)$ e porta il segno meno nella costante: $(3 - x)(x + 2) = -(x - 3)(x + 2)$. Allora il segno su $(3, \infty)$ è quello di $-1$.
:::

::: check chk:sgn-chart
1. Senza fare alcun calcolo, trova il segno di $\frac{(-2)^3 \cdot 5 \cdot (-4)}{-7}$.
2. Costruisci uno schema dei segni di $(x + 3)(x - 2)(x - 5)$ e risolvi $(x + 3)(x - 2)(x - 5) < 0$.
3. Risolvi $x(5 - x) \ge 0$.
:::
