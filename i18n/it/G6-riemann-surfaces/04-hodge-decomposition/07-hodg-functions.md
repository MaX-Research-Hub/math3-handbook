---
title: Esistenza delle funzioni
source: content/G6-riemann-surfaces/04-hodge-decomposition/07-hodg-functions.md
source_hash: "58b0e1b9"
translator: agent
reviewed_by: ""
---

Un differenziale meromorfo è $df$ per una funzione meromorfa $f$ quando tutti i suoi periodi sono $0$. Su una superficie compatta di genere $g$ queste sono $2g$ condizioni lineari. L'ultima sezione dà tanti parametri quanti ne vogliamo.

## Conteggio dei parametri

::: theorem thm:hodg-functions-exist (Esistenza di funzioni meromorfe) {lean="none: the proof needs differentials with given singularities and the count of harmonic differentials by the genus, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g$, siano $p_1, \dots, p_k$ punti distinti di $X$ e siano $n_1, \dots, n_k \ge 1$. Sia $V$ lo spazio delle funzioni meromorfe su $X$ che sono olomorfe fuori da $p_1, \dots, p_k$ e che hanno in ogni $p_i$ un polo di ordine al più $n_i$ o nessun polo. Allora

$$ \dim_{\mathbb{C}} V \ge n_1 + \dots + n_k + 1 - g . $$ {#eq:hodg-riemann-inequality}

In particolare, per ogni $p \in X$ esiste una funzione meromorfa non costante su $X$ il cui unico polo è $p$, di ordine al più $g + 1$.
:::

::: proof
Sia $N = n_1 + \dots + n_k$ e sia $z_i$ una carta in $p_i$ con $z_i(p_i) = 0$. Per il @thm:hodg-singularities esiste per $1 \le m \le n_i$ un differenziale meromorfo $\sigma_{i, m}$ il cui unico polo è $p_i$, con parte principale $dz_i / z_i^{m+1}$. Sia $W$ lo spazio generato da $\Omega(X)$ e da tutti i $\sigma_{i, m}$. In una somma $\alpha + \sum c_{i, m} \sigma_{i, m}$ con $\alpha \in \Omega(X)$ i numeri $c_{i, m}$ sono i coefficienti delle parti principali. Quindi la somma è $0$ solo se tutti i $c_{i, m}$ sono $0$ e $\alpha = 0$. Per il @thm:hodg-dimension, $\dim W = N + g$.

*Forme chiuse su tutto $X$.* Siano $D_i$ dischi di carta disgiunti attorno ai punti $p_i$ e sia $\chi_i \in C^\infty_c(D_i)$ uguale a $1$ vicino a $p_i$. Ogni $\sigma \in W$ ha residuo $0$ in $p_i$. Quindi su $D_i$ la sua serie di Laurent ha una primitiva $G_i$, una funzione meromorfa su $D_i$ il cui unico polo è $p_i$. La forma
$$ \tilde\sigma = \sigma - \sum_i d(\chi_i G_i) $$ {#eq:hodg-smooth-representative}
è $0$ vicino a ogni $p_i$. Quindi è una $1$-forma chiusa e liscia su $X$. Una scelta diversa di $G_i$ aggiunge a $G_i$ una costante $c$, e $- d(c \chi_i)$ a $\tilde\sigma$, quindi la classe $[\tilde\sigma] \in H^1(X; \mathbb{C})$ dipende solo da $\sigma$. L'applicazione $\sigma \mapsto [\tilde\sigma]$ è lineare da uno spazio di dimensione $N + g$ a uno spazio di dimensione $2g$. Sia $W_0$ il suo nucleo. Allora $\dim W_0 \ge N - g$.

*Ritorno alle funzioni.* Sia $\sigma \in W_0$. Allora $\tilde\sigma = dS$ con $S$ liscia su $X$, e $\sigma = df$ per $f = S + \sum_i \chi_i G_i$ fuori dai punti $p_i$. Poiché $\sigma$ ha tipo $(1, 0)$, $\bar\partial f = 0$, quindi $f$ è olomorfa fuori dai $p_i$. Vicino a $p_i$, $f - G_i$ è costante, quindi $f$ è meromorfa in $p_i$. Poiché $\sigma$ ha un polo di ordine al più $n_i + 1$, o nessun polo, $f \in V$. Quindi l'immagine dell'applicazione lineare $d$ su $V$ contiene $W_0$. Il suo nucleo è lo spazio delle costanti, quindi $\dim V \ge (N - g) + 1$.

Per l'ultima affermazione prendi $k = 1$, $p_1 = p$ e $n_1 = g + 1$. Allora $\dim V \ge 2$, quindi $V$ contiene una funzione non costante. Non è olomorfa su $X$ per il @thm:rsurf-compact-constant, quindi ha un polo in $p$.
:::

La disuguaglianza @eq:hodg-riemann-inequality è la metà di Riemann del teorema di Riemann-Roch. Il Capitolo 6 calcola la differenza tra i suoi due membri.

Per $g = 0$ la funzione ha un polo semplice, quindi è un'applicazione biolomorfa $X \to \mathbb{P}^1$ (@cor:brc-simple-pole). Ogni superficie di Riemann compatta di genere $0$ è $\mathbb{P}^1$. Per $g = 1$ l'ordine è $2$, come per $\wp$. L'ordine $1$ non è possibile per $g \ge 1$, per lo stesso corollario. Sulla superficie $y^2 = x^5 - 1$ di genere $2$, la funzione $x$ ha un polo di ordine $2$ in $\infty$, meno del massimo $3$. Per la maggior parte dei punti di questa superficie l'ordine $3$ è necessario, come mostra il Capitolo 6.

Diversi risultati dei Capitoli 2 e 3, come il @thm:sdf-degree, furono enunciati per superfici compatte con una funzione meromorfa non costante. Ora valgono per tutte le superfici di Riemann compatte.

## Punti e carte

::: proposition prop:hodg-separate (Le funzioni separano i punti e danno carte) {lean="none: the proof needs differentials with given singularities on a surface, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta.

1. Per $p \ne q$ in $X$ esiste una funzione meromorfa $f$ su $X$ con $f(p) \ne f(q)$ in $\mathbb{P}^1$.
2. Per ogni $p \in X$ esiste una funzione meromorfa su $X$ con uno zero semplice in $p$. È una carta vicino a $p$.
:::

::: proof
1. Una funzione non costante il cui unico polo è $p$ ha $f(p) = \infty \ne f(q)$.
2. Sia $V_n$ lo spazio delle funzioni meromorfe il cui unico polo è $p$, di ordine al più $n$, insieme alle costanti. Se $f_1, f_2 \in V_n$ hanno un polo di ordine $n$, allora $f_1 - c f_2 \in V_{n-1}$ per qualche $c$. Quindi $\dim V_n - \dim V_{n-1}$ vale $1$ se qualche funzione ha un polo di ordine esattamente $n$ in $p$ e nessun altro polo, e vale $0$ altrimenti. Ora $\dim V_0 = 1$ e $\dim V_{2g + 2} \ge g + 3$ per l'@eq:hodg-riemann-inequality. Quindi almeno $g + 2$ tra gli ordini $1, \dots, 2g + 2$ si realizzano. Questi numeri formano le $g + 1$ coppie $(1, 2), (3, 4), \dots, (2g + 1, 2g + 2)$. Quindi tutti e due i numeri $m$ e $m + 1$ di almeno una coppia si realizzano, con le funzioni $f_m$ e $f_{m+1}$. Il quoziente $f_m / f_{m+1}$ ha uno zero di ordine $(m + 1) - m = 1$ in $p$.
:::

Quindi una superficie di Riemann compatta ha tante funzioni meromorfe quante una curva data da equazioni. Il Capitolo 8 usa questo fatto per dimostrare che ogni superficie di Riemann compatta è una curva algebrica.

## Principio di Dirichlet

::: definition def:hodg-energy (Energia di Dirichlet)
Sia $u$ una funzione reale liscia su $\bar{\mathbb{D}}$, cioè la restrizione di una funzione liscia su un disco più grande. La sua *energia* è $E(u) = \int_{\mathbb{D}} (u_x^2 + u_y^2) \, dx \, dy = \int_{\mathbb{D}} du \wedge \star du$.
:::

::: lean def:hodg-energy
:::

L'energia non cambia con un cambiamento biolomorfo di coordinate, poiché $\star$ non cambia. Il numero $E(u)$ non va confuso con lo spazio $E$.

::: proposition prop:hodg-dirichlet-principle (Principio di Dirichlet nel disco) {lean="none: the proof needs the formula of Green on the disc, and Mathlib has the divergence theorem only on rectangular boxes"}
Sia $g$ una funzione reale liscia sulla circonferenza unitaria e sia $u$ la soluzione del problema di Dirichlet in $\mathbb{D}$ con valori al bordo $g$. Se $u$ è liscia su $\bar{\mathbb{D}}$ nel senso della @def:hodg-energy, allora per ogni $v$ reale liscia su $\bar{\mathbb{D}}$ con $v = g$ sulla circonferenza

$$ E(v) = E(u) + E(v - u) \ge E(u) , $$ {#eq:hodg-dirichlet-principle}

con uguaglianza solo per $v = u$.
:::

::: proof
Sia $w = v - u$, quindi $w = 0$ sulla circonferenza. Allora $dw \wedge \star du = d(w \star du) - w \, d \star du = d(w \star du)$, poiché $u$ è armonica. Per il teorema di Stokes sul disco chiuso, $\int_{\mathbb{D}} dw \wedge \star du = \int_{\partial \mathbb{D}} w \star du = 0$. Quindi i termini misti in $E(u + w)$ si annullano e $E(v) = E(u) + E(w)$. Se $E(w) = 0$, allora $dw = 0$, e $w$ è costante e $0$ sulla circonferenza.
:::

Questo è il **principio di Dirichlet** per il disco: tra le funzioni con valori al bordo assegnati, quella armonica ha l'energia minima. Per un polinomio trigonometrico $g(\theta) = \sum_{|n| \le N} c_n e^{in\theta}$ la soluzione è il polinomio $u = \sum_{|n| \le N} c_n r^{|n|} e^{in\theta}$ in $x$ e $y$, quindi la proposizione si applica. Per una funzione $g$ soltanto continua la funzione armonica $u$ esiste comunque (@thm:harm-dirichlet-disc), ma la sua energia può essere infinita. Per $g(\theta) = \sum_{k \ge 1} 2^{-k} \cos(4^k \theta)$ l'energia di $u$ su $|z| < r$ è $\pi \sum_k 4^k \cdot 4^{-k} r^{2 \cdot 4^k}$, che tende a $\infty$ per $r \to 1$. Quindi l'energia minima non può servire a definire $u$ per ogni $g$ continua.

::: example ex:hodg-energy (Energie di due famiglie)
Sia $u = x^2 - y^2 = r^2 \cos 2 \theta$. Allora $|\nabla u|^2 = 4 r^2$ e $E(u) = 2 \pi \int_0^1 4 r^3 \, dr = 2 \pi$. Le funzioni $v_t = u + t (1 - r^2)$ hanno gli stessi valori al bordo, e $E(v_t) = 2 \pi + t^2 \cdot 2 \pi \int_0^1 4 r^3 \, dr = 2 \pi (1 + t^2)$. Per ogni reale $k > 0$ la funzione $r^k \cos 2 \theta$ è liscia lontano da $0$, e il suo integrale di energia è

$$ \pi \int_0^1 (k^2 + 4) \, r^{2k - 1} \, dr = \pi \, \frac{k^2 + 4}{2k} . $$

Per $k \ne 2$ è maggiore di $2 \pi$, poiché $(k - 2)^2 > 0$. Per $k = 2$ è $E(u)$ (@fig:hodg-energy).
:::

::: figure fig:hodg-energy {fig=g6-hodg-energy width=0.9}
L'energia delle funzioni sul disco con valori al bordo $\cos 2 \theta$. (a) $E(v_t)$ per $v_t = u + t (1 - r^2)$. (b) L'energia di $r^k \cos 2 \theta$ in funzione di $k$. Tutte e due le curve hanno il valore minimo $2 \pi$, nella funzione armonica $u = r^2 \cos 2 \theta$.
:::

Il teorema di proiezione è lo stesso principio su una superficie: $h$ nel @thm:hodg-decomposition è la forma $\omega - df$ di norma minima quando $\omega$ è chiusa. Su una griglia l'energia minima è raggiunta per una ragione semplice, poiché solo un numero finito di valori è incognito.

::: algorithm alg:hodg-relax (Il problema di Dirichlet discreto per media) {lean="none: the proof that the averaging converges needs a discrete maximum principle and a contraction bound, which Mathlib does not have"}
In ingresso: valori nei punti di bordo di una griglia di quadrati e una tolleranza. In uscita: una funzione sulla griglia il cui valore in ogni punto interno è vicino alla media dei quattro vicini.

1. Inizia con il valore $0$ in ogni punto interno.
2. Visita i punti interni in ordine. Sostituisci ogni valore con la media dei quattro valori vicini.
3. Ripeti il passo 2 finché nessun valore cambia per più della tolleranza.
:::

```go file=examples/G6/harmonic/harmonic.go region=relax
// Relax changes the values u[i][j] at the inner points of a rectangular grid
// until no value moves by more than tol in a sweep. The values at the
// boundary stay. It returns the number of sweeps.
func Relax(u [][]float64, tol float64) int {
    for sweep := 1; ; sweep++ {
        move := 0.0
        for i := 1; i < len(u)-1; i++ {
            for j := 1; j < len(u[i])-1; j++ {
                m := (u[i-1][j] + u[i+1][j] + u[i][j-1] + u[i][j+1]) / 4
                move = max(move, math.Abs(m-u[i][j]))
                u[i][j] = m
            }
        }
        if move <= tol {
            return sweep
        }
    }
}
```

L'energia discreta è la somma dei quadrati delle differenze lungo gli spigoli. Sostituire un valore con la media dei suoi vicini rende minima l'energia rispetto a questa sola variabile. Quindi l'energia non aumenta mai. Per valori al bordo da $u = x$ il risultato è $x$ in ogni punto, entro la tolleranza.

::: check chk:hodg-functions
1. Per $g = 1$ e $n = 3$, trova lo spazio $V$ del @thm:hodg-functions-exist per un punto $p = 0$ su un toro $\mathbb{C}/\Lambda$, e la sua dimensione.
2. Su $y^2 = x^5 - 1$ le funzioni $x$ e $y$ hanno poli di ordine $2$ e $5$ in $\infty$ e nessun altro. Trova un quoziente di due monomi $x^i y^j$ con uno zero semplice in $\infty$.
3. Calcola l'energia di $u = \operatorname{Re} z^n$ su $\mathbb{D}$.
:::
