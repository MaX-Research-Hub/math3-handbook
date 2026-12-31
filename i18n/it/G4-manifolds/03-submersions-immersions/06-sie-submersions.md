---
title: Submersioni e l'applicazione di Hopf
source: content/G4-manifolds/03-submersions-immersions/06-sie-submersions.md
source_hash: "c25d615d"
translator: agent
reviewed_by: ""
---

Una submersione $\pi \colon M \to N$ è localmente una proiezione $(\mathbf{x}, \mathbf{y}) \mapsto \mathbf{x}$. Questa sezione ne deriva tre conseguenze: esistono sezioni locali, le submersioni sono applicazioni aperte e la liscezza delle applicazioni che partono da $N$ si può verificare su $M$. Poi si studia l'applicazione di Hopf $S^3 \to S^2$, una submersione le cui fibre sono circonferenze.

## Sezioni locali

::: theorem thm:sie-submersion-sections (Sezioni locali) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
Un'applicazione liscia $\pi \colon M \to N$ è una submersione se e solo se ogni punto $p \in M$ appartiene all'immagine di una sezione locale liscia di $\pi$. Una sezione di questo tipo è un'applicazione liscia $\sigma \colon V \to M$ su un insieme aperto $V \ni \pi(p)$ con $\pi \circ \sigma = \mathrm{id}_V$ e $\sigma(\pi(p)) = p$.
:::

::: proof
Sia $\pi$ una submersione e $p \in M$. Per il @cor:sie-local-forms esistono carte $(U, \varphi)$ in $p$ e $(V_0, \psi)$ in $\pi(p)$, con $\pi(U) \subseteq V_0$, in cui $\psi \circ \pi \circ \varphi^{-1}(\mathbf{x}, \mathbf{y}) = \mathbf{x}$, dove $\mathbf{x} \in \mathbb{R}^n$ e $\mathbf{y} \in \mathbb{R}^{m-n}$. Dopo una traslazione, $\varphi(p) = \mathbf{0}$. Restringi $U$ in modo che $\varphi(U) = A \times B$ sia un prodotto di palle aperte centrate in $\mathbf{0}$. Poiché $\psi(\pi(p)) = \mathbf{0}$ appartiene ad $A$, l'insieme $V = \psi^{-1}(A)$ è un intorno aperto di $\pi(p)$. Sia
$$ \sigma(q) = \varphi^{-1}\big( \psi(q), \mathbf{0} \big) , \qquad q \in V . $$
È liscia, $\sigma(\pi(p)) = \varphi^{-1}(\mathbf{0}) = p$, e $\psi(\pi(\sigma(q))) = \psi(q)$, quindi $\pi(\sigma(q)) = q$.

Viceversa, sia $\sigma$ una sezione locale con $\sigma(\pi(p)) = p$. Per la regola della catena, $d\pi_p \circ d\sigma_{\pi(p)} = \mathrm{id}$ su $T_{\pi(p)}N$. Quindi $d\pi_p$ è suriettiva.
:::

La @fig:sie-section mostra una sezione locale della submersione $F(x, y) = x + y^2/4$ da $\mathbb{R}^2$ su $\mathbb{R}$. La sezione è una curva per $p$ che incontra ogni curva di livello vicino a $p$ una sola volta.

::: figure fig:sie-section {fig=g4-sie-section width=1.0}
Una sezione locale. (a) Le curve di livello $x + y^2/4 = c$ della submersione $F(x, y) = x + y^2/4$, e una curva $\sigma$ per $p = (0.5, 1)$ che incontra ogni curva di livello vicino a $p$ una sola volta, con $F(\sigma(c)) = c$. (b) Il dominio di $\sigma$, un intervallo attorno a $F(p) = 0.75$.
:::

::: proposition prop:sie-open-map (Le submersioni sono applicazioni aperte) {lean="none: the proof needs the theorem on local sections of a submersion, which this library has not stated yet"}
Una submersione $\pi \colon M \to N$ manda insiemi aperti in insiemi aperti. Se $M$ è compatta e non vuota e $N$ è connessa, una submersione $\pi \colon M \to N$ è suriettiva e $N$ è compatta.
:::

::: proof
Sia $W \subseteq M$ aperto e $p \in W$. Prendi una sezione locale $\sigma \colon V \to M$ con $\sigma(\pi(p)) = p$. L'insieme $\sigma^{-1}(W)$ è aperto, contiene $\pi(p)$ e sta in $\pi(W)$, perché $q = \pi(\sigma(q))$ con $\sigma(q) \in W$. Quindi $\pi(W)$ è aperto. Se $M$ è compatta, $\pi(M)$ è compatta, quindi chiusa nello spazio di Hausdorff $N$, ed è aperta. Se $N$ è connessa e $M$ non è vuota, $\pi(M) = N$.
:::

Quindi non esiste una submersione di una varietà compatta non vuota in $\mathbb{R}^n$ per $n \ge 1$, poiché $\mathbb{R}^n$ è connessa e non compatta. In particolare, ogni funzione liscia su una varietà compatta non vuota ha un punto critico, il che segue anche dall'esistenza di un massimo.

## Applicazioni da un quoziente

Una submersione suriettiva si comporta come un'applicazione quoziente, e le applicazioni lisce che partono da $N$ si possono verificare in alto, su $M$.

::: corollary cor:sie-characteristic (Applicazioni lisce attraverso una submersione) {lean="none: the proof needs the theorem on local sections of a submersion, which this library has not stated yet"}
Sia $\pi \colon M \to N$ una submersione suriettiva e $P$ una varietà.

1. Un'applicazione $G \colon N \to P$ è liscia se e solo se $G \circ \pi$ è liscia.
2. Se $F \colon M \to P$ è liscia e costante su ogni fibra $\pi^{-1}(q)$, esiste esattamente un'applicazione liscia $G \colon N \to P$ con $G \circ \pi = F$.
:::

::: proof
Se $G$ è liscia, allora anche $G \circ \pi$ lo è. Viceversa, sia $G \circ \pi$ liscia e $q \in N$. Poiché $\pi$ è suriettiva, $q = \pi(p)$ per qualche $p$. Prendi una sezione locale $\sigma$ su $V \ni q$. Su $V$, $G = G \circ \pi \circ \sigma$, una composizione di applicazioni lisce. Quindi $G$ è liscia vicino a ogni punto.

Per la parte 2, definisci $G(q) = F(p)$ per ogni $p$ con $\pi(p) = q$. Questo non dipende dalla scelta di $p$, poiché $F$ è costante sulla fibra, e $G \circ \pi = F$. Poiché $\pi$ è suriettiva, $G$ è l'unica applicazione di questo tipo, ed è liscia per la parte 1.
:::

L'applicazione quoziente $\pi \colon S^2 \to \mathbb{R}P^2$ è una submersione suriettiva, poiché è un diffeomorfismo locale per la @prop:tgt-double-cover. L'applicazione $F(x, y, z) = (x^2, y^2, z^2, xy, yz, zx)$ da $S^2$ a $\mathbb{R}^6$ assume lo stesso valore in $\mathbf{p}$ e $-\mathbf{p}$. Per il @cor:sie-characteristic determina un'applicazione liscia $G \colon \mathbb{R}P^2 \to \mathbb{R}^6$.

## L'applicazione di Hopf

Scrivi i punti di $\mathbb{C}^2 = \mathbb{R}^4$ come $(z_1, z_2)$ con $z_1 = x_1 + i x_2$ e $z_2 = x_3 + i x_4$, e i punti di $\mathbb{R}^3$ come $(w, h)$ con $w \in \mathbb{C}$ e $h \in \mathbb{R}$. La sfera $S^3$ è l'insieme $|z_1|^2 + |z_2|^2 = 1$. L'**applicazione di Hopf** è
$$ H \colon S^3 \to S^2 , \qquad H(z_1, z_2) = \big( 2 z_1 \bar{z}_2, \; |z_1|^2 - |z_2|^2 \big) . $$ {#eq:sie-hopf}
È la restrizione di un'applicazione polinomiale $\mathbb{R}^4 \to \mathbb{R}^3$, quindi è liscia su $S^3$.

::: proposition prop:sie-hopf-map (L'applicazione di Hopf) {lean="none: this library has not stated it yet"}
L'applicazione $H$ assume valori in $S^2$, è una submersione suriettiva, e la fibra per $(z_1, z_2)$ è la circonferenza $\{ (\lambda z_1, \lambda z_2) : |\lambda| = 1 \}$.
:::

::: proof
*Valori in $S^2$.* $|2 z_1 \bar{z}_2|^2 + (|z_1|^2 - |z_2|^2)^2 = (|z_1|^2 + |z_2|^2)^2 = 1$.

*Una formula in una carta.* Sia $\varphi_N(w, h) = w/(1 - h)$ la carta stereografica dell'@eq:smf-stereographic, su $S^2$ meno il polo nord $N = (0, 1)$, scritta con valori complessi. Su $S^3$, $1 - h = 1 - |z_1|^2 + |z_2|^2 = 2|z_2|^2$. Quindi sull'insieme aperto $\{ z_2 \ne 0 \} = H^{-1}(S^2 \setminus \{N\})$,
$$ \varphi_N \circ H(z_1, z_2) = \frac{2 z_1 \bar{z}_2}{2 |z_2|^2} = \frac{z_1}{z_2} . $$ {#eq:sie-hopf-chart}
Allo stesso modo, con $\varphi_S(w, h) = w/(1 + h)$ e $1 + h = 2|z_1|^2$, ottieni $\varphi_S \circ H = \bar{z}_2/\bar{z}_1$ su $\{ z_1 \ne 0 \}$.

*Fibre.* Intanto, $H(\lambda z) = H(z)$ per $|\lambda| = 1$, poiché $\lambda \bar\lambda = 1$. Sia $H(z) = H(z')$. Le terze coordinate e $|z_1|^2 + |z_2|^2 = 1$ danno $|z_1| = |z_1'|$ e $|z_2| = |z_2'|$. Se $z_2 \ne 0$, l'@eq:sie-hopf-chart dà $z_1/z_2 = z_1'/z_2'$, quindi $z' = \lambda z$ con $\lambda = z_2'/z_2$, e $|\lambda| = 1$. Se $z_2 = 0$, allora $z_2' = 0$ e $z' = \lambda z$ con $\lambda = z_1'/z_1$.

*Suriettività.* $H(1, 0) = N$, e per $a \in \mathbb{C}$ il punto $(a, 1)/\sqrt{1 + |a|^2}$ viene mandato in $\varphi_N^{-1}(a)$ dall'@eq:sie-hopf-chart.

*Submersione.* Sia $z \in S^3$ con $z_2 \ne 0$. I vettori $\mathbf{v} = (-\bar{z}_2, \bar{z}_1)$ e $i\mathbf{v}$ sono ortogonali a $z$ in $\mathbb{R}^4$, quindi appartengono a $T_z S^3 = z^\perp$. La funzione $f(z) = z_1/z_2$ è liscia sull'insieme aperto $z_2 \ne 0$ di $\mathbb{C}^2$, e la sua derivata lungo un vettore $(a, b)$ è $(a z_2 - z_1 b)/z_2^2$. Per $c \in \mathbb{C}$ e il vettore $c\mathbf{v}$ questo dà
$$ \frac{-c \bar{z}_2 z_2 - z_1 c \bar{z}_1}{z_2^2} = -\frac{c}{z_2^2} . $$
Al variare di $c$ in $\mathbb{C}$, questi valori riempiono $\mathbb{C} = \mathbb{R}^2$. Quindi il differenziale di $\varphi_N \circ H$ in $z$ è suriettivo, e $H$ è una submersione in $z$. Nei punti con $z_2 = 0$ si ha $z_1 \ne 0$, e lo stesso calcolo con $\bar{z}_2/\bar{z}_1$ dà i valori $\bar{c}/\bar{z}_1^2$, che anch'essi riempiono $\mathbb{C}$.
:::

La direzione $iz$ della fibra è il terzo vettore tangente in $z$, e $dH_z(iz) = 0$. Nella base ortonormale $iz, \mathbf{v}, i\mathbf{v}$ di $T_zS^3$, la matrice di $dH_z$ ha una colonna nulla, e le altre due colonne sono vettori ortogonali di lunghezza $2$.

Per vedere le fibre, proietta $S^3$ meno il punto $(0, i)$ su $\mathbb{R}^3$ mediante l'applicazione stereografica $(x_1, x_2, x_3, x_4) \mapsto (x_1, x_2, x_3)/(1 - x_4)$. Una circonferenza in $S^3$ va in una circonferenza in $\mathbb{R}^3$, o in una retta se passa per $(0, i)$. La fibra sopra $N$ è l'insieme $\{ (e^{it}, 0) \}$, che va nella circonferenza unitaria del piano $(x_1, x_2)$. La fibra sopra il polo sud è $\{ (0, e^{it}) \}$, che passa per $(0, i)$ e va sull'asse $x_3$. La @fig:sie-hopf disegna queste due e le fibre sopra sei punti di un parallelo. Due fibre qualsiasi sono allacciate una volta: una passa attraverso il disco limitato dall'altra.

::: figure fig:sie-hopf {fig=g4-sie-hopf width=1.0}
L'applicazione di Hopf. (a) Il polo nord, il polo sud e sei punti sulla circonferenza di latitudine $30^\circ$ nord di $S^2$. (b) Le loro fibre in $S^3$, disegnate in $\mathbb{R}^3$ mediante proiezione stereografica. La fibra sopra il polo nord è la circonferenza unitaria, la fibra sopra il polo sud è l'asse verticale, e le altre sei stanno su un toro attorno alla circonferenza unitaria. Due qualsiasi di esse sono allacciate.
:::

L'applicazione di Hopf è il primo caso di una famiglia. La sfera $S^{2n+1} \subseteq \mathbb{C}^{n+1}$ viene mandata sullo spazio proiettivo complesso mediante $z \mapsto [z]$, e le fibre sono di nuovo le circonferenze $\lambda z$. Per $n = 1$, $\mathbb{C}P^1$ è la sfera $S^2$, e attraverso la carta $z_1/z_2$ l'applicazione è $H$. L'applicazione quoziente $S^n \to \mathbb{R}P^n$ è l'analogo reale, con fibre di due punti $\pm\mathbf{p}$.

## Calcolare il differenziale dell'applicazione di Hopf

L'algoritmo seguente verifica la proposizione numericamente in punti casuali di $S^3$.

::: algorithm alg:sie-hopf (Il differenziale dell'applicazione di Hopf)
In ingresso: un punto $z = (z_1, z_2)$ di $S^3$ e un passo $h$.

1. Forma la base $iz$, $\mathbf{v} = (-\bar{z}_2, \bar{z}_1)$, $i\mathbf{v}$ di $T_zS^3$, come vettori di $\mathbb{R}^4$.
2. Per ogni vettore della base $\mathbf{u}$, calcola $dH_z(\mathbf{u}) = J\mathbf{u}$, dove $J$ è la matrice jacobiana $3 \times 4$ della formula polinomiale @eq:sie-hopf su $\mathbb{R}^4$, trovata con le differenze centrali con passo $h$ come nell'@alg:tgt-pushforward.
3. Metti i tre risultati come colonne di una matrice $3 \times 3$, e calcola i suoi valori singolari con l'@alg:sie-rank.

In uscita: la matrice di $dH_z$ e i suoi valori singolari.
:::

```go file=examples/G4/rank/rank.go region=hopf
// Hopf returns the Hopf map of the point (z1, z2) of S^3 in C^2: the point (2 z1 conj(z2), |z1|^2 - |z2|^2) of
// S^2 in C x R = R^3.
func Hopf(z1, z2 complex128) [3]float64 {
    w := 2 * z1 * cmplx.Conj(z2)
    a, b := cmplx.Abs(z1), cmplx.Abs(z2)
    return [3]float64{real(w), imag(w), a*a - b*b}
}

// HopfReal is the Hopf map as a map from R^4 to R^3, with z1 = x0 + i x1 and z2 = x2 + i x3. Its formula makes
// sense on all of R^4, so tangent.Jacobian can differentiate it.
func HopfReal(x []float64) []float64 {
    p := Hopf(complex(x[0], x[1]), complex(x[2], x[3]))
    return p[:]
}

// Fibre returns the point e^{it} (z1, z2) of the fibre of the Hopf map through (z1, z2).
func Fibre(z1, z2 complex128, t float64) (complex128, complex128) {
    e := cmplx.Exp(complex(0, t))
    return e * z1, e * z2
}

// TangentBasis returns an orthonormal basis of the tangent space of S^3 at (z1, z2), as vectors of R^4: the
// direction i z of the fibre, then w = (-conj(z2), conj(z1)) and i w, which span the complex line orthogonal to z.
func TangentBasis(z1, z2 complex128) [3][]float64 {
    vec := func(a, b complex128) []float64 { return []float64{real(a), imag(a), real(b), imag(b)} }
    w1, w2 := -cmplx.Conj(z2), cmplx.Conj(z1)
    return [3][]float64{vec(1i*z1, 1i*z2), vec(w1, w2), vec(1i*w1, 1i*w2)}
}

// HopfDifferential returns the 3 x 3 matrix of dH at (z1, z2) in the basis TangentBasis of the tangent space of
// S^3 and the standard basis of R^3.
func HopfDifferential(z1, z2 complex128) [][]float64 {
    x := []float64{real(z1), imag(z1), real(z2), imag(z2)}
    basis := TangentBasis(z1, z2)
    out := make([][]float64, 3)
    for i := range out {
        out[i] = make([]float64, 3)
    }
    for j, v := range basis {
        col := tangent.Pushforward(HopfReal, x, v, 1e-6)
        for i := 0; i < 3; i++ {
            out[i][j] = col[i]
        }
    }
    return out
}
```

In $200$ punti casuali di $S^3$ i test trovano $|H(z)| = 1$ entro $10^{-12}$, trovano $H$ costante lungo la fibra $e^{it}z$, e trovano i valori singolari $2, 2, 0$ entro $10^{-6}$. Quindi il rango è $2$ in ogni punto, come afferma la @prop:sie-hopf-map.

::: check chk:sie-submersions
1. Calcola $H(1/\sqrt{2}, i/\sqrt{2})$.
2. La proiezione $\mathbb{R}^2 \to \mathbb{R}$, $(x, y) \mapsto x$, ristretta alla circonferenza $S^1$, è una submersione?
3. Usa la @prop:sie-open-map per dimostrare che $S^2$ non ha submersioni su $S^1 \times \mathbb{R}$.
:::
