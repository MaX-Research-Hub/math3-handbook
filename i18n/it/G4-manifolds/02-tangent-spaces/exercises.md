---
title: Esercizi
source: content/G4-manifolds/02-tangent-spaces/exercises.md
source_hash: "c4942cf3"
translator: agent
reviewed_by: ""
---

::: exercise exr:tgt-height-south {level=1}
Sia $h(x, y, z) = z$ su $S^2$. Scrivi $h$ nella carta stereografica $\varphi_S$, calcola la matrice di $dh_p$ nella base $\partial/\partial u^1|_p, \partial/\partial u^2|_p$ e dimostra che si annulla solo al polo nord. In quale punto della carta è $\lvert dh_p(\partial/\partial u^1|_p) \rvert$ massimo lungo l'asse $u^1$?
:::

::: exercise exr:tgt-spherical {level=1}
Le coordinate sferiche su un insieme aperto di $\mathbb{R}^3$ sono $(\rho, \theta, \phi)$ con $x = \rho\cos\phi\cos\theta$, $y = \rho\cos\phi\sin\theta$ e $z = \rho\sin\phi$. Esprimi $\partial/\partial\rho$, $\partial/\partial\theta$ e $\partial/\partial\phi$ in termini di $\partial/\partial x$, $\partial/\partial y$ e $\partial/\partial z$. Dimostra che i tre vettori sono ortogonali, con lunghezze $1$, $\rho\cos\phi$ e $\rho$.
:::

::: exercise exr:tgt-powers {level=1}
Sia $v \in T_pM$ e $f \in C^\infty(M)$. Dimostra che $v(f^k) = k f(p)^{k-1} v(f)$ per ogni $k \ge 1$. Se $f(p) \ne 0$, dimostra che $v(1/f) = -v(f)/f(p)^2$, dove $1/f$ è definito in un intorno di $p$.
:::

::: exercise exr:tgt-equator {level=1}
Sia $\gamma(t) = (\cos t, \sin t, 0)$, l'equatore di $S^2$. Scrivi $\gamma$ nella carta $\varphi_N$ e trova le componenti di $\gamma'(t)$ nella base $\partial/\partial u^1, \partial/\partial u^2$. Verifica con la @prop:tgt-level-set che $d\iota\big( \gamma'(t) \big) = (-\sin t, \cos t, 0)$.
:::

::: exercise exr:tgt-antipodal {level=1}
Sia $a(\mathbf{x}) = -\mathbf{x}$ l'applicazione antipodale di $S^2$. Dimostra che $\varphi_S \circ a \circ \varphi_N^{-1}(\mathbf{u}) = -\mathbf{u}$. Trova la matrice di $da_p$ in queste carte e il suo determinante. Che cos'è $da_{\mathbf{p}}$ come applicazione $\mathbf{p}^\perp \to (-\mathbf{p})^\perp$?
:::

::: exercise exr:tgt-odd-powers {level=2}
Per $k \ge 1$ dispari, sia $\mathbb{R}_k$ l'insieme $\mathbb{R}$ con la struttura liscia data dalla carta singola $\psi_k(t) = t^k$. Quindi $\mathbb{R}_1 = \mathbb{R}$ e $\mathbb{R}_3 = \mathbb{R}_\psi$ della @sec:tgt-smooth-maps. Dimostra che $\mathbb{R}_k$ e $\mathbb{R}_l$ sono diffeomorfe per tutti i $k$ e $l$ dispari, e trova un diffeomorfismo. L'applicazione identità $\mathbb{R}_k \to \mathbb{R}_l$ è liscia quando $k$ divide $l$? Quando $l$ divide $k$?
:::

::: exercise exr:tgt-rp1 {level=2}
Sia $\pi \colon S^1 \to \mathbb{R}P^1$ l'applicazione quoziente. Usa la carta angolare $\theta$ di $S^1$ su $(-\pi/2, \pi/2)$ e la carta affine $[x : y] \mapsto y/x$ di $\mathbb{R}P^1$. Dimostra che il rappresentante locale di $\pi$ è $\tan$, e concludi che $\pi$ è un diffeomorfismo locale. Quale applicazione $S^1 \to S^1$ diventa $\pi$ con il diffeomorfismo $\mathbb{R}P^1 \cong S^1$ del Capitolo 1?
:::

::: exercise exr:tgt-circle-bundle {level=2}
Sia $E = \{ (\mathbf{p}, \mathbf{v}) \in \mathbb{R}^2 \times \mathbb{R}^2 : \lVert \mathbf{p} \rVert = 1, \ \mathbf{p} \cdot \mathbf{v} = 0 \}$. Per una carta angolare $\theta$ su un insieme aperto $W$ di $S^1$, sia $\chi(\mathbf{p}, \mathbf{v}) = \big( \theta(\mathbf{p}), \, -p^2 v^1 + p^1 v^2 \big)$ sui punti di $E$ con $\mathbf{p} \in W$.

1. Dimostra che queste carte rendono $E$ una varietà liscia di dimensione $2$, e che soddisfano le condizioni del @lem:smf-ambient-charts.
2. Dimostra che le applicazioni $TS^1 \to E$, $(p, v) \mapsto \big( p, d\iota_p(v) \big)$, e $S^1 \times \mathbb{R} \to E$, $(\mathbf{p}, t) \mapsto \big( \mathbf{p}, t(-p^2, p^1) \big)$, sono diffeomorfismi.
:::

::: exercise exr:tgt-column-e1 {level=2}
Sia $G \colon SO(3) \to S^2$, $G(A) = A\mathbf{e}_1$. Usa la carta di Cayley $c$ in $I$ e la carta grafico $(x, y, z) \mapsto (y, z)$ di $S^2$ su $x > 0$. Trova la matrice di $dG_I$, il suo rango e il suo nucleo. Quali rotazioni hanno le velocità nel nucleo?
:::

::: exercise exr:tgt-integral {level=2}
Sia $L(f) = \int_0^1 f'(t) \, dt$ su $C^\infty(\mathbb{R})$. Dimostra che $L$ è lineare, e che $L$ non è una derivazione in nessun punto $p$. Poi dimostra che ogni applicazione lineare $C^\infty(\mathbb{R}) \to \mathbb{R}$ che è una derivazione in due punti distinti $p \ne q$ è identicamente nulla.
:::

::: exercise exr:tgt-dtheta {level=2}
Sia $\omega = -y \, dx + x \, dy$ su $\mathbb{R}^2$. Dimostra che la restrizione di $\omega$ è un covettore $\omega_p = \omega|_{T_pS^1}$ in ogni punto di $S^1$, e che $\omega_p(\partial_\theta|_p) = 1$, con $\partial_\theta$ dell'@ex:tgt-circle-bundle. Concludi che $T^*S^1$ è diffeomorfo a $S^1 \times \mathbb{R}$. Vale $\omega_p = d\theta_p$ per una carta angolare $\theta$?
:::

::: exercise exr:tgt-hadamard-star {level=3}
1. Dimostra la @prop:tgt-hadamard per un insieme aperto $U$ stellato rispetto a $\mathbf{a}$: ogni segmento da $\mathbf{a}$ a un punto di $U$ appartiene a $U$.
2. Per $n = 1$ dimostra che la funzione $g$ è unica. Per $n = 2$, $\mathbf{a} = \mathbf{0}$ e $f(x, y) = xy$, trova due coppie diverse $(g_1, g_2)$.
3. Dimostra che il lemma di Hadamard non vale per $f(x) = x \lvert x \rvert$ in $a = 0$: non esiste una funzione $g$ continua con $f(x) = x g(x)$ e $g$ derivabile in $0$.
:::

::: exercise exr:tgt-curve-classes {level=3}
Sia $p \in M$. Diciamo equivalenti due curve lisce $\gamma, \sigma$ per $p$, con $\gamma(0) = \sigma(0) = p$, quando $(\varphi \circ \gamma)'(0) = (\varphi \circ \sigma)'(0)$ per una carta $\varphi$ in $p$.

1. Dimostra che la relazione non dipende dalla carta.
2. Dimostra che $[\gamma] \mapsto \gamma'(0)$ è una biiezione ben definita dall'insieme delle classi a $T_pM$.
3. Le classi formano uno spazio vettoriale con questa biiezione. Descrivi la somma $[\gamma] + [\sigma]$ mediante una curva in una carta.
:::

::: exercise exr:tgt-product {level=3}
Siano $M$ e $N$ varietà lisce, con le proiezioni $\pi_1 \colon M \times N \to M$ e $\pi_2 \colon M \times N \to N$. Dimostra che l'applicazione
$$ T_{(p, q)}(M \times N) \to T_pM \oplus T_qN , \qquad v \mapsto \big( d(\pi_1)_{(p, q)}(v), \, d(\pi_2)_{(p, q)}(v) \big) $$
è un isomorfismo. Descrivi gli spazi tangenti del toro $S^1 \times S^1$ in questo modo, e dimostra che $T(S^1 \times S^1)$ è diffeomorfo a $S^1 \times S^1 \times \mathbb{R}^2$.
:::

::: exercise exr:tgt-boundary-diffeo {level=3}
Sia $F \colon M \to N$ un diffeomorfismo di varietà lisce con bordo: una biiezione tale che $F$ e $F^{-1}$ sono lisce in carte, nel senso della @sec:smf-boundary. Usa il @thm:tgt-invariance per dimostrare che $F(\partial M) = \partial N$ e $F(\operatorname{Int} M) = \operatorname{Int} N$. Deduci che ogni diffeomorfismo della palla chiusa $\bar B^n$ dell'@ex:smf-closed-ball manda la sfera $S^{n-1}$ su se stessa.
:::

::: exercise exr:tgt-sphere-bundle {level=3}
Sia $E = \{ (\mathbf{p}, \mathbf{v}) \in \mathbb{R}^3 \times \mathbb{R}^3 : \lVert \mathbf{p} \rVert = 1, \ \mathbf{p} \cdot \mathbf{v} = 0 \}$, e sia $\Phi(p, v) = \big( p, d\iota_p(v) \big)$ per $(p, v) \in TS^2$.

1. Dimostra che $\Phi$ è una biiezione di $TS^2$ su $E$.
2. Dimostra che le carte naturali di $\varphi_N$ e $\varphi_S$, trasportate su $E$ con $\Phi$, soddisfano le condizioni del @lem:smf-ambient-charts.
3. Calcola l'applicazione di transizione @eq:tgt-bundle-transition delle due carte naturali, usando la matrice jacobiana di $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$.
:::

::: exercise exr:tgt-milnor {level=4 source=milnor1956}
Leggi l'articolo di Milnor del 1956 sulle varietà omeomorfe alla $7$-sfera [@milnor1956]. Quali $7$-varietà costruisce, e da quali fibrati su $S^4$? Quale invariante $\lambda$ definisce, e perché mostra che alcune di queste varietà non sono diffeomorfe a $S^7$? Come dimostra che sono omeomorfe a $S^7$?
:::

::: exercise exr:tgt-kervaire {level=4 source=kervaire1960}
Leggi l'articolo di Kervaire del 1960 [@kervaire1960]. Qual è la dimensione della sua varietà, e come è costruita? Enuncia il teorema dell'articolo con parole tue: che cosa afferma sulle strutture lisce? Quale invariante usa, e quale passo della dimostrazione richiede la struttura liscia?
:::

::: exercise exr:tgt-compute {level=2 compute=true}
Il pacchetto `examples/G4/tangent` contiene il rappresentante locale `QuotientLocal` dell'applicazione quoziente $S^2 \to \mathbb{R}P^2$, dalla carta $\varphi_N$ alla carta affine $\varphi_3$.

1. Dimostra che la matrice jacobiana di $\hat{\pi}(\mathbf{u}) = 2\mathbf{u}/(s - 1)$ è $\frac{2}{s - 1} \big( I - \frac{2\mathbf{u}\mathbf{u}^{\mathsf T}}{s - 1} \big)$, con $s = \lVert \mathbf{u} \rVert^2$.
2. Confronta questa matrice e il determinante @eq:tgt-double-cover-det con `Jacobian` in $1000$ punti casuali di $[-3, 3]^2$ con $\lvert s - 1 \rvert \ge 0.2$. Quali sono i determinanti in $\mathbf{u} = (2, 0)$ e $(0.5, 0)$?
3. Usa `Pushforward` per trovare $d\pi$ del vettore coordinato $\partial/\partial u^1$ in $\mathbf{u} = (2, 0)$. Perché la risposta ha solo una prima componente?
:::

::: exercise exr:tgt-lean {level=2 lean=true}
In Mathlib il differenziale di un'applicazione tra varietà in un punto è `mfderiv`, un'applicazione lineare continua tra spazi tangenti. Dimostra che il differenziale dell'identità di $\mathbb{R}$ in $0$ è l'identità.

```lean
open Manifold in
example : mfderiv 𝓘(ℝ, ℝ) 𝓘(ℝ, ℝ) (id : ℝ → ℝ) 0 = ContinuousLinearMap.id ℝ ℝ := by
  sorry
```
:::

::: lean exr:tgt-lean
:::
