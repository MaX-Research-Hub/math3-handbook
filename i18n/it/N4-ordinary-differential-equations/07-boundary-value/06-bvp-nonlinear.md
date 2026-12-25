---
title: Problemi nonlineari
source: content/N4-ordinary-differential-equations/07-boundary-value/06-bvp-nonlinear.md
source_hash: "ac9e998b"
translator: agent
reviewed_by: ""
---

Per un'equazione non lineare l'alternativa non ha un analogo, e la @fig:bvp-opening ha mostrato un problema con due soluzioni. La funzione di Green trasforma comunque il problema in un'equazione di punto fisso.

## L'equazione integrale

Consideriamo
$$ y'' = f(t, y) , \qquad y(a) = \alpha , \qquad y(b) = \beta , $$ {#eq:bvp-nonlinear}
con $f$ continua su $[a, b] \times \mathbb{R}$. Sia $\ell(t) = \alpha + \frac{t - a}{b - a} (\beta - \alpha)$ la retta che unisce i due estremi, e sia $G_0$ la funzione di Green di $-y''$ su $[a, b]$ dell'@ex:bvp-green-tent. Per una funzione continua $y$ definiamo
$$ (T y)(t) = \ell(t) - \int_a^b G_0(t, s) \, f\big( s, y(s) \big) \, ds . $$ {#eq:bvp-fixed-point}

Il problema @eq:bvp-nonlinear è equivalente a $T y = y$ per $y \in C[a, b]$. Se $y$ è una soluzione, allora $y - \ell$ risolve $-(y - \ell)'' = -f(t, y)$ con valori agli estremi nulli, e il @thm:bvp-green con il secondo membro continuo $-f(t, y(t))$ dà $y - \ell = -\int G_0 f(s, y(s)) \, ds$. Viceversa, se $y = T y$ con $y$ continua, allora $g(s) = f(s, y(s))$ è continua, e il @thm:bvp-green mostra che $T y$ è di classe $C^2$ con $(T y)'' = f(t, y)$ e valori agli estremi $\alpha$ e $\beta$.

::: theorem thm:bvp-nonlinear (Soluzioni uniche su intervalli brevi)
Sia $f$ continua su $[a, b] \times \mathbb{R}$ e lipschitziana in $y$ con costante $L$:
$$ |f(t, y) - f(t, z)| \le L |y - z| \qquad \text{for all } t, y, z . $$
Se
$$ \kappa = \frac{L (b - a)^2}{8} < 1 , $$ {#eq:bvp-contraction-condition}
allora per ogni $\alpha$, $\beta$ il problema @eq:bvp-nonlinear ha esattamente una soluzione $y$. Per ogni $y_0 \in C[a, b]$ le iterate $y_{k+1} = T y_k$ convergono uniformemente a $y$, con
$$ \lVert y_k - y \rVert_\infty \le \frac{\kappa^k}{1 - \kappa} \lVert y_1 - y_0 \rVert_\infty . $$
:::

::: proof
Lo spazio $C[a, b]$ con la norma $\lVert y \rVert_\infty = \max |y|$ è completo, e $T$ lo manda in sé stesso. Per $y, z \in C[a, b]$ e ogni $t$, poiché $G_0 \ge 0$,
$$ |T y(t) - T z(t)| \le \int_a^b G_0(t, s) \, L \, |y(s) - z(s)| \, ds \le L \lVert y - z \rVert_\infty \int_a^b G_0(t, s) \, ds . $$
Dall'@ex:bvp-green-tent l'ultimo integrale è $\frac12 (t - a)(b - t)$, il cui valore massimo è $\frac18 (b - a)^2$ nel punto medio. Quindi $\lVert T y - T z \rVert_\infty \le \kappa \lVert y - z \rVert_\infty$, e $T$ è una [[metric-contraction|contrazione metrica]] con costante $\kappa < 1$. Per il @thm:cmap-banach, il teorema del punto fisso di Banach, $T$ ha esattamente un punto fisso, le iterate convergono ad esso, e vale la stima dell'errore. Per l'equivalenza vista sopra, i punti fissi di $T$ sono le soluzioni dell'@eq:bvp-nonlinear.
:::

## Il pendolo con estremi fissi

Un pendolo ha angolo $\theta(t)$ dalla posizione più bassa, e in unità opportune $\theta'' = -\sin \theta$. Invece dell'angolo e della velocità iniziali, fissiamo l'angolo in due istanti: $\theta(0) = 0$ e $\theta(b) = 1$. La funzione $f = -\sin\theta$ ha costante di Lipschitz $L = 1$.

::: example ex:bvp-pendulum (Una soluzione e tre)
Per $b = 2$ la costante nell'@eq:bvp-contraction-condition è $\kappa = \frac{4}{8} = \frac12$, e il @thm:bvp-nonlinear dà esattamente una soluzione. Il metodo di tiro, come nella @sec:bvp-numerics, trova la velocità iniziale $\theta'(0) = 0.996148$. Per $b = 6$ la costante è $\kappa = 4.5$, e il teorema non dice nulla. Una scansione delle velocità iniziali trova tre soluzioni, con $\theta'(0) = 1.975844$, $-1.188247$ e $-1.925728$. La prima oscilla fino a $\theta = 2.830$ e torna a $1$. La seconda oscilla fino a $-1.272$, poi a $1.272$, e finisce a $1$. La terza oscilla fino a $-2.595$ e torna indietro. La @fig:bvp-pendulum mostra le soluzioni per entrambi i valori di $b$.
:::

::: figure fig:bvp-pendulum {fig=n4-bvp-pendulum width=1.0}
Il pendolo $\theta'' = -\sin\theta$ con $\theta(0) = 0$ e $\theta(b) = 1$. (a) Per $b = 2$ c'è esattamente una soluzione, come prevede il @thm:bvp-nonlinear. (b) Per $b = 6$ ci sono tre soluzioni, con velocità iniziali $\theta'(0) = 1.976$ (linea continua), $-1.188$ (tratteggiata) e $-1.926$ (punteggiata).
:::

## Secondi membri monotoni e il problema di Bratu

Un secondo modo di ottenere l'unicità usa il segno di $\partial f / \partial y$ invece della sua grandezza. Se $f(t, y)$ è non decrescente in $y$, allora due soluzioni $y$, $z$ dell'@eq:bvp-nonlinear hanno una differenza $e = y - z$ con $e(a) = e(b) = 0$ e $e'' = f(t, y) - f(t, z)$, che ha il segno di $e$. Dove $e > 0$ la funzione $e$ è convessa, quindi non può avere un massimo positivo, e nello stesso modo non può avere un minimo negativo. Quindi $e = 0$, su ogni intervallo e per ogni costante di Lipschitz (@exr:bvp-monotone).

Bratu studiò nel 1914 il problema
$$ u'' + \lambda e^u = 0 , \qquad u(0) = u(1) = 0 , $$ {#eq:bvp-bratu}
con un parametro $\lambda > 0$ [@bratu1914]. Qui $f = -\lambda e^u$ è decrescente in $u$, e non ha una costante di Lipschitz globale, quindi nessuno dei due ragionamenti si applica. Il problema ha le soluzioni esplicite
$$ u(t) = -2 \ln \frac{\cosh\big( (t - \frac12) \frac{\theta}{2} \big)}{\cosh \frac{\theta}{4}} , \qquad \theta = \sqrt{2\lambda} \, \cosh \frac{\theta}{4} , $$ {#eq:bvp-bratu-solution}
una per ogni radice $\theta > 0$ della seconda equazione. La retta $\theta / \sqrt{2\lambda}$ e la curva $\cosh(\theta / 4)$ si incontrano due volte per $\lambda$ piccolo, si toccano in un valore critico $\lambda_c$, e non si incontrano per $\lambda > \lambda_c$. Quindi ci sono due soluzioni per $\lambda < \lambda_c$, una per $\lambda = \lambda_c$ e nessuna per $\lambda > \lambda_c$.

| $\lambda$ | $\theta$ | $u(\frac12)$ | secondo $\theta$ | secondo $u(\frac12)$ |
| --- | --- | --- | --- | --- |
| $1$ | $1.51716$ | $0.14054$ | $10.93870$ | $4.09147$ |
| $2$ | $2.35755$ | $0.32895$ | $8.50720$ | $2.89553$ |
| $3$ | $3.37351$ | $0.64015$ | $6.57657$ | $1.97527$ |

Il valore critico è $\lambda_c = 3.513831$, con $\theta_c = 4.798715$. Bratu lo scrive come $\lambda_c = 1.8745^2$ per l'intervallo $[0, 1]$ (@exr:bvp-bratu-paper).

::: check chk:bvp-nonlinear
1. Dimostra che $y'' = \frac12 \sin y + t$ su $[0, 1]$ ha esattamente una soluzione per ogni valore agli estremi, e trova $\kappa$.
2. Per quali $b$ il @thm:bvp-nonlinear si applica a $y'' = 2 \arctan y$ su $[0, b]$? Il ragionamento con la monotonia dà di più?
3. Per $y'' = y^2$ su $[0, 1]$ con $y(0) = y(1) = 0$, calcola $T y_0$ per $y_0 = 1$.
:::
