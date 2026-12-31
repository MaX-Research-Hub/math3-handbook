---
title: Distribuzioni involutive
source: content/G4-manifolds/11-frobenius/02-frb-involutive.md
source_hash: "3d27a715"
translator: agent
reviewed_by: ""
---

I piani orizzontali hanno come riferimento $\partial/\partial x$, $\partial/\partial y$, e la parentesi di questi due campi è $0$. I piani $\ker(dz - y \, dx)$ hanno come riferimento $X$, $Y$ dell'@eq:frb-contact-frame. Per l'@eq:vff-bracket-coordinates, $[X, Y] = DY \, X - DX \, Y = -\partial/\partial z$, poiché $Y$ è costante e $X$ cresce di $\partial/\partial z$ lungo $Y$. La parentesi esce dai piani. Questa sezione mostra che l'ostacolo è proprio questo.

## Varietà integrali

::: definition def:frb-integral-manifold (Varietà integrale)
Sia $\mathcal{D}$ una distribuzione su $M$. Una **varietà integrale** di $\mathcal{D}$ è una sottovarietà immersa $S \subseteq M$ (@def:sie-immersed-submanifold) con $T_pS = \mathcal{D}_p$ in ogni $p \in S$.
:::

::: lean def:frb-integral-manifold
:::

Qui $T_pS$ è l'immagine dello spazio tangente di $S$ con il differenziale dell'inclusione. I piani $z = c$ sono varietà integrali di $\ker dz$, e le sfere centrate in $0$ sono varietà integrali dei piani $p^\perp$. Per un campo di rette, le immagini delle curve integrali di un riferimento locale sono varietà integrali.

::: definition def:frb-integrable (Distribuzione integrabile)
Una distribuzione $\mathcal{D}$ su $M$ è una **distribuzione integrabile** quando ogni punto di $M$ appartiene a una varietà integrale di $\mathcal{D}$.
:::

::: lean def:frb-integrable
:::

::: definition def:frb-involutive (Distribuzione involutiva)
Una distribuzione $\mathcal{D}$ su $M$ è **involutiva** quando per ogni insieme aperto $U$ e per ogni coppia di campi $X$, $Y$ che appartengono a $\mathcal{D}$ su $U$, la parentesi $[X, Y]$ appartiene a $\mathcal{D}$ su $U$.
:::

::: lean def:frb-involutive
:::

Basta controllare un riferimento locale $X_1, \dots, X_k$ vicino a ogni punto. Ogni campo in $\mathcal{D}$ è $\sum_i f^i X_i$ vicino al punto. Per la parte 3 del @thm:vff-bracket-jacobi,
$$ [f X_i, g X_j] = fg \, [X_i, X_j] + f \, (X_i g) \, X_j - g \, (X_j f) \, X_i , $$
e gli ultimi due termini appartengono a $\mathcal{D}$. Quindi $\mathcal{D}$ è involutiva quando ogni $[X_i, X_j]$ appartiene a $\mathcal{D}$. Per i piani $\ker(dz - y \, dx)$ la parentesi $-\partial/\partial z$ non vi appartiene, quindi non sono involutivi. Per i piani $p^\perp$ le parentesi dei campi di rotazione sono campi di rotazione, per l'@eq:vff-rotation-brackets, quindi sono involutivi.

::: theorem thm:frb-integrable-involutive (Integrabile implica involutiva) {lean="none: this library has distributions, integral manifolds and involutive distributions, but not this result"}
Ogni distribuzione integrabile è involutiva.
:::

::: proof
Siano $X$ e $Y$ campi in $\mathcal{D}$ su $U$, sia $p \in U$ e sia $S$ una varietà integrale per $p$ con inclusione $\iota$. Per il teorema del rango (@thm:sie-rank-theorem) esistono carte $(V, (s^i))$ di $S$ in $p$ e $(W, (x^i))$ di $M$ in $p$ tali che $\iota(s^1, \dots, s^k) = (s^1, \dots, s^k, 0, \dots, 0)$. Restringile in modo che $\iota(V) \subseteq U \cap W$.

Su $\iota(V)$ il campo $X$ è tangente a $S$, quindi le sue componenti $X^{k+1}, \dots, X^n$ vi sono nulle. Così $\tilde{X} = \sum_{i \le k} X^i(s, 0) \, \partial/\partial s^i$ è un campo liscio su $V$ con $d\iota(\tilde{X}) = X \circ \iota$. Cioè $\tilde{X}$ è $\iota$-correlato a $X$, e allo stesso modo un campo $\tilde{Y}$ è $\iota$-correlato a $Y$. Per la parte 4 del @thm:vff-bracket-jacobi, $[\tilde{X}, \tilde{Y}]$ è $\iota$-correlato a $[X, Y]$. Quindi $[X, Y]_p = d\iota_p\big( [\tilde{X}, \tilde{Y}]_p \big) \in T_pS = \mathcal{D}_p$.
:::

Quindi i piani $\ker(dz - y \, dx)$ non hanno varietà integrali per nessun punto, come la @sec:frb-plane-fields ha dimostrato direttamente. La @fig:frb-bracket-gap confronta i due casi con lo scarto dei quattro flussi della @prop:vff-bracket-gap. Per il riferimento di contatto i quattro flussi da $0$ danno esattamente $(0, 0, -t^2) = t^2 [X, Y]$.

::: figure fig:frb-bracket-gap {fig=g4-frb-bracket-gap width=1.0}
Lo scarto dei quattro flussi. (a) I campi di rotazione $L_z$ e $L_x$ appartengono ai piani $p^\perp$. I loro quattro flussi da un punto della sfera unitaria restano sulla sfera, e lo scarto è quasi tangente alla sfera. (b) I campi $X$ e $Y$ dell'@eq:frb-contact-frame. I flussi di $X$, $Y$, $-X$, $-Y$ per il tempo $t$ da $0$ terminano in $(0, 0, -t^2)$, proprio sotto il punto di partenza e fuori da ogni superficie per $0$ tangente a $X$ e $Y$.
:::

## Il test con le forme

::: proposition prop:frb-form-criterion (Il criterio delle forme) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
Sia $M$ di dimensione $n \ge 2$ e sia $\theta$ una $1$-forma su $M$ mai nulla. Allora $\ker\theta$ è involutiva se e solo se $\theta \wedge d\theta = 0$. Questo vale se e solo se, vicino a ogni punto, $d\theta = \beta \wedge \theta$ per una $1$-forma $\beta$.
:::

::: proof
Siano $X$ e $Y$ in $\ker\theta$. Per la formula invariante, l'@eq:dfm-invariant-formula,
$$ d\theta(X, Y) = X\big( \theta(Y) \big) - Y\big( \theta(X) \big) - \theta([X, Y]) = -\theta([X, Y]) . $$
Ogni vettore di $\ker\theta_p$ è il valore in $p$ di un campo in $\ker\theta$, una combinazione a coefficienti costanti del riferimento dell'@eq:frb-kernel-frame. Quindi $\ker\theta$ è involutiva se e solo se $d\theta_p$ si annulla su $\ker\theta_p \times \ker\theta_p$ in ogni $p$.

Il resto è algebra lineare in un punto. Scegli una base $e_1, \dots, e_n$ di $T_pM$ con $e_1, \dots, e_{n-1}$ in $\ker\theta_p$, e siano $e^1, \dots, e^n$ la base duale, scalata in modo che $\theta_p = e^n$. Scrivi
$$ d\theta_p = \sum_{i < j < n} c_{ij} \, e^i \wedge e^j + \sum_{i < n} b_i \, e^i \wedge e^n . $$
Allora $d\theta_p$ si annulla su $\ker\theta_p$ esattamente quando tutti i $c_{ij} = 0$. Inoltre $\theta_p \wedge d\theta_p = \sum_{i < j < n} c_{ij} \, e^n \wedge e^i \wedge e^j$, e queste $3$-forme sono indipendenti. Quindi $\theta \wedge d\theta = 0$ in $p$ esattamente quando tutti i $c_{ij} = 0$. Allora $d\theta = \beta \wedge \theta$ con $\beta = \sum b_i e^i$, e un riferimento locale invece di una base rende $\beta$ liscio. Viceversa $d\theta = \beta \wedge \theta$ dà $\theta \wedge d\theta = 0$.
:::

Su una varietà di dimensione $3$, $\theta \wedge d\theta$ è un multiplo di una forma di volume in una carta, quindi il test è una sola equazione.

::: definition def:frb-contact-form (Forma di contatto) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
Una $1$-forma $\theta$ su una varietà di dimensione $3$ è una **forma di contatto** quando $\theta \wedge d\theta \ne 0$ in ogni punto. Il suo campo di piani $\ker\theta$ è allora una **struttura di contatto**.
:::

Per la dimostrazione della @prop:frb-form-criterion una struttura di contatto è il più lontano possibile dall'essere involutiva, poiché $d\theta(X, Y) = -\theta([X, Y])$ in ogni punto. Se due campi in $\ker\theta$ sono indipendenti in un punto, lì la loro parentesi non sta in $\ker\theta$. Su una varietà di dimensione $2m + 1$ la condizione è $\theta \wedge (d\theta)^m \ne 0$.

::: proposition prop:frb-contact (I piani di contatto) {lean="none: this library has not stated it yet"}
La $1$-forma $\theta = dz - y \, dx$ su $\mathbb{R}^3$ è una forma di contatto, con $\theta \wedge d\theta = dx \wedge dy \wedge dz$. Quindi $\ker\theta$ non è involutiva, e nessuna superficie gli è tangente, nemmeno vicino a un solo punto. Neanche il campo di piani $\mathcal{H}$ dell'@ex:frb-four-fields su $S^3$ è involutivo.
:::

::: proof
$d\theta = -dy \wedge dx = dx \wedge dy$. Allora $\theta \wedge d\theta = dz \wedge dx \wedge dy - y \, dx \wedge dx \wedge dy = dx \wedge dy \wedge dz$, poiché spostare $dz$ dopo due fattori non cambia il segno. La @prop:frb-form-criterion e il @thm:frb-integrable-involutive danno il resto per $\ker\theta$.

Su $S^3$, i campi $X_2 = A\mathbf{x}$ e $X_3 = B\mathbf{x}$ sono lineari, dove $A$ e $B$ sono le matrici dei prodotti a sinistra per $j$ e per $k$. Per campi lineari $[A\mathbf{x}, B\mathbf{x}] = (BA - AB)\mathbf{x}$, per l'@eq:vff-bracket-coordinates. Qui $BA - AB$ è il prodotto a sinistra per $kj - jk = -2i$. Quindi $[X_2, X_3] = -2X_1$, che è ortogonale a $\mathcal{H}$.
:::

Con dati polinomiali il test si fa in aritmetica esatta, e il pacchetto `examples/G4/frobenius` lo esegue con le forme del Capitolo 8.

::: algorithm alg:frb-involutive (Involutività di un campo di piani su $\mathbb{R}^3$)
In ingresso: una $1$-forma $\theta$ su $\mathbb{R}^3$ con coefficienti polinomiali e mai nulla; oppure due campi polinomiali $X$, $Y$ indipendenti su un insieme aperto denso.

1. Per la forma, calcola $d\theta$ e $\theta \wedge d\theta$ con coefficienti interi esatti.
2. Per i campi, calcola $[X, Y] = DY \, X - DX \, Y$ e il polinomio $\det(X, Y, [X, Y])$.

In uscita: involutiva quando $\theta \wedge d\theta = 0$, oppure quando il determinante è il polinomio nullo.
:::

```go file=examples/G4/frobenius/frobenius.go region=involutive
// PField is a vector field on R^n with polynomial components.
type PField []forms.Poly

// Bracket returns the Lie bracket [X, Y] = DY X - DX Y of two polynomial fields, with exact integer arithmetic.
func Bracket(X, Y PField) PField {
    out := make(PField, len(X))
    for i := range X {
        s := forms.Poly{}
        for j := range X {
            s = s.Add(Y[i].Deriv(j).Mul(X[j]))
            s = s.Add(X[i].Deriv(j).Mul(Y[j]).Scale(-1))
        }
        out[i] = s
    }
    return out
}

// Det3 returns the determinant of the 3 x 3 matrix with the columns X, Y and Z, a polynomial on R^3.
func Det3(X, Y, Z PField) forms.Poly {
    term := func(a, b, c forms.Poly) forms.Poly { return a.Mul(b).Mul(c) }
    d := term(X[0], Y[1], Z[2]).Add(term(Y[0], Z[1], X[2])).Add(term(Z[0], X[1], Y[2]))
    d = d.Add(term(Z[0], Y[1], X[2]).Scale(-1)).Add(term(X[0], Z[1], Y[2]).Scale(-1))
    return d.Add(term(Y[0], X[1], Z[2]).Scale(-1))
}

// FieldsInvolutive reports whether the plane field spanned by X and Y on R^3 is involutive: [X, Y] lies in the
// span of X and Y wherever they are independent, which for polynomials means that det(X, Y, [X, Y]) is 0.
func FieldsInvolutive(X, Y PField) bool {
    return len(Det3(X, Y, Bracket(X, Y))) == 0
}

// ThetaDTheta returns the 3-form theta ∧ d theta of a 1-form theta on R^3.
func ThetaDTheta(theta forms.Form) forms.Form {
    return theta.Wedge(theta.D())
}

// FormInvolutive reports whether the plane field ker theta of a nowhere zero 1-form theta on R^3 is involutive,
// by the criterion theta ∧ d theta = 0.
func FormInvolutive(theta forms.Form) bool {
    return len(ThetaDTheta(theta).C) == 0
}
```

I test confermano $\theta \wedge d\theta = dx \wedge dy \wedge dz$ per $\theta = dz - y \, dx$, e $[X, Y] = -\partial/\partial z$ per il suo riferimento. I campi $(-y, x, 0)$ e $(-z, 0, x)$, tangenti alle sfere, superano il test.

::: check chk:frb-involutive
1. La distribuzione generata da $\partial/\partial x$ e $\partial/\partial y + x \, \partial/\partial z$ su $\mathbb{R}^3$ è involutiva?
2. Calcola $\theta \wedge d\theta$ per $\theta = dz - x \, dy$.
3. Sia $f$ mai nulla. Dimostra che $\theta = f \, dz$ soddisfa $\theta \wedge d\theta = 0$, e spiega perché senza calcolare.
:::
