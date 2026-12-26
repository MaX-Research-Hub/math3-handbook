---
title: Viscosità
source: content/N9-partial-differential-equations/10-conservation-laws/08-pcs-burgers.md
source_hash: "3bfbfbbc"
translator: agent
reviewed_by: ""
---

Nella @sec:pcs-entropy abbiamo supposto che le soluzioni con una piccola viscosità convergano. Per l'equazione di Burgers possiamo dimostrarlo, perché
$$ u_t + uu_x = \varepsilon u_{xx} \quad (t > 0) , \qquad u(x, 0) = g(x) $$ {#eq:pcs-viscous-burgers}
ha una soluzione esplicita per ogni $\varepsilon > 0$.

## Un urto con una larghezza

Cerchiamo prima un'onda di forma fissa e velocità $s$ che passa da $1$ a sinistra a $0$ a destra: $u(x, t) = w(x - st)$. L'equazione è $-sw' + ww' = \varepsilon w''$. Integra una volta: $\varepsilon w' = \frac12 w^2 - sw$, dove la costante è $0$ perché $w$ e $w'$ tendono a $0$ a destra. A sinistra $w \to 1$ e $w' \to 0$, quindi $s = \frac12$, la velocità dell'urto. L'equazione $w' = -\frac{1}{2\varepsilon} w(1 - w)$ ha soluzione $w(\xi) = \frac{1}{1 + e^{\xi/(2\varepsilon)}}$, a meno di uno spostamento di $\xi$. Quindi
$$ u(x, t) = \tfrac12 \Big( 1 - \tanh \frac{x - t/2}{4\varepsilon} \Big) . $$ {#eq:pcs-traveling}
La transizione ha una larghezza proporzionale a $\varepsilon$ (@fig:pcs-viscous). Per $\varepsilon \to 0$ l'onda tende all'urto in ogni punto $x \ne \frac t2$. Un'onda che sale da $0$ a $1$ non esiste: lo stesso calcolo con $w(-\infty) = 0$ e $w(\infty) = 1$ dà $\varepsilon w' = -\frac12 w(1 - w) < 0$, e questo è assurdo. La viscosità conosce la condizione di entropia.

::: figure fig:pcs-viscous (Onda progressiva) {fig=n9-pcs-viscous width=0.8}
L'onda progressiva dell'@eq:pcs-traveling al tempo $t = 0$ per $\varepsilon = 0.2$, $0.1$ e $0.03$, e l'urto (linea sottile). Per passare dal valore $0.9$ al valore $0.1$ l'onda ha bisogno della lunghezza $4\varepsilon \log 9 = 8.8\varepsilon$.
:::

## La trasformazione di Cole-Hopf

Integra l'equazione come nelle sezioni precedenti. Se $U_x = u$ e $U_t + \frac12 (U_x)^2 = \varepsilon U_{xx}$, allora $u$ risolve l'@eq:pcs-viscous-burgers. Ora poni $\phi = e^{-U/(2\varepsilon)}$. Allora $\phi_t = -\frac{\phi}{2\varepsilon} U_t$ e $\varepsilon\phi_{xx} = -\frac{\phi}{2\varepsilon} (\varepsilon U_{xx} - \frac12 (U_x)^2)$, quindi l'equazione per $U$ diventa $\phi_t = \varepsilon\phi_{xx}$, un'equazione del calore. In termini di $u$ la sostituzione è
$$ u = -2\varepsilon \frac{\phi_x}{\phi} . $$ {#eq:pcs-cole-hopf}
Questa è la **trasformazione di Cole-Hopf**, trovata da Hopf [@hopf1950] e Cole [@cole1951].

::: proposition prop:pcs-cole-hopf (L'equazione di Burgers con viscosità) {lean="none: Mathlib has no Cole-Hopf transform and no differentiation under the integral for this heat convolution"}
Sia $\varepsilon > 0$, sia $g$ misurabile con $|g| \le B$, e sia $G(x) = \int_0^x g(y) \, dy$. Sia $A(y; x, t) = \frac{(x - y)^2}{2t} + G(y)$ e
$$ u^\varepsilon(x, t) = \frac{\int_{-\infty}^\infty \frac{x - y}{t} \, e^{-A(y; x, t)/(2\varepsilon)} \, dy}{\int_{-\infty}^\infty e^{-A(y; x, t)/(2\varepsilon)} \, dy} \qquad (t > 0) . $$ {#eq:pcs-cole-hopf-solution}
Allora $u^\varepsilon$ ha derivate continue di ogni ordine per $t > 0$, risolve lì l'@eq:pcs-viscous-burgers e soddisfa $|u^\varepsilon| \le B$. Se $g$ è continua in $x_0$, allora $u^\varepsilon(x, t) \to g(x_0)$ per $(x, t) \to (x_0, 0)$.
:::

Per la dimostrazione prendi la soluzione $\phi$ dell'equazione del calore con dati $e^{-G/(2\varepsilon)}$. Questi dati sono al più $e^{B|x|/(2\varepsilon)}$, quindi il @thm:pht-cauchy si applica a ogni istante, dopo un cambio dell'unità di tempo. I passaggi sono l'oggetto dell'@exr:pcs-cole-hopf-proof.

## Il limite

La funzione $A$ nell'esponente è la funzione dell'@eq:pcs-action della formula di Lax-Oleinik, poiché $L(q) = \frac12 q^2$. Questo è il motivo del teorema seguente. Il numero $u^\varepsilon(x, t)$ è la media di $\frac{x - y}{t}$ con un peso che è massimo dove $A$ è minima. Per $\varepsilon$ piccolo tutto il peso è vicino al punto di minimo.

::: theorem thm:pcs-vanishing (Piccola viscosità) {lean="none: needs the Laplace method for the integrals of the Cole-Hopf formula and the Lax-Oleinik formula, which Mathlib does not have"}
Sia $g$ limitata e misurabile, sia $u^\varepsilon$ la funzione dell'@eq:pcs-cole-hopf-solution, e sia $u$ la soluzione entropica dell'equazione di Burgers (@eq:pcs-burgers) con dati $g$, data dall'@eq:pcs-lax-oleinik. Allora
$$ u^\varepsilon(x, t) \to u(x, t) \qquad \text{per } \varepsilon \to 0 $$ {#eq:pcs-vanishing}
in ogni punto $(x, t)$ con $t > 0$ e $x \notin N_t$, cioè dove $A(\cdot; x, t)$ ha uno e un solo punto di minimo. Per ogni $t$ questi sono tutti gli $x$ tranne al più un'infinità numerabile, quindi quasi tutti i punti. Inoltre $\int_{-R}^R |u^\varepsilon(x, t) - u(x, t)| \, dx \to 0$ per ogni $t > 0$ e $R > 0$.
:::

::: proof
Fissa $t > 0$ e $x \notin N_t$. Sia $y_0 = y(x, t)$ il punto di minimo e $A_0 = A(y_0; x, t)$. Sia $r > 0$. Mostriamo che il peso con $|y - y_0| \ge r$ diventa trascurabile.

Il quoziente $\frac{A(y; x, t) - A_0}{(y - y_0)^2}$ è continuo e positivo per $|y - y_0| \ge r$. Tende a $\frac{1}{2t}$ per $|y| \to \infty$, perché $|G(y)| \le B|y|$. Quindi è maggiore o uguale a un numero $\kappa > 0$, e
$$ A(y; x, t) - A_0 \ge \kappa(y - y_0)^2 \qquad \text{per } |y - y_0| \ge r . $$ {#eq:pcs-laplace-lower}
Poiché $A$ è continua, esiste $r' > 0$ tale che $A(y; x, t) - A_0 \le \frac12 \kappa r^2$ per $|y - y_0| \le r'$.

Dividi numeratore e denominatore dell'@eq:pcs-cole-hopf-solution per $e^{-A_0/(2\varepsilon)}$. Il peso diventa allora $\rho(y) = e^{-(A(y; x, t) - A_0)/(2\varepsilon)}$ e per l'@eq:pcs-lax-oleinik vale $u(x, t) = \frac{x - y_0}{t}$. Quindi
$$ |u^\varepsilon(x, t) - u(x, t)| \le \frac1t \cdot \frac{\int |y - y_0| \, \rho(y) \, dy}{\int \rho(y) \, dy} \le \frac1t \Big( r + \frac{\int_{|y - y_0| \ge r} |y - y_0| \, \rho(y) \, dy}{\int \rho(y) \, dy} \Big) . $$
Per l'@eq:pcs-laplace-lower l'ultimo numeratore è al più $2\int_r^\infty ze^{-\kappa z^2/(2\varepsilon)} \, dz = \frac{2\varepsilon}{\kappa} e^{-\kappa r^2/(2\varepsilon)}$. Il denominatore è almeno $2r'e^{-\kappa r^2/(4\varepsilon)}$, per la scelta di $r'$. Quindi il rapporto è al più $\frac{\varepsilon}{\kappa r'} e^{-\kappa r^2/(4\varepsilon)}$, che tende a $0$ per $\varepsilon \to 0$. Quindi il limite superiore di $|u^\varepsilon - u|$ è al più $\frac rt$. Questo vale per ogni $r > 0$, quindi il limite superiore è $0$.

L'insieme $N_t$ è numerabile per il @thm:pcs-lax-oleinik. Poiché $|u^\varepsilon - u| \le 2B$, l'ultima affermazione segue per il teorema della convergenza dominata.
:::

Quindi le disuguaglianze di Kružkov, il minimo di Lax e Oleinik e il limite per piccola viscosità danno la stessa funzione. In un punto di un urto ci sono almeno due punti di minimo, e il teorema non dice niente. Per i dati $1$ e $0$ dell'@ex:pcs-speeds vale $u^\varepsilon = \frac12$ sull'urto, per ogni $\varepsilon$, per simmetria.

::: check chk:pcs-burgers
1. Trova l'onda progressiva da $u_- = 2$ a $u_+ = -2$. Qual è la sua velocità?
2. Calcola $u^\varepsilon$ dall'@eq:pcs-cole-hopf per la soluzione $\phi = 1 + e^{(t/4 - x/2)/\varepsilon}$ di $\phi_t = \varepsilon\phi_{xx}$.
3. Sia $x_0$ un punto dove $A(\cdot; x_0, t)$ ha due punti di minimo. Perché lì la dimostrazione non funziona?
:::
