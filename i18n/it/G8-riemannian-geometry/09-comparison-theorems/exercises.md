---
title: Esercizi
source: content/G8-riemannian-geometry/09-comparison-theorems/exercises.md
source_hash: "4876e23f"
translator: agent
reviewed_by: ""
---

::: exercise exr:rtop-right-angle {level=1}
Calcola la distanza tra gli estremi della cerniera con lati $1$, $1$ e angolo $90°$ per $k = 1, 0, -1$.
:::

::: exercise exr:rtop-conjugate-bounds {level=1}
Sia $M$ completa, $n \ge 2$ e $1 \le K \le 4$. Fra quali limiti si trova la distanza dal primo punto coniugato lungo una geodetica di velocità unitaria? Mostra con due sfere che tutti e due i limiti si realizzano.
:::

::: exercise exr:rtop-pinching {level=1}
Trova il pinching degli sferoidi con semiassi $1, 1, 1.2$ e $1, 1, 0.8$. Si applica il @thm:rtop-sphere?
:::

::: exercise exr:rtop-hexagonal {level=1}
Trova generatori corti del reticolo generato da $(1, 0)$ e $(\frac12, \frac{\sqrt3}{2})$. Quali angoli sono possibili tra loro?
:::

::: exercise exr:rtop-circle {level=2}
Sia $M$ una superficie completa e connessa con $K \ge k$, $p \in M$ e $0 < r < D_k$. Dimostra che i punti $\exp_p(r\xi)$ con $\xi$ versore e $c(\xi) > r$ formano curve di lunghezza totale al massimo $2\pi \, \mathrm{sn}_k(r)$. Per $r < \operatorname{inj}(p)$ si tratta di tutta la circonferenza.
:::

::: exercise exr:rtop-revolution {level=2}
Sia $g = dr^2 + f(r)^2 d\theta^2$ per $0 < r < b$, con $f > 0$, $f(0) = 0$ e $f'(0) = 1$, e sia $K = -\frac{f''}{f} \ge k$.

1. Dimostra $\operatorname{Hess} r \le \frac{\mathrm{cs}_k(r)}{\mathrm{sn}_k(r)}(g - dr^2)$ derivando $f' \, \mathrm{sn}_k - f \, \mathrm{cs}_k$.
2. Supponi che ci sia uguaglianza in un punto $r_0$. Dimostra che $K = k$ per $r \le r_0$.
:::

::: exercise exr:rtop-equivalent {level=2}
Dimostra il @lem:rtop-equivalent.
:::

::: exercise exr:rtop-long-sides {level=2}
Sulla sfera di raggio $\frac23$ prendi una cerniera con due lati di lunghezza $\pi$ e angolo $\frac{\pi}{2}$. Calcola la distanza fra gli estremi e confrontala con $\operatorname{side}_1(\pi, \pi, \frac{\pi}{2})$. Quale ipotesi del @thm:rtop-toponogov non è soddisfatta?
:::

::: exercise exr:rtop-angle-sum {level=2}
Sia $M$ completa e connessa con $K \ge 0$. Dimostra che gli angoli di un triangolo con tre lati minimi hanno somma almeno $\pi$. Ora sia $K \ge 1$ e ogni lato abbia lunghezza $1$. Trova un limite migliore.
:::

::: exercise exr:rtop-diameter-pi {level=3}
Sia $M$ completa e connessa, $n \ge 2$, $K \ge 1$ e $d(p, q) = \pi$. Dimostra che $d(q, c(t)) = \pi - t$ per ogni geodetica $c$ di velocità unitaria da $p$ e $0 \le t \le \pi$. Quindi ogni geodetica di questo tipo raggiunge $q$ al tempo $\pi$.
:::

::: exercise exr:rtop-horoball {level=3}
Sia $M$ completa e connessa con $K \ge 0$ e $\gamma$ una semiretta geodetica. Sia $B$ l'unione di tutte le palle aperte di raggio $T > 0$ attorno a $\gamma(T)$, che si chiama *oropalla*. Dimostra che $M \setminus B$ è totalmente convessa: una geodetica $c \colon [0, L] \to M$ i cui estremi stanno in $M \setminus B$ resta in $M \setminus B$. Studia $h_T(t) = d(\gamma(T), c(t)) - T$ per $T \to \infty$.
:::

::: exercise exr:rtop-closed-length {level=3}
Sia $M$ una superficie compatta, connessa e orientabile con $0 < K \le 1$. Dimostra che ogni geodetica chiusa non costante ha lunghezza almeno $2\pi$, anche se incontra se stessa. Mostra lo stesso per i lacci geodetici, che possono avere un angolo in $c(0)$.
:::

::: exercise exr:rtop-two-balls {level=3}
Sia $h \colon S^{n-1} \to S^{n-1}$ un omeomorfismo. Incolla due palle chiuse unitarie di $\mathbb{R}^n$ con $x \sim h(x)$, dove $x$ sta sul bordo della prima e $h(x)$ sul bordo della seconda. Dimostra che il risultato è omeomorfo a $S^n$. La tua dimostrazione dà un diffeomorfismo se $h$ lo è?
:::

::: exercise exr:rtop-count {level=3}
Siano $m$ versori di $\mathbb{R}^n$ con angoli a due a due di almeno $60°$.

1. Migliora la stima della dimostrazione del @thm:rtop-gromov-generators fino a $m \le 3^n - 1$.
2. Dimostra che $m \le 6$ per $n = 2$, e che $6$ è realizzabile.
:::

::: exercise exr:rtop-perimeter {level=3}
Sia $M$ completa e connessa, $n \ge 2$, $K \ge 1$. Tre punti sono uniti da tre geodetiche minime di lunghezze $a$, $b$, $d$. Non usare la parte 2 del @thm:rtop-toponogov.

1. Dimostra che $a + b + d \le 2\pi$. Confronta $\cos d(p, c(t))$ con $-\cos(t - \pi + a)$, dove $c$ è il lato opposto a $p$.
2. Dimostra che $\operatorname{diam} M = \pi$ se $a + b + d = 2\pi$.
:::

::: exercise exr:rtop-diameter-limit {level=4 source=groveshiohama1977}
1. Dimostra che $\mathbb{R}P^n$ e $\mathbb{C}P^n$, $n \ge 2$, con le metriche con $K = 1$ e $1 \le K \le 4$, hanno diametro $\frac{\pi}{2}$ e non sono omeomorfi a sfere.
2. Sia $\Gamma \ne \{1\}$ un gruppo finito di isometrie di $S^n$, $n \ge 2$, in cui solo $1$ ha punti fissi. Dimostra che $\operatorname{diam}(S^n/\Gamma) \le \frac{\pi}{2}$.
3. Sia $M$ completa e connessa, $n \ge 2$, $K \ge 1$ e $\operatorname{diam} M = d(p, q) = \frac{\pi}{2}$. Dimostra che un punto $x \ne p, q$ critico per $p$ soddisfa $d(p, x) = \frac{\pi}{2}$ oppure $d(q, x) = \frac{\pi}{2}$.
4. Quali punti di $\mathbb{R}P^n$ e $\mathbb{C}P^n$ sono critici per $p$?
:::

::: exercise exr:rtop-thousand {level=2 compute=true}
Prendi $1000$ cerniere casuali sull'ellissoide della @sec:rtop-computing, con lati compresi fra $0.25$ e $1.25$. Verifica che ogni distanza fra gli estremi è compresa tra quelle dei modelli per la curvatura minima e per quella massima. In che posizione sta tra le due?
:::

::: exercise exr:rtop-lean {level=2 lean=true}
Dimostra in Lean l'ultimo passo del @lem:rtop-sturm, con i ruoli di $f$ e $g$ scambiati.

```lean
example (f g : ℝ → ℝ) (b : ℝ) (hf : Differentiable ℝ f) (hg : Differentiable ℝ g)
    (hpos : ∀ t ∈ Set.Ioo 0 b, 0 < g t)
    (hW : ∀ t ∈ Set.Ioo 0 b, 0 ≤ deriv f t * g t - f t * deriv g t) :
    MonotoneOn (fun t => f t / g t) (Set.Ioo 0 b) := by
  sorry
```
:::
