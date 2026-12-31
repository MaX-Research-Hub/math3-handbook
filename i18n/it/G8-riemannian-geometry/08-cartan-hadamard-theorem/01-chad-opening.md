---
title: Geodetiche che non si incontrano mai più
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/01-chad-opening.md
source_hash: "8625533f"
translator: agent
reviewed_by: ""
---

Sia $M$ una varietà completa in cui tutte le curvature sezionali sono al più $0$. Scrivi $K \le 0$ per questa condizione. Per $n = 1$ non ci sono curvature sezionali e la condizione è vuota.

## Che cosa dà la curvatura

Siano $w, v \in T_pM$ e sia $J$ il campo di Jacobi lungo $\gamma(t) = \exp_p(tv)$ con $J(0) = 0$ e $J'(0) = w$. Per la @prop:jac-nonpositive la funzione $|J|$ è convessa e $|J(t)| \ge t|w|$. Non ci sono punti coniugati e per l'@eq:jac-expanding
$$ |d(\exp_p)_v(w)| \ge |w| \qquad \text{per ogni } v, w \in T_pM . $$ {#eq:chad-expand}
Nel piano si ha l'uguaglianza. Quindi le geodetiche vicine uscenti da $p$ si separano almeno in fretta come nel piano. La curvatura non le riavvicina mai.

## Perché le geodetiche possono comunque incontrarsi

Sul toro piatto $\mathbb{R}^2/\mathbb{Z}^2$ si ha $K = 0$. Le geodetiche $t \mapsto (t, 0)$ e $t \mapsto (0, t)$ uscenti da $p = (0, 0)$ si separano ad angolo retto e si incontrano di nuovo in $p$ all'istante $1$. La curvatura non le ha piegate. Si incontrano perché i punti $(1, 0)$ e $(0, 1)$ del piano sono lo stesso punto del toro.

L'iperboloide $x^2 + y^2 - z^2 = 1$ è un esempio ancora più chiaro. Ha $K < 0$. Le due metà della circonferenza di vita $z = 0$ sono geodetiche da $(1, 0, 0)$, e si incontrano in $(-1, 0, 0)$. Insieme compiono un giro completo attorno alla superficie, e nessuna omotopia nella superficie trasforma una metà nell'altra con estremi fissi.

In tutti e due i casi le geodetiche si incontrano in $M$, ma i loro sollevamenti al rivestimento universale non lo fanno. Lo spazio tangente $T_pM$ tiene distinti i vettori $v \ne w$ anche se $\exp_p v = \exp_p w$. La sezione seguente mostra che $T_pM$ con la metrica giusta *è* il rivestimento universale.

::: check chk:chad-opening
1. Sia $M$ completa con $K \le 0$. Il punto $\exp_p(v)$ può essere coniugato a $p$ lungo $t \mapsto \exp_p(tv)$?
2. Trova due geodetiche da $(0, 0)$ sul toro $\mathbb{R}^2/\mathbb{Z}^2$ che si incontrano per la prima volta in $(\frac{1}{2}, \frac{1}{2})$.
3. Il toro di rotazione in $\mathbb{R}^3$ ha punti con $K > 0$ e punti con $K < 0$. Quale parte di questa sezione non vale per questo toro?
:::
