---
title: La derivata esterna
source: content/G4-manifolds/08-forms-on-manifolds/04-dfm-exterior-derivative.md
source_hash: "bc9a61b7"
translator: agent
reviewed_by: ""
---

Su un insieme aperto di $\mathbb{R}^n$, N2 ha definito la derivata esterna con la sua formula in coordinate (@def:exterior-derivative):
$$ d\Big( \sum_I \omega_I \, dx^I \Big) = \sum_I d\omega_I \wedge dx^I = \sum_I \sum_{j=1}^n \frac{\partial \omega_I}{\partial x^j} \, dx^j \wedge dx^I . $$ {#eq:dfm-d-coordinates}
Su $\mathbb{R}^3$ dà il gradiente, il rotore e la divergenza. Su una varietà vorremmo usare la stessa formula in una carta, e questa sezione mostra che due carte danno lo stesso risultato, e dà una descrizione di $d$ in cui non compaiono carte.

## Tre esempi in $\mathbb{R}^3$

Prendi $f = x^2 y + z$. Allora
$$ df = 2xy \, dx + x^2 \, dy + dz , \qquad d(df) = (2x - 2x) \, dx \wedge dy = 0 , $$
poiché i termini con $dx \wedge dz$ e $dy \wedge dz$ hanno coefficiente $0$. Per la forma di lavoro $-y \, dx + x \, dy$ del campo rotazionale, $d(-y \, dx + x \, dy) = -dy \wedge dx + dx \wedge dy = 2 \, dx \wedge dy$. Per la forma $\Phi = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ dell'@eq:dfm-area-form-r3,
$$ d\Phi = dx \wedge dy \wedge dz + dy \wedge dz \wedge dx + dz \wedge dx \wedge dy = 3 \, dx \wedge dy \wedge dz . $$ {#eq:dfm-d-phi}
La @fig:dfm-table raccoglie i tre calcoli in una tabella, insieme alle operazioni del calcolo vettoriale.

::: figure fig:dfm-table {fig=g4-dfm-table width=1.0}
La derivata esterna su $\mathbb{R}^3$. La riga superiore è la catena $\Omega^0 \to \Omega^1 \to \Omega^2 \to \Omega^3$ delle forme su $\mathbb{R}^3$, con $d$ su ogni freccia e il gradiente, il rotore e la divergenza sotto le frecce. Ogni riga inferiore segue una forma lungo la catena. La prima è la funzione $x^2 y + z$, e $d$ del suo differenziale è $0$. La seconda è la forma di lavoro $-y \, dx + x \, dy$ del campo rotazionale, la cui $d$ è $2 \, dx \wedge dy$, la forma di flusso del rotore $(0, 0, 2)$. La terza è la forma di flusso $x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ del campo posizione, la cui $d$ è $3 \, dx \wedge dy \wedge dz$.
:::

## La derivata esterna su una varietà

Su una varietà, $d$ è fissata da tre delle sue proprietà.

::: theorem thm:dfm-exterior-derivative (Esistenza e unicità di d) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
Sia $M$ una varietà liscia. Esistono, uniche, applicazioni lineari $d \colon \Omega^k(M) \to \Omega^{k+1}(M)$, per $k \ge 0$, tali che:

1. Per una funzione $f$, $df$ è il differenziale di $f$;
2. Per $\alpha \in \Omega^k(M)$ e $\beta \in \Omega^l(M)$, $d(\alpha \wedge \beta) = d\alpha \wedge \beta + (-1)^k \, \alpha \wedge d\beta$;
3. Per una funzione $f$, $d(df) = 0$.

In ogni carta, $d$ è dato dall'@eq:dfm-d-coordinates.
:::

::: proof
Sia $d$ una famiglia di applicazioni lineari con le tre proprietà. Intanto $d$ è locale: se $\omega = 0$ su un insieme aperto $U$, allora $d\omega = 0$ su $U$. Per $p \in U$, prendi una funzione a gobba $\psi$ che vale $1$ vicino a $p$ e ha supporto contenuto in $U$ (@def:pou-bump). Allora $\psi \omega = 0$, quindi $\omega = (1 - \psi) \omega$. Per la proprietà 2 con $k = 0$, $d\omega = d(1 - \psi) \wedge \omega + (1 - \psi) \, d\omega$. I due termini si annullano in $p$, poiché $\omega_p = 0$ e $\psi(p) = 1$.

Poi $d$ segue l'@eq:dfm-d-coordinates in ogni carta $(U, (x^i))$. Fissa $p \in U$ e una funzione a gobba $\psi$ come sopra. Le funzioni $\psi x^i$ e $\psi \omega_I$, prolungate con $0$, sono lisce su $M$. La forma $\tilde{\omega} = \sum_I (\psi \omega_I) \, d(\psi x^{i_1}) \wedge \dots \wedge d(\psi x^{i_k})$ coincide con $\omega$ vicino a $p$, quindi $d\omega = d\tilde{\omega}$ vicino a $p$. Per le proprietà 2 e 3 e per induzione su $k$, $d\big( dg^1 \wedge \dots \wedge dg^k \big) = 0$ per funzioni $g^j$. Allora la proprietà 2 dà $d\big( f \, dg^1 \wedge \dots \wedge dg^k \big) = df \wedge dg^1 \wedge \dots \wedge dg^k$. Vicino a $p$ si ha $\psi = 1$, quindi $(d\omega)_p = \sum_I (d\omega_I)_p \wedge dx^I|_p$. Questo dimostra l'unicità.

Per l'esistenza, definisci $d_U$ su $\Omega(U)$ in ogni carta con l'@eq:dfm-d-coordinates. Ha le tre proprietà su $U$, per l'@eq:tgt-df-coordinates, la regola del prodotto di N2 (@prop:df-d-product) e la simmetria delle derivate parziali seconde. Per un'altra carta $V$, sia $d_U$ sia $d_V$ hanno le tre proprietà su $U \cap V$, quindi coincidono lì per l'unicità, applicata alla varietà $U \cap V$. Così $(d\omega)_p = (d_U \omega)_p$ per ogni carta $U$ in $p$ è ben definito. È liscia e ha le tre proprietà, poiché queste si possono verificare nelle carte.
:::

::: definition def:dfm-exterior-derivative (Derivata esterna) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
La **derivata esterna su una varietà** $M$ è la famiglia di applicazioni $d \colon \Omega^k(M) \to \Omega^{k+1}(M)$ del @thm:dfm-exterior-derivative.
:::

La regola $d(df) = 0$ si estende a tutte le forme.

::: theorem thm:dfm-dd-zero (d composta con d è zero) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
Per ogni $k$-forma $\omega$ su $M$, $d(d\omega) = 0$.
:::

::: proof
Lavora in una carta, dove $d\omega = \sum_I d\omega_I \wedge dx^I$. Per la proprietà 2, $d(d\omega) = \sum_I \big( d(d\omega_I) \wedge dx^I - d\omega_I \wedge d(dx^I) \big)$. Il primo termine è $0$ per la proprietà 3. Per il secondo, $d(dx^I) = 0$ per la proprietà 2 e $d(dx^i) = 0$.
:::

Su $\mathbb{R}^n$ la proprietà 3 è la simmetria $\partial_i \partial_j f = \partial_j \partial_i f$ delle derivate seconde, come nella dimostrazione del @thm:d-squared-zero.

## La derivata esterna commuta con il pullback

C'è una seconda ragione per cui la formula non dipende dalla carta. Un cambio di carte è un diffeomorfismo $\tau$ tra insiemi aperti di $\mathbb{R}^n$, e le componenti nelle due carte sono legate dal pullback $\tau^*$. N2 ha dimostrato che il pullback commuta con $d$ (@thm:pullback-commutes-d), quindi la formula in una carta è il pullback della formula nell'altra. Lo stesso vale per tutte le applicazioni lisce tra varietà.

::: theorem thm:dfm-pullback-d (Il pullback commuta con d) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
Sia $F \colon M \to N$ liscia e $\omega \in \Omega^k(N)$. Allora $F^*(d\omega) = d(F^*\omega)$.
:::

::: proof
I due membri sono locali, quindi possiamo lavorare in carte, con $\omega = \sum_I \omega_I \, dy^I$. Per l'@eq:dfm-pullback-coordinates, $F^*\omega = \sum_I (\omega_I \circ F) \, dF^{i_1} \wedge \dots \wedge dF^{i_k}$. Ogni $dF^i$ è $d$ di una funzione, quindi la regola del prodotto e il @thm:dfm-dd-zero danno
$$ d(F^*\omega) = \sum_I d(\omega_I \circ F) \wedge dF^{i_1} \wedge \dots \wedge dF^{i_k} = \sum_I F^*(d\omega_I) \wedge F^*(dy^I) = F^*(d\omega) , $$
per le regole 4 e 2 della @sec:dfm-pullback.
:::

Per l'inclusione $\iota \colon S \to M$ di una sottovarietà, il teorema dice $d(\iota^*\omega) = \iota^*(d\omega)$: la derivata esterna di una restrizione è la restrizione della derivata esterna. Per esempio, la forma d'area di $S^2$ è $\omega = \iota^*\Phi$, e $d\omega = \iota^*(3 \, dx \wedge dy \wedge dz)$ per l'@eq:dfm-d-phi. Questa è $0$, poiché su una superficie non ci sono $3$-forme diverse da zero.

## Gradiente, rotore e divergenza

Su $\mathbb{R}^3$, un campo vettoriale $\mathbf{F} = (F_1, F_2, F_3)$ dà una $1$-forma e una $2$-forma, la sua forma di lavoro e la sua forma di flusso:
$$ \omega_{\mathbf{F}} = F_1 \, dx + F_2 \, dy + F_3 \, dz , \qquad \Phi_{\mathbf{F}} = F_1 \, dy \wedge dz + F_2 \, dz \wedge dx + F_3 \, dx \wedge dy . $$
Scrivi $\mathrm{vol} = dx \wedge dy \wedge dz$. La forma $\Phi$ dell'@eq:dfm-area-form-r3 è la forma di flusso del campo posizione.

::: proposition prop:dfm-grad-curl-div (Gradiente, rotore e divergenza) {lean="none: this library has not stated it yet"}
Per una funzione $f$ e un campo vettoriale $\mathbf{F}$ su un insieme aperto di $\mathbb{R}^3$,
$$ df = \omega_{\nabla f} , \qquad d\omega_{\mathbf{F}} = \Phi_{\operatorname{curl} \mathbf{F}} , \qquad d\Phi_{\mathbf{F}} = (\operatorname{div} \mathbf{F}) \, \mathrm{vol} . $$ {#eq:dfm-grad-curl-div}
Quindi $d \circ d = 0$ dice che $\operatorname{curl} \nabla f = 0$ e $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$.
:::

::: proof
Le tre formule sono l'@eq:df-grad-curl-div di N2, ricavate dall'@eq:dfm-d-coordinates. Allora $\Phi_{\operatorname{curl} \nabla f} = d\omega_{\nabla f} = d(df) = 0$, e $(\operatorname{div} \operatorname{curl} \mathbf{F}) \, \mathrm{vol} = d\Phi_{\operatorname{curl} \mathbf{F}} = d(d\omega_{\mathbf{F}}) = 0$, per il @thm:dfm-dd-zero.
:::

La tabella della @fig:dfm-table è questa proposizione. N2 ha disegnato la stessa catena nella @fig:df-forms-table. Le forme hanno senso su ogni varietà, mentre i campi vettoriali richiedono $\mathbb{R}^3$, con la sua metrica e il suo orientamento.

## Una formula senza coordinate

Per il valore di $d\omega$ su due campi vettoriali c'è una formula senza carte.

::: proposition prop:dfm-invariant-formula (La formula invariante) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
Per una $1$-forma $\omega$ e campi vettoriali $X$ e $Y$ su $M$,
$$ d\omega(X, Y) = X\big( \omega(Y) \big) - Y\big( \omega(X) \big) - \omega([X, Y]) . $$ {#eq:dfm-invariant-formula}
:::

::: proof
I due membri sono additivi in $\omega$ e locali, e vicino a ogni punto $\omega$ è una somma di forme $f \, dg$, con $g$ una coordinata. Quindi prendi $\omega = f \, dg$. Allora $d\omega = df \wedge dg$, e il primo membro è $(Xf)(Yg) - (Yf)(Xg)$. A destra, $\omega(Y) = f \, Yg$ e $\omega(X) = f \, Xg$, quindi il secondo membro è
$$ (Xf)(Yg) + f \, X(Yg) - (Yf)(Xg) - f \, Y(Xg) - f \, [X, Y]g . $$
La parentesi di Lie dell'@eq:vff-bracket cancella i due termini con derivate seconde di $g$.
:::

Gli ultimi due termini a destra non sono lineari su $C^\infty(M)$ in $X$, ma la loro somma lo è, quindi tutto il secondo membro lo è. Per $\omega = d\theta$ su $T^2$ e i campi constanti $X = \partial_\theta$ e $Y = \partial_\varphi$, tutti e tre i termini sono $0$. Per una $k$-forma la stessa idea dà
$$ d\omega(X_0, \dots, X_k) = \sum_{i} (-1)^i X_i\big( \omega(\dots, \widehat{X_i}, \dots) \big) + \sum_{i < j} (-1)^{i+j} \omega([X_i, X_j], \dots, \widehat{X_i}, \dots, \widehat{X_j}, \dots) , $$ {#eq:dfm-invariant-general}
con la stessa dimostrazione sulle forme $f \, dg^1 \wedge \dots \wedge dg^k$.

## La derivata esterna al calcolatore

Nella rappresentazione dell'@alg:dfm-exterior-algebra, $d$ è un ciclo sui termini e sulle coordinate.

::: algorithm alg:dfm-d (La derivata esterna di forme polinomiali)
In ingresso: una $k$-forma $\omega = \sum_I \omega_I \, dx^I$ su $\mathbb{R}^n$ a coefficienti polinomiali; un campo vettoriale polinomiale $X$.

1. Per $d\omega$: per ogni termine $\omega_I \, dx^I$ e ogni $i \notin I$, aggiungi $\pm \partial \omega_I / \partial x^i$ al coefficiente di $I \cup \{i\}$, con il segno di $dx^i \wedge dx^I$ dato dal passo 1 dell'@alg:dfm-exterior-algebra.
2. Per $i_X \omega$: ogni termine $\omega_I \, dx^{i_1} \wedge \dots \wedge dx^{i_k}$ dà i termini $(-1)^{r-1} \omega_I X^{i_r}$ degli insiemi $I \setminus \{i_r\}$, per l'@eq:dfm-interior-covectors.
3. Per $\mathcal{L}_X \omega$: ogni termine dà $(X\omega_I) \, dx^I$, più le forme con il fattore $dx^{i_r}$ sostituito da $dX^{i_r}$, per la regola del prodotto e $\mathcal{L}_X dx^i = dX^i$ (@prop:tlie-lie-d).

In uscita: $d\omega$, $i_X \omega$ e $\mathcal{L}_X \omega$.
:::

```go file=examples/G4/forms/forms.go region=d
// Diff returns the 1-form df = sum_i (∂f/∂x_i) dx_i on R^n.
func Diff(n int, f Poly) Form {
    out := NewForm(n, 1)
    for i := 0; i < n; i++ {
        out.Plus(1<<i, f.Deriv(i))
    }
    return out
}

// D returns dw = sum_I df_I ∧ dx^I, the exterior derivative in coordinates.
func (w Form) D() Form {
    out := NewForm(w.N, w.K+1)
    for I, f := range w.C {
        for i := 0; i < w.N; i++ {
            if s := wedgeSign(1<<i, I); s != 0 {
                out.Plus(I|1<<i, f.Deriv(i).Scale(int64(s)))
            }
        }
    }
    return out
}

// Interior returns i_X w for the field X with the components X[0], ..., X[n-1]: the term f dx^I with
// I = {i_1 < ... < i_k} gives sum_r (-1)^(r-1) f X^{i_r} dx^{I minus i_r}.
func (w Form) Interior(X []Poly) Form {
    out := NewForm(w.N, w.K-1)
    for I, f := range w.C {
        s := int64(1)
        for i := 0; i < w.N; i++ {
            if I&(1<<i) != 0 {
                out.Plus(I&^(1<<i), f.Mul(X[i]).Scale(s))
                s = -s
            }
        }
    }
    return out
}

// Lie returns L_X w from the product rule, without d i_X + i_X d: the term f dx^{i_1} ∧ ... ∧ dx^{i_k} gives
// (Xf) dx^I plus the sum over r of f dx^{i_1} ∧ ... ∧ dX^{i_r} ∧ ... ∧ dx^{i_k}, since L_X dx^i = d(X^i).
func (w Form) Lie(X []Poly) Form {
    out := NewForm(w.N, w.K)
    for I, f := range w.C {
        Xf := Poly{}
        for i := 0; i < w.N; i++ {
            Xf = Xf.Add(X[i].Mul(f.Deriv(i)))
        }
        out.Plus(I, Xf)
        for r := 0; r < w.N; r++ {
            if I&(1<<r) == 0 {
                continue
            }
            term := Fn(w.N, f)
            for i := 0; i < w.N; i++ {
                switch {
                case i == r:
                    term = term.Wedge(Diff(w.N, X[i]))
                case I&(1<<i) != 0:
                    term = term.Wedge(NewForm(w.N, 1).Plus(1<<i, Const(1)))
                }
            }
            out = out.Add(term)
        }
    }
    return out
}
```

L'aritmetica è esatta, quindi i test verificano identità, non approssimazioni. Su $200$ forme casuali su $\mathbb{R}^4$ di grado da $0$ a $3$, con coefficienti di grado fino a $4$, $d(d\omega)$ è la forma nulla. Su $100$ coppie casuali la regola del prodotto della proprietà 2 vale, con il suo segno. Su $20$ applicazioni polinomiali casuali $F \colon \mathbb{R}^3 \to \mathbb{R}^4$, il @thm:dfm-pullback-d vale, e $F^*$ conserva il prodotto esterno. Su $30$ $1$-forme casuali e coppie di campi su $\mathbb{R}^3$, l'@eq:dfm-invariant-formula vale. Un test conferma anche le tre formule della @prop:dfm-grad-curl-div per un campo casuale.

::: check chk:dfm-exterior-derivative
1. Calcola $d(xy \, dz)$ e $d(d(xy \, dz))$ su $\mathbb{R}^3$.
2. Sia $\omega = x \, dy$ su $\mathbb{R}^2$, $X = \partial_x$ e $Y = x \, \partial_y$. Calcola i due membri dell'@eq:dfm-invariant-formula.
3. Usa il @thm:dfm-pullback-d per calcolare $d$ della forma $\eta = \iota^*(x \, dy)$ su $S^1$ in due modi.
:::
