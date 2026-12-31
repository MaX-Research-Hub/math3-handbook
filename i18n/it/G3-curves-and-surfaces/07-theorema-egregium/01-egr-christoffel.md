---
title: Il triedro di una carta e i simboli di Christoffel
source: content/G3-curves-and-surfaces/07-theorema-egregium/01-egr-christoffel.md
source_hash: "28056942"
translator: agent
reviewed_by: ""
---

Una curva nello spazio ha il triedro di Frenet, e le equazioni di Frenet del Capitolo 1 danno la derivata del triedro nel triedro stesso. Anche una carta di una superficie ha un triedro. In ogni punto di una carta $\mathbf{x}$, i vettori $\mathbf{x}_u$, $\mathbf{x}_v$ e la normale della carta $\mathbf{N}$ formano una base di $\mathbb{R}^3$. Scriviamo le derivate di questi tre vettori in questa base. In questo capitolo tutte le carte sono lisce, così possiamo prendere derivate di qualsiasi ordine e scambiare l'ordine delle derivate grazie al @thm:schwarz.

## Le derivate del triedro

Le derivate di $\mathbf{N}$ sono tangenti, poiché $\langle \mathbf{N}, \mathbf{N} \rangle = 1$, e l'@eq:gmap-weingarten le dà nella base $\mathbf{x}_u$, $\mathbf{x}_v$. Le derivate di $\mathbf{x}_u$ e $\mathbf{x}_v$ sono le derivate seconde $\mathbf{x}_{uu}$, $\mathbf{x}_{uv} = \mathbf{x}_{vu}$ e $\mathbf{x}_{vv}$. Hanno una parte normale e una parte tangente. Le parti normali sono $e$, $f$, $g$ per l'@eq:gmap-efg, poiché $\langle \mathbf{N}, \mathbf{x}_u \rangle = \langle \mathbf{N}, \mathbf{x}_v \rangle = 0$. Diamo un nome ai coefficienti delle parti tangenti.

::: definition def:egr-christoffel (Simboli di Christoffel)
Sia $\mathbf{x} \colon U \to S$ una carta con la normale della carta $\mathbf{N}$. I **simboli di Christoffel** di $\mathbf{x}$ sono le sei funzioni $\Gamma^k_{ij}$ su $U$, con $k = 1, 2$ e $ij = 11, 12, 22$, per cui
$$ \begin{aligned} \mathbf{x}_{uu} &= \Gamma^1_{11}\,\mathbf{x}_u + \Gamma^2_{11}\,\mathbf{x}_v + e\,\mathbf{N} , \\ \mathbf{x}_{uv} &= \Gamma^1_{12}\,\mathbf{x}_u + \Gamma^2_{12}\,\mathbf{x}_v + f\,\mathbf{N} , \\ \mathbf{x}_{vv} &= \Gamma^1_{22}\,\mathbf{x}_u + \Gamma^2_{22}\,\mathbf{x}_v + g\,\mathbf{N} . \end{aligned} $$ {#eq:egr-frame}
Scriviamo anche $\Gamma^k_{21} = \Gamma^k_{12}$, poiché $\mathbf{x}_{vu} = \mathbf{x}_{uv}$.
:::

::: lean def:egr-christoffel
:::

L'indice $1$ sta per $u$ e l'indice $2$ per $v$. Quindi $\Gamma^k_{ij}$ è il coefficiente del $k$-esimo vettore di base nella derivata dell'$i$-esimo vettore di base nella direzione $j$-esima. Insieme, l'@eq:egr-frame e l'@eq:gmap-weingarten danno le derivate di tutto il triedro. Sono le [equazioni di Gauss-Weingarten]{.idx}, e svolgono il ruolo delle equazioni di Frenet. La @fig:egr-frame mostra il triedro lungo una curva coordinata.

::: figure fig:egr-frame {fig=g3-egr-frame width=1.0}
Il triedro $\mathbf{x}_u$ (blu), $\mathbf{x}_v$ (arancione) e $\mathbf{N}$ (verde) della carta del toro in cinque punti della curva coordinata $v = 0.6$ (a sinistra). Il triedro ruota e i suoi vettori cambiano lunghezza lungo la curva. A destra: le tre componenti di $\mathbf{x}_{uu}$ nel triedro, $\Gamma^1_{11} = 0$, $\Gamma^2_{11} = (A + R\cos v)\sin v/R$ ed $e$, come funzioni di $v$, per $A = 2$ e $R = 0.8$. Non dipendono da $u$, poiché il toro è una superficie di rotazione, quindi sono costanti lungo la curva a sinistra. I punti segnano $v = 0.6$.
:::

## I simboli dalla prima forma fondamentale

Le equazioni di Gauss-Weingarten sembrano dati dello spazio attorno. I coefficienti $e$, $f$, $g$ e $a_{ij}$ dipendono dalla normale. I simboli di Christoffel no: sono determinati da $E$, $F$, $G$ e dalle loro derivate prime.

::: proposition prop:egr-christoffel-formulas (I simboli di Christoffel da E, F, G)
I simboli di Christoffel di una carta sono le soluzioni dei tre sistemi lineari
$$ \begin{aligned} E\,\Gamma^1_{11} + F\,\Gamma^2_{11} &= \tfrac12 E_u , & F\,\Gamma^1_{11} + G\,\Gamma^2_{11} &= F_u - \tfrac12 E_v , \\ E\,\Gamma^1_{12} + F\,\Gamma^2_{12} &= \tfrac12 E_v , & F\,\Gamma^1_{12} + G\,\Gamma^2_{12} &= \tfrac12 G_u , \\ E\,\Gamma^1_{22} + F\,\Gamma^2_{22} &= F_v - \tfrac12 G_u , & F\,\Gamma^1_{22} + G\,\Gamma^2_{22} &= \tfrac12 G_v . \end{aligned} $$ {#eq:egr-christoffel-systems}
Ogni sistema ha la matrice $M$ dell'@eq:ffm-matrix, quindi ha esattamente una soluzione. Se $F = 0$, allora
$$ \Gamma^1_{11} = \frac{E_u}{2E} , \quad \Gamma^2_{11} = -\frac{E_v}{2G} , \quad \Gamma^1_{12} = \frac{E_v}{2E} , \quad \Gamma^2_{12} = \frac{G_u}{2G} , \quad \Gamma^1_{22} = -\frac{G_u}{2E} , \quad \Gamma^2_{22} = \frac{G_v}{2G} . $$ {#eq:egr-christoffel-orthogonal}
:::

::: proof
Prendiamo il prodotto scalare di ogni riga dell'@eq:egr-frame con $\mathbf{x}_u$ e con $\mathbf{x}_v$. Il termine normale si annulla, e restano i primi membri dell'@eq:egr-christoffel-systems. Per i secondi membri servono i sei prodotti delle derivate seconde con $\mathbf{x}_u$ e $\mathbf{x}_v$. Le derivate di $E = \langle \mathbf{x}_u, \mathbf{x}_u \rangle$ e $G = \langle \mathbf{x}_v, \mathbf{x}_v \rangle$ danno
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_u \rangle = \tfrac12 E_u , \quad \langle \mathbf{x}_{uv}, \mathbf{x}_u \rangle = \tfrac12 E_v , \quad \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle = \tfrac12 G_u , \quad \langle \mathbf{x}_{vv}, \mathbf{x}_v \rangle = \tfrac12 G_v . $$
Le derivate di $F = \langle \mathbf{x}_u, \mathbf{x}_v \rangle$ danno $F_u = \langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle + \langle \mathbf{x}_u, \mathbf{x}_{uv} \rangle$ e $F_v = \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle + \langle \mathbf{x}_u, \mathbf{x}_{vv} \rangle$. Quindi
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle = F_u - \tfrac12 E_v , \qquad \langle \mathbf{x}_{vv}, \mathbf{x}_u \rangle = F_v - \tfrac12 G_u . $$ {#eq:egr-second-products}
Questo dà l'@eq:egr-christoffel-systems. Il determinante di ogni sistema è $EG - F^2 > 0$. Quando $F = 0$ ogni sistema si divide in due equazioni con un'incognita ognuna, e le loro soluzioni sono l'@eq:egr-christoffel-orthogonal.
:::

::: lean prop:egr-christoffel-formulas
:::

::: example ex:egr-polar (Il piano in coordinate polari)
La carta $\mathbf{x}(r, \theta) = (r\cos\theta, r\sin\theta, 0)$ con $r > 0$ ha $E = 1$, $F = 0$, $G = r^2$. Per l'@eq:egr-christoffel-orthogonal gli unici simboli non nulli sono
$$ \Gamma^1_{22} = -r , \qquad \Gamma^2_{12} = \frac1r . $$
Possiamo vederlo direttamente: $\mathbf{x}_{\theta\theta} = -(r\cos\theta, r\sin\theta, 0) = -r\,\mathbf{x}_r$ e $\mathbf{x}_{r\theta} = (-\sin\theta, \cos\theta, 0) = \frac1r\,\mathbf{x}_\theta$. Quindi i simboli di Christoffel di una superficie piatta possono non essere nulli. Dipendono dalle coordinate oltre che dalla superficie.
:::

::: example ex:egr-revolution (Superfici di rotazione)
Per la carta $\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$ della @prop:gcv-revolution, $E = \varphi^2$, $F = 0$, $G = 1$. Quindi $E_u = 0$ e $E_v = 2\varphi\varphi'$, e l'@eq:egr-christoffel-orthogonal dà
$$ \Gamma^1_{12} = \frac{\varphi'}{\varphi} , \qquad \Gamma^2_{11} = -\varphi\varphi' , $$
con gli altri quattro simboli nulli. Per il toro, $\varphi(v) = A + R\cos v$ è una funzione dell'angolo $v$ che non è la lunghezza d'arco. Allora $G = R^2$, e il secondo simbolo è $-\varphi\varphi'/R^2$.
:::

Un'isometria locale $\boldsymbol{\varphi}$ manda una carta $\mathbf{x}$ in una carta $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ con le stesse $E$, $F$, $G$ (@thm:ffm-isometry-criterion). Per la @prop:egr-christoffel-formulas, le due carte hanno anche gli stessi simboli di Christoffel. Un insetto che vive sulla superficie e può solo misurare lunghezze può calcolarli. Il Capitolo 8 mostra che cosa significano per l'insetto: danno la parte tangente dell'accelerazione di una curva.

## Calcolo dei simboli

La proposizione dà un algoritmo che usa solo le tre funzioni $E$, $F$, $G$. Non serve un'applicazione nello spazio.

::: algorithm alg:egr-christoffel (Simboli di Christoffel da una metrica)
Input: funzioni $E$, $F$, $G$ su $U$, un punto $(u, v)$ e un passo $h$.

1. Calcola le sei derivate prime di $E$, $F$, $G$ in $(u, v)$ con le differenze centrali di passo $h$.
2. Per ogni $ij = 11, 12, 22$, calcola i secondi membri dell'@eq:egr-christoffel-systems e risolvi il sistema con la matrice $M$ con la regola di Cramer.
3. Restituisci i sei simboli.
:::

::: lean alg:egr-christoffel
:::

```go file=examples/G3/surface/intrinsic.go region=christoffel
// Christoffel returns the symbols Gamma^k_ij at (u, v) as gam[k][i][j], where the index 0 stands for u and
// 1 for v. For each pair i, j it solves the two equations E Gamma^1 + F Gamma^2 = a, F Gamma^1 + G Gamma^2 = b,
// whose right sides a, b are the derivatives of E, F, G, found by central differences with the step h.
func Christoffel(m Metric, u, v, h float64) (gam [2][2][2]float64) {
    s := sample(m, u, v, h)
    E, F, G := s[1][1][0], s[1][1][1], s[1][1][2]
    Eu, Fu, Gu := s.du(0, h), s.du(1, h), s.du(2, h)
    Ev, Fv, Gv := s.dv(0, h), s.dv(1, h), s.dv(2, h)
    rhs := [2][2][2]float64{
        {{Eu / 2, Fu - Ev/2}, {Ev / 2, Gu / 2}},
        {{Ev / 2, Gu / 2}, {Fv - Gu/2, Gv / 2}},
    }
    det := E*G - F*F
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            a, b := rhs[i][j][0], rhs[i][j][1]
            gam[0][i][j] = (G*a - F*b) / det
            gam[1][i][j] = (E*b - F*a) / det
        }
    }
    return gam
}
```

Un `Metric` è una funzione Go che restituisce $E$, $F$, $G$ in un punto. La funzione `Induced` trasforma una carta nella metrica calcolata dall'@alg:ffm-coefficients. I test verificano il piano polare dell'@ex:egr-polar con precisione $10^{-7}$. Sul toro verificano anche l'@eq:egr-frame: il vettore $\mathbf{x}_{uu} - \Gamma^1_{11}\mathbf{x}_u - \Gamma^2_{11}\mathbf{x}_v$ è normale alla superficie.

::: check chk:egr-christoffel
1. Trova i simboli di Christoffel della carta $(u, v, 0)$ del piano e della carta $(\cos u, \sin u, v)$ del cilindro.
2. Una carta ha $E = G = \lambda(u, v)$ e $F = 0$. Scrivi i suoi sei simboli di Christoffel con $\lambda$ e le sue derivate.
:::
