---
title: I teoremi classici
source: content/G4-manifolds/09-integration-stokes/06-stk-classical.md
source_hash: "ead24427"
translator: agent
reviewed_by: ""
---

Prendi l'emisfero superiore $H$ di $S^2$ con la normale esterna, e il campo $\mathbf{F} = (-y, x, 0)$, che ruota attorno all'asse $z$. Il suo rotore è $(0, 0, 2)$. Il flusso del rotore attraverso $H$ è $\iint_H 2 N_z \, dA$, e $N_z \, dA$ è l'area dell'ombra di $H$ sul piano $xy$, quindi il flusso è $2\pi$. Lungo l'equatore, percorso in senso antiorario visto dall'alto, $\mathbf{F} \cdot d\mathbf{r} = (\sin^2 t + \cos^2 t) \, dt$, e anche l'integrale di linea è $2\pi$. Questo è il teorema di Stokes di N2, e questa sezione mostra che è un caso del @thm:stk-stokes, come i teoremi di Green e di Gauss.

## Il dizionario

Su un insieme aperto di $\mathbb{R}^3$, il Capitolo 8 ha associato un campo vettoriale $\mathbf{F}$ alla $1$-forma $\omega_{\mathbf{F}} = F_1 \, dx + F_2 \, dy + F_3 \, dz$ e alla $2$-forma $\Phi_{\mathbf{F}} = i_{\mathbf{F}} \, \mathrm{vol}$, e una funzione $g$ alla $3$-forma $g \, \mathrm{vol}$. Allora $d$ è il gradiente, il rotore e la divergenza (@prop:dfm-grad-curl-div). Gli integrali di queste forme sono gli integrali del calcolo vettoriale.

::: lemma lem:stk-dictionary (Integrali di linea e flussi) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
1. Per una curva compatta orientata $C$ con la tangente unitaria $\mathbf{T}$, $\int_C \omega_{\mathbf{F}} = \int_C \mathbf{F} \cdot \mathbf{T} \, ds$.
2. Per una superficie compatta orientata $S$ con la normale unitaria $\mathbf{N}$ del suo orientamento, $\iota^*\Phi_{\mathbf{F}} = (\mathbf{F} \cdot \mathbf{N}) \, dA$, dove $dA = \iota^*(i_{\mathbf{N}} \mathrm{vol})$ è la forma d'area. Quindi $\int_S \Phi_{\mathbf{F}} = \iint_S \mathbf{F} \cdot \mathbf{N} \, dA$, il flusso.
:::

::: proof
1. In una carta positiva $c(t)$, $c^*\omega_{\mathbf{F}} = \mathbf{F}(c) \cdot c' \, dt$, con $c' = |c'| \mathbf{T}$, e $|c'| \, dt$ è la lunghezza d'arco.
2. In $p \in S$ scrivi $\mathbf{F} = (\mathbf{F} \cdot \mathbf{N}) \mathbf{N} + \mathbf{T}$ con $\mathbf{T} \in T_pS$. Per $v, w \in T_pS$, $(i_{\mathbf{T}} \mathrm{vol})(v, w) = \det(\mathbf{T}, v, w) = 0$, poiché tre vettori di un piano sono linearmente dipendenti. Quindi $\iota^*\Phi_{\mathbf{F}} = (\mathbf{F} \cdot \mathbf{N}) \, \iota^*(i_{\mathbf{N}} \mathrm{vol})$. La forma $\iota^*(i_{\mathbf{N}}\mathrm{vol})$ è la forma d'area della @prop:stk-level-set-orientable, e in una carta positiva $\psi$ è $|\psi_u \times \psi_v| \, du \wedge dv$, l'elemento d'area di N2.
:::

## Tre teoremi

Un dominio compatto con bordo liscio in $\mathbb{R}^n$ è un insieme compatto $D$ che è una varietà di dimensione $n$ con bordo in $\mathbb{R}^n$, come una palla chiusa, una corona circolare o un toro pieno. Ha l'orientamento di $\mathbb{R}^n$, e il suo bordo è un'ipersuperficie compatta. La @fig:stk-classical mostra i tre casi affiancati.

::: figure fig:stk-classical {fig=g4-stk-classical width=1.0}
Un teorema in tre dimensioni. (a) Una curva da $a$ a $b$, con $\int_C df = f(b) - f(a)$. (b) Una regione piana con un foro, con il bordo esterno in senso antiorario e il bordo interno in senso orario, per il teorema di Green. (c) Una regione solida con la normale esterna sul suo bordo, per il teorema della divergenza. In ogni riquadro il bordo ha l'orientamento della @def:stk-boundary-orientation.
:::

::: proposition prop:stk-green (Teorema di Green) {lean="none: Mathlib has the divergence theorem only for rectangles and boxes"}
Sia $D \subseteq \mathbb{R}^2$ un dominio compatto con bordo liscio, e siano $P$ e $Q$ lisce vicino a $D$. Allora
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dx \, dy , $$
dove $\partial D$ ha l'orientamento del bordo: ogni curva di bordo è percorsa con $D$ alla sua sinistra.
:::

::: proof
Applica il @thm:stk-stokes a $\omega = P \, dx + Q \, dy$, con $d\omega = (Q_x - P_y) \, dx \wedge dy$. In un punto del bordo con la normale esterna $N$, un vettore tangente $v$ è positivo se $(N, v)$ ruota in senso antiorario. Allora $v$ è $N$ ruotato di $\pi/2$ in senso antiorario, che punta lungo il bordo con $D$ a sinistra.
:::

Questo è il @thm:green-general di N2 per bordi lisci: la curva esterna è percorsa in senso antiorario e le curve interne in senso orario, come nella @fig:stk-boundary.

::: proposition prop:stk-gauss (Teorema della divergenza di Gauss) {lean="none: Mathlib has the divergence theorem only for rectangles and boxes"}
Sia $D \subseteq \mathbb{R}^3$ un dominio compatto con bordo liscio, con la normale unitaria esterna $\mathbf{N}$, e sia $\mathbf{F}$ un campo vettoriale liscio vicino a $D$. Allora
$$ \iiint_D \operatorname{div} \mathbf{F} \, dV = \iint_{\partial D} \mathbf{F} \cdot \mathbf{N} \, dA . $$ {#eq:stk-gauss}
:::

::: proof
Applica il @thm:stk-stokes a $\Phi_{\mathbf{F}}$, con $d\Phi_{\mathbf{F}} = (\operatorname{div} \mathbf{F}) \, \mathrm{vol}$. L'orientamento del bordo mette la normale esterna per prima, quindi è l'orientamento di $\partial D$ dato da $\mathbf{N}$, e il @lem:stk-dictionary trasforma $\int_{\partial D} \Phi_{\mathbf{F}}$ nel flusso.
:::

Ritroviamo così il @thm:gauss-general di N2 per bordi lisci. I domini con spigoli, come il cubo, sono varietà con angoli, come nella @sec:stk-stokes.

::: proposition prop:stk-classical-stokes (Teorema di Stokes per le superfici) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
Sia $S \subseteq \mathbb{R}^3$ una superficie compatta orientata con bordo, con la normale unitaria $\mathbf{N}$ del suo orientamento, e sia $\mathbf{F}$ un campo vettoriale liscio vicino a $S$. Allora
$$ \iint_S (\operatorname{curl} \mathbf{F}) \cdot \mathbf{N} \, dA = \int_{\partial S} \mathbf{F} \cdot \mathbf{T} \, ds , $$
dove $\mathbf{T}$ è la tangente unitaria dell'orientamento del bordo: $\mathbf{N} \times \mathbf{T}$ punta verso l'interno di $S$.
:::

::: proof
Applica il @thm:stk-stokes a $\iota^*\omega_{\mathbf{F}}$ su $S$, con $d\omega_{\mathbf{F}} = \Phi_{\operatorname{curl} \mathbf{F}}$, e usa il @lem:stk-dictionary nei due membri. In $p \in \partial S$, sia $\mathbf{n}$ il vettore uscente di $S$, tangente a $S$. Allora $\mathbf{T}$ è positivo se $(\mathbf{n}, \mathbf{T})$ è positivo in $T_pS$, cioè $\det(\mathbf{N}, \mathbf{n}, \mathbf{T}) > 0$, quindi $\mathbf{T} = \mathbf{N} \times \mathbf{n}$. Allora $\mathbf{N} \times \mathbf{T} = -\mathbf{n}$ punta verso l'interno di $S$.
:::

Questo è il @thm:stokes-surface di N2, la regola della mano destra: cammina lungo $\partial S$ con la testa rivolta nel verso di $\mathbf{N}$, e $S$ sta alla tua sinistra. I teoremi di Green, di Gauss e di Stokes e il teorema fondamentale per gli integrali di linea dei gradienti sono un unico teorema sulle forme.

## I due membri con il calcolatore

::: algorithm alg:stk-stokes-check (I due membri del teorema di Stokes)
In ingresso: un campo vettoriale polinomiale $\mathbf{F}$ su $\mathbb{R}^3$; un dominio: l'emisfero superiore, la superficie laterale del cilindro $x^2 + y^2 = 1$, $0 \le z \le h$, oppure il toro pieno con i raggi $R > r$.

1. Calcola $\operatorname{curl} \mathbf{F}$ e $\operatorname{div} \mathbf{F}$ esattamente, come polinomi.
2. Primo membro: integra il pullback di $d\omega$ in una carta che omette un insieme di misura nulla (@lem:stk-null-sets). Per l'emisfero e il cilindro, $d\omega_{\mathbf{F}} = \Phi_{\operatorname{curl} \mathbf{F}}$ nella carta sferica e in quella cilindrica. Per il toro pieno, $d\Phi_{\mathbf{F}} = (\operatorname{div} \mathbf{F}) \, \mathrm{vol}$ nella carta $(\rho, u, v)$ con determinante jacobiano $\rho(R + \rho \cos v)$.
3. Secondo membro: integra $\omega$ su ogni componente del bordo con il suo orientamento indotto. L'equatore è percorso in senso antiorario visto dall'alto. La circonferenza inferiore del cilindro è percorsa in senso antiorario e quella superiore in senso orario. Per il toro, prendi il flusso di $\mathbf{F}$ con la normale esterna.

In uscita: i due membri, che coincidono entro l'errore della quadratura.
:::

```go file=examples/G4/integrate/integrate.go region=stokes
// HemisphereStokes returns both sides of Stokes's theorem for the 1-form F . dx on the upper hemisphere z >= 0 of
// S^2 with the outward normal (alg:stk-stokes-check): the integral of d(F . dx) = Phi_{curl F} over the hemisphere,
// in spherical coordinates, and the integral of F . dx along the equator run counterclockwise seen from above.
func HemisphereStokes(F PolyField, m, n int) (lhs, rhs float64) {
    G := F.Curl().Field()
    lhs = Quad2(func(phi, th float64) float64 {
        p := Vec{math.Sin(phi) * math.Cos(th), math.Sin(phi) * math.Sin(th), math.Cos(phi)}
        return G(p).Dot(p) * math.Sin(phi)
    }, 0, math.Pi/2, 0, 2*math.Pi, m, n)
    c, dc := circle(1, 0)
    rhs = LineIntegral(F.Field(), c, dc, 0, 2*math.Pi, m, n)
    return
}
```

Per tre campi casuali con componenti polinomiali di grado al più $4$, i due membri coincidono a $10^{-10}$ su tutti e tre i domini, e anche sul toro con un disco rimosso (@exr:stk-compute). Per il campo $(-y, x, 0)$ sull'emisfero i due membri valgono $2\pi$.

::: check chk:stk-classical
1. Usa la @prop:stk-gauss per trovare il flusso di $\mathbf{F} = (x, y, z)$ attraverso la sfera unitaria.
2. Sulla superficie laterale del cilindro dell'@alg:stk-stokes-check con la normale esterna, perché la circonferenza superiore è percorsa in senso orario vista dall'alto?
3. Calcola $\iint_D dx \, dy$ per il disco unitario $D$ dall'integrale sul bordo di $\frac{1}{2}(x \, dy - y \, dx)$.
:::
