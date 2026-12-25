---
title: Problemi a due punti
source: content/N4-ordinary-differential-equations/07-boundary-value/01-bvp-problems.md
source_hash: "d80e3a07"
translator: agent
reviewed_by: ""
---

Un problema di Cauchy fissa il valore e la pendenza di una soluzione in un punto. Molti problemi di fisica fissano invece una condizione in ciascuno di due punti.

## La temperatura stazionaria in una barra

Una barra sottile occupa $[0, 1]$. I suoi lati sono isolati, i due estremi sono mantenuti alla temperatura $0$, e una sorgente fornisce calore al ritmo $f(t)$ per unità di lunghezza. Dopo molto tempo la temperatura $u(t)$ non cambia più. Allora il calore che esce da un breve pezzo $[t, t + \Delta t]$ attraverso i suoi estremi è uguale al calore che la sorgente gli fornisce. Per la legge di Fourier il flusso di calore è $-u'$, in unità dove la conducibilità è $1$, e il bilancio è $-u'(t + \Delta t) + u'(t) = \int_t^{t + \Delta t} f$. Dividiamo per $\Delta t$ e facciamo tendere $\Delta t \to 0$:
$$ -u'' = f \quad \text{on } [0, 1] , \qquad u(0) = 0 , \qquad u(1) = 0 . $$ {#eq:bvp-rod}
Nessuna condizione fissa $u'(0)$: la pendenza all'estremo fa parte della risposta, poiché dà il calore che lì esce dalla barra.

::: example ex:bvp-rod (Due sorgenti di calore)
Per $f = 1$, due integrazioni danno $u = -\frac12 t^2 + c_1 t + c_2$. Le condizioni danno $c_2 = 0$ e $c_1 = \frac12$, quindi $u = \frac12 t (1 - t)$, con valore massimo $\frac18$ nel punto medio.

Ora supponiamo che lo stesso calore totale $1$ entri solo nel terzo centrale: $f = 3$ su $[\frac13, \frac23]$ e $f = 0$ all'esterno. Il problema è simmetrico rispetto a $t = \frac12$, quindi $u'(\frac12) = 0$. Nel terzo centrale $u'' = -3$, quindi $u'(t) = -3(t - \frac12)$, e $u'(\frac13) = \frac12$. Su $[0, \frac13]$ la temperatura è lineare con $u(0) = 0$ e pendenza $\frac12$. Insieme,
$$ u(t) = \frac{t}{2} \quad \text{on } \big[ 0, \tfrac13 \big] , \qquad u(t) = \frac{t}{2} - \frac32 \Big( t - \frac13 \Big)^2 \quad \text{on } \big[ \tfrac13, \tfrac12 \big] , $$
e $u(1 - t) = u(t)$. Il valore massimo è $u(\frac12) = \frac14 - \frac{1}{24} = \frac{5}{24}$. Qui $f$ ha due salti, e $u''$ ha gli stessi salti, mentre $u$ e $u'$ sono continue.
:::

La @fig:bvp-rod mostra le due sorgenti e le due temperature. Vicino agli estremi entrambe le temperature hanno la stessa pendenza $\frac12$, poiché lo stesso calore $\frac12$ esce da ciascun estremo.

::: figure fig:bvp-rod {fig=n4-bvp-rod width=1.0}
La temperatura stazionaria in una barra con entrambi gli estremi a $0$. (a) Due sorgenti di calore con lo stesso calore totale $1$: $f = 1$ (linea continua) e $f = 3$ nel terzo centrale (tratteggiato). (b) Le temperature $u = \frac12 t(1 - t)$ con valore massimo $\frac18$ (linea continua) e la funzione di secondo grado a tratti dell'@ex:bvp-rod con valore massimo $\frac{5}{24}$ (tratteggiato).
:::

## Definizioni

::: definition def:bvp-problem (Problema al contorno a due punti)
Siano $p$, $q$ e $g$ continue su $[a, b]$, con $a < b$. Un **problema al contorno** lineare su $[a, b]$ è l'equazione
$$ L y = y'' + p(t) y' + q(t) y = g(t) , \qquad a \le t \le b , $$ {#eq:bvp-linear}
insieme a due condizioni $B_1 y = \gamma_1$ e $B_2 y = \gamma_2$, dove $\gamma_1, \gamma_2$ sono numeri e ogni $B_j$ è una forma lineare nei quattro valori $y(a)$, $y'(a)$, $y(b)$, $y'(b)$, e $B_1$, $B_2$ sono linearmente indipendenti. Una soluzione è una funzione $y$ di classe $C^2$ su $[a, b]$ che soddisfa l'equazione ed entrambe le condizioni. Il problema è omogeneo quando $g = 0$ e $\gamma_1 = \gamma_2 = 0$. Un problema al contorno non lineare sostituisce l'equazione con $y'' = f(t, y, y')$.
:::

::: lean def:bvp-problem
:::

::: definition def:bvp-separated (Condizioni al contorno separate)
Le condizioni di un problema al contorno sono **condizioni al contorno separate** quando la prima coinvolge solo l'estremo $a$ e la seconda solo l'estremo $b$:
$$ \alpha_0 \, y(a) + \alpha_1 \, y'(a) = \gamma_a , \qquad \beta_0 \, y(b) + \beta_1 \, y'(b) = \gamma_b , $$ {#eq:bvp-separated}
con $(\alpha_0, \alpha_1) \ne (0, 0)$ e $(\beta_0, \beta_1) \ne (0, 0)$. Sono condizioni di Dirichlet quando $\alpha_1 = \beta_1 = 0$, che fissano i valori agli estremi, e condizioni di Neumann quando $\alpha_0 = \beta_0 = 0$, che fissano le pendenze.
:::

::: lean def:bvp-separated
:::

Le altre condizioni separate, con entrambi i coefficienti non nulli, si chiamano spesso condizioni di Robin. Le condizioni periodiche $y(a) = y(b)$ e $y'(a) = y'(b)$ non sono separate, poiché ciascuna coinvolge entrambi gli estremi. Descrivono un anello, dove $a$ e $b$ sono lo stesso punto.

Un cavo appeso tra due pali ha la forma $y$ con $y'' = k \sqrt{1 + y'^2}$, dove $k$ è il peso per unità di lunghezza diviso per la tensione orizzontale. Le altezze dei due pali sono le due condizioni. Questa equazione è non lineare, e l'@exr:bvp-cable mostra che una catenaria $y = \frac1k \cosh\big( k(t - t_0) \big) + c$ la risolve.

## Una soluzione, nessuna o molte

Per l'equazione @eq:bvp-linear con i due valori $y(a)$ e $y'(a)$ dati, il @thm:lvar-global dà una e una sola soluzione su tutto $[a, b]$. Per un problema al contorno non è così.

::: example ex:bvp-three-cases (La stessa equazione con estremi diversi)
Sia $y'' + y = 0$ su $[0, b]$ con $y(0) = 0$ e $y(b) = \beta$. Le soluzioni dell'equazione sono $y = c_1 \cos t + c_2 \sin t$, e $y(0) = 0$ dà $c_1 = 0$. La seconda condizione è $c_2 \sin b = \beta$.

1. Se $b$ non è un multiplo di $\pi$, allora $c_2 = \beta / \sin b$, e c'è esattamente una soluzione.
2. Se $b = \pi$ e $\beta \ne 0$, la condizione diventa $0 = \beta$, e non c'è soluzione.
3. Se $b = \pi$ e $\beta = 0$, ogni $c_2$ funziona, e ci sono infinite soluzioni $c_2 \sin t$.
:::

Per $b = \pi$ il problema omogeneo, con $\beta = 0$, ha la soluzione non nulla $\sin t$, ed è questo che crea il problema. La sezione successiva dimostra che questo è l'unico modo in cui un problema lineare può andare male.

Il metodo dell'esempio funziona per ogni problema lineare. Siano $y_1$, $y_2$ un sistema fondamentale di $L y = 0$ e sia $y_p$ una soluzione di $L y = g$. Ogni soluzione di $L y = g$ è $y = y_p + c_1 y_1 + c_2 y_2$, e le due condizioni sono due equazioni lineari in $c_1$ e $c_2$. Quindi un problema al contorno lineare è un sistema lineare $2 \times 2$ sotto altre vesti.

::: check chk:bvp-problems
1. Risolvi $y'' = 0$ su $[0, 1]$ con $y(0) = 1$ e $y'(1) = 2$.
2. Per quali $b > 0$ l'equazione $y'' + 4y = 0$ con $y(0) = 0$ e $y(b) = 1$ ha esattamente una soluzione?
3. Le condizioni $y(0) = y(1)$ e $y'(0) = -y'(1)$ sono separate? Scrivile come due forme lineari $B_1$, $B_2$.
:::
