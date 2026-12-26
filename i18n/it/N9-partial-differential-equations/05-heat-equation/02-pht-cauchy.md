---
title: Il problema di Cauchy
source: content/N9-partial-differential-equations/05-heat-equation/02-pht-cauchy.md
source_hash: "7cf0b50b"
translator: agent
reviewed_by: ""
---

## Molte gocce

Ora la condizione iniziale è una funzione data $g$ su $\mathbb{R}^n$. Pensa a molte gocce, con quantità $g(y) \, dy$ nel punto $y$. Ogni goccia si diffonde come $K_t(x - y)$, e l'equazione è lineare, quindi sommiamo i contributi:
$$ u(x, t) = \int_{\mathbb{R}^n} K_t(x - y) g(y) \, dy = (K_t * g)(x) , \qquad t > 0 . $$ {#eq:pht-solution}
Il problema di Cauchy chiede una soluzione di
$$ u_t = \Delta u \ \text{ per } t > 0 , \qquad u(x, 0) = g(x) . $$ {#eq:pht-cauchy}
L'integrale ha senso per $g$ limitata, e anche per dati che crescono, se il nucleo decade più in fretta. Siano $A, a \ge 0$ e supponi che
$$ |g(x)| \le A e^{a|x|^2} \qquad (x \in \mathbb{R}^n) . $$ {#eq:pht-growth}
Il nucleo contiene $e^{-|y|^2/(4t)}$, quindi serve $\frac{1}{4t} > a$. Poni $T_a = \frac{1}{4a}$ per $a > 0$ e $T_a = \infty$ per $a = 0$.

::: lemma lem:pht-gaussian-data (Dati gaussiani) {lean="none: Mathlib has the Gaussian integrals, but the completion of the square for the heat kernel against e^(c|y|^2) in R^n is a long computation not done here"}
Sia $c \in \mathbb{R}$ e $t > 0$ con $4ct < 1$. Allora
$$ \int_{\mathbb{R}^n} K_t(x - y) \, e^{c|y|^2} \, dy = (1 - 4ct)^{-n/2} \exp\Big( \frac{c|x|^2}{1 - 4ct} \Big) . $$ {#eq:pht-gaussian-data}
:::

::: proof
Poni $q = 1 - 4ct > 0$. Completiamo il quadrato:
$$ -\frac{|x - y|^2}{4t} + c|y|^2 = -\frac{q}{4t} \Big| y - \frac xq \Big|^2 + \frac{|x|^2}{4t} \Big( \frac1q - 1 \Big) = -\frac{q}{4t} \Big| y - \frac xq \Big|^2 + \frac{c|x|^2}{q} . $$
L'integrale di $(4\pi t)^{-n/2} e^{-q|y - x/q|^2/(4t)}$ rispetto a $y$ vale $q^{-n/2}$, poiché $K_{t/q}$ ha integrale $1$.
:::

::: theorem thm:pht-cauchy (Soluzione del problema di Cauchy) {lean="none: Mathlib has no differentiation under the integral for the convolution with the heat kernel and no boundary limits of it"}
Sia $g$ una funzione misurabile su $\mathbb{R}^n$ con $|g(x)| \le A e^{a|x|^2}$ per ogni $x$, e sia $u$ data dall'@eq:pht-solution per $0 < t < T_a$. Per $g$ limitata si tratta del caso $a = 0$, con $T_a = \infty$.

1. $u$ ha derivate parziali continue di ogni ordine su $\mathbb{R}^n \times (0, T_a)$. Ciascuna è l'integrale, rispetto a $g(y) \, dy$, della stessa derivata di $K_t(x - y)$, e $u_t = \Delta u$.
2. Se $g$ è continua in $x_0$, allora $u(x, t) \to g(x_0)$ per $(x, t) \to (x_0, 0)$ con $t > 0$.
3. Se $g$ è continua su $\mathbb{R}^n$, allora $u(\cdot, t) \to g$ uniformemente su ogni insieme limitato per $t \to 0$. Ponendo $u(x, 0) = g(x)$, $u$ è continua su $\mathbb{R}^n \times [0, T_a)$.
4. Se $m \le g \le M$ con costanti $m, M$, allora $m \le u \le M$. In generale
$$ |u(x, t)| \le A (1 - 4at)^{-n/2} \exp\Big( \frac{a|x|^2}{1 - 4at} \Big) . $$ {#eq:pht-solution-growth}
:::

::: proof
Il piano. Il Passo 1 maggiora le derivate del nucleo con una funzione integrabile di $y$, e questo dà la parte 1. Il Passo 2 dimostra i limiti per $t \to 0$ con $g$ limitata. Il Passo 3 adatta il Passo 2 a dati che crescono. Il Passo 4 dimostra la parte 4.

Passo 1. Per induzione, ogni derivata parziale di $K_t(z)$ rispetto a $z$ e $t$ è $p(z, \frac1t) K_t(z)$ con un polinomio $p$.

Supponi prima che $g$ sia limitata, $|g| \le A$. Sia $|x| \le R$ e $0 < \tau_0 \le t \le \tau_1$. Da $|y| \le |x - y| + R$ segue $|y|^2 \le 2|x - y|^2 + 2R^2$, quindi
$$ K_t(x - y) \le \frac{1}{(4\pi\tau_0)^{n/2}} \, e^{-|x - y|^2/(4\tau_1)} \le \frac{e^{R^2/(4\tau_1)}}{(4\pi\tau_0)^{n/2}} \, e^{-|y|^2/(8\tau_1)} . $$ {#eq:pht-envelope}
Il polinomio soddisfa $|p(x - y, \frac1t)| \le C(1 + |y|)^m$ per questi $(x, t)$, con numeri $C$ e $m$. Quindi la funzione integranda dell'integrale derivato è al più una costante moltiplicata per $(1 + |y|)^m e^{-|y|^2/(8\tau_1)}$, che è integrabile e non dipende da $(x, t)$. Per il @thm:mct-parameter-derivative, applicato a una variabile alla volta, le derivate parziali di $u$ di ogni ordine esistono e si possono portare sotto il segno di integrale. Per il @thm:mct-parameter-continuity sono continue. Poiché $R$, $\tau_0$ e $\tau_1$ sono arbitrari, questo vale su $\mathbb{R}^n \times (0, \infty)$. Il nucleo $K_t(x - y)$ risolve l'equazione in $(x, t)$ per ogni $y$, quindi anche $u$ la risolve.

Ora sia $a > 0$ e $\tau_1 < T_a$. Allora $4a\tau_1 < 1$, e scegli $\eta > 0$ con $4a\tau_1(1 + \eta) < 1$. Per $|x| \le R$ vale $|y|^2 \le (1 + \eta)|x - y|^2 + (1 + \frac1\eta)R^2$. Al posto di $e^{-|y|^2/(8\tau_1)}$ si ottiene ora, con il fattore $e^{a|y|^2}$ del dato, una costante per $(1 + |y|)^m e^{-\gamma|y|^2}$ con $\gamma = \frac{1}{4\tau_1(1 + \eta)} - a > 0$. Anche questa è integrabile, e il resto del ragionamento è identico.

Passo 2. Sia $|g| \le A$, sia $g$ continua in $x_0$, e sia $\varepsilon > 0$. Scegli $\delta > 0$ con $|g(y) - g(x_0)| \le \varepsilon$ per $|y - x_0| \le 2\delta$. Sia $|x - x_0| \le \delta$. Poiché $K_t$ ha integrale $1$,
$$ |u(x, t) - g(x_0)| \le \int_{\mathbb{R}^n} K_t(z) \, |g(x - z) - g(x_0)| \, dz \le \varepsilon + 2A \int_{|z| > \delta} K_t(z) \, dz . $$ {#eq:pht-near-far}
Per la parte 3 della @prop:pht-kernel l'ultimo termine tende a $0$ per $t \to 0$. Questo dimostra la parte 2.

Sia $g$ continua ovunque e sia $R > 0$. Allora $g$ è uniformemente continua sulla palla chiusa di raggio $R + 1$. Esiste quindi un $\delta \le 1$ con $|g(x - z) - g(x)| \le \varepsilon$ per ogni $|x| \le R$ e $|z| \le \delta$. Come prima, $|u(x, t) - g(x)| \le \varepsilon + 2A \int_{|z| > \delta} K_t \, dz$ per ogni $|x| \le R$, quindi il limite è uniforme lì. La continuità di $u$ nei punti $(x_0, 0)$ segue dalla parte 2 e dalla continuità di $g$, e la parte 1 la garantisce per $t > 0$.

Passo 3. Sia $a > 0$. Solo l'integrale su $|z| > \delta$ richiede una nuova stima. Per $|x| \le R$, con $R \ge |x_0| + \delta$, vale $|x - z|^2 \le 2R^2 + 2|z|^2$. Quindi $|g(x - z) - g(x_0)| \le 2A e^{2aR^2 + 2a|z|^2}$, e la stessa stima vale con $g(x)$ al posto di $g(x_0)$. Sia $t \le \frac{1}{16a}$. Allora $2a|z|^2 \le \frac{|z|^2}{8t}$, e $K_t(z) e^{2a|z|^2} \le (4\pi t)^{-n/2} e^{-|z|^2/(8t)} = 2^{n/2} K_{2t}(z)$. L'integrale su $|z| > \delta$ è al più $2A e^{2aR^2} \, 2^{n/2} \int_{|z| > \delta} K_{2t}(z) \, dz$, e questo tende a $0$ per $t \to 0$, uniformemente per $|x| \le R$. Il resto è come nel Passo 2.

Passo 4. Se $m \le g \le M$, allora $u - m = K_t * (g - m) \ge 0$ e $M - u \ge 0$, poiché il nucleo è positivo con integrale $1$. La stima dell'@eq:pht-solution-growth è il @lem:pht-gaussian-data con $c = a$.
:::

Il teorema non dice che $u$ sia l'unica soluzione. Di questo si occupa la @sec:pht-growth.

## Esempi

::: example ex:pht-gaussian (Tre soluzioni)
Sia $n = 1$. Per $g(x) = e^{-x^2}$, il @lem:pht-gaussian-data con $c = -1$ dà
$$ u(x, t) = \frac{1}{\sqrt{1 + 4t}} \, e^{-x^2/(1 + 4t)} . $$ {#eq:pht-gaussian-solution}
Al tempo $t = 2$ l'altezza è scesa a $\frac13$.

Per $g(x) = \cos x$ l'integrale è la trasformata di Fourier di $K_t$ alla frequenza $\xi = \frac{1}{2\pi}$, traslata di $x$. La trasformata è $e^{-4\pi^2 t \xi^2} = e^{-t}$, quindi $u(x, t) = e^{-t} \cos x$. Allo stesso modo $\cos \omega x$ diventa $e^{-\omega^2 t} \cos \omega x$: le onde corte scompaiono per prime.

Per $g(x) = x^2$ vale $u(x, t) = \int K_t(z) (x - z)^2 \, dz = x^2 + 2t$, per la simmetria del nucleo e la parte 2 della @prop:pht-kernel. Una parabola mantiene la sua forma e si solleva.
:::

::: pitfall pit:pht-blow-up (Dati regolari, e una soluzione che finisce)
Per $g(x) = e^{ax^2}$ con $a > 0$, il @lem:pht-gaussian-data dà $u(0, t) = (1 - 4at)^{-1/2}$. Questo tende a $\infty$ per $t \to T_a = \frac{1}{4a}$. Quindi la condizione su $t$ nel @thm:pht-cauchy è necessario.
:::

Il prossimo dato iniziale non è continuo. La sua soluzione usa la funzione errore
$$ \operatorname{erf}(z) = \frac{2}{\sqrt\pi} \int_0^z e^{-s^2} \, ds . $$ {#eq:pht-erf}
È dispari e crescente, e $\operatorname{erf}(z) \to 1$ per $z \to \infty$. Con questa funzione, $\int_{-r}^r K_t(x) \, dx = \operatorname{erf}\big( r/\sqrt{4t} \big)$ per $n = 1$.

::: example ex:pht-layer (Uno strato caldo)
Uno strato $|x| < 1$ in un corpo grande ha temperatura $1$ all'inizio, e il resto ha temperatura $0$. La temperatura dipende solo da $x$, quindi $n = 1$ e $g = \mathbf{1}_{(-1, 1)}$. Allora
$$ u(x, t) = \int_{-1}^1 K_t(x - y) \, dy = \frac12 \Big( \operatorname{erf}\Big( \frac{x + 1}{\sqrt{4t}} \Big) - \operatorname{erf}\Big( \frac{x - 1}{\sqrt{4t}} \Big) \Big) . $$ {#eq:pht-layer}
Al centro $u(0, t) = \operatorname{erf}\big( \frac{1}{2\sqrt t} \big)$. Questo vale $0.9747$ per $t = 0.1$, $0.5205$ per $t = 1$ e $0.1769$ per $t = 10$. Per $t$ grande è vicino a $\frac{1}{\sqrt{\pi t}}$, che è $2K_t(0)$: da lontano lo strato sembra una goccia di quantità $2$. La @fig:pht-layer disegna le tre curve.

Per il @thm:pht-cauchy, $u(x, t) \to g(x)$ per $t \to 0$ in ogni punto tranne $x = \pm 1$. Nei salti $u(1, t) = \frac12 \operatorname{erf}\big( \frac{1}{\sqrt t} \big) \to \frac12$.
:::

::: figure fig:pht-layer {fig=n9-pht-layer width=0.8}
Lo strato caldo dell'@eq:pht-layer per $t = 0.1$, $1$ e $10$, con la condizione iniziale (linea sottile). I contrassegni sono i valori $0.9747$, $0.5205$ e $0.1769$ al centro.
:::

## Velocità infinita

::: definition def:pht-infinite-speed (Velocità di propagazione infinita) {lean="none: an informal name for the fact that the solution is positive everywhere for t > 0, not a definition to state"}
Prendi un'equazione di evoluzione e un dato iniziale nullo fuori da un insieme limitato. Se la soluzione può essere diversa da $0$ in punti arbitrariamente lontani, a ogni istante successivo, allora l'equazione ha **velocità di propagazione infinita**.
:::

L'equazione del calore ha questa proprietà. Sia $g \ge 0$ limitata e misurabile, con $\int g \, dx > 0$. Allora $u(x, t) > 0$ per ogni $x$ e ogni $t > 0$, poiché il nucleo è positivo ovunque. L'equazione di trasporto e l'equazione delle onde (Capitolo 6) hanno velocità finita.

Nessun termometro può vedere questo effetto. Nello strato caldo, $u(10, 1) = 9.8 \cdot 10^{-11}$. L'influenza di punti a distanza $r \gg \sqrt t$ è circa $e^{-r^2/(4t)}$.

## Decadimento

::: proposition prop:pht-decay (Decadimento per dati integrabili) {lean="none: needs the solution formula of the Cauchy problem for the heat equation, which Mathlib does not have"}
Sia $g$ limitata e integrabile su $\mathbb{R}^n$, sia $m = \int g \, dx$, e sia $u = K_t * g$. Per ogni $t > 0$:

1. $|u(x, t)| \le (4\pi t)^{-n/2} \int |g| \, dy$ per ogni $x$;
2. $\int u(x, t) \, dx = m$;
3. $t^{n/2} \sup_x |u(x, t) - m K_t(x)| \to 0$ per $t \to \infty$.
:::

La dimostrazione è l'oggetto dell'@exr:pht-decay. Per la parte 3, tutte le condizioni iniziali con la stessa quantità totale si assomigliano dopo molto tempo.

## Il programma

L'@eq:pht-solution è facile da calcolare se $g$ è $0$ all'esterno di un intervallo.

::: algorithm alg:pht-convolve (Il nucleo del calore con la regola dei trapezi)
In ingresso: una funzione $g$ su $[a, b]$, un punto $x$, un tempo $t > 0$ e un numero $m$ di parti. In uscita: un'approssimazione di $\int_a^b K_t(x - y) g(y) \, dy$.

1. Poni $h = \frac{b - a}{m}$.
2. Somma i valori $K_t(x - y) g(y)$ nei punti $y = a + ih$ per $0 < i < m$, e metà dei valori in $a$ e $b$.
3. Restituisci il prodotto di $h$ per la somma.
:::

```go file=examples/N9/heat/heat.go region=convolve
// Convolve returns the trapezoid rule with m panels for the integral of
// K_t(x-y) g(y) over the interval [a, b], for t > 0.
func Convolve(g func(float64) float64, a, b, x, t float64, m int) float64 {
    h := (b - a) / float64(m)
    sum := (Kernel(x-a, t)*g(a) + Kernel(x-b, t)*g(b)) / 2
    for i := 1; i < m; i++ {
        y := a + float64(i)*h
        sum += Kernel(x-y, t) * g(y)
    }
    return h * sum
}
```

Per lo strato caldo in $x = 0$ e $t = 0.1$ l'errore è $2.4 \cdot 10^{-5}$ con $m = 100$ e $2.4 \cdot 10^{-7}$ con $m = 1000$: l'ordine è $2$ in $h$. Per $t$ piccolo il nucleo è un picco stretto, e $h$ deve essere piccolo rispetto a $\sqrt t$.

::: check chk:pht-cauchy
1. Risolvi il problema di Cauchy per $n = 1$ e $g(x) = 3 + \cos 2x$.
2. Per quali tempi il @thm:pht-cauchy dà una soluzione con il dato $g(x) = e^{x^2/8}$ su $\mathbb{R}$?
3. Nel Passo 1 della dimostrazione, perché serve $t \ge \tau_0 > 0$?
4. Sia $g = 1$ per $x > 0$ e $g = 0$ per $x < 0$. Trova $u(x, t)$, e il limite di $u(x, t)$ per $t \to \infty$ per $x$ fisso.
:::
