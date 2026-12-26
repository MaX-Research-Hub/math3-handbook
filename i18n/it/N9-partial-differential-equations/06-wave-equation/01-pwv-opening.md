---
title: Una corda pizzicata
source: content/N9-partial-differential-equations/06-wave-equation/01-pwv-opening.md
source_hash: "6fad9bcd"
translator: agent
reviewed_by: ""
---

## L'equazione

Una corda è distesa lungo l'asse $x$ sotto la tensione $\tau$ e ha massa $\rho$ per unità di lunghezza. Sia $u(x, t)$ il suo spostamento trasversale rispetto all'asse. La parte a destra di $x$ tira con la forza $\tau$ nella direzione della corda. Per pendenze piccole la sua componente trasversale è quasi $\tau u_x$. Un tratto $[x, x + \ell]$ ha massa $\rho\ell$, e la legge di Newton dà
$$ \rho \ell \, u_{tt} \approx \tau u_x(x + \ell, t) - \tau u_x(x, t) . $$
Dividi per $\ell$ e fai tendere $\ell \to 0$. Il risultato è l'equazione delle onde in una dimensione, come nell'@eq:pcl-wave:
$$ u_{tt} = c^2 u_{xx} , \qquad c = \sqrt{\tau / \rho} . $$ {#eq:pwv-string}
Il rapporto $\tau/\rho$ ha unità $\mathrm{m^2/s^2}$, quindi $c$ è una velocità.

L'equazione ha due derivate in $t$. Perciò assegniamo due dati iniziali, la forma $g$ e la velocità $h$:
$$ u(x, 0) = g(x) , \qquad u_t(x, 0) = h(x) . $$ {#eq:pwv-data}
Una corda pizzicata ha $h = 0$. Il martelletto di un pianoforte dà $g = 0$ e una velocità $h$ concentrata vicino a un punto.

## Due fattori

Sia $u$ di classe $C^2$. Le derivate miste $u_{xt}$ e $u_{tx}$ sono uguali, e quindi
$$ (\partial_t - c \, \partial_x)(\partial_t + c \, \partial_x) u = u_{tt} - c^2 u_{xx} . $$ {#eq:pwv-factors}
Ogni fattore è un operatore di trasporto. L'equazione $v_t - cv_x = 0$ dice che $v$ è costante sulle rette $x + ct = \text{const}$, e $w_t + cw_x = 0$ dice che $w$ è costante sulle rette $x - ct = \text{const}$. Perciò per ogni $F$ e $G$ di classe $C^2$ su $\mathbb{R}$ la funzione
$$ u(x, t) = F(x + ct) + G(x - ct) $$ {#eq:pwv-two-waves}
risolve l'@eq:pwv-string. La prima onda si propaga a sinistra con velocità $c$ e la seconda a destra, e nessuna delle due cambia forma.

::: example ex:pwv-standing (Un'onda stazionaria)
Due onde uguali che si propagano in versi opposti possono dare l'impressione che niente si muova lungo la corda. Per la formula di addizione
$$ \sin k(x + ct) + \sin k(x - ct) = 2 \sin kx \cos kct . $$
I punti con $\sin kx = 0$ restano in quiete. Tutti gli altri punti oscillano con periodo $\frac{2\pi}{kc}$. Per $k = \frac{\pi}{L}$ i punti $0$ e $L$ restano in quiete, e questo è un movimento di una corda di lunghezza $L$ con estremi fissi. Il suo periodo è $\frac{2L}{c}$.

La corda del La grave di una chitarra ha frequenza $110 \, \mathrm{Hz}$, ed è lunga $0.65 \, \mathrm{m}$. Quindi $c = 2 \cdot 0.65 \cdot 110 = 143$ metri al secondo.
:::

## La velocità unità

In $n$ dimensioni l'equazione delle onde è $u_{tt} = c^2 \Delta u$. Possiamo scegliere l'unità di tempo in modo che $c = 1$. Poni $s = ct$ e $v(x, s) = u\big( x, \frac sc \big)$. Allora $v_s = \frac1c u_t$ e $v_{ss} = \frac{1}{c^2} u_{tt}$, quindi
$$ v_{ss} = \Delta v , \qquad v(x, 0) = g(x) , \qquad v_s(x, 0) = \tfrac1c h(x) . $$ {#eq:pwv-scale}
Viceversa, ogni soluzione $v$ dell'@eq:pwv-scale dà la soluzione $u(x, t) = v(x, ct)$ dell'equazione con velocità $c$. Perciò una formula per la velocità $1$ dà una formula per la velocità $c$: sostituisci $t$ con $ct$ e $h$ con $\frac hc$. In dimensione $1$ manteniamo $c$. Nelle dimostrazioni per $\mathbb{R}^2$ e $\mathbb{R}^3$ prendiamo $c = 1$.

::: check chk:pwv-opening
1. La tensione di una corda viene quadruplicata. Che cosa succede alla velocità $c$, e che cosa al periodo dell'onda stazionaria nell'@ex:pwv-standing?
2. Quali delle funzioni $(x - ct)^3$, $x^2 + c^2t^2$, $\sin x \sin t$ risolvono l'@eq:pwv-string per ogni $c > 0$?
3. In $\mathbb{R}^3$ la funzione $v = s$ risolve $v_{ss} = \Delta v$ con $v = 0$ e $v_s = 1$ in $s = 0$. Quale soluzione dell'equazione con velocità $c$ ottieni, e qual è $h$?
:::
