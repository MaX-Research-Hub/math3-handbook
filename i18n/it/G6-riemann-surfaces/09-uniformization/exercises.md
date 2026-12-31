---
title: Esercizi
source: content/G6-riemann-surfaces/09-uniformization/exercises.md
source_hash: "a2828a7b"
translator: agent
reviewed_by: ""
---

::: exercise exr:unfm-automorphisms {level=1}
1. Trova tutti gli automorfismi di $\mathbb{C}$ che commutano con $T(z) = z + 1$.
2. Trova tutti gli automorfismi di $\mathbb{C} \setminus \{ 0 \}$. Usa l'applicazione di rivestimento $z \mapsto e^{2 \pi i z}$ e la dimostrazione della parte 3 del @thm:unfm-quotients.
:::

::: exercise exr:unfm-green-examples {level=1}
1. Per $a \in \mathbb{D}$, $a \neq 0$, trova $G_a(0)$. Dimostra che ogni curva di livello $G_a = t$ con $t > 0$ è una circonferenza.
2. Trova la funzione di Green di $\mathbb{C} \setminus (- \infty, 0]$ con polo in $1$.
:::

::: exercise exr:unfm-curvature-examples {level=1}
Trova la curvatura di queste metriche.

1. $|z|^a \, |dz|$ su $\mathbb{C} \setminus \{ 0 \}$, per $a$ reale.
2. $e^{|z|^2} \, |dz|$ su $\mathbb{C}$.
3. $\frac{|dz|}{\cos x}$ sulla striscia $|x| < \frac{\pi}{2}$, dove $z = x + iy$.
:::

::: exercise exr:unfm-classify {level=1}
Quale modello ricopre ognuna di queste superfici?

1. $\mathbb{D} \setminus \{ 0 \}$.
2. $\mathbb{C} \setminus \mathbb{Z}$.
3. La quartica piana liscia $x^4 + y^4 + z^4 = 0$ in $\mathbb{P}^2$.
4. La curva $xy = 1$ in $\mathbb{C}^2$.
:::

::: exercise exr:unfm-plane-not-disc {level=2}
Dai tre dimostrazioni che $\mathbb{C}$ e $\mathbb{D}$ non sono biolomorfe, senza il teorema di Liouville per le funzioni intere:

1. con le funzioni di Green;
2. con gli automorfismi: dimostra che due automorfismi qualsiasi di $\mathbb{C}$ senza punti fissi commutano, e che questo non vale per $H$;
3. con le metriche: dimostra che nessuna metrica conforme su $\mathbb{C}$ ha ogni automorfismo di $\mathbb{C}$ come isometria.
:::

::: exercise exr:unfm-smooth-subharmonic {level=2}
1. Sia $u$ una funzione reale liscia su $X$ con $\Delta u \geq 0$ in ogni carta. Dimostra che $u$ è subarmonica. Per un disco di carta chiuso $B$ considera $u - u_B + \varepsilon |z|^2$.
2. Sia $f$ olomorfa su $X$. Calcola $\Delta \log(1 + |f|^2)$ in una carta.
3. Deduci di nuovo che le funzioni olomorfe su una superficie di Riemann compatta sono costanti.
:::

::: exercise exr:unfm-no-green {level=2}
Dimostra senza il @thm:unfm-green che queste superfici non hanno funzione di Green.

1. Una superficie di Riemann compatta. Considera il minimo.
2. Il piano $\mathbb{C}$. Confronta una $h$ positiva con $\log(R/|z|)$.
:::

::: exercise exr:unfm-flat-cylinder {level=2}
Sia $X = \mathbb{C} \setminus \{ 0 \}$ con l'applicazione di rivestimento $\pi(z) = e^z$.

1. Trova la metrica conforme $m$ su $X$ con $\pi^* m = |dz|$.
2. Trova la lunghezza della circonferenza $|w| = r$ e l'area della corona $1 < |w| < R$. Com'è fatta $X$ con questa metrica?
3. Ripeti la parte 1 per l'applicazione di rivestimento $z \mapsto e^{2 \pi i z}$. Che cosa ci dice questo sulla parte 2 del @thm:unfm-curvature-metric per le superfici che non sono iperboliche?
:::

::: exercise exr:unfm-constant-maps {level=2}
1. Sia $X$ una superficie di Riemann non biolomorfa a $\mathbb{P}^1$. Dimostra che ogni applicazione olomorfa $\mathbb{P}^1 \to X$ è costante.
2. Dimostra che ogni applicazione olomorfa da un toro a una superficie compatta di genere $g \geq 2$ è costante.
:::

::: exercise exr:unfm-hyperbolic-maps {level=2}
1. Sia $f \colon X \to Y$ un'applicazione olomorfa tra superfici iperboliche, con le loro metriche iperboliche. Dimostra che la lunghezza di $f \circ \gamma$ è al più la lunghezza di $\gamma$, per ogni cammino liscio a tratti $\gamma$ in $X$.
2. Dimostra che la metrica iperbolica di $\mathbb{D} \setminus \{ 0 \}$ è $\frac{|dw|}{|w| \log(1/|w|)}$.
3. Trova la lunghezza della circonferenza $|w| = r$ in questa metrica, e il suo limite per $r \to 0$.
:::

::: exercise exr:unfm-prove-perron {level=3}
Dimostra il @thm:unfm-perron. Sia $\mathcal{F}$ una famiglia di Perron su $W$ con inviluppo $s$, e $B \subset W$ un disco di carta chiuso.

1. Per $x_0 \in \operatorname{int} B$ trova una successione crescente in $\mathcal{F}$ che è armonica su $\operatorname{int} B$ e il cui limite in $x_0$ è $s(x_0)$.
2. Sia $s(x_0) < \infty$. Dimostra che il limite $w$ della successione è $s$ su tutto $\operatorname{int} B$.
3. Completa la dimostrazione.
:::

::: exercise exr:unfm-prove-uniformization {level=3}
Sia $X$ una superficie di Riemann semplicemente connessa con funzioni di Green. Dimostra che $X$ è biolomorfa a $\mathbb{D}$.

1. Costruisci $f_p \colon X \to \mathbb{D}$ con $|f_p| = e^{-G_p}$.
2. Dimostra che $G_p(q) = G_q(p)$ per $p \neq q$.
3. Dimostra che $f_p$ è iniettiva, e completa la dimostrazione.
:::

::: exercise exr:unfm-prove-picard {level=3}
1. Dimostra il @thm:unfm-picard.
2. Sia $f$ una funzione intera tale che $f \circ f$ non abbia punti fissi. Dimostra che $f(z) = z + b$ con $b \neq 0$. Considera $h(z) = \frac{f(f(z)) - z}{f(z) - z}$.
:::

::: exercise exr:unfm-curvature-comparison {level=3}
1. Sia $\lambda \, |dz|$ una metrica conforme su $\mathbb{D}$ con curvatura $K \leq -1$ in ogni punto. Dimostra che $\lambda(z) \leq \frac{2}{1 - |z|^2}$. Per $r < 1$ confronta $\lambda$ con $\lambda_r(z) = \frac{2r}{r^2 - |z|^2}$ su $|z| < r$, in un massimo di $\lambda/\lambda_r$.
2. Sia $X$ compatta. Dimostra che $X$ ha al più una metrica conforme con curvatura costante $-1$.
:::

::: exercise exr:unfm-exhaustion {level=4 source=koebe1907}
Sia $X$ l'unione di insiemi aperti semplicemente connessi $\Omega_1 \subset \Omega_2 \subset \cdots$ che hanno funzioni di Green. Koebe trovò l'applicazione da $X$ come limite di applicazioni dagli insiemi $\Omega_n$. Sia $p \in \Omega_1$, e sia $z$ una carta con $z(p) = 0$.

1. Dimostra che esistono applicazioni biolomorfe $f_n \colon \Omega_n \to \{ |w| < R_n \}$ con $f_n(p) = 0$ e $\frac{d f_n}{dz}(p) = 1$, e che $R_1 \leq R_2 \leq \cdots$.
2. Una funzione olomorfa iniettiva $F$ su $|\zeta| < R$ con $F(0) = 0$ e $F'(0) = 1$ soddisfa $|F(\zeta)| \leq \frac{R^2 |\zeta|}{(R - |\zeta|)^2}$. Puoi usare questo fatto senza dimostrarlo. Dimostra che una successione di $(f_n)$ converge su $X$, uniformemente sugli insiemi compatti, a una funzione olomorfa iniettiva $f$.
3. Dimostra che $X$ è biolomorfa a $\mathbb{C}$ o a $\mathbb{D}$.
:::

::: exercise exr:unfm-algebraic-functions {level=4 source=poincare1883}
Il teorema di Poincaré del 1883 esprime una funzione a più valori $y$ di $x$ mediante due funzioni a un solo valore di una terza variabile. Sia $F(x, y)$ un polinomio irriducibile di grado positivo in $y$, e sia $X$ la sua superficie del @thm:brc-algebraic-function.

1. Dimostra che esistono un modello $M$ e funzioni meromorfe $x(t)$, $y(t)$ su $M$ con $F(x(t), y(t)) = 0$. Dimostra che sono invarianti per un gruppo $\Gamma \cong \pi_1(X)$ di automorfismi di $M$ che agisce senza punti fissi.
2. Che tipo di funzioni sono $x(t)$ e $y(t)$ se $X$ ha genere $0$, e se ha genere $1$?
3. Sia $X$ di genere $g \geq 2$, e siano $x(t)$, $y(t)$ funzioni meromorfe su $\mathbb{C}$ con $F(x(t), y(t)) = 0$. Dimostra che tutte e due sono costanti.
:::

::: exercise exr:unfm-compute {level=2 compute=true}
Usa la funzione `Green` del pacchetto `uniformize` con la tolleranza $10^{-9}$.

1. Sia $n = 80$. Trova il valore nel punto $(\frac{1}{2}, 0)$ per il disco unitario e per il quadrato intero. Perché il secondo valore deve essere maggiore, entro l'errore del metodo?
2. Prendi il passo della griglia come unità di lunghezza, in modo che il disco unitario abbia raggio $n/2$. Trova i valori per il disco a quattro passi dal centro, per $n = 20$, $40$ e $80$. Quale proprietà di $\mathbb{C}$ riconosci?
:::

::: exercise exr:unfm-lean {level=2 lean=true}
Dimostra in Lean che $\exp$ è un'applicazione di rivestimento da $\mathbb{C}$ a $\mathbb{C} \setminus \{ 0 \}$, e trova le sue fibre. Il primo enunciato è in Mathlib.

```lean
import Mathlib.Analysis.Complex.CoveringMap

example : IsCoveringMap
    (fun z : ℂ ↦ (⟨Complex.exp z, z.exp_ne_zero⟩ : {z : ℂ // z ≠ 0})) := by
  sorry

example (z w : ℂ) : Complex.exp z = Complex.exp w ↔
    ∃ n : ℤ, z = w + n * (2 * Real.pi * Complex.I) := by
  sorry
```
:::
