---
title: Il Theorema Egregium
source: content/G3-curves-and-surfaces/07-theorema-egregium/03-egr-theorem.md
source_hash: "d6c82e37"
translator: agent
reviewed_by: ""
---

L'equazione di Gauss della @sec:egr-compatibility dà la curvatura gaussiana attraverso i simboli di Christoffel, e questi si ricavano dalla prima forma fondamentale. Questa sezione enuncia il risultato, lo dimostra una seconda volta con una formula pubblicata da Brioschi, e adatta la formula alle coordinate ortogonali e alle coordinate isoterme.

## Il teorema

::: theorem thm:egr-theorema-egregium (Theorema Egregium)
La curvatura gaussiana di una superficie regolare dipende solo dalla sua prima forma fondamentale. In una carta, $K$ è una funzione di $E$, $F$, $G$ e delle loro derivate prime e seconde. Se $\boldsymbol{\varphi} \colon V \to \bar S$ è un'isometria locale di un insieme aperto $V \subseteq S$, allora
$$ \bar K(\boldsymbol{\varphi}(\mathbf{p})) = K(\mathbf{p}) \quad\text{per ogni } \mathbf{p} \in V . $$ {#eq:egr-keeps-k}
:::

::: proof
Per l'@eq:egr-gauss, $K = -\frac1E\big( (\Gamma^2_{12})_u - (\Gamma^2_{11})_v + \Gamma^1_{12}\Gamma^2_{11} + \Gamma^2_{12}\Gamma^2_{12} - \Gamma^1_{11}\Gamma^2_{12} - \Gamma^2_{11}\Gamma^2_{22} \big)$. Per la @prop:egr-christoffel-formulas, i simboli sono funzioni di $E$, $F$, $G$ e delle loro derivate prime, quindi $K$ è una funzione di $E$, $F$, $G$ e delle loro derivate fino al secondo ordine. Sia ora $\mathbf{p} \in V$. Come abbiamo visto dopo la @def:ffm-local-isometry, $\boldsymbol{\varphi}$ è un diffeomorfismo di un intorno aperto $V_0 \subseteq V$ di $\mathbf{p}$ su un insieme aperto di $\bar S$. Prendiamo una carta $\mathbf{x} \colon U \to V_0$ in $\mathbf{p}$. Allora $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ è una carta di $\bar S$, e per il @thm:ffm-isometry-criterion ha le stesse $E$, $F$, $G$ di $\mathbf{x}$. Quindi la formula dà lo stesso valore in $\mathbf{x}^{-1}(\mathbf{p})$ per tutte e due le carte, e $\bar K(\boldsymbol{\varphi}(\mathbf{p})) = K(\mathbf{p})$.
:::

Questo è il **Theorema Egregium**. Quindi $K$ è una proprietà della superficie come la vedono i suoi abitanti. Possono misurare le lunghezze delle curve sulla superficie, e da queste ottenere $E$, $F$, $G$ in una qualsiasi carta, e poi $K$. Le curvature principali non sono proprietà di questo tipo: il piano e il cilindro sono localmente isometrici (@sec:ffm-isometries), ma il piano ha $k_1 = k_2 = 0$ e il cilindro ha $k_2 = -1/r$. Solo il loro prodotto è fissato. La @fig:egr-helicoid-catenoid mostra la famiglia della @prop:ffm-helicoid-catenoid. Tutte le sue superfici sono localmente isometriche, e $K$ ha lo stesso valore nei punti corrispondenti.

::: figure fig:egr-helicoid-catenoid {fig=g3-egr-helicoid-catenoid width=1.0}
Le superfici $\mathbf{x}_t$ dell'@eq:ffm-family per $t = 0$ (il catenoide), $t = \pi/4$ e $t = \pi/2$ (l'elicoide), con $0 \le u \le 2\pi$ e $-1.2 \le v \le 1.2$. Il colore mostra $K = -1/\cosh^4 v$, lo stesso su tutte e tre. Le curvature principali $\pm 1/\cosh^2 v$ sono anche loro le stesse, ma le loro direzioni ruotano al crescere di $t$.
:::

## La formula di Brioschi

La dimostrazione attraverso l'equazione di Gauss richiede i simboli di Christoffel. Brioschi scrisse $K$ con $E$, $F$, $G$ in un'unica formula, e la dimostrazione della sua formula è una seconda dimostrazione del teorema.

::: theorem thm:egr-brioschi (Formula di Brioschi)
In una carta con $D = EG - F^2$,
$$ K = \frac{1}{D^2} \left( \begin{vmatrix} -\frac12 E_{vv} + F_{uv} - \frac12 G_{uu} & \frac12 E_u & F_u - \frac12 E_v \\ F_v - \frac12 G_u & E & F \\ \frac12 G_v & F & G \end{vmatrix} - \begin{vmatrix} 0 & \frac12 E_v & \frac12 G_u \\ \frac12 E_v & E & F \\ \frac12 G_u & F & G \end{vmatrix} \right) . $$ {#eq:egr-brioschi}
:::

::: proof
Scriviamo $[\mathbf{a}, \mathbf{b}, \mathbf{c}]$ per il determinante con righe $\mathbf{a}$, $\mathbf{b}$, $\mathbf{c}$, che è $\langle \mathbf{a}, \mathbf{b} \times \mathbf{c} \rangle$. La normale della carta è $\mathbf{N} = \mathbf{x}_u \times \mathbf{x}_v / \sqrt{D}$, poiché $\lvert \mathbf{x}_u \times \mathbf{x}_v \rvert^2 = EG - F^2$. Quindi l'@eq:gmap-efg dà $e = [\mathbf{x}_{uu}, \mathbf{x}_u, \mathbf{x}_v]/\sqrt{D}$, e lo stesso per $f$ e $g$. Per l'@eq:gcv-formulas,
$$ K = \frac{eg - f^2}{D} = \frac{[\mathbf{x}_{uu}, \mathbf{x}_u, \mathbf{x}_v]\,[\mathbf{x}_{vv}, \mathbf{x}_u, \mathbf{x}_v] - [\mathbf{x}_{uv}, \mathbf{x}_u, \mathbf{x}_v]^2}{D^2} . $$
Per due matrici $P$ e $Q$, $\det P \det Q = \det(PQ^{\mathsf T})$, e $PQ^{\mathsf T}$ è la matrice dei prodotti scalari delle righe di $P$ con le righe di $Q$. Con l'@eq:egr-second-products e i quattro prodotti che la precedono, otteniamo
$$ \begin{gathered} [\mathbf{x}_{uu}, \mathbf{x}_u, \mathbf{x}_v]\,[\mathbf{x}_{vv}, \mathbf{x}_u, \mathbf{x}_v] = \begin{vmatrix} \langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle & \frac12 E_u & F_u - \frac12 E_v \\ F_v - \frac12 G_u & E & F \\ \frac12 G_v & F & G \end{vmatrix} , \\[6pt] [\mathbf{x}_{uv}, \mathbf{x}_u, \mathbf{x}_v]^2 = \begin{vmatrix} \lvert \mathbf{x}_{uv} \rvert^2 & \frac12 E_v & \frac12 G_u \\ \frac12 E_v & E & F \\ \frac12 G_u & F & G \end{vmatrix} . \end{gathered} $$
I due determinanti sono lineari nel loro elemento in alto a sinistra, e in tutti e due il cofattore di questo elemento è $EG - F^2$. Quindi la loro differenza non cambia quando si sottrae $\lvert \mathbf{x}_{uv} \rvert^2$ da tutti e due gli elementi in alto a sinistra. Il primo elemento diventa $\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle - \lvert \mathbf{x}_{uv} \rvert^2$, e il secondo diventa $0$. Resta da dimostrare che
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle - \lvert \mathbf{x}_{uv} \rvert^2 = -\tfrac12 E_{vv} + F_{uv} - \tfrac12 G_{uu} . $$
La derivata di $\langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle = F_u - \frac12 E_v$ rispetto a $v$ è $\langle \mathbf{x}_{uuv}, \mathbf{x}_v \rangle + \langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle = F_{uv} - \frac12 E_{vv}$. La derivata di $\langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle = \frac12 G_u$ rispetto a $u$ è $\langle \mathbf{x}_{uvu}, \mathbf{x}_v \rangle + \lvert \mathbf{x}_{uv} \rvert^2 = \frac12 G_{uu}$. Poiché $\mathbf{x}_{uuv} = \mathbf{x}_{uvu}$ per il @thm:schwarz, la differenza delle due equazioni dà la tesi.
:::

Il risultato è la **formula di Brioschi**. È lunga, ma usa soltanto $E$, $F$, $G$, le loro derivate prime e seconde e le regole per un [[determinant|determinante]] $3 \times 3$. In coordinate ortogonali diventa molto più breve.

::: theorem thm:egr-orthogonal (K in coordinate ortogonali)
Se $F = 0$, allora
$$ K = -\frac{1}{2\sqrt{EG}} \left[ \left( \frac{E_v}{\sqrt{EG}} \right)_v + \left( \frac{G_u}{\sqrt{EG}} \right)_u \right] . $$ {#eq:egr-orthogonal}
:::

::: proof
Con $F = 0$, lo sviluppo dei due determinanti dell'@eq:egr-brioschi lungo le loro prime righe dà
$$ \det{}_1 - \det{}_2 = -\tfrac12 (E_{vv} + G_{uu})\,EG + \tfrac14 \big( E_uG_uG + E_vG_vE + E_v^2G + G_u^2E \big) . $$
Dividiamo per $D^2 = E^2G^2$:
$$ K = -\frac{1}{2EG} \left[ E_{vv} + G_{uu} - \frac{E_v^2}{2E} - \frac{E_vG_v}{2G} - \frac{E_uG_u}{2E} - \frac{G_u^2}{2G} \right] . $$
Dall'altra parte, sia $W = \sqrt{EG}$. Allora $W_v/W = \frac12(E_v/E + G_v/G)$, quindi $(E_v/W)_v = \frac1W\big(E_{vv} - \frac{E_v^2}{2E} - \frac{E_vG_v}{2G}\big)$. Nello stesso modo $(G_u/W)_u = \frac1W\big(G_{uu} - \frac{E_uG_u}{2E} - \frac{G_u^2}{2G}\big)$. La loro somma moltiplicata per $-1/(2W)$ è la parentesi quadra qui sopra moltiplicata per $-1/(2EG)$.
:::

::: lean thm:egr-orthogonal
:::

::: theorem thm:egr-isothermal (K in coordinate isoterme)
Se $E = G = \lambda$ e $F = 0$, allora
$$ K = -\frac{\Delta (\log\lambda)}{2\lambda} , \qquad \Delta = \frac{\partial^2}{\partial u^2} + \frac{\partial^2}{\partial v^2} . $$ {#eq:egr-isothermal}
:::

::: proof
Qui $\sqrt{EG} = \lambda$, $E_v/\lambda = (\log\lambda)_v$ e $G_u/\lambda = (\log\lambda)_u$. Quindi l'@eq:egr-orthogonal diventa $K = -\frac{1}{2\lambda}\big( (\log\lambda)_{vv} + (\log\lambda)_{uu} \big)$.
:::

::: lean thm:egr-isothermal
:::

Per il @thm:ffm-isothermal-existence ogni punto ha una carta con coordinate isoterme, quindi la formula con il [[laplacian|laplaciano]] vale su qualsiasi superficie. In particolare, una carta isoterma ha $K = 0$ esattamente dove $\log\lambda$ soddisfa $\Delta(\log\lambda) = 0$, quindi tra queste metriche quelle piatte vengono dalle [[harmonic-function|funzioni armoniche]].

::: example ex:egr-sphere-stereo (La sfera in coordinate stereografiche)
La carta stereografica ha $E = G = \lambda = 4/(1 + r^2)^2$ con $r^2 = u^2 + v^2$, e $F = 0$. Quindi $\log\lambda = \log 4 - 2\log(1 + r^2)$. Per una funzione $h$ solo di $r$, $\Delta h = \frac1r (r h')'$, e
$$ \Delta \log(1 + r^2) = \frac1r \left( \frac{2r^2}{1 + r^2} \right)' = \frac1r \cdot \frac{4r}{(1 + r^2)^2} = \frac{4}{(1 + r^2)^2} . $$
Quindi $\Delta(\log\lambda) = -8/(1 + r^2)^2$, e l'@eq:egr-isothermal dà $K = \frac{8}{(1 + r^2)^2} \cdot \frac{(1 + r^2)^2}{8} = 1$.
:::

## La curvatura al computer

La formula di Brioschi dà un algoritmo che usa solo la metrica. Servono le derivate seconde $E_{vv}$, $F_{uv}$ e $G_{uu}$, e queste si ottengono con le differenze seconde.

::: algorithm alg:egr-brioschi (Curvatura gaussiana da una metrica)
Input: funzioni $E$, $F$, $G$ su $U$, un punto $(u, v)$ e un passo $h$.

1. Valuta $E$, $F$, $G$ nei nove punti $(u + ih, v + jh)$ con $i, j \in \{ -1, 0, 1 \}$.
2. Calcola le derivate prime con differenze centrali, e $E_{vv}$, $G_{uu}$ e $F_{uv}$ con le differenze seconde $(a_{+} - 2a_0 + a_{-})/h^2$ e $(a_{++} - a_{+-} - a_{-+} + a_{--})/(4h^2)$.
3. Restituisci il valore dell'@eq:egr-brioschi.
:::

::: lean alg:egr-brioschi
:::

```go file=examples/G3/surface/intrinsic.go region=brioschi
// BrioschiK returns the Gauss curvature at (u, v) from E, F, G and their first and second derivatives, by
// Brioschi's formula. The derivatives are central differences with the step h, so the error is of order h^2
// plus the rounding error of the second differences, of order eps/h^2.
func BrioschiK(m Metric, u, v, h float64) float64 {
    s := sample(m, u, v, h)
    E, F, G := s[1][1][0], s[1][1][1], s[1][1][2]
    Eu, Fu, Gu := s.du(0, h), s.du(1, h), s.du(2, h)
    Ev, Fv, Gv := s.dv(0, h), s.dv(1, h), s.dv(2, h)
    Evv := (s[1][2][0] - 2*E + s[1][0][0]) / (h * h)
    Guu := (s[2][1][2] - 2*G + s[0][1][2]) / (h * h)
    Fuv := (s[2][2][1] - s[2][0][1] - s[0][2][1] + s[0][0][1]) / (4 * h * h)
    a := det3([3][3]float64{
        {-Evv/2 + Fuv - Guu/2, Eu / 2, Fu - Ev/2},
        {Fv - Gu/2, E, F},
        {Gv / 2, F, G},
    })
    b := det3([3][3]float64{
        {0, Ev / 2, Gu / 2},
        {Ev / 2, E, F},
        {Gu / 2, F, G},
    })
    d := E*G - F*F
    return (a - b) / (d * d)
}

func det3(m [3][3]float64) float64 {
    return m[0][0]*(m[1][1]*m[2][2]-m[1][2]*m[2][1]) -
        m[0][1]*(m[1][0]*m[2][2]-m[1][2]*m[2][0]) +
        m[0][2]*(m[1][0]*m[2][1]-m[1][1]*m[2][0])
}
```

La scelta di $h$ è importante. Le differenze seconde hanno un errore dell'ordine di $h^2$ dalla serie di Taylor. Dividono anche un errore di arrotondamento dell'ordine di $\varepsilon \approx 10^{-16}$ per $h^2$. La tabella riporta l'errore di `BrioschiK` per la metrica del toro $E = (2 + 0.8\cos v)^2$, $F = 0$, $G = 0.64$ in $(0.3, 2.0)$.

| $h$ | $10^{-1}$ | $10^{-2}$ | $10^{-3}$ | $10^{-4}$ | $10^{-5}$ | $10^{-6}$ |
|---|---|---|---|---|---|---|
| errore | $7.0 \cdot 10^{-4}$ | $7.0 \cdot 10^{-6}$ | $7.0 \cdot 10^{-8}$ | $6.9 \cdot 10^{-9}$ | $8.2 \cdot 10^{-7}$ | $2.1 \cdot 10^{-4}$ |

L'errore diminuisce di un fattore $100$ per ogni fattore $10$ in $h$ fino a $h = 10^{-3}$, e cresce come $\varepsilon/h^2$ sotto $10^{-4}$. Il passo ottimale è vicino a $\varepsilon^{1/4} \approx 10^{-4}$. I test del pacchetto calcolano $K$ in questo modo per il semipiano con $E = G = 1/v^2$, il piano polare, la sfera e una sella. Lo calcolano anche con la metrica indotta sulla sfera, su un toro, sul catenoide, sull'elicoide e su un ellissoide, e confrontano con l'@alg:gcv-curvatures. Tutti i valori concordano entro $10^{-4}$.

::: check chk:egr-theorem
1. Usa l'@eq:egr-orthogonal per trovare $K$ con $E = 1$, $F = 0$, $G = r^2$.
2. Una carta ha $E = G = e^{2\mu(u, v)}$ e $F = 0$. Scrivi $K$ con $\mu$ e le sue derivate. Per quali $\mu$ vale $K = 0$?
:::
