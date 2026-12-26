---
title: Il problema di Dirichlet nel disco
source: content/N5-complex-analysis/08-harmonic/04-harm-dirichlet.md
source_hash: "604a0845"
translator: agent
reviewed_by: ""
---

L'integrale di Poisson di una funzione continua sulla circonferenza è armonico nel disco. Questa sezione mostra che assume i valori dati sulla circonferenza, e quindi risolve il problema di Dirichlet.

## Esistenza nel disco

::: theorem thm:harm-dirichlet-disc (Soluzione del problema di Dirichlet nel disco) {lean="none: Mathlib does not have the limit of the Poisson integral at the boundary; the proof is long"}
Sia $g$ continua su $\mathbb{R}$ di periodo $2\pi$. Posto $u = P[g]$ su $\mathbb{D}$ e $u(e^{i\theta}) = g(\theta)$ sulla circonferenza, allora $u$ è armonica su $\mathbb{D}$ e continua su $\bar{\mathbb{D}}$. È l'unica soluzione del problema di Dirichlet per $\mathbb{D}$ con questi valori al bordo.
:::

::: proof
L'@eq:harm-herglotz mostra che $u$ è armonica su $\mathbb{D}$. L'unicità è data dal @cor:harm-uniqueness. Resta da mostrare che $u(z) \to g(\theta_0)$ quando $z$ tende a $e^{i\theta_0}$ dall'interno del disco.

Sia $\varepsilon > 0$ e sia $M = \max |g|$. La funzione $g$ è uniformemente continua, quindi esiste $\delta \in (0, \pi/2)$ tale che $|g(t) - g(\theta_0)| < \varepsilon$ per $|t - \theta_0| < 2\delta$. Sia $z = re^{i\theta}$ con $|\theta - \theta_0| < \delta$. Per il punto 2 della @prop:harm-kernel-properties,
$$ u(z) - g(\theta_0) = \frac{1}{2\pi} \int_{\theta - \pi}^{\theta + \pi} P_r(\theta - t) \big( g(t) - g(\theta_0) \big) \, dt . $$
Dividiamo l'integrale in due parti. Dove $|t - \theta| < \delta$ si ha $|t - \theta_0| < 2\delta$, e poiché $P_r > 0$ con media $1$, questa parte è in valore assoluto al più $\varepsilon$. Sul resto, $|g(t) - g(\theta_0)| \le 2M$, e questa parte è al più $2M \max_{\delta \le |s| \le \pi} P_r(s)$. Per il punto 3 della @prop:harm-kernel-properties, questa quantità è inferiore a $\varepsilon$ per $r$ sufficientemente vicino a $1$. Quindi $|u(z) - g(\theta_0)| < 2\varepsilon$ per ogni $z$ nel disco vicino a $e^{i\theta_0}$. Con la continuità di $g$ sulla circonferenza, ciò mostra che $u$ è continua in $e^{i\theta_0}$.
:::

La dimostrazione usa solo le tre proprietà del nucleo. Una famiglia di funzioni positive con media $1$ che concentra la propria massa in $0$ è un'identità approssimata. N8 incontra altre identità approssimate nella teoria delle serie di Fourier.

## Valori al bordo con un salto

L'integrale $P[g]$ ha senso anche quando $g$ è solo continua a tratti, ed è comunque armonico nel disco. Sia $g = 1$ su $(0, \pi)$ e $g = 0$ su $(\pi, 2\pi)$. Un calcolo (@exr:harm-step) dà
$$ P[g](re^{i\theta}) = \frac{1}{2} + \frac{1}{\pi} \arctan \frac{2r \sin\theta}{1 - r^2} . $$ {#eq:harm-step}
La @fig:harm-radius mostra questa funzione su tre circonferenze. In ogni punto di continuità di $g$ tende a $g$. Ai due salti resta uguale alla media $1/2$ dei due valori laterali.

::: figure fig:harm-radius {fig=n5-harm-radius width=0.6}
L'integrale di Poisson $u(re^{i\theta})$ dei valori al bordo $1$ sulla semicirconferenza superiore e $0$ su quella inferiore, come funzione di $\theta \in [-\pi, \pi]$, per $r = 0.5$, $0.9$ e $0.99$. Per $r \to 1$ le curve si avvicinano al gradino. Per $\theta = 0$ e $\theta = \pm\pi$ tutte passano per $1/2$.
:::

## La prospettiva delle serie di Fourier

Sia $g$ un polinomio trigonometrico $g(t) = \sum_{|n| \le N} c_n e^{int}$. Per l'@eq:harm-poisson-series il suo integrale di Poisson è $\sum_{|n| \le N} c_n r^{|n|} e^{in\theta}$. Per $n \ge 0$ il termine $r^n e^{in\theta}$ è $z^n$, e per $n < 0$ è $\bar z^{|n|}$. Quindi la soluzione del problema di Dirichlet con valori al bordo $g$ è un polinomio in $x$ e $y$. La si trova a partire da $g$ sostituendo $e^{int}$ con $z^n$ e $e^{-int}$ con $\bar z^n$.

Ciò fornisce una seconda dimostrazione del @thm:harm-dirichlet-disc. Per il @cor:sw-trigonometric esistono polinomi trigonometrici reali $g_k$ con $g_k \to g$ uniformemente. Siano $u_k$ i polinomi armonici con $u_k = g_k$ sulla circonferenza. Per il principio di massimo, $\max_{\bar{\mathbb{D}}} |u_k - u_l| = \max |g_k - g_l|$. Quindi le $u_k$ formano una successione di Cauchy uniforme su $\bar{\mathbb{D}}$, e il limite è continuo su $\bar{\mathbb{D}}$ e coincide con $g$ sulla circonferenza. All'interno del disco, $u_k = P[g_k] \to P[g]$, quindi il limite è $P[g]$.

## Una funzione olomorfa dalla sua parte reale

La funzione $H[g]$ dell'@eq:harm-herglotz è olomorfa con parte reale $P[g]$. Questo permette di ricostruire una funzione olomorfa a partire dai valori della sua parte reale sulla circonferenza.

::: proposition prop:harm-schwarz-formula (Formula di Schwarz)
Sia $f$ olomorfa su un insieme aperto che contiene $\bar{\mathbb{D}}$, e sia $u = \operatorname{Re} f$. Allora per $z \in \mathbb{D}$
$$ f(z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{e^{it} + z}{e^{it} - z} \, u(e^{it}) \, dt + i \operatorname{Im} f(0) . $$
:::

::: proof
Entrambi i membri sono olomorfi su $\mathbb{D}$. Per il @thm:harm-poisson-formula e l'@eq:harm-herglotz hanno la stessa parte reale $u$. La loro differenza ha parte reale $0$, quindi è una costante immaginaria per la @prop:hol-modulus-constant. Per $z = 0$ l'integrale è la media di $u$, che è $\operatorname{Re} f(0)$. Quindi la differenza è $0$ in $z = 0$.
:::

::: lean prop:harm-schwarz-formula
:::

Per esempio, sia $u(e^{it}) = \cos t$. Sviluppa $\frac{e^{it} + z}{e^{it} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-int}$ e integra termine a termine il prodotto con $\cos t$. Sopravvive solo il termine con $n = 1$, e l'integrale è $z$. Quindi le funzioni olomorfe con parte reale $\cos t$ sulla circonferenza sono $z + ic$ con $c$ reale.

## Calcolare l'integrale di Poisson

La funzione integranda dell'integrale di Poisson ha periodo $2\pi$ in $t$. Il metodo dei trapezi su $N$ punti equidistanti è lo strumento adatto, come nel Capitolo 4 (@prop:cif-trapezoid-error).

::: algorithm alg:harm-poisson (Integrale di Poisson con il metodo dei trapezi)
Input: valori al bordo $g$, un punto $z = re^{i\theta}$ con $r < 1$, e un numero $N$ di nodi.

1. Per $k = 0, \dots, N - 1$ poni $t_k = 2\pi k/N$.
2. restituisci $\frac{1}{N} \sum_{k = 0}^{N - 1} P_r(\theta - t_k) \, g(t_k)$.
:::

La funzione Go seguente realizza questo calcolo.

```go file=examples/N5/poisson/poisson.go region=poisson
var s float64
for k := 0; k < n; k++ {
    t := 2 * math.Pi * float64(k) / float64(n)
    s += Kernel(r, phi-t) * g(t)
}
return s / float64(n), nil
```

I coefficienti di Fourier di $t \mapsto P_r(\theta - t)$ sono $r^{|n|} e^{-in\theta}$. Quindi per un polinomio trigonometrico $g$ di grado $d$ l'errore è al più una costante per $r^{N - d}$, e decresce rapidamente quando $r$ non è vicino a $1$. I test verificano $u = x$, $x^2 - y^2$ e $1 + 3x^2 y - y^3$ in tre punti con $N = 64$; gli errori sono inferiori a $10^{-11}$.

Se i dati hanno un salto, l'accuratezza dipende dal nucleo. Vicino a $r = 1$ il suo picco ha ampiezza $1 - r$, e i nodi devono essere abbastanza fitti da vederlo. Per il gradino dell'@eq:harm-step in $z = ir$, con $N = 64$ si ottiene un errore $2 \cdot 10^{-3}$ per $r = 0.9$, ma un valore $3.2$ invece di $0.997$ per $r = 0.99$. Con $N = 256$ l'errore a $r = 0.99$ è ancora $0.17$. Serve un $N$ grande rispetto a $1/(1 - r)$.

## Rilassamento su una griglia

Un secondo metodo non usa alcuna formula e funziona su qualsiasi regione. Ricopri il disco con una griglia quadrata di passo $h$. Per la @prop:hder-five-point, una funzione armonica in un nodo è vicina alla media dei valori nei quattro nodi vicini. Il rilassamento rende esatta questa relazione, un passo alla volta.

::: algorithm alg:harm-relax (Rilassamento di Jacobi)
Input: valori al bordo $g$, una griglia di passo $h = 2/m$ sul quadrato $[-1, 1]^2$, e una tolleranza.

1. In ogni nodo esterno al disco aperto, fissa il valore di $g$ nel punto più vicino della circonferenza. In ogni nodo interno, comincia con $0$.
2. Sostituisci il valore in ogni nodo interno con la media dei valori vecchi nei suoi quattro vicini.
3. Ripeti il passo 2 finché la variazione massima è inferiore alla tolleranza.
:::

```go file=examples/N5/poisson/poisson.go region=relax
var change float64
for i := 1; i < m; i++ {
    for j := 1; j < m; j++ {
        if !g.Inside[i][j] {
            continue
        }
        v := (g.U[i-1][j] + g.U[i+1][j] + g.U[i][j-1] + g.U[i][j+1]) / 4
        change = math.Max(change, math.Abs(v-g.U[i][j]))
        next[i][j] = v
    }
}
g.U, next = next, g.U
```

Per $g(t) = \cos 2t$ la soluzione è $x^2 - y^2$. Con $m = 20$, $40$ e $80$ e tolleranza $10^{-10}$, il rilassamento richiede $309$, $1141$ e $4171$ scansioni, e gli errori massimi nei nodi sono $0.057$, $0.040$ e $0.020$. L'errore è dell'ordine di $h$. Deriva dai nodi vicini alla circonferenza, che assumono il valore al bordo di un punto a distanza fino a $h$. Il numero di scansioni cresce come $m^2$. Per il disco l'integrale di Poisson è più veloce e più accurato; per altre regioni il rilassamento funziona comunque.

::: check chk:harm-dirichlet
1. Risolvi il problema di Dirichlet nel disco con valori al bordo $\sin^2 \theta$.
2. Trova una funzione olomorfa $f$ su $\mathbb{D}$ con $\operatorname{Re} f = \cos 2\theta + \sin \theta$ sulla circonferenza e $f(0) = 0$.
3. Usa l'@eq:harm-step per trovare $u(0)$ e il limite di $u(ir)$ per $r \to 1$.
:::
