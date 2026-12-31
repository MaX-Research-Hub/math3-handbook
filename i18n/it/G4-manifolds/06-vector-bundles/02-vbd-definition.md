---
title: Fibrati vettoriali
source: content/G4-manifolds/06-vector-bundles/02-vbd-definition.md
source_hash: "9a6adb0e"
translator: agent
reviewed_by: ""
---

La definizione richiede le due caratteristiche della @sec:vbd-pictures: uno spazio vettoriale sopra ogni punto e una struttura prodotto sopra aperti piccoli che rispetti le operazioni.

::: definition def:vbd-vector-bundle (Fibrato vettoriale)
Sia $M$ una varietà liscia e $k \ge 0$ un intero. Un **fibrato vettoriale** liscio di rango $k$ su $M$ è una varietà liscia $E$ con un'applicazione liscia suriettiva $\pi \colon E \to M$ tale che:

1. ogni fibra $E_p = \pi^{-1}(p)$ è uno spazio vettoriale reale di dimensione $k$;
2. ogni punto di $M$ ha un intorno aperto $U$ con un diffeomorfismo $\Phi \colon \pi^{-1}(U) \to U \times \mathbb{R}^k$ che manda ogni fibra $E_p$, $p \in U$, su $\{ p \} \times \mathbb{R}^k$ mediante un isomorfismo lineare.

La varietà $E$ è lo spazio totale, $M$ è la base e $\pi$ è la proiezione. Un fibrato di rango $1$ è un fibrato in rette.
:::

::: lean def:vbd-vector-bundle
:::

::: definition def:vbd-trivialization (Banalizzazione locale)
Un'applicazione $\Phi$ come nella condizione 2 della @def:vbd-vector-bundle è una **banalizzazione locale** di $E$ su $U$. Scrivi $\Phi(\xi) = (\pi(\xi), \Phi_p(\xi))$ per $\xi \in E_p$, così che $\Phi_p \colon E_p \to \mathbb{R}^k$ sia un isomorfismo lineare. Una banalizzazione locale su tutto $M$ è una banalizzazione globale.
:::

::: lean def:vbd-trivialization
:::

La @fig:vbd-trivialization disegna due banalizzazioni locali di un fibrato in rette su intervalli sovrapposti.

::: figure fig:vbd-trivialization {fig=g4-vbd-trivialization width=1.0}
Un fibrato in rette su un intervallo $U_\alpha \cup U_\beta$, disegnato come una striscia di rette. (a) La banalizzazione $\Phi_\alpha$ su $U_\alpha$ rende le rette sopra $U_\alpha$ verticali e segna le altezze $\pm 1$. (b) La banalizzazione $\Phi_\beta$ su $U_\beta$ fa lo stesso con altri segni. (c) Sull'intersezione, l'altezza in $\Phi_\alpha$ è $g_{\alpha\beta}(p)$ volte l'altezza in $\Phi_\beta$, e il fattore $g_{\alpha\beta}(p)$ varia con $p$.
:::

## Primi esempi

::: example ex:vbd-product (Fibrati prodotto)
$M \times \mathbb{R}^k$ con $\pi(p, v) = p$ è un fibrato di rango $k$, con l'identità come banalizzazione globale. Il cilindro $E_0$ dell'@ex:vbd-cylinder è il caso $M = S^1$, $k = 1$.
:::

::: example ex:vbd-tangent (Il fibrato tangente e il fibrato cotangente)
Sia $M$ una varietà liscia di dimensione $n$ e $(U, \varphi) = (x^i)$ una carta liscia. L'applicazione
$$ \Phi \Big( p, \sum_{i=1}^n v^i \frac{\partial}{\partial x^i}\Big|_p \Big) = \big( p, \, (v^1, \dots, v^n) \big) $$ {#eq:vbd-tangent-trivialization}
manda $\pi^{-1}(U) \subseteq TM$ su $U \times \mathbb{R}^n$, ed è lineare su ogni spazio tangente. Composta con $\varphi \times \mathrm{id}$, è la carta naturale @eq:tgt-natural-chart di $TM$, quindi è un diffeomorfismo. Quindi $TM$ è un fibrato vettoriale di rango $n$ per il @thm:tgt-tangent-bundle, e ogni carta fornisce una banalizzazione locale. Allo stesso modo, le componenti $(\xi_1, \dots, \xi_n)$ di $\sum_i \xi_i \, dx^i|_p$ forniscono banalizzazioni locali di $T^*M$ (@def:tgt-cotangent-bundle).
:::

Il nastro di Möbius $E_1$ ha le banalizzazioni locali @eq:vbd-mobius-chart, ma non è ancora una varietà liscia. La @prop:vbd-mobius qui sotto la rende tale mediante una costruzione generale.

## Funzioni di transizione

Due banalizzazioni locali su insiemi che si intersecano confrontano la stessa fibra con $\mathbb{R}^k$ in due modi. Scrivi $\mathrm{GL}(k, \mathbb{R})$ per il gruppo delle matrici reali invertibili $k \times k$, un aperto di $\mathbb{R}^{k^2}$.

::: definition def:vbd-transition (Funzione di transizione)
Siano $\Phi_\alpha$ e $\Phi_\beta$ banalizzazioni locali di $E$ su $U_\alpha$ e $U_\beta$. Per $p \in U_\alpha \cap U_\beta$ l'applicazione $\Phi_{\alpha, p} \circ \Phi_{\beta, p}^{-1}$ è un isomorfismo lineare di $\mathbb{R}^k$. La sua matrice $g_{\alpha\beta}(p)$ è definita da
$$ \Phi_\alpha \circ \Phi_\beta^{-1}(p, v) = \big( p, \, g_{\alpha\beta}(p) \, v \big) , \qquad p \in U_\alpha \cap U_\beta , \ v \in \mathbb{R}^k . $$ {#eq:vbd-transition}
L'applicazione $g_{\alpha\beta} \colon U_\alpha \cap U_\beta \to \mathrm{GL}(k, \mathbb{R})$ è la **funzione di transizione** da $\Phi_\beta$ a $\Phi_\alpha$.
:::

::: lean def:vbd-transition
:::

La funzione di transizione è liscia. La sua colonna $j$ in $p$ è la seconda componente di $\Phi_\alpha \circ \Phi_\beta^{-1}(p, \mathbf{e}_j)$, una funzione liscia di $p$.

::: example ex:vbd-tangent-transition (Le funzioni di transizione di TM)
Siano $(U_\alpha, (x^i))$ e $(U_\beta, (\tilde{x}^j))$ carte, con le banalizzazioni @eq:vbd-tangent-trivialization. Per l'@eq:tgt-change-components le componenti $v^i$ nella carta $\tilde{x}$ diventano $\sum_i (\partial x^j/\partial \tilde{x}^i) \, v^i$ nella carta $x$. Quindi la funzione di transizione $g_{\alpha\beta}(p)$ di $TM$ è la matrice jacobiana di $\varphi_\alpha \circ \varphi_\beta^{-1}$ in $\varphi_\beta(p)$. Per $T^*M$ è l'inversa della trasposta di questa matrice, per l'@eq:tgt-covector-change.
:::

Per $TS^2$ con le carte stereografiche $\varphi_N$ e $\varphi_S$, la transizione da $\varphi_N$ a $\varphi_S$ è la jacobiana dell'inversione @eq:smf-inversion. Con $\mathbf{u} = \varphi_N(p)$, è
$$ g_{SN}(p) = D\Big( \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} \Big) = \frac{1}{\lVert \mathbf{u} \rVert^4} \big( \lVert \mathbf{u} \rVert^2 I - 2 \mathbf{u}\mathbf{u}^{\mathsf T} \big) . $$ {#eq:vbd-ts2-transition}
Sull'equatore $\lVert \mathbf{u} \rVert = 1$ questa è $I - 2\mathbf{u}\mathbf{u}^{\mathsf T}$, la riflessione rispetto alla retta ortogonale a $\mathbf{u}$. La @sec:vbd-clutching ne ricava un numero di avvolgimento.

## La condizione di cociclo

::: theorem thm:vbd-cocycle (Funzioni di transizione e la condizione di cociclo)
1. Sia $(\Phi_\alpha)$ un sistema di banalizzazioni locali di un fibrato vettoriale di rango $k$ sugli insiemi $U_\alpha$, con funzioni di transizione $g_{\alpha\beta}$. Allora $g_{\alpha\alpha}(p) = I$ per $p \in U_\alpha$, e
$$ g_{\alpha\beta}(p) \, g_{\beta\gamma}(p) = g_{\alpha\gamma}(p) , \qquad p \in U_\alpha \cap U_\beta \cap U_\gamma . $$ {#eq:vbd-cocycle}
2. Viceversa, sia $(U_\alpha)$ un ricoprimento aperto di una varietà liscia $n$-dimensionale $M$, e siano $g_{\alpha\beta} \colon U_\alpha \cap U_\beta \to \mathrm{GL}(k, \mathbb{R})$ applicazioni lisce con $g_{\alpha\alpha} = I$ e l'@eq:vbd-cocycle. Allora esiste un fibrato vettoriale $\pi \colon E \to M$ di rango $k$ con banalizzazioni locali $\Phi_\alpha$ sugli $U_\alpha$ le cui funzioni di transizione sono le applicazioni $g_{\alpha\beta}$.
:::

::: lean thm:vbd-cocycle
:::

La regola @eq:vbd-cocycle è la **condizione di cociclo**, e una famiglia $(g_{\alpha\beta})$ che la soddisfa è un cociclo. Con $\gamma = \alpha$ dà $g_{\alpha\beta} \, g_{\beta\alpha} = I$, quindi $g_{\beta\alpha}(p) = g_{\alpha\beta}(p)^{-1}$.

::: proof
1. $\Phi_\alpha \circ \Phi_\alpha^{-1}$ è l'identità, e $(\Phi_\alpha \circ \Phi_\beta^{-1}) \circ (\Phi_\beta \circ \Phi_\gamma^{-1}) = \Phi_\alpha \circ \Phi_\gamma^{-1}$ su $U_\alpha \cap U_\beta \cap U_\gamma$. Confronta le matrici nei due membri.

2. Sulle terne $(\alpha, p, v)$ con $p \in U_\alpha$ e $v \in \mathbb{R}^k$, poni $(\beta, p, w) \sim (\alpha, p, g_{\alpha\beta}(p) w)$. Questa relazione è riflessiva poiché $g_{\alpha\alpha} = I$, simmetrica poiché $g_{\beta\alpha} = g_{\alpha\beta}^{-1}$, e transitiva per l'@eq:vbd-cocycle. Sia $E$ l'insieme delle classi $[\alpha, p, v]$, e $\pi[\alpha, p, v] = p$. La fibra $E_p$ è uno spazio vettoriale per ogni $\alpha$ con $p \in U_\alpha$, mediante $[\alpha, p, v] + [\alpha, p, w] = [\alpha, p, v + w]$. Questo non dipende da $\alpha$, poiché $g_{\alpha\beta}(p)$ è lineare.

Per ogni $\alpha$ e ogni carta $(V, \varphi)$ di $M$ con $V \subseteq U_\alpha$, poni $\psi[\alpha, p, v] = (\varphi(p), v)$ su $\pi^{-1}(V)$. Verifichiamo le condizioni del @thm:smf-chart-lemma per queste applicazioni in $\mathbb{R}^{n + k}$. Ognuna $\psi$ è iniettiva sull'aperto $\varphi(V) \times \mathbb{R}^k$. L'immagine di un'intersezione è $\varphi(V \cap V') \times \mathbb{R}^k$, che è aperto. Per un'altra applicazione $\psi'$ di questo tipo, con $V' \subseteq U_\beta$, la transizione è
$$ \psi' \circ \psi^{-1}(\mathbf{x}, v) = \big( \varphi' \circ \varphi^{-1}(\mathbf{x}), \ g_{\beta\alpha}(\varphi^{-1}(\mathbf{x})) \, v \big) , $$
che è liscia. Una quantità numerabile di questi $V$ ricopre $M$, poiché $M$ è a base numerabile. Due punti di $E$ nella stessa fibra appartengono a un unico dominio, e due punti in fibre diverse appartengono alle controimmagini di insiemi $V$ disgiunti, poiché $M$ è di Hausdorff. Quindi $E$ è una varietà liscia di dimensione $n + k$.

In queste carte, $\pi$ è $(\mathbf{x}, v) \mapsto \mathbf{x}$ seguita da $\varphi^{-1}$, quindi è liscia. L'applicazione $\Phi_\alpha[\alpha, p, v] = (p, v)$ è una biiezione di $\pi^{-1}(U_\alpha)$ su $U_\alpha \times \mathbb{R}^k$, lineare sulle fibre. Nelle carte è l'identità, quindi è un diffeomorfismo. Infine $\Phi_\alpha \circ \Phi_\beta^{-1}(p, w) = \Phi_\alpha[\beta, p, w] = \Phi_\alpha[\alpha, p, g_{\alpha\beta}(p) w] = (p, g_{\alpha\beta}(p) w)$.
:::

Per $TM$ la condizione di cociclo è la regola della catena: la jacobiana di $\varphi_\alpha \circ \varphi_\gamma^{-1}$ è il prodotto delle jacobiane di $\varphi_\alpha \circ \varphi_\beta^{-1}$ e $\varphi_\beta \circ \varphi_\gamma^{-1}$. Possiamo verificarla numericamente su $TS^2$. Oltre a $\varphi_N$ e $\varphi_S$, la sfera ha sei carte date da grafici: sull'emisfero dove la coordinata $x^i$ ha segno fisso, si elimina quella coordinata.

::: algorithm alg:vbd-cocycle (La condizione di cociclo per TS^2)
In ingresso: tre carte $a$, $b$, $c$ di $S^2$, ognuna data da una formula $\varphi$ liscia su un aperto di $\mathbb{R}^3$, con la sua inversa $\psi$; un punto $p$ del loro dominio comune.

1. Per due delle carte, calcola $g_{ba}(p) = D\varphi_b(p) \, D\psi_a(\varphi_a(p))$, prodotto di una matrice $2 \times 3$ e di una $3 \times 2$. Per la regola della catena questa è la jacobiana di $\varphi_b \circ \psi_a$ in $\varphi_a(p)$.
2. Calcola $g_{ca}(p)$, $g_{cb}(p)$ e $g_{ba}(p)$ in questo modo.

In uscita: l'elemento di modulo massimo di $\lvert g_{ca}(p) - g_{cb}(p) \, g_{ba}(p) \rvert$, che il @thm:vbd-cocycle afferma essere $0$.
:::

```go file=examples/G4/bundle/bundle.go region=cocycle
// Chart is a chart of S^2 with the derivatives that the transition functions of TS^2 need. Phi is the chart, given
// by a formula that is smooth on an open set of R^3, and DPhi is the 2 by 3 matrix of its derivative there. Psi is
// the inverse of the chart, and DPsi the 3 by 2 matrix of its derivative, whose columns span the tangent plane.
type Chart struct {
    Name string
    In   func(p Vec3) bool
    Phi  func(p Vec3) Vec2
    Psi  func(u Vec2) Vec3
    DPhi func(p Vec3) [2][3]float64
    DPsi func(u Vec2) [3][2]float64
}

// North is the stereographic chart (x, y)/(1 - z) from the north pole, defined off the north pole.
var North = Chart{
    Name: "N",
    In:   func(p Vec3) bool { return p[2] < 1-1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 - p[2]), p[1] / (1 - p[2])} },
    Psi: func(u Vec2) Vec3 {
        s := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (s + 1), 2 * u[1] / (s + 1), (s - 1) / (s + 1)}
    },
    DPhi: func(p Vec3) [2][3]float64 {
        d := 1 - p[2]
        return [2][3]float64{{1 / d, 0, p[0] / (d * d)}, {0, 1 / d, p[1] / (d * d)}}
    },
    DPsi: func(u Vec2) [3][2]float64 { return stereoInvD(u, 1) },
}

// South is the stereographic chart (x, y)/(1 + z) from the south pole, defined off the south pole.
var South = Chart{
    Name: "S",
    In:   func(p Vec3) bool { return p[2] > -1+1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 + p[2]), p[1] / (1 + p[2])} },
    Psi: func(u Vec2) Vec3 {
        s := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (s + 1), 2 * u[1] / (s + 1), (1 - s) / (s + 1)}
    },
    DPhi: func(p Vec3) [2][3]float64 {
        d := 1 + p[2]
        return [2][3]float64{{1 / d, 0, -p[0] / (d * d)}, {0, 1 / d, -p[1] / (d * d)}}
    },
    DPsi: func(u Vec2) [3][2]float64 { return stereoInvD(u, -1) },
}

// stereoInvD is the derivative of u -> (2u, e(|u|^2 - 1))/(|u|^2 + 1), the inverse of North for e = 1 and of
// South for e = -1.
func stereoInvD(u Vec2, e float64) [3][2]float64 {
    s := u[0]*u[0] + u[1]*u[1]
    q := (s + 1) * (s + 1)
    var d [3][2]float64
    for j := 0; j < 2; j++ {
        for i := 0; i < 2; i++ {
            d[i][j] = -4 * u[i] * u[j] / q
        }
        d[j][j] += 2 / (s + 1)
        d[2][j] = e * 4 * u[j] / q
    }
    return d
}

// Graph returns the graph chart of the hemisphere where the coordinate i has the sign s (1 or -1): it drops the
// coordinate i, and its inverse puts back s*sqrt(1 - |u|^2) in that place.
func Graph(i int, s float64) Chart {
    keep := [2]int{(i + 1) % 3, (i + 2) % 3}
    if keep[0] > keep[1] {
        keep[0], keep[1] = keep[1], keep[0]
    }
    var dphi [2][3]float64
    dphi[0][keep[0]], dphi[1][keep[1]] = 1, 1
    name := []string{"x", "y", "z"}[i] + map[bool]string{true: "+", false: "-"}[s > 0]
    return Chart{
        Name: name,
        In:   func(p Vec3) bool { return s*p[i] > 1e-9 },
        Phi:  func(p Vec3) Vec2 { return Vec2{p[keep[0]], p[keep[1]]} },
        Psi: func(u Vec2) Vec3 {
            var p Vec3
            p[keep[0]], p[keep[1]] = u[0], u[1]
            p[i] = s * math.Sqrt(1-u[0]*u[0]-u[1]*u[1])
            return p
        },
        DPhi: func(Vec3) [2][3]float64 { return dphi },
        DPsi: func(u Vec2) [3][2]float64 {
            var d [3][2]float64
            d[keep[0]][0], d[keep[1]][1] = 1, 1
            r := math.Sqrt(1 - u[0]*u[0] - u[1]*u[1])
            d[i][0], d[i][1] = -s*u[0]/r, -s*u[1]/r
            return d
        },
    }
}

// Transition returns the transition function g_ba(p) of TS^2 at a point p of the overlap of the charts a and b:
// the Jacobian matrix of Phi_b o Psi_a at Phi_a(p), as the product DPhi_b(p) DPsi_a(Phi_a(p)) by the chain rule.
// It sends the components of a tangent vector in the chart a to its components in the chart b.
func Transition(a, b Chart, p Vec3) Mat2 {
    db, da := b.DPhi(p), a.DPsi(a.Phi(p))
    var g Mat2
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            for k := 0; k < 3; k++ {
                g[i][j] += db[i][k] * da[k][j]
            }
        }
    }
    return g
}

// Mul returns the product AB.
func Mul(A, B Mat2) Mat2 {
    var C Mat2
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            C[i][j] = A[i][0]*B[0][j] + A[i][1]*B[1][j]
        }
    }
    return C
}

// CocycleDefect returns the largest entry of |g_ca(p) - g_cb(p) g_ba(p)| at a point p of the three charts, which
// the cocycle condition says is 0.
func CocycleDefect(a, b, c Chart, p Vec3) float64 {
    lhs, rhs := Transition(a, c, p), Mul(Transition(b, c, p), Transition(a, b, p))
    d := 0.0
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            d = math.Max(d, math.Abs(lhs[i][j]-rhs[i][j]))
        }
    }
    return d
}

// InversionJacobian is the closed form of the transition from North to South, the Jacobian of u -> u/|u|^2:
// (|u|^2 I - 2 u u^T)/|u|^4.
func InversionJacobian(u Vec2) Mat2 {
    s := u[0]*u[0] + u[1]*u[1]
    var g Mat2
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            g[i][j] = -2 * u[i] * u[j] / (s * s)
        }
        g[i][i] += 1 / s
    }
    return g
}
```

Il test `TestCocycle` campiona $1000$ punti casuali su ognuna delle intersezioni triple delle carte date da grafici $x^+, y^+, z^+$, di $x^-, y^+, z^-$ e di $z^-, x^+, y^-$, e di $\varphi_N, \varphi_S$ e $x^+$. Gli scarti massimi sono circa $4 \times 10^{-14}$, $6 \times 10^{-14}$, $5 \times 10^{-14}$ e $5 \times 10^{-15}$, errori di arrotondamento. Il prodotto nell'ordine sbagliato, $g_{ba} \, g_{cb}$, si scosta da $g_{ca}$ di più di $10^{-3}$ in un punto di test. Il test `TestStereographicTransition` verifica $g_{SN}$ rispetto alla forma chiusa @eq:vbd-ts2-transition.

## Omomorfismi di fibrati

::: definition def:vbd-bundle-map (Omomorfismo di fibrati)
Siano $\pi \colon E \to M$ e $\pi' \colon E' \to M'$ fibrati vettoriali. Un **omomorfismo di fibrati** sopra un'applicazione liscia $f \colon M \to M'$ è un'applicazione liscia $F \colon E \to E'$ con $\pi' \circ F = f \circ \pi$ che è lineare su ogni fibra, come applicazione $E_p \to E'_{f(p)}$. Quando $M' = M$ e $f = \mathrm{id}$, è un omomorfismo di fibrati su $M$. Un isomorfismo di fibrati è un omomorfismo di fibrati su $M$ la cui inversa è anch'essa un omomorfismo di fibrati. I fibrati isomorfi si scrivono $E \cong E'$.
:::

::: lean def:vbd-bundle-map
:::

In banalizzazioni locali su $U$, un omomorfismo di fibrati su $M$ ha la forma $(p, v) \mapsto (p, A(p) v)$ per un'applicazione liscia $A$ da $U$ alle matrici $k' \times k$.

::: lemma lem:vbd-fibrewise-iso (Isomorfismi sulle fibre) {lean="none: this library has not stated it yet"}
Un omomorfismo di fibrati $F \colon E \to E'$ su $M$ che è un isomorfismo lineare su ogni fibra è un isomorfismo di fibrati.
:::

::: proof
$F$ è una biiezione, e la sua inversa è lineare su ogni fibra. Vicino a ogni punto scegli banalizzazioni locali $\Phi$ di $E$ e $\Phi'$ di $E'$ su un insieme $U$. Allora $\Phi' \circ F \circ \Phi^{-1}(p, v) = (p, A(p) v)$ con $A(p)$ invertibile, e $\Phi \circ F^{-1} \circ \Phi'^{-1}(p, w) = (p, A(p)^{-1} w)$. Gli elementi di $A(p)^{-1}$ sono lisci per la regola di Cramer, quindi $F^{-1}$ è liscia.
:::

Due cocicli su uno stesso ricoprimento danno fibrati isomorfi quando $g'_{\alpha\beta} = \lambda_\alpha \, g_{\alpha\beta} \, \lambda_\beta^{-1}$ per applicazioni lisce $\lambda_\alpha \colon U_\alpha \to \mathrm{GL}(k, \mathbb{R})$: le applicazioni $[\alpha, p, v] \mapsto [\alpha, p, \lambda_\alpha(p) v]$ si incollano in un isomorfismo. Un fibrato $E$ con banalizzazioni $\Phi_\alpha$ è isomorfo al fibrato che il @thm:vbd-cocycle costruisce dalle sue funzioni di transizione, mediante $\xi \mapsto [\alpha, \pi(\xi), \Phi_{\alpha, \pi(\xi)}(\xi)]$. Quel fibrato è quindi unico a meno di isomorfismo.

::: proposition prop:vbd-mobius (Il fibrato di Möbius) {lean="none: this library has not stated it yet"}
Ricopri $S^1$ con $U_1 = S^1 \setminus \{ (1, 0) \}$ e $U_2 = S^1 \setminus \{ (-1, 0) \}$. La loro intersezione è l'unione della semicirconferenza superiore aperta $A$ e della semicirconferenza inferiore aperta $B$. Sia
$$ g_{12} = 1 \ \text{su } A , \qquad g_{12} = -1 \ \text{su } B , $$ {#eq:vbd-mobius-cocycle}
con $g_{21} = g_{12}^{-1} = g_{12}$ e $g_{11} = g_{22} = 1$. Questo è un cociclo e il suo fibrato è il nastro di Möbius $E_1$: le applicazioni @eq:vbd-mobius-chart per $t_0 = 0$ e $t_0 = -\pi$ sono banalizzazioni locali con questa funzione di transizione. Il cociclo costante $1$ dà il cilindro $E_0$. I due fibrati non sono isomorfi.
:::

::: proof
Con due insiemi, ogni terna di indici ha un indice ripetuto, e l'@eq:vbd-cocycle si riduce a $g_{12} g_{21} = 1$, che vale. Siano $\Phi_1$ e $\Phi_2$ le applicazioni @eq:vbd-mobius-chart per $t_0 = 0$ e $t_0 = -\pi$, su $U_1$ e $U_2$. Un punto $[t, v]$ sopra $A$ ha un angolo $t \in (0, \pi)$, che appartiene a tutti e due gli intervalli $(0, 2\pi)$ e $(-\pi, \pi)$, quindi $\Phi_1$ e $\Phi_2$ danno tutti e due l'altezza $v$, e $g_{12} = 1$. Un punto sopra $B$ ha angolo $t \in (\pi, 2\pi)$ per $\Phi_1$. Per $\Phi_2$ bisogna scriverlo come $[t - 2\pi, -v]$, con $t - 2\pi \in (-\pi, 0)$. Quindi $\Phi_1 \circ \Phi_2^{-1}(p, w) = (p, -w)$, e $g_{12} = -1$. Diamo a $E_1$ la struttura liscia del fibrato del @thm:vbd-cocycle, con la biiezione che manda $[t, v]$ in $[i, p, \Phi_{i, p}[t, v]]$ per $p \in U_i$. Le banalizzazioni $(p, v) \mapsto (p, v)$ su $U_1$ e $U_2$ hanno funzione di transizione $1$, quindi il cociclo costante dà $E_0$. Un isomorfismo $E_0 \to E_1$ manderebbe la sezione $(p, 1)$ in una sezione di $E_1$ priva di zeri, cosa che l'@ex:vbd-mobius-section esclude.
:::

La @fig:vbd-mobius-cocycle mostra l'incollamento: due strisce, una sopra ogni arco, incollate direttamente su $A$ e con un ribaltamento su $B$.

::: figure fig:vbd-mobius-cocycle {fig=g4-vbd-mobius-cocycle width=1.0}
Il nastro di Möbius dal cociclo @eq:vbd-mobius-cocycle. (a) Le strisce $U_1 \times \mathbb{R}$ e $U_2 \times \mathbb{R}$ come due rettangoli sugli archi di angoli $(0, 2\pi)$ e $(-\pi, \pi)$. Sopra la semicirconferenza superiore $A$ le altezze coincidono. Sopra la semicirconferenza inferiore $B$ l'altezza $v$ di una striscia è incollata all'altezza $-v$ dell'altra. (b) Il nastro risultante, con le altezze segnate del riquadro (a).
:::

::: check chk:vbd-definition
1. Siano $\Phi_\alpha$ e $\Phi_\beta$ banalizzazioni di un fibrato in rette su $U$ con $\Phi_\beta = 2\Phi_\alpha$ in ogni fibra. Quanto vale $g_{\alpha\beta}$?
2. Calcola $g_{SN}$ dell'@eq:vbd-ts2-transition in $\mathbf{u} = (2, 0)$ e verifica che il suo determinante sia $-1/\lVert \mathbf{u} \rVert^4$.
3. Sul ricoprimento della @prop:vbd-mobius, sia $g_{12} = -1$ su $A$ e $g_{12} = 1$ su $B$. Quale fibrato è questo?
:::
