---
title: Integrazione e periodi
source: content/G6-riemann-surfaces/03-forms-on-surfaces/05-sdf-integration.md
source_hash: "8049dbd6"
translator: agent
reviewed_by: ""
---

Su una superficie un differenziale olomorfo è una forma chiusa. I suoi integrali lungo i lacci, i periodi, dipendono quindi solo dalle classi di omologia dei lacci.

## Forme chiuse e primitive locali

Un cammino $\gamma \colon [a, b] \to X$ è qui a tratti liscio, a meno che non lo chiamiamo solo continuo. L'integrale di una $1$-forma $\omega$ lungo $\gamma$ è $\int_\gamma \omega = \int_a^b \omega_{\gamma(t)} (\gamma'(t)) \, dt$. In una carta è l'integrale $\int f \, dz + g \, d\bar{z}$ lungo un cammino in $\mathbb{C}$. Se $\omega = dF$ per una funzione liscia $F$, allora $\int_\gamma dF = F(\gamma(b)) - F(\gamma(a))$. Per una regione compatta $D \subseteq X$ con bordo liscio, il @thm:stk-stokes dà
$$ \int_{\partial D} \omega = \int_D d\omega , $$ {#eq:sdf-stokes}
applicato alla parte reale e a quella immaginaria. Il bordo $\partial D$ ha l'orientazione di bordo, con $D$ alla sua sinistra. Se $d\omega = 0$ su $D$, l'integrale su $\partial D$ è $0$.

::: theorem thm:sdf-closed (I differenziali olomorfi sono forme chiuse) {lean="none: Mathlib has no differential forms on a manifold and no exterior derivative of such forms"}
Sia $\omega$ una $1$-forma di tipo $(1, 0)$ su una superficie di Riemann. Allora $d\omega = 0$ se e solo se $\omega$ è un differenziale olomorfo. In tal caso ogni punto ha un intorno su cui $\omega = dF$ con $F$ funzione olomorfa.
:::

::: proof
In una carta $\omega = f \, dz$, e $d\omega = \bar{\partial} \omega = \frac{\partial f}{\partial \bar{z}} \, d\bar{z} \wedge dz$ dalla Sezione 3.2. Questa è $0$ se e solo se $\partial f/\partial \bar{z} = 0$, cioè se e solo se $f$ è olomorfa. Una funzione olomorfa $f$ ha una primitiva $F$ su un disco nella carta (@cor:cint-primitive-star), e $dF = f \, dz$ lì.
:::

Più in generale, ogni $1$-forma chiusa $\omega$ su $X$ è $dF$ con $F$ liscia su ogni insieme aperto che una carta manda su un disco, per il @thm:drc-poincare-lemma sulle parti reale e immaginaria. Due primitive su un insieme connesso differiscono per una costante. Una primitiva su tutto $X$ potrebbe non esistere: su $\mathbb{C} \setminus \{ 0 \}$ la forma $dz/z$ ha integrale $2 \pi i$ lungo la circonferenza unitaria.

## Periodi

Le primitive locali danno a una forma chiusa $\omega$ un integrale lungo un cammino $\gamma$ anche solo continuo. Spezza $[a, b]$ in $a = t_0 < \dots < t_n = b$ in modo che $\gamma([t_{j-1}, t_j])$ stia in un disco di carta $U_j$, su cui $\omega = dF_j$, e poni
$$ \int_\gamma \omega = \sum_{j=1}^{n} \big( F_j(\gamma(t_j)) - F_j(\gamma(t_{j-1})) \big) . $$ {#eq:sdf-continuous-path}
La somma non dipende dai dischi. Se $\gamma([t_{j-1}, t_j])$ sta in due dischi, le due primitive differiscono per una costante su questo insieme connesso. Un raffinamento della suddivisione non la cambia. Per un cammino a tratti liscio coincide con l'integrale sopra.

::: lemma lem:sdf-homotopy (Invarianza per omotopia) {lean="none: Mathlib has no differential forms on a manifold and no line integrals along paths in a manifold"}
Sia $\omega$ una $1$-forma chiusa su $X$. Se due cammini continui $\gamma_0$ e $\gamma_1$ con gli stessi estremi sono omotopi a estremi fissi, allora $\int_{\gamma_0} \omega = \int_{\gamma_1} \omega$.
:::

::: proof
Sia $H \colon [0, 1]^2 \to X$ un'omotopia. Per il lemma del numero di Lebesgue (@thm:cpt-lebesgue-number) dividi il quadrato in $N^2$ quadratini uguali, ognuno mandato da $H$ in un disco di carta. Su ogni quadratino prendi una primitiva. Allora l'integrale di $\omega$ lungo l'immagine del suo bordo è una somma di differenze di valori ai quattro vertici che si cancellano, quindi è $0$. Somma queste equazioni su tutti i quadratini. Un lato interno compare due volte, in versi opposti, e si cancella. Quello che resta è l'integrale lungo l'immagine del bordo di $[0, 1]^2$. I due lati su cui $H$ è costante contribuiscono $0$, e gli altri due contribuiscono $\int_{\gamma_0} \omega - \int_{\gamma_1} \omega$.
:::

::: theorem thm:sdf-period-map (L'applicazione dei periodi di una forma chiusa) {lean="none: the statement integrates closed forms over the first homology of the surface, and Mathlib has no differential forms or line integrals on a manifold"}
Sia $X$ una superficie di Riemann e $\omega$ una $1$-forma chiusa su $X$. Esiste un unico omomorfismo
$$ \operatorname{per}_\omega \colon H_1(X, \mathbb{Z}) \to \mathbb{C} \quad \text{con} \quad \operatorname{per}_\omega([\gamma]) = \int_\gamma \omega $$ {#eq:sdf-period-map}
per ogni cammino chiuso $\gamma$. È $0$ se e solo se $\omega = dF$ per una funzione liscia $F$ su $X$. Se $\omega$ è un differenziale olomorfo, allora questa $F$ è olomorfa.
:::

::: proof
Fissa $x_0 \in X$. Per il @lem:sdf-homotopy, $[\gamma] \mapsto \int_\gamma \omega$ è un'applicazione ben definita $\pi_1(X, x_0) \to \mathbb{C}$. È un omomorfismo, poiché l'integrale lungo un prodotto di cammini è la somma degli integrali. Il gruppo $\mathbb{C}$ è abeliano, quindi i commutatori vanno in $0$. Per il @thm:shom-hurewicz l'applicazione si fattorizza attraverso $H_1(X, \mathbb{Z}) = H_1(X)$ in un unico modo. Un cammino chiuso $\gamma$ con altro punto base $x_1$ è omologo a $\delta \gamma \delta^{-1}$ per un cammino $\delta$ da $x_0$ a $x_1$, e i due integrali coincidono.

Se $\omega = dF$, tutti gli integrali lungo cammini chiusi sono $0$. Viceversa, supponli tutti $0$. Allora $F(x) = \int_{x_0}^x \omega$ non dipende dal cammino. Vicino a ogni punto $F$ differisce da una primitiva locale per una costante, quindi $F$ è liscia e $dF = \omega$. Se $\omega$ ha tipo $(1, 0)$, allora $\bar{\partial} F = 0$, e $F$ è olomorfa per la @prop:sdf-holomorphic-dbar.
:::

::: definition def:sdf-period (Periodo) {lean="none: the definition uses the period map of closed forms, which needs line integrals on a manifold that Mathlib does not have"}
Sia $\omega$ una $1$-forma chiusa su $X$ e $c \in H_1(X, \mathbb{Z})$. Il numero $\operatorname{per}_\omega(c)$ è il **periodo di una 1-forma chiusa** $\omega$ lungo $c$, scritto $\int_c \omega$.
:::

Le forme $\omega$ e $\omega + dF$ hanno gli stessi periodi. Per il @thm:drc-de-rham i periodi determinano la classe di $\omega$ nella coomologia di de Rham a coefficienti complessi, e ogni omomorfismo $H_1(X, \mathbb{Z}) \to \mathbb{C}$ è l'applicazione dei periodi di una forma chiusa. Su una superficie compatta, se tutti i periodi di $\omega \in \Omega(X)$ sono $0$, allora $\omega = dF$ con $F$ olomorfa su $X$, quindi $F$ è costante (@thm:rsurf-compact-constant) e $\omega = 0$.

::: example ex:sdf-torus-periods (I periodi di $dz$ su un toro)
Sia $X = \mathbb{C}/\Lambda$. Un cammino chiuso $\gamma$ in $[0]$ si solleva a un cammino $\tilde{\gamma}$ in $\mathbb{C}$ da $0$ a un $\lambda \in \Lambda$, e $\int_\gamma dz = \int_{\tilde{\gamma}} dz = \lambda$. Ogni $\lambda$ si realizza. Quindi l'insieme dei periodi di $dz$ è il reticolo $\Lambda$, e il toro si può recuperare dal suo differenziale olomorfo. L'applicazione dei periodi è un isomorfismo $H_1(X, \mathbb{Z}) \to \Lambda$, quindi due lacci con lo stesso $\lambda$ sono omologhi (@fig:sdf-cycles).
:::

::: figure fig:sdf-cycles {fig=g6-sdf-cycles width=0.9}
Due lacci $\gamma$ e $\gamma'$ su $\mathbb{C}/\Lambda$, disegnati (a) in un parallelogramma di $\Lambda$ e (b) sul toro. Ognuno si solleva a un cammino con differenza $\omega_1$ tra gli estremi, quindi $\int_\gamma dz = \int_{\gamma'} dz = \omega_1$. Insieme delimitano la regione tratteggiata, su cui $dz$ è chiusa.
:::

## Un periodo mediante la media aritmetico-geometrica

Siano $e_1 > e_2 > e_3$ reali, e sia $X$ la superficie compatta $y^2 = (x - e_1)(x - e_2)(x - e_3)$, di genere $1$. I punti sopra $[e_1, \infty]$ formano un laccio chiuso per $(e_1, 0)$ e $\infty$. Sulle sue due metà $y$ ha segni opposti e $x$ percorre versi opposti, quindi tutte e due le metà danno lo stesso integrale. Il periodo è il doppio dell'integrale di $dx/y$ da $e_1$ a $\infty$ con $y > 0$, a meno del segno. Sostituisci $x = e_1 + t^2$, quindi $dx = 2t \, dt$. L'integrale diventa uno che Gauss calcolò con la [[arithmetic-geometric-mean|media aritmetico-geometrica]] $M$ (@def:ell-agm, @thm:ell-agm-period):
$$ \int_{e_1}^\infty \frac{dx}{\sqrt{(x - e_1)(x - e_2)(x - e_3)}} = \int_0^\infty \frac{2 \, dt}{\sqrt{(t^2 + e_1 - e_2)(t^2 + e_1 - e_3)}} = \frac{\pi}{M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})} . $$ {#eq:sdf-agm-period}

Per $y^2 = x^3 - x$ le radici sono $1, 0, -1$, e l'integrale è $\pi/M(\sqrt{2}, 1)$. Tre passi da $(a_0, b_0) = (\sqrt{2}, 1)$ danno $a_3 = 1.1981402348$ e $b_3 = 1.1981402347$. Quindi $M(\sqrt{2}, 1) = 1.19814023 \ldots$, l'integrale è $2.62205755 \ldots$, e il periodo reale è $\varpi_1 = 5.24411510 \ldots$ (@fig:sdf-agm).

::: figure fig:sdf-agm {fig=g6-sdf-agm width=0.95}
(a) I punti reali di $y^2 = x^3 - x$. Il ramo con $x \geq 1$ si chiude in $\infty$, e l'integrale di $dx/y$ lungo questo ramo è il periodo reale. (b) Le medie $a_n$ e $b_n$ da $a_0 = \sqrt{2}$ e $b_0 = 1$. (c) La differenza $a_n - b_n$ su scala logaritmica. Il numero di cifre esatte raddoppia a ogni passo, più o meno.
:::

::: algorithm alg:sdf-agm (Periodi di una cubica con tre radici reali) {lean="none: Mathlib has no arithmetic-geometric mean and no link between it and elliptic integrals"}
In ingresso: numeri reali $e_1 > e_2 > e_3$ e una tolleranza $\varepsilon > 0$.

1. Poni $a = \sqrt{e_1 - e_3}$ e $b = \sqrt{e_1 - e_2}$.
2. Finché $a - b > \varepsilon a$, sostituisci $(a, b)$ con $\big( (a + b)/2, \sqrt{ab} \big)$.
3. Restituisci il periodo reale $2\pi/a$ di $dx/y$ su $y^2 = (x - e_1)(x - e_2)(x - e_3)$.
4. Ripeti i passi 1 e 2 con $b = \sqrt{e_2 - e_3}$. Restituisci il periodo puramente immaginario $2 \pi i/a$, per il laccio sopra $[e_2, e_1]$ (@exr:sdf-imaginary-period).
:::

```go file=examples/G6/periods/periods.go region=agm
// AGM returns the arithmetic-geometric mean of a >= b > 0.
func AGM(a, b float64) float64 {
    for i := 0; i < 64 && a-b > 1e-15*a; i++ {
        a, b = (a+b)/2, math.Sqrt(a*b)
    }
    return (a + b) / 2
}

// RealPeriod returns twice the integral of dx/y from e1 to infinity on
// y^2 = (x - e1)(x - e2)(x - e3) with e1 > e2 > e3.
func RealPeriod(e1, e2, e3 float64) float64 {
    return 2 * math.Pi / AGM(math.Sqrt(e1-e3), math.Sqrt(e1-e2))
}
```

Per $x^3 - x$ si ha $e_1 - e_2 = e_2 - e_3$, quindi i due periodi sono $\varpi_1$ e $i \varpi_1$.

## Lacci attorno a coppie di punti di diramazione

Su $y^2 = h(x)$, un laccio nel piano delle $x$ che circonda due radici di $h$ ed evita tutte le radici cambia il segno di $y$ due volte. Quindi si solleva a un laccio chiuso sulla superficie (@fig:sdf-hyperelliptic-cycles). L'integrale di $x^j \, dx/y$ lungo il sollevamento si calcola con una quadratura che segue $y$ lungo il laccio, come nella Sezione 1.6.

::: figure fig:sdf-hyperelliptic-cycles {fig=g6-sdf-hyperelliptic-cycles width=0.7}
Quattro lacci $c_1, \dots, c_4$ nel piano delle $x$, ognuno attorno a due radici consecutive di $x^5 - 1$. La rotazione $x \mapsto e^{2 \pi i/5} x$ manda ogni laccio nel successivo, e moltiplica il periodo di $dx/y$ per $e^{2 \pi i/5}$, a meno del segno che dipende dalla scelta del sollevamento.
:::

::: algorithm alg:sdf-loop-integral (Integrale lungo un poligono chiuso) {lean="none: the proof that the method is correct needs error bounds for the quadrature and for following the branch of the square root, which Mathlib does not have"}
In ingresso: un polinomio $h$ e una funzione $f(x, y)$; i vertici $c_0, \dots, c_{m - 1}$ di un poligono chiuso che evita le radici di $h$ e i poli di $f$; un valore $y_0$ con $y_0^2 = h(c_0)$; un numero $N$ di parti.

1. Poni $S = 0$ e $y = y_0$. Considera i lati $[c_i, c_{i + 1}]$ in ordine, con $c_m = c_0$, e dividi ognuno in $N$ parti uguali.
2. Su ogni parte prendi gli $8$ nodi $x_k$ e i pesi della regola di Gauss-Legendre. In ogni nodo, in ordine, sostituisci $y$ con la radice quadrata di $h(x_k)$ più vicina a $y$. Se $y$ è quasi equidistante dall'altra radice, fermati: $N$ è troppo piccolo. Altrimenti aggiungi a $S$ il peso moltiplicato per $f(x_k, y)$.
3. Segui $y$ fino alla fine del lato.
4. Restituisci $S$ e l'ultimo valore di $y$. Se è $y_0$, il sollevamento è chiuso e $S$ approssima $\int f(x, y) \, dx$ lungo di esso.
:::

La funzione `Loop` in `examples/G6/periods/periods.go` fa questo. Con $h = 1$ e $y_0 = 1$ si ottiene l'integrale di un differenziale $f(z) \, dz$ su $\mathbb{C}$. Per $dz/z$ e un quadrato attorno a $0$ dà $2 \pi i$ a $12$ decimali. Su $y^2 = x^5 - 1$, il laccio attorno a $1$ e $\zeta = e^{2 \pi i/5}$ dà un periodo di $dx/y$ di valore assoluto $2.9476974865$. Questo è $2 |1 - \zeta| \int_0^1 dx/\sqrt{1 - x^5}$, il valore che si ottiene restringendo il laccio ai segmenti da $0$ a $1$ e a $\zeta$.

::: check chk:sdf-integration
1. Dimostra che $d\bar{z}$ su $\mathbb{C}/\Lambda$ è chiusa, e trova i suoi periodi.
2. Sia $f$ una funzione olomorfa senza zeri su $X$. Dimostra che i periodi di $df/f$ sono multipli interi di $2 \pi i$.
3. Calcola $\int_2^\infty dx/\sqrt{(x - 2)(x - 1)(x + 2)}$ come valore di $1/M$, con due passi della media.
:::
