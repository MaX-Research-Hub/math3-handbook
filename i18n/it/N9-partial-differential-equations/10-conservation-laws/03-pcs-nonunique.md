---
title: Troppe soluzioni
source: content/N9-partial-differential-equations/10-conservation-laws/03-pcs-nonunique.md
source_hash: "04ca0091"
translator: agent
reviewed_by: ""
---

Prendi l'equazione di Burgers con i dati $0$ per $x < 0$ e $1$ per $x > 0$. Il salto con velocità $\frac12$ è una soluzione integrale. Ce n'è una migliore. Le rette $x = \xi + tg(\xi)$ che partono dai punti $\xi < 0$ sono verticali, mentre quelle da $\xi > 0$ hanno velocità $1$. Lasciano vuoto un cuneo $0 < x < t$. Lo riempiamo con le rette $x = ct$, $0 < c < 1$, che partono dall'origine, e su ciascuna mettiamo il valore con velocità $c$, cioè $u = c = \frac xt$. Questa è una soluzione nel cuneo, poiché $-\frac{x}{t^2} + \frac xt \cdot \frac1t = 0$.

Facciamo lo stesso per ogni flusso *strettamente convesso*. Questo significa che $f \in C^1(\mathbb{R})$ e $f'$ è strettamente crescente. Allora ogni velocità corrisponde al più a un valore.

::: proposition prop:pcs-fan (Un ventaglio) {lean="none: needs the inverse of f' and integration by parts on a fan in the plane, which Mathlib does not have"}
Sia $f$ strettamente convessa e sia $u_- < u_+$. Sia $\varphi(\xi)$ uguale a $u_-$ per $\xi \le f'(u_-)$, uguale a $u_+$ per $\xi \ge f'(u_+)$, e in mezzo uguale al numero $p$ con $f'(p) = \xi$. Allora $u(x, t) = \varphi\big( \frac xt \big)$ è continua per $t > 0$ ed è una soluzione integrale dell'@eq:pcs-law con i dati $u_-$ per $x < 0$ e $u_+$ per $x > 0$.
:::

::: proof
L'inversa della funzione continua crescente $f'$ su $[u_-, u_+]$ è continua e crescente, quindi $\varphi$ è continua e non decrescente.

Sia $m(\xi) = \xi\varphi(\xi) - f(\varphi(\xi))$. Mostriamo che $m$ è derivabile con $m' = \varphi$. Per $\xi \ne \eta$ sia $p = \varphi(\xi)$ e $r = \varphi(\eta)$. Se $p \ne r$, allora $f(r) - f(p) = c(r - p)$ con $c = f'(w)$ per un $w$ compreso tra $p$ e $r$, e
$$ m(\eta) - m(\xi) = \eta r - \xi p - c(r - p) = (\eta - \xi)p + (\eta - c)(r - p) . $$
Per $f'(u_-) \le \xi, \eta \le f'(u_+)$ il numero $c$ è compreso tra $\xi$ e $\eta$. Quindi l'ultimo termine è al più $|\eta - \xi||r - p|$, e $\frac{m(\eta) - m(\xi)}{\eta - \xi} \to p$ per $\eta \to \xi$. Per $\xi \le f'(u_-)$ la funzione è $m = \xi u_- - f(u_-)$, con derivata $u_-$, e analogamente per $\xi \ge f'(u_+)$. Le derivate laterali coincidono ai due estremi.

Sia $U(x, t) = t \, m\big( \frac xt \big)$ per $t > 0$. Questa funzione è di classe $C^1$ con
$$ U_x = \varphi\Big( \frac xt \Big) = u , \qquad U_t = m\Big( \frac xt \Big) - \frac xt \varphi\Big( \frac xt \Big) = -f(u) . $$
Per una funzione test $\psi \in C^2$ integra per parti due volte:
$$ \iint \big( u\psi_t + f(u)\psi_x \big) = \iint \big( U_x\psi_t - U_t\psi_x \big) = \iint U(-\psi_{tx} + \psi_{xt}) = 0 . $$
Una funzione test $\psi \in C^1$ è limite di funzioni mollificate $\psi * \zeta_\varepsilon$, le cui derivate convergono uniformemente, quindi l'equazione vale anche per questa $\psi$. I dati valgono come nell'@eq:pcs-data, poiché $u = g$ per $|x| \ge Ct$ con una costante $C$. Quindi si applica il @lem:pcs-start.
:::

Questa funzione si chiama **onda di rarefazione**, o ventaglio. In un'onda di questo tipo un gas si dirada. La @fig:pcs-fan la confronta con il salto.

::: figure fig:pcs-fan {fig=n9-pcs-fan width=0.95}
Due soluzioni integrali di $u_t + uu_x = 0$ con i dati $0$ per $x < 0$ e $1$ per $x > 0$, nel piano $(x, t)$ con le caratteristiche tratteggiate. (a) Il ventaglio: $u = \frac xt$ nel cuneo in ombra $0 < x < t$. (b) Il salto lungo $x = \frac t2$ (linea spessa). Le caratteristiche partono dal salto. (c), (d) I grafici delle due soluzioni al tempo $t = 2$.
:::

Le soluzioni sono molte di più. Per ogni $0 < c < 1$ puoi prendere il ventaglio da $0$ a $c$, poi un salto da $c$ a $1$ con velocità $\frac{1 + c}{2}$, che è maggiore di $c$. Anche con i dati $g = 0$ ci sono infinite soluzioni integrali (@exr:pcs-four-pieces). Una è la pendenza $v_x$ della funzione $v = \min(0, |x| - \frac t2)$ nell'@ex:phj-two-solutions.

## Quali salti sono ammissibili

Guarda le caratteristiche. Per un punto $(x, t)$ accanto al salto dell'@ex:pcs-speeds, che scende da $1$ a $0$, passa una retta che si può seguire fino a $t = 0$. Quindi il valore in $(x, t)$ viene dai dati. Accanto al salto che sale la retta riporta al salto stesso a un tempo $t > 0$. Il valore lì non viene da nessuna parte. Nella @fig:pcs-entropy sono disegnati entrambi i casi.

::: figure fig:pcs-entropy {fig=n9-pcs-entropy width=0.95}
Caratteristiche dell'equazione di Burgers in un salto con velocità $\frac12$ (linea spessa). (a) Da $u_- = 1$ a $u_+ = 0$: le caratteristiche entrano nel salto da entrambi i lati. (b) Da $u_- = 0$ a $u_+ = 1$: si allontanano dal salto su entrambi i lati.
:::

Quindi chiediamo che le caratteristiche entrino nel salto da entrambi i lati: i valori a sinistra sono più veloci del salto e quelli a destra sono più lenti,
$$ f'(u_-) \ge s \ge f'(u_+) . $$ {#eq:pcs-lax-condition}
Per $f$ strettamente convessa e $u_- \ne u_+$, dal primo e dall'ultimo termine segue $u_- > u_+$. Viceversa, sia $u_- > u_+$. Allora $s = f'(w)$ con $u_- > w > u_+$, quindi l'@eq:pcs-lax-condition è soddisfatta. Per $f$ strettamente convessa abbiamo la **condizione di entropia**:
$$ u_- > u_+ \qquad \text{per ogni salto: un salto deve decrescere.} $$ {#eq:pcs-down}
Se $f$ è strettamente concava, cioè se $-f$ è strettamente convessa, lo stesso ragionamento dà $u_- < u_+$. Nel traffico un salto deve crescere: un automobilista può imbattersi in una coda improvvisa, ma una coda non si dissolve subito. Con il semaforo verde il salto da $1$ a $0$ diventa un ventaglio (@exr:pcs-green-light).

Un salto che soddisfa la condizione di Rankine-Hugoniot e la condizione di entropia è un **urto**.

Il nome della condizione viene dalla dinamica dei gas. Un gas che attraversa un urto vede aumentare la sua entropia. La condizione dà una direzione al tempo. Se $u(x, t)$ risolve l'equazione di Burgers, allora anche $u(-x, T - t)$ la risolve, ma questa riflessione in $x$ e $t$ trasforma un salto che scende in uno che sale. Dopo un urto il passato non si può recuperare: nell'@ex:pcs-merge ci sono due dati diversi con la stessa soluzione dal tempo $1$ in poi.

::: check chk:pcs-nonunique
1. Scrivi il ventaglio per $f(u) = e^u$ con $u_- = 0$ e $u_+ = 1$.
2. Quali salti ammette l'@eq:pcs-lax-condition per un flusso lineare $f(u) = bu$?
3. Verifica che il ventaglio da $0$ a $c$ con un salto da $c$ a $1$ è una soluzione integrale dell'equazione di Burgers.
:::
