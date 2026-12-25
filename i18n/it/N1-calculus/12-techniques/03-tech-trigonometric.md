---
title: Integrali trigonometrici e sostituzioni
source: content/N1-calculus/12-techniques/03-tech-trigonometric.md
source_hash: "db29a039"
translator: agent
reviewed_by: ""
---

Abbiamo bisogno di quattro fatti sul seno, sul coseno e su $\pi$ del Capitolo 16: $\sin' = \cos$ e $\cos' = -\sin$ (@thm:sin-cos-derivatives), $\sin^2 x + \cos^2 x = 1$ (@prop:sin-sq-add-cos-sq), le formule di addizione @eq:elem-addition e i valori $\sin 0 = 0$, $\sin(\pi/2) = 1$, $\cos(\pi/2) = 0$, $\sin \pi = 0$ e $\cos \pi = -1$ (@prop:elem-periodic).

## Potenze del seno e del coseno

Le formule di addizione con $y = x$ danno $\cos 2x = \cos^2 x - \sin^2 x$ e $\sin 2x = 2 \sin x \cos x$. Con $\sin^2 x + \cos^2 x = 1$ la prima dà
$$ \sin^2 x = \frac{1 - \cos 2x}{2} , \qquad \cos^2 x = \frac{1 + \cos 2x}{2} . $$ {#eq:tech-half-angle}
Queste formule abbassano una potenza pari. Una potenza dispari lascia un fattore per una sostituzione.

::: example ex:tech-sine-powers (Potenze del seno)
1. Per l'@eq:tech-half-angle, $\int_0^\pi \sin^2 x \, dx = \Big[ \frac x2 - \frac{\sin 2x}{4} \Big]_0^\pi = \frac\pi2$. Allo stesso modo $\int_0^\pi \cos^2 x \, dx = \frac\pi2$. Insieme danno $\int_0^\pi 1 \, dx = \pi$, come deve essere.
2. Per una potenza dispari, scrivi $\sin^3 x = (1 - \cos^2 x) \sin x$. La regola 3 della @sec:tech-table con $g = \cos$ dà la primitiva $-\cos x + \frac13 \cos^3 x$. Quindi $\int_0^\pi \sin^3 x \, dx = \big( 1 - \tfrac13 \big) - \big( -1 + \tfrac13 \big) = \frac43$.
3. Per $\sin^2 x \cos^3 x = \sin^2 x (1 - \sin^2 x) \cos x$, prendi $g = \sin$: la primitiva è $\frac13 \sin^3 x - \frac15 \sin^5 x$, e $\int_0^{\pi/2} \sin^2 x \cos^3 x \, dx = \frac13 - \frac15 = \frac{2}{15}$.
:::

I prodotti $\sin(mx) \cos(nx)$, $\sin(mx) \sin(nx)$ e $\cos(mx) \cos(nx)$ si trasformano in somme tramite le formule di addizione. Per esempio $2 \sin(mx) \sin(nx) = \cos((m - n)x) - \cos((m + n)x)$. Per interi $m, n \ge 1$ questo dà
$$ \int_0^{2\pi} \sin(mx) \sin(nx) \, dx = \begin{cases} 0 & m \ne n , \\ \pi & m = n , \end{cases} $$ {#eq:tech-orthogonality}
perché $\int_0^{2\pi} \cos(kx) \, dx = \big[ \sin(kx)/k \big]_0^{2\pi} = 0$ per ogni intero $k \ne 0$.

## Integrazione per parti due volte

Il Capitolo 11 ha promesso l'integrale di $e^x \sin x$. Due integrazioni per parti riportano all'integrale di partenza, e l'equazione che si ottiene dà il suo valore.

::: example ex:tech-exp-sine (L'integrale di $e^x \sin x$)
Sia $I = \int_0^\pi e^x \sin x \, dx$ e $J = \int_0^\pi e^x \cos x \, dx$. Per il @thm:integration-by-parts con $g = \exp$ (@thm:exp-derivative),
$$ I = \big[ e^x \sin x \big]_0^\pi - \int_0^\pi e^x \cos x \, dx = 0 - J , \qquad J = \big[ e^x \cos x \big]_0^\pi + \int_0^\pi e^x \sin x \, dx = -e^\pi - 1 + I . $$
Quindi $I = -J = e^\pi + 1 - I$, e
$$ \int_0^\pi e^x \sin x \, dx = \frac{e^\pi + 1}{2} \approx 12.0703 . $$
Gli stessi passi su $[0, x]$ danno la primitiva $\frac12 e^x (\sin x - \cos x)$. Verifica con la regola del prodotto: la sua derivata è $\frac12 e^x (\sin x - \cos x) + \frac12 e^x (\cos x + \sin x) = e^x \sin x$.
:::

## La sostituzione x = sin θ

L'area di un quarto di disco di raggio 1 è $\int_0^1 \sqrt{1 - x^2} \, dx$, che dovrebbe essere $\pi/4$. L'integranda non ha primitiva nella tabella. La sostituzione $x = \sin \theta$ elimina la radice quadrata, poiché $1 - \sin^2 \theta = \cos^2 \theta$. La @fig:tech-trig-substitution mostra il triangolo che sta dietro la sostituzione.

::: figure fig:tech-trig-substitution {fig=n1-trig-substitution width=1}
(a) Il punto $(\cos \theta, \sin \theta)$ sulla circonferenza goniometrica, con $\theta = 0.7$. Nel triangolo rettangolo con ipotenusa 1, il cateto opposto a $\theta$ è $x = \sin \theta \approx 0.644$, e l'altro cateto è $\sqrt{1 - x^2} = \cos \theta \approx 0.765$. (b) Il quarto di disco come regione sotto $\sqrt{1 - x^2}$ su $[0, 1]$. La sua area è $\int_0^1 \sqrt{1 - x^2} \, dx = \pi/4 \approx 0.785$.
:::

::: example ex:tech-quarter-disk (L'area di un quarto di disco)
Applica il @thm:substitution con $g(\theta) = \sin \theta$ su $[0, \pi/2]$ e $f(x) = \sqrt{1 - x^2}$ su $[0, 1]$. La funzione $g$ ha derivata continua $\cos$, porta $[0, \pi/2]$ in $[0, 1]$, e ha $g(0) = 0$, $g(\pi/2) = 1$. Su $[0, \pi/2]$ il coseno non è negativo (@prop:elem-periodic), quindi $\sqrt{1 - \sin^2 \theta} = \cos \theta$. Così
$$ \int_0^1 \sqrt{1 - x^2} \, dx = \int_0^{\pi/2} \sqrt{1 - \sin^2 \theta} \, \cos \theta \, d\theta = \int_0^{\pi/2} \cos^2 \theta \, d\theta = \Big[ \frac\theta2 + \frac{\sin 2\theta}{4} \Big]_0^{\pi/2} = \frac\pi4 . $$
Con il @cor:ftc-linear-substitution, il disco di raggio $r$ ha area $4 \int_0^r \sqrt{r^2 - x^2} \, dx = 4 r^2 \int_0^1 \sqrt{1 - u^2} \, du = \pi r^2$. Quindi il numero $\pi$ del Capitolo 16, definito dalla serie del coseno, è il numero della geometria scolastica.
:::

Altre radici quadrate richiedono altre sostituzioni. Per $1 + x^2$ prendi $x = \tan \theta$, poiché $1 + \tan^2 \theta = 1/\cos^2 \theta$ per l'@eq:elem-tan-derivative. Per $x^2 - 1$ prendi $x = \cosh t$ con le funzioni iperboliche del Capitolo 16, poiché $\cosh^2 t - 1 = \sinh^2 t$ (@prop:elem-hyperbolic).

::: example ex:tech-tan-substitution (La sostituzione x = tan θ)
Prendi $g(\theta) = \tan \theta$ su $[0, \pi/4]$, con $g(0) = 0$, $g(\pi/4) = 1$ e $g'(\theta) = 1/\cos^2 \theta$. Per $f(x) = 1/(1 + x^2)^2$ si ha $f(\tan \theta) \, g'(\theta) = \cos^4 \theta / \cos^2 \theta = \cos^2 \theta$. Quindi
$$ \int_0^1 \frac{dx}{(1 + x^2)^2} = \int_0^{\pi/4} \cos^2 \theta \, d\theta = \Big[ \frac\theta2 + \frac{\sin 2\theta}{4} \Big]_0^{\pi/4} = \frac\pi8 + \frac14 \approx 0.6427 . $$
L'@exr:tech-quadratic-recursion trova lo stesso valore per integrazione per parti.
:::

::: pitfall pit:tech-square-root-sign
L'uguaglianza $\sqrt{\cos^2 \theta} = \cos \theta$ vale solo dove $\cos \theta \ge 0$. In generale $\sqrt{\cos^2 \theta} = \lvert \cos \theta \rvert$. Con $x = \sin \theta$ su $[0, \pi]$, la funzione $\sqrt{1 - \sin^2 \theta} \cos \theta$ è uguale a $\cos^2 \theta$ su $[0, \pi/2]$ e a $-\cos^2 \theta$ su $[\pi/2, \pi]$. Il suo integrale su $[0, \pi]$ è 0, e questo è coerente con $\int_{\sin 0}^{\sin \pi} \sqrt{1 - x^2} \, dx = \int_0^0 = 0$. Se scrivi $\cos^2 \theta$ sull'intero intervallo, ottieni $\pi/2$, che è sbagliato.
:::

::: check chk:tech-trigonometric
1. Calcola $\int_0^{\pi/2} \cos^2 x \, dx$ e $\int_0^{\pi/2} \sin x \cos x \, dx$.
2. Calcola $\int_0^{\pi} \sin(2x) \sin(3x) \, dx$.
3. Usa $x = \sin \theta$ per calcolare $\int_0^{1/2} \frac{dx}{\sqrt{1 - x^2}}$, e confronta con la riga dell'$\arcsin$ nella tabella.
:::
