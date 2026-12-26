---
title: La palla
source: content/N9-partial-differential-equations/04-green-poisson/04-pgn-ball.md
source_hash: "e24b981c"
translator: agent
reviewed_by: ""
---

## Il punto immagine

Sia $x$ un punto della palla $B(0, r)$, $x \ne 0$. Nessun punto esterno ha le stesse distanze di $x$ da tutti i punti della sfera. Ma esiste un punto le cui distanze stanno in rapporto costante con quelle da $x$, e questo basta. Poni
$$ \tilde x = \frac{r^2}{|x|^2} \, x . $$ {#eq:pgn-image-point}
Questo è il punto sul raggio da $0$ per $x$ con $|x| \, |\tilde x| = r^2$. Per $|y| = r$ calcoliamo
$$ |x|^2 |y - \tilde x|^2 = |x|^2 r^2 - 2 r^2 \, x \cdot y + r^4 = r^2 \big( |x|^2 - 2 x \cdot y + r^2 \big) = r^2 |y - x|^2 . $$
Quindi
$$ |y - x| = \frac{|x|}{r} \, |y - \tilde x| \qquad \text{per } |y| = r . $$ {#eq:pgn-ratio}
La @fig:pgn-ball-image spiega perché. I triangoli $0xy$ e $0y\tilde x$ hanno lo stesso angolo in $0$, e $\frac{|x|}{r} = \frac{r}{|\tilde x|}$. Sono quindi simili.

::: figure fig:pgn-ball-image {fig=n9-pgn-ball-image width=0.7}
Il punto immagine $\tilde x$ di $x$ in una circonferenza di raggio $r$, con $|x| \, |\tilde x| = r^2$. I triangoli $0xy$ e $0y\tilde x$ sono simili con rapporto $\frac{|x|}{r}$, per ogni punto $y$ della circonferenza.
:::

Così, per $|y| = r$, il valore $\Phi(y - x)$ è uguale a $\Phi\big( \frac{|x|}{r} (y - \tilde x) \big)$. Come funzione di $y$, questa è armonica tranne in $\tilde x$, che sta fuori dalla palla. Il fattore $\frac{|x|}{r}$ non cambia le cose, per la @prop:plp-rotation. Per $x = 0$ il valore sulla sfera è la costante $\Phi(r e_1)$. Quindi la palla ha funzione di Green
$$ G(x, y) = \Phi(y - x) - \Phi\Big( \frac{|x|}{r} (y - \tilde x) \Big) \quad (x \ne 0) , \qquad G(0, y) = \Phi(y) - \Phi(r e_1) . $$ {#eq:pgn-ball-green}
Per $n = 3$ il secondo termine è il potenziale della carica $-\frac{r}{|x|}$ in $\tilde x$. La carica immagine ha valore assoluto maggiore di $1$. Il calcolo qui sopra, ora valido per ogni $y$, dà
$$ \frac{|x|^2}{r^2} |y - \tilde x|^2 = \frac{|x|^2 |y|^2}{r^2} - 2 x \cdot y + r^2 . $$ {#eq:pgn-symmetric-form}
Questa espressione è simmetrica in $x$ e $y$, come richiede la @prop:pgn-symmetry, e vale anche per $x = 0$.

## Il nucleo di Poisson

Calcoliamo ora $-\partial_\nu G$ sulla sfera. Sia $|y| = r$ e $x \ne 0$. Per l'@eq:pgn-gradient e la regola della catena, posto $\lambda = \frac{|x|}{r}$,
$$ \nabla_y G(x, y) = -\frac{y - x}{n\omega_n |y - x|^n} + \frac{\lambda^2 (y - \tilde x)}{n\omega_n \lambda^n |y - \tilde x|^n} = -\frac{(y - x) - (\lambda^2 y - x)}{n\omega_n |y - x|^n} , $$
perché $\lambda |y - \tilde x| = |y - x|$ e $\lambda^2 \tilde x = x$. Il numeratore è $(1 - \lambda^2) y$. La normale è $\nu = \frac{y}{r}$, e $y \cdot \frac{y}{r} = r$. Quindi $-\partial_\nu G = \frac{(1 - \lambda^2) r}{n\omega_n |x - y|^n}$, che è la funzione della definizione seguente. Per $x = 0$ la stessa formula segue da $G(0, y)$.

::: definition def:pgn-poisson-ball (Nucleo di Poisson per la palla)
Il **nucleo di Poisson per la palla** $B(0, r)$ è
$$ K(x, y) = \frac{r^2 - |x|^2}{n\omega_n r \, |x - y|^n} , \qquad |x| < r , \ |y| = r . $$ {#eq:pgn-kernel}
:::

::: lean def:pgn-poisson-ball
:::

Per $n = 2$ e $r = 1$ ottieni $\frac{1}{2\pi} \, \frac{1 - |x|^2}{|x - y|^2}$, il [[poisson-kernel|nucleo di Poisson]] del disco. Per $x = 0$ il nucleo è $\frac{1}{n\omega_n r^{n-1}}$, e allora l'integrale è la media sulla sfera. Quando $x$ si avvicina alla sfera, il nucleo raccoglie la sua massa intorno al punto $\frac{r}{|x|} x$ (@fig:pgn-kernel).

::: figure fig:pgn-kernel {fig=n9-pgn-kernel width=0.8}
Il nucleo di Poisson della palla unitaria in $\mathbb{R}^3$, moltiplicato per l'area $4\pi$, in funzione dell'angolo tra $x$ e $y$, per $|x| = 0.2$, $0.5$ e $0.8$. La media sulla sfera è $1$ per ogni $x$. La scala verticale è logaritmica.
:::

## Esistenza per dati continui

::: theorem thm:pgn-poisson-ball (Formula di Poisson per la palla) {lean="none: Mathlib has no Poisson formula for a ball in R^n and no surface integrals on a sphere with the normal derivative"}
Sia $g$ continua sulla sfera $\partial B(0, r)$ in $\mathbb{R}^n$, $n \ge 2$. Poni
$$ u(x) = \int_{\partial B(0, r)} K(x, y) \, g(y) \, dS(y) \ \ (|x| < r) , \qquad u(x) = g(x) \ \ (|x| = r) . $$ {#eq:pgn-poisson-ball}
Allora $u$ è armonica in $B(0, r)$ e continua in $\bar B(0, r)$.
:::

::: proof
*Passo 1: $K$ è armonica in $x$.* Fissato $y$ con $|y| = r$, poni $z = x - y$. Da $x = y + z$ segue $r^2 - |x|^2 = -2 y \cdot z - |z|^2$, e
$$ n \omega_n r \, K(x, y) = -2 \sum_{i=1}^n y_i \, \frac{z_i}{|z|^n} - |z|^{2 - n} . $$ {#eq:pgn-kernel-split}
La funzione $|z|^{2-n}$ è armonica per $z \ne 0$, ed è costante se $n = 2$. Per l'@eq:pgn-gradient, $\frac{z_i}{|z|^n}$ è una costante per $\partial_i \Phi(z)$, e le derivate di funzioni armoniche sono armoniche. Quindi $K$ è armonica in $x$ su $B(0, r)$. Inoltre $K > 0$.

*Passo 2: la massa è $1$.* Poni $m(x) = \int_{\partial B(0, r)} K(x, y) \, dS(y)$. Per $|x| \le \rho < r$ e $|y| = r$ vale $|x - y| \ge r - \rho$. Quindi $K$ e ciascuna delle sue derivate rispetto a $x$ sono limitate lì, e la misura $dS$ è finita. Per il @thm:mct-parameter-derivative possiamo derivare due volte sotto il segno di integrale, e le derivate sono continue. Per il passo 1, $m$ è armonica. Se $R$ è una matrice ortogonale, allora $K(Rx, Ry) = K(x, y)$, e $dS$ è invariante per $R$ (@thm:cvar-polar). Quindi $m(Rx) = m(x)$, e $m$ è costante su ogni sfera centrata in $0$. Per la proprietà del valor medio questa costante è $m(0)$. Poiché $K(0, y) = \frac{1}{n\omega_n r^{n-1}}$, $m(0) = 1$.

*Passo 3: $u$ è armonica.* Sia $M = \max |g|$. Le derivate di $K(x, y) g(y)$ rispetto a $x$ hanno come maggioranti quelle del passo 2 moltiplicate per $M$. Quindi possiamo ancora derivare sotto il segno di integrale, e $\Delta u(x) = \int \Delta_x K(x, y) g(y) \, dS(y) = 0$.

*Passo 4: i valori al bordo.* Sia $|x_0| = r$ e $\varepsilon > 0$. Scegli $\delta > 0$ tale che $|g(y) - g(x_0)| \le \varepsilon$ per $|y| = r$, $|y - x_0| < \delta$. Sia $|x| < r$ e $|x - x_0| < \frac{\delta}{2}$. Per il passo 2,
$$ |u(x) - g(x_0)| = \Big| \int K(x, y) \big( g(y) - g(x_0) \big) \, dS(y) \Big| \le \varepsilon + 2M \int_{|y - x_0| \ge \delta} K(x, y) \, dS(y) . $$ {#eq:pgn-near-boundary}
Nell'ultimo integrale $|x - y| \ge \frac{\delta}{2}$. Quindi è al più $\frac{r^2 - |x|^2}{n\omega_n r} \big( \frac{2}{\delta} \big)^n \cdot n\omega_n r^{n-1}$. Per $x \to x_0$, $|x| \to r$ e questa quantità tende a $0$. Quindi $|u(x) - g(x_0)| \le 2\varepsilon$ per $x$ vicino a $x_0$. Sulla sfera $u = g$ è continua. Quindi $u$ è continua su $\bar B(0, r)$.
:::

Nella dimostrazione non si usa alcuna funzione subarmonica. Questo conta, perché il sollevamento armonico della @prop:plp-lift richiede una soluzione del problema di Dirichlet in una palla. Così il sollevamento esiste per ogni palla $\bar B \subset U$.

::: theorem thm:pgn-dirichlet-ball (Il problema di Dirichlet in una palla) {lean="none: Mathlib has no Poisson integral for a ball in R^n and no boundary limits of it"}
Sia $B = B(a, r)$ una palla in $\mathbb{R}^n$, $n \ge 2$, e sia $g$ continua su $\partial B$.

1. Esiste una e una sola funzione $u$ continua su $\bar B$, armonica in $B$ e uguale a $g$ su $\partial B$. è
$$ u(x) = \frac{r^2 - |x - a|^2}{n\omega_n r} \int_{\partial B} \frac{g(y)}{|x - y|^n} \, dS(y) , \qquad x \in B . $$ {#eq:pgn-poisson-general}
2. Se $u_1$ e $u_2$ corrispondono ai dati $g_1$ e $g_2$, allora $\max_{\bar B} |u_1 - u_2| = \max_{\partial B} |g_1 - g_2|$.
:::

::: proof
Per $a = 0$ la funzione del @thm:pgn-poisson-ball è una soluzione. Per $a$ qualsiasi basta una traslazione: $u(x + a)$ è armonica su $B(0, r)$ se e solo se $u$ è armonica su $B$. C'è al più una soluzione, e vale la parte 2, per il @cor:plp-uniqueness.
:::

Questa è la prima parte del traguardo di questo libro. Il problema di Dirichlet in una palla è ben posto: la soluzione esiste, è unica e dipende continuamente dai dati (@def:pcl-well-posed). Inoltre ogni funzione continua su $\bar B$ e armonica in $B$ è l'integrale di Poisson dei suoi valori al bordo. Così l'@eq:pgn-poisson-general dà tutti i valori interni a partire dai valori sulla sfera, come fa la formula di Cauchy per le funzioni olomorfe.

::: remark rem:pgn-bounded-data (Dati con salti)
I passi da 1 a 3 richiedono solo che $g$ sia limitata e misurabile. Il passo 4 richiede che $g$ sia continua nel punto $x_0$. Quindi, per una funzione di Borel limitata $g$, l'integrale di Poisson è armonico, sta tra $\inf g$ e $\sup g$, e ha limite $g(x_0)$ in ogni punto di continuità di $g$.
:::

::: example ex:pgn-hemisphere (La palla con la metà superiore calda)
Sia $n = 3$, $r = 1$, e sia $g = 1$ sulla metà superiore della sfera e $0$ sulla metà inferiore. Nel punto $x = (0, 0, h)$ con $0 < |h| < 1$ e per un punto $y$ della sfera all'altezza $t$ vale $|x - y|^2 = 1 + h^2 - 2ht$. La striscia della sfera compresa tra $t$ e $t + dt$ ha area $2\pi \, dt$. Quindi
$$ u(0, 0, h) = \frac{1 - h^2}{2} \int_0^1 \frac{dt}{(1 + h^2 - 2ht)^{3/2}} = \frac12 \Big( 1 + \frac1h \Big( 1 - \frac{1 - h^2}{\sqrt{1 + h^2}} \Big) \Big) . $$ {#eq:pgn-hemisphere}
Per $h = \frac12$ il valore è $\frac12 \big( 1 + 2 \big( 1 - \frac{0.75}{1.118034} \big) \big) = 0.8291796$. Per $h = -\frac12$ la temperatura è $1 - 0.8291796 = 0.1708204$. Per $h$ piccolo è circa $\frac12 + \frac34 h$. Per $h \to 1$ tende a $1$, come dice l'@rem:pgn-bounded-data. Sull'equatore $g$ presenta un salto e lì $u$ non ha limite.
:::

::: check chk:pgn-ball
1. Trova $\tilde x$ per $x = (0, 0, \frac12)$ nella palla unitaria. Verifica l'@eq:pgn-ratio per il polo nord $y = (0, 0, 1)$ e per $y = (1, 0, 0)$.
2. In quale punto della dimostrazione serve il fattore $r^2 - |x|^2$?
3. Quanto vale $\int_{\partial B(0, 1)} K(x, y) \, y_1 \, dS(y)$ per $|x| < 1$?
:::
