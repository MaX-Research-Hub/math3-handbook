---
title: Due numeri dall'operatore di forma
source: content/G3-curves-and-surfaces/06-gauss-curvature/01-gcv-definitions.md
source_hash: "083d9848"
translator: agent
reviewed_by: ""
---

Sia $S$ una superficie regolare orientata con campo di normali unitarie $\mathbf{N}$, e sia $W_{\mathbf{p}} = -d\mathbf{N}_{\mathbf{p}}$ il suo operatore di forma in $\mathbf{p}$ (@def:gmap-shape-operator). È un'applicazione autoaggiunta del piano $T_{\mathbf{p}}S$, e i suoi autovalori sono le curvature principali $k_1 \ge k_2$ (@def:gmap-principal-curvatures). Un'applicazione lineare di un piano ha due numeri che non dipendono da una base: il suo determinante e la sua traccia.

## Le definizioni

::: definition def:gcv-gauss-curvature (Curvatura gaussiana)
La **curvatura gaussiana** di $S$ in $\mathbf{p}$ è $K(\mathbf{p}) = \det W_{\mathbf{p}} = k_1 k_2$.
:::

::: lean def:gcv-gauss-curvature
:::

::: definition def:gcv-mean-curvature (Curvatura media)
La **curvatura media** di $S$ in $\mathbf{p}$ è $H(\mathbf{p}) = \frac{1}{2}\operatorname{tr} W_{\mathbf{p}} = \frac{1}{2}(k_1 + k_2)$.
:::

::: lean def:gcv-mean-curvature
:::

Quindi un punto è ellittico quando $K > 0$, iperbolico quando $K < 0$, e parabolico o piano quando $K = 0$ (@def:gmap-point-types). Quando si sostituisce $\mathbf{N}$ con $-\mathbf{N}$, l'operatore di forma diventa $-W_{\mathbf{p}}$. Il determinante di una matrice $2 \times 2$ non cambia quando la matrice cambia segno, mentre la traccia sì. Quindi $K$ non dipende dall'orientazione ed è definita su ogni superficie regolare, orientata o no. La curvatura media cambia segno con $\mathbf{N}$, e solo $\lvert H \rvert$ è definita senza una scelta di normale.

Un'omotetia $\mathbf{p} \mapsto \lambda\mathbf{p}$ con $\lambda > 0$ divide le curvature principali per $\lambda$, come per una sfera di raggio $\lambda r$. Quindi divide $H$ per $\lambda$ e $K$ per $\lambda^2$. La curvatura media ha l'unità di una lunghezza inversa, e la curvatura gaussiana l'unità di un'area inversa.

## Le formule in una carta

::: theorem thm:gcv-formulas (Curvatura gaussiana e curvatura media in una carta)
Sia $\mathbf{x}$ una carta con la normale della carta, e siano $E$, $F$, $G$ ed $e$, $f$, $g$ i coefficienti delle due forme fondamentali. Allora
$$ K = \frac{eg - f^2}{EG - F^2} , \qquad H = \frac{eG - 2fF + gE}{2\,(EG - F^2)} . $$ {#eq:gcv-formulas}
Tutte e due sono funzioni lisce sull'immagine della carta.
:::

::: proof
Per il @thm:gmap-weingarten la matrice di $W$ nella base $\mathbf{x}_u$, $\mathbf{x}_v$ è $M^{-1}B$, con $M$ dell'@eq:ffm-matrix e $B$ dell'@eq:gmap-matrix. Il determinante di $M^{-1}B$ è $\det B/\det M = (eg - f^2)/(EG - F^2)$. Con $M^{-1} = \frac{1}{EG - F^2}\begin{pmatrix} G & -F \\ -F & E \end{pmatrix}$, gli elementi diagonali di $M^{-1}B$ sono $(Ge - Ff)/(EG - F^2)$ e $(-Ff + Eg)/(EG - F^2)$, e la loro somma è il doppio della formula per $H$. Questa è l'@eq:gmap-det-trace. I sei coefficienti sono lisci e $EG - F^2 > 0$, quindi $K$ e $H$ sono lisce.
:::

::: lean thm:gcv-formulas
:::

Le curvature principali sono le radici di un'equazione quadratica, e quindi possono non essere lisce dove coincidono. Si possono ricavare da $K$ e $H$.

::: proposition prop:gcv-principal-from-kh (Curvature principali da K e H)
In ogni punto $H^2 \ge K$, con uguaglianza esattamente nei punti ombelicali, e
$$ k_{1,2} = H \pm \sqrt{H^2 - K} . $$ {#eq:gcv-principal-from-kh}
Quindi $k_1$ e $k_2$ sono funzioni continue su $S$. Sono lisce sull'insieme aperto dove $H^2 > K$, che è l'insieme dei punti non ombelicali.
:::

::: proof
Il [[characteristic-polynomial|polinomio caratteristico]] di $W_{\mathbf{p}}$ è $\lambda^2 - (\operatorname{tr} W_{\mathbf{p}})\lambda + \det W_{\mathbf{p}} = \lambda^2 - 2H\lambda + K$. Le sue radici sono $k_1$ e $k_2$, e valgono $H \pm \sqrt{H^2 - K}$. Vale anche $H^2 - K = \frac14 (k_1 + k_2)^2 - k_1k_2 = \frac14 (k_1 - k_2)^2 \ge 0$, ed è $0$ esattamente quando $k_1 = k_2$, in un ombelico (@def:gmap-umbilical). Le funzioni $H$ e $K$ sono lisce per il @thm:gcv-formulas, la radice quadrata è continua su $[0, \infty)$ e liscia su $(0, \infty)$, e l'insieme $H^2 > K$ è aperto.
:::

::: lean prop:gcv-principal-from-kh
:::

::: example ex:gcv-basic (Cinque superfici)
1. Un piano ha $W = 0$, quindi $K = H = 0$.
2. La sfera di raggio $r$ con la normale esterna ha $W = -\frac1r\,\mathrm{id}$ (@ex:gmap-forms). Quindi $K = 1/r^2$ e $H = -1/r$ in tutti i punti.
3. Il cilindro di raggio $r$ con la normale esterna ha $k_1 = 0$ e $k_2 = -1/r$. Quindi $K = 0$ e $H = -1/(2r)$.
4. La sella $z = (x^2 - y^2)/2$ ha $k_{1,2} = \pm 1$ nell'origine. Quindi lì $K = -1$ e $H = 0$.
5. Il toro dell'@eq:gmap-torus ha, per l'@eq:gcv-formulas,
$$ K = \frac{\cos v}{R\,(A + R\cos v)} , \qquad H = -\frac{A + 2R\cos v}{2R\,(A + R\cos v)} . $$ {#eq:gcv-torus}
:::

Con la normale esterna, la sfera ha curvatura media negativa. Molti testi scelgono la normale interna sulle superfici chiuse, così la sfera ha $H = 1/r$. Il segno di $H$ è una convenzione, mentre il segno di $K$ no.

## Le curvature al computer

Il pacchetto `examples/G3/surface` del Capitolo 5 calcola le due forme fondamentali con differenze centrali. L'@eq:gcv-formulas dà poi $K$ e $H$.

::: algorithm alg:gcv-curvatures (Curvatura gaussiana e curvatura media in una carta)
Input: una carta $\mathbf{x}$, un punto $(u, v)$ e un passo $h$.

1. Calcola $E$, $F$, $G$ come nell'@alg:ffm-coefficients ed $e$, $f$, $g$ come nell'@alg:gmap-principal.
2. Restituisci $K = (eg - f^2)/(EG - F^2)$ e $H = (eG - 2fF + gE)/(2(EG - F^2))$.
:::

::: lean alg:gcv-curvatures
:::

```go file=examples/G3/surface/curvature.go region=curvatures
// Curvatures returns the Gauss curvature K = (eg - f^2) / (EG - F^2) and the mean curvature
// H = (eG - 2fF + gE) / (2(EG - F^2)) of x at (u, v), for the chart normal x_u x x_v / |x_u x x_v|. The six
// coefficients come from FirstForm and SecondForm with the step h. K does not depend on the normal; H changes sign
// with it.
func Curvatures(x Patch, u, v, h float64) (K, H float64) {
    E, F, G := FirstForm(x, u, v, h)
    e, f, g := SecondForm(x, u, v, h)
    det := E*G - F*F
    return (e*g - f*f) / det, (e*G - 2*f*F + g*E) / (2 * det)
}
```

A differenza dell'@alg:gmap-principal, questo algoritmo non usa radici quadrate, quindi non ha problemi nei punti ombelicali. I test del pacchetto verificano la sfera unitaria, il cilindro di raggio $2$ e il toro per cinque valori di $v$. Verificano anche il catenoide e l'elicoide dell'@ex:ffm-catenoid, un grafico, e l'ellissoide con semiassi $3$, $2$, $1$. Tutti i risultati concordano con i valori esatti entro $10^{-5}$ o meglio.

::: check chk:gcv-definitions
1. In un punto le curvature principali sono $3$ e $-1$. Calcola $K$ e $H$, e ricalcolali per la normale opposta.
2. In un punto $K = 4$ e $H = -2$. Dimostra che il punto è ombelicale, e trova $W_{\mathbf{p}}$.
:::
