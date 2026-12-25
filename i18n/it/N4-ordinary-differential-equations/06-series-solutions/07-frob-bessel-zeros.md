---
title: Zeri e grandezza delle funzioni di Bessel
source: content/N4-ordinary-differential-equations/06-series-solutions/07-frob-bessel-zeros.md
source_hash: "4256b3ef"
translator: agent
reviewed_by: ""
---

Gli zeri positivi di $J_\nu$ determinano i toni di un tamburo. Questa sezione mostra che ce ne sono infiniti, che gli zeri di ordini contigui si alternano e quanto distano tra loro. Enuncia anche la forma di $J_\nu$ per $x$ grande.

## Infiniti zeri

Il termine $x y'$ nell'equazione di Bessel si può eliminare. Per l'@exr:lvar-normal-form la funzione $u = \sqrt{x} \, J_\nu(x)$ risolve
$$ u'' + \Big( 1 + \frac{\frac14 - \nu^2}{x^2} \Big) u = 0 , \qquad x > 0 . $$ {#eq:frob-bessel-normal}
Il fattore $\sqrt{x}$ non ha zeri, quindi $u$ e $J_\nu$ hanno gli stessi zeri positivi. Per $x$ grande il coefficiente è vicino a $1$ e l'equazione è vicina a $u'' + u = 0$, le cui soluzioni $\sin(x - \varphi)$ hanno zeri alla distanza $\pi$. Il teorema di confronto di Sturm, che si dimostra nel Capitolo 8, rende preciso questo fatto:

> Se $u'' + Q_1 u = 0$ e $v'' + Q_2 v = 0$ su un intervallo con $Q_2 \ge Q_1$ continue, e $u$ è una soluzione non identicamente nulla con zeri in $a < b$, allora ogni soluzione $v$ ha uno zero in $[a, b]$.

Per l'@eq:frob-bessel-normal, fissato $0 < \kappa < 1$, scegliamo $X$ così grande che $1 + (\frac14 - \nu^2)/x^2 \ge \kappa^2$ per $x \ge X$. La funzione $\sin(\kappa(x - a))$ risolve $v'' + \kappa^2 v = 0$ e ha zeri in $a$ e $a + \pi/\kappa$. Per ogni $a \ge X$ il teorema di confronto con $Q_1 = \kappa^2$ dà uno zero di $u$ in $[a, a + \pi/\kappa]$. Quindi $J_\nu$ ha infiniti zeri positivi $j_{\nu,1} < j_{\nu,2} < \cdots$ e, per $k$ grande, la loro distanza è al massimo $\pi/\kappa$, per ogni $\kappa < 1$.

Il confronto nell'altro verso dà una minorazione. Se $\nu > \frac12$, il coefficiente dell'@eq:frob-bessel-normal è minore di $1$ e, fra due zeri di $u$, la funzione $\sin(x - a)$ ha uno zero per ogni $a$. Quindi zeri consecutivi di $J_\nu$ distano almeno $\pi$. Se $0 \le \nu < \frac12$, lo stesso ragionamento con i ruoli invertiti mostra che distano al massimo $\pi$. Per $\nu = \frac12$ la distanza è esattamente $\pi$, per la @prop:frob-bessel-half. In tutti i casi la distanza tende a $\pi$.

## Gli zeri si alternano

::: example ex:frob-interlace (Intreccio degli zeri)
Tra due zeri positivi consecutivi di $J_\nu$ c'è esattamente uno zero di $J_{\nu + 1}$, per $\nu \ge 0$. Per l'@eq:frob-bessel-derivative, $(x^{-\nu} J_\nu)' = -x^{-\nu} J_{\nu+1}$. Se $a < b$ sono zeri consecutivi di $J_\nu$, sono anche zeri di $x^{-\nu} J_\nu$, e per il teorema di Rolle la sua derivata ha uno zero in $(a, b)$, che è uno zero di $J_{\nu + 1}$. Allo stesso modo $(x^{\nu+1} J_{\nu+1})' = x^{\nu+1} J_\nu$ dà uno zero di $J_\nu$ tra due zeri di $J_{\nu + 1}$. Se $J_{\nu+1}$ avesse due zeri in $(a, b)$, allora $J_\nu$ avrebbe uno zero tra loro, e questo non accade. Infine, $J_{\nu+1}$ non ha zeri in $(0, j_{\nu,1})$: uno zero $c$ di questo tipo darebbe uno zero di $J_\nu$ in $(0, c)$, per il teorema di Rolle applicato a $x^{\nu+1} J_{\nu+1}$ su $[0, c]$.
:::

I primi zeri, calcolati con il metodo di bisezione usando la funzione `BesselJ` dell'@alg:frob-bessel, sono nella tabella.

| $k$ | $j_{0,k}$ | $j_{1,k}$ | $j_{2,k}$ | $j_{3,k}$ |
|---|---|---|---|---|
| 1 | 2.40483 | 3.83171 | 5.13562 | 6.38016 |
| 2 | 5.52008 | 7.01559 | 8.41724 | 9.76102 |
| 3 | 8.65373 | 10.17347 | 11.61984 | 13.01520 |
| 4 | 11.79153 | 13.32369 | 14.79595 | 16.22347 |

## La grandezza per $x$ grande

Per la posizione degli zeri serve la fase di $J_\nu$ per $x$ grande, che si ricava da una formula integrale per $J_\nu$ e dai metodi di N23. Enunciamo il risultato [@olver2026, 10.17.3]: per $x \to \infty$,
$$ J_\nu(x) = \sqrt{\frac{2}{\pi x}} \Big( \cos\Big( x - \frac{\nu\pi}{2} - \frac{\pi}{4} \Big) + O\Big( \frac1x \Big) \Big) , $$ {#eq:frob-bessel-asymptotic}
e $Y_\nu$ ha la stessa forma con $\sin$ al posto di $\cos$. Per $\nu = \frac12$ questa forma è esatta, per la @prop:frob-bessel-half. La @fig:frob-bessel-asymptotic confronta $J_0$ con la sua forma asintotica.

::: figure fig:frob-bessel-asymptotic {fig=n4-frob-bessel-asymptotic width=1.0}
A sinistra: $J_0$ (linea continua) e $\sqrt{2/(\pi x)} \cos(x - \pi/4)$ (linea tratteggiata) per $0 < x \le 12$. Le due curve si distinguono a occhio solo per $x < 3$. A destra: la differenza delle due per $3 \le x \le 30$. È al massimo $0.0025$ per $x \ge 10$ e al massimo $0.0007$ per $x \ge 25$, e decresce come $x^{-3/2}$, cioè come la grandezza del termine $O(1/x)$ nell'@eq:frob-bessel-asymptotic moltiplicata per $\sqrt{2/(\pi x)}$.
:::

Gli zeri del coseno nell'@eq:frob-bessel-asymptotic danno l'approssimazione
$$ j_{\nu,k} \approx \Big( k + \frac{\nu}{2} - \frac14 \Big) \pi . $$
Per $\nu = 0$ dà $2.356$, $5.498$, $8.639$, $11.781$ contro i valori $2.405$, $5.520$, $8.654$, $11.792$ della tabella. L'errore decresce come $1/k$.

## Il tamburo vibrante

Un tamburo è una membrana tesa su un cerchio di raggio $a$ e fissata al bordo. Il suo spostamento $w(r, \theta, t)$ in coordinate polari soddisfa l'equazione delle onde $w_{tt} = c^2 \Delta w$, dove
$$ \Delta w = w_{rr} + \frac{1}{r} w_r + \frac{1}{r^2} w_{\theta\theta} $$
è l'operatore di Laplace in coordinate polari, e $w = 0$ per $r = a$. Cerchiamo vibrazioni di singola frequenza $\omega$ della forma $w = R(r) \cos(n\theta) \cos(\omega t)$ con un intero $n \ge 0$. Allora l'equazione delle onde diventa
$$ R'' + \frac{1}{r} R' + \Big( \frac{\omega^2}{c^2} - \frac{n^2}{r^2} \Big) R = 0 . $$
Con $x = \omega r / c$ questa è l'equazione di Bessel di ordine $n$. La soluzione deve essere limitata nel centro, il che esclude $Y_n$, quindi $R(r) = J_n(\omega r/c)$ a meno di un fattore. La condizione al bordo $J_n(\omega a/c) = 0$ ammette solo le frequenze
$$ \omega_{n,k} = \frac{c}{a} \, j_{n,k} , \qquad n \ge 0 , \quad k \ge 1 . $$
Su una corda le frequenze sono $1, 2, 3, \dots$ volte la più bassa, e il suono ha un'intonazione definita. Sul tamburo sono $j_{n,k}/j_{0,1}$ volte la più bassa, cioè $1$, $1.593$, $2.136$, $2.295$, $2.653$, $2.917$, e così via, non interi. Le linee nodali, dove la membrana resta ferma, sono le circonferenze $r = a \, j_{n,l}/j_{n,k}$ con $l < k$ e i $2n$ raggi dove $\cos(n\theta) = 0$. La @fig:frob-opening mostra tre dei modi.

::: check chk:frob-bessel-zeros
1. Dimostra che zeri consecutivi di $J_1$ distano almeno $\pi$ e verifica il fatto nella tabella.
2. Usa l'@eq:frob-bessel-asymptotic per stimare $J_0(100)$ e lo zero $j_{1,10}$.
3. Un tamburo ha frequenza più bassa $100$ Hz. Trova le frequenze dei modi $(1, 1)$ e $(0, 2)$.
:::
