---
title: Esercizi
source: content/G5-algebraic-topology/08-cellular-homology/exercises.md
source_hash: "0558d8d4"
translator: agent
reviewed_by: ""
---

::: exercise exr:cell-power-map {level=1}
Sia $f_k(z) = z^k$ su $S^1 \subseteq \mathbb{C}$, per un intero $k$.

1. Per $k \ge 1$, trova $\deg f_k$ usando il @lem:cell-local-sum, come nella @fig:cell-local-degree.
2. Per $k \le -1$, scrivi $f_k = f_{-k} \circ r$ con la riflessione $r(z) = \bar{z}$, e trova $\deg f_k$ usando il @thm:cell-degree-properties.
3. Trova $\deg f_0$, e il grado della sospensione $S f_k$ su $S^2$.
:::

::: exercise exr:cell-platonic {level=1}
Un poliedro regolare ha facce che sono $p$-agoni regolari, con $q$ facce in ogni vertice, dove $p, q \ge 3$.

1. Dimostra che $2 E = p F = q V$.
2. Usa la formula di Eulero (@cor:cell-euler-polyhedra) per dimostrare che $\frac{1}{p} + \frac{1}{q} = \frac{1}{2} + \frac{1}{E}$.
3. Trova tutte le coppie $(p, q)$ e verifica i numeri nella @fig:cell-polyhedra.
:::

::: exercise exr:cell-s2-s1 {level=1}
Dai a $S^2 \times S^1$ la struttura prodotto con una cella in ognuna delle dimensioni $0$, $1$, $2$ e $3$.

1. Spiega perché $d_1 = 0$ e $d_2 = 0$.
2. Dimostra che $d_3 = 0$ con il ragionamento della riflessione della @sec:cell-computations.
3. Scrivi $H_k(S^2 \times S^1)$ e $\chi(S^2 \times S^1)$.
:::

::: exercise exr:cell-moore {level=1}
Sia $k \ge 1$ e sia $X_k$ la circonferenza con una $2$-cella attaccata con l'applicazione $z \mapsto z^k$.

1. Trova il complesso cellulare di $X_k$ e la sua omologia.
2. Per quali valori di $k$ lo spazio $X_k$ è omeomorfo a $\mathbb{R}P^2$? Per quali valori di $k$ è contraibile?
3. Trova $\chi(X_k)$ e dimostra che $X_k$ e $X_l$ hanno la stessa omologia solo quando $k = l$.
:::

::: exercise exr:cell-rp3 {level=2}
1. Calcola $H_*(\mathbb{R}P^3)$ usando la @prop:cell-rpn, e poi di nuovo con gli spazi lenticolari con $m = 2$.
2. Dimostra che l'applicazione quoziente $p \colon S^3 \to \mathbb{R}P^3$ ha grado $\pm 2$, rispetto ai generatori dei due gruppi $H_3 \cong \mathbb{Z}$. Usa il @lem:cell-local-sum sulla contrazione di $\mathbb{R}P^3$ su $\mathbb{R}P^3 / \mathbb{R}P^2 \cong S^3$, e l'@eq:cell-symmetric.
3. Spiega perché lo stesso ragionamento dà $0$ per $S^2 \to \mathbb{R}P^2$ seguita dalla contrazione su $\mathbb{R}P^2 / \mathbb{R}P^1$.
:::

::: exercise exr:cell-cpn-euler {level=2}
1. Dimostra che $\chi(\mathbb{C}P^n) = n + 1$ usando le celle e i numeri di Betti.
2. Dimostra che $c_k \ge b_k$ per ogni struttura CW su uno spazio, e deduci che ogni struttura CW su $\mathbb{C}P^n$ ha almeno $n + 1$ celle.
3. Dimostra che ogni struttura CW su $\mathbb{R}P^n$ ha almeno due celle per $n \ge 1$. Una struttura su $\mathbb{R}P^2$ può avere esattamente due celle?
:::

::: exercise exr:cell-even-sphere-fields {level=2}
Sia $n$ pari.

1. Dimostra che ogni applicazione $f \colon S^n \to S^n$ ha un punto $x$ tale che $f(x) = x$ oppure $f(x) = -x$. Usa la @prop:cell-antipodal.
2. Deduci che $S^n$ non ha un campo tangente continuo senza zeri, come nella @prop:cell-hairy-ball.
3. Trova un'applicazione $S^n \to S^n$ senza punti fissi, e un'applicazione senza punti $x$ tali che $f(x) = -x$.
:::

::: exercise exr:cell-covering-euler {level=2}
1. Verifica la @prop:cell-covering-euler per il rivestimento $S^{2n} \to \mathbb{R}P^{2n}$. Dimostra che se $\mathbb{R}P^{2n}$ riveste un complesso CW finito con $k$ fogli, allora $k = 1$.
2. Sia $M_g$ un rivestimento di $N_h$ con $k$ fogli. Dimostra che $2 - 2 g = k (2 - h)$ e deduci che $g = h - 1$ se $k = 2$. Cosa permette la formula per $h = 2$?
3. Trova il rango di un sottogruppo di indice $3$ nel gruppo libero $F_2$ e disegna un grafo di Schreier che lo realizzi.
:::

::: exercise exr:cell-surface-degree {level=2}
Sia $T^2 = S^1 \times S^1$ con la struttura prodotto con un vertice, due lati e una $2$-cella, e sia $f(z, w) = (z^k, w^l)$ per interi $k$ e $l$.

1. Dimostra che $f$ è cellulare.
2. Dimostra che $f$ ha grado $k l$, con il generatore $[T^2]$ della @prop:cell-surfaces da tutte e due le parti. Usa l'applicazione di catene $f_2$ e i gradi locali sulla $2$-cella aperta.
3. Deduci che il toro ammette un'applicazione in sé di ogni grado, mentre ogni applicazione $S^2 \to T^2$ ha grado $0$.
:::

::: exercise exr:cell-lean-rank-nullity {level=2 lean=true}
La dimostrazione del @thm:cell-euler-invariance usa $c_k = z_k + r_k$ in ogni grado. Dimostra il teorema del rango e nullità su $\mathbb{Q}$ in Lean, e poi la forma in cui le dimensioni sono numeri interi e compare il quoziente per l'immagine.

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] (f : V →ₗ[ℚ] W) :
    finrank ℚ (LinearMap.range f) + finrank ℚ (LinearMap.ker f) = finrank ℚ V := by
  sorry

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] [FiniteDimensional ℚ W] (f : V →ₗ[ℚ] W) :
    (finrank ℚ W : ℤ) - finrank ℚ V =
      (finrank ℚ (W ⧸ LinearMap.range f) : ℤ) - finrank ℚ (LinearMap.ker f) := by
  sorry
```
:::

::: exercise exr:cell-compute-projective {level=2 compute=true}
Usa le funzioni `RPn`, `CPn`, `Homology`, `EulerCells` ed `EulerBetti` di `examples/G5/cellular/cellular.go`.

1. Stampa le matrici di bordo e l'omologia di $\mathbb{R}P^n$ e $\mathbb{C}P^n$ per $n \le 10$, e verifica la @prop:cell-rpn e la @prop:cell-cpn.
2. Verifica che $\chi(\mathbb{R}P^n)$ vale $1$ per $n$ pari e $0$ per $n$ dispari, usando tutte e due le funzioni.
3. Usa `Product` per calcolare $H_*(\mathbb{R}P^2 \times \mathbb{R}P^2)$. Spiega perché i suoi numeri di Betti sono quelli di un punto e perché $\chi = 1 = \chi(\mathbb{R}P^2)^2$.
:::

::: exercise exr:cell-compute-polytopes {level=2 compute=true}
Scrivi una funzione che prende i numeri di facce $f_0, \ldots, f_{d-1}$ di un poliedro convesso e restituisce la somma alternata dell'@eq:cell-euler-poincare.

1. Verificala sui cinque solidi platonici, sul $d$-simplesso, sul $d$-cubo e sull'ortoplesso di dimensione $d$ per $d \le 8$. Il $d$-cubo ha $f_k = 2^{d-k} \binom{d}{k}$, e il $d$-simplesso ha $f_k = \binom{d+1}{k+1}$.
2. Verificala sui poliedri regolari di dimensione $4$, con numeri di facce $(24, 96, 96, 24)$, $(120, 720, 1200, 600)$ e $(600, 1200, 720, 120)$.
3. Dimostra la formula per il $d$-cubo e il $d$-simplesso con la formula del binomio.
:::

::: exercise exr:cell-cellular-proof {level=3}
Questo esercizio completa il @thm:cell-cellular-singular.

1. Sia $f \colon X \to Y$ un'applicazione cellulare. Dimostra che l'isomorfismo $H^{\mathrm{CW}}_n \cong H_n$ commuta con le applicazioni indotte da $f$. Verifica ognuno dei quattro isomorfismi della dimostrazione, per $X$ di dimensione qualsiasi, usando la parte 3 del @lem:cell-skeleta per $H_n(X^{n+1}) \cong H_n(X)$.
2. Dimostra che il complesso cellulare di un complesso Delta, con le celle date dai suoi simplessi, è il suo complesso di catene simpliciale del Capitolo 6, a meno dei segni dei generatori.
:::

::: exercise exr:cell-antipodal-proof {level=3}
Questo esercizio dimostra la parte 1 della @prop:cell-antipodal usando le celle, per induzione su $n$. Dai a $S^n$ la struttura con due celle $e^k_+$ e $e^k_-$ in ogni dimensione $k \le n$, gli emisferi superiore e inferiore aperti di $S^k \subseteq S^n$. Sia $\Phi_\pm(y) = (y, \pm \sqrt{1 - |y|^2})$ su $D^k$.

1. Dimostra che tutte e due le celle di dimensione $k$ sono attaccate con l'identità di $S^{k-1}$, quindi $d(e^k_+) = d(e^k_-)$. Dimostra che $z_k = e^k_+ - e^k_-$ genera i cicli di grado $k$ per $k \ge 1$.
2. Dimostra che l'applicazione antipodale $a$ è cellulare e che $a \circ \Phi_+ = \Phi_- \circ (-\mathrm{id}_{D^k})$.
3. Usa l'ipotesi induttiva $\deg a = (-1)^k$ su $S^{k-1}$ per dimostrare che $a_k(e^k_+) = (-1)^k e^k_-$ e $a_k(e^k_-) = (-1)^k e^k_+$.
4. Deduci che $a$ agisce su $z_n$ moltiplicando per $(-1)^{n+1}$, e concludi.
:::

::: exercise exr:cell-lens {level=3}
Sia $L$ lo spazio lenticolare della @prop:cw-lens, di dimensione $2 n - 1$.

1. Usa la parte 3 della @prop:cw-lens per dimostrare che $d_{2k-1} = 0$ per $2 \le k \le n$. I due emisferi $u \le 0$ e $u \ge 0$ vanno sulla $(2k - 2)$-cella, uno dei due dopo la rotazione $\rho$, e la riflessione $u \mapsto -u$ li scambia.
2. Scrivi l'omologia di $L(m, r)$ e dello spazio lenticolare di dimensione $5$ con $m = 3$.
3. Dimostra che $L(m, r)$ e $\mathbb{R}P^3$ hanno la stessa omologia solo per $m = 2$, e che $L(m, r)$ non è mai omotopicamente equivalente a $S^3$.
:::

::: exercise exr:cell-free-action {level=3}
Sia $G$ un gruppo che agisce liberamente su $S^{2n}$ con omeomorfismi, in modo che $g(x) \neq x$ per ogni $g \neq 1$ e ogni $x$.

1. Dimostra che $g \mapsto \deg g$ è un omomorfismo $G \to \{ \pm 1 \}$.
2. Usa la parte 2 della @prop:cell-antipodal per dimostrare che questo omomorfismo è iniettivo. Deduci che $G$ ha ordine $1$ oppure $2$.
3. Se $G$ è finito, l'azione è un'azione di tipo rivestimento e lo spazio delle orbite è un complesso CW finito; mostra di nuovo che $|G| \le 2$ usando la @prop:cell-covering-euler e lo spazio delle orbite $S^{2n}/G$.
4. Dimostra che ogni gruppo ciclico finito agisce liberamente su $S^{2n-1}$.
:::

::: exercise exr:cell-hopf1927 {level=4 source=hopf1927}
L'articolo di Hopf del 1927 estende la somma degli indici ai campi vettoriali su varietà di ogni dimensione. Questo esercizio verifica un campo. Sia $n \ge 2$ e sia $\sigma \colon S^n \setminus \{ N \} \to \mathbb{R}^n$ la proiezione stereografica dal polo nord $N$.

1. Sia $e$ un versore di $\mathbb{R}^n$. Dimostra che il campo $v = (d \sigma)^{-1} e$ su $S^n \setminus \{ N \}$ si estende in modo continuo a $S^n$ ponendo $v(N) = 0$, e che $N$ è il suo unico zero.
2. Vicino a $N$ usa la carta $w = x / |x|^2$, dove $x = \sigma(p)$. Dimostra che lì il campo punta nella direzione di $e - 2 (u \cdot e) u$ nel punto $w = t u$, con $u \in S^{n-1}$ e $t > 0$ piccolo.
3. Sia $g(u) = e - 2 (u \cdot e) u$ su $S^{n-1}$. Dimostra che $g(u) = g(-u)$, che $-e$ ha esattamente le due controimmagini $\pm e$, e che $g$ ha grado $\pm (1 + (-1)^n)$. Usa l'@eq:cell-symmetric e la @prop:cell-antipodal.
4. Concludi che lo zero di $v$ ha indice $\pm \chi(S^n)$, in accordo con il teorema di Hopf, e confronta con la @fig:cell-hairy-ball per $n = 2$.
:::

::: exercise exr:cell-whitehead1949 {level=4 source=whitehead1949}
Whitehead ha dato il nome di complessi CW a due condizioni su uno spazio suddiviso in celle. La chiusura di ogni cella incontra solo un numero finito di celle: è la *finitezza della chiusura*. Un insieme è chiuso quando incontra ogni cella chiusa in un insieme chiuso: è la *topologia debole*.

1. Dimostra che un complesso CW nel senso della @def:cw-complex ha tutte e due le proprietà. Usa il @thm:cw-compact-finite e la parte 3 del @lem:cw-topology.
2. Sia $Y$ l'unione dei segmenti da $0$ ai punti $(1, 1/m)$ di $\mathbb{R}^2$ per $m \ge 1$, con la topologia indotta da $\mathbb{R}^2$. Suddividilo nel vertice $0$, gli estremi e i segmenti aperti. Dimostra che vale la finitezza della chiusura. Sia $B$ l'insieme che contiene il punto del $m$-esimo segmento alla distanza $1/m$ da $0$, per ogni $m$. Dimostra che $B$ incontra ogni cella chiusa in un insieme chiuso, ma che $B$ non è chiuso in $Y$.
3. Suddividi il disco $D^2$ nel disco aperto e nei punti di $S^1$, ognuno una $0$-cella. Dimostra che la topologia debole vale ma la finitezza della chiusura no. Dimostra che $H_0$ dell'unione delle $0$-celle è $\mathbb{Z}$, quindi il @lem:cell-skeleta non vale per questa suddivisione.
:::
