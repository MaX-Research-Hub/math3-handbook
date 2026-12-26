---
title: Soluzioni
source: content/N10-dynamical-systems/12-area-preserving/solutions.md
source_hash: "7000dbc3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:apm-liouville
1. $T_K = S_2 \circ S_1$ con il colpo $S_1(\theta, r) = (\theta, r + K\sin\theta)$ e il moto libero $S_2(\theta, r) = (\theta + r, r)$. Le inverse sono $(\theta, r - K\sin\theta)$ e $(\theta - r, r)$.
2. Sì, il suo determinante è $1$. No: la circonferenza unitaria va nell'ellisse $x^2/4 + 4y^2 = 1$.
3. Allora $\beta = 4\pi$ e $P$ è l'identità.
:::

::: answer chk:apm-symplectic
1. Sì, $\det = 9 - 8 = 1$. La traccia è $6 > 2$, quindi è iperbolico, con autovalori $3 \pm 2\sqrt2$.
2. Per il teorema di Cayley-Hamilton $M^2 - tM + I = 0$, quindi $M^2 = -I$ e $M^4 = I$.
3. $J^{\mathsf T} = -J = J^{-1}$, quindi $J^{\mathsf T} J J = J$. Per $m = 1$ gli autovalori sono $\pm i$.
:::

::: answer chk:apm-recurrence
1. $f^n(U)$ sta nel disco di raggio $2^{-n} < \frac34$, quindi nessun punto di $U$ torna in $U$. L'applicazione moltiplica le aree per $\frac14$.
2. Nessun compatto $D$ con $v(D) > 0$ soddisfa $f(D) \subseteq D$, poiché $f$ aumenta di $1$ il valore massimo di $x$ su $D$.
3. Se $0$ attira ogni punto vicino, allora per linearità $A^n \mathbf{x} \to 0$ per ogni $\mathbf{x}$, quindi $A^n \to 0$. Ma $\det A^n = 1$.
:::

::: answer chk:apm-twist
1. No, $\partial\theta'/\partial r = -1$. La sua inversa $(\theta + r, r)$ è $T_0$, un'applicazione a torsione.
2. $h = \frac12 (\theta' - \theta)^2$, con $\partial_1 \partial_2 h = -1$. L'@eq:apm-euler-lagrange dà $\theta_{k+1} - 2\theta_k + \theta_{k-1} = 0$, quindi $\theta_k = \theta_0 + kr$.
3. Tipo $0/1$: $r = 0$ e $\sin\theta = 0$, i punti $(0, 0)$ e $(\pi, 0)$. Tipo $1/1$: $(0, 2\pi)$ e $(\pi, 2\pi)$.
:::

::: answer chk:apm-kam
1. Le circonferenze $r = 2\pi/3 + 2\pi k$. Sì: ogni loro punto ha periodo $3$.
2. Per $\omega = p_0/q_0$ la scelta $p = p_0$, $q = q_0$ dà $0$ a sinistra dell'@eq:apm-diophantine.
3. $M = DT_K(0, 0)$ ha traccia $2 + K$, quindi $R = -K/4$.
:::

::: answer chk:apm-billiards
1. Le orbite con $\alpha/\pi = p/q$, frazione ridotta ai minimi termini, hanno periodo $q$. Se $\alpha/\pi$ è irrazionale, i punti di rimbalzo sono densi sulla circonferenza per il @thm:orb-irrational-rotation, ma le corde restano fuori dalla circonferenza di raggio $|\cos\alpha|$, quindi un'orbita è densa nel tavolo solo se $\cos\alpha = 0$, e allora è un diametro: nessuna orbita è densa nel tavolo.
2. Per il fuoco $(c, 0)$ con $c^2 = a^2 - b^2$, $d = c v_2$, quindi $\lambda = b^2 v_1^2 + a^2 v_2^2 - c^2 v_2^2 = b^2$.
3. Si conserva l'area $ds \, dp$, quindi la dimostrazione della @prop:apm-no-attractor vale anche sul cilindro.
:::

::: answer chk:apm-chaos
1. L'applicazione conserva l'area per il @thm:apm-poincare-section, quindi il prodotto dei moltiplicatori è $1$, non $6$.
2. $DH = \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix}$ ha determinante $-b = 1$.
3. Nessuna: ogni orbita sta su una curva di livello di $J$.
:::

## Esercizi

::: solution exr:apm-symplectic-test
I determinanti sono $1$, $1$, $1$ e $3$, quindi le prime tre sono simplettiche. La prima ha traccia $4$ ed è iperbolica, con autovalori $2 \pm \sqrt3$. La seconda ha traccia $2$ ed è parabolica. La terza ha traccia $1$ ed è ellittica, con $\beta = \pi/3$.
:::

::: solution exr:apm-pi-type
$DT_K(\pi, 0) = \begin{pmatrix} 1 - K & 1 \\ -K & 1 \end{pmatrix}$ ha traccia $2 - K$. Il punto è ellittico per $0 < K < 4$, con $\cos\beta = 1 - K/2$, e parabolico per $K = 4$, con autovalore doppio $-1$. Per $K > 4$ è iperbolico con due autovalori negativi. Quando $K$ passa per $4$ gli autovalori $e^{\pm i\beta}$ si incontrano in $-1$ e si separano lungo l'asse negativo.
:::

::: solution exr:apm-circle-two
$B(s, \alpha) = (s + 2\alpha, \alpha)$ ha periodo $2$ quando $4\alpha \in 2\pi\mathbb{Z}$, quindi $\alpha = \pi/2$: ogni diametro è un'orbita di periodo $2$. $DB = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$, quindi $DB^2 = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix}$, con traccia $2$: parabolico.
:::

::: solution exr:apm-inverse
Da $\theta' = \theta + r'$ e $r' = r + K\sin\theta$ segue $\theta = \theta' - r'$ e $r = r' - K\sin(\theta' - r')$. Quindi $T_K^{-1}(\theta, r) = (\theta - r, \ r - K\sin(\theta - r))$. Con $c = \cos(\theta - r)$, la matrice jacobiana è $\begin{pmatrix} 1 & -1 \\ -Kc & 1 + Kc \end{pmatrix}$, di determinante $1 + Kc - Kc = 1$, e $\partial\theta'/\partial r = -1$.
:::

::: solution exr:apm-origin
$DT_K(0, 0) = \begin{pmatrix} 1 + K & 1 \\ K & 1 \end{pmatrix}$ ha traccia $2 + K$. Gli autovalori sono le radici di $\lambda^2 - (2 + K)\lambda + 1$, cioè $\lambda = \big(2 + K \pm \sqrt{K^2 + 4K}\big)/2$. Per $K > 0$ la traccia supera $2$ e il punto è iperbolico con autovalori positivi. Per $-4 < K < 0$ la traccia sta in $(-2, 2)$ e il punto è ellittico.
:::

::: solution exr:apm-pendulum
1. Il campo $(v, -\sin\theta)$ ha divergenza $0$, quindi $\varphi_t$ conserva l'area per il @thm:dep-liouville. È il flusso di $H = \frac12 v^2 - \cos\theta$.
2. In un punto fisso $D\varphi_t = e^{tA}$, dove $A$ è la matrice della parte lineare (per il @thm:dep-differentiable). In $(0, 0)$ vale $A = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ e $e^{tA} = \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix}$, ellittico a meno che $t \in \pi\mathbb{Z}$, nel qual caso è $\pm I$ e parabolico. In $(\pi, 0)$ vale $A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ e $e^{tA} = \begin{pmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{pmatrix}$, iperbolico per $t \ne 0$ con autovalori $e^{\pm t}$.
3. $\varphi_t$ è un diffeomorfismo del piano che conserva l'area, quindi vale la @prop:apm-no-attractor.
:::

::: solution exr:apm-flip
Poni $\theta_0 = \pi + u$, $\theta_1 = \pi - u$ e $\theta_{k+2} = \theta_k$. L'@eq:apm-lagrange con $k = 0$ diventa $2\theta_1 - 2\theta_0 = K\sin\theta_0$, cioè $-4u = -K\sin u$, e con $k = 1$ dà lo stesso. Gli impulsi sono $r_0 = 2u$ e $r_1 = -2u$, e infatti $T_K(\pi + u, 2u) = (\pi - u, -2u)$. La funzione $\sin u / u$ decresce da $1$ a $0$ su $(0, \pi)$, quindi $\sin u / u = 4/K$ ha lì una radice se e solo se $K > 4$, e allora una sola.
:::

::: solution exr:apm-joachimsthal
1. $\langle A(x + \tau v), x + \tau v \rangle = 1 + 2\tau\langle Ax, v \rangle + \tau^2 \langle Av, v \rangle$ vale $1$ per $\tau = 0$ e per il $\tau > 0$ dell'enunciato. Allora $\langle Ax', v \rangle = \langle Ax, v \rangle + \tau\langle Av, v \rangle = -\langle Ax, v \rangle$.
2. Con $n = Ax'$, $v' = v - 2\langle v, n \rangle n / \langle n, n \rangle$, $\langle n, v' \rangle = -\langle n, v \rangle$. Quindi $\langle Ax', v' \rangle = -\langle Ax', v \rangle = \langle Ax, v \rangle$.
:::

::: solution exr:apm-ellipse-two
1. Una corda di periodo $2$ da $x$ corre lungo la normale $Ax$, fino a $y = x + \tau Ax$, e deve essere normale in $y$, quindi $Ay = Ax + \tau A^2 x$ è parallela ad $Ax$. Così $A^2 x = (x_1/a^4, x_2/b^4)$ è parallelo ad $Ax = (x_1/a^2, x_2/b^2)$. Questo significa che $x_1 x_2 (a^{-2} b^{-4} - a^{-4} b^{-2}) = 0$, quindi $x_1 x_2 = 0$ poiché $a \ne b$, e $x$ sta su un asse. I due assi sono normali all'ellisse nei loro estremi.
2. L'ellisse è contenuta nel disco di raggio $a$, quindi l'asse maggiore, di lunghezza $2a$, è il diametro. La larghezza nella direzione $u$ è $2\sqrt{a^2 u_1^2 + b^2 u_2^2} \ge 2b$, quindi l'asse minore è la corda più stretta. Nella @fig:apm-billiard-phase l'asse minore è ellittico e l'asse maggiore iperbolico.
:::

::: solution exr:apm-ellipse-compute
`Bounce` con `Ellipse{2, 1}` e i punti iniziali della @fig:apm-ellipse dà $J = -0.439989324241$, con una variazione di $3.5 \times 10^{-14}$ dopo $1000$ rimbalzi, e $J = -0.681119179680$, con una variazione di $1.3 \times 10^{-14}$. Poi $\lambda = 0.774362$ e $1.855693$, e la funzione `Tangency`, il test della dimostrazione della @prop:apm-ellipse-caustic, dà al più $1.7 \times 10^{-13}$ e $4.9 \times 10^{-14}$. Due orbite distanti $10^{-10}$ sono distanti $8.22 \times 10^{-9}$ dopo $40$ rimbalzi nell'ellisse, e distanti $2.82$ nello stadio.
:::

::: solution exr:apm-lean
```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic

open Matrix

/-- The Jacobian of the standard map has determinant one. -/
theorem standard_jacobian_det (K θ : ℝ) :
    !![1 + K * Real.cos θ, 1; K * Real.cos θ, 1].det = 1 := by
  rw [Matrix.det_fin_two_of]
  ring
```

`Matrix.det_fin_two_of` scrive il determinante di `!![a, b; c, d]` come `a * d - b * c`, e `ring` dimostra che $(1 + Kc) - Kc = 1$. Il file è stato verificato rispetto a Mathlib.
:::

::: solution exr:apm-eigenvalues-proof
Parte 1: $\det(M^{\mathsf T} J M) = (\det M)^2 \det J$ e $\det J = 1$, quindi $\det M = \pm 1$. Moltiplica $M^{\mathsf T} J M = J$ per $J^{-1}$ a sinistra e per $M^{-1}$ a destra: il risultato è $M^{-1} = J^{-1} M^{\mathsf T} J$.

Parte 2: per la parte 1, $M^{-1}$ ha il polinomio caratteristico di $M^{\mathsf T}$, che è quello di $M$. Quindi $\lambda$ e $1/\lambda$ sono autovalori di $M$ con la stessa molteplicità, poiché $\lambda \ne 0$. Poiché $M$ è reale, anche $\bar\lambda$ è un autovalore, con la stessa molteplicità.
:::

::: solution exr:apm-recurrence-flow
1. La dimostrazione del @thm:apm-recurrence usa solo il fatto che $f$ è iniettiva e conserva il contenuto degli insiemi misurabili secondo Jordan, e questo vale in $\mathbb{R}^n$ per il @thm:change-of-variables.
2. Per il @thm:dep-liouville l'applicazione al tempo uno $\varphi_1$ conserva il volume. Sia $E$ l'insieme dei punti di $D$ le cui orbite rispetto a $\varphi_1$ non tornano mai a distanza minore di $\varepsilon$ dal punto di partenza. Ogni sottoinsieme $U$ di $E$ compatto, misurabile secondo Jordan e di diametro minore di $\varepsilon$ ha $v(U) = 0$ per la parte 1. Quindi $E$ ha contenuto interno $0$, per ogni $\varepsilon$.
:::

::: solution exr:apm-generating-converse
Scrivi $F = (X, Z)$, e $y = Y(x, x')$, $y' = Y'(x, x')$ vicino a un punto.

1. Ci servono $\partial_1 h = -Y$ e $\partial_2 h = Y'$. Su un disco una $h$ di questo tipo esiste se e solo se le derivate parziali miste coincidono, $\partial(-Y)/\partial x' = \partial Y'/\partial x$.
2. Da $X(x, Y(x, x')) = x'$ segue $\partial Y/\partial x' = 1/X_y$ e $\partial Y/\partial x = -X_x/X_y$. Poiché $Y'(x, x') = Z(x, Y(x, x'))$, $\partial Y'/\partial x = Z_x - Z_y X_x / X_y = -\det DF / X_y$. Quindi la condizione della parte 1 diventa $-1/X_y = -\det DF / X_y$, cioè $\det DF = 1$.
:::

::: solution exr:apm-period-three
1. Il perimetro $L(s_0, s_1) + L(s_1, s_2) + L(s_2, s_0)$ è continuo su un compatto di terne, quindi ha un massimo. Un triangolo degenere ha perimetro al più $2d$, con $d$ il diametro, mentre un triangolo con un lato sul diametro ne ha uno maggiore, per la disuguaglianza triangolare. Quindi il massimo è in tre punti distinti, che possiamo numerare in senso antiorario. Nel massimo ogni derivata parziale si annulla, e questa è l'@eq:apm-euler-lagrange per $h = -L$. Quindi per il @thm:apm-generating-function e la @prop:apm-billiard-area il triangolo è un'orbita che fa un giro solo.
2. Nella circonferenza unitaria i triangoli di perimetro massimo sono quelli equilateri, con $\alpha = \pi/3$, e ogni punto della circonferenza è un vertice di uno di questi.
:::

::: solution exr:apm-greene-compute
`PeriodicOrbit` e `Residue` riproducono la tabella della @sec:apm-kam. Il residuo dell'orbita di tipo $144/233$ è $0.001038$ per $K = 0.95$ e $388$ per $K = 1$. La bisezione su $[0.95, 1]$ per il residuo $0.25$ dà $K = 0.971637$, vicino al valore di Greene.
:::

::: solution exr:apm-last-geometric
1. Nello schema della @sec:apm-kam l'area entra in gioco con le aree uguali sotto $C$ e $F(C)$; senza di essa $F(C)$ potrebbe stare interamente sopra $C$. Birkhoff usa l'area nello stesso modo: un'applicazione di questo tipo non può spostare tutta da una parte sola una curva chiusa che fa il giro dell'annulo.
2. $F(\theta, r) = (\theta + r - \frac12, \ r + \frac18 r(1 - r))$. In un punto fisso $r(1 - r) = 0$, ma su $r = 0$ e $r = 1$ l'applicazione ruota di $\mp\frac12$. Non conserva l'area.
:::

::: solution exr:apm-chirikov
1. $H = \frac12 r^2 + K\cos\theta$ dà $\theta' = r$ e $r' = K\sin\theta$. La sella in $\theta = 0$ ha $H = K$. Sulla separatrice $\frac12 r^2 = K(1 - \cos\theta)$, che è massima in $\theta = \pi$, dove $r^2 = 4K$.
2. Le regioni arrivano a $2\sqrt K$ e a $2\pi - 2\sqrt K$, quindi si sovrappongono quando $4\sqrt K > 2\pi$, cioè $K > \pi^2/4 = 2.47$. Questo è più del doppio di $0.9716$. Chirikov migliora il risultato tenendo conto delle risonanze di ordine superiore e della larghezza degli strati caotici [@chirikov1979].
:::
