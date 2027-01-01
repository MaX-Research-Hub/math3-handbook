---
title: Esercizi
source: content/C5-data-analysis/11-kernel-methods/exercises.md
source_hash: "f64326c7"
translator: agent
reviewed_by: ""
---

::: exercise exr:krn-gram-three {level=1}
Scrivi la matrice di Gram del kernel gaussiano di ampiezza 1 nei punti 0, 1 e 2 della retta. Dimostra che è definita positiva con i suoi minori principali.
:::

::: exercise exr:krn-square-features {level=1}
Dimostra che $\langle x, y \rangle^2 = \langle \varphi(x), \varphi(y) \rangle$ su $\mathbb{R}^2$ per $\varphi(x) = (x_1^2, \sqrt2 \, x_1 x_2, x_2^2)$. Trova una mappa delle caratteristiche in $\mathbb{R}^6$ per il kernel $(\langle x, y \rangle + 1)^2$.
:::

::: exercise exr:krn-hinge-margin {level=1}
Un punto di addestramento con etichetta $-1$ ha $f(x) + \beta = -0.3$. È classificato correttamente? Trova la sua perdita a cerniera e il valore del suo moltiplicatore $\lambda^*_i$ per la @prop:krn-support-vectors.
:::

::: exercise exr:krn-not-kernel {level=1}
Dimostra che nessuna di queste funzioni su $\mathbb{R} \times \mathbb{R}$ è un kernel definito positivo: (a) $-x y$; (b) $\cos(x + y)$; (c) la funzione che vale 1 quando $|x - y| \le 1$ e 0 altrimenti. Per (c) prova con i punti 0, 0.9 e 1.8.
:::

::: exercise exr:krn-closure-tensor {level=2}
Dai una seconda dimostrazione della parte 3 della @prop:krn-closure. Se $k_1(x, y) = \langle u(x), u(y) \rangle$ con $u(x) \in \mathbb{R}^a$ e $k_2(x, y) = \langle v(x), v(y) \rangle$ con $v(x) \in \mathbb{R}^b$, mostra che $k_1 k_2$ è il prodotto scalare delle caratteristiche $(u_r(x) v_s(x))_{r, s}$ in $\mathbb{R}^{ab}$. Poi mostra che ogni matrice semidefinita positiva $n \times n$ è la matrice di Gram di $n$ vettori di $\mathbb{R}^n$, e concludi per tutti i kernel.
:::

::: exercise exr:krn-gaussian-second {level=2}
Dai una seconda dimostrazione della @prop:krn-gaussian partendo dall'@eq:krn-cos-normal. Mostra che $c^{\mathsf T} K c = \mathbb{E} \big[ (\sum_i c_i \cos \langle w, x_i \rangle)^2 + (\sum_i c_i \sin \langle w, x_i \rangle)^2 \big]$ per $w$ normale con media 0 e covarianza $\sigma^{-2} I$.
:::

::: exercise exr:krn-ridge-linear {level=2}
Sia $X \in \mathbb{R}^{n \times p}$ e $\lambda > 0$. Dimostra $X^{\mathsf T} (X X^{\mathsf T} + \lambda I)^{-1} = (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T}$, e concludi che le due forme dell'adattamento lineare nella @sec:krn-representer coincidono. Quale forma è più economica per $n = 10^4$ e $p = 10$?
:::

::: exercise exr:krn-centring {level=2}
Mostra che $\operatorname{tr} K_c / n$ è la media di $\lVert \tilde\varphi_i \rVert^2$, e che $\operatorname{tr} K_c = n (1 - r)$ per il kernel gaussiano, con $r$ la media di tutti gli elementi di $K$. Che cosa succede a $\operatorname{tr} K_c$ per $\sigma \to \infty$?
:::

::: exercise exr:krn-schur-strict {level=3}
Sia $A$ definita positiva e $B$ semidefinita positiva con $B_{ii} > 0$ per ogni $i$. Mostra che $A \circ B$ è definita positiva. Fai un esempio in cui $A \circ B$ è singolare quando un $B_{ii} = 0$.
:::

::: exercise exr:krn-min-kernel {level=3}
Sia $k(x, y) = \min(x, y)$ su $[0, 1]$. Mostra che ogni $f$ nello spazio vettoriale $\mathcal{H}_0$ generato dalle funzioni $k(\cdot, x)$ è continua e lineare a tratti con $f(0) = 0$, e che $\langle f, g \rangle_0 = \int_0^1 f'(t) g'(t) \, dt$. Verifica la proprietà riproducente in questa forma.
:::

::: exercise exr:krn-representer-offset {level=3}
La regressione ridge kernel con intercetta minimizza $\sum_i (y_i - f(x_i) - \beta)^2 + \lambda \lVert f \rVert_{\mathcal{H}}^2$ rispetto a $f$ e $\beta$. Sia $A = K + \lambda I$. Mostra che il minimo ha $\beta = \mathbf{1}^{\mathsf T} A^{-1} y / \mathbf{1}^{\mathsf T} A^{-1} \mathbf{1}$ e $\alpha = A^{-1} (y - \beta \mathbf{1})$. È $\beta = \bar y$, come nell'@alg:krn-ridge?
:::

::: exercise exr:krn-svm-dual-direct {level=3}
Ricava l'@eq:krn-svm-dual senza i punti $a_i$. Scrivi la lagrangiana dell'@eq:krn-soft-svm con gli scarti $\xi_i$ in $\mathcal{H} \times \mathbb{R} \times \mathbb{R}^n$, e minimizzala rispetto a $f$ completando il quadrato in $\mathcal{H}$.
:::

::: exercise exr:krn-aronszajn {level=4 source=aronszajn1950}
Siano $k_1$ e $k_2$ kernel con spazi $\mathcal{H}_1$ e $\mathcal{H}_2$. Mostra che $\mathcal{H}_{k_1 + k_2}$ è l'insieme delle somme $f_1 + f_2$ con $f_i \in \mathcal{H}_i$, con $\lVert f \rVert^2 = \min \{ \lVert f_1 \rVert^2 + \lVert f_2 \rVert^2 : f_1 + f_2 = f \}$.
:::

::: exercise exr:krn-rahimi {level=4 source=rahimi2007}
Sia $\tilde z(x) = D^{-1/2} (\cos \langle w_j, x \rangle, \sin \langle w_j, x \rangle)_{j = 1, \dots, D} \in \mathbb{R}^{2D}$, con $w_j$ come nella @def:krn-random-features. Mostra che $\mathbb{E} \langle \tilde z(x), \tilde z(y) \rangle = k(x, y)$ e che l'errore supera $\varepsilon$ con probabilità al più $2 \exp(-D \varepsilon^2 / 2)$. A parità di numero di coordinate, quale tra $z$ e $\tilde z$ ha la stima migliore?
:::

::: exercise exr:krn-tumour-cv {level=2 compute=true}
Sui 400 tumori di addestramento nella @sec:krn-svm, scegli $\sigma$ e $C$ della macchina a vettori di supporto gaussiana con validazione incrociata a 5 blocchi sulla griglia della @fig:krn-tumours, e conta gli errori di prova. Fai lo stesso per la regressione ridge kernel sulle etichette $\pm 1$, classificate per segno, e per una macchina a vettori di supporto lineare con $D = 100$ e $D = 1000$ caratteristiche casuali di Fourier.
:::

::: exercise exr:krn-cars-width {level=2 compute=true}
Per le automobili nella @fig:krn-ridge, calcola l'errore quadratico medio di prova della regressione ridge kernel sulla partizione della @sec:krn-representer per ampiezze da 1 a 200 e $\lambda = 0.1$, 1 e 10. Confronta il migliore con la spline cubica del Capitolo 2 sulla stessa partizione.
:::

::: exercise exr:krn-smo-steps {level=2 compute=true}
Esegui l'@alg:krn-svm-smo sugli anelli con $\sigma = 1$ e $C = 10$, e registra $\delta$ e la funzione obiettivo duale a ogni passo. Quanti passi servono per raggiungere $\delta \le 10^{-3}$, $10^{-6}$ e $10^{-9}$? Confronta con l'@alg:ldual-svm-coordinate, che prende le coppie in ordine.
:::

::: exercise exr:krn-lean-gram {level=2 lean=true}
In Lean con Mathlib, dimostra la parte 1 della @prop:krn-closure: la matrice di Gram di caratteristiche in uno spazio reale con prodotto scalare è semidefinita positiva. Mathlib contiene questo fatto per i vettori come `Matrix.posSemidef_gram`.

```lean
import Mathlib.Analysis.InnerProductSpace.GramMatrix

open Matrix
open scoped InnerProductSpace

theorem krn_feature_gram {X E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (φ : X → E) {n : ℕ} (x : Fin n → X) :
    (Matrix.of fun i j => ⟪φ (x i), φ (x j)⟫_ℝ).PosSemidef := by
  sorry
```
:::

::: lean exr:krn-lean-gram
:::

## Approfondimenti

- L'ampiezza e la penalità determinano la maggior parte del risultato sui tumori. Chi dovrebbe sceglierle, e su quali dati?
- Un metodo kernel conserva tutti i punti di addestramento per classificarne uno nuovo. Che cosa significa questo per la riservatezza delle persone a cui si riferiscono i dati?
- La macchina a vettori di supporto gaussiana traccia un confine che nessuno ha scritto come formula. Quando preferiresti una regola lineare che un medico possa leggere?
