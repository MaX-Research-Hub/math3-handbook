---
title: Funzioni subarmoniche
source: content/G6-riemann-surfaces/09-uniformization/02-unfm-subharmonic.md
source_hash: "b7dc8b4d"
translator: agent
reviewed_by: ""
---

Una funzione continua di una variabile reale è convessa se il suo grafico sta sotto ogni sua corda. Le corde sono i grafici delle soluzioni di $u'' = 0$. In due dimensioni le funzioni armoniche prendono il posto delle funzioni lineari, e i dischi quello degli intervalli.

## La definizione

Sia $X$ una superficie di Riemann. Un *disco di carta chiuso* in $X$ è un insieme $B$ che una carta $z$, definita su un intorno di $B$, manda su un disco chiuso $\{ |z| \leq \rho \}$. Scrivi $\operatorname{int} B$ per $\{ |z| < \rho \}$ e $\partial B$ per la circonferenza $\{ |z| = \rho \}$. Sia $u$ una funzione reale continua su $\partial B$. Per il @thm:harm-dirichlet-disc esiste esattamente una funzione continua su $B$ che è armonica su $\operatorname{int} B$ e coincide con $u$ su $\partial B$. La chiamiamo $u_B$. Al centro,
$$ u_B(0) = \frac{1}{2 \pi} \int_0^{2 \pi} u(\rho e^{it}) \, dt , $$ {#eq:unfm-mean}
dove $u(\rho e^{it})$ è il valore nel punto con $z = \rho e^{it}$.

::: definition def:unfm-subharmonic (Funzione subarmonica su una superficie di Riemann)
Sia $W \subseteq X$ aperto. Una **funzione subarmonica su una superficie di Riemann** è una funzione continua $u \colon W \to \mathbb{R}$ con $u \leq u_B$ su $B$ per ogni disco di carta chiuso $B \subset W$.
:::

::: lean def:unfm-subharmonic
:::

Una funzione armonica $u$ soddisfa $u_B = u$, quindi è subarmonica, e una funzione $u$ è armonica esattamente quando $u$ e $-u$ sono subarmoniche. La definizione non menziona una carta particolare. Il risultato che segue mostra che basta una carta in ogni punto per verificarla.

::: proposition prop:unfm-maximum (Test locale e principio del massimo) {lean="none: the proof compares the function with Poisson integrals on each disc by a maximum principle, a long argument that is not in Mathlib"}
Sia $u$ una funzione reale continua su un insieme aperto $W \subseteq X$. Supponi che per ogni $p \in W$ esista una carta $z$ con $z(p) = 0$ tale che per ogni $\rho > 0$ piccolo
$$ u(p) \leq \frac{1}{2 \pi} \int_0^{2 \pi} u(\rho e^{it}) \, dt . $$ {#eq:unfm-local-test}

1. Se $W$ è connesso e $u$ ha un massimo su $W$, allora $u$ è costante.
2. La funzione $u$ è subarmonica. Viceversa, ogni funzione subarmonica su $W$ soddisfa l'@eq:unfm-local-test.
3. Sia $W$ con chiusura compatta, con $W \neq X$, e sia $h$ armonica su $W$. Se $\limsup_{x \to y} (u(x) - h(x)) \leq 0$ per ogni $y \in \partial W$, allora $u \leq h$ su $W$.
:::

::: proof
1. Sia $m$ il massimo. L'insieme $\{ u = m \}$ è chiuso in $W$. Sia $p$ un suo punto. Nell'@eq:unfm-local-test il secondo membro è al più $m$, ed è minore di $m$ se $u < m$ da qualche parte sulla circonferenza. Quindi $u = m$ su tutte le circonferenze piccole attorno a $p$, e $\{ u = m \}$ è aperto. Poiché $W$ è connesso, $u = m$ su $W$.
2. Sia $B \subset W$ un disco di carta chiuso e $v = u - u_B$ su $B$. La funzione armonica $u_B$ ha la proprietà della media in ogni carta (@thm:harm-mean-value). Quindi $v$ soddisfa l'@eq:unfm-local-test su $\operatorname{int} B$, e $v = 0$ su $\partial B$. Supponi che $v$ abbia un massimo $m > 0$ su $B$. È raggiunto in $\operatorname{int} B$, quindi $v = m$ su $\operatorname{int} B$ per la parte 1. Per continuità $v = m$ su $\partial B$: contraddizione. Quindi $u \leq u_B$. Il viceversa è l'@eq:unfm-mean.
3. Sia $v = u - h$, e supponi che $m = \sup_W v > 0$. Prendi $x_n \in W$ con $v(x_n) \to m$. La chiusura di $W$ è compatta, quindi possiamo supporre che $x_n \to x$. Per ipotesi $x \notin \partial W$, quindi $x \in W$, e $m = v(x)$ è un massimo. Per la parte 1, $v = m$ sulla componente $W'$ di $W$ che contiene $x$. Poiché $X$ è connesso e $W' \neq X$, esiste un punto $y \in \partial W'$, e $y \in \partial W$. In $y$ l'ipotesi non è soddisfatta.
:::

Chiamiamo la parte 3 il *principio di confronto*. Per una funzione armonica $u$ possiamo applicare la parte 1 a $-u$, quindi una funzione armonica con un minimo su un $W$ connesso è costante.

Su una superficie compatta ogni funzione continua ha un massimo, quindi ogni funzione subarmonica su questa superficie è costante.

## Nuove funzioni subarmoniche dalle vecchie

::: proposition prop:unfm-max-subharmonic (Massimi e somme)
Siano $u$ e $v$ subarmoniche su $W$, sia $h$ armonica su $W$, e sia $c \geq 0$. Allora $\max(u, v)$, $u + v$, $c u$ e $u + h$ sono subarmoniche su $W$.
:::

::: proof
Usiamo il test locale. Sia $p \in W$ con $\max(u, v)(p) = u(p)$, diciamo. Allora $u(p)$ è al più la media di $u$ su una circonferenza piccola, e questa è al più la media di $\max(u, v)$. Gli altri casi seguono dalla linearità della media.
:::

::: lean prop:unfm-max-subharmonic
:::

Quindi $\max(x, -x) = |x|$ è subarmonica su $\mathbb{C}$, e lo è anche $\max(0, \log(R/|z|))$ su $\mathbb{C} \setminus \{ 0 \}$. Il minimo di due funzioni subarmoniche può non essere subarmonico: $\min(x, -x) = - |x|$ ha valore $0$ in $0$ e una media negativa su ogni circonferenza attorno a $0$.

::: proposition prop:unfm-poisson-modification (Modifica di Poisson) {lean="none: the proof needs that the Poisson integral of continuous boundary values is harmonic and continuous up to the circle, which Mathlib does not have"}
Sia $u$ subarmonica su $W$ e $B \subset W$ un disco di carta chiuso. Estendi $u_B$ a $W$ ponendo $u_B = u$ fuori da $B$. Allora $u_B$ è subarmonica su $W$, armonica su $\operatorname{int} B$, e $u_B \geq u$. Se anche $v$ è subarmonica su $W$ e $u \leq v$, allora $u_B \leq v_B$.
:::

::: proof
La funzione $u_B$ è continua, poiché le due definizioni coincidono su $\partial B$. Per la @def:unfm-subharmonic, $u \leq u_B$. In un punto di $\operatorname{int} B$, l'@eq:unfm-local-test vale per $u_B$ con uguaglianza. In un punto $p \in W \setminus \operatorname{int} B$, $u_B(p) = u(p)$ è al più la media di $u$ su una circonferenza piccola, e quindi al più la media di $u_B$. Quindi $u_B$ è subarmonica per la @prop:unfm-maximum. La funzione $u_B - v_B$ è armonica su $\operatorname{int} B$ e al più $0$ su $\partial B$. Per il principio di confronto è al più $0$ su $B$.
:::

La funzione $u_B$ è la *modifica di Poisson* di $u$ in $B$. La @fig:unfm-poisson la mostra per $u = |x|$ e il disco unitario.

::: figure fig:unfm-poisson {fig=g6-unfm-poisson width=0.95}
La modifica di Poisson di $u = |x|$ nel disco $B = \{ |z| \leq 1 \}$. (a) I valori sull'asse reale: $u$ è tratteggiata dentro $B$, e $u_B$ è la curva continua. (b) Linee di livello di $u_B$. Fuori da $B$ sono le rette verticali di $u$.
:::

::: example ex:unfm-abs-x (La modifica di $|x|$)
Sulla circonferenza unitaria $|x| = |\cos \theta|$. Questa funzione ha serie di Fourier $\frac{2}{\pi} + \frac{4}{\pi} \sum_{k \geq 1} \frac{(-1)^{k + 1}}{4 k^2 - 1} \cos 2 k \theta$. Quindi
$$ u_B(r e^{i \theta}) = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k \geq 1} \frac{(-1)^{k + 1}}{4 k^2 - 1} \, r^{2k} \cos 2 k \theta . $$
Al centro $u = 0$ e $u_B = \frac{2}{\pi} \approx 0.637$. La modifica ha tolto il punto angoloso di $|x|$ dentro $B$ e ne ha creato uno nuovo sulla circonferenza.
:::

::: check chk:unfm-subharmonic
1. Dimostra che $u = |z|^2$ è subarmonica su $\mathbb{C}$, e trova $u_B$ per $B = \{ |z| \leq \rho \}$.
2. Sia $f$ olomorfa su $X$. Dimostra che $|f|$ è subarmonica.
3. Dove nella dimostrazione della parte 3 della @prop:unfm-maximum si usa che $W \neq X$?
:::
