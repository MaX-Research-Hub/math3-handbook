---
title: Separazione delle variabili
source: content/C8-classical-mechanics/09-hamilton-jacobi/04-hjac-separation.md
source_hash: "7d904c42"
translator: agent
reviewed_by: ""
---

Con un grado di libertà un solo integrale risolve l'equazione di Hamilton-Jacobi. Con più gradi di libertà non esiste un metodo generale. Ma per alcuni sistemi, in coordinate ben scelte, l'equazione si spezza in $n$ problemi di una variabile [@landau1976, §48].

## L'idea

Cerchiamo una soluzione $S(q, P) = S_1(q^1, P) + \dots + S_n(q^n, P)$. Questo è il metodo della **separazione additiva delle variabili**. Ogni $S_j$ dipende da una delle posizioni, ma può dipendere da tutti i parametri $P$. Allora $p_j = \partial S/\partial q^j$ è una funzione $w_j(q^j, P)$ della propria posizione e dei parametri.

::: proposition prop:hjac-separation (Separazione)
Siano $I_1, \dots, I_n$ intervalli aperti e $V \subseteq \mathbb{R}^n$ aperto. Siano $w_j(q^j, P)$ lisce su $I_j \times V$ e $K$ liscia su $V$, con
$$ H\bigl( q, w_1(q^1, P), \dots, w_n(q^n, P) \bigr) = K(P) , \qquad \det\Bigl( \frac{\partial w_i}{\partial P_j} \Bigr) \ne 0 $$ {#eq:hjac-separated}
per ogni $q \in I_1 \times \dots \times I_n$ e $P \in V$. Scegli $c_j \in I_j$. Allora
$$ S(q, P) = \sum_{j = 1}^n\int_{c_j}^{q^j}w_j(s, P)\,ds $$ {#eq:hjac-quadratures}
è un integrale completo dell'equazione stazionaria. Funzioni $w_j$ di questo tipo esistono, localmente, in due casi.

1. $H$ è una catena: $H = H_1$ con $H_j = H_j(q^j, p_j, H_{j + 1})$ per $j < n$ e $H_n = H_n(q^n, p_n)$, e tutte le derivate parziali $\partial H_j/\partial p_j$ non sono $0$ nel punto considerato. I parametri sono i valori $P_j$ di $H_j$, e $K = P_1$.
2. $n = 2$ e $H = (A_1 + A_2)/(B_1 + B_2)$ con funzioni $A_j(q^j, p_j)$ e $B_j(q^j)$, dove $B_1 + B_2 \ne 0$ e $\partial A_j/\partial p_j \ne 0$ nel punto considerato. I parametri sono $E$ e una costante $\beta$, e $w_1$, $w_2$ risolvono
$$ A_1(q^1, w_1) - E\,B_1(q^1) = \beta , \qquad A_2(q^2, w_2) - E\,B_2(q^2) = -\beta . $$ {#eq:hjac-quotient}
:::

::: proof
Per il teorema fondamentale del calcolo $\partial S/\partial q^j = w_j$, e $S$ è liscia. Quindi l'@eq:hjac-separated dà l'@eq:hjac-kp, e la matrice delle derivate miste di $S$ è $(\partial w_i/\partial P_j)$.

*Caso 1.* Per il @thm:implicit-function l'equazione $H_n(q^n, w_n) = P_n$ ha una soluzione liscia $w_n(q^n, P_n)$. Allo stesso modo $H_j(q^j, w_j, P_{j + 1}) = P_j$ dà $w_j(q^j, P_j, P_{j + 1})$. Ponendo $p_i = w_i$ per ogni $i$ ottieni $H_j = P_j$ per ogni $j$, e $H = P_1$. La matrice $(\partial w_i/\partial P_j)$ è triangolare, con elementi diagonali $1/(\partial H_j/\partial p_j) \ne 0$.

*Caso 2.* Le funzioni $w_j$ esistono per lo stesso teorema. La somma delle equazioni dell'@eq:hjac-quotient è $A_1 + A_2 = E(B_1 + B_2)$, quindi $H = E$. Con $a_j = \partial A_j/\partial p_j$ le righe della matrice sono $(B_1/a_1, 1/a_1)$ e $(B_2/a_2, -1/a_2)$. Il suo determinante è $-(B_1 + B_2)/(a_1a_2) \ne 0$.
:::

Una coordinata $q^j$ che non compare in $H$ si separa subito: $w_j = P_j$ è costante. La proposizione dà condizioni sufficienti, non un criterio. La particella libera in $\mathbb{R}^n$ e una somma di oscillatori si separano in coordinate cartesiane.

## Il campo centrale

::: example ex:hjac-central (Un campo centrale in coordinate polari)
Nel piano del moto, una massa $m$ nell'energia potenziale $U(r)$ ha
$$ H = \frac1{2m}\Bigl( p_r^2 + \frac{p_\theta^2}{r^2} \Bigr) + U(r) , \qquad p_r = mr' , \quad p_\theta = mr^2\theta' . $$
Questa è una catena con $H_2 = p_\theta$. Quindi $w_\theta = M$ è il momento angolare, e
$$ w_r = \pm\sqrt{2m(E - U(r)) - \frac{M^2}{r^2}} , \qquad S = M\theta + \int w_r\,dr . $$ {#eq:hjac-central}
Sotto la radice c'è $2m(E - U_{\mathrm{eff}}(r))$ con il potenziale efficace (@def:nwtn-effective-potential). Mentre $r$ cresce, $w_r > 0$, e l'@eq:hjac-jacobi-stationary dà con $P = (E, M)$ e $K = E$
$$ \int\frac{m\,dr}{w_r} = t + \text{const} , \qquad \theta - \int\frac{M\,dr}{r^2w_r} = \text{const} . $$ {#eq:hjac-central-motion}
:::

La @fig:hjac-separation mostra i due momenti per l'orbita di esempio dell'@ex:nwtn-running-elements, con $m = 1$, $U = -1/r$, $E = -0.28$ e $M = 1.2$.

::: figure fig:hjac-separation {fig=c8-hjac-separation width=0.95}
I momenti separati dell'orbita di esempio. (a) La curva $p_r^2 = 2(E + 1/r) - M^2/r^2$ tra i punti di inversione $r = 1$ e $r = 18/7$. (b) Il momento $p_\theta = 1.2$ non dipende da $\theta$.
:::

## Punti di inversione

Vogliamo far partire l'integrale di $w_r$ in un punto di inversione. Questo punto dipende dai parametri, e lì $w_r = 0$. Il lemma seguente dice che questo non crea problemi.

::: lemma lem:hjac-turning (Partire da un punto di inversione)
Sia $g(r, P)$ liscia e sia $\rho(P)$ liscia con $g(\rho(P), P) = 0$ e $\partial g/\partial r > 0$ in $r = \rho(P)$. Sia $g > 0$ per $\rho(P) < r < R$. Allora $F(r, P) = \int_{\rho(P)}^r\sqrt{g(s, P)}\,ds$ è liscia per $\rho(P) < r < R$, e
$$ \frac{\partial F}{\partial P_j} = \int_{\rho(P)}^r\frac{\partial g/\partial P_j}{2\sqrt g}\,ds . $$ {#eq:hjac-turning}
:::

Lo dimostri nell'@exr:hjac-turning. In un punto di inversione superiore vale lo stesso, con i segni cambiati. Vicino a $r = \rho$ la funzione $F$ si comporta come $(r - \rho)^{3/2}$. Il moto si inverte lì e prosegue con $-w_r$.

## Il moto per quadratura

Un computer può valutare gli integrali dell'@eq:hjac-central-motion per ogni $U$. Agli estremi $1/w_r$ è infinito. La sostituzione
$$ r = \frac{r_{\min} + r_{\max}}2 - \frac{r_{\max} - r_{\min}}2\cos s , \qquad 0 \le s \le \pi , $$ {#eq:hjac-substitution}
elimina questo problema, perché $dr/ds$ si annulla anch'esso agli estremi, con la stessa rapidità di $w_r$.

::: algorithm alg:hjac-quadrature (Tempo e angolo lungo un'orbita centrale)
1. In ingresso: $m > 0$, $U$, $E$, $M > 0$, punti di inversione $r_{\min} < r_{\max}$ con $U_{\mathrm{eff}} = E$ e $U_{\mathrm{eff}}' \ne 0$ in tutti e due e $U_{\mathrm{eff}} < E$ fra essi, un estremo $0 < s_1 \le \pi$, e un numero $N$ di passi
2. poni $t = 0$ e $\theta = 0$
3. dividi $[0, s_1]$ in $N$ parti uguali, e prendi i tre punti di Gauss $s$ di ogni parte con i loro pesi $w$
4. per ognuno di questi punti: calcola $r$ con l'@eq:hjac-substitution, $\dfrac{dr}{ds} = \dfrac{r_{\max} - r_{\min}}2\sin s$ e $w_r = \sqrt{2m(E - U(r)) - M^2/r^2}$
5. aggiungi $w\,\dfrac{m}{w_r}\dfrac{dr}{ds}$ a $t$, e aggiungi $w\,\dfrac{M}{r^2w_r}\dfrac{dr}{ds}$ a $\theta$
6. restituisci $t$ e $\theta$, il tempo e l'angolo da $r_{\min}$ a $r(s_1)$
:::

```go file=examples/C8/hamjac/hamjac.go region=quadrature

// Quadrature returns the time and the angle along a central orbit from the
// turning point rmin to the point r(s1), for the mass m, the potential energy
// u, the energy e and the angular momentum mm. It uses n equal steps with
// three Gauss points each.
func Quadrature(m float64, u func(float64) float64, e, mm, rmin, rmax, s1 float64, n int) (t, theta float64) {
    node := [3]float64{-math.Sqrt(0.6), 0, math.Sqrt(0.6)}
    weight := [3]float64{5.0 / 9, 8.0 / 9, 5.0 / 9}
    mid, half := (rmin+rmax)/2, (rmax-rmin)/2
    step := s1 / float64(n)
    for k := 0; k < n; k++ {
        for i, x := range node {
            s := step * (float64(k) + (1+x)/2)
            w := step / 2 * weight[i]
            r := mid - half*math.Cos(s)
            dr := half * math.Sin(s)
            wr := math.Sqrt(2*m*(e-u(r)) - mm*mm/(r*r))
            t += w * m / wr * dr
            theta += w * mm / (r * r * wr) * dr
        }
    }
    return t, theta
}

```

Nessun punto di Gauss è un estremo della propria parte. Quindi $w_r > 0$ in ogni punto che usiamo. Un'orbita circolare ha $r_{\min} = r_{\max}$ e non è ammessa. Per $s_1 = \pi$ i risultati sono la metà del periodo radiale e la metà dell'angolo in un periodo radiale.

::: example ex:hjac-quadrature (Due orbite)
Per l'orbita di esempio, $s_1 = \pi$ e $N = 20$ danno $2t = 14.993321$, il periodo dell'@ex:nwtn-running-elements, e $2\theta = 2\pi$ a meno di $10^{-12}$. Per la rosetta della @fig:nwtn-rosette con $U = -1/r - 0.05/r^2$, $E = -0.33$ e $M = 1.2$, i punti di inversione sono $1$ e $67/33$. I risultati sono $2t = 11.718283$ e $2\theta = 6.513414$. L'angolo supera $2\pi$ di $0.230229$, che è la precessione del punto più vicino in ogni periodo radiale.
:::

::: check chk:hjac-separation
1. Scrivi i parametri e le funzioni $w_j$ per due oscillatori, $H = \frac12(p_1^2 + p_2^2) + \frac12(\nu_1^2(q^1)^2 + \nu_2^2(q^2)^2)$.
2. Un punto nel piano ha $H = \frac12(p_x^2 + p_y^2) + by$. Separa le variabili e trova un integrale completo.
3. Nel caso 1 della @prop:hjac-separation, perché $\partial H_j/\partial p_j$ deve essere diverso da $0$? Che cosa succede per il campo centrale in un punto di inversione?
:::
