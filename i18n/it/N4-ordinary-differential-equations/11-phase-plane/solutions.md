---
title: Soluzioni
source: content/N4-ordinary-differential-equations/11-phase-plane/solutions.md
source_hash: "98085492"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:phpl-portraits
1. Gli equilibri soddisfano $y = 0$ e $x(x - 1) = 0$, quindi sono $(0, 0)$ e $(1, 0)$. La matrice jacobiana è $\begin{pmatrix} 0 & 1 \\ -1 + 2x & 0 \end{pmatrix}$. In $(1, 0)$ gli autovalori sono $\pm 1$, un punto di sella. In $(0, 0)$ sono $\pm i$. Il sistema è conservativo con $V = \frac12 x^2 - \frac13 x^3$ e $V''(0) = 1 > 0$, quindi $(0, 0)$ è un centro per il @cor:phpl-minimum.
2. No. Se la soluzione passa per il punto $\mathbf{p}$ in due istanti diversi, è periodica e dopo il secondo passo ripete l'arco percorso dopo il primo. Quindi vicino a $\mathbf{p}$ l'orbita è un solo arco con tangente $\mathbf{f}(\mathbf{p})$, non due archi che si intersecano. Una figura a otto è possibile solo attraverso un equilibrio e allora è formata da tre orbite, come nella @fig:phpl-potential.
3. $\mathbf{f}(\frac12, 1) = (1, \frac12 - \frac18 - \frac14) = (1, \frac18)$, verso destra e leggermente verso l'alto.
:::

::: answer chk:phpl-nullclines
1. La nullclina di $x'$ è la parabola $y = x^2$ e quella di $y'$ è la retta $x = 2$. Si incontrano in $(2, 4)$, l'unico equilibrio.
2. Sopra entrambe le rette $x + 2y > 3$ e $x + y > 2$, quindi $x' < 0$ e $y' < 0$: il campo punta verso il basso e a sinistra.
3. $\mathbf{f}(2, 5) = \mathbf{0}$. Se $\mathbf{x}(t) \to \mathbf{p}$, allora $\mathbf{x}' = \mathbf{f}(\mathbf{x}) \to \mathbf{f}(\mathbf{p})$, e una derivata con limite non nullo renderebbe $\mathbf{x}$ illimitata.
:::

::: answer chk:phpl-conservative
1. $V'(x) = x - x^3$, quindi $V(x) = \frac12 x^2 - \frac14 x^4$. Gli equilibri sono $(0, 0)$ e $(\pm 1, 0)$. Poiché $V''(x) = 1 - 3x^2$, il punto $(0, 0)$ è un centro per il @cor:phpl-minimum, e $(\pm 1, 0)$ sono punti di sella con autovalori $\pm\sqrt2$ per il @thm:phpl-energy.
2. Tutte le orbite vicine a un fuoco stabile vi convergono, ed $E$ è costante lungo ciascuna, quindi $E$ sarebbe uguale a $E(\mathbf{p})$ su un intorno intero di $\mathbf{p}$. Allora $\partial E / \partial y = y$ si annullerebbe su un insieme aperto, il che è falso. La simmetria del @thm:phpl-energy dà una seconda ragione: trasformerebbe il fuoco stabile in uno instabile.
3. $V(x) = 2x^2 + \frac14 x^4$ ha $V''(0) = 4$, quindi le piccole oscillazioni hanno periodo $2\pi / \sqrt4 = \pi$.
:::

::: answer chk:phpl-lotka-volterra
1. Qui $a = 3$, $b = 1$, $c = 2$ e $d = \frac12$, quindi $\mathbf{p} = (c/d, a/b) = (4, 3)$. La media di $y$ lungo ogni ciclo è $3$.
2. In un massimo $x' = 0$, quindi $y = a/b$. Lungo il ciclo $x$ cresce mentre $y < a/b$ e decresce mentre $y > a/b$, quindi il massimo è il punto del ciclo sulla retta $y = a/b$ a destra di $\mathbf{p}$.
3. $H(x, y) = \varphi(x) + \psi(y)$ con $\varphi(x) = d x - c \log x \ge \varphi(c/d)$ e $\psi(y) = b y - a \log y \to \infty$ per $y \to 0$. Se $y(t) \to 0$, allora $H(x(t), y(t)) \to \infty$, ma $H$ è costante lungo la soluzione.
:::

::: answer chk:phpl-index
1. $\mathbf{f}(\gamma(s)) = (\cos 2\pi s, -\sin 2\pi s)$ ha angolo continuo $-2\pi s$, quindi l'indice è $-1$.
2. $0$. Se l'indice non fosse $0$, il @cor:phpl-index-disc darebbe uno zero di $\mathbf{f}$ in $D$.
3. In nessun punto di $\gamma$ i campi $\mathbf{f}$ e $\mathbf{g}$ puntano in direzioni opposte, perché allora $\mathbf{f} \cdot \mathbf{g} < 0$. Quindi si applica la parte 2 del @thm:phpl-index-homotopy.
:::

::: answer chk:phpl-equilibrium-index
1. $\det \begin{pmatrix} 2 & 1 \\ 1 & -3 \end{pmatrix} = -7 < 0$, quindi l'indice è $-1$ per la @prop:phpl-index-types.
2. No. Per il @thm:phpl-orbit-encloses un'orbita chiusa circonda equilibri i cui indici hanno somma $1$, ma qui le somme possibili degli indici sono $0$, $-1$ o $-2$.
3. Ciascuno ha indice $\pm 1$. Con $n_+$ di indice $+1$ e $n_-$ di indice $-1$, si ha $n_+ + n_- = 3$ e $n_+ - n_- = 1$, quindi esattamente uno è un punto di sella.
:::

::: answer chk:phpl-dulac
1. No. La divergenza è $3x^2 + 3y^2$, che è $\ge 0$ e si annulla solo in $\mathbf{0}$, quindi $B = 1$ è una funzione di Dulac sul piano e il @thm:phpl-dulac si applica.
2. $x' = y$, $y' = x$ è $-\nabla V$ con $V(x, y) = -x y$. Il sistema $x' = y$, $y' = -x$ non è un sistema gradiente: da $-V_x = y$ e $-V_y = -x$ otterremmo $V_{xy} = -1$ e $V_{yx} = 1$. Ha inoltre orbite chiuse, che un sistema gradiente non può avere.
3. Con $e = 0$, l'@ex:phpl-dulac-lv dà $\operatorname{div}(B\mathbf{f}) = 0$ ovunque. Quindi $B$ non è una funzione di Dulac, poiché la divergenza si annulla su insiemi aperti.
:::

## Esercizi

::: solution exr:phpl-nullclines-three
1. La nullclina di $x'$ è la retta $y = x$ e quella di $y'$ è la coppia di rette $x = \pm 1$. Gli equilibri sono $(1, 1)$ e $(-1, -1)$. Sotto la retta $y = x$ il campo ha $x' > 0$, sopra $x' < 0$. Nella striscia $|x| < 1$ si ha $y' > 0$, all'esterno $y' < 0$. Le tre bande verticali e la retta $y = x$ determinano sei regioni, con tutte e quattro le combinazioni di segni.
2. Le nullcline sono $y = 0$ e $y = -x$, che si incontrano solo nell'equilibrio $\mathbf{0}$. Nelle quattro regioni i segni di $(x', y')$ sono: $(+, -)$ per $y > 0$, $y > -x$; $(+, +)$ per $y > 0$, $y < -x$; $(-, +)$ per $y < 0$, $y < -x$; e $(-, -)$ per $y < 0$, $y > -x$.
3. $x' = 0$ sull'asse $x = 0$ e sulla retta $x + y = 1$, e $y' = 0$ sull'asse $y = 0$ e sulla retta $x = \frac12$. Gli equilibri sono $(0, 0)$, $(1, 0)$ e $(\frac12, \frac12)$. Nel quadrante aperto $x' > 0$ sotto la retta $x + y = 1$ e $x' < 0$ sopra, e $y' > 0$ per $x > \frac12$ e $y' < 0$ per $x < \frac12$.
:::

::: solution exr:phpl-pendulum-energy
1. $\frac{d}{dt}\big( \frac12 y^2 - \cos x \big) = y y' + x' \sin x = -y \sin x + y \sin x = 0$.
2. $E = \frac12 - 1 = -\frac12$. Nel punto di inversione $y = 0$, quindi $\cos a = \frac12$ e $a = \frac{\pi}{3}$.
3. Supera il punto più alto quando arriva a $x = \pi$ con $y \ne 0$, cioè quando $E > E(\pi, 0) = 1$, quindi quando $\frac12 y(0)^2 - 1 > 1$, ovvero $|y(0)| > 2$. Le separatrici stanno sul livello $E = 1$, come nella @fig:phpl-opening.
:::

::: solution exr:phpl-saddle-index
1. $\mathbf{f}(\gamma(s)) = (\cos 2\pi s, -\sin 2\pi s) = (\cos(-2\pi s), \sin(-2\pi s))$. L'angolo $-2\pi s$ è continuo e varia di $-2\pi$, quindi l'indice è $-1$.
2. $\mathbf{f}(\gamma(s)) = (\sin 2\pi s, \cos 2\pi s) = (\cos(\frac{\pi}{2} - 2\pi s), \sin(\frac{\pi}{2} - 2\pi s))$. L'angolo varia di $-2\pi$, quindi l'indice è $-1$.
3. Le matrici jacobiane $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ e $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ hanno entrambe determinante $-1$, e la @prop:phpl-index-types dà $-1$.
:::

::: solution exr:phpl-duffing-hand
1. $V'(x) = x^3 - x$, quindi $V(x) = \frac14 x^4 - \frac12 x^2$, una doppia buca con $V(\pm 1) = -\frac14$ e una gobba $V(0) = 0$. Gli equilibri sono $(0, 0)$, un punto di sella poiché $V''(0) = -1$, e $(\pm 1, 0)$, centri poiché $V''(\pm 1) = 2$.
2. L'energia è $E = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$. Il livello $E = 0$ è la figura a otto $y^2 = x^2 - \frac12 x^4$. È formato dal punto di sella e di due orbite che lasciano il punto di sella e vi ritornano, una con $x > 0$ e una con $x < 0$, e incontra l'asse $x$ in $0$ e $\pm\sqrt2$.
3. Per $-\frac14 < E < 0$ l'insieme di livello ha due curve chiuse, una attorno a ciascun centro: la pallina oscilla in una buca. Per $E > 0$ è una curva chiusa attorno a tutti e tre gli equilibri: la pallina scavalca la gobba da una buca all'altra e ritorna. Il livello $E = -\frac14$ è formato dai due centri.
4. Il programma mostra lo stesso quadro. Con lo smorzamento le orbite chiuse si aprono in spirali che terminano nei fuochi $(\pm 1, 0)$, e la figura a otto si spezza nelle quattro separatrici della @fig:phpl-duffing.
:::

::: solution exr:phpl-lv-averages
1. Qui $a = 4$, $b = 2$, $c = 3$, $d = 1$, quindi $\mathbf{p} = (3, 2)$ e $H(x, y) = x - 3 \log x + 2 y - 4 \log y$.
2. Per il @thm:phpl-lotka-volterra le medie sono $c/d = 3$ e $a/b = 2$ per ogni ciclo, poiché la dimostrazione usa solo il fatto che $\log x$ e $\log y$ tornano ai loro valori dopo un periodo.
3. La matrice jacobiana in $\mathbf{p}$ è $\begin{pmatrix} 4 - 2y & -2x \\ y & x - 3 \end{pmatrix} = \begin{pmatrix} 0 & -6 \\ 2 & 0 \end{pmatrix}$, con autovalori $\pm i\sqrt{12}$. I cicli piccoli hanno periodi vicini a $2\pi / \sqrt{12} = 1.8138$. Il ciclo per $(4, 2)$ ha periodo $1.8259$, calcolato con Runge-Kutta.
4. $\frac1T \int_0^T \frac{x'}{x} \, dt = \frac{\log x(T) - \log x(0)}{T} = 0$, e $\frac{x'}{x} = 4 - 2y$. Quindi $4 - 2 \cdot \frac1T \int_0^T y \, dt = 0$, e la media di $y$ è $2$.
:::

::: solution exr:phpl-dulac-find
1. $\operatorname{div} \mathbf{f} = \frac{\partial y}{\partial x} + \frac{\partial}{\partial y}(-x - y + x^2 + y^2) = -1 + 2y$. Cambia segno sulla retta $y = \frac12$, quindi $B = 1$ non è una funzione di Dulac sul piano.
2. $\operatorname{div}(e^{kx} \mathbf{f}) = k e^{kx} y + e^{kx}(-1 + 2y) = e^{kx}\big( (k + 2) y - 1 \big)$. Per $k = -2$ si ha $-e^{-2x} < 0$ ovunque.
3. Quindi $B = e^{-2x}$ è una funzione di Dulac sul piano e non esiste orbita chiusa per il @thm:phpl-dulac. Gli equilibri sono $(0, 0)$ e $(1, 0)$. La matrice jacobiana $\begin{pmatrix} 0 & 1 \\ -1 + 2x & -1 + 2y \end{pmatrix}$ ha traccia $-1$ e determinante $1$ in $(0, 0)$, con autovalori $\frac{-1 \pm i\sqrt3}{2}$, un fuoco stabile. In $(1, 0)$ il determinante è $-1$, un punto di sella.
:::

::: solution exr:phpl-small-period
1. Con $e = \frac12 \omega^2 a^2$, l'@eq:phpl-period dà $T = 2 \int_{-a}^a \frac{dx}{\omega \sqrt{a^2 - x^2}} = \frac{2}{\omega} \big[ \arcsin \frac{x}{a} \big]_{-a}^{a} = \frac{2\pi}{\omega}$.
2. Con $e = \frac14 a^4$, $2(e - V) = \frac12 (a^4 - x^4)$ e $x = a u$ dà $T = 2 \int_{-a}^a \frac{\sqrt2 \, dx}{\sqrt{a^4 - x^4}} = \frac{2\sqrt2}{a} \int_{-1}^1 \frac{du}{\sqrt{1 - u^4}} = \frac{4\sqrt2}{a} \int_0^1 \frac{du}{\sqrt{1 - u^4}}$. L'integrale vale $1.3110$, quindi $T = 7.4163 / a$. Il periodo delle piccole oscillazioni tende a $\infty$.
3. Poniamo $V(0) = 0$. Allora $2V(x) = x^2 q(x)$ con $q(x) = 2 \int_0^1 (1 - s) V''(s x) \, ds$, che è di classe $C^1$ con $q(0) = \omega^2$. Quindi $w(x) = x \sqrt{q(x)}$ è di classe $C^1$ vicino a $0$, con $w'(0) = \omega$ e $w^2 = 2V$. L'orbita di energia $e$ oscilli tra $a_- < 0 < a_+$. La sostituzione $w(x) = \sqrt{2e} \sin\varphi$ dà $dx = \sqrt{2e} \cos\varphi \, d\varphi / w'(x)$ e $\sqrt{2e - w^2} = \sqrt{2e} \cos\varphi$, quindi
$$ T = 2 \int_{-\pi/2}^{\pi/2} \frac{d\varphi}{w'(x(\varphi))} . $$
Per $a \to 0$ si ha $e \to 0$ e $x(\varphi) \to 0$ uniformemente, quindi $T \to 2\pi / w'(0) = 2\pi / \omega$. Nella parte 2 si ha $V''(0) = 0$, quindi l'ipotesi non è soddisfatta, e il limite $\infty$ è proprio ciò che $2\pi/\omega$ suggerisce per $\omega = 0$.
:::

::: solution exr:phpl-index-higher
1. Sulla circonferenza goniometrica $\bar z^2 = e^{-2 i \varphi}$, il cui angolo $-2\varphi$ varia di $-4\pi$. L'indice è $-2$.
2. $z^n = e^{i n \varphi}$ ha indice $n$, e $\bar z^n$ ha indice $-n$. Quindi ogni numero intero è l'indice di un equilibrio.
3. $\mathbf{f}(\cos\varphi, \sin\varphi) = (\cos^2\varphi, -\sin\varphi)$ ha prima componente $\ge 0$, ed è $(0, \mp 1)$ solo per $\varphi = \pm\frac{\pi}{2}$. Quindi il suo angolo resta in $[-\frac{\pi}{2}, \frac{\pi}{2}]$ e la sua variazione è $0$. L'indice è $0$. Intorno a $\mathbf{0}$ il campo punta verso destra ovunque, tranne che sull'asse $y$, e verso l'asse $x$. A sinistra le orbite entrano come in un nodo, a destra escono come in un punto di sella: il punto è una sella-nodo.
4. Per $n \ge 2$ e nella parte 3, $\det D\mathbf{f}(\mathbf{0}) = 0$, quindi la @prop:phpl-index-types non si applica. Per $n = 1$ i determinanti sono $1$ e $-1$, e gli indici sono d'accordo con la proposizione.
:::

::: solution exr:phpl-lienard
1. $\operatorname{div} \mathbf{f} = -g(x) < 0$, quindi $B = 1$ è una funzione di Dulac nel piano, e il @thm:phpl-dulac esclude orbite chiuse.
2. L'unico equilibrio è $\mathbf{0}$, quindi per il @thm:phpl-orbit-encloses un'orbita chiusa lo circonderebbe. La divergenza è $1 - 3y^2$, che è positiva nella striscia $|y| < 1/\sqrt3$. La striscia è convessa, quindi l'interno di ogni curva chiusa semplice contenuta in essa appartiene alla striscia, e il @thm:phpl-dulac con $B = 1$ mostra che nessuna orbita chiusa sta nella striscia.
3. Deriviamo l'equazione di Rayleigh. Poiché $\big( (1 - x'^2) x' \big)' = (1 - 3x'^2) x''$, la funzione $v = x'$ soddisfa $v'' - (1 - 3v^2) v' + v = 0$. Con $u = \sqrt3 \, v$ si ottiene $u'' - (1 - u^2) u' + u = 0$, l'equazione di van der Pol con $\mu = 1$.
:::

::: solution exr:phpl-compute
1. Per il pendolo smorzato gli equilibri sono $(k\pi, 0)$. La matrice jacobiana è $\begin{pmatrix} 0 & 1 \\ -\cos x & -\frac12 \end{pmatrix}$. In $(2k\pi, 0)$ gli autovalori sono $-\frac14 \pm 0.9682 i$, fuochi stabili. In $((2k + 1)\pi, 0)$ sono $0.7808$ e $-1.2808$, punti di sella, con autovettori $(1, 0.7808)$ e $(1, -1.2808)$.
2. Le nullcline sono $y = 0$ per $x'$ e $y = -2 \sin x$ per $y'$. Le separatrici instabili della sella $(\pi, 0)$ terminano nei fuochi $(0, 0)$ e $(2\pi, 0)$: l'energia $\frac12 y^2 - \cos x$ vale $1$ sulla sella e decresce, quindi non possono raggiungere la sella successiva. Le separatrici stabili entrano dall'alto a sinistra e dal basso a destra. Ogni orbita termina nel fuoco della fascia compresa tra due separatrici stabili vicine delle selle.
3. `Index` vale $1$ per una circonferenza di raggio $0.5$ attorno a ogni fuoco e $-1$ attorno a ogni sella.
4. La separatrice stabile di $(\pi, 0)$ che entra dall'alto a sinistra attraversa l'asse $y$ in $y = 3.0885$. Sotto di essa le orbite per $(0, y_0)$ vanno a spirale verso $(0, 0)$, sopra superano $x = \pi$ e vanno a spirale verso $(2\pi, 0)$. Quindi il pendolo compie un giro completo quando $y_0 > 3.0885$, contro $y_0 > 2$ senza attrito.
:::

::: solution exr:phpl-lean
Scriviamo $H(t) = \frac12 y(t)^2 - \cos x(t)$. La regola delle potenze dà la derivata $2 y(t) \cdot (-\sin x(t)) / 2$ del primo termine, e la regola della catena dà la derivata $-\sin x(t) \cdot y(t)$ di $\cos x(t)$. La differenza è $0$, come verificano `simp` e `ring`. Una funzione su $\mathbb{R}$ con derivata $0$ ovunque è costante, `is_const_of_deriv_eq_zero`. Il file è stato verificato con Mathlib.

```lean
open Real

theorem pendulum_energy_deriv (x y : ℝ → ℝ) (t : ℝ)
    (hx : HasDerivAt x (y t) t) (hy : HasDerivAt y (-Real.sin (x t)) t) :
    HasDerivAt (fun s => y s ^ 2 / 2 - Real.cos (x s)) 0 t := by
  have h := ((hy.pow 2).div_const 2).sub hx.cos
  convert h using 1
  simp
  ring

theorem pendulum_energy_const (x y : ℝ → ℝ)
    (hx : ∀ t, HasDerivAt x (y t) t) (hy : ∀ t, HasDerivAt y (-Real.sin (x t)) t) (t : ℝ) :
    y t ^ 2 / 2 - Real.cos (x t) = y 0 ^ 2 / 2 - Real.cos (x 0) := by
  have h : ∀ s, HasDerivAt (fun s => y s ^ 2 / 2 - Real.cos (x s)) 0 s :=
    fun s => pendulum_energy_deriv x y s (hx s) (hy s)
  exact is_const_of_deriv_eq_zero (fun s => (h s).differentiableAt) (fun s => (h s).deriv) t 0
```
:::

::: solution exr:phpl-lv-logistic
1. In $Q$, $y' = 0$ richiede $x = c/d$, e allora $x' = 0$ richiede $a - e c/d - b y = 0$. Quindi $\mathbf{p} = (x^*, y^*)$ con $x^* = c/d$ e $y^* = \frac{a d - c e}{b d} > 0$.
2. Poiché $a = e x^* + b y^*$ e $c = d x^*$, il sistema è $x' = x\big( -e(x - x^*) - b(y - y^*) \big)$, $y' = d \, y (x - x^*)$. Quindi
$$ \frac{d}{dt} H = d \Big( 1 - \frac{x^*}{x} \Big) x' + b \Big( 1 - \frac{y^*}{y} \Big) y' = -d e (x - x^*)^2 - d b (x - x^*)(y - y^*) + b d (y - y^*)(x - x^*) , $$
che vale $-d e (x - x^*)^2$.
3. $H$ è una somma di una funzione di $x$ e una funzione di $y$, e ciascuna tende a $\infty$ in $0$ e all'infinito. Quindi l'insieme $K = \{ H \le H(x(0), y(0)) \}$ è un sottoinsieme compatto di $Q$. Per il punto 2, $H$ non cresce, quindi la soluzione resta in $K$ per $t \ge 0$, e il @thm:exu-blowup mostra che esiste per ogni $t \ge 0$.
4. Lungo un'orbita chiusa di periodo $T$, $0 = H(T) - H(0) = -d e \int_0^T (x - x^*)^2 \, dt$, quindi $x \equiv x^*$. Allora $x' = 0$ dà $y \equiv y^*$, e l'orbita è l'equilibrio, non un'orbita chiusa.
:::

::: solution exr:phpl-fta
1. Su $|z| = R$ con $R > 1$, $|p(z) - z^n| \le \sum_{k < n} |a_k| R^k \le R^{n-1} \sum_{k < n} |a_k| < R^n = |z^n|$.
2. Per la parte 1 i campi $p$ e $z^n$ non puntano mai in direzioni opposte sulla circonferenza, quindi hanno lo stesso indice per la parte 2 del @thm:phpl-index-homotopy. L'indice di $z^n$ è $n$, poiché $(R e^{i\varphi})^n$ ha angolo $n\varphi$.
3. L'indice $n$ non è $0$, quindi $p$ ha uno zero nel disco di raggio $R$ per il @cor:phpl-index-disc.
4. Gli zeri sono $\pm i$. Come applicazione del piano, $z \mapsto p(z)$ ha in $z_0$ matrice jacobiana data dalla moltiplicazione per $p'(z_0)$, con determinante $|p'(z_0)|^2 = |2 z_0|^2 = 4 > 0$. Quindi entrambi gli zeri hanno indice $+1$ e la loro somma $2$ è l'indice $n = 2$ della circonferenza grande.
:::

::: solution exr:phpl-orbit-count
1. Sia $T$ il periodo di $\Gamma$ e poniamo $\gamma(s) = \mathbf{x}(-sT)$. Allora $\gamma$ è percorsa in senso antiorario e $\mathbf{f}(\gamma(s)) = \mathbf{x}'(-sT) = -\gamma'(s)/T$. Moltiplicare una curva per $-1$ non ne cambia il numero di avvolgimento, quindi $I_{\mathbf{f}}(\gamma)$ è il numero di avvolgimento di $\gamma'$, che vale $1$ per il @lem:phpl-hopf.
2. Per il @thm:phpl-orbit-encloses gli indici all'interno hanno somma $1$, e ciascuno vale $\pm 1$ per la @prop:phpl-index-types. Quindi $n_+ - n_- = 1$ e $n_+ + n_- = 2 n_- + 1$ è dispari.
3. I centri $(\pm 1, 0)$ hanno indice $+1$ e il punto di sella $(0, 0)$ indice $-1$. Un'orbita chiusa circonda esattamente un centro e nient'altro, oppure tutti e tre gli equilibri. Sono le orbite con $E < 0$ e con $E > 0$ dell'@exr:phpl-duffing-hand.
4. Gli equilibri sono $(\pm 1, 0)$. In $(1, 0)$ la matrice jacobiana è $\operatorname{diag}(2, -2)$, una sella di indice $-1$. In $(-1, 0)$ è $\operatorname{diag}(-2, -2)$, un nodo di indice $+1$. Quindi un'orbita chiusa dovrebbe circondare $(-1, 0)$ e non $(1, 0)$. Ma sulla retta $x = -1$ il campo è $(0, -2y)$, dunque la retta è formata da orbite, e un'orbita chiusa attorno a $(-1, 0)$ dovrebbe intersecarla. Quindi non esiste alcuna orbita chiusa. Direttamente: $x$ soddisfa da sola l'equazione $x' = x^2 - 1$, quindi è monotona e non può essere periodica se non è costante.
:::

::: solution exr:phpl-dulac-annulus
1. Sia $\Gamma \subset D$ un'orbita chiusa. Il disco chiuso $\lVert \mathbf{x} - \mathbf{c} \rVert \le r_1$ è connesso e non incontra $\Gamma$, quindi sta tutto dentro $\Gamma$ o tutto fuori da essa. L'insieme $\lVert \mathbf{x} - \mathbf{c} \rVert \ge r_2$ è connesso, non limitato e non incontra $\Gamma$, quindi sta fuori. Se anche il disco stesse fuori, l'interno di $\Gamma$ starebbe in $D$ e la dimostrazione del @thm:phpl-dulac sull'interno di $\Gamma$ porterebbe a una contraddizione. Quindi il disco sta dentro $\Gamma$.
2. Siano $\Gamma_1 \ne \Gamma_2$ orbite chiuse in $D$. Sono disgiunte e, per la parte 1, entrambe avvolgono il buco, quindi delimitano un anello $A \subset D$. Il teorema di Green su $A$ dà
$$ \iint_A \operatorname{div}(B\mathbf{f}) \, dx \, dy = \pm \oint_{\Gamma_1} B (f \, dy - g \, dx) \pm \oint_{\Gamma_2} B (f \, dy - g \, dx) . $$
Lungo un'orbita vale $dx = f \, dt$ e $dy = g \, dt$, quindi $f \, dy - g \, dx = 0$ e il membro di destra è $0$. La funzione integranda a sinistra è continua, ha segno costante e non è identicamente nullo sull'insieme aperto $A$, quindi il membro di sinistra non è $0$: una contraddizione.
3. Un'orbita chiusa con $r > 1/\sqrt2$ è compatta, quindi sta in un anello $1/\sqrt2 < r < r_2$. Lì $\operatorname{div} \mathbf{f} = 2 - 4r^2 < 0$, dunque $B = 1$ è una funzione di Dulac e per la parte 2 l'anello ha al massimo un'orbita chiusa. La circonferenza goniometrica è una di queste.
:::

::: solution exr:phpl-hopf
1. Fuori dalla diagonale e da $(0, 1)$, $F$ è continua, poiché $\gamma$ è iniettiva su $[0, 1)$ e quindi $\gamma(t) \ne \gamma(s)$. Vicino a un punto $(s_0, s_0)$, $\gamma(t) - \gamma(s) = \int_s^t \gamma'(u) \, du = (t - s)\big( \gamma'(s_0) + o(1) \big)$, quindi $F(s, t) \to \gamma'(s_0)/\lVert \gamma'(s_0) \rVert$. Vicino a $(0, 1)$ usiamo il periodo: $\gamma(t) - \gamma(s) = \gamma(t - 1) - \gamma(s) = (t - 1 - s)\big( \gamma'(0) + o(1) \big)$ con $t - 1 - s < 0$, quindi $F \to -\gamma'(0)/\lVert \gamma'(0) \rVert$.
2. Sulla diagonale $F(s, s) = \gamma'(s)/\lVert \gamma'(s) \rVert$, che ha lo stesso numero di avvolgimento di $\gamma'$. Sia $\alpha$ il cammino diagonale e $\beta$ il cammino lungo i due lati. Percorrendo $\alpha$ e poi $\beta$ all'indietro si ottiene una curva chiusa $\sigma$ in $T$. L'omotopia $\lambda \sigma$, $0 \le \lambda \le 1$, resta nell'insieme convesso $T$ e termina sulla curva costante $(0, 0)$. Per il @thm:phpl-index-homotopy il numero di avvolgimento di $F \circ \sigma$ attorno a $\mathbf{0}$ è quello di una curva costante, cioè $0$. Quindi le variazioni d'angolo lungo $\alpha$ e lungo $\beta$ sono uguali.
3. $F(0, t)$ è la direzione dal punto più basso $\gamma(0)$ a $\gamma(t)$, quindi la sua seconda coordinata è $\ge 0$. Parte da $\gamma'(0)/\lVert \gamma'(0) \rVert = (1, 0)$ e termina in $F(0, 1) = (-1, 0)$. Un angolo continuo nel semipiano superiore chiuso varia esattamente di $\pi$. Sul secondo lato $F(s, 1) = (\gamma(0) - \gamma(s))/\lVert \gamma(0) - \gamma(s) \rVert$ ha seconda coordinata $\le 0$ e va da $(-1, 0)$ a $F(1, 1) = (1, 0)$: di nuovo una variazione di $\pi$. Il totale è $2\pi$, quindi il numero di avvolgimento è $1$.
4. Se $\gamma$ è percorsa in senso orario, $\tilde\gamma(s) = \gamma(1 - s)$ è percorsa in senso antiorario e $\tilde\gamma'$ ha numero di avvolgimento $1$. Poiché $\tilde\gamma'(s) = -\gamma'(1 - s)$ percorre le direzioni di $\gamma'$ all'indietro, ruotate di $\pi$, il numero di avvolgimento di $\gamma'$ è $-1$.
:::

::: solution exr:phpl-volterra-paper
1. Le equazioni di Volterra sono $x' = x(a - b y)$ per le prede e $y' = y(-c + d x)$ per i predatori. Qui $a$ è il tasso di crescita delle prede in assenza di predatori, $c$ il tasso di mortalità dei predatori in assenza di prede, e $b$, $d$ i tassi di incontro.
2. La legge del ciclo periodico afferma che le popolazioni variano periodicamente, con un periodo che dipende solo dalle costanti e dai valori iniziali. La legge della conservazione delle medie afferma che le medie su un periodo sono indipendenti dai valori iniziali. Sono il primo enunciato del @thm:phpl-lotka-volterra e l'@eq:phpl-lv-averages.
3. Il nuovo sistema è $x' = x(a - \varepsilon - b y)$, $y' = y(-c - \varepsilon + d x)$, di nuovo della @def:phpl-lotka-volterra, con $a - \varepsilon > 0$ e $c + \varepsilon$ al posto di $a$ e $c$. Per l'@eq:phpl-lv-averages le medie sono $(c + \varepsilon)/d$ e $(a - \varepsilon)/b$.
4. Durante la guerra $\varepsilon$ era più piccolo. Per il punto 3 la media dei predatori aumentò e quella delle prede diminuì, quindi la quota dei predatori nel pescato aumentò, come aveva riscontrato D'Ancona.
:::

::: solution exr:phpl-lotka-paper
1. Nel modello di Lotka l'ospite ha il ruolo della preda $x$ e il parassita quello del predatore $y$. La costante $a$ è il tasso di crescita degli ospiti in assenza di parassiti, $c$ il tasso di diminuzione dei parassiti in assenza di ospiti. La costante $b$ è il tasso con cui i parassiti distruggono gli ospiti e $d$ il tasso con cui gli ospiti alimentano i parassiti.
2. Separando le variabili si ottiene $\frac{a - b y}{y} \, dy = \frac{-c + d x}{x} \, dx$. Integrando si ha $a \log y - b y = -c \log x + d x + \text{cost}$, cioè $H(x, y) = \text{cost}$.
3. Ponendo $x = c/d + u$ e $y = a/b + v$, le equazioni lineari sono $u' = -\frac{b c}{d} v$ e $v' = \frac{a d}{b} u$. Quindi $u'' = -a c \, u$, con periodo $2\pi / \sqrt{a c}$.
4. Per l'@ex:phpl-lv-numbers, $a c = 2$ e $2\pi/\sqrt2 = 4.4429$. I periodi, da $4.4455$ a $5.3754$, crescono con l'ampiezza del ciclo, quindi il periodo delle piccole oscillazioni è soltanto il limite per cicli piccoli.
:::
