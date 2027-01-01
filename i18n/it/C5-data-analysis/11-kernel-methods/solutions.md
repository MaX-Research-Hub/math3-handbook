---
title: Soluzioni
source: content/C5-data-analysis/11-kernel-methods/solutions.md
source_hash: "d3e26a34"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:krn-opening
1. $\varphi(x) = (1, 2, 5)$ e $\varphi(y) = (0, -1, 1)$, con il prodotto scalare $0 - 2 + 5 = 3$. Inoltre $\langle x, y \rangle = -2$ e $\lVert x \rVert^2 \lVert y \rVert^2 = 5 \cdot 1 = 5$, con la somma 3.
2. L'insieme dei punti dove $6 - x_1^2 - x_2^2$ è nullo è la circonferenza di raggio $\sqrt6 \approx 2.449$ centrata nell'origine. Separa gli anelli, poiché $x_1^2 + x_2^2$ è al più 1.75 sull'anello interno e almeno 7.31 su quello esterno.
3. $\binom{13}{3} = 286$.
:::

::: answer chk:krn-kernels
1. La matrice di Gram è $\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$, con traccia 3 e determinante 1. Entrambi gli autovalori sono positivi.
2. No. Nell'unico punto $x = 0$ la matrice di Gram è $k(0, 0) = -1 < 0$.
3. $\exp(-d^2 / (2 \sigma^2)) = 1/2$ dà $d = \sigma \sqrt{2 \ln 2} \approx 1.177 \, \sigma$.
:::

::: answer chk:krn-rkhs
1. $f = f_w$ con $w = (3, -4)$, quindi $\lVert f \rVert_{\mathcal{H}} = 5$. In $x = (1, 1)$, $|f(x)| = 1 \le 5 \sqrt{k(x, x)} = 5 \sqrt2$.
2. $\lVert f \rVert_{\mathcal{H}}^2 = k(0, 0) + k(1, 1) - 2 k(0, 1) = 2 - 2 e^{-1/2} \approx 0.787$.
3. Per la @prop:krn-evaluation, $|f(x)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{k(x, x)} = \lVert f \rVert_{\mathcal{H}}$ per ogni $x$.
:::

::: answer chk:krn-representer
1. $K = (1)$, quindi $\alpha = 3 / (1 + \lambda)$ e $\hat f(x_1) = 3 / (1 + \lambda)$: 1.5 per $\lambda = 1$ e 1 per $\lambda = 2$.
2. Allora $J(f)$ dipende da $f$ solo attraverso i valori $f(x_i)$. Aggiungere a un punto di minimo qualsiasi funzione $g \ne 0$ ortogonale a $S$ non cambia questi valori, poiché $g(x_i) = \langle g, k(\cdot, x_i) \rangle_{\mathcal{H}} = 0$, quindi si ottiene un altro punto di minimo.
3. Ciascun $k(x, x_i)$ tende a 0, quindi l'adattamento tende a $m = \bar y$.
:::

::: answer chk:krn-svm
1. 2, 0.5 e 0.
2. Gli 8 vettori di supporto. Un punto con margine superiore a 1 mantiene un margine superiore a 1 dopo una piccola perturbazione, quindi lo stesso $(f^*, \beta^*)$ e $\lambda^*$ soddisfano ancora le condizioni KKT.
3. Il passo varia $\lambda_r$ di $y_r t$ e $\lambda_s$ di $-y_s t$, quindi $\sum_i \lambda_i y_i$ varia di $y_r^2 t - y_s^2 t = 0$. Il valore iniziale $\lambda = 0$ soddisfa l'equazione.
:::

::: answer chk:krn-kpca
1. $J \mathbf{1} = 0$, quindi $K_c \mathbf{1} = J K J \mathbf{1} = 0$. Per $\mu_j > 0$, $\mathbf{1}^{\mathsf T} u_j = \mathbf{1}^{\mathsf T} K_c u_j / \mu_j = (K_c \mathbf{1})^{\mathsf T} u_j / \mu_j = 0$. Quindi i punteggi di ciascuna componente hanno media 0.
2. Allora $K = X X^{\mathsf T}$ e $K_c = X_c X_c^{\mathsf T}$, la matrice di Gram dei dati centrati. Per la @prop:eym-gram-trick i punteggi sono i punteggi principali del Capitolo 3, a meno del segno.
3. $\operatorname{tr} K_c \approx 41.64 / 0.167 \approx 249.3$, e $(41.64 + 34.55) / 249.3 \approx 0.306$, circa il 30.6 per cento.
:::

::: answer chk:krn-random-features
1. Con tutti i $b_j = 0$ la dimostrazione del @thm:krn-random-features dà $\mathbb{E} \langle z(x), z(y) \rangle = \mathbb{E} \cos \langle w, x - y \rangle + \mathbb{E} \cos \langle w, x + y \rangle = k(x, y) + \exp(-\lVert x + y \rVert^2 / (2 \sigma^2))$. Il secondo termine rende la stima distorta.
2. $D \ge 8 \ln(200) / 0.05^2 \approx 16\,955$.
3. La sua media è $k(x, x) = 1$. Vale $1 + \frac1D \sum_j \cos(2 \langle w_j, x \rangle + 2 b_j)$, che in generale è diverso da 1.
:::

## Esercizi

::: solution exr:krn-gram-three
Con $a = e^{-1/2} \approx 0.6065$ e $b = e^{-2} \approx 0.1353$,
$$ K = \begin{pmatrix} 1 & a & b \\ a & 1 & a \\ b & a & 1 \end{pmatrix} . $$
I minori principali sono 1, $1 - a^2 = 1 - e^{-1} \approx 0.632$ e $\det K = 1 - 2 a^2 - b^2 + 2 a^2 b \approx 0.345$. Sono tutti positivi, quindi $K$ è definita positiva.
:::

::: solution exr:krn-square-features
$\langle x, y \rangle^2 = x_1^2 y_1^2 + 2 x_1 x_2 y_1 y_2 + x_2^2 y_2^2 = \langle \varphi(x), \varphi(y) \rangle$. Inoltre, $(\langle x, y \rangle + 1)^2 = \langle x, y \rangle^2 + 2 \langle x, y \rangle + 1$, che è il prodotto scalare delle caratteristiche $(1, \sqrt2 \, x_1, \sqrt2 \, x_2, x_1^2, \sqrt2 \, x_1 x_2, x_2^2)$.
:::

::: solution exr:krn-hinge-margin
Il margine è $(-1)(-0.3) = 0.3 > 0$, quindi il punto è classificato correttamente. La sua perdita a cerniera è $1 - 0.3 = 0.7$. Il margine è inferiore a 1, quindi $\lambda^*_i = C$.
:::

::: solution exr:krn-not-kernel
(a) $k(1, 1) = -1 < 0$. (b) $k(\pi/2, \pi/2) = \cos \pi = -1 < 0$. (c) La matrice di Gram nei punti 0, 0.9 e 1.8 ha righe $(1, 1, 0)$, $(1, 1, 1)$ e $(0, 1, 1)$, poiché solo le punti 0 e 1.8 distano più di 1. Per $c = (1, -1, 1)$, $c^{\mathsf T} K c = 3 - 2 - 2 = -1 < 0$.
:::

::: solution exr:krn-closure-tensor
$\sum_{r, s} u_r(x) v_s(x) u_r(y) v_s(y) = \sum_r u_r(x) u_r(y) \sum_s v_s(x) v_s(y) = k_1(x, y) k_2(x, y)$, quindi si applica la parte 1 della @prop:krn-closure. Una matrice semidefinita positiva $M = \sum_l \mu_l v_l v_l^{\mathsf T}$ è la matrice di Gram dei vettori $a_i = (\sqrt{\mu_l} \, v_{li})_l$, come nella dimostrazione del @thm:krn-svm-dual. Per kernel generali, fissa i punti $x_1, \dots, x_n$. Allora $K_1$ e $K_2$ sono matrici di Gram di vettori in $\mathbb{R}^n$, e la prima parte, applicata a $u(x_i) = a_i$ e $v(x_i) = b_i$ sull'insieme degli $n$ punti, mostra che $K_1 \circ K_2$ è una matrice di Gram.
:::

::: solution exr:krn-gaussian-second
Per l'@eq:krn-cos-normal, $k(x_i, x_l) = \mathbb{E} \cos \langle w, x_i - x_l \rangle = \mathbb{E} [\cos \langle w, x_i \rangle \cos \langle w, x_l \rangle + \sin \langle w, x_i \rangle \sin \langle w, x_l \rangle]$. Moltiplica per $c_i c_l$ e somma. Il valore atteso di una somma di due quadrati è almeno 0, e $k$ è simmetrica.
:::

::: solution exr:krn-ridge-linear
$(X^{\mathsf T} X + \lambda I) X^{\mathsf T} = X^{\mathsf T} X X^{\mathsf T} + \lambda X^{\mathsf T} = X^{\mathsf T} (X X^{\mathsf T} + \lambda I)$. Entrambe le matrici con $\lambda I$ sono definite positive e quindi invertibili. Moltiplica a sinistra per $(X^{\mathsf T} X + \lambda I)^{-1}$ e a destra per $(X X^{\mathsf T} + \lambda I)^{-1}$. Applica l'identità a $y$ e prendi il prodotto scalare con $x$. Per $n = 10^4$ e $p = 10$ la seconda forma è più conveniente. Calcola $X^{\mathsf T} X$ in circa $n p^2 = 10^6$ operazioni e risolve un sistema di dimensione 10, mentre la prima fattorizza una matrice di dimensione $10^4$ in circa $3 \cdot 10^{11}$ operazioni.
:::

::: solution exr:krn-centring
Per la @prop:krn-centring, $(K_c)_{ii} = \lVert \tilde\varphi_i \rVert^2$. Dagli elementi $K_{il} - r_i - r_l + r$, $\operatorname{tr} K_c = \sum_i K_{ii} - 2 n r + n r = \sum_i K_{ii} - n r$. Per il kernel gaussiano $K_{ii} = 1$, quindi $\operatorname{tr} K_c = n (1 - r)$. Per $\sigma \to \infty$ ogni elemento di $K$ tende a 1, quindi $r \to 1$ e $\operatorname{tr} K_c \to 0$: tutte le caratteristiche si confondono.
:::

::: solution exr:krn-schur-strict
Sia $c^{\mathsf T} (A \circ B) c = 0$. Nella dimostrazione del @thm:krn-schur ogni termine $\mu_l (c \circ v_l)^{\mathsf T} A (c \circ v_l)$ è almeno 0, quindi ciascuno è 0. Poiché $A$ è definita positiva, $c \circ v_l = 0$ per ogni $l$ con $\mu_l > 0$. Allora $B_{ii} c_i^2 = \sum_l \mu_l v_{li}^2 c_i^2 = 0$, e $B_{ii} > 0$ implica $c_i = 0$. Per l'esempio, prendi $A = I$ e $B$ diagonale con elementi 1 e 0. Allora $A \circ B = B$ è singolare.
:::

::: solution exr:krn-min-kernel
La funzione $k(\cdot, x)$ è $t$ su $[0, x]$ e $x$ su $[x, 1]$. È continua e lineare a tratti con valore 0 in 0, con pendenza 1 su $(0, x)$ e 0 su $(x, 1)$. Le somme finite conservano queste proprietà. Allora $\int_0^1 k(\cdot, x)' k(\cdot, y)' \, dt$ è la lunghezza di $[0, \min(x, y)]$, che è $k(x, y) = \langle k(\cdot, x), k(\cdot, y) \rangle_0$. Entrambi i membri sono bilineari, quindi coincidono su $\mathcal{H}_0$. In questa forma la proprietà riproducente si scrive $\int_0^x f'(t) \, dt = f(x) - f(0) = f(x)$. Il completamento è lo spazio delle funzioni $f(x) = \int_0^x g(t) \, dt$ con $\int_0^1 g^2$ finito.
:::

::: solution exr:krn-representer-offset
Per $\beta$ fissato il problema è la regressione ridge kernel con risposta $u = y - \beta \mathbf{1}$, quindi la @prop:krn-ridge dà $\alpha = A^{-1} u$. Il residuo è $u - K A^{-1} u = \lambda A^{-1} u$, poiché $I - K A^{-1} = (A - K) A^{-1}$. La funzione obiettivo diventa
$$ \lambda^2 u^{\mathsf T} A^{-2} u + \lambda u^{\mathsf T} A^{-1} K A^{-1} u = \lambda u^{\mathsf T} A^{-1} (\lambda I + K) A^{-1} u = \lambda u^{\mathsf T} A^{-1} u . $$
Questa è una funzione quadratica convessa di $\beta$, minima dove $\mathbf{1}^{\mathsf T} A^{-1} (y - \beta \mathbf{1}) = 0$. In generale $\beta \ne \bar y$. Coincidono quando $\mathbf{1}$ è un autovettore di $K$, e nel limite $\lambda \to \infty$.
:::

::: solution exr:krn-svm-dual-direct
Con moltiplicatori $\lambda_i, \eta_i \ge 0$ la lagrangiana è
$$ \frac12 \lVert f \rVert_{\mathcal{H}}^2 + C \sum_i \xi_i - \sum_i \lambda_i \big(y_i (f(x_i) + \beta) - 1 + \xi_i\big) - \sum_i \eta_i \xi_i . $$
Sia $h = \sum_i \lambda_i y_i k(\cdot, x_i)$. Per la proprietà riproducente $\sum_i \lambda_i y_i f(x_i) = \langle f, h \rangle_{\mathcal{H}}$, quindi i termini con $f$ sono $\frac12 \lVert f - h \rVert^2 - \frac12 \lVert h \rVert^2$, minimi in $f = h$. I termini con $\beta$ sono $-\beta \sum_i \lambda_i y_i$, limitati inferiormente solo se $\sum_i \lambda_i y_i = 0$. I termini con $\xi_i$ sono $(C - \lambda_i - \eta_i) \xi_i$, limitati inferiormente solo se $\lambda_i + \eta_i = C$, che con $\eta_i \ge 0$ dà $\lambda_i \le C$. La funzione duale è allora $\sum_i \lambda_i - \frac12 \lVert h \rVert^2$, e $\lVert h \rVert^2 = \sum_{i, l} \lambda_i \lambda_l y_i y_l K_{il}$ per l'@eq:krn-finite. La dualità forte segue dalla condizione di Slater, come nella dimostrazione del @thm:krn-svm-dual.
:::

::: solution exr:krn-aronszajn
Sia $P = \mathcal{H}_1 \times \mathcal{H}_2$ con $\langle (f_1, f_2), (g_1, g_2) \rangle = \langle f_1, g_1 \rangle + \langle f_2, g_2 \rangle$. È completo. Sia $T(f_1, f_2) = f_1 + f_2$ ed $e_x = (k_1(\cdot, x), k_2(\cdot, x))$. Per la proprietà riproducente $\langle u, e_x \rangle = (T u)(x)$, quindi il nucleo $N$ di $T$ è l'insieme degli $u$ ortogonali a tutti gli $e_x$, e $N$ è chiuso. Sia $M$ l'insieme degli $u$ ortogonali a $N$. È chiuso e quindi completo, e l'argomento con la legge del parallelogramma nella dimostrazione del @thm:krn-moore-aronszajn scompone ogni $u$ come $u_M + u_N$ con $u_M \in M$ e $u_N \in N$. Allora $T u = T u_M$, $T$ è iniettiva su $M$, e $\lVert u_M \rVert \le \lVert u \rVert$ per il teorema di Pitagora. Quindi la norma $\lVert T u \rVert = \lVert u_M \rVert$ è il minimo richiesto, e $T$ manda $M$ su $\mathcal{H} = T(P)$ conservando i prodotti scalari. Quindi $\mathcal{H}$ è completo. Ciascun $e_x$ appartiene a $M$, e $T e_x = k_1(\cdot, x) + k_2(\cdot, x)$. Per $f = T u$, $\langle f, T e_x \rangle_{\mathcal{H}} = \langle u_M, e_x \rangle = \langle u, e_x \rangle = f(x)$. Quindi $\mathcal{H}$ ha nucleo riproducente $k_1 + k_2$, ed è $\mathcal{H}_{k_1 + k_2}$ per l'unicità nel @thm:krn-moore-aronszajn.
:::

::: solution exr:krn-rahimi
$\langle \tilde z(x), \tilde z(y) \rangle = \frac1D \sum_j \cos \langle w_j, x - y \rangle$, per $\cos a \cos b + \sin a \sin b = \cos(a - b)$. I termini sono indipendenti, con valori in $[-1, 1]$ e media $k(x, y)$ per l'@eq:krn-cos-normal. Il @thm:hoeffding con $b - a = 2$ dà $2 \exp(-2 D \varepsilon^2 / 4) = 2 \exp(-D \varepsilon^2 / 2)$. Con $2D$ coordinate la mappa $z$ della @def:krn-random-features ha la stima $2 \exp(-2 D \varepsilon^2 / 8) = 2 \exp(-D \varepsilon^2 / 4)$, quindi $\tilde z$ ha la stima migliore.
:::

::: hint exr:krn-tumour-cv
Dividi i 400 tumori in 5 blocchi una volta sola, con un seme fisso. Standardizza ogni blocco con le medie e le deviazioni standard degli altri quattro. Riporta gli errori di prova della coppia scelta, non l'errore di prova minimo della griglia. Usa l'ampiezza scelta per le caratteristiche casuali.
:::

::: hint exr:krn-cars-width
Adatta gli scarti dalla media delle 294 auto e riaggiungi la media. L'errore di prova ha un minimo ampio. Per $\lambda$ piccolo e ampiezze grandi, $K + \lambda I$ è quasi singolare, quindi controlla il fattore di Cholesky.
:::

::: hint exr:krn-smo-steps
La funzione obiettivo duale è $\frac12 \sum_i \lambda_i (1 + G_i)$, quindi costa $O(n)$ per passo. Traccia $\log_{10} \delta$ rispetto al passo.
:::

::: solution exr:krn-lean-gram
La matrice è la matrice di Gram dei vettori $\varphi(x_i)$, quindi il fatto di Mathlib si applica alla mappa composta $\varphi \circ x$.

```lean
import Mathlib.Analysis.InnerProductSpace.GramMatrix

open Matrix
open scoped InnerProductSpace

theorem krn_feature_gram {X E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (φ : X → E) {n : ℕ} (x : Fin n → X) :
    (Matrix.of fun i j => ⟪φ (x i), φ (x j)⟫_ℝ).PosSemidef :=
  Matrix.posSemidef_gram ℝ (φ ∘ x)
```
:::
