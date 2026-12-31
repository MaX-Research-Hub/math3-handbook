---
title: Esercizi
source: content/G8-riemannian-geometry/12-bochner-method/exercises.md
source_hash: "fa5effe9"
translator: agent
reviewed_by: ""
---

::: exercise exr:boch-divergence {level=1}
Sia $\omega$ una $1$-forma e $X = \omega^\sharp$. Dimostra che $\delta\omega = -\operatorname{div} X$ e scrivi $\delta\omega$ in una carta.
:::

::: exercise exr:boch-circle-sphere {level=1}
Trova tutte le $1$-forme armoniche di $S^1 \times S^2$ con la metrica prodotto. Non usare il teorema di Hodge.
:::

::: exercise exr:boch-sphere-radius {level=1}
Trova $\operatorname{Ric}$, la limitazione del @thm:boch-lichnerowicz e $\lambda_1$ per la sfera $S^n(r)$, $n \ge 2$.
:::

::: exercise exr:boch-flat-killing {level=1}
Trova tutti i campi di Killing di un toro piatto $\mathbb{R}^n/\Lambda$. Per quali $n$ si raggiunge la limitazione della @prop:boch-killing-number?
:::

::: exercise exr:boch-star {level=2}
Sia $M$ orientata. Usa l'@eq:boch-star per dimostrare che $\star\Delta_H = \Delta_H\star$. Quindi la stella di Hodge di una forma armonica è armonica. Che cosa segue per le dimensioni di $\mathcal{H}^k(M)$?
:::

::: exercise exr:boch-product-tori {level=2}
Siano $S$ e $T$ tori piatti. Dimostra che ogni $k$-forma armonica su $S \times T$ è una somma di forme $\alpha \wedge \beta$, dove $\alpha$ è armonica su $S$ e $\beta$ su $T$. Scrivi $b_k(S \times T)$ in termini dei numeri di Betti di $S$ e $T$.
:::

::: exercise exr:boch-normal {level=2}
Dimostra il @cor:boch-functions in coordinate con $g_{ij} = \delta_{ij}$ e $\partial_l g_{ij} = 0$ in $p$, per esempio in coordinate normali.
:::

::: exercise exr:boch-bi-invariant {level=2}
Sia $G$ un gruppo di Lie compatto con una metrica biinvariante. Una forma è biinvariante se tutte le traslazioni a sinistra e a destra la lasciano invariata. Dimostra che ogni forma biinvariante è armonica. Usa l'applicazione $\nu(x) = x^{-1}$.
:::

::: exercise exr:boch-parallel {level=2}
Dimostra che una forma parallela su qualsiasi varietà riemanniana è armonica. Trova una $1$-forma armonica che non sia parallela, prima su $\mathbb{R}^2$ e poi su una superficie compatta.
:::

::: exercise exr:boch-low-dimension {level=3}
Sia $M$ compatta e connessa con $\operatorname{Ric} \ge 0$.

1. Sia $b_1(M) = n - 1$, $n \ge 2$. Dimostra che $M$ è piatta e non orientabile. Quale superficie è per $n = 2$? Fai un esempio per $n = 3$.
2. Quali superfici si ottengono per $n = 2$ e $b_1 = 0$?
3. Sia $n = 3$, $b_1 = 1$. Dimostra che $M$ è un quoziente di $\mathbb{R} \times F$ con un'applicazione $(t, x) \mapsto (t + c, \varphi(x))$, dove $F$ è una superficie compatta e connessa con $K \ge 0$ e $\varphi$ è un'isometria di $F$. Quali $F$ si ottengono? Quali $M$ si ottengono a meno di diffeomorfismo se $F$ è una sfera rotonda $S^2$ o $\mathbb{R}P^2$?
:::

::: exercise exr:boch-torus-group {level=3}
Sia $M$ compatta e connessa con $\operatorname{Ric} \le 0$. Dimostra che la componente dell'identità di $\operatorname{Iso}(M)$ è un toro di dimensione al più $n$.
:::

::: exercise exr:boch-gradient-sum {level=3}
Sia $f$ un'autofunzione con $\lambda > 0$ su una superficie compatta e connessa $M$, e sia $C = |\nabla f|^2 + f^2$.

1. Dimostra che $C$ è costante per le prime autofunzioni della sfera unitaria $S^2$.
2. Supponi che $C$ sia costante. Calcola $\operatorname{Hess} f$ dove $\nabla f \ne 0$, e usa l'@eq:boch-functions per dimostrare che $\lambda = 2$ e $K = 1$, oppure $\lambda = 1$ e $K = 0$.
3. Concludi che $C$ non è costante per uno sferoide con $c \ne 1$.
:::

::: exercise exr:boch-dual-lattice {level=3}
Sia $T = \mathbb{R}^n/\Lambda$, e sia $\Lambda^*$ il reticolo duale di tutti gli $\xi$ tali che $\langle \xi, x \rangle \in \mathbb{Z}$ per ogni $x \in \Lambda$. Dimostra che gli autovalori di $-\Delta$ sono i numeri $4\pi^2|\xi|^2$ con $\xi \in \Lambda^*$. Quindi $\lambda_1 = 4\pi^2 \min_{\xi \ne 0} |\xi|^2$. Dimostra che per $n \ge 2$ non esiste una minorazione positiva di $\lambda_1$ per tutte le $M$ con $\operatorname{Ric} \ge 0$ e volume $1$.
:::

::: exercise exr:boch-einstein-three {level=3}
Sia $M$ una varietà compatta di dimensione $3$ con $\operatorname{Ric} = 2g$, e sia $\omega$ una $1$-forma con $\delta\omega = 0$ e $X = \omega^\sharp$.

1. Dimostra che $\frac12 \int_M |\mathcal{L}_X g|^2 \, dV_g = (\Delta_H\omega, \omega) - 2\int_M \operatorname{Ric}(X, X) \, dV_g$, dove la norma di una forma simmetrica è la somma su tutte le coppie di indici.
2. Concludi che $\Delta_H\omega = 4\omega$ se e solo se $X$ è un campo di Killing.
3. Quanto è grande lo spazio di queste forme sulla sfera unitaria $S^3$?
:::

::: exercise exr:boch-maximum {level=4 source=bochner1946}
L'articolo di Bochner riguarda i campi vettoriali e la curvatura di Ricci. Ecco una dimostrazione per un segno stretto, con un massimo al posto di un integrale. Sia $M$ compatta.

1. Sia $\operatorname{Ric} > 0$ ovunque, e sia $X$ un campo con $\operatorname{div} X = 0$ il cui $\nabla X$ è simmetrico. Studia $|X|^2$ in un massimo, e dimostra che $X = 0$.
2. Sia $\operatorname{Ric} < 0$ ovunque, e sia $\nabla X$ antisimmetrico. Dimostra che $X = 0$.
3. Quali casi del @thm:boch-bochner e del @thm:boch-killing non sono coperti da questo argomento? Leggi poi l'articolo e confronta i suoi campi e le sue dimostrazioni con questi.
:::

::: exercise exr:boch-lowest {level=4 source=petersenwink2021}
Sia $M$ compatta e connessa, sia $1 \le k \le \frac{n}{2}$, e siano $\rho_1 \le \rho_2 \le \dots$ gli autovalori di $\hat{R}$ in un punto, con molteplicità. Questo è un teorema di Petersen e Wink: se $\rho_1 + \dots + \rho_{n-k} > 0$ in ogni punto, allora $b_k(M) = 0$.

1. Sia $\Xi \in \Lambda^2 T_pM$ con $|\Xi| = 1$. Dimostra che $|\Xi\omega|^2 \le k|\omega|^2$ per ogni $k$-forma $\omega$. Usa una base ortonormale in cui $\Xi = \sum \mu_j \, e_{2j-1} \wedge e_{2j}$.
2. Dimostra che $\langle \mathcal{R}(\omega), \omega \rangle \ge k(\rho_1 + \dots + \rho_{n-k}) |\omega|^2$, e dimostra il teorema.
3. Verifica il teorema su $\mathbb{C}P^2$ per $k = 1$ e $k = 2$.
:::

::: exercise exr:boch-spheroids {level=2 compute=true}
1. Calcola $\lambda_1$ e $nk$ per gli sferoidi con $c = 0.5$, $1$ e $2$, e poi per $c = 0.9$ e $1.1$. Per quale frequenza si raggiunge $\lambda_1$?
2. Calcola $\lambda_1$ per $c = 0.2$, $0.1$ e $0.05$. Lo sferoide diventa un disco piatto con due facce. Confronta con $3.38996$, il più piccolo autovalore positivo del disco unitario per le funzioni la cui derivata normale è $0$ sul bordo.
:::

::: exercise exr:boch-lean {level=2 lean=true}
Dimostra in Lean il passo della @prop:boch-shortest: un vettore $h$ ortogonale a $e$ non è più lungo di $h + e$.

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (h e : V)
    (he : inner ℝ h e = 0) : ‖h‖ ≤ ‖h + e‖ := by
  sorry
```
:::
