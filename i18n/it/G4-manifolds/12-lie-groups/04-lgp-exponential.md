---
title: L'applicazione esponenziale
source: content/G4-manifolds/12-lie-groups/04-lgp-exponential.md
source_hash: "2a0072e8"
translator: agent
reviewed_by: ""
---

Su $\mathrm{GL}_n(\mathbb{R})$ il campo invariante a sinistra generato da $A$ è $A^L(g) = gA$. La sua curva integrale per $I$ soddisfa $\gamma' = \gamma A$ con $\gamma(0) = I$, e la [[matrix-exponential|esponenziale di matrici]] della @def:matrix-exponential dà la soluzione $\gamma(t) = e^{tA}$, definita per ogni $t$. Soddisfa $e^{(s + t)A} = e^{sA} e^{tA}$, quindi è un omomorfismo da $(\mathbb{R}, +)$ nel gruppo. Sul gruppo affine, la curva integrale di $E_1 + E_2$ per $(1, 0)$ è $(e^t, e^t - 1)$ (@fig:lgp-left-invariant), e l'@eq:lgp-affine dà $(e^s, e^s - 1)(e^t, e^t - 1) = (e^{s + t}, e^{s + t} - 1)$. Questa sezione mostra che ogni campo invariante a sinistra si comporta in questo modo.

::: definition def:lgp-one-parameter-subgroup (Sottogruppo a un parametro)
Un **sottogruppo a un parametro** di un gruppo di Lie $G$ è un'applicazione liscia $\gamma \colon \mathbb{R} \to G$ che è un omomorfismo, $\gamma(s + t) = \gamma(s) \gamma(t)$.
:::

::: lean def:lgp-one-parameter-subgroup
:::

Il nome è tradizionale: il sottogruppo è l'applicazione, non la sua immagine. Su $S^1$ le applicazioni $t \mapsto e^{ict}$ sono sottogruppi a un parametro, e su $T^2$ le applicazioni $t \mapsto (e^{iat}, e^{ibt})$. Per un rapporto $b/a$ irrazionale l'immagine della seconda è densa in $T^2$ (@prop:sie-dense-line).

::: theorem thm:lgp-exponential (Sottogruppi a un parametro) {lean="none: the statement uses maximal integral curves, which this library has not defined yet"}
Sia $G$ un gruppo di Lie, sia $v \in \mathfrak{g}$ e sia $\gamma_v$ la curva integrale massimale di $v^L$ con $\gamma_v(0) = e$.

1. Il campo $v^L$ è completo, e il suo flusso è $\theta_t(g) = g \gamma_v(t)$, la traslazione a destra con $\gamma_v(t)$.
2. La curva $\gamma_v$ è un sottogruppo a un parametro con $\gamma_v'(0) = v$. Ogni sottogruppo a un parametro $\gamma$ coincide con $\gamma_v$ per $v = \gamma'(0)$.
:::

::: proof
1. Per il @thm:vff-integral-curves, $\gamma_v$ è definita su un intervallo $(-\varepsilon, \varepsilon)$. Per $g \in G$ la curva $t \mapsto g \gamma_v(t) = L_g(\gamma_v(t))$ ha velocità $d(L_g) \, v^L(\gamma_v(t)) = v^L(g \gamma_v(t))$, poiché $v^L$ è invariante a sinistra. Quindi è una curva integrale di $v^L$ per $g$, definita sullo stesso intervallo per ogni $g$. Supponi che la curva integrale massimale $c$ per un dato $g$ sia definita solo fino al tempo $b < \infty$. Prendi $t_0 \in (b - \varepsilon, b)$. Allora $t \mapsto c(t_0) \gamma_v(t - t_0)$ è una curva integrale per $c(t_0)$ al tempo $t_0$ definita fino a $t_0 + \varepsilon > b$, e questo contraddice la massimalità. Lo stesso vale per i tempi negativi. Quindi $v^L$ è completo, e la sua curva integrale per $g$ è $g \gamma_v(t)$.
2. Fissa $s$. Le curve $t \mapsto \gamma_v(s + t)$ e $t \mapsto \gamma_v(s) \gamma_v(t)$ sono curve integrali di $v^L$ per $\gamma_v(s)$, la prima per una traslazione del tempo e la seconda per 1. Per l'unicità, $\gamma_v(s + t) = \gamma_v(s) \gamma_v(t)$. Viceversa, sia $\gamma$ un sottogruppo a un parametro con $\gamma'(0) = v$. Deriva $\gamma(t + s) = L_{\gamma(t)} \gamma(s)$ rispetto a $s$ in $s = 0$: $\gamma'(t) = d(L_{\gamma(t)})_e \, v = v^L(\gamma(t))$. Quindi $\gamma$ è una curva integrale di $v^L$ per $e$, e $\gamma = \gamma_v$.
:::

Il flusso di un campo invariante a sinistra è una traslazione a destra. Questo non è un caso: le traslazioni a destra commutano con le traslazioni a sinistra, e le traslazioni a sinistra sono le applicazioni che non cambiano il campo.

::: definition def:lgp-exponential (Applicazione esponenziale) {lean="none: Mathlib has no exponential map of a Lie group"}
L'**applicazione esponenziale di un gruppo di Lie** $G$ è l'applicazione $\exp \colon \mathfrak{g} \to G$, $\exp(v) = \gamma_v(1)$.
:::

Per $s \in \mathbb{R}$ la curva $t \mapsto \gamma_v(st)$ è un sottogruppo a un parametro con velocità $sv$ in $0$. Quindi $\gamma_{sv}(t) = \gamma_v(st)$ per il teorema, e $\exp(tv) = \gamma_v(t)$: i sottogruppi a un parametro sono le curve $t \mapsto \exp(tv)$.

::: proposition prop:lgp-exp-local (Proprietà dell'applicazione esponenziale) {lean="none: the statement uses the exponential map of a Lie group, which this library has not defined yet"}
1. L'applicazione $\exp$ è liscia, e $d\exp_0 \colon \mathfrak{g} \to T_eG$ è l'identità. Quindi $\exp$ manda un intorno di $0$ in $\mathfrak{g}$ in modo diffeomorfo su un intorno di $e$.
2. Se $H$ è un gruppo di Lie di matrici e $A \in \mathfrak{h}$, allora $\exp(A) = e^A$. In particolare $e^{tA} \in H$ per ogni $t$.
:::

::: proof
1. Su $G \times \mathfrak{g}$ sia $\Xi(g, v) = \big( v^L(g), 0 \big)$. È liscia, poiché $v^L(g) = dm\big( (g, 0), (e, v) \big)$ dipende in modo liscio da $(g, v)$. Per il @thm:lgp-exponential le sue curve integrali sono $t \mapsto (g \gamma_v(t), v)$, definite per ogni $t$. Per il @thm:vff-fundamental-flows il suo flusso $\Theta$ è liscio, quindi $\exp(v) = \mathrm{pr}_1 \Theta_1(e, v)$ è liscia. Inoltre, $d\exp_0(v) = \frac{d}{dt}\big|_{t = 0} \exp(tv) = \gamma_v'(0) = v$. Il teorema della funzione inversa (@thm:tgt-inverse-function) completa la dimostrazione.
2. Il campo invariante a sinistra di $A$ su $H$ è $\iota$-correlato ad $A^L$ su $\mathrm{GL}_n(\mathbb{R})$ (dimostrazione della @prop:lgp-commutator). Quindi la sua curva integrale per $I$ è una curva integrale di $A^L$ in $\mathrm{GL}_n(\mathbb{R})$ per $I$, che è $e^{tA}$.
:::

Scrivi $\log$ per l'inversa di $\exp$ vicino a $e$, definita su un intorno di $e$. Per la parte 1 è liscia, con $d\log_e$ l'identità, quindi in un gruppo di matrici $\log(g) = (g - I) + O(\lVert g - I \rVert^2)$.

## Rotazioni

In $SO(3)$ l'applicazione esponenziale ha una forma chiusa.

::: proposition prop:lgp-rodrigues (Formula di Rodrigues) {lean="none: this library has not stated it yet"}
Per un versore $\mathbf{n}$ e $t \in \mathbb{R}$, con $K = \hat{\mathbf{n}}$,
$$ \exp(tK) = e^{tK} = I + \sin t \, K + (1 - \cos t) \, K^2 = R(\mathbf{n}, t) . $$ {#eq:lgp-rodrigues}
Quindi $\exp \colon \mathfrak{so}(3) \to SO(3)$ è suriettiva, e i sottogruppi a un parametro di $SO(3)$ sono le rotazioni $t \mapsto R(\mathbf{n}, ct)$ attorno a un asse fisso con velocità costante $c$.
:::

::: proof
Per $\mathbf{x} \in \mathbb{R}^3$, $K^2 \mathbf{x} = \mathbf{n} \times (\mathbf{n} \times \mathbf{x}) = (\mathbf{n} \cdot \mathbf{x}) \mathbf{n} - \mathbf{x}$. Quindi $K^2 = \mathbf{n}\mathbf{n}^{\mathsf{T}} - I$, e $K^3 = K\mathbf{n}\mathbf{n}^{\mathsf{T}} - K = -K$, poiché $K\mathbf{n} = \mathbf{0}$. Allora $K^{2m+1} = (-1)^m K$ e $K^{2m+2} = (-1)^m K^2$, e la serie della @def:matrix-exponential si spezza in:
$$ e^{tK} = I + \Big( t - \frac{t^3}{3!} + \frac{t^5}{5!} - \cdots \Big) K + \Big( \frac{t^2}{2!} - \frac{t^4}{4!} + \cdots \Big) K^2 = I + \sin t \, K + (1 - \cos t) \, K^2 . $$
Questa è $R(\mathbf{n}, t)$ dell'@eq:smf-rodrigues, la rotazione di $t$ attorno ad $\mathbf{n}$. Ogni rotazione è una $R(\mathbf{n}, \theta)$ per il @lem:smf-axis, quindi $\exp$ è suriettiva. Ogni elemento di $\mathfrak{so}(3)$ è $cK$ per un versore $\mathbf{n}$, e $\exp(t cK) = R(\mathbf{n}, ct)$.
:::

Nel Capitolo 1 abbiamo incontrato questa formula, l'@eq:smf-rodrigues, come rotazione con asse e angolo dati. Ora è l'esponenziale della matrice antisimmetrica $\theta \hat{\mathbf{n}}$, quindi ogni rotazione sta su un sottogruppo a un parametro. La formula è la **formula di Rodrigues** [@rodrigues1840]. Nella palla della @prop:smf-so3-ball il punto $\mathbf{v}$ rappresenta $R(\mathbf{v}/\lVert \mathbf{v} \rVert, \lVert \mathbf{v} \rVert) = \exp(\hat{\mathbf{v}})$, quindi la palla è l'immagine di $\exp$ sui vettori di lunghezza al più $\pi$. Un sottogruppo a un parametro percorre un diametro, esce dalla palla in un punto di bordo e rientra nel punto opposto, che rappresenta la stessa rotazione (@fig:lgp-exponential).

::: figure fig:lgp-exponential {fig=g4-lgp-exponential width=1.0}
Sottogruppi a un parametro di $SO(3)$ nella palla di raggio $\pi$ della @prop:smf-so3-ball. (a) Tre sottogruppi $t \mapsto \exp(t\hat{\mathbf{n}})$, ognuno un diametro per il centro $I$, vanno da $t = -\pi$ a $t = \pi$. (b) Il sottogruppo $R(\mathbf{n}, t)$ per $t \in [0, 2\pi]$, che raggiunge il bordo in $t = \pi$, salta al punto opposto, la stessa rotazione, e ritorna al centro.
:::

L'applicazione esponenziale è suriettiva per ogni gruppo di Lie compatto e connesso, un teorema che richiede una metrica riemanniana sul gruppo e va oltre gli obiettivi di questo capitolo [@hall2015]. Per il toro $T^n$ è l'applicazione $(t_1, \dots, t_n) \mapsto (e^{it_1}, \dots, e^{it_n})$, che è suriettiva, ed è un omomorfismo poiché $T^n$ è abeliano.

## Un gruppo su cui exp non è suriettiva

Per gruppi non compatti $\exp$ può non raggiungere tutti gli elementi, anche in un gruppo connesso.

::: proposition prop:lgp-sl2-not-onto (L'applicazione esponenziale di SL(2, R) non è suriettiva) {lean="none: this library has not stated it yet"}
Per ogni $X \in \mathfrak{sl}(2, \mathbb{R})$, $\operatorname{tr} e^X \ge -2$, e l'uguaglianza vale solo se $e^X = -I$. Quindi la matrice
$$ g = \begin{pmatrix} -2 & 0 \\ 0 & -1/2 \end{pmatrix} \in SL(2, \mathbb{R}) $$
non è $\exp(X)$ per nessun $X \in \mathfrak{sl}(2, \mathbb{R})$.
:::

::: proof
Una matrice $2 \times 2$ con traccia $0$ soddisfa $X^2 = -\det(X) I$ per il teorema di Cayley-Hamilton. Sia $\delta = -\det X$, quindi $X^2 = \delta I$, e sommiamo la serie in tre casi. Se $\delta = \mu^2 > 0$, le potenze pari e dispari danno $e^X = \cosh\mu \, I + \frac{\sinh\mu}{\mu} X$, di traccia $2\cosh\mu \ge 2$. Se $\delta = 0$, allora $e^X = I + X$, di traccia $2$. Se $\delta = -\omega^2 < 0$, allora $e^X = \cos\omega \, I + \frac{\sin\omega}{\omega} X$, di traccia $2\cos\omega \ge -2$. L'uguaglianza richiede $\cos\omega = -1$, quindi $\sin\omega = 0$ e $e^X = -I$. La matrice $g$ ha traccia $-5/2 < -2$.
:::

Il gruppo $SL(2, \mathbb{R})$ è connesso, quindi per il @lem:lgp-generated l'immagine di $\exp$ lo genera comunque. Qui $g = (-I) \operatorname{diag}(2, 1/2) = \exp(\pi F') \exp\big( (\ln 2) H \big)$ con $F' = E - F$ e $H$ dell'@eq:lgp-sl2-brackets, un prodotto di due esponenziali. La @fig:lgp-sl2 mostra il buco.

::: figure fig:lgp-sl2 {fig=g4-lgp-sl2 width=1.0}
L'immagine di $\exp$ in $SL(2, \mathbb{R})$. (a) La traccia di $e^X$ in funzione di $\delta = -\det X$ per $X \in \mathfrak{sl}(2, \mathbb{R})$: $2\cos\sqrt{-\delta}$ per $\delta < 0$ e $2\cosh\sqrt{\delta}$ per $\delta > 0$. La curva non scende mai sotto $-2$, e la fascia di tracce sotto $-2$ non è coperta. (b) Le matrici diagonali $\operatorname{diag}(x, 1/x)$ di $SL(2, \mathbb{R})$, un'iperbole nel piano di $(x, 1/x)$. Il ramo $x > 0$ è l'immagine con $\exp$ delle matrici diagonali di traccia $0$. Sul ramo $x < 0$ solo il punto $-I$ è un esponenziale, e $g$ è segnato.
:::

## Calcolo dell'esponenziale

A1 ha calcolato $e^A$ dividendo la matrice per una potenza di $2$ e poi elevando al quadrato (@alg:expm). Il pacchetto `examples/G4/liegroup` usa lo stesso metodo per controllare in virgola mobile le formule di questa sezione.

::: algorithm alg:lgp-exp (L'esponenziale di una matrice in un'algebra di Lie)
In ingresso: una matrice quadrata $A$, per esempio in $\mathfrak{so}(3)$ o $\mathfrak{sl}(2, \mathbb{R})$.

1. Scegli il più piccolo $s \ge 0$ per cui $B = A/2^s$ ha norma per righe al più $\frac{1}{2}$.
2. Somma la serie di Taylor di $e^B$ fino al termine $B^{18}/18!$.
3. Eleva il risultato al quadrato $s$ volte.

In uscita: $e^A$, con un errore relativo vicino all'errore di arrotondamento degli elevamenti al quadrato.
:::

```go file=examples/G4/liegroup/liegroup.go region=exp
// Exp returns e^A by scaling and squaring: it halves A until its norm is at most 1/2, sums the Taylor series
// of the small matrix to 18 terms, and squares the result as many times as it halved.
func Exp(a Mat) Mat {
    n := len(a)
    s := 0
    for nm := Norm(a); nm > 0.5; nm /= 2 {
        s++
    }
    b := Comb(math.Ldexp(1, -s), a, 0, a)
    sum, term := Identity(n), Identity(n)
    for k := 1; k <= 18; k++ {
        term = Comb(1/float64(k), Mul(term, b), 0, b)
        sum = Comb(1, sum, 1, term)
    }
    for i := 0; i < s; i++ {
        sum = Mul(sum, sum)
    }
    return sum
}
```

I test confrontano `Exp` di $\hat{\mathbf{w}}$ con l'@eq:lgp-rodrigues per $200$ vettori $\mathbf{w}$ casuali con componenti in $[-6, 6]$ e i due risultati coincidono a meno di $10^{-11}$. Verificano che i risultati siano ortogonali con determinante $1$, quindi che $\exp$ manda $\mathfrak{so}(3)$ in $SO(3)$. Per $500$ matrici $X \in \mathfrak{sl}(2, \mathbb{R})$ casuali confermano che nessuna $e^X$ ha traccia minore o uguale a $-2$, a meno che non sia $-I$, come dice la @prop:lgp-sl2-not-onto. Verificano inoltre $e^{A + B} = e^A e^B$ per due matrici che commutano, e che la formula non vale per $E$ e $F$, che non commutano.

::: check chk:lgp-exponential
1. Calcola $\exp$ di $\begin{pmatrix} t & 0 \\ 0 & -t \end{pmatrix}$ e di $\begin{pmatrix} 0 & t \\ 0 & 0 \end{pmatrix}$ in $SL(2, \mathbb{R})$.
2. Trova il sottogruppo a un parametro del gruppo affine con velocità $v_2 = \partial/\partial b$ in $(1, 0)$.
3. $\begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix} \in SL(2, \mathbb{R})$ è un esponenziale? Usa la dimostrazione della @prop:lgp-sl2-not-onto
:::
