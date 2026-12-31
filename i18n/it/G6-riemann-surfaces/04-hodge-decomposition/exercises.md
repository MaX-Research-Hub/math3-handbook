---
title: Esercizi
source: content/G6-riemann-surfaces/04-hodge-decomposition/exercises.md
source_hash: "6235cba3"
translator: agent
reviewed_by: ""
---

::: exercise exr:hodg-torus-forms {level=1}
Sia $X = \mathbb{C}/\Lambda$ un toro di area $A$, e sia $\omega = a \, dx + b \, dy$ con $a, b \in \mathbb{C}$.

1. Dimostra a partire dalla @def:hodg-harmonic-differential che $dx$ e $dy$ sono differenziali armonici su $X$.
2. Trova $\omega^{1, 0}$, $\omega^{0, 1}$ e $\| \omega \|^2$.
:::

::: exercise exr:hodg-star-harmonic {level=1}
Sia $\omega$ un differenziale armonico su una superficie di Riemann $X$.

1. Dimostra a partire dalla @def:hodg-harmonic-differential che $\star \omega$ è armonico.
2. Dimostra che $\star \omega = - i \omega$ se e solo se $\omega \in \Omega(X)$.
:::

::: exercise exr:hodg-exact-coexact {level=1}
1. Siano $f$ e $g$ funzioni lisce su una superficie di Riemann compatta. Dimostra che $df$ e $\star dg$ sono ortogonali.
2. Calcola $\langle df, \star dg \rangle$ su $\mathbb{D}$ per $f = x$ e $g = y$. Perché questo non contraddice la @prop:hodg-orthogonal?
:::

::: exercise exr:hodg-l-cover {level=2}
Sia $X_{a, b}$ la superficie dell'@ex:hodg-l-shape.

1. Trova $\| dz \|^2$ su $X_{a, b}$.
2. Siano $a$ e $b$ interi positivi. Dimostra che $z \mapsto z + \mathbb{Z} + i \mathbb{Z}$ definisce un'applicazione olomorfa $f \colon X_{a, b} \to \mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$. Trova il suo grado e i suoi punti di ramificazione, e verifica la formula di Riemann-Hurwitz.
3. Trova una funzione meromorfa non costante su $X_{a, b}$ per questi $a$ e $b$.
:::

::: exercise exr:hodg-split {level=2}
Sia $\omega$ un differenziale armonico reale su una superficie di Riemann $X$.

1. Dimostra che $\alpha = \omega + i \star \omega$ è l'unico differenziale olomorfo con $\operatorname{Re} \alpha = \omega$.
2. Sia $u$ una funzione armonica reale su un disco $D$ e sia $\omega = du$. Usa la parte 1 per trovare una funzione olomorfa su $D$ con parte reale $u$.
:::

::: exercise exr:hodg-parallelogram {level=2}
1. Dimostra la legge del parallelogramma @eq:hodg-parallelogram in uno spazio con prodotto scalare su $\mathbb{C}$.
2. Dimostra che la norma $\max(|x|, |y|)$ su $\mathbb{R}^2$ non la soddisfa, e che il punto $(0, 1)$ ha più di un punto più vicino sulla retta $y = 0$ con questa norma.
:::

::: exercise exr:hodg-sphere {level=2}
Dimostra senza usare $\Omega(\mathbb{P}^1) = 0$ che un differenziale armonico su $\mathbb{P}^1$ è $0$. Deduci che $\Omega(\mathbb{P}^1) = 0$.
:::

::: exercise exr:hodg-zero-periods {level=2}
Sia $X$ una superficie di Riemann compatta e sia $\alpha \in \Omega(X)$.

1. Dimostra che $\alpha = 0$ se tutti i periodi di $\alpha$ sono $0$.
2. Dimostra che $\alpha = 0$ se le parti reali di tutti i periodi di $\alpha$ sono $0$.
:::

::: exercise exr:hodg-torus-parts {level=2}
Sul toro quadrato $\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$ sia $\omega = \cos(2 \pi (x + y)) \, dx$. Trova la decomposizione $\omega = h + df + \star dg$ del @thm:hodg-decomposition, e verifica la formula per $\| \omega \|^2$.
:::

::: exercise exr:hodg-disc {level=2}
1. Dimostra che le forme $z^n \, dz$, $n \ge 0$, sono ortogonali in $L^2(\mathbb{D})$ con $\| z^n \, dz \|^2 = 2 \pi / (n + 1)$. Deduci che $\mathcal{H}(\mathbb{D})$ ha dimensione infinita.
2. Dimostra che $\mathcal{H}(\mathbb{C}) = 0$. Limita $|f(w)|$ per una funzione olomorfa $f$ con la sua media su un disco grande di centro $w$.
:::

::: exercise exr:hodg-convex {level=3}
Sia $V$ uno spazio con prodotto scalare completo su $\mathbb{R}$ o $\mathbb{C}$, sia $C \subseteq V$ chiuso, convesso e non vuoto, e sia $x \in V$.

1. Dimostra che $C$ ha esattamente un punto $k$ più vicino a $x$.
2. Dimostra che $\operatorname{Re} \langle x - k, c - k \rangle \le 0$ per ogni $c \in C$, e che $k$ è l'unico punto di $C$ con questa proprietà.
3. Deduci il @thm:hodg-projection.
:::

::: exercise exr:hodg-weyl-functions {level=3}
Sia $U \subseteq \mathbb{C}$ aperto, e sia $V$ il completamento di $C^\infty_c(U)$ rispetto al prodotto scalare $\langle f, g \rangle = \int_U f \bar g \, dA$. Sia $\xi \in V$ con $\langle \xi, \Delta f \rangle = 0$ per ogni $f \in C^\infty_c(U)$. Dimostra che esiste una funzione armonica $u$ su $U$ tale che $\langle \xi, \varphi \rangle = \int_U u \bar\varphi \, dA$ per ogni $\varphi \in C^\infty_c(U)$.
:::

::: exercise exr:hodg-real-dimension {level=3}
Sia $X$ una superficie di Riemann compatta di genere $g$.

1. Dimostra usando la @prop:hodg-closed-split e l'@exr:hodg-split che $\dim_{\mathbb{R}} \Omega(X) = 2g$. Questa è una seconda dimostrazione che $\dim_{\mathbb{C}} \Omega(X) = g$.
2. Siano $c_1, \dots, c_{2g}$ una base di $H_1(X, \mathbb{Z})$, e siano $r_1, \dots, r_{2g}$ numeri reali. Dimostra che esiste esattamente un $\alpha \in \Omega(X)$ con $\operatorname{Re} \int_{c_j} \alpha = r_j$ per ogni $j$.
:::

::: exercise exr:hodg-genus-zero {level=3}
Sia $X$ una superficie di Riemann compatta di genere $0$, e sia $p \in X$.

1. Usa il @thm:hodg-singularities, ma non il @thm:hodg-functions-exist, per trovare una funzione meromorfa su $X$ con un polo semplice in $p$ e nessun altro polo.
2. Deduci che $X$ è biolomorfa a $\mathbb{P}^1$.
:::

::: exercise exr:hodg-weyl1940 {level=4 source=weyl1940}
Weyl lavorò con campi vettoriali su aperti di $\mathbb{R}^3$. Sia $G \subseteq \mathbb{R}^3$ aperto, e sia $V$ il completamento dei campi vettoriali reali lisci con supporto compatto in $G$, con $\langle \xi, \eta \rangle = \int_G \xi \cdot \eta$. Sia $E$ la chiusura dei gradienti $\nabla f$ e $S$ la chiusura dei rotori $\nabla \times v$, per $f$ e $v$ lisci con supporto compatto in $G$.

1. Dimostra che $V = E \oplus S \oplus H$ con sottospazi chiusi ortogonali.
2. Dimostra che ogni elemento di $H$ è un campo liscio su $G$ con divergenza $0$ e rotore $0$. Ammetti il teorema del valore medio per le funzioni armoniche sulle palle in $\mathbb{R}^3$.
3. Dimostra che $H = 0$ per $G = \mathbb{R}^3$.
:::

::: exercise exr:hodg-hilbert1900 {level=4 source=hilbert1900}
Hilbert dimostrò l'esistenza seguendo una successione le cui energie tendono all'estremo inferiore.

1. Tra le funzioni di classe $C^1$ su $[0, 1]$ con $f(0) = a$ e $f(1) = b$, sia $f_n$ una successione le cui energie $\int_0^1 f_n'(x)^2 \, dx$ tendono all'estremo inferiore. Dimostra usando l'@eq:hodg-parallelogram che $(f_n)$ converge uniformemente, e trova il limite.
2. Dimostra che le funzioni $\varphi_\varepsilon$ dell'@ex:hodg-weierstrass non convergono uniformemente per $\varepsilon \to 0$.
3. Considera le funzioni $u$ continue e lisce a tratti su $\bar{\mathbb{D}}$ con $u = 0$ sulla circonferenza e $u(0) = 1$. Dimostra usando $u_\varepsilon = \min(1, \log |z| / \log \varepsilon)$ che l'estremo inferiore dell'energia è $0$, e che non è raggiunto.
:::

::: exercise exr:hodg-compute-dirichlet {level=2 compute=true}
Sul quadrato unitario sia $u = e^x \cos y$. Usa il pacchetto Go `harmonic`, oppure un programma tuo dopo l'@alg:hodg-relax, con i valori al bordo di $u$ sulle griglie con $n = 4, 8, 16, 32$ quadrati per lato.

1. Riporta l'errore massimo in un punto della griglia e il numero di passate per la tolleranza $10^{-13}$.
2. Con quali fattori cambiano quando $n$ raddoppia?
3. Spiega perché i valori al bordo di $x^2 - y^2$ danno la funzione esatta su ogni griglia.
:::

::: exercise exr:hodg-lean-projection {level=2 lean=true}
Dimostra in Lean che $K + K^\perp = V$ per un sottospazio chiuso $K$ di uno spazio con prodotto scalare reale completo $V$, usando `Submodule.sup_orthogonal_of_hasOrthogonalProjection`.

```lean
import Mathlib.Analysis.InnerProductSpace.Projection.Submodule

example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] [CompleteSpace V]
    (K : Submodule ℝ V) (hK : IsClosed (K : Set V)) : K ⊔ Kᗮ = ⊤ := by
  sorry
```
:::
