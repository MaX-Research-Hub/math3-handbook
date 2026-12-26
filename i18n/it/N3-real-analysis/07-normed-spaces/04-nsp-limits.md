---
title: Limiti, integrali e derivate
source: content/N3-real-analysis/07-normed-spaces/04-nsp-limits.md
source_hash: "f290a8e1"
translator: agent
reviewed_by: ""
---

N1 ha dimostrato che per le funzioni continue si può passare al limite uniforme sotto l'integrale (@thm:uniform-limit-integral) e che si può scambiare limite e derivata quando le derivate convergono uniformemente (@thm:uniform-limit-derivative). Questa sezione riformula entrambi i fatti nel linguaggio degli spazi normati ed estende il primo alle funzioni Riemann-integrabili. Dimostriamo inoltre il teorema di Dini su ogni spazio metrico compatto.

## Integrali

Un limite uniforme di funzioni integrabili è integrabile, e l'integrale è continuo rispetto alla norma del sup.

::: proposition prop:nsp-integral-limit (Integrali di limiti uniformi)
Siano $f_n$ Riemann-integrabili su $[a, b]$ e sia $f_n \to f$ uniformemente su $[a, b]$. Allora $f$ è Riemann-integrabile e
$$ \left| \int_a^b f_n - \int_a^b f \right| \le (b - a) \, \lVert f_n - f \rVert_\infty . $$
:::

::: proof
Sia $\delta_n = \lVert f_n - f \rVert_\infty$. La funzione $f$ è limitata, poiché $|f| \le |f_n| + \delta_n$. Sia $P$ una partizione di $[a, b]$. Su ogni intervallo di $P$, l'estremo superiore di $f$ è al più l'estremo superiore di $f_n$ più $\delta_n$, e l'estremo inferiore di $f$ è almeno l'estremo inferiore di $f_n$ meno $\delta_n$. La somma delle lunghezze degli intervalli è $b - a$, quindi
$$ U(f, P) - L(f, P) \le U(f_n, P) - L(f_n, P) + 2 (b - a) \delta_n . $$
Sia $\varepsilon > 0$. Scegliamo $n$ tale che $2(b - a)\delta_n < \varepsilon/2$ e poi usiamo il @thm:riemann-criterion per scegliere $P$ con $U(f_n, P) - L(f_n, P) < \varepsilon/2$. Allora $U(f, P) - L(f, P) < \varepsilon$, e il @thm:riemann-criterion mostra che $f$ è integrabile. La differenza $f_n - f$ è integrabile e assume valori in $[-\delta_n, \delta_n]$, quindi per il @thm:integral-properties il suo integrale appartiene a $[-(b - a)\delta_n, (b - a)\delta_n]$.
:::

Le funzioni Riemann-integrabili formano quindi un sottospazio chiuso $R[a, b]$ dello spazio di Banach $B([a, b])$, e $R[a, b]$ è uno spazio di Banach con la norma del sup. L'integrale $I(f) = \int_a^b f$ è un'applicazione lineare su di esso con $|I(f)| \le (b - a) \lVert f \rVert_\infty$. Per la @prop:nsp-norm-metric, $|I(f) - I(g)| \le (b - a) \lVert f - g \rVert_\infty$, quindi $I$ è un'applicazione lipschitziana. La @sec:nsp-operators studia le applicazioni lineari con una limitazione di questa forma.

Per i limiti puntuali tutto questo non vale. Sia $f_n(x) = n^2 x (1 - x)^n$ su $[0, 1]$. Per ogni $x$ i valori tendono a $0$, ma
$$ \int_0^1 f_n = \frac{n^2}{(n + 1)(n + 2)} \to 1 . $$
I grafici sono gobbe vicino a $0$. Il picco è in $x = 1/(n + 1)$, con altezza $n \big( n/(n + 1) \big)^{n+1}$, che cresce come $n/e$. Quindi $\lVert f_n \rVert_\infty \to \infty$ e la convergenza non è uniforme.

## Derivate

La convergenza uniforme di $f_n$ non dice nulla sulle derivate. Le funzioni $\sin(nx)/n$ tendono a $0$ uniformemente, mentre le loro derivate $\cos(nx)$ nella maggior parte dei punti non convergono. La norma del sup non vede la derivata, mentre la norma $\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ dell'@ex:nsp-normed-spaces la vede.

::: proposition prop:nsp-derivative-limit (Lo spazio $C^1[a, b]$ è completo)
Lo spazio $C^1[a, b]$ con la norma $\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ è uno spazio di Banach. Con la norma del sup al posto di questa norma non è completo.
:::

::: proof
Sia $(f_n)$ una successione di Cauchy rispetto a $\lVert \cdot \rVert_{C^1}$. I numeri $\lVert f_n - f_m \rVert_\infty$ e $\lVert f_n' - f_m' \rVert_\infty$ sono al più $\lVert f_n - f_m \rVert_{C^1}$. Quindi $(f_n)$ e $(f_n')$ sono successioni di Cauchy dello spazio di Banach $C[a, b]$, con limiti $f$ e $g$ rispettivamente. Per il @thm:uniform-limit-derivative, $f$ è derivabile con $f' = g$, e $g$ è continua. Quindi $f \in C^1[a, b]$ e
$$ \lVert f_n - f \rVert_{C^1} = \lVert f_n - f \rVert_\infty + \lVert f_n' - g \rVert_\infty \to 0 . $$
Per la seconda affermazione, sia $f_n(x) = \sqrt{x^2 + 1/n}$ su $[-1, 1]$. Ogni $f_n$ appartiene a $C^1[-1, 1]$ e
$$ 0 \le f_n(x) - |x| = \frac{1/n}{\sqrt{x^2 + 1/n} + |x|} \le \frac{1}{\sqrt n} . $$
Quindi $f_n \to |x|$ in $C[-1, 1]$ e $(f_n)$ è una successione di Cauchy rispetto alla norma del sup. Il suo limite non è derivabile in $0$. Se $(f_n)$ avesse un limite $h$ in $C^1[-1, 1]$ rispetto alla norma del sup, allora sarebbe $h = |x|$, una contraddizione.
:::

## Teorema di Dini

Una successione monotona di funzioni continue con limite continuo converge uniformemente su un insieme compatto. N1 ha dimostrato questo risultato su $[a, b]$ con il teorema di Bolzano-Weierstrass (@prop:fs-dini). Con i ricoprimenti aperti la dimostrazione funziona su ogni spazio metrico compatto e diventa più breve.

::: proposition prop:nsp-dini (Teorema di Dini)
Sia $K$ uno spazio metrico compatto e siano $f_n, f \colon K \to \mathbb{R}$ continue. Se $f_n(x) \le f_{n+1}(x)$ per ogni $n$ e ogni $x$, e $f_n \to f$ puntualmente, allora $f_n \to f$ uniformemente su $K$. Lo stesso vale quando $f_n(x) \ge f_{n+1}(x)$ per ogni $n$ e ogni $x$.
:::

::: proof
Sia $g_n = f - f_n$. Ogni $g_n$ è continua, $g_n \ge g_{n+1} \ge 0$ e $g_n(x) \to 0$ per ogni $x$. Sia $\varepsilon > 0$ e sia $U_n = \{ x \in K : g_n(x) < \varepsilon \}$. Ogni $U_n$ è aperto, come controimmagine di un insieme aperto tramite un'applicazione continua. Poiché $g_{n+1} \le g_n$, si ha $U_n \subseteq U_{n+1}$. Ogni $x$ appartiene a qualche $U_n$, poiché $g_n(x) \to 0$. Quindi gli insiemi $U_n$ formano un ricoprimento aperto di $K$ e un numero finito di essi ricopre $K$. Questi insiemi sono crescenti, quindi il più grande di essi, $U_N$, è tutto $K$. Per $n \ge N$ e per ogni $x$ si ottiene $0 \le g_n(x) \le g_N(x) < \varepsilon$. Per una successione decrescente $f_n$, applichiamo il risultato a $-f_n$.
:::

::: lean prop:nsp-dini
:::

Tutte e quattro le ipotesi servono. Su $[0, 1)$, che non è compatto, le funzioni $x^n$ decrescono verso il limite continuo $0$ e la convergenza non è uniforme. Su $[0, 1]$ decrescono verso un limite che non è continuo. L'@exr:nsp-dini-fails chiede esempi senza la condizione di monotonia.

::: example ex:nsp-dini-exp (Una successione crescente)
Sia $f_n(x) = (1 + x/n)^n$ su $[0, 1]$. N1 mostra che $f_n(x) \to e^x$ in ogni $x$. La successione cresce in $n$, per la disuguaglianza tra media aritmetica e media geometrica, applicata agli $n + 1$ numeri $1, 1 + x/n, \dots, 1 + x/n$:
$$ \Big( 1 + \frac{x}{n} \Big)^n \le \Big( \frac{1 + n(1 + x/n)}{n + 1} \Big)^{n+1} = \Big( 1 + \frac{x}{n + 1} \Big)^{n+1} . $$
Per il teorema di Dini, $f_n \to e^x$ uniformemente su $[0, 1]$. La @fig:nsp-dini mostra $f_1$, $f_2$, $f_4$ e $f_8$. L'errore $e^x - f_n(x)$ cresce con $x$, e il suo massimo $e - (1 + 1/n)^n$ è circa $0.718$, $0.468$, $0.277$ e $0.152$ per questi valori di $n$.
:::

::: figure fig:nsp-dini {fig=n3-nsp-dini width=0.6}
Le funzioni $(1 + x/n)^n$ per $n = 1, 2, 4, 8$ crescono verso $e^x$, la curva spessa, su $[0, 1]$. Sono tutte continue, quindi il teorema di Dini garantisce la convergenza uniforme. La distanza maggiore è in $x = 1$.
:::

## Una norma del sup certificata

Per verificare una stima uniforme al computer dobbiamo stimare $\lVert f \rVert_\infty$ per una data $f$ su $[a, b]$, per esempio $f = f_n - f$. I valori di $f$ in un numero finito di punti danno una stima dal basso. Non danno una stima dall'alto, poiché $f$ potrebbe avere un picco alto e sottile tra due punti. Una costante di Lipschitz $L$ per $f$ esclude questi picchi. Siano $x < y$ due punti consecutivi di una griglia con $|f(x)| = u$ e $|f(y)| = v$. Ogni $t$ compreso tra essi soddisfa $|f(t)| \le u + L(t - x)$ e $|f(t)| \le v + L(y - t)$. La media delle due stime dà
$$ |f(t)| \le \frac{u + v + L(y - x)}{2} \qquad (x \le t \le y) . $$

::: algorithm alg:nsp-certified-sup (Una stima certificata di una norma del sup)
1. data una funzione $f$ su $[a, b]$ con costante di Lipschitz $L$, e un numero $n \ge 1$ di celle
2. Poni $h = (b - a)/n$ e $x_i = a + ih$ per $i = 0, \dots, n$
3. Poni $m = \max_i |f(x_i)|$
4. Poni $M = \max_{i < n} \big( |f(x_i)| + |f(x_{i+1})| + Lh \big)/2$
5. restituisci $m$ e $M$, con $m \le \lVert f \rVert_\infty \le M$
:::

Su ogni cella la stima del passo 4 supera il maggiore dei due valori di al più $Lh/2$, quindi $M - m \le Lh/2$. Il programma Go esegue una sola passata sulla griglia.

```go file=examples/N3/supnorm/supnorm.go region=grid
for i := 1; i <= n; i++ {
    x := a + float64(i)*h
    if i == n {
        x = b
    }
    v := math.Abs(f(x))
    r.Evals++
    if v > r.Lower {
        r.Lower, r.Arg = v, x
    }
    if c := (prev + v + lip*h) / 2; c > r.Upper {
        r.Upper = c
    }
    prev = v
}
```

Uno scarto $\tau$ richiede circa $L(b - a)/(2\tau)$ valori. Il pacchetto ha anche una versione adattiva, che divide una cella in due solo quando la sua stima supera di più di $\tau$ il miglior valore trovato finora. Per $x^{20}(1 - x)$ su $[0, 1]$, con $L = 41$ e $\tau = 10^{-6}$, la griglia richiede $2.05 \times 10^7$ valori mentre la versione adattiva ne usa $54441$. I test calcolano anche la distanza dalla somma parziale $s_n$ dell'@ex:nsp-cosine-series dal suo limite e confermano che coincide con la coda $t_n$ del criterio di Weierstrass.

::: check chk:nsp-limits
1. Sia $f_n(x) = x^n/n$ su $[0, 1]$. La successione $f_n$ converge in $C[0, 1]$? E in $C^1[0, 1]$ con $\lVert \cdot \rVert_{C^1}$?
2. Sia $f_n(x) = n x^n (1 - x)$ su $[0, 1]$. Trova il limite puntuale e $\lVert f_n \rVert_\infty$. La convergenza è uniforme? Gli integrali convergono all'integrale del limite?
3. Esegui a mano l'@alg:nsp-certified-sup per $f(x) = x(1 - x)$ su $[0, 1]$ con $L = 1$ e $n = 2$.
:::
