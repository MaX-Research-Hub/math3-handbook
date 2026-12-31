---
title: Equazioni differenziali totali
source: content/G4-manifolds/11-frobenius/05-frb-pde.md
source_hash: "426edba1"
translator: agent
reviewed_by: ""
---

Cerca una funzione $u(x, y)$ con $u_x = yu$, $u_y = xu$ e $u(0, 0) = 1$. Lungo l'asse $x$ si ha $u_x = 0 \cdot u$, quindi $u(x, 0) = 1$. Lungo la retta per $(x, 0)$ parallela all'asse $y$, $u_y = xu$ dà $u(x, y) = e^{xy}$. Questa funzione soddisfa anche $u_x = y e^{xy} = yu$, quindi risolve le due equazioni. Per i piani di contatto lo stesso metodo non aveva funzionato nella @sec:frb-plane-fields: i due ordini davano valori diversi. Questa sezione spiega la differenza.

## La condizione di compatibilità

Siano $f$ e $g$ lisce su un insieme aperto $W \subseteq \mathbb{R}^3$. Un'equazione differenziale totale è il sistema
$$ \frac{\partial u}{\partial x} = f(x, y, u) , \qquad \frac{\partial u}{\partial y} = g(x, y, u) . $$ {#eq:frb-total}
Una soluzione per $(x_0, y_0, u_0) \in W$ è una funzione liscia $u$ intorno a $(x_0, y_0)$ con $u(x_0, y_0) = u_0$ che soddisfa l'@eq:frb-total. Il suo grafico è una superficie i cui piani tangenti sono i piani di
$$ \theta = du - f \, dx - g \, dy . $$
Viceversa, una superficie integrale di $\ker\theta$ è un grafico intorno a ogni suo punto, poiché $\partial/\partial u$ non appartiene a $\ker\theta$. Quindi le soluzioni sono superfici integrali. Se $u$ risolve l'@eq:frb-total, la regola di derivazione delle funzioni composte dà $u_{xy} = f_y + f_u u_y$ e $u_{yx} = g_x + g_u u_x$. Queste devono coincidere, quindi
$$ f_y + f_u \, g = g_x + g_u \, f . $$ {#eq:frb-compatibility}

::: proposition prop:frb-total-equation (Equazioni totali) {lean="none: the proof needs the Frobenius theorem, which Mathlib does not have"}
Il sistema dell'@eq:frb-total ha una soluzione per ogni punto di $W$ se e solo se l'@eq:frb-compatibility vale su $W$. La soluzione per un punto è unica intorno a quel punto.
:::

::: proof
Se esiste una soluzione per $(x_0, y_0, u_0)$, il calcolo qui sopra dà l'@eq:frb-compatibility in quel punto. Viceversa, calcola con $df = f_x dx + f_y dy + f_u du$ e analogamente per $g$:
$$ d\theta = -df \wedge dx - dg \wedge dy , \qquad \theta \wedge d\theta = \big( f_y + f_u g - g_x - g_u f \big) \, dx \wedge dy \wedge du . $$
Quindi l'@eq:frb-compatibility dice che $\theta \wedge d\theta = 0$, e $\ker\theta$ è involutiva per la @prop:frb-form-criterion. Per il @thm:frb-frobenius esiste una superficie integrale per ogni punto, che è il grafico di una soluzione.

Resta l'unicità. Sul segmento da $(x_0, y_0)$ a $(x, y_0)$ una soluzione soddisfa l'equazione ordinaria $u' = f(t, y_0, u)$, e sul segmento da $(x, y_0)$ a $(x, y)$ soddisfa $u' = g(x, t, u)$. Tutte e due hanno una sola soluzione con un dato valore iniziale, quindi $u(x, y)$ è determinata.
:::

La dimostrazione di unicità è anche un metodo: risolvi lungo $x$, poi lungo $y$. Quando l'@eq:frb-compatibility non vale, il risultato dipende dall'ordine. Il pacchetto `examples/G4/frobenius` segue il campo di piani in tutti e due gli ordini, con i flussi di Runge-Kutta del Capitolo 5.

```go file=examples/G4/frobenius/frobenius.go region=surface
// Slope is the right side f(x, y, u) or g(x, y, u) of the total equation u_x = f, u_y = g.
type Slope func(x, y, u float64) float64

// lift returns the field (1, 0, f) or (0, 1, g) on R^3 whose integral curves run along x or along y and stay
// tangent to the plane field du = f dx + g dy.
func lift(h Slope, alongX bool) flow.Field {
    return func(p []float64) []float64 {
        v := h(p[0], p[1], p[2])
        if alongX {
            return []float64{1, 0, v}
        }
        return []float64{0, 1, v}
    }
}

// SolveXY returns u(a, b) from u(0, 0) = u0 by following the plane field first along the x-axis to (a, 0) and then
// along the line x = a to (a, b), with n Runge-Kutta steps on each leg.
func SolveXY(f, g Slope, u0, a, b float64, n int) float64 {
    p := flow.Flow(lift(f, true), []float64{0, 0, u0}, a, n)
    return flow.Flow(lift(g, false), p, b, n)[2]
}

// SolveYX returns u(a, b) by following the plane field first along the y-axis and then along the line y = b.
func SolveYX(f, g Slope, u0, a, b float64, n int) float64 {
    p := flow.Flow(lift(g, false), []float64{0, 0, u0}, b, n)
    return flow.Flow(lift(f, true), p, a, n)[2]
}
```

Per $u_x = yu$, $u_y = xu$ i due ordini danno $u(1, 0.5) = e^{0.5} \approx 1.6487$ con un errore minore di $10^{-10}$, usando $200$ passi su ogni tratto. Per i piani di contatto, $z_x = y$ e $z_y = 0$, la condizione diventa $1 = 0$. Seguendo prima $x$, il programma dà $z(a, b) = 0$, e seguendo prima $y$ dà $z(a, b) = ab$. La @fig:frb-total-equation mostra la superficie soluzione del primo esempio.

::: figure fig:frb-total-equation {fig=g4-frb-total-equation width=1.0}
La soluzione $u = e^{xy}$ di $u_x = yu$, $u_y = xu$ per $(0, 0, 1)$. (a) La superficie sopra $\lvert x \rvert, \lvert y \rvert \le 1$, con piccoli pezzi dei piani $du = yu \, dx + xu \, dy$ in alcuni punti, che sono tangenti alla superficie. (b) I due percorsi del metodo da $(0, 0, 1)$ al punto sopra $(1, 0.5)$: prima lungo $x$ e poi lungo $y$, oppure prima lungo $y$ e poi lungo $x$. Tutti e due terminano all'altezza $e^{0.5}$.
:::

## Forme esatte

Quando $f$ e $g$ non dipendono da $u$, il sistema dice $du = \omega$ per la $1$-forma $\omega = f \, dx + g \, dy$ nel piano. La condizione dell'@eq:frb-compatibility diventa $f_y = g_x$, cioè $d\omega = 0$. Quindi la @prop:frb-total-equation dice che una $1$-forma chiusa è esatta intorno a ogni punto. Su un insieme aperto stellato il lemma di Poincaré (@thm:drc-poincare-lemma) dà di più: una soluzione sull'intero insieme, l'integrale sui segmenti per $0$ dell'@eq:drc-ray-primitive. Su $\mathbb{R}^2 \setminus \{0\}$ la forma angolare è chiusa e ha primitive locali, ma nessuna globale. Il teorema di Frobenius è locale, e il passaggio dal locale al globale è l'oggetto del Capitolo 10.

::: check chk:frb-pde
1. Il sistema $u_x = u$, $u_y = x$ è compatibile?
2. Risolvi $u_x = 2x$, $u_y = 2y$ con $u(0, 0) = 0$ usando l'integrale sui segmenti per $0$.
3. Risolvi $u_x = u$, $u_y = 0$ con $u(0, 0) = 2$ usando il metodo della dimostrazione.
:::
