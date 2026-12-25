---
title: L'alternativa
source: content/N4-ordinary-differential-equations/07-boundary-value/02-bvp-alternative.md
source_hash: "c811f4ab"
translator: agent
reviewed_by: ""
---

La sezione precedente ha ridotto un problema al contorno lineare a un sistema lineare $2 \times 2$. Un sistema lineare quadrato ha esattamente una soluzione per ogni termine noto quando il suo sistema omogeneo ha solo la soluzione nulla. Questa sezione trasporta questo enunciato al problema al contorno.

## Il teorema

Sia $L y = y'' + p y' + q y$ con $p$, $q$ continue su $[a, b]$, e siano $B_1$, $B_2$ le due forme lineari della @def:bvp-problem. Consideriamo il problema
$$ L y = g , \qquad B_1 y = \gamma_1 , \qquad B_2 y = \gamma_2 , $$ {#eq:bvp-full}
e il problema omogeneo $L y = 0$, $B_1 y = B_2 y = 0$.

::: theorem thm:bvp-alternative (L'alternativa per i problemi al contorno)
Vale esattamente uno dei due casi seguenti.

1. Il problema omogeneo ha solo la soluzione $y = 0$. Allora per ogni $g$ continua e per tutti i numeri $\gamma_1$, $\gamma_2$ il problema @eq:bvp-full ha esattamente una soluzione.
2. Il problema omogeneo ha una soluzione $z \ne 0$. Allora esistono dati $g$, $\gamma_1$, $\gamma_2$ per cui l'@eq:bvp-full non ha soluzione, e quando l'@eq:bvp-full ha una soluzione $y$, ne ha infinite: $y + c z$ per ogni numero $c$.
:::

::: proof
Siano $y_1$, $y_2$ le soluzioni di $L y = 0$ con $y_1(a) = 1$, $y_1'(a) = 0$ e $y_2(a) = 0$, $y_2'(a) = 1$, e sia $y_p$ la soluzione di $L y = g$ con $y_p(a) = y_p'(a) = 0$. Esistono su tutto $[a, b]$ per il @thm:lvar-global, e ogni soluzione di $L y = g$ è $y = y_p + c_1 y_1 + c_2 y_2$ per un'unica coppia $(c_1, c_2)$, cioè $c_1 = y(a)$ e $c_2 = y'(a)$. Le forme $B_j$ sono lineari, quindi $y$ risolve l'@eq:bvp-full esattamente quando
$$ M \begin{pmatrix} c_1 \\ c_2 \end{pmatrix} = \begin{pmatrix} \gamma_1 - B_1 y_p \\ \gamma_2 - B_2 y_p \end{pmatrix} , \qquad M = \begin{pmatrix} B_1 y_1 & B_1 y_2 \\ B_2 y_1 & B_2 y_2 \end{pmatrix} . $$ {#eq:bvp-matrix}
Con $g = 0$ si ha $y_p = 0$, quindi le soluzioni del problema omogeneo sono le funzioni $c_1 y_1 + c_2 y_2$ con $M c = 0$, e l'applicazione $c \mapsto c_1 y_1 + c_2 y_2$ è iniettiva.

Se il problema omogeneo ha solo la soluzione nulla, allora $M c = 0$ solo per $c = 0$, quindi $\det M \ne 0$, e l'@eq:bvp-matrix ha esattamente una soluzione $c$ per ogni termine noto. Questo è il primo caso.

Se il problema omogeneo ha una soluzione $z \ne 0$, allora $\det M = 0$, e l'immagine di $M$ è un sottospazio di $\mathbb{R}^2$ di dimensione al massimo $1$. Prendiamo $g = 0$ e un vettore $(\gamma_1, \gamma_2)$ fuori da questa immagine. Allora $y_p = 0$, e l'@eq:bvp-matrix non ha soluzione. Se $y$ risolve l'@eq:bvp-full, allora $L(y + c z) = g$ e $B_j(y + c z) = B_j y = \gamma_j$ per ogni $c$, e queste funzioni sono diverse per $c$ diversi. I due casi si escludono a vicenda, poiché nel primo la soluzione del problema omogeneo è unica.
:::

::: lean thm:bvp-alternative
:::

I due casi costituiscono l'**alternativa di Fredholm per i problemi al contorno**. Fredholm dimostrò lo stesso enunciato per le equazioni integrali $f - \lambda K f = g$, come in N3, Capitolo 10.

La dimensione dello spazio delle soluzioni omogenee dipende dalle condizioni.

::: proposition prop:bvp-kernel-dimension (Condizioni separate danno un nucleo di dimensione al massimo uno)
Se le condizioni sono separate, le soluzioni del problema omogeneo formano uno spazio vettoriale di dimensione $0$ o $1$.
:::

::: proof
Siano $y$ e $z$ soluzioni del problema omogeneo. I vettori $(y(a), y'(a))$ e $(z(a), z'(a))$ stanno entrambi sulla retta $\alpha_0 x_0 + \alpha_1 x_1 = 0$ di $\mathbb{R}^2$, quindi sono linearmente dipendenti: esistono numeri $c, d$, non entrambi nulli, tali che $c (y(a), y'(a)) + d (z(a), z'(a)) = 0$. Allora $c y + d z$ risolve $L w = 0$ con $w(a) = w'(a) = 0$, e per il @thm:exu-picard-lindelof $c y + d z = 0$.
:::

Per condizioni non separate lo spazio può avere dimensione $2$. Su $[0, 2\pi]$ l'equazione $y'' + y = 0$ con le condizioni periodiche $y(0) = y(2\pi)$, $y'(0) = y'(2\pi)$ ha come soluzioni omogenee tutte le funzioni $c_1 \cos t + c_2 \sin t$, e $M = 0$.

## La condizione sui dati

Nel secondo caso il teorema afferma che per certi dati non c'è soluzione, ma non dice quali. Per il problema di Dirichlet di un'equazione priva del termine $y'$ la risposta è un integrale.

::: proposition prop:bvp-solvability (La condizione di risolubilità)
Siano $q$ e $g$ continue su $[a, b]$, e sia $z \ne 0$ soluzione di $z'' + q z = 0$ con $z(a) = z(b) = 0$. Allora il problema $y'' + q y = g$, $y(a) = y(b) = 0$ ha una soluzione se e solo se
$$ \int_a^b g(t) \, z(t) \, dt = 0 . $$ {#eq:bvp-solvability}
:::

::: proof
Per qualsiasi funzione $y$, $z$ di classe $C^2$, la derivata di $y' z - y z'$ è $y'' z - y z''$. Se $y$ è una soluzione, allora
$$ \int_a^b g z \, dt = \int_a^b \big( (y'' + q y) z - y (z'' + q z) \big) \, dt = \big[ y' z - y z' \big]_a^b = 0 , $$
poiché $y$ e $z$ si annullano a entrambi gli estremi. Questo dimostra che la condizione è necessaria.

Per il viceversa, sia $y_p$ soluzione di $y'' + q y = g$ con $y_p(a) = y_p'(a) = 0$. Poiché $z(a) = 0$ e $z \ne 0$, per il teorema di unicità $z'(a) \ne 0$ e $z'(b) \ne 0$. Sia $w$ soluzione dell'equazione $w'' + q w = 0$ con $w(a) = 1$, $w'(a) = 0$. Il suo wronskiano con $z$ in $a$ è $z(a) w'(a) - z'(a) w(a) = -z'(a) \ne 0$, quindi $z$, $w$ formano un sistema fondamentale, e le soluzioni di $y'' + q y = g$ sono $y_p + c z + d w$. La condizione $y(a) = 0$ dà $d = 0$, e allora $y(b) = y_p(b) + c z(b) = y_p(b)$. Quindi una soluzione esiste esattamente quando $y_p(b) = 0$. Il calcolo della prima parte, applicato a $y_p$, dà
$$ \int_a^b g z \, dt = \big[ y_p' z - y_p z' \big]_a^b = -y_p(b) \, z'(b) , $$
e poiché $z'(b) \ne 0$, $y_p(b) = 0$ vale esattamente quando vale l'@eq:bvp-solvability.
:::

::: lean prop:bvp-solvability
:::

::: example ex:bvp-alternative (Risonanza su una corda)
Sia $y'' + y = g$ su $[0, \pi]$ con $y(0) = y(\pi) = 0$. Il problema omogeneo ha soluzione $z = \sin t$.

Per $g = \cos t$ l'integrale $\int_0^\pi \cos t \sin t \, dt$ vale $0$, quindi esistono soluzioni. Una è $y = \frac{t}{2} \sin t$: le sue derivate sono $y' = \frac12 \sin t + \frac{t}{2} \cos t$ e $y'' = \cos t - \frac{t}{2} \sin t$, quindi $y'' + y = \cos t$, e $y$ si annulla in $0$ e $\pi$. Tutte le soluzioni sono $\frac{t}{2} \sin t + c \sin t$.

Per $g = 1$ l'integrale $\int_0^\pi \sin t \, dt = 2$ non è $0$, quindi non esiste soluzione. Le soluzioni dell'equazione con $y(0) = 0$ sono $1 - \cos t + c \sin t$, e tutte terminano con $y(\pi) = 2$.
:::

La @fig:bvp-alternative mostra i due casi. Nel linguaggio del Capitolo 2, la forza $\cos t$ ha la frequenza naturale della corda, come nella risonanza della @prop:lsys-resonance. Ma su $[0, \pi]$ è ortogonale a $\sin t$, e il fattore crescente $t$ in $\frac{t}{2} \sin t$ non si nota agli estremi.

::: figure fig:bvp-alternative {fig=n4-bvp-alternative width=1.0}
Il problema $y'' + y = g$ su $[0, \pi]$ con $y(0) = y(\pi) = 0$. (a) Per $g = \cos t$ esistono infinite soluzioni $\frac{t}{2} \sin t + c \sin t$, disegnate per diversi valori di $c$. (b) Per $g = 1$ ogni soluzione dell'equazione con $y(0) = 0$ è $1 - \cos t + c \sin t$, e tutte terminano con $y(\pi) = 2$, quindi nessuna soluzione raggiunge il punto vuoto $(\pi, 0)$.
:::

::: check chk:bvp-alternative
1. Per quali $\omega > 0$ il problema $y'' + \omega^2 y = g$, $y(0) = y(\pi) = 0$ rientra nel secondo caso del @thm:bvp-alternative?
2. L'equazione $y'' + y = t$ su $[0, \pi]$ con $y(0) = y(\pi) = 0$ ha soluzione?
3. Trova tutte le soluzioni del problema omogeneo $y'' = 0$, $y'(0) = y'(1) = 0$. Dimostra che $y'' = g$ con queste condizioni ha soluzione solo se $\int_0^1 g \, dt = 0$.
:::
