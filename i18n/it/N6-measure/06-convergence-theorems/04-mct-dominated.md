---
title: Il teorema della convergenza dominata
source: content/N6-measure/06-convergence-theorems/04-mct-dominated.md
source_hash: "e8772ab9"
translator: agent
reviewed_by: ""
---

Tutte e tre le successioni della @sec:mct-escape perdono la loro massa, e nessuna ha un inviluppo integrabile. La @fig:mct-no-envelope disegna il più piccolo inviluppo degli altopiani, e l'@ex:mct-envelopes ha calcolato che il suo integrale è la serie armonica.

::: figure fig:mct-no-envelope {fig=n6-mct-no-envelope width=0.85}
Gli altopiani $\frac1n \mathbf{1}_{[0, n]}$ per $n = 1, \dots, 6$ (linee sottili) e il loro più piccolo inviluppo $\sup_n \frac1n \mathbf{1}_{[0, n]}$ (linea spessa), che vale $\frac1k$ su $(k - 1, k]$. L'area sotto l'inviluppo fino a $K$ è $1 + \frac12 + \dots + \frac1K$, che cresce senza limite.
:::

Ora prendiamo una successione che ha un inviluppo integrabile. Per $n \ge 1$ e $x > 0$ sia
$$ f_n(x) = \frac{n \sin(x/n)}{x (1 + x^2)}, \qquad g(x) = \frac{1}{1 + x^2}. $$
Poiché $|\sin u| \le |u|$, si ha $|f_n| \le g$, e $\int_0^\infty g \, dm = \frac{\pi}{2}$. Poiché $\frac{\sin u}{u} \to 1$ per $u \to 0$, $f_n(x) \to g(x)$ in ogni $x > 0$. La @fig:mct-dominated mostra le funzioni sotto il loro inviluppo.

::: figure fig:mct-dominated {fig=n6-mct-dominated width=0.85}
Le funzioni $f_n(x) = \frac{n \sin(x/n)}{x(1 + x^2)}$ per $n = 1, 2, 4$ sotto l'inviluppo $g(x) = \frac1{1 + x^2}$ (linea tratteggiata), su $(0, 6]$. Tendono a $g$, e i loro integrali su $(0, \infty)$ sono circa $0.993$, $1.236$ e $1.390$. Il teorema afferma che questi integrali tendono a $\int_0^\infty g \, dm = \frac{\pi}{2} \approx 1.571$.
:::

## Il teorema

::: theorem thm:mct-dominated (Teorema della convergenza dominata)
Siano $f_1, f_2, \dots$ e $f$ funzioni misurabili su $X$ a valori in $\mathbb{R}$, con $f_n \to f$ quasi ovunque. Sia $g$ integrabile, con $|f_n| \le g$ quasi ovunque per ogni $n$. Allora $f$ è integrabile,
$$ \lim_{n \to \infty} \int |f_n - f| \, d\mu = 0 , \qquad \text{e} \qquad \lim_{n \to \infty} \int f_n \, d\mu = \int f \, d\mu . $$ {#eq:mct-dominated}
:::

Questo è il **teorema della convergenza dominata**. Una funzione integrabile $g$ con $|f_n| \le g$ per ogni $n$ è una **funzione dominante** della successione, cioè un inviluppo integrabile nel senso della @sec:mct-escape.

::: proof
Le condizioni sono un'infinità numerabile, quindi valgono tutte insieme fuori da un insieme di misura nulla $N$. Su $N$, poniamo tutte le funzioni uguali a $0$; per la @prop:lint-zero-ae nessun integrale cambia. Ora $f_n \to f$ e $|f_n| \le g$ in ogni punto, quindi $|f| \le g$, e $f$ è integrabile.

Le funzioni $h_n = 2g - |f_n - f|$ sono non negative, poiché $|f_n - f| \le |f_n| + |f| \le 2g$, e tendono a $2g$. Il lemma di Fatou dà
$$ \int 2g \le \liminf_n \int \big(2g - |f_n - f|\big) = \int 2g - \limsup_n \int |f_n - f| . $$
Il numero $\int 2g$ è finito, quindi possiamo sottrarlo: $\limsup_n \int |f_n - f| \le 0$. Questo è il primo limite nell'@eq:mct-dominated. Il secondo segue da $\big|\int f_n - \int f\big| \le \int |f_n - f|$.
:::

La dimostrazione usa una sola volta il lemma di Fatou, su funzioni che non possono perdere massa all'infinito perché $2g$ le trattiene. Nell'esempio, il teorema dà
$$ \lim_{n \to \infty} \int_0^\infty \frac{n \sin(x/n)}{x(1 + x^2)} \, dx = \int_0^\infty \frac{dx}{1 + x^2} = \frac{\pi}{2} . $$

::: corollary cor:mct-bounded
Sia $\mu(X) < \infty$, e siano $f_n$ e $f$ misurabili, con $f_n \to f$ quasi ovunque e $|f_n| \le C$ per una costante $C$. Allora $\int f_n \to \int f$.
:::

::: proof
La costante $C$ è integrabile, poiché $\int C \, d\mu = C \mu(X) < \infty$.
:::

Questo è il teorema della convergenza limitata. Richiede $\mu(X) < \infty$: i gradini e gli altopiani sono limitati da $1$ su $[0, \infty)$, e perdono la loro massa.

## I teoremi di N3

N3 ha enunciato il teorema della convergenza monotona e quello della convergenza dominata per il suo integrale su $[a, b]$ e ha rimandato le dimostrazioni a questo volume. Per la @sec:lint-riemann, l'integrale di N3 è l'integrale rispetto alla misura di Lebesgue su $[a, b]$, quindi possiamo dimostrarli ora.

*Dimostrazione del @thm:leb-dominated-convergence.* Il limite $f$ è misurabile perché la misura di Lebesgue è completa (@prop:mfn-ae-change). Quindi questo è il @thm:mct-dominated per $\mu = m$ su $[a, b]$.

*Dimostrazione del @thm:leb-monotone-convergence.* Sia $f_1 \le f_2 \le \cdots$ quasi ovunque con $\int f_n \le C$. Le funzioni $f_n - f_1$ sono non negative quasi ovunque e crescono, quindi per il @thm:mct-monotone il loro limite $h$ soddisfa $\int h = \lim_n \int (f_n - f_1) \le C - \int f_1 < \infty$. Quindi $h$ è integrabile, e dunque finita quasi ovunque (@prop:lint-finite-ae). Dove $h$ è finita, $f_n(x)$ converge al numero finito $f(x) = f_1(x) + h(x)$, e $\int f_n \to \int f_1 + \int h = \int f$.

::: check chk:mct-dominated
1. Usa il @thm:mct-dominated per calcolare $\lim_n \int_0^1 \frac{n x}{1 + n^2 x^2} \, dx$. Qual è l'inviluppo?
2. Perché la dimostrazione richiede $\int g < \infty$ nel passo in cui si sottrae $\int 2g$?
3. Su $[0, 1]$, $x^n$ soddisfa le ipotesi del @cor:mct-bounded? Calcola $\lim_n \int_0^1 x^n \, dx$.
:::
