---
title: Soluzioni
source: content/N4-ordinary-differential-equations/10-lyapunov/solutions.md
source_hash: "8af61910"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lyap-stability
1. Ogni soluzione di $x' = 0$ è costante, quindi $|x(t) - 0| = |\xi|$ per ogni $t$, e $\delta = \varepsilon$ va bene. Quindi $0$ è stabile. Non è asintoticamente stabile, poiché nessuna soluzione con $\xi \ne 0$ tende a $0$.
2. La soluzione è $x(t) = \xi / (1 - t\xi)$. Per $\xi > 0$ tende a $\infty$ per $t \to 1/\xi$, per quanto piccolo sia $\xi$. Quindi nessun $\delta$ vale per $\varepsilon = 1$, e $0$ è instabile. Per $\xi < 0$ la soluzione esiste per ogni $t \ge 0$ e $|x(t)| = |\xi| / (1 + t|\xi|) \to 0$.
3. La soluzione è $(\xi_1 e^{at}, \xi_2 e^{-t})$. È stabile per $a \le 0$ e asintoticamente stabile per $a < 0$. Per $a = 0$ i punti $(\xi_1, 0)$ sono equilibri, quindi l'origine non li attrae.
:::

::: answer chk:lyap-functions
1. $\dot V = 2x \cdot (-x^3) = -2x^4 \le 0$, e $V$ è positiva ovunque tranne che in $0$. Quindi $V$ è una funzione di Ljapunov su $\mathbb{R}$ e $0$ è stabile.
2. $\dot V = 2 x_1 x_2 + 2 x_2 (-x_1) = 0$, quindi $V$ è una funzione di Ljapunov e $\mathbf{0}$ è stabile. Non è asintoticamente stabile: $V$ è costante lungo ogni soluzione, quindi una soluzione con $V(\boldsymbol{\xi}) > 0$ resta sulla propria circonferenza.
3. $\dot V = 2 x_1 (-x_1 + x_2) - 2a x_2^2 = -2 (x_1^2 - x_1 x_2 + a x_2^2)$. La forma $x_1^2 - x_1 x_2 + a x_2^2$ non è negativa quando $1 - 4a \le 0$. Quindi ogni $a \ge \frac14$ va bene, per esempio $a = 1$.
:::

::: answer chk:lyap-asymptotic
1. $\dot V = -2 x_1^2 - 2 x_2^2 + 2 x_1 x_2^2$. In $(2, 3)$ si ha $-8 - 18 + 36 = 10 > 0$, quindi $V$ non è stretta su $\mathbb{R}^2$. Ponendo $x_1 = r\cos\theta$ e $x_2 = r\sin\theta$, si ha $x_1 x_2^2 \le r^3 \cdot \frac{2}{3\sqrt3}$, il valore massimo di $\cos\theta \sin^2\theta$. Quindi $\dot V < 0$ per $0 < r^2 < \frac{27}{4}$.
2. Gli equilibri sono $0$ e $\pm 1$. Dalla retta di fase, le soluzioni in $(-1, 1)$ tendono a $0$, mentre le soluzioni con $|\xi| > 1$ si allontanano da $0$. Quindi il bacino di attrazione è $(-1, 1)$.
3. La soluzione passante per un secondo equilibrio $\mathbf{q}$ è costante, quindi non tende a $\mathbf{p}$.
:::

::: answer chk:lyap-linear
1. Se $A$ è diagonale, il membro di sinistra dell'equazione è $2 a_i p_{ii}$ sulla diagonale e $(a_i + a_j) p_{ij}$ fuori. Quindi $P = \operatorname{diag}(\frac12, \frac16)$.
2. Gli autovalori di $A$ sono $a$ e $-1$. Per il @thm:lyap-equation esiste una soluzione definita positiva esattamente quando $a < 0$. Per $a = 1$ l'equazione non ha alcuna soluzione, poiché $a + (-1) = 0$ (@exr:lyap-sylvester).
3. Trasponiamo l'equazione: $P^{\mathsf T}$ risolve $A^{\mathsf T} P^{\mathsf T} + P^{\mathsf T} A = -Q^{\mathsf T} = -Q$. Se la soluzione è unica, allora $P^{\mathsf T} = P$.
:::

::: answer chk:lyap-lasalle
1. $\dot V = 0$ ovunque, quindi $E$ è tutto il disco. Ogni circonferenza centrata in $\mathbf{0}$ è un'orbita, quindi il disco è invariante e $M$ è tutto il disco. Il teorema dice solo che le soluzioni restano vicine al disco, e lo sapevamo già.
2. $\varphi_t(\boldsymbol{\xi}) = (\xi_1 e^{-t}, \xi_2 e^{-2t}) \to \mathbf{0}$, quindi $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$.
3. $\dot V = 2 x_1 x_2 + 2 x_2 (-x_1 - x_2) = -2 x_2^2$, quindi $Z$ è l'asse $x_1$. Su un'orbita in $Z$, $x_2 = 0$ per ogni $t$, quindi $x_2' = -x_1 = 0$. L'unica orbita di questo tipo è $\{ \mathbf{0} \}$ e $\mathbf{0}$ è asintoticamente stabile.
:::

::: answer chk:lyap-gradient-hamiltonian
1. Il primo è il sistema gradiente di $V = x_1^2 + 2 x_2^2$. Il secondo non lo è, poiché $\partial f_1 / \partial x_2 = 1$ e $\partial f_2 / \partial x_1 = -1$. È il sistema hamiltoniano di $H = \frac12 (x_1^2 + x_2^2)$.
2. $H = \frac12 x_2^2 + \frac12 x_1^2 - \frac13 x_1^3$ dà $\partial H / \partial x_2 = x_2$ e $-\partial H / \partial x_1 = -x_1 + x_1^2$. Gli equilibri sono $\mathbf{0}$ e $(1, 0)$. In $\mathbf{0}$ la matrice hessiana è $I$, un minimo stretto, quindi $\mathbf{0}$ è stabile. In $(1, 0)$ la matrice hessiana è $\operatorname{diag}(-1, 1)$ e con $u = x_1 - 1$ la linearizzazione è $u' = x_2$, $x_2' = u$, con autovalori $\pm 1$, quindi $(1, 0)$ è instabile.
3. No. La linearizzazione è l'opposto della matrice hessiana, una matrice simmetrica, e i suoi autovalori sono reali.
:::

::: answer chk:lyap-instability
1. $\dot V = 2x \cdot x^3 = 2x^4 > 0$ per $x \ne 0$, e $V > 0$ vicino a $0$. Per il caso più semplice del @thm:lyap-chetaev, $0$ è instabile.
2. $\dot V = 2 x_1 \cdot x_1 - 2 x_2 \cdot (-x_2) = 2 (x_1^2 + x_2^2)$. Prendiamo $G = \{ \mathbf{x} \in B_1 : |x_1| > |x_2| \}$. Lì $V > 0$ e $\dot V > 0$, e sul suo bordo in $B_1$ si ha $|x_1| = |x_2|$ e $V = 0$.
3. Nel secondo e nel quarto quadrante $V = uv < 0$, quindi lì la condizione 2 non vale.
:::

## Esercizi

::: solution exr:lyap-scalar
1. $\dot V = -2x^4$, e $V$ è stretta su $\mathbb{R}$. Ogni insieme $V \le c$ è l'intervallo compatto $[-\sqrt c, \sqrt c]$, quindi per la @prop:lyap-sublevel ogni soluzione tende a $0$.
2. $\dot V = -2x^2 (1 - x^2)$, e $V$ è stretta su $(-1, 1)$. Per $c < 1$ l'intervallo $[-\sqrt c, \sqrt c]$ appartiene al bacino, quindi anche $(-1, 1)$ vi appartiene.
3. $\dot V = -2x \sin x$, e $V$ è stretta su $(-\pi, \pi)$, poiché $x \sin x > 0$ per $0 < |x| < \pi$. Gli intervalli $[-\sqrt c, \sqrt c]$ con $c < \pi^2$ mostrano che $(-\pi, \pi)$ appartiene al bacino.
:::

::: solution exr:lyap-vdot
1. $\dot V = 2 x_1 (-x_1 + x_2) + 2 x_2 (-x_1 - x_2) = -2 (x_1^2 + x_2^2)$. La funzione $V$ è stretta su $\mathbb{R}^2$ e l'origine è globalmente asintoticamente stabile.
2. $\dot V = 0$. L'origine è stabile per il @thm:lyap-stability ma non asintoticamente stabile, poiché ogni soluzione resta sulla propria circonferenza.
3. $\dot V = -2 x_1^4 + 2 x_1 x_2 - 2 x_1 x_2 - 2 x_2^4 = -2 (x_1^4 + x_2^4)$. La funzione $V$ è stretta su $\mathbb{R}^2$ e l'origine è globalmente asintoticamente stabile.
:::

::: solution exr:lyap-equation-practice
1. Con $P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$,
$$ A^{\mathsf T} P + PA = \begin{pmatrix} -2a & a - 3b \\ a - 3b & 2b - 4c \end{pmatrix} . $$
Uguagliandola a $-I$ si ottiene $a = \frac12$, $b = \frac16$ e $c = \frac13$.
2. $a = \frac12 > 0$ e $\det P = \frac16 - \frac{1}{36} = \frac{5}{36} > 0$, quindi $P$ è definita positiva per il @thm:positive-definite-tests.
3. $\dot V = 2 \mathbf{x}^{\mathsf T} P A \mathbf{x} = \mathbf{x}^{\mathsf T} (A^{\mathsf T} P + PA) \mathbf{x} = -\lVert \mathbf{x} \rVert^2$.
:::

::: solution exr:lyap-gradient-check
1. $\partial f_1 / \partial x_2 = -1 = \partial f_2 / \partial x_1$. Il campo è $-\nabla V$ con $V = x_1^2 + x_1 x_2 + x_2^2$.
2. $\partial f_1 / \partial x_2 = 1$ e $\partial f_2 / \partial x_1 = -1$.
3. $H = x_1 x_2$, poiché $\partial H / \partial x_2 = x_1$ e $-\partial H / \partial x_1 = -x_2$. L'origine è un punto di sella di $H$, non un estremo stretto, quindi la proposizione non si applica.
:::

::: solution exr:lyap-cubic-friction
1. $Z$ è l'asse $x_1$. Su un'orbita in $Z$, $x_2 = 0$ per ogni $t$, quindi $x_2' = -x_1 = 0$. Quindi solo $\{ \mathbf{0} \}$ appartiene a $Z$.
2. Ogni disco $V \le c$ è compatto e positivamente invariante per la @prop:lyap-sublevel. Il suo insieme $E$ è il segmento dell'asse $x_1$ che vi appartiene, e $M = \{ \mathbf{0} \}$ come nella parte 1. Per il @thm:lyap-lasalle ogni soluzione tende a $\mathbf{0}$.
3. $\dot V = 2 x_1^3 x_2 + 2 x_2 (-x_1^3 - x_2) = -2 x_2^2$. Su un'orbita in $\{ x_2 = 0 \}$, $x_2' = -x_1^3 = 0$, quindi $x_1 = 0$. Gli insiemi $V \le c$ sono compatti, e le parti 1 e 2 valgono anche qui.
:::

::: solution exr:lyap-basin-open
1. Poiché $\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$, esiste un $T$ tale che $\varphi_T(\boldsymbol{\xi}) \in B_\eta$. Il dominio del flusso è aperto e il flusso vi è continuo, quindi esiste una palla $B$ attorno a $\boldsymbol{\xi}$ con $\varphi_T(\boldsymbol{\zeta})$ definito e in $B_\eta$ per $\boldsymbol{\zeta} \in B$. Allora $\varphi_t(\boldsymbol{\zeta}) = \varphi_{t - T}(\varphi_T(\boldsymbol{\zeta})) \to \mathbf{p}$, quindi $B \subseteq \mathcal{A}(\mathbf{p})$.
2. Il cammino $t \mapsto \varphi_t(\boldsymbol{\xi})$, $0 \le t \le T$, collega $\boldsymbol{\xi}$ a un punto di $B_\eta$ dentro il bacino, poiché il bacino è invariante. La palla $B_\eta$ è connessa per archi. Quindi due punti qualsiasi del bacino sono collegati da un cammino contenuto nel bacino.
3. Gli equilibri sono $0$ e $\pm 1$. Dalla retta di fase, le soluzioni con $\xi > 0$ tendono a $1$, mentre le altre no. Quindi $\mathcal{A}(1) = (0, \infty)$.
:::

::: solution exr:lyap-exponential
1. Su $B_\rho$, $\dot V \le 0$. Una soluzione che lascia $\{ V \le c \}$ avrebbe un primo istante con $V > c$ dentro $B_\rho$, dove $V$ non cresce. È il ragionamento della @prop:lyap-sublevel.
2. $\dot V \le -\frac12 \lVert \mathbf{y} \rVert^2 \le -V / (2\nu)$. Quindi $\frac{d}{dt} \big( e^{t/(2\nu)} V \big) \le 0$ e la stima segue.
3. $\mu \lVert \mathbf{x}(t) - \mathbf{p} \rVert^2 \le V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) e^{-t/(2\nu)} \le \nu \lVert \boldsymbol{\xi} - \mathbf{p} \rVert^2 e^{-t/(2\nu)}$. Prendiamo le radici quadrate.
4. Gli autovalori di $P$ sono $\frac{17}{8} \pm \frac{\sqrt{17}}{8}$, quindi $\nu \approx 2.640$ e $1/(4\nu) \approx 0.095$. Gli autovalori di $A$ hanno parte reale $-\frac14$. La stima è corretta ma larga, poiché $Q = I$ non si adatta al decadimento di questo sistema.
:::

::: solution exr:lyap-pendulum-level
1. Con la dimostrazione del @cor:lyap-linearization con $\mathbf{p} = \mathbf{0}$, si ha $\dot V = -\lVert \mathbf{x} \rVert^2 + 2 \mathbf{x}^{\mathsf T} P \mathbf{g}$. La seconda componente di $P\mathbf{x}$ è $\frac12 x_1 + 2 x_2$, quindi $2 \mathbf{x}^{\mathsf T} P \mathbf{g} = (x_1 + 4 x_2)(x_1 - \sin x_1)$.
2. Vale $|x_1 + 4 x_2| \le 5 \lVert \mathbf{x} \rVert$ e $|x_1 - \sin x_1| \le \lVert \mathbf{x} \rVert^3 / 6$, quindi il secondo termine è al massimo $\frac56 \lVert \mathbf{x} \rVert^4$.
3. Quindi $\dot V < 0$ per $0 < \lVert \mathbf{x} \rVert^2 < \frac65$. Sull'ellisse $V \le c$ si ha $\lVert \mathbf{x} \rVert^2 \le c / 1.6096$, che è minore di $\frac65$ per $c < 1.9315$. L'ellisse è compatta e la @prop:lyap-sublevel la mette nel bacino di attrazione.
:::

::: solution exr:lyap-circle-outside
1. $\frac{d}{dt} r^2 = 2 x_2^2 (1 - r^2) \le 0$ finché $r^2 \ge 1$. La circonferenza goniometrica è invariante, quindi una soluzione esterna non può raggiungerla, per unicità. Quindi $r^2$ non cresce e resta sopra $1$.
2. $c = (r^2 - 1)^2 \ge 1$, e $V \le c$ significa $r^2 \le 1 + \sqrt c$, un disco chiuso. È compatto e positivamente invariante, poiché $\dot V \le 0$. $E$ è la circonferenza goniometrica insieme al segmento dell'asse $x_1$ nel disco. Sull'asse solo l'origine è un'orbita, quindi $M$ è la circonferenza insieme all'origine.
3. La distanza dalla soluzione a $M$ tende a $0$, e la soluzione resta a distanza almeno $1$ dall'origine. Quindi la sua distanza dalla circonferenza tende a $0$.
:::

::: solution exr:lyap-source
1. Gli autovalori di $-A$ hanno parti reali negative, quindi $(-A)^{\mathsf T} P + P(-A) = -I$ ha una soluzione definita positiva $P$. Questa è $A^{\mathsf T} P + PA = I$.
2. Con $\mathbf{f}(\mathbf{x}) = A\mathbf{y} + \mathbf{g}(\mathbf{x})$, $\dot V = \lVert \mathbf{y} \rVert^2 + 2 \mathbf{y}^{\mathsf T} P \mathbf{g} \ge \big( 1 - 2 \lVert P \rVert \omega(r) \big) \lVert \mathbf{y} \rVert^2$. Scegliamo $\rho$ con $\omega(\rho) < 1/(4 \lVert P \rVert)$.
3. $V(\mathbf{p}) = 0$, $V > 0$ altrove, e $\dot V > 0$ su $B_\rho$ tranne in $\mathbf{p}$. Prendiamo $G = B_\rho$ privata di $\mathbf{p}$. La condizione 3 vale, poiché l'unico punto di frontiera di $G$ in $B_\rho$ è $\mathbf{p}$.
4. $A = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$ ha autovalori $\frac12 (1 \pm i\sqrt3)$, quindi l'origine è instabile.
:::

::: solution exr:lyap-compute
1. $A = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$, con autovalori $\frac12 (-1 \pm i\sqrt3)$, e $P = \begin{pmatrix} 3/2 & -1/2 \\ -1/2 & 1 \end{pmatrix}$.
2. `LargestLevel` dà $c \approx 2.30$. L'ellisse ha area $\pi c / \sqrt{\det P} = \pi c / \sqrt{5/4} \approx 6.46$.
3. Circa il $37.5\%$ dei punti della griglia viene attratto, per un'area di circa $13.5$.
4. I punti attratti riempiono una regione tondeggiante attorno all'origine, circa il doppio dell'ellisse. Il suo bordo è una curva chiusa, l'orbita periodica dell'equazione di van der Pol percorsa all'indietro nel tempo. Il Capitolo 12 studia queste orbite.
:::

::: solution exr:lyap-lean
Per la regola della catena, $V' = 2 x x' + 2 y y' = -2x^2 - 2y^2$. In Lean, `HasDerivAt.pow` e `HasDerivAt.add` forniscono la derivata e `ring` ne verifica la forma. La funzione $V$ ha una derivata che non è positiva, quindi è antitona per `antitone_of_hasDerivAt_nonpos` ; `show` mette in vista la condizione sul segno e `nlinarith` la verifica. Il file è stato verificato con Mathlib.

```lean
theorem lyap_deriv (x y : ℝ → ℝ) (t : ℝ)
    (hx : HasDerivAt x (-x t) t) (hy : HasDerivAt y (-y t) t) :
    HasDerivAt (fun t => x t ^ 2 + y t ^ 2) (-2 * (x t ^ 2 + y t ^ 2)) t := by
  have h := (hx.pow 2).add (hy.pow 2)
  convert h using 1
  push_cast
  ring

theorem lyap_antitone (x y : ℝ → ℝ)
    (hx : ∀ t, HasDerivAt x (-x t) t) (hy : ∀ t, HasDerivAt y (-y t) t) :
    Antitone (fun t => x t ^ 2 + y t ^ 2) := by
  apply antitone_of_hasDerivAt_nonpos (fun t => lyap_deriv x y t (hx t) (hy t))
  intro t
  show -2 * (x t ^ 2 + y t ^ 2) ≤ 0
  nlinarith [sq_nonneg (x t), sq_nonneg (y t)]
```
:::

::: solution exr:lyap-basin-exact
1. $u' = -x_1' / x_1^2 = (x_1 - x_1^2 x_2) / x_1^2 = u - x_2$, e $x_2 = \xi_2 e^{-t}$. La funzione $C e^t + \frac12 \xi_2 e^{-t}$ risolve questa equazione lineare, e $u(0) = 1/\xi_1$ determina $C$.
2. Sia $\xi_1 \xi_2 < 2$. Allora $C = (2 - \xi_1 \xi_2) / (2 \xi_1) \ne 0$. Uno zero di $u$ richiede $e^{2t} = -\xi_2 / (2C) = \xi_1 \xi_2 / (\xi_1 \xi_2 - 2)$. Per $0 \le \xi_1 \xi_2 < 2$ il membro di destra non è positivo, e per $\xi_1 \xi_2 < 0$ appartiene a $(0, 1)$, il che dà $t < 0$. Quindi $u$ non ha zeri per $t \ge 0$, e $|u| \ge |C| e^t - \frac12 |\xi_2| \to \infty$. Quindi $x_1 = 1/u \to 0$. Per $\xi_1 = 0$, si ha $x_1 = 0$ per ogni $t$.
3. Ora $C$ e $\xi_1$ hanno segni opposti, e $\frac12 \xi_2$ ha il segno di $\xi_1$. Quindi $u$ ha uno zero dove $e^{2t} = -\xi_2 / (2C) = \xi_1 \xi_2 / (\xi_1 \xi_2 - 2)$, e $x_1 = 1/u$ lì tende a $\pm\infty$.
4. $C = 0$, quindi $x_1 = \xi_1 e^t$ e $x_2 = \xi_2 e^{-t}$, con $x_1 x_2 = 2$ per ogni $t$. Ogni ramo dell'iperbole è un'orbita, su cui $x_1 \to \pm\infty$.
5. I punti da 2 a 4 danno $\mathcal{A}(\mathbf{0}) = \{ x_1 x_2 < 2 \}$. Su $\Omega_{c^*}$, $x_1^2 + x_2^2 \le c^*$, quindi $|x_1 x_2| \le \frac12 c^* = 8/(3\sqrt3) \approx 1.54 < 2$.
:::

::: solution exr:lyap-sylvester
1. Con $P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$, si ha $L(P) = \begin{pmatrix} -2b & a - c \\ a - c & 2b \end{pmatrix}$. Questa è $0$ esattamente quando $b = 0$ e $a = c$. È uguale a $-I$ solo se $-2b = -1$ e $2b = -1$, il che è impossibile.
2. $A^{\mathsf T} \mathbf{u} \mathbf{w}^{\mathsf T} = \lambda \mathbf{u} \mathbf{w}^{\mathsf T}$, e $\mathbf{u} \mathbf{w}^{\mathsf T} A = \mathbf{u} (A^{\mathsf T} \mathbf{w})^{\mathsf T} = \mu \mathbf{u} \mathbf{w}^{\mathsf T}$.
3. $A^{\mathsf T}$ ha gli stessi autovalori di $A$. Se $\lambda + \mu = 0$, allora la matrice non nulla $\mathbf{u} \mathbf{w}^{\mathsf T}$ appartiene al nucleo di $L$, esteso alle matrici complesse. Parte reale e parte immaginaria sono matrici reali nel nucleo, e una di esse non è $0$.
4. Se $A$ è diagonalizzabile, lo è anche $A^{\mathsf T}$, con una base $\mathbf{u}_1, \dots, \mathbf{u}_n$ di autovettori. Le $n^2$ matrici $\mathbf{u}_i \mathbf{u}_j^{\mathsf T}$ formano una base delle matrici complesse $n \times n$, e per il punto 2 sono autovettori di $L$ con autovalori $\lambda_i + \lambda_j$. Quando nessuna somma è $0$, $L$ è invertibile sulle matrici complesse, e quindi su quelle reali.
:::

::: solution exr:lyap-cubic-blowup
1. $(x_1^2 + x_2^2)^2 = x_1^4 + x_2^4 + 2 x_1^2 x_2^2$, e $0 \le 2 x_1^2 x_2^2 \le x_1^4 + x_2^4$. Quindi $\frac12 V^2 \le x_1^4 + x_2^4 \le V^2$ e $\dot V = 2(x_1^4 + x_2^4)$ sta tra $V^2$ e $2V^2$.
2. $V > 0$ lungo la soluzione, e $\frac{d}{dt} \frac1V = -\dot V / V^2 \le -1$. Quindi $\frac{1}{V(t)} \le \frac{1}{v_0} - t$, che non è positivo per $t \ge 1/v_0$.
3. $\frac{d}{dt} \frac1V \ge -2$, quindi $\frac{1}{V(t)} \ge \frac{1}{v_0} - 2t$, e $V(t) \le v_0 / (1 - 2 v_0 t)$ è limitato su ogni intervallo $[0, t_1]$ con $t_1 < 1/(2v_0)$. Per il @thm:exu-blowup la soluzione esiste lì.
4. L'estremo destro $T$ dell'intervallo massimale appartiene a $[1/(2v_0), 1/v_0]$. Per il @thm:exu-blowup la soluzione lascia ogni insieme compatto per $t \to T$, e poiché $V$ cresce, $V \to \infty$.
:::

::: solution exr:lyap-krasovskii
1. $\mathbf{f}(\mathbf{x}) = \int_0^1 D\mathbf{f}(s\mathbf{x}) \mathbf{x} \, ds$ poiché $\mathbf{f}(\mathbf{0}) = \mathbf{0}$. Per ogni matrice $B$, $\mathbf{x}^{\mathsf T} B \mathbf{x} = \frac12 \mathbf{x}^{\mathsf T} (B + B^{\mathsf T}) \mathbf{x}$, e l'ipotesi dà $\mathbf{x}^{\mathsf T} D\mathbf{f}(s\mathbf{x}) \mathbf{x} \le -\frac12 \lVert \mathbf{x} \rVert^2$. Per la disuguaglianza di Cauchy e Schwarz, $\lVert \mathbf{x} \rVert \lVert \mathbf{f}(\mathbf{x}) \rVert \ge \frac12 \lVert \mathbf{x} \rVert^2$.
2. $\nabla V = 2 D\mathbf{f}^{\mathsf T} \mathbf{f}$, quindi $\dot V = 2 \mathbf{f}^{\mathsf T} D\mathbf{f} \, \mathbf{f} = \mathbf{f}^{\mathsf T} (D\mathbf{f} + D\mathbf{f}^{\mathsf T}) \mathbf{f} \le -\lVert \mathbf{f} \rVert^2$.
3. Per il punto 1, $V(\mathbf{x}) \ge \frac14 \lVert \mathbf{x} \rVert^2$, quindi $V$ è positiva tranne in $\mathbf{0}$, e $\{ V \le c \}$ è chiuso e contenuto nella palla di raggio $2\sqrt c$. Per il punto 2, $\dot V < 0$ tranne in $\mathbf{0}$. Quindi ogni $\Omega_c$ è contenuto nel bacino di attrazione, e la loro unione è $\mathbb{R}^n$.
4. $D\mathbf{f} + D\mathbf{f}^{\mathsf T} + I = \begin{pmatrix} -3 - 6 x_1^2 & 2 \\ 2 & -3 - 6 x_2^2 \end{pmatrix}$ ha traccia negativa e determinante $(3 + 6x_1^2)(3 + 6x_2^2) - 4 \ge 5$, quindi è definita negativa.
:::

::: solution exr:lyap-lyapunov-paper
1. Ljapunov studia un dato moto di un sistema meccanico e i moti perturbati che partono lì vicino. Le variabili $x_1, \dots, x_n$ sono le deviazioni di un moto perturbato rispetto a quello dato, quindi il moto dato è $\mathbf{x} = \mathbf{0}$, il nostro $\mathbf{p}$. Il moto è stabile se per ogni limite dato alle deviazioni si possono limitare le deviazioni iniziali in modo da restare entro quel limite in tutti i tempi successivi, il che è la @def:lyap-stable.
2. Le sue funzioni $V$ sono definite, il che è la condizione 1 della @def:lyap-function. Il teorema di stabilità richiede che la derivata lungo le equazioni del moto perturbato abbia segno opposto o si annulli, il che è la condizione 2. Per la stabilità asintotica richiede che la derivata sia definita di segno opposto, come per una funzione di Ljapunov stretta. Ammette equazioni con coefficienti dipendenti dal tempo, quindi richiede anche limiti su $V$ che valgono per tutti i tempi.
3. Il suo teorema richiede una $V$ la cui derivata sia definita e che assuma valori del segno della derivata in punti arbitrariamente vicini a $\mathbf{0}$. Questo è il caso più semplice dopo il @thm:lyap-chetaev, con $G$ l'insieme in cui $V$ ha questo segno.
4. Prendiamo un sistema lineare a coefficienti costanti le cui radici caratteristiche hanno parti reali negative. Ljapunov mostra che per ogni forma quadratica data $W$ esiste una forma quadratica $V$ con derivata $W$, e che $V$ è definita quando lo è $W$. Con $W = -\mathbf{x}^{\mathsf T} Q \mathbf{x}$ e $V = \mathbf{x}^{\mathsf T} P \mathbf{x}$ questo è il passo da 1 a 2 nel @thm:lyap-equation.
:::

::: solution exr:lyap-lasalle-paper
1. Nella nostra notazione: $V$ è di classe $C^1$, una soluzione $\varphi_t(\boldsymbol{\xi})$ è limitata per $t \ge 0$, e lungo questa $V$ non cresce, perché $\dot V \le 0$ in una regione che la contiene. La conclusione è che la soluzione tende al più grande insieme invariante in $\{ \dot V = 0 \}$.
2. $\Omega$ è chiuso e contenuto in $K$, quindi è compatto. Sia $\mathbf{q} = \lim \varphi_{s_k}(\boldsymbol{\xi})$ un punto di $\Omega$, e sia $t \ge 0$ in $J(\mathbf{q})$. Per la @prop:dep-flow-continuous e il @thm:exu-flow, $\varphi_t(\mathbf{q}) = \lim \varphi_{t + s_k}(\boldsymbol{\xi}) \in \Omega$. Quindi la soluzione per $\mathbf{q}$ resta in $K$, esiste per ogni $t \ge 0$ per il @thm:exu-blowup, e $\Omega$ è positivamente invariante. Poiché $\dot V \le 0$ su $\Omega \subseteq K$, si applica il @thm:lyap-lasalle. Il suo insieme $M$ è contenuto nel più grande sottoinsieme invariante di $\{ \mathbf{x} \in K : \dot V(\mathbf{x}) = 0 \}$, quindi la soluzione tende a questo insieme.
3. Prendiamo una regione limitata $\{ V < \ell \}$ in cui $\dot V \le 0$, attorno a un equilibrio in cui $V$ ha il suo minimo. Le soluzioni che partono da qui vi restano, quindi sono limitate, e se il più grande insieme invariante in $\{ \dot V = 0 \}$ è l'equilibrio, vi tendono. Quindi la regione sta nel bacino di attrazione. Questa è la @prop:lyap-sublevel senza il segno stretto di $\dot V$.
4. $\dot E = x_2 (-x_1 + x_1^3 - x_2) + (x_1 - x_1^3) x_2 = -x_2^2 \le 0$. Per $c < \frac14$ sia $\Omega = \{ |x_1| < 1, E \le c \}$. Dove $|x_1| = 1$ si ha $E \ge \frac14$, quindi $\Omega$ è chiusa e limitata, e una soluzione in $\Omega$ non può raggiungere le rette $|x_1| = 1$. Su un'orbita in $\{ x_2 = 0 \}$ dentro $\Omega$ si ha $x_2' = -x_1 + x_1^3 = 0$, quindi $x_1 = 0$. Quindi $M = \{ \mathbf{0} \}$, e ogni soluzione che parte da $\Omega$ tende a $\mathbf{0}$. Ogni punto con $|x_1| < 1$ e $E < \frac14$ appartiene a un insieme di questo tipo.
:::
