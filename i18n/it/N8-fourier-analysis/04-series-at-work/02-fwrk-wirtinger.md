---
title: La disuguaglianza di Wirtinger
source: content/N8-fourier-analysis/04-series-at-work/02-fwrk-wirtinger.md
source_hash: "c5bbf9b9"
translator: agent
reviewed_by: ""
---

Una funzione di media $0$ deve cambiare segno, e una funzione che cambia segno non può essere grande se non è grande in qualche punto la sua derivata. Le serie di Fourier rendono precisa questa idea. Se $f$ ha coefficienti $\hat f(n)$, allora $f'$ ha coefficienti $in \hat f(n)$, e il fattore $n$ ha valore assoluto almeno $1$ per ogni $n \ne 0$.

::: theorem thm:fwrk-wirtinger (Disuguaglianza di Wirtinger) {lean="none: Mathlib has no Wirtinger inequality and no piecewise C1 functions on the circle"}
Sia $f$ continua su $\mathbb{T}$ e di classe $C^1$ a tratti, con media $\hat f(0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) \, d\theta = 0$. Allora
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} |f(\theta)|^2 \, d\theta \le \frac{1}{2\pi} \int_{-\pi}^{\pi} |f'(\theta)|^2 \, d\theta , $$ {#eq:fwrk-wirtinger}
cioè $\lVert f \rVert_2 \le \lVert f' \rVert_2$. L'uguaglianza vale esattamente quando $f(\theta) = a \cos\theta + b \sin\theta$ per certe costanti $a, b \in \mathbb{C}$.
:::

::: proof
La derivata $f'$ è continua a tratti, quindi $f$ e $f'$ appartengono a $L^2(\mathbb{T})$. Per la @prop:fser-derivative si ha $\widehat{f'}(n) = in \hat f(n)$ per ogni $n$. L'identità di Parseval (@thm:hilb-parseval, insieme al @thm:hilb-trig-complete) si applica a entrambe le funzioni e, poiché $\hat f(0) = 0$, dà
$$ \lVert f' \rVert_2^2 - \lVert f \rVert_2^2 = \sum_{n \ne 0} n^2 |\hat f(n)|^2 - \sum_{n \ne 0} |\hat f(n)|^2 = \sum_{|n| \ge 2} (n^2 - 1) |\hat f(n)|^2 . $$ {#eq:fwrk-wirtinger-gap}
Ogni termine del secondo membro è almeno $0$, e questo dimostra l'@eq:fwrk-wirtinger. L'uguaglianza vale esattamente quando ogni termine è $0$. Poiché $n^2 - 1 > 0$ per $|n| \ge 2$, questo significa $\hat f(n) = 0$ per $|n| \ge 2$. Allora $f$ e $g = \hat f(1) e^{i\theta} + \hat f(-1) e^{-i\theta}$ sono continue e hanno gli stessi coefficienti, quindi $f = g$ per il @thm:fser-uniqueness. Ponendo $a = \hat f(1) + \hat f(-1)$ e $b = i(\hat f(1) - \hat f(-1))$ ottieni $g = a \cos\theta + b \sin\theta$. Viceversa, se $f = a \cos\theta + b \sin\theta$ allora $\hat f(n) = 0$ per $|n| \ne 1$, e la somma nell'@eq:fwrk-wirtinger-gap vale $0$.
:::

L'@eq:fwrk-wirtinger è la **disuguaglianza di Wirtinger**. La condizione sulla media esclude le costanti, per cui $f' = 0$. La dimostrazione usa solo la regola $\widehat{f'}(n) = in \hat f(n)$, quindi si applica a ogni $f$ con derivata in $L^2$, lo spazio di Sobolev di ordine $1$ del Capitolo 3.

Come esempio, prendi l'onda triangolare del Capitolo 1 privata della sua media, $f(\theta) = |\theta| - \frac{\pi}{2}$ su $[-\pi, \pi]$. È continua e di classe $C^1$ a tratti, con $f' = -1$ su $(-\pi, 0)$ e $f' = 1$ su $(0, \pi)$. Quindi $\lVert f' \rVert_2 = 1$, e
$$ \lVert f \rVert_2^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} \Big( |\theta| - \frac{\pi}{2} \Big)^2 d\theta = \frac{\pi^2}{12} , $$
quindi $\lVert f \rVert_2 = \pi/\sqrt{12} = 0.90690$. I coefficienti sono $\hat f(n) = -\frac{2}{\pi n^2}$ per $n$ dispari e $0$ negli altri casi. Le due onde con $n = \pm 1$ portano la parte $8/\pi^2 = 0.81057$ di $\lVert f' \rVert_2^2$, e per questo le due norme sono vicine. La @fig:fwrk-wirtinger mostra $f$ e $f'$.

::: figure fig:fwrk-wirtinger {fig=n8-fwrk-wirtinger width=0.95}
La funzione $f(\theta) = |\theta| - \frac{\pi}{2}$ su $[-\pi, \pi]$, di media $0$ (linea continua), e la sua derivata $f' = \pm 1$ (linea tratteggiata). Le rette orizzontali indicano le norme $\lVert f \rVert_2 = 0.90690$ e $\lVert f' \rVert_2 = 1$. La curva tratteggiata è $-\frac{4}{\pi} \cos\theta$, la parte di $f$ con $n = \pm 1$, per la quale vale l'uguaglianza.
:::

## Altri periodi e un intervallo

Sia $f$ di periodo $\ell > 0$ e di media $0$ su un periodo, continua e di classe $C^1$ a tratti. La funzione $g(\theta) = f(\ell\theta/2\pi)$ ha periodo $2\pi$ e $g'(\theta) = \frac{\ell}{2\pi} f'(\ell\theta/2\pi)$. Applica il @thm:fwrk-wirtinger a $g$ e sostituisci $x = \ell\theta/2\pi$: ottieni
$$ \int_0^\ell |f(x)|^2 \, dx \le \Big( \frac{\ell}{2\pi} \Big)^2 \int_0^\ell |f'(x)|^2 \, dx . $$ {#eq:fwrk-wirtinger-period}
Una funzione su un intervallo può non essere periodica, ma valori nulli agli estremi hanno lo stesso effetto di una media nulla.

::: proposition prop:fwrk-wirtinger-interval (Disuguaglianza di Wirtinger con estremi nulli) {lean="none: Mathlib has no Wirtinger inequality and no piecewise C1 functions"}
Sia $g$ continua su $[0, \pi]$ e di classe $C^1$ a tratti, con $g(0) = g(\pi) = 0$. Allora
$$ \int_0^\pi |g(x)|^2 \, dx \le \int_0^\pi |g'(x)|^2 \, dx , $$
con uguaglianza esattamente quando $g(x) = c \sin x$ per una costante $c$. Su $[0, \ell]$ la costante è $(\ell/\pi)^2$.
:::

::: proof
Prolunga $g$ a una funzione dispari $f$ su $[-\pi, \pi]$ ponendo $f(x) = g(x)$ e $f(-x) = -g(x)$ per $x \ge 0$, e poi con periodo $2\pi$. Poiché $g(0) = 0$, le due metà coincidono in $0$, e poiché $g(\pi) = 0$, i valori in $\pm\pi$ coincidono. Quindi $f$ è continua su $\mathbb{T}$ e di classe $C^1$ a tratti. È dispari, quindi la sua media è $0$. Gli integrali di $|f|^2$ e $|f'|^2$ su $[-\pi, \pi]$ sono il doppio di quelli di $|g|^2$ e $|g'|^2$ su $[0, \pi]$, e il @thm:fwrk-wirtinger dà la disuguaglianza. Nel caso di uguaglianza $f = a \cos x + b \sin x$, e $f(0) = 0$ impone $a = 0$. Per $[0, \ell]$ applica il risultato a $g(\ell x/\pi)$.
:::

Le costanti $(\ell/2\pi)^2$ e $(\ell/\pi)^2$ differiscono di un fattore $4$, perché il prolungamento dispari raddoppia la lunghezza dell'intervallo.

## Il primo autovalore

La disuguaglianza di Wirtinger è un enunciato sugli [[eigenvalue|autovalori]] di $-\frac{d^2}{d\theta^2}$. Sulle funzioni di periodo $2\pi$ le onde sono autofunzioni, $-e_n'' = n^2 e_n$, quindi gli autovalori sono $0, 1, 4, 9, \dots$. Per $f$ di classe $C^2$, un'integrazione per parti su un periodo dà $\lVert f' \rVert_2^2 = \langle f, -f'' \rangle$. La disuguaglianza dice allora che il quoziente $\langle f, -f'' \rangle / \lVert f \rVert_2^2$ è almeno il più piccolo autovalore rimanente, cioè $1$. È la forma del teorema di Rayleigh per le funzioni (@thm:rayleigh), e la dimostrazione è la stessa: per l'@eq:fwrk-wirtinger-gap il quoziente è una media dei numeri $n^2$, con $n \ne 0$, pesati con $|\hat f(n)|^2$.

Su $[0, \pi]$ con estremi nulli le autofunzioni sono $\sin nx$, con $n \ge 1$, e gli autovalori sono $n^2$; il più piccolo è di nuovo $1$. Su $[0, \ell]$ il più piccolo è $(\pi/\ell)^2$, il reciproco della costante della @prop:fwrk-wirtinger-interval.

::: check chk:fwrk-wirtinger
1. Controlla l'@eq:fwrk-wirtinger per $f(\theta) = \sin 2\theta$. Quanto vale il rapporto $\lVert f \rVert_2 / \lVert f' \rVert_2$?
2. Perché $f(\theta) = 1 + \cos\theta$ non contraddice il @thm:fwrk-wirtinger?
3. Quale costante dà l'@eq:fwrk-wirtinger-period per le funzioni di periodo $1$?
:::
