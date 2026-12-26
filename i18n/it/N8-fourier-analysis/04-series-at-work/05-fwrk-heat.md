---
title: L'equazione del calore sulla circonferenza
source: content/N8-fourier-analysis/04-series-at-work/05-fwrk-heat.md
source_hash: "d04b7c3c"
translator: agent
reviewed_by: ""
---

N2 ha ricavato l'[[heat-equation|equazione del calore]] $\kappa T_t = k \Delta T$ (@eq:sg-heat) per la temperatura $T$ di un corpo. In un anello sottile di raggio $1$ la temperatura dipende solo dall'angolo $\theta$ e dal tempo $t$, e il laplaciano diventa la derivata seconda in $\theta$. Una scelta dell'unità di tempo rende $k/\kappa = 1$. Quindi la temperatura $u(\theta, t)$ soddisfa l'@eq:fser-heat, $u_t = u_{\theta\theta}$, ed ha periodo $2\pi$ in $\theta$. Questo è il problema da cui partì Fourier [@fourier1822].

## Separazione delle variabili

Fourier cercò soluzioni della forma $u = a(t) b(\theta)$. Allora $a' b = a b''$, quindi $a'/a = b''/b$ ovunque $a$ e $b$ non si annullino. Il primo membro dipende solo da $t$ e il secondo solo da $\theta$, quindi entrambi sono uguali a una costante $-\lambda$. Una soluzione di $b'' = -\lambda b$ con periodo $2\pi$ esiste solo per $\lambda = n^2$ con $n$ intero, e allora $b = e^{in\theta}$ e $e^{-in\theta}$ generano le soluzioni. Quindi $a = e^{-n^2 t}$. Questi sono gli autovalori $n^2$ di $-\frac{d^2}{d\theta^2}$ della Sezione 4.2. Una somma di soluzioni è una soluzione, e i valori iniziali $u(\theta, 0) = f(\theta)$ richiedono i coefficienti $\hat f(n)$. Questo dà la serie dell'@eq:fwrk-heat-series.

Il teorema seguente dimostra che questa formula è una soluzione, e che è l'unica.

::: theorem thm:fwrk-heat (L'equazione del calore sulla circonferenza) {lean="none: Mathlib has no heat equation on the circle"}
Sia $f$ continua su $\mathbb{T}$ con $\sum_n |\hat f(n)| < \infty$. Definisci $u$ con l'@eq:fwrk-heat-series per $t > 0$, e poni $u(\theta, 0) = f(\theta)$.

1. La funzione $u$ ha derivate parziali di ogni ordine su $\mathbb{T} \times (0, \infty)$, ottenute termine per termine, e lì $u_t = u_{\theta\theta}$.
2. $u(\cdot, t) \to f$ uniformemente per $t \to 0$, e $u$ è continua su $\mathbb{T} \times [0, \infty)$.
3. Se $f$ è reale, allora $\min f \le u \le \max f$.
4. Sia $v$ continua su $\mathbb{T} \times [0, \infty)$ con $v(\cdot, 0) = f$, e siano $v_t$, $v_\theta$ e $v_{\theta\theta}$ continue su $\mathbb{T} \times (0, \infty)$ con $v_t = v_{\theta\theta}$. Allora $v = u$.
:::

::: proof
Parte 1. Fissa $t_0 > 0$ e interi $j, l \ge 0$. Derivando il termine $\hat f(n) e^{-n^2 t} e^{in\theta}$ $j$ volte in $t$ e $l$ volte in $\theta$ ottieni $\hat f(n) (-n^2)^j (in)^l e^{-n^2 t} e^{in\theta}$. Per l'@eq:fser-coefficient-bound il suo valore assoluto è al più $\lVert f \rVert_1 |n|^{2j + l} e^{-n^2 t_0}$ per $t \ge t_0$, e queste maggiorazioni hanno somma finita. Per il criterio di Weierstrass (@thm:weierstrass-m-test), ogni serie derivata converge uniformemente su $\mathbb{T} \times [t_0, \infty)$. Applicando il @thm:uniform-limit-derivative a una variabile alla volta, $u$ ha queste derivate parziali, date dalle serie derivate, e queste sono continue. Ogni termine risolve l'equazione, poiché entrambi i membri danno il fattore $-n^2$, quindi anche $u$ la risolve.

Parte 2. Per il @thm:fser-absolute-convergence, $f(\theta) = \sum_n \hat f(n) e^{in\theta}$ per ogni $\theta$. Quindi
$$ |u(\theta, t) - f(\theta)| \le \sum_n |\hat f(n)| \big( 1 - e^{-n^2 t} \big) . $$
Sia $\varepsilon > 0$, e scegli $K$ tale che $\sum_{|n| > K} |\hat f(n)| < \varepsilon$. I termini con $|n| \le K$ danno al più $(1 - e^{-K^2 t}) \sum_n |\hat f(n)|$, che è minore di $\varepsilon$ per $t$ abbastanza piccolo. Quindi $|u(\cdot, t) - f| < 2\varepsilon$ per $t$ abbastanza piccolo. La continuità in un punto $(\theta_0, 0)$ segue da $|u(\theta, t) - f(\theta_0)| \le \sup |u(\cdot, t) - f| + |f(\theta) - f(\theta_0)|$, e la parte 1 dà la continuità per $t > 0$.

Parte 3. Poiché $f$ è reale, $\hat f(-n) = \overline{\hat f(n)}$, quindi $u$ è reale. Sia $M = \max f$, e siano $\varepsilon, T > 0$. La funzione $v = u - \varepsilon t$ è continua sul compatto $\mathbb{T} \times [0, T]$, quindi ha un valore massimo, in un punto $(\theta_1, t_1)$. Supponi $t_1 > 0$. Come funzione di $\theta$, $v(\cdot, t_1)$ ha il suo massimo in $\theta_1$, quindi $v_{\theta\theta}(\theta_1, t_1) \le 0$. Come funzione di $t$ su $(0, T]$, $v(\theta_1, \cdot)$ ha il suo massimo in $t_1$, quindi i suoi rapporti incrementali a sinistra sono almeno $0$, e $v_t(\theta_1, t_1) \ge 0$. Allora $0 \le v_t - v_{\theta\theta} = u_t - u_{\theta\theta} - \varepsilon = -\varepsilon$ in questo punto, una contraddizione. Quindi $t_1 = 0$, e $u - \varepsilon t \le M$ su $\mathbb{T} \times [0, T]$. Passando al limite per $\varepsilon \to 0$ ottieni $u \le M$, e lo stesso ragionamento per $-f$ dà $u \ge \min f$.

Parte 4. Fissa $n$ e poni $a(t) = \frac{1}{2\pi} \int_{-\pi}^{\pi} v(\theta, t) e^{-in\theta} \, d\theta$. Per $t$ in un intervallo aperto limitato $J$ la cui chiusura è contenuta in $(0, \infty)$, $v_t$ è limitata su $\mathbb{T} \times J$ per continuità. Quindi il @thm:mct-parameter-derivative permette di derivare sotto il segno di integrale. Allora la @prop:fser-derivative, applicata due volte alla funzione $v(\cdot, t)$ di classe $C^2$, dà
$$ a'(t) = \frac{1}{2\pi} \int_{-\pi}^{\pi} v_{\theta\theta}(\theta, t) e^{-in\theta} \, d\theta = -n^2 a(t) . $$
Quindi $e^{n^2 t} a(t)$ è costante su $(0, \infty)$, e $a(t) = e^{-n^2 (t - \tau)} a(\tau)$ per $0 < \tau \le t$. La funzione $v$ è uniformemente continua su $\mathbb{T} \times [0, 1]$, quindi $a(\tau) \to \hat f(n)$ per $\tau \to 0$. Quindi $a(t) = e^{-n^2 t} \hat f(n)$, che è il coefficiente di $u(\cdot, t)$ per la parte 1. Per il @thm:fser-uniqueness, $v(\cdot, t) = u(\cdot, t)$.
:::

La parte 3 è il principio del massimo: la temperatura non supera mai quella del punto più caldo all'inizio. La Sezione 4.6 estende il teorema a ogni $f$ continua, e l'@exr:fwrk-energy misura il decadimento in $L^2$.

## L'onda quadra

L'onda quadra $w$ del Capitolo 2 ha coefficienti $\frac{2}{\pi i n}$ per $n$ dispari e $0$ per $n$ pari. La somma dei loro valori assoluti è infinita, quindi il @thm:fwrk-heat non si applica così com'è enunciato. La parte 1 invece si applica, poiché la sua dimostrazione usa solo una maggiorazione sui coefficienti. Quindi la temperatura che parte da $w$ è liscia per ogni $t > 0$:
$$ u(\theta, t) = \frac{4}{\pi} \sum_{k \text{ dispari}, \, k > 0} \frac{e^{-k^2 t}}{k} \sin k\theta . $$ {#eq:fwrk-heat-square}
La @fig:fwrk-heat la rappresenta. I salti scompaiono subito, il profilo si appiattisce, e per $t$ grande resta solo la prima onda $\frac{4}{\pi} e^{-t} \sin\theta$.

::: figure fig:fwrk-heat {fig=n8-fwrk-heat panels=1 width=0.8}
La temperatura (@eq:fwrk-heat-square) che parte dall'onda quadra $w$ (linea sottile), per $t = 0.01$, $0.1$ e $1$. In $\theta = \frac{\pi}{2}$ i valori sono $1.00000$, $0.99911$ e $0.46835$. Ogni curva resta tra $-1$ e $1$.
:::

## Il programma

Il programma sostituisce la serie con una somma finita su valori campionati. Sia $M$ pari e $\theta_j = 2\pi j/M$. La trasformata discreta di Fourier dei campioni $f(\theta_j)$ approssima $\hat f(n)$ per $|n| < M/2$, e i fattori $e^{-n^2 t}$ rendono minimi i termini trascurati.

::: algorithm alg:fwrk-heat (L'equazione del calore con la trasformata discreta di Fourier)
1. in ingresso campioni $f_j = f(\theta_j)$ per $j = 0, \dots, M - 1$, con $M$ pari, e un tempo $t > 0$
2. per $-M/2 < n \le M/2$: $c_n \leftarrow \frac1M \sum_{j} f_j e^{-in\theta_j}$
3. per $j = 0, \dots, M - 1$: $u_j \leftarrow \sum_{-M/2 < n \le M/2} e^{-n^2 t} c_n e^{in\theta_j}$
4. restituisci $u_0, \dots, u_{M-1}$
:::

```go file=examples/N8/heat/heat.go region=heat
c := dft(f)
for k := range c {
    n := k
    if k > m/2 {
        n = k - m
    }
    c[k] *= complex(math.Exp(-float64(n*n)*t), 0)
}
u := idft(c)
```

L'onda quadra è campionata con valore $0$ nei suoi salti. Per $M = 1024$ i test del pacchetto trovano i valori della @fig:fwrk-heat in $\theta = \frac{\pi}{2}$ a meno di $10^{-5}$.

::: check chk:fwrk-heat
1. Risolvi l'equazione del calore sulla circonferenza con $f(\theta) = 2 + \sin\theta$. Qual è il limite per $t \to \infty$?
2. Nella parte 3 della dimostrazione, perché si usa la funzione $u - \varepsilon t$ invece di $u$?
:::
