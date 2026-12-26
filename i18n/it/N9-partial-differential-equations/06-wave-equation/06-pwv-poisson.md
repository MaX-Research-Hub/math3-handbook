---
title: Due dimensioni
source: content/N9-partial-differential-equations/06-wave-equation/06-pwv-poisson.md
source_hash: "ba642576"
translator: agent
reviewed_by: ""
---

## Il metodo di discesa

Una funzione su $\mathbb{R}^2$ è anche una funzione su $\mathbb{R}^3$ che non dipende dalla terza variabile. Lo stesso vale per le soluzioni dell'equazione delle onde. Hadamard chiamò il passaggio da una formula in $n + 1$ dimensioni a una in $n$ dimensioni il **metodo della discesa** [@hadamard1923]. Lo applichiamo alla formula di Kirchhoff. La sfera $\partial B(x, t)$ in $\mathbb{R}^3$ si trova allora sopra il disco $B(x, t)$ in $\mathbb{R}^2$, come nella @fig:pwv-descent, e un integrale sulla sfera diventa un integrale sul disco.

::: theorem thm:pwv-poisson (Formula di Poisson in due dimensioni) {lean="none: needs Kirchhoff's formula and the method of descent, which Mathlib does not have"}
Sia $g \in C^3(\mathbb{R}^2)$ e $h \in C^2(\mathbb{R}^2)$. Esiste una e una sola funzione $u$ di classe $C^2$ su $\mathbb{R}^2 \times [0, \infty)$ con $u_{tt} = \Delta u$, $u(x, 0) = g(x)$ e $u_t(x, 0) = h(x)$. Per $t > 0$ è
$$ u(x, t) = \frac{1}{2\pi} \frac{\partial}{\partial t} \int_{B(x, t)} \frac{g(y)}{\sqrt{t^2 - |y - x|^2}} \, dy + \frac{1}{2\pi} \int_{B(x, t)} \frac{h(y)}{\sqrt{t^2 - |y - x|^2}} \, dy . $$ {#eq:pwv-poisson}
Un'altra forma, senza la derivata in $t$, è
$$ u(x, t) = \frac{1}{2\pi t} \int_{B(x, t)} \frac{g(y) + \nabla g(y) \cdot (y - x) + t \, h(y)}{\sqrt{t^2 - |y - x|^2}} \, dy . $$ {#eq:pwv-poisson-disc}
:::

Questa è la **formula di Poisson per l'equazione delle onde**.

::: proof
*Esistenza.* Per $w$ su $\mathbb{R}^2$ sia $\bar w(x_1, x_2, x_3) = w(x_1, x_2)$. Allora $\bar g \in C^3(\mathbb{R}^3)$ e $\bar h \in C^2(\mathbb{R}^3)$. Sia $\bar u$ la soluzione del @thm:pwv-kirchhoff per questi dati. I dati non cambiano sotto una traslazione in $x_3$, quindi per l'@eq:pwv-kirchhoff anche $\bar u$ non dipende da $x_3$. Quindi $u(x_1, x_2, t) = \bar u(x_1, x_2, 0, t)$ è di classe $C^2$, ha i dati giusti, e $u_{tt} = \bar u_{tt} = \Delta \bar u = u_{x_1x_1} + u_{x_2x_2}$.

*Unicità.* Se $u$ è una soluzione di classe $C^2$, allora $\bar u$ è una soluzione di classe $C^2$ su $\mathbb{R}^3 \times [0, \infty)$ con i dati $\bar g$ e $\bar h$. E ce n'è una sola.

*La formula.* Sia $x \in \mathbb{R}^2$, $w \in C(\mathbb{R}^2)$ e $\gamma(y) = \sqrt{t^2 - |y - x|^2}$ per $y \in B(x, t)$. La sfera $\partial B\big( (x, 0), t \big)$ in $\mathbb{R}^3$ è formata dai due grafici $y_3 = \pm\gamma(y)$ e di una circonferenza, che ha area $0$. Il gradiente di $\gamma$ è $-\frac{y - x}{\gamma}$, quindi l'elemento d'area del grafico è
$$ \sqrt{1 + |\nabla \gamma|^2} \, dy = \sqrt{1 + \frac{|y - x|^2}{\gamma^2}} \, dy = \frac{t}{\gamma(y)} \, dy . $$
La funzione $\bar w$ assume gli stessi valori su entrambi i grafici. Quindi
$$ t \, M_{\bar w}\big( (x, 0), t \big) = \frac{t}{4\pi t^2} \cdot 2 \int_{B(x, t)} w(y) \, \frac{t}{\gamma(y)} \, dy = \frac{1}{2\pi} \int_{B(x, t)} \frac{w(y)}{\sqrt{t^2 - |y - x|^2}} \, dy . $$ {#eq:pwv-disc-mean}
Con $w = g$ e $w = h$ nell'@eq:pwv-kirchhoff ottieni l'@eq:pwv-poisson. Per l'altra forma applica gli stessi passaggi all'@eq:pwv-kirchhoff-surface. Sulla sfera la funzione $\nabla \bar g(y) \cdot (y - x)$ non contiene $y_3$, poiché $\partial \bar g / \partial y_3 = 0$.
:::

::: figure fig:pwv-descent {fig=n9-pwv-descent width=0.75}
Il disco $B(x, t)$ nel piano e la semisfera superiore sopra di esso. Il piccolo elemento della sfera sopra $dy$ ha area $\frac{t}{\gamma} \, dy$, dove $\gamma = \sqrt{t^2 - |y - x|^2}$ è la sua altezza. Il peso è grande vicino al bordo del disco.
:::

## Principio di Huygens

Le due formule differiscono in un punto. In $\mathbb{R}^3$ l'integrale è su una sfera, mentre in $\mathbb{R}^2$ è su tutto il disco. Il **principio di Huygens** dice che $u(x, t)$ dipende solo dai valori di $g$, $\nabla g$ e $h$ nei punti a distanza esattamente $ct$ da $x$.

::: proposition prop:pwv-huygens (Principio di Huygens e velocità finita) {lean="none: needs Kirchhoff's and Poisson's formulas for the wave equation, which Mathlib does not have"}
Sia $c = 1$ e sia $u$ la soluzione di classe $C^2$ per i dati $g$ di classe $C^3$ e $h$ di classe $C^2$.

1. In $\mathbb{R}^3$ fissa $t > 0$. Se $g$ e $h$ sono $0$ in un aperto che contiene la sfera $\partial B(x, t)$, allora $u(x, t) = 0$. In particolare, se $g$ e $h$ sono $0$ fuori da $B(0, a)$, allora $u(x, t) = 0$ per $t \ge |x| + a$ e per $0 \le t \le |x| - a$.
2. In $\mathbb{R}^2$ sia $g = 0$ e sia $h \ge 0$ uguale a $0$ fuori da $B(0, a)$ ma non identicamente nullo. Sia $I = \int_{\mathbb{R}^2} h \, dy$. Allora per ogni $x$ e ogni $t > |x| + a$
$$ 0 < \frac{I}{2\pi t} \le u(x, t) \le \frac{I}{2\pi \sqrt{t^2 - (|x| + a)^2}} . $$ {#eq:pwv-tail}
Quindi il principio di Huygens vale in $\mathbb{R}^3$ e non vale in $\mathbb{R}^2$.
3. In entrambe le dimensioni fissa $t > 0$. Se $g$ e $h$ sono $0$ in $B(x, t)$, allora $u(x, t) = 0$. Nessun segnale è più veloce di $1$.
:::

::: proof
*Parte 1.* Sulla sfera $g$, $\nabla g$ e $h$ sono $0$, e l'@eq:pwv-kirchhoff-surface dà $u(x, t) = 0$. Per la seconda affermazione sia $y \in \partial B(x, t)$. Se $t > |x| + a$, allora $|y| \ge t - |x| > a$. Se $0 < t < |x| - a$, allora $|y| \ge |x| - t > a$. In entrambi i casi la sfera è contenuta nell'aperto $|y| > a$. Le disuguaglianze seguono per continuità di $u$.

*Parte 2.* Per $t > |x| + a$ il disco $B(x, t)$ contiene $B(0, a)$. Per $|y| < a$ vale $0 \le |y - x| \le |x| + a$, quindi il peso $\frac{1}{\sqrt{t^2 - |y - x|^2}}$ è compreso tra $\frac1t$ e $\frac{1}{\sqrt{t^2 - (|x| + a)^2}}$. Moltiplica per $h \ge 0$ e integra. Inoltre $I > 0$, poiché $h$ è continua, $\ge 0$ e non identicamente nulla. La circonferenza $\partial B(x, t)$ non contiene nessun punto dove $h \ne 0$, ma $u(x, t) \ne 0$.

*Parte 3.* Per continuità $g$, $\nabla g$ e $h$ sono $0$ sulla palla chiusa. Quindi gli integrali nell'@eq:pwv-kirchhoff-surface e nell'@eq:pwv-poisson-disc sono $0$.
:::

::: example ex:pwv-flat-sound (Lo stesso suono nel piano)
Sia $g = 0$ e sia $h = 1$ sul disco unitario e $h = 0$ altrove. Come nell'@ex:pwv-sound, l'@eq:pwv-poisson dà il limite delle soluzioni per funzioni $h_k$ regolari. Alla distanza $5$ non si sente niente fino al tempo $4$. Allora
$$ u(x, t) = \frac{1}{2\pi} \int_{B(0, 1) \cap B(x, t)} \frac{dy}{\sqrt{t^2 - |y - x|^2}} , \qquad |x| = 5 . $$
L'integrazione numerica dà $u = 0.1736$ per $t = 5$, $0.1828$ per $t = 6$, $0.0580$ per $t = 10$ e $0.0258$ per $t = 20$. L'integrale $I$ è $\pi$, quindi per $t$ grande il valore è circa $\frac{1}{2t}$. Non diventa mai più $0$. La @fig:pwv-sound confronta i due suoni.
:::

::: figure fig:pwv-sound {fig=n9-pwv-sound width=0.85}
Le soluzioni alla distanza $5$ dal centro per $g = 0$ e $h = 1$ sulla palla unitaria di $\mathbb{R}^3$ (@ex:pwv-sound) e sul disco unitario di $\mathbb{R}^2$ (@ex:pwv-flat-sound). In $\mathbb{R}^3$ la soluzione è $0$ per $t \le 4$ e per $t \ge 6$.
:::

La coda si può vedere anche così. Il disco in $\mathbb{R}^2$ corrisponde a un cilindro infinito in $\mathbb{R}^3$. Il suono proveniente dalle sue parti lontane arriva più tardi, e c'è sempre una parte il cui suono arriva proprio adesso.

Sulla retta, la formula di d'Alembert contiene l'integrale di $h$ su tutto l'intervallo. Quindi il principio non vale nemmeno per $n = 1$, ma vale per le soluzioni con $h = 0$. Per $n \ge 3$ dispari vale, e per $n$ pari non vale [@evans2010, Sezione 2.4.1]. L'@exr:pwv-five tratta il caso $n = 5$. Per la velocità $c$ sostituisci $t$ con $ct$ e $h$ con $\frac hc$ in tutte le formule, come nell'@eq:pwv-scale.

::: check chk:pwv-poisson
1. Usa l'@eq:pwv-poisson con $g = 0$, $h = 1$, e verifica che $u = t$.
2. I dati in $\mathbb{R}^3$ sono $0$ fuori dalla palla $B(0, 2)$. Per quali tempi può essere $u(x, t) \ne 0$ in un punto con $|x| = 7$?
3. Una grande membrana piana viene colpita una volta vicino al centro. In quel punto la velocità iniziale è $h \ge 0$. Il centro torna in quiete dopo un certo tempo? Che cosa dice la @prop:pwv-huygens?
:::
