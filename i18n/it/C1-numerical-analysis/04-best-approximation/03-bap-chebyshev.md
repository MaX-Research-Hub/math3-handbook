---
title: Polinomi di Chebyshev
source: content/C1-numerical-analysis/04-best-approximation/03-bap-chebyshev.md
source_hash: "25777257"
translator: agent
reviewed_by: ""
---

La formula d'errore del Capitolo 3 (@thm:itp-error) contiene il polinomio nodale $\ell(x) = (x - x_0) \cdots (x - x_n)$, un polinomio monico di grado $n + 1$. Per rendere piccola la stima per ogni $f$ abbastanza regolare, dobbiamo scegliere i nodi in modo che $\lVert \ell \rVert_\infty$ sia il più piccolo possibile. La domanda è quindi: quale polinomio monico di grado $n$ ha la norma del massimo minima su $[-1, 1]$? La @fig:bap-monic confronta due candidati di grado 5.

::: figure fig:bap-monic {fig=c1-bap-monic width=0.75}
Due polinomi monici di grado 5 su $[-1, 1]$. Il polinomio $x(x^2 - 1)(x^2 - \frac{1}{4})$ con zeri equispaziati (in nero) raggiunge $0.1135$ vicino agli estremi. Il polinomio $2^{-4} T_5$ (in colore) resta tra le linee tratteggiate $\pm \frac{1}{16}$ e le tocca in sei punti (pallini), alternandole.
:::

La risposta è il secondo, un polinomio di Chebyshev riscalato. In N3 questi polinomi compaiono nella dimostrazione del teorema di Weierstrass (@def:sw-chebyshev-polynomial); qui servono le loro proprietà algebriche.

## Definizione e ricorrenza

::: definition def:bap-chebyshev-t (Polinomi di Chebyshev)
Per $n \ge 0$ il polinomio di Chebyshev $T_n$ è la funzione su $[-1, 1]$ definita da
$$ T_n(\cos \theta) = \cos n\theta \qquad (0 \le \theta \le \pi) . $$ {#eq:bap-chebyshev-t}
:::

::: lean def:bap-chebyshev-t
:::

Quindi $T_0 = 1$ e $T_1 = x$. L'identità $\cos (n + 1)\theta + \cos (n - 1)\theta = 2 \cos \theta \cos n\theta$ dà la ricorrenza
$$ T_{n + 1}(x) = 2x \, T_n(x) - T_{n - 1}(x) \qquad (n \ge 1) . $$ {#eq:bap-chebyshev-rec}
Per induzione, $T_n$ è un polinomio di grado $n$ con coefficiente direttivo $2^{n - 1}$ per $n \ge 1$, e $T_n$ è pari se $n$ è pari, dispari se $n$ è dispari. I primi sono
$$ T_2 = 2x^2 - 1 , \qquad T_3 = 4x^3 - 3x , \qquad T_4 = 8x^4 - 8x^2 + 1 . $$
La ricorrenza è anche il modo di calcolare $T_0(x), \dots, T_n(x)$ in un punto:

```go file=examples/C1/approx/approx.go region=chebyshev-recurrence
t := make([]float64, n+1)
t[0] = 1
if n > 0 {
    t[1] = x
}
for k := 1; k < n; k++ {
    t[k+1] = 2*x*t[k] - t[k-1]
}
return t
```

Il test del pacchetto verifica che $T_n(\cos \theta) = \cos n\theta$ entro $10^{-13}$ per $n \le 20$ in cinque angoli.

## Zeri, estremi e ortogonalità

Dall'@eq:bap-chebyshev-t, $T_n$ ha gli $n$ zeri
$$ \xi_j = \cos \frac{(2j - 1)\pi}{2n} \qquad (j = 1, \dots, n) , $$ {#eq:bap-chebyshev-zeros}
e su $[-1, 1]$ assume i suoi valori estremi $\pm 1$ negli $n + 1$ punti $\eta_j = \cos(j\pi/n)$, $j = 0, \dots, n$, con $T_n(\eta_j) = (-1)^{j}$. I punti $\eta_j$ sono i punti di Chebyshev del Capitolo 3 (@def:itp-chebyshev-points). La @fig:bap-chebyshev-t mostra $T_1, \dots, T_5$ con gli zeri e gli estremi di $T_5$.

::: figure fig:bap-chebyshev-t {fig=c1-bap-chebyshev-t width=0.75}
I polinomi di Chebyshev $T_1, \dots, T_4$ (in grigio) e $T_5$ (in colore) su $[-1, 1]$. I cerchi vuoti sono i cinque zeri di $T_5$ e i punti sono i suoi sei punti estremi, dove assume i valori $\pm 1$ con segni alterni.
:::

La sostituzione $x = \cos \theta$, $dx = -\sin \theta \, d\theta$, trasforma il peso $(1 - x^2)^{-1/2}$ in $d\theta$:
$$ \int_{-1}^{1} \frac{T_j(x) T_k(x)}{\sqrt{1 - x^2}} \, dx = \int_0^{\pi} \cos j\theta \cos k\theta \, d\theta = \begin{cases} 0 , & j \ne k , \\ \pi/2 , & j = k \ge 1 , \\ \pi , & j = k = 0 . \end{cases} $$ {#eq:bap-chebyshev-orth}
Quindi i $T_k$ sono i polinomi ortogonali rispetto al peso $(1 - x^2)^{-1/2}$ su $(-1, 1)$, e l'@eq:bap-chebyshev-rec è la loro ricorrenza a tre termini (@thm:bap-three-term) a meno di riscalamento. Gli zeri (@eq:bap-chebyshev-zeros) sono reali, semplici e interni a $(-1, 1)$, come prevede la @prop:bap-zeros-real.

Fuori da $[-1, 1]$ la definizione con coseni non funziona più, ma il polinomio resta definito. Per $\lvert x \rvert \ge 1$,
$$ T_n(x) = \frac{1}{2} \Bigl( \bigl( x + \sqrt{x^2 - 1} \bigr)^{n} + \bigl( x - \sqrt{x^2 - 1} \bigr)^{n} \Bigr) , $$ {#eq:bap-chebyshev-outside}
dato che entrambi i membri soddisfano la ricorrenza con gli stessi $T_0$ e $T_1$. Quindi $T_n(1.1) \approx \frac{1}{2} (1.558)^{n}$: fuori dall'intervallo i polinomi crescono esponenzialmente con $n$. Il Capitolo 8 sfrutta questa crescita per limitare l'errore del metodo del gradiente coniugato.

## La proprietà di minimalità

::: theorem thm:bap-chebyshev-minimal (Proprietà di minimalità dei polinomi di Chebyshev) {lean="none: Mathlib has the Chebyshev polynomials, but not their minimal property in the maximum norm"}
Sia $n \ge 1$. Ogni polinomio monico $p$ di grado $n$ soddisfa
$$ \max_{-1 \le x \le 1} \lvert p(x) \rvert \ge 2^{1 - n} , $$
con uguaglianza per $p = 2^{1 - n} T_n$.
:::

::: proof
Il polinomio $t = 2^{1 - n} T_n$ è monico e $\lVert t \rVert_\infty = 2^{1 - n}$. Supponi che un polinomio monico $p$ abbia $\lVert p \rVert_\infty < 2^{1 - n}$ e poni $q = t - p$. Poiché entrambi sono monici, $\deg q \le n - 1$. Nei punti estremi, $t(\eta_j) = (-1)^{j} 2^{1 - n}$ e $\lvert p(\eta_j) \rvert < 2^{1 - n}$, quindi $q(\eta_j)$ è non nullo con segno $(-1)^{j}$. I segni si alternano negli $n + 1$ punti $\eta_0 > \eta_1 > \dots > \eta_n$, quindi per il teorema dei valori intermedi $q$ ha uno zero in ciascuno degli $n$ intervalli. Un polinomio di grado al più $n - 1$ con $n$ zeri è identicamente nullo, quindi $t = p$, il che contraddice $\lVert p \rVert_\infty < \lVert t \rVert_\infty$.
:::

Il teorema dice che $2^{1 - n} T_n$ è un polinomio monico di norma minima. È l'unico: la @sec:bap-minimax mostra che la migliore approssimazione in norma del massimo è unica, e $x^{n} - 2^{1 - n} T_n$ è la migliore approssimazione di $x^{n}$ da $\mathcal{P}_{n - 1}$. Su un intervallo $[a, b]$ la sostituzione $x = \frac{a + b}{2} + \frac{b - a}{2} s$ dà la norma minima $2 \bigl( \frac{b - a}{4} \bigr)^{n}$.

Per il polinomio nodale, il teorema dà $\lVert \ell \rVert_\infty \ge 2^{-n}$ per qualsiasi scelta di $n + 1$ nodi in $[-1, 1]$. L'uguaglianza vale per gli zeri di $T_{n + 1}$, dove $\ell = 2^{-n} T_{n + 1}$. Con questi nodi il @thm:itp-error dà
$$ \lVert f - p_n \rVert_\infty \le \frac{\lVert f^{(n + 1)} \rVert_\infty}{2^{n} (n + 1)!} , $$ {#eq:bap-chebyshev-nodes}
la migliore stima di questa forma. I punti estremi $\eta_j$ del Capitolo 3 danno $\lVert \ell \rVert_\infty \le 2^{1 - n}$, al più un fattore 2 peggiore: si perde al più un bit. Per nodi equispaziati $\lVert \ell \rVert_\infty$ è maggiore di un fattore che cresce esponenzialmente con $n$; per $n = 4$ è già $0.1135/0.0625 = 1.8$. Un caso contrario: il teorema riguarda solo la norma del massimo. In norma 2 su $[-1, 1]$ con $w = 1$ il polinomio monico di norma minima è un multiplo del polinomio di Legendre $P_n$, per la @prop:bap-unique-2-norm.

::: pitfall pit:bap-chebyshev-leading
Il polinomio $T_n$ non è monico: il suo coefficiente direttivo è $2^{n - 1}$. L'affermazione «$T_n$ è il polinomio più piccolo su $[-1, 1]$» è falsa così com'è, poiché $\lVert T_n \rVert_\infty = 1$ e il polinomio nullo è più piccolo. La proprietà di minimalità confronta i polinomi monici oppure, equivalentemente, i polinomi con lo stesso coefficiente direttivo.
:::

::: check chk:bap-chebyshev
1. Calcola $T_5$ dall'@eq:bap-chebyshev-rec e verifica che $T_5(\cos \frac{\pi}{5}) = -1$.
2. Qual è il valore minimo di $\lVert p \rVert_\infty$ su $[0, 2]$ tra i polinomi monici $p$ di grado 3?
3. Usa l'@eq:bap-chebyshev-nodes per stimare l'errore di interpolazione di $\sin$ nei 6 zeri di $T_6$ su $[-1, 1]$.
:::
