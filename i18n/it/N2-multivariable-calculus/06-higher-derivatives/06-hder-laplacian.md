---
title: Il laplaciano e le funzioni armoniche
source: content/N2-multivariable-calculus/06-higher-derivatives/06-hder-laplacian.md
source_hash: "10cad31b"
translator: agent
reviewed_by: ""
---

Una combinazione di derivate parziali seconde compare in tutta la fisica: la somma delle derivate seconde nelle direzioni degli assi.

::: definition def:laplacian (Il laplaciano)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto e sia $f \colon U \to \mathbb{R}$ di classe $C^2$. Il **laplaciano** di $f$ è la funzione
$$ \Delta f = \frac{\partial^2 f}{\partial x_1^2} + \dots + \frac{\partial^2 f}{\partial x_n^2} = \operatorname{tr} H_f . $$
:::

::: lean def:laplacian
:::

::: definition def:harmonic (Funzioni armoniche)
Una funzione $u$ di classe $C^2$ su un insieme aperto $U \subseteq \mathbb{R}^n$ è **armonica** su $U$ quando $\Delta u = 0$ su $U$.
:::

::: lean def:harmonic
:::

L'equazione $\Delta u = 0$ è l'equazione di Laplace. Essa descrive la temperatura in un corpo che ha raggiunto l'equilibrio, il potenziale del campo elettrico in una regione priva di cariche e il potenziale di gravità all'esterno delle masse che lo producono.

::: example ex:hder-harmonic-examples (Funzioni armoniche)
1. Ogni funzione affine $a + \mathbf{b} \cdot \mathbf{x}$ è armonica, poiché tutte le sue derivate seconde sono nulle.
2. Le funzioni $x^2 - y^2$ e $xy$ sono armoniche su $\mathbb{R}^2$: per la prima, $2 + (-2) = 0$. La funzione $x^2 + y^2$ non lo è, poiché il suo laplaciano vale 4.
3. La funzione $e^x \cos y$ è armonica su $\mathbb{R}^2$, poiché $u_{xx} = e^x \cos y$ e $u_{yy} = -e^x \cos y$.
4. In $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ sia $u = 1/r$ con $r = \lVert \mathbf{x} \rVert$. Da $\partial_i r = x_i / r$ si ottiene $\partial_i u = -x_i / r^3$ e $\partial_i \partial_i u = -1/r^3 + 3x_i^2 / r^5$. La somma su $i = 1, 2, 3$ è $-3/r^3 + 3r^2/r^5 = 0$. Questo è il potenziale di una carica puntiforme, o di una massa puntiforme.
:::

Nel piano il laplaciano ha una forma in coordinate polari. L'@exr:chain-polar-laplacian la ricava con la regola della catena: se $v(r, \theta) = u(r\cos\theta, r\sin\theta)$, allora
$$ \Delta u = v_{rr} + \frac{1}{r} v_r + \frac{1}{r^2} v_{\theta\theta} . $$ {#eq:hder-polar-laplacian}
Per $v = r^m \cos m\theta$ con un intero $m \ge 1$ il secondo membro è $\big( m(m - 1) + m - m^2 \big) r^{m-2} \cos m\theta = 0$. Quindi $r^m \cos m\theta$ e, nello stesso modo, $r^m \sin m\theta$ sono armoniche. Per $m = 2$ sono $x^2 - y^2$ e $2xy$.

## La media dei vicini

Che cosa ci dice $\Delta u = 0$ sui valori di $u$? Prendiamo un punto $\mathbf{a}$ del piano e un passo piccolo $h > 0$, e confrontiamo $u(\mathbf{a})$ con la media dei suoi quattro vicini $\mathbf{a} \pm h\mathbf{e}_1$ e $\mathbf{a} \pm h\mathbf{e}_2$ su una griglia, come nella @fig:hder-laplacian-stencil.

::: figure fig:hder-laplacian-stencil {fig=n2-laplacian-stencil width=0.5}
Lo schema a cinque punti su una griglia di passo $h$. Il valore al centro prende il peso $-4$ e ciascuno dei quattro vicini il peso $1$; la somma pesata divisa per $h^2$ approssima il laplaciano al centro. Per una funzione armonica il valore al centro è vicino alla media dei quattro vicini.
:::

::: proposition prop:hder-five-point (La formula a cinque punti) {lean="none: the proof needs Taylor's formula of order three along each axis, and it is long"}
Sia $u$ di classe $C^4$ su un insieme aperto $U \subseteq \mathbb{R}^2$ che contiene il quadrato di centro $\mathbf{a}$ e lato $h$. Sia $M$ una limitazione superiore di $|u_{xxxx}|$ e $|u_{yyyy}|$ su questo quadrato. Allora
$$ \Big| \frac{u(\mathbf{a} + h\mathbf{e}_1) + u(\mathbf{a} - h\mathbf{e}_1) + u(\mathbf{a} + h\mathbf{e}_2) + u(\mathbf{a} - h\mathbf{e}_2) - 4u(\mathbf{a})}{h^2} - \Delta u(\mathbf{a}) \Big| \le \frac{M h^2}{6} . $$
:::

::: proof
Sia $g(t) = u(\mathbf{a} + t\mathbf{e}_1)$. Per il @thm:taylor-lagrange con $n = 3$ esistono $\xi_1 \in (0, h)$ e $\xi_2 \in (-h, 0)$ tali che
$$ g(\pm h) = g(0) \pm g'(0) h + \tfrac12 g''(0) h^2 \pm \tfrac16 g'''(0) h^3 + \tfrac1{24} g''''(\xi_{1,2}) h^4 . $$
Nella somma $g(h) + g(-h)$ i termini di ordine dispari si cancellano, quindi
$$ g(h) + g(-h) - 2g(0) = h^2 g''(0) + \tfrac{1}{24} \big( g''''(\xi_1) + g''''(\xi_2) \big) h^4 . $$
Qui $g''(0) = u_{xx}(\mathbf{a})$ e $|g''''| \le M$, per cui dopo la divisione per $h^2$ l'errore è al più $M h^2 / 12$. Lo stesso vale nella direzione $\mathbf{e}_2$ con $u_{yy}$. Sommiamo le due stime.
:::

Quindi per una funzione armonica il valore al centro differisce dalla media dei quattro vicini di al più $M h^4 / 24$. Le funzioni armoniche sono quelle funzioni che, in ogni punto e a ogni scala piccola, sono vicine alla media dei loro vicini. Questa è la ragione del loro ruolo di stati di equilibrio: una temperatura che differisse dalla media intorno a sé farebbe scorrere del calore.

::: example ex:hder-stencil-numbers (La formula in numeri)
Sia $u = e^x \cos y$, che è armonica, e sia $\mathbf{a} = \mathbf{0}$. Per $h = 0.1$ il quoziente della @prop:hder-five-point è $0.0016667$, mentre per $h = 0.05$ è $0.00041667$. Dimezzando $h$ l'errore si divide per 4, come prevede la stima $M h^2 / 6$. Infatti $e^h + e^{-h} - 2 = h^2 + h^4/12 + \dots$ e $2\cos h - 2 = -h^2 + h^4/12 - \dots$, per cui il quoziente è $h^2/6$ a meno di termini dell'ordine di $h^4$.
:::

## Nessun massimo interno

Una funzione che è la media dei suoi vicini non può essere maggiore di tutti essi. Nella forma seguente il ragionamento è esatto.

::: proposition prop:hder-no-interior-max (Nessun massimo interno)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto e sia $u$ di classe $C^2$ su $U$ con $\Delta u > 0$ su $U$. Allora $u$ non ha massimi locali in $U$.
:::

::: proof
Supponiamo che $u$ abbia un massimo locale in $\mathbf{a} \in U$. Per ogni $i$, la funzione $g(t) = u(\mathbf{a} + t\mathbf{e}_i)$ di una variabile ha un massimo locale in $t = 0$, quindi $g'(0) = 0$ (@thm:fermat-extremum). Se $g''(0) > 0$, allora $g$ ha un minimo locale stretto in $0$ per il @thm:second-derivative-test, quindi $g(t) > g(0)$ per ogni $t \ne 0$ sufficientemente piccolo, il che contraddice l'ipotesi di massimo. Perciò $g''(0) = \partial_i \partial_i u(\mathbf{a}) \le 0$ per ogni $i$, e la somma dà $\Delta u(\mathbf{a}) \le 0$, in contraddizione con l'ipotesi.
:::

::: lean prop:hder-no-interior-max
:::

Una funzione armonica ha $\Delta u = 0$, non $\Delta u > 0$, quindi la proposizione non le si applica direttamente. Ma $u + \varepsilon \lVert \mathbf{x} \rVert^2$ ha laplaciano $2n\varepsilon > 0$, e con questo trucco l'@exr:hder-maximum-principle dimostra che una funzione armonica su un aperto limitato assume il suo massimo sul bordo. La @fig:hder-harmonic mostra un esempio.

::: figure fig:hder-harmonic {fig=n2-harmonic width=0.6}
Il grafico della funzione armonica $u = e^x \cos y$ sul disco di raggio $1.5$. La curva di bordo del grafico è disegnata a colori. Il valore massimo sul disco chiuso è $e^{1.5} \approx 4.48$, nel punto di bordo $(1.5, 0)$, e anche il valore minimo è sul bordo; nessun punto interno è più alto o più basso di tutti i suoi vicini.
:::

::: check chk:hder-laplacian
1. Quali tra $x^3 - 3xy^2$, $x^3 + y^3$ ed $e^y \sin x$ sono armoniche su $\mathbb{R}^2$?
2. Usa l'@eq:hder-polar-laplacian per trovare tutte le funzioni armoniche su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ che dipendono solo da $r$.
:::
