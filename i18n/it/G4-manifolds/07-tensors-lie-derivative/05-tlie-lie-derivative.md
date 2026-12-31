---
title: La derivata di Lie
source: content/G4-manifolds/07-tensors-lie-derivative/05-tlie-lie-derivative.md
source_hash: "82bbee19"
translator: agent
reviewed_by: ""
---

Un campo vettoriale $X$ muove i punti di $M$ lungo il suo flusso $\theta$, e con essi muove ogni oggetto su $M$: funzioni, campi vettoriali e campi tensoriali. La derivata di Lie è il tasso di variazione dell'oggetto sotto questo moto. Per confrontare l'oggetto in $\theta_t(p)$ con quello in $p$, lo riportiamo in $p$ con il flusso.

## Il pullback con un flusso

Sia $X$ un campo vettoriale liscio su $M$ con flusso $\theta \colon \mathcal{D} \to M$ (@def:vff-flow). Il dominio del flusso $\mathcal{D}$ è aperto e contiene $\{0\} \times M$, quindi per ogni $p$ esistono un insieme aperto $V \ni p$ e un $\varepsilon > 0$ tali che $(-\varepsilon, \varepsilon) \times V \subseteq \mathcal{D}$. Per $\lvert t \rvert < \varepsilon$, $\theta_t$ è un diffeomorfismo di un insieme aperto che contiene $V$ sulla sua immagine, per il @thm:vff-fundamental-flows. Quindi i seguenti pullback nei punti di $V$ sono definiti.

- Per una funzione $f$: $(\theta_t^* f)(p) = f(\theta_t(p))$.
- Per un campo vettoriale $Y$: $(\theta_t^* Y)_p = d(\theta_{-t})_{\theta_t(p)}\big( Y_{\theta_t(p)} \big)$, il vettore in $\theta_t(p)$ pullback a $p$.
- Per un campo tensoriale covariante $A$ di ordine $k$: $(\theta_t^* A)_p(v_1, \dots, v_k) = A_{\theta_t(p)}\big( d(\theta_t)_p v_1, \dots, d(\theta_t)_p v_k \big)$, come nell'@eq:tlie-pullback-tensor.

In ogni caso $(\theta_t^* \cdot)_p$ appartiene a uno stesso spazio vettoriale per ogni $t$: $\mathbb{R}$, $T_pM$ oppure $T^k(T_p^*M)$. Possiamo quindi derivare rispetto a $t$.

::: definition def:tlie-lie-derivative (Derivata di Lie) {lean="none: Mathlib has the Lie bracket of vector fields, but not the Lie derivative of tensor fields"}
Sia $X$ un campo vettoriale liscio su $M$ con flusso $\theta$. La **derivata di Lie** lungo $X$ di una funzione liscia $f$, di un campo vettoriale liscio $Y$ o di un campo tensoriale covariante liscio $A$ è
$$ (\mathcal{L}_X f)(p) = \frac{d}{dt}\Big|_{t = 0} f(\theta_t(p)) , \qquad (\mathcal{L}_X Y)_p = \frac{d}{dt}\Big|_{t = 0} (\theta_t^* Y)_p , \qquad (\mathcal{L}_X A)_p = \frac{d}{dt}\Big|_{t = 0} (\theta_t^* A)_p . $$ {#eq:tlie-lie-derivative}
:::

Le derivate esistono e i risultati sono lisci. In una carta intorno a $p$, le componenti di $(\theta_t^* A)_{\mathbf{x}}$ sono
$$ (\theta_t^* A)_{i_1 \dots i_k}(\mathbf{x}) = \sum_{j_1, \dots, j_k} A_{j_1 \dots j_k}(\theta_t(\mathbf{x})) \, \frac{\partial \theta_t^{j_1}}{\partial x^{i_1}}(\mathbf{x}) \cdots \frac{\partial \theta_t^{j_k}}{\partial x^{i_k}}(\mathbf{x}) , $$
per la @prop:tlie-change-of-components applicata a $\theta_t$. Il flusso è liscio in $(t, \mathbf{x})$, quindi queste componenti sono lisce in $(t, \mathbf{x})$. Le loro derivate rispetto a $t$ in $t = 0$ sono lisce in $\mathbf{x}$. Lo stesso vale per le componenti $D\theta_{-t}(\theta_t(\mathbf{x})) \, Y(\theta_t(\mathbf{x}))$ di $\theta_t^* Y$. Quindi $\mathcal{L}_X A$ è un campo tensoriale liscio dello stesso ordine di $A$, e $\mathcal{L}_X Y$ è un campo vettoriale liscio.

Per una funzione, $t \mapsto \theta_t(p)$ è la curva integrale per $p$ la cui velocità in $0$ è $X_p$. Quindi $(\mathcal{L}_X f)(p) = X_p f$, e
$$ \mathcal{L}_X f = Xf . $$ {#eq:tlie-lie-function}

## Campi vettoriali

Su un campo vettoriale, la derivata di Lie è la parentesi della @prop:vff-lie-derivative, dimostrata in coordinate nel Capitolo 5. Ecco una dimostrazione che verifica i due membri su funzioni, senza coordinate.

::: theorem thm:tlie-lie-bracket (La derivata di Lie di un campo vettoriale) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Per campi vettoriali lisci $X$ e $Y$ su $M$, $\mathcal{L}_X Y = [X, Y]$.
:::

::: proof
Fissa $p$ e una funzione liscia $f$ su $M$. Tutti e due i membri in $p$ sono vettori di $T_pM$, quindi basta mostrare che agiscono allo stesso modo su $f$. Il vettore $(\theta_t^* Y)_p$ agisce su $f$ come
$$ (\theta_t^* Y)_p f = d(\theta_{-t})\big( Y_{\theta_t(p)} \big) f = Y_{\theta_t(p)}(f \circ \theta_{-t}) . $$
Applicare un vettore a $f$ è un'applicazione lineare $T_pM \to \mathbb{R}$, quindi commuta con la derivata rispetto a $t$, e $(\mathcal{L}_X Y)_p f$ è la derivata in $t = 0$ di questa funzione di $t$. Poni
$$ H(t, s) = Y_{\theta_t(p)}(f \circ \theta_{-s}) = \big( Y (f \circ \theta_{-s}) \big)(\theta_t(p)) $$
per $(t, s)$ vicino a $(0, 0)$. L'applicazione $(s, q) \mapsto f(\theta_{-s}(q))$ è liscia, quindi in una carta $Y(f \circ \theta_{-s})(q) = \sum_i Y^i(q) \, \partial_i (f \circ \theta_{-s})(q)$ è liscia in $(s, q)$, e $H$ è liscia. Per la regola della catena, la derivata di $t \mapsto H(t, t)$ in $0$ è $\partial_t H(0, 0) + \partial_s H(0, 0)$. Ora $H(t, 0) = (Yf)(\theta_t(p))$, quindi $\partial_t H(0, 0) = X_p(Yf)$ per l'@eq:tlie-lie-function. Per l'altro termine, le derivate parziali in $s$ e nelle coordinate della carta commutano, e
$$ \partial_s H(0, s) \big|_{s = 0} = Y_p\Big( \frac{\partial}{\partial s}\Big|_{s = 0} f \circ \theta_{-s} \Big) = Y_p(-Xf) . $$
Quindi $(\mathcal{L}_X Y)_p f = X_p(Yf) - Y_p(Xf) = [X, Y]_p f$.
:::

Quindi $\mathcal{L}_X Y = -\mathcal{L}_Y X$, cosa che dalla definizione non si vede. Per $X = \partial/\partial x$ su $\mathbb{R}^n$, il flusso è la traslazione, $\theta_t^* Y$ è il campo $Y$ traslato di $t$, e $\mathcal{L}_X Y = \partial Y/\partial x$, come mostra l'@exr:tlie-bracket-translation. La @fig:tlie-lie-derivative mostra un caso in cui il flusso ruota i vettori.

::: figure fig:tlie-lie-derivative {fig=g4-tlie-lie-derivative width=1.0}
La derivata di Lie del campo costante $Y = \partial_x$ lungo il campo di rotazione $X = -y \, \partial_x + x \, \partial_y$ del piano, in $p = (1, 0)$. (a) La linea di flusso di $X$ per $p$, i vettori $Y$ nei punti $\theta_t(p)$ per $t = 0$, $0.5$ e $1$, e gli stessi vettori pullback a $p$ con $d\theta_{-t}$, la rotazione di $-t$. (b) In $p$, le punte dei vettori pullback $(\cos t, -\sin t)$ si muovono sulla circonferenza unitaria. La loro velocità in $t = 0$ è $(\mathcal{L}_X Y)_p = (0, -1) = [X, Y]_p$.
:::

## Campi tensoriali in coordinate

Per un campo tensoriale $A$ di ordine $2$ su un insieme aperto di $\mathbb{R}^n$, la derivata di Lie ha una formula nelle componenti di $A$ e $X$. Indichiamo con $A$ anche la matrice $(A_{ij})$. Il flusso soddisfa $\theta_t(\mathbf{x}) = \mathbf{x} + tX(\mathbf{x}) + O(t^2)$. La sua derivata soddisfa $\partial_t D\theta_t(\mathbf{x}) = DX(\theta_t(\mathbf{x})) \, D\theta_t(\mathbf{x})$, quindi $D\theta_t(\mathbf{x}) = I + t \, DX(\mathbf{x}) + O(t^2)$. La matrice di $\theta_t^* A$ in $\mathbf{x}$ è $D\theta_t(\mathbf{x})^{\mathsf T} \, A(\theta_t(\mathbf{x})) \, D\theta_t(\mathbf{x})$, e la sua derivata in $t = 0$ è $DX^{\mathsf T} A + \sum_k X^k \, \partial_k A + A \, DX$. In componenti,
$$ (\mathcal{L}_X A)_{ij} = \sum_k \Big( X^k \, \frac{\partial A_{ij}}{\partial x^k} + A_{kj} \, \frac{\partial X^k}{\partial x^i} + A_{ik} \, \frac{\partial X^k}{\partial x^j} \Big) . $$ {#eq:tlie-lie-2-tensor}
Il primo termine è la variazione delle componenti lungo $X$. Gli altri due termini registrano come il flusso dilata e ruota i vettori coordinati. In una carta di una varietà vale la stessa formula, poiché il flusso del rappresentante locale di $X$ è il rappresentante locale del flusso.

::: example ex:tlie-round-rotation (La metrica rotonda lungo una rotazione)
Sia $Z = (-y, x, 0)$ il campo di rotazione di $S^2$ attorno all'asse $z$ (@ex:vff-sphere-rotation). Il suo flusso $\theta_t$ è la rotazione di angolo $t$, un'isometria della metrica rotonda $g$ per l'@ex:tlie-sphere-isometries. Quindi $\theta_t^* g = g$ per ogni $t$, e $\mathcal{L}_Z g = 0$.

La formula dà lo stesso risultato. Nella carta stereografica, $Z$ è il campo $-v \, \partial_u + u \, \partial_v$ (@eq:vff-stereographic-rotation), e $g = \lambda \, (du^2 + dv^2)$ con $\lambda = 4/(1 + u^2 + v^2)^2$. La funzione $\lambda$ dipende solo da $u^2 + v^2$, quindi $Z\lambda = -v\lambda_u + u\lambda_v = 0$. La matrice $DZ$ ha righe $(0, -1)$ e $(1, 0)$, quindi $DZ^{\mathsf T} + DZ = 0$. Per l'@eq:tlie-lie-2-tensor, $\mathcal{L}_Z g = (Z\lambda) I + \lambda (DZ^{\mathsf T} + DZ) = 0$.
:::

Il campo di dilatazione $S = u \, \partial_u + v \, \partial_v$ nella stessa carta ha $DS = I$ e $S\lambda = -16(u^2 + v^2)/D^3$, con $D = 1 + u^2 + v^2$. Quindi $\mathcal{L}_S g = 8(1 - u^2 - v^2) D^{-3} (du^2 + dv^2)$, che non è $0$. Il suo flusso allontana i punti di $S^2$ dal polo sud e cambia le lunghezze.

::: check chk:tlie-lie-derivative
1. Sia $X = x \, \partial_x$ su $\mathbb{R}$, con flusso $\theta_t(x) = e^t x$. Calcola $\mathcal{L}_X f$ per $f(x) = x^2$ dal flusso e confronta con $Xf$.
2. Sia $X = x \, \partial_y$ su $\mathbb{R}^2$, con flusso $\theta_t(x, y) = (x, y + tx)$. Calcola $\theta_t^* dx$ e $\theta_t^* dy$, e poi $\mathcal{L}_X dx$ e $\mathcal{L}_X dy$.
3. Sia $S = x \, \partial_x + y \, \partial_y$ su $\mathbb{R}^2$. Trova $\theta_t^* (dx^2 + dy^2)$ e $\mathcal{L}_S (dx^2 + dy^2)$.
:::
