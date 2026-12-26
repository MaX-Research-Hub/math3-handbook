---
title: Migliore approssimazione
source: content/N3-real-analysis/14-stone-weierstrass/07-sw-chebyshev.md
source_hash: "c8de9c2e"
translator: agent
reviewed_by: ""
---

Il teorema di Weierstrass dice che i polinomi si avvicinano quanto si vuole a ogni $f \in C[a, b]$. Non dice invece quanto si può avvicinare un polinomio di dato grado. In questa sezione $P_n$ è lo spazio dei polinomi a coefficienti reali di grado al più $n$, un sottospazio lineare di $C[a, b]$ di dimensione $n + 1$, e $\lVert \cdot \rVert$ è la norma del sup su $[a, b]$.

## Esistenza

::: definition def:sw-best-approximation (Migliore approssimazione uniforme)
Sia $f \in C[a, b]$ e $n \ge 0$. Il numero
$$ E_n(f) = \inf_{p \in P_n} \lVert f - p \rVert $$
si dice errore della migliore approssimazione di grado $n$. Un polinomio $p^* \in P_n$ con $\lVert f - p^* \rVert = E_n(f)$ è una **migliore approssimazione uniforme** di grado $n$ di $f$.
:::

::: lean def:sw-best-approximation
:::

I numeri $E_n(f)$ decrescono al crescere di $n$, poiché $P_n \subseteq P_{n+1}$, e tendono a $0$ per il teorema di Weierstrass.

::: proposition prop:sw-best-exists (Esiste una migliore approssimazione)
Per ogni $f \in C[a, b]$ e $n \ge 0$ esiste una migliore approssimazione uniforme di grado $n$ di $f$.
:::

::: proof
Sia $B = \{ p \in P_n : \lVert p \rVert \le 2 \lVert f \rVert \}$. Lo spazio $P_n$ ha dimensione finita, quindi l'insieme chiuso e limitato $B$ è compatto per il @cor:nsp-finite-dim. L'applicazione $p \mapsto \lVert f - p \rVert$ è continua, quindi ammette un minimo su $B$ in un opportuno $p^*$ (@thm:mcont-extreme-value). Per $p \notin B$,
$$ \lVert f - p \rVert \ge \lVert p \rVert - \lVert f \rVert > \lVert f \rVert = \lVert f - 0 \rVert \ge \lVert f - p^* \rVert , $$
poiché $0 \in B$. Dunque $p^*$ è un minimo su tutto $P_n$.
:::

Per $n = 0$ la risposta è esplicita. Sia $M$ il massimo e $m$ il minimo di $f$. La costante migliore è $c = (M + m)/2$, con errore $E_0(f) = (M - m)/2$. L'errore $f - c$ assume il valore $E_0(f)$ in un punto in cui $f = M$ e il valore $-E_0(f)$ in un punto in cui $f = m$. Il teorema di Chebyshev dice che un'alternanza di segni di questo tipo caratterizza la migliore approssimazione per ogni $n$.

## Equioscillazione

::: proposition prop:sw-vallee-poussin (Stima dal basso di de la Vallée Poussin)
Sia $f \in C[a, b]$ e $p \in P_n$. Supponiamo che in $n + 2$ punti $a \le x_0 < x_1 < \dots < x_{n+1} \le b$ i valori $f(x_i) - p(x_i)$ siano non nulli e di segno alterno. Allora
$$ E_n(f) \ge \min_{0 \le i \le n+1} |f(x_i) - p(x_i)| . $$
:::

::: proof
Sia $\mu$ il minimo al secondo membro e supponiamo che qualche $q \in P_n$ abbia $\lVert f - q \rVert < \mu$. Allora $r = q - p = (f - p) - (f - q)$ appartiene a $P_n$. In ogni $x_i$ il termine $(f - p)(x_i)$ ha valore assoluto almeno $\mu$, mentre $|(f - q)(x_i)| < \mu$. Quindi $r(x_i)$ ha il segno di $(f - p)(x_i)$ e questi segni si alternano. Per il teorema dei valori intermedi (@thm:intermediate-value), $r$ ha uno zero in ciascuno dei $n + 1$ intervalli $(x_{i-1}, x_i)$. Un polinomio di grado al più $n$ con $n + 1$ zeri è $0$, ma $r(x_0) \ne 0$. Quindi $\lVert f - q \rVert \ge \mu$ per ogni $q \in P_n$.
:::

::: theorem thm:sw-equioscillation (Teorema di equioscillazione di Chebyshev)
Sia $f \in C[a, b]$ e $p \in P_n$, e poniamo $E = \lVert f - p \rVert$. Allora $p$ è una migliore approssimazione uniforme di grado $n$ di $f$ esattamente quando esistono $n + 2$ punti $a \le x_0 < x_1 < \dots < x_{n+1} \le b$ e un segno $\sigma \in \{1, -1\}$ tali che
$$ f(x_i) - p(x_i) = \sigma (-1)^i E \qquad (i = 0, 1, \dots, n + 1) . $$
:::

La condizione dice che l'errore raggiunge il suo massimo valore assoluto $n + 2$ volte, con segni alterni. Questa è l'**equioscillazione**. La @fig:sw-remez-error la mostra per $e^x$ e $n = 3$.

::: proof
Se $E = 0$, allora $f = p$, ed entrambe le affermazioni valgono, con punti qualsiasi. Sia $E > 0$ e poniamo $e = f - p$.

Supponiamo dapprima che i punti esistano. Per la @prop:sw-vallee-poussin, $E_n(f) \ge E = \lVert f - p \rVert$, quindi $p$ è una migliore approssimazione.

Viceversa, sia $p$ una migliore approssimazione e supponiamo che non esistano $n + 2$ punti come nel teorema. Costruiamo $q \in P_n$ e $\lambda > 0$ con $\lVert e - \lambda q \rVert < E$. Allora $p + \lambda q$ sarebbe un'approssimazione migliore, il che è impossibile.

Per il @thm:mcont-heine-cantor esiste un $\delta > 0$ tale che $|e(s) - e(t)| < E/2$ per $|s - t| < \delta$. Dividiamo $[a, b]$ in intervalli chiusi di lunghezza minore di $\delta$. Segniamo un intervallo quando contiene un punto $t$ con $|e(t)| = E$. Su un intervallo segnato vale $|e| > E/2$, quindi lì $e$ ha un solo segno. Due intervalli segnati di segno opposto non possono avere un estremo comune, perché allora $e$ sarebbe sopra $E/2$ e sotto $-E/2$ in quel punto.

Procediamo da sinistra a destra e raggruppiamo gli intervalli segnati in blocchi massimali con lo stesso segno, ignorando gli intervalli non segnati. Chiamiamo i blocchi $G_1, \dots, G_k$. I loro segni si alternano e $k \ge 1$, poiché $|e|$ assume il valore $E$. Se $k \ge n + 2$, un punto con $|e| = E$ in ciascuno dei primi $n + 2$ blocchi dà punti come nel teorema. Dunque $k \le n + 1$.

Tra l'ultimo intervallo di $G_j$ e il primo intervallo di $G_{j+1}$ c'è almeno un intervallo non segnato. Scegliamo in esso un punto $z_j$, per $j = 1, \dots, k - 1$, e poniamo
$$ q(t) = \sigma \prod_{j=1}^{k-1} (z_j - t) , $$
con $\sigma = \pm 1$ scelto in modo che $q$ abbia il segno di $e$ su $G_1$. Allora $q \in P_n$, poiché $k - 1 \le n$. Il segno di $q$ cambia esattamente nei punti $z_j$, quindi $q$ ha il segno di $e$ su ogni intervallo segnato, e lì $q \ne 0$.

Gli intervalli non segnati formano un insieme compatto su cui $|e| < E$, quindi lì $|e| \le E'$ per qualche $E' < E$. Scegliamo $\lambda > 0$ con $\lambda \lVert q \rVert < E - E'$ e $\lambda \lVert q \rVert < E/2$. Su un intervallo non segnato vale $|e - \lambda q| \le E' + \lambda \lVert q \rVert < E$. Su un intervallo segnato in cui $e > 0$ si ha $q > 0$, quindi
$$ 0 < \frac E2 - \lambda \lVert q \rVert < e - \lambda q < e \le E , $$
e lo stesso vale con i segni invertiti dove $e < 0$. Dunque $|e - \lambda q| < E$ in ogni punto. Il massimo di $|e - \lambda q|$ è raggiunto in un punto (@thm:mcont-extreme-value), quindi $\lVert e - \lambda q \rVert < E$.
:::

Per $f(x) = e^x$ su $[-1, 1]$ e $n = 1$, l'errore di una retta $c + sx$ è convesso. Quindi può equioscillare solo in $-1$, in un punto interno $x_1$ e in $1$. In $x_1$ l'errore ha un minimo, quindi $e^{x_1} = s$. Le equazioni $e(-1) = E$, $e(x_1) = -E$ e $e(1) = E$ danno
$$ s = \sinh 1 = 1.17520 , \qquad x_1 = \ln s = 0.16144 , \qquad E = \tfrac12 \big( e^{-1} + s x_1 \big) = 0.27880 , $$
e $c = e^{-1} + s - E = 1.26428$. L'@exr:sw-unique mostra che la migliore approssimazione è unica.

## Polinomi di Chebyshev

::: definition def:sw-chebyshev-polynomial (Polinomio di Chebyshev)
Per $n \ge 0$ il **polinomio di Chebyshev** $T_n$ è la funzione su $[-1, 1]$ definita da
$$ T_n(\cos \theta) = \cos n\theta \qquad (0 \le \theta \le \pi) . $$
:::

::: lean def:sw-chebyshev-polynomial
:::

La formula $\cos (n + 1)\theta + \cos (n - 1)\theta = 2 \cos\theta \cos n\theta$ dà la relazione di ricorrenza
$$ T_0(x) = 1 , \qquad T_1(x) = x , \qquad T_{n+1}(x) = 2x T_n(x) - T_{n-1}(x) . $$ {#eq:sw-chebyshev-recurrence}
Dunque $T_n$ è un polinomio di grado $n$, e il suo coefficiente direttivo è $2^{n-1}$ per $n \ge 1$. Per esempio, $T_2(x) = 2x^2 - 1$ e $T_3(x) = 4x^3 - 3x$. Su $[-1, 1]$ vale $|T_n| \le 1$, e
$$ T_n\Big( \cos \frac{k\pi}{n} \Big) = (-1)^k \qquad (k = 0, 1, \dots, n) . $$
Quindi $T_n$ raggiunge il suo massimo valore assoluto $1$ in $n + 1$ punti con segni alterni (@fig:sw-chebyshev). I suoi zeri sono gli $n$ punti $\cos\big( (2k - 1)\pi / (2n) \big)$ per $k = 1, \dots, n$.

::: figure fig:sw-chebyshev {fig=n3-sw-chebyshev width=0.85}
Il polinomio di Chebyshev $T_5(x) = 16x^5 - 20x^3 + 5x$ su $[-1, 1]$. Assume i valori $\pm 1$ nei sei punti $\cos(k\pi/5)$, con segni alterni, e ha cinque zeri. I punti si addensano vicino a $\pm 1$.
:::

::: proposition prop:sw-chebyshev-minimal (I polinomi di Chebyshev hanno la norma minima)
Sia $n \ge 1$. Ogni polinomio $p(x) = x^n + \dots$ di grado $n$ con coefficiente direttivo $1$ soddisfa $\max_{[-1, 1]} |p| \ge 2^{1-n}$. L'uguaglianza vale per $p = 2^{1-n} T_n$.
:::

::: proof
Scriviamo $p = x^n - r$ con $r \in P_{n-1}$. Allora $\max |p| = \lVert x^n - r \rVert \ge E_{n-1}(x^n)$. Il polinomio $r_0 = x^n - 2^{1-n} T_n$ appartiene a $P_{n-1}$, poiché i termini direttivi si annullano a vicenda. L'errore $x^n - r_0 = 2^{1-n} T_n$ assume i valori $\pm 2^{1-n}$ con segni alterni negli $n + 1 = (n - 1) + 2$ punti $\cos(k\pi/n)$. Per il @thm:sw-equioscillation, $r_0$ è una migliore approssimazione di grado $n - 1$, e $E_{n-1}(x^n) = 2^{1-n}$.
:::

Nella formula dell'errore dell'interpolazione polinomiale nei punti $x_0, \dots, x_n$ compare il prodotto $(x - x_0) \cdots (x - x_n)$. È monico di grado $n + 1$, e la sua norma è minima quando gli $x_i$ sono gli zeri di $T_{n+1}$. Per questo motivo l'interpolazione in questi punti si avvicina alla migliore approssimazione, come mostra la tabella qui sotto.

## L'algoritmo di Remez

Per $n \ge 2$ la migliore approssimazione di $e^x$ non ha una forma chiusa. Evgeny Remez diede nel 1934 un algoritmo che trova i punti del @thm:sw-equioscillation mediante scambi successivi. Un insieme di $n + 2$ punti $x_0 < \dots < x_{n+1}$ si chiama riferimento.

::: algorithm alg:sw-remez (L'algoritmo di scambio di Remez)
Entrata: $f \in C[-1, 1]$, il grado $n$, una griglia di $m + 1$ punti e una tolleranza $\tau > 0$. Uscita: $p \in P_n$ e le due stime $|E| \le E_n(f) \le \lVert f - p \rVert$, dove la norma è calcolata sulla griglia.

1. usa la griglia $-1 + 2j/m$ per $j = 0, \dots, m$.
2. parti dal riferimento $x_i = -\cos\big( i\pi/(n + 1) \big)$, i punti in cui $T_{n+1} = \pm 1$.
3. risolvi le $n + 2$ equazioni lineari $p(x_i) + (-1)^i E = f(x_i)$ rispetto agli $n + 1$ coefficienti di $p$ e al numero $E$.
4. calcola $e = f - p$ sulla griglia. Dividi la griglia in tratti in cui $e$ ha un solo segno e prendi in ogni tratto un punto in cui $|e|$ è massimo. Finché ci sono più di $n + 2$ punti, elimina l'estremo con $|e|$ minore.
5. poiché $e$ ha segni alterni sul riferimento, $|E| \le E_n(f)$ per la @prop:sw-vallee-poussin. Fermati quando $\lVert f - p \rVert \le (1 + \tau)|E|$.
6. altrimenti i punti del passo 4 formano il nuovo riferimento. Torna al passo 3.
:::

```go file=examples/N3/approx/approx.go region=remez
for it := 1; it <= 50; it++ {
    c, level := levelled(f, ref) // step 3: the levelled equations
    worst := 0.0
    for i, x := range xs {
        e[i] = f(x) - ChebVal(c, x)
        worst = math.Max(worst, math.Abs(e[i]))
    }
    res = Result{c, math.Abs(level), worst, ref, it}
    if worst <= (1+tol)*math.Abs(level) { // step 5: |E| <= E(n)(f) <= worst
        break
    }
    next := extremes(e, xs, n) // step 4: one extreme in each run of one sign
    if len(next) < n+2 {
        break // the grid is too coarse to see n+2 runs
    }
    ref = next // step 6: the exchange
}
```

Il programma memorizza $p$ con i suoi coefficienti nella base $T_0, \dots, T_n$, e così i sistemi lineari restano ben condizionati. Per $f(x) = e^x$, con una griglia di $200001$ punti e $\tau = 10^{-9}$, il test stampa i numeri di questa tabella. La colonna «interpolante» dà l'errore del polinomio che interpola $e^x$ negli zeri di $T_{n+1}$.

| $n$ | errore migliore | giri | interpolante | rapporto |
| --- | --- | --- | --- | --- |
| 1 | $2.7880 \cdot 10^{-1}$ | 2 | $3.7225 \cdot 10^{-1}$ | 1.335 |
| 2 | $4.5017 \cdot 10^{-2}$ | 3 | $5.6468 \cdot 10^{-2}$ | 1.254 |
| 3 | $5.5284 \cdot 10^{-3}$ | 3 | $6.6569 \cdot 10^{-3}$ | 1.204 |
| 4 | $5.4667 \cdot 10^{-4}$ | 3 | $6.3970 \cdot 10^{-4}$ | 1.170 |
| 5 | $4.5206 \cdot 10^{-5}$ | 3 | $5.1796 \cdot 10^{-5}$ | 1.146 |
| 6 | $3.2109 \cdot 10^{-6}$ | 3 | $3.6201 \cdot 10^{-6}$ | 1.127 |

Qui bastano tre giri del passo 3, perché il riferimento iniziale è vicino a quello finale. Per $n = 1$ l'errore migliore coincide con $E = 0.27880$ qui sopra. Per $n = 3$ il riferimento finale è $-1$, $-0.6822$, $0.0495$, $0.7317$ e $1$, e la @fig:sw-remez-error mostra l'errore.

::: figure fig:sw-remez-error {fig=n3-sw-remez-error width=0.85}
L'errore $e^x - p_3^*(x)$ della migliore approssimazione di grado $3$ di $e^x$ su $[-1, 1]$, con $p_3^*(x) = 0.99458 + 0.99567x + 0.54297x^2 + 0.17953x^3$. Assume i valori $\pm 0.0055284$ (rette tratteggiate) nei cinque punti $-1$, $-0.6822$, $0.0495$, $0.7317$ e $1$, con segni alterni.
:::

::: check chk:sw-chebyshev
1. Trova la migliore approssimazione di grado $0$ di $x^2$ su $[-1, 2]$ e i punti di equioscillazione.
2. Usa l'@eq:sw-chebyshev-recurrence per calcolare $T_4$ e verifica che $T_4(\cos(\pi/4)) = -1$.
3. Qual è il valore minimo di $\max_{[-1, 1]} |x^3 + a x^2 + b x + c|$?
:::
