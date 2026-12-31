---
title: Integrazione delle forme
source: content/G4-manifolds/09-integration-stokes/04-stk-integration.md
source_hash: "92d88150"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 ha calcolato il pullback della forma $\eta = x \, dy$ della circonferenza unitaria con $c(t) = (\cos t, \sin t)$ e ha trovato $c^*\eta = \cos^2 t \, dt$, il cui integrale su un periodo è $\pi$. Quel numero non dipende dalla parametrizzazione, purché percorra la curva in senso antiorario. Se la percorre in senso orario, il numero è $-\pi$. In questa sezione l'integrale di una forma di grado massimo su una varietà orientata è definito in questo modo, carta per carta, e incollato con una partizione dell'unità.

## In una carta

Su un insieme aperto $U$ di $\mathbb{R}^n$ o di $\mathbb{H}^n$, una $n$-forma è $\omega = f \, dx^1 \wedge \dots \wedge dx^n$ per una funzione $f$. Se $\omega$ ha supporto compatto, poni $\int_U \omega = \int_U f$, l'integrale di N2. Sia $G \colon U' \to U$ un diffeomorfismo. Allora $G^*\omega = (f \circ G) \det(dG) \, dy^1 \wedge \dots \wedge dy^n$ per la @prop:dfm-top-pullback, e il @thm:change-of-variables contiene il fattore $|\det dG|$. Quindi
$$ \int_{U'} G^*\omega = \pm \int_U \omega , $$ {#eq:stk-change-sign}
con $+$ se $\det dG > 0$ su $U'$ e $-$ se $\det dG < 0$ su $U'$. L'integrale di una forma è l'integrale di una funzione con un segno che registra l'orientamento. Per la circonferenza, la carta $t \mapsto c(t)$ e la carta $t \mapsto c(-t)$ danno $\pi$ e $-\pi$.

## Su una varietà

::: definition def:stk-integral (Integrale di una forma) {lean="none: Mathlib has no integral of a differential form over a manifold"}
Sia $M$ una varietà orientata di dimensione $n$, con o senza bordo, e sia $\omega$ una $n$-forma su $M$ con supporto compatto.

1. Se $\operatorname{supp} \omega$ sta nel dominio $U$ di una carta $x$ positiva o negativa, con segno $\epsilon = \pm 1$, allora $\int_M \omega = \epsilon \int_{x(U)} (x^{-1})^*\omega$.
2. In generale, prendi un atlante $\{(U_\alpha, x_\alpha)\}$ di carte positive o negative e una partizione dell'unità $\{\rho_\alpha\}$ con $\operatorname{supp} \rho_\alpha \subseteq U_\alpha$, e poni
$$ \int_M \omega = \sum_\alpha \int_M \rho_\alpha \, \omega . $$ {#eq:stk-integral-sum}

Questo numero è l'**integrale della forma differenziale** $\omega$ su $M$. Per $n = 0$, $\int_M f$ è la somma dei $\pm f(p)$ sui punti, con i loro segni.
:::

La somma nell'@eq:stk-integral-sum è finita: l'insieme compatto $\operatorname{supp} \omega$ incontra solo un numero finito di supporti dei $\rho_\alpha$, poiché questi formano una famiglia localmente finita. Ogni termine è un integrale in una carta, per la parte 1. La @fig:stk-partition-integral mostra la somma per la forma d'area di $S^2$ e due carte stereografiche.

::: theorem thm:stk-integral-well-defined (L'integrale è ben definito) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
L'integrale della @def:stk-integral non dipende dalla scelta delle carte e della partizione dell'unità. È lineare in $\omega$, e $\int_{-M} \omega = -\int_M \omega$. Se $F \colon N \to M$ è un diffeomorfismo che conserva l'orientamento, allora $\int_N F^*\omega = \int_M \omega$. Se $\omega$ è un multiplo non negativo di una forma di volume positiva, allora $\int_M \omega \ge 0$, e $\int_M \omega > 0$ se il multiplo è positivo in qualche punto.
:::

::: proof
Nella parte 1 della definizione, sia $y$ una seconda carta su $V \supseteq \operatorname{supp} \omega$, con segno $\epsilon'$. La transizione $G = x \circ y^{-1}$ ha $\det dG$ di segno $\epsilon \epsilon'$, e $(y^{-1})^*\omega = G^*(x^{-1})^*\omega$ su $y(U \cap V)$. Le due forme hanno supporto nelle immagini di $U \cap V$, quindi l'@eq:stk-change-sign con il segno $\epsilon \epsilon'$ dà $\epsilon' \int (y^{-1})^*\omega = \epsilon \int (x^{-1})^*\omega$.

Sia $\{\sigma_\beta\}$ una seconda partizione dell'unità per un secondo atlante di questo tipo. Ogni prodotto $\rho_\alpha \sigma_\beta \omega$ ha supporto compatto in una carta di ognuno dei due atlanti, e solo un numero finito non è $0$. Per la parte 1 e la linearità in una carta,
$$ \sum_\alpha \int_M \rho_\alpha \omega = \sum_\alpha \sum_\beta \int_M \rho_\alpha \sigma_\beta \omega = \sum_\beta \int_M \sigma_\beta \omega . $$
La linearità segue dalla linearità in ogni carta. Una carta positiva di $M$ è una carta negativa di $-M$, e viceversa, quindi cambia ogni segno $\epsilon$, e con esso ogni termine. Se $F$ conserva l'orientamento, allora $x \circ F$ è una carta di $N$ con lo stesso segno di $x$, per ogni carta $x$ di $M$. Le funzioni $\rho_\alpha \circ F$ formano una partizione dell'unità per queste carte. Gli integrali nelle carte $x \circ F$ di $F^*(\rho_\alpha \omega)$ e quelli nella carta $x$ di $\rho_\alpha \omega$ sono gli stessi integrali. Infine, in una carta di segno $\epsilon$, un multiplo non negativo di una forma di volume positiva ha coefficiente $f$ con $\epsilon f \ge 0$. Se il multiplo è positivo in $p$, prendi $\alpha$ con $\rho_\alpha(p) > 0$. Il termine $\rho_\alpha \omega$ integra una funzione continua $\epsilon \rho_\alpha f \ge 0$ che è positiva su un insieme aperto, quindi il termine è positivo.
:::

## Insiemi di misura nulla

Le coordinate sferiche coprono la sfera tranne un semicerchio chiuso. Una carta può non coprire tutto, purché ciò che lascia fuori sia sottile. Un insieme chiuso $K \subseteq M$ ha misura nulla se $x(K \cap U)$ ha misura nulla in ogni carta $(U, x)$, per esempio un pezzo compatto di una sottovarietà di dimensione minore.

::: lemma lem:stk-null-sets (Carte che tralasciano un insieme di misura nulla) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
Sia $(U, x)$ una carta positiva di una varietà orientata $M$ tale che $K = M \setminus U$ abbia misura nulla. Allora $\int_M \omega = \int_{x(U)} (x^{-1})^*\omega$ per ogni $n$-forma $\omega$ con supporto compatto, dove il secondo membro può essere un integrale improprio assolutamente convergente.
:::

::: proof
Prendi la somma dell'@eq:stk-integral-sum. In ogni carta $x_\alpha$, l'insieme $x_\alpha(K \cap U_\alpha)$ ha misura nulla, quindi il termine $\int_M \rho_\alpha \omega$ è l'integrale sull'immagine di $U_\alpha \setminus K = U_\alpha \cap U$. Su $U_\alpha \cap U$ passa alla carta $x$, per l'@eq:stk-change-sign. La somma dei termini è allora l'integrale su $x(U)$ di $(x^{-1})^*(\sum_\alpha \rho_\alpha \omega) = (x^{-1})^*\omega$.
:::

::: proposition prop:stk-sphere-area (L'area della sfera) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
La forma d'area $\omega$ di $S^2$ (@eq:dfm-area-form) ha $\int_{S^2} \omega = 4\pi$ con l'orientamento esterno.
:::

::: proof
La carta sferica $(\varphi, \theta) \in (0, \pi) \times (0, 2\pi)$ è positiva, e tralascia un semicerchio chiuso, che ha misura nulla. In essa $\omega = \sin\varphi \, d\varphi \wedge d\theta$ (@eq:dfm-area-spherical). Per il @lem:stk-null-sets,
$$ \int_{S^2} \omega = \int_0^{2\pi} \int_0^\pi \sin\varphi \, d\varphi \, d\theta = 2\pi \cdot 2 = 4\pi . $$
:::

La carta $\varphi_N$ dà lo stesso numero con più lavoro. Tralascia solo il polo nord, è negativa, e l'@eq:dfm-area-stereo dà $\int_{S^2} \omega = -\int_{\mathbb{R}^2} \big(-4(1 + u^2 + v^2)^{-2}\big) \, du \, dv = 2\pi \int_0^\infty 4 r (1 + r^2)^{-2} \, dr = 4\pi$.

::: figure fig:stk-partition-integral {fig=g4-stk-partition-integral width=1.0}
L'integrale come somma sulle carte. (a) La sfera con la funzione $\rho_N$ della partizione dell'unità, $1$ sotto $z = -1/2$ e $0$ sopra $z = 1/2$, come ombreggiatura. (b) Il valore assoluto della funzione integranda di $\rho_N \omega$ nella carta $\varphi_N$ come ombreggiatura, con supporto nel disco $u^2 + v^2 \le 3$. (c) La stessa funzione moltiplicata per $r$, in funzione di $r = \sqrt{u^2 + v^2}$. L'area sotto la curva è $1$, quindi la parte di $\rho_N \omega$ è $2\pi$. La parte di $\rho_S \omega$ in $\varphi_S$ è la stessa per la simmetria $z \mapsto -z$, e la somma è $4\pi$.
:::

::: proposition prop:stk-torus-area (L'area del toro) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
Sia $T$ il toro di rotazione con raggi $R > r > 0$, immagine di $\psi(u, v) = \big((R + r\cos v)\cos u, \ (R + r\cos v)\sin u, \ r\sin v\big)$, con la normale esterna $N$. La sua forma d'area $\mu = (i_N \, dx \wedge dy \wedge dz)|_T$ ha $\int_T \mu = 4\pi^2 R r$.
:::

::: proof
Le derivate parziali danno $\psi_u \times \psi_v = r(R + r\cos v) N$ con $R + r\cos v > 0$. Quindi $\psi^*\mu = \det(N, \psi_u, \psi_v) \, du \wedge dv = N \cdot (\psi_u \times \psi_v) \, du \wedge dv = r(R + r\cos v) \, du \wedge dv$, e la carta su $(0, 2\pi)^2$ è positiva. Tralascia due circonferenze. Per il @lem:stk-null-sets, $\int_T \mu = \int_0^{2\pi}\!\int_0^{2\pi} r(R + r\cos v) \, du \, dv = 4\pi^2 R r$.
:::

## Integrali su sottovarietà

Una $k$-forma $\omega$ su una varietà $N$ si può integrare su una sottovarietà compatta orientata di dimensione $k$, $S \subseteq N$, con o senza bordo: poni $\int_S \omega = \int_S \iota^*\omega$ per l'inclusione $\iota$. Per una curva in $\mathbb{R}^n$ questo è l'integrale di linea di N2, e per una superficie in $\mathbb{R}^3$ è il flusso di N2, poiché tutti e due sono integrali di un pullback in una carta positiva. Per la forma angolare $d\theta$ della @prop:dfm-angle-form, la carta $c(t)$ su $(0, 2\pi)$ tralascia un punto e il pullback di $d\theta$ è $dt$, quindi
$$ \int_{S^1} d\theta = 2\pi . $$ {#eq:stk-angle-integral}
Il toro $T^2$ con la forma $d\theta \wedge d\varphi$ dei suoi angoli dà $\int_{T^2} d\theta \wedge d\varphi = 4\pi^2$ nello stesso modo.

## Integrali con il calcolatore

Le carte e una partizione dell'unità danno anche un metodo di calcolo. Ogni termine dell'@eq:stk-integral-sum è l'integrale di una funzione liscia con supporto compatto in $\mathbb{R}^n$, che una regola di quadratura calcola bene.

::: algorithm alg:stk-integrate (L'integrale di una 2-forma su $S^2$ con le carte)
In ingresso: un campo vettoriale $F$ su $\mathbb{R}^3$, che rappresenta la $2$-forma $\Phi_F = F_1 \, dy \wedge dz + F_2 \, dz \wedge dx + F_3 \, dx \wedge dy$; il numero di sottointervalli e di nodi di Gauss-Legendre.

1. Poni $\rho_S = h(z + 1/2)$ e $\rho_N = 1 - \rho_S$, con la funzione liscia a gradino $h$ dell'@eq:pou-step su $[0, 1]$. Allora $\rho_N$ si annulla per $z \ge 1/2$, e $\rho_S$ per $z \le -1/2$.
2. Nella carta $\varphi_N$, il supporto di $\rho_N$ è il disco $u^2 + v^2 \le 3$. Integra $\rho_N \, F(\psi) \cdot (\psi_u \times \psi_v)$ su di esso in coordinate polari, dove $\psi = \varphi_N^{-1}$, e moltiplica per il segno $-1$ della carta.
3. Fai lo stesso per $\rho_S$ nella carta $\varphi_S$, con il segno $+1$.

In uscita: le due parti e la loro somma, $\int_{S^2} \Phi_F$.
:::

```go file=examples/G4/integrate/integrate.go region=chart
// ChartPart is the integral of rho * Phi_F over S^2 in the chart from the pole s, where rho is the function of the
// partition of unity that vanishes near that pole. The support lies in the disc u^2 + v^2 <= 3, which the
// computation covers in polar coordinates. The sign of the chart is applied.
func ChartPart(F Field, s float64, m, n int) float64 {
    rho := func(p Vec) float64 {
        if s > 0 {
            return 1 - RhoSouth(p)
        }
        return RhoSouth(p)
    }
    sg := StereoSign(s)
    return sg * Quad2(func(r, t float64) float64 {
        u, v := r*math.Cos(t), r*math.Sin(t)
        p, pu, pv := Stereo(s, u, v)
        return rho(p) * F(p).Dot(Cross(pu, pv)) * r
    }, 0, math.Sqrt(3), 0, 2*math.Pi, m, n)
}

// SphereIntegral is the integral of Phi_F over S^2 with the outward orientation, as the sum of the two chart parts
// (alg:stk-integrate). It returns the total and the parts from the north and the south charts.
func SphereIntegral(F Field, m, n int) (total, north, south float64) {
    north, south = ChartPart(F, 1, m, n), ChartPart(F, -1, m, n)
    return north + south, north, south
}
```

Per $F(p) = p$, la restrizione di $\Phi_F$ è la forma d'area, e il programma restituisce le due parti $2\pi$ e $2\pi$ e la somma $4\pi$ con un errore di $10^{-10}$. Per $F = \operatorname{curl} G$ di un campo polinomiale casuale $G$, la somma è $0$ con un errore di $10^{-10}$, come prevede la @sec:stk-stokes. Il toro della @prop:stk-torus-area richiede una sola carta, e il programma restituisce $4\pi^2 R r$.

::: check chk:stk-integration
1. Calcola $\int_{S^1} (x \, dy - y \, dx)$ con la carta $c(t)$, e poi con la carta oraria $c(-t)$.
2. Sia $\omega = dx \wedge dy$ sul disco unitario con l'orientamento standard, e $G(r, t) = (r\cos t, r\sin t)$ su $(0, 1) \times (0, 2\pi)$. Usa l'@eq:stk-change-sign e il @lem:stk-null-sets per trovare $\int \omega$.
3. Perché la definizione richiede che $\omega$ abbia supporto compatto? Dai una forma su $\mathbb{R}$ per cui la somma dell'@eq:stk-integral-sum ha infiniti termini non nulli.
:::
