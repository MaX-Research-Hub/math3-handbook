---
title: Punti di sella e casi degeneri
source: content/N2-multivariable-calculus/07-extrema/04-ext-saddle.md
source_hash: "1d53bc10"
translator: agent
reviewed_by: ""
---

Un punto critico che non è un estremo ha un nome suo. Il nome viene dalla forma di una sella da equitazione: si alza davanti e dietro, e scende ai due lati.

::: definition def:saddle-point (Punto di sella)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto e sia $\mathbf{a}$ un punto critico di $f \colon U \to \mathbb{R}$. Il punto $\mathbf{a}$ è un **punto di sella** di $f$ quando $f$ non ha un estremo locale in $\mathbf{a}$. Quindi ogni intorno di $\mathbf{a}$ contiene punti $\mathbf{x}$ e $\mathbf{y}$ con $f(\mathbf{x}) < f(\mathbf{a}) < f(\mathbf{y})$.
:::

::: lean def:saddle-point
:::

::: example ex:ext-saddle (La sella standard)
Sia $f(x, y) = x^2 - y^2$. Il suo gradiente $(2x, -2y)$ è nullo solo nell'origine. Lungo l'asse $x$, $f(x, 0) = x^2$ ha un minimo in 0, e lungo l'asse $y$, $f(0, y) = -y^2$ ha un massimo in 0. Quindi l'origine è un punto di sella, come mostra la @fig:ext-saddle. La matrice hessiana $\operatorname{diag}(2, -2)$ è indefinita, e il punto 3 del @thm:second-derivative-test-rn dice lo stesso. L'insieme di livello $f = 0$ è la coppia di rette $y = \pm x$. Esse dividono il piano in quattro settori, in cui $f$ è a turno positiva e negativa.
:::

::: figure fig:ext-saddle {fig=n2-saddle width=0.6}
La sella $z = x^2 - y^2$. Lungo l'asse $x$ il grafico segue la parabola $z = x^2$, che è rivolta verso l'alto. Lungo l'asse $y$ segue $z = -y^2$, che è rivolta verso il basso.
:::

Per il @thm:second-derivative-test-rn, un punto critico con matrice hessiana indefinita è un punto di sella. Il viceversa non vale. Un punto di sella può avere una matrice hessiana semidefinita, e allora il criterio della @sec:ext-second-test non dice nulla. Un simile punto critico, dove $\det H_f(\mathbf{a}) = 0$, si dice degenere.

## Punti critici degeneri

Negli esempi seguenti, l'origine è un punto critico degenere, e i termini di ordine tre o quattro decidono.

::: example ex:ext-same-hessian (Tre funzioni con la stessa matrice hessiana)
Le funzioni
$$ x^2 + y^4, \qquad x^2 - y^4, \qquad x^2 + y^3 $$
hanno tutte la matrice hessiana $\operatorname{diag}(2, 0)$ nell'origine. La prima è positiva tranne che nell'origine, quindi lì ha un minimo stretto. La seconda vale $-y^4 < 0$ sull'asse $y$ e $x^2 > 0$ sull'asse $x$, quindi l'origine è un punto di sella. La terza vale $y^3$ sull'asse $y$, che assume entrambi i segni, quindi l'origine è di nuovo un punto di sella. Le derivate seconde non riescono a distinguere questi tre casi.
:::

::: example ex:ext-monkey-saddle (La sella della scimmia)
Sia $f(x, y) = x^3 - 3xy^2$. Il suo gradiente è $(3x^2 - 3y^2, \ -6xy)$, che è nullo solo nell'origine, e lì sono nulle anche tutte le sue derivate parziali seconde. In coordinate polari $x = r\cos\theta$ e $y = r\sin\theta$,
$$ f = r^3 (\cos^3\theta - 3\cos\theta\sin^2\theta) = r^3 \cos 3\theta . $$
Il segno di $\cos 3\theta$ cambia sei volte percorrendo la circonferenza, in $\theta = 30°, 90°, 150°, 210°, 270°$ e $330°$. Quindi il grafico ha tre colli e tre valli attorno all'origine, che è un punto di sella. Un cavaliere ha bisogno di due valli per le gambe, e una scimmia ne vuole una terza per la coda: ecco l'origine del nome. La @fig:ext-monkey-saddle mostra il grafico e i settori.
:::

::: figure fig:ext-monkey-saddle {fig=n2-monkey-saddle width=0.9}
La sella della scimmia $x^3 - 3xy^2 = r^3 \cos 3\theta$. (a) Il grafico sul disco unitario, con tre creste e tre valli. (b) I segni di $f$: le rette per l'origine a $30°$, $90°$ e $150°$ dividono il piano in sei settori, e $f$ è positiva in quelli tratteggiati.
:::

## Le rette non bastano

Se $f$ ha un minimo stretto in $\mathbf{a}$ lungo ogni retta per $\mathbf{a}$, $f$ ha per forza un minimo locale stretto in $\mathbf{a}$? Un esempio di Peano mostra che la risposta è no.

::: example ex:ext-peano (Un minimo su ogni retta, ma nessun minimo)
Sia
$$ f(x, y) = (y - x^2)(y - 2x^2) = y^2 - 3x^2 y + 2x^4 . $$
Il gradiente $(-6xy + 8x^3, \ 2y - 3x^2)$ è nullo nell'origine, e $H_f(\mathbf{0}) = \operatorname{diag}(0, 2)$, quindi l'origine è un punto critico degenere. Sulla retta $y = mx$ con $m \ne 0$,
$$ f(t, mt) = t^2 (m - t)(m - 2t) , $$
che è positiva per $0 < |t| < |m|/2$. Sull'asse $x$ vale $f = 2x^4$, e sull'asse $y$ vale $f = y^2$. Quindi su ogni retta per l'origine, $f$ ha un minimo locale stretto nell'origine. Ma sulla parabola $y = \tfrac32 x^2$, fra le due parabole $y = x^2$ e $y = 2x^2$,
$$ f\big(x, \tfrac32 x^2\big) = \tfrac12 x^2 \cdot \big(-\tfrac12 x^2\big) = -\tfrac14 x^4 < 0 . $$
Quindi ogni intorno dell'origine contiene punti con $f < 0 = f(\mathbf{0})$, e l'origine è un punto di sella.
:::

::: pitfall pit:ext-lines-not-enough
Un minimo stretto su ogni retta per $\mathbf{a}$ non dà un minimo locale in $\mathbf{a}$. Nell'@ex:ext-peano, l'intervallo sulla retta $y = mx$ dove $f > 0$ ha lunghezza $|m|$, che tende a zero quando la retta ruota verso l'asse $x$. Nessun singolo intorno vale per tutte le rette. Quando la matrice hessiana è definita positiva, il @lem:ext-definite-bound dà una stima uniforme rispetto alla direzione, ed è per questo che vale il @thm:second-derivative-test-rn.
:::

Un minimo locale impone comunque che la matrice hessiana sia semidefinita positiva (@exr:ext-hessian-necessary). Se la matrice hessiana è indefinita, il punto è un punto di sella per il punto 3 del @thm:second-derivative-test-rn, anche quando è degenere. Quindi il caso difficile è una matrice hessiana semidefinita che non è definita.

::: check chk:ext-saddle
1. Dimostra che l'origine è un punto di sella di $x^4 - y^4$.
2. Dimostra che l'origine è un punto di sella di $x^3 + y^2$. Qual è la sua matrice hessiana lì?
:::
