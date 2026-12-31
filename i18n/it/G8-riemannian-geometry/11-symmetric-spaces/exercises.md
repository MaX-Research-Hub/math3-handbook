---
title: Esercizi
source: content/G8-riemannian-geometry/11-symmetric-spaces/exercises.md
source_hash: "5ffbabf1"
translator: agent
reviewed_by: ""
---

::: exercise exr:rsym-cylinder {level=1}
Trova la simmetria di $S^1 \times \mathbb{R}$ nel punto $(e^{ia}, b)$ e tutti i suoi punti fissi.
:::

::: exercise exr:rsym-diagonal {level=1}
Calcola $d(\operatorname{diag}(1, 2, 4), \operatorname{diag}(2, 2, 1))$ in $\mathcal{P}_3$ e il punto medio della geodetica che li congiunge.
:::

::: exercise exr:rsym-rank-products {level=1}
Trova il rango di $S^2 \times S^2$ e di $T^2$. Indica un piatto massimale in ognuno.
:::

::: exercise exr:rsym-h2-brackets {level=1}
Sia $E_1 = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, $E_2 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ e $U = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$. Calcola le tre parentesi e verifica l'@eq:rsym-brackets per la coppia di $\mathbb{H}^2$.
:::

::: exercise exr:rsym-product {level=2}
Siano $M$ e $N$ varietà riemanniane connesse. Dimostra che $M \times N$ è simmetrica esattamente quando lo sono $M$ e $N$.
:::

::: exercise exr:rsym-transport {level=2}
Sia $M$ uno spazio simmetrico e $c$ una geodetica spezzata da $p$ a $q$. Dimostra che il trasporto parallelo lungo $c$ è il differenziale in $p$ di un'isometria di $M$. Quindi per $q = p$ è il differenziale di un'isometria che fissa $p$. Qual è, su $S^2$, per un triangolo con tre angoli retti?
:::

::: exercise exr:rsym-invariance {level=2}
Dimostra che $d(A, B) = d(A^{-1}, B^{-1}) = d(CAC^{\mathsf{T}}, CBC^{\mathsf{T}})$ per $A, B \in \mathcal{P}_n$ e $C \in \mathrm{GL}(n, \mathbb{R})$. Trova un'isometria di $\mathcal{P}_n$ che scambi $A$ e $B$.
:::

::: exercise exr:rsym-closed-geodesics {level=2}
Sia $M$ uno spazio simmetrico compatto di rango $1$. Dimostra che tutte le sue geodetiche sono chiuse e che tutte hanno lo stesso periodo minimo alla velocità unitaria. Considera la chiusura di $\{\exp(tX)\}$ in $G$.
:::

::: exercise exr:rsym-determinant {level=2}
Sia $\gamma$ la geodetica di $\mathcal{P}_n$ da $A$ a $B$. Dimostra che $\det \gamma(t) = (\det A)^{1 - t}(\det B)^t$. Dimostra che $\det((1 - t)A + tB)$ è maggiore o uguale per $0 \le t \le 1$. Quando sono uguali?
:::

::: exercise exr:rsym-abelian {level=3}
Dimostra che il gruppo fondamentale di uno spazio simmetrico è abeliano. Trova prima che cosa fa la simmetria in $p$ con un laccio geodetico in $p$.
:::

::: exercise exr:rsym-cpn-dual {level=3}
Sia $n \ge 2$ e sia $\mathfrak{p}$ lo spazio delle matrici $X_v = \begin{pmatrix} 0 & -v^* \\ v & 0 \end{pmatrix}$ con $v \in \mathbb{C}^n$ e $|X_v| = |v|$, per la coppia $(\mathrm{SU}(n + 1), \mathrm{S}(\mathrm{U}(1) \times \mathrm{U}(n)))$.

1. Calcola $K(X_v, X_w)$ con parentesi per $v, w$ ortonormali e confrontalo con l'@eq:rcur-cpn.
2. Quali curvature ha lo spazio duale? Quali superfici totalmente geodetiche hanno le curvature estreme?
:::

::: exercise exr:rsym-conjugate {level=3}
Sia $X \in \mathfrak{p}$ un versore e sia $\gamma(t) = \exp(tX)o$. Dimostra che $(\operatorname{ad} X)^2$ è un'applicazione simmetrica di $\mathfrak{p}$ e che i punti coniugati di $o$ lungo $\gamma$ sono i punti $\gamma(\frac{\pi m}{\lambda})$ con $m = 1, 2, \dots$, al variare degli autovalori $-\lambda^2 < 0$. Quale molteplicità hanno? Verifica per $S^n$, $\mathbb{C}P^n$ e per il tipo non compatto.
:::

::: exercise exr:rsym-polar {level=3}
Sia $g \in \mathrm{GL}(n, \mathbb{R})$. Usa la geodetica di $\mathcal{P}_n$ da $1$ a $gg^{\mathsf{T}}$ per dimostrare che $g = pk$ con esattamente un $p \in \mathcal{P}_n$ e $k \in \mathrm{O}(n)$. Dimostra che $(p, k) \mapsto pk$ è un diffeomorfismo da $\mathcal{P}_n \times \mathrm{O}(n)$ su $\mathrm{GL}(n, \mathbb{R})$.
:::

::: exercise exr:rsym-sl3 {level=3}
Siano $V, W$ vettori tangenti ortonormali di $\mathcal{P}_3^1$ in $1$. Dimostra che $-\frac{1}{2} \le K(V, W) \le 0$. Per quali piani vale $K = 0$? Quanti piatti massimali contengono la geodetica $e^{tV}$?
:::

::: exercise exr:rsym-tori {level=4 source=hunt1956b}
Sia $U$ un gruppo compatto connesso di matrici, con algebra di Lie $\mathfrak{u}$ e una metrica biinvariante.

1. Sia $\mathfrak{t} \subseteq \mathfrak{u}$ un sottospazio abeliano massimale. Dimostra che qualche $H \in \mathfrak{t}$ commuta solo con gli elementi di $\mathfrak{t}$.
2. Dimostra che per ogni $X \in \mathfrak{u}$ esiste un $u \in U$ tale che $\mathrm{Ad}(u)X \in \mathfrak{t}$.
3. Dimostra che tutti i tori massimali di $U$ sono coniugati e che ogni elemento di $U$ sta in uno di questi.
:::

::: exercise exr:rsym-negative {level=4 source=helgason2001}
Sia $M$ compatto e localmente simmetrico con $K < 0$ e $\dim M \ge 2$. Dimostra che il suo rivestimento universale $\tilde{M}$ è uno spazio simmetrico di tipo non compatto e di rango $1$, e che le isometrie di $\tilde{M}$ agiscono in modo transitivo sui versori tangenti. Poi trova l'elenco di questi spazi nella fonte.
:::

::: exercise exr:rsym-newton {level=2 compute=true}
Prendi dieci matrici definite positive $3 \times 3$ casuali e calcola il loro centro di massa con passi di Newton. L'hessiana di $\frac{1}{2}d(\cdot, A)^2$ in $X$ moltiplica l'elemento $(a, b)$ di $S$ in una base di autovettori di $L = \log(X^{-1/2}AX^{-1/2})$ per $\kappa\coth\kappa$, dove $\kappa = \frac{1}{2}|\mu_a - \mu_b|$ per gli autovalori $\mu_a, \mu_b$ di $L$ (il fattore è $1$ per $\kappa = 0$). Confronta il numero di passi con l'@alg:rsym-mean e verifica l'invarianza sotto $A \mapsto CAC^{\mathsf{T}}$.
:::

::: exercise exr:rsym-lean {level=2 lean=true}
Dimostra la terza regola dell'@eq:rsym-brackets in Lean.

```lean
example {L : Type*} [LieRing L] [LieAlgebra ℝ L] (θ : L →ₗ⁅ℝ⁆ L) {X Y : L}
    (hX : θ X = -X) (hY : θ Y = -Y) : θ ⁅X, Y⁆ = ⁅X, Y⁆ := by
  sorry
```
:::
