---
title: Onde su un insieme limitato
source: content/N9-partial-differential-equations/08-energy-methods/04-pne-waves.md
source_hash: "a6297d79"
translator: agent
reviewed_by: ""
---

Un tamburo con bordo fisso viene colpito. Lo stesso colpo può produrre due moti diversi? L'energia cinetica di una membrana è $\frac12 \int u_t^2 \, dx$, quando la massa per unità di area è $1$. L'energia elastica è il lavoro contro la tensione, $\frac12 c^2 \int |\nabla u|^2 \, dx$.

::: definition def:pne-wave-energy (Energia di un'onda)
Sia $u$ una soluzione di $u_{tt} = c^2 \Delta u$ su $U$. L'**energia di un'onda** $u$ al tempo $t$ è
$$ E(t) = \frac12 \int_U \big( u_t^2 + c^2 |\nabla u|^2 \big) \, dx . $$ {#eq:pne-energy}
La prima parte è l'*energia cinetica* e la seconda è l'*energia potenziale*.
:::

::: lean def:pne-wave-energy
:::

Poni $c = 1$, poiché $v(x, s) = u(x, \frac sc)$ ha velocità $1$ (@eq:pwv-scale). Sia $T > 0$. Il problema è
$$ u_{tt} - \Delta u = f \ \text{ in } U \times (0, T] , \qquad u = b \ \text{ su } \partial U \times [0, T] , \qquad u = g , \ u_t = h \ \text{ in } t = 0 . $$ {#eq:pne-wave-problem}

::: theorem thm:pne-wave-uniqueness (Onde su un insieme limitato) {lean="none: needs the divergence theorem on a bounded domain for the energy identity, which Mathlib does not have"}
Sia $U$ limitato con bordo regolare, e sia $u$ di classe $C^2$ su $\bar U \times [0, T]$.

1. Sia $u_{tt} = \Delta u$. Se $u_t = 0$ su $\partial U \times [0, T]$, oppure lì $\partial_\nu u = 0$, allora $E$ è costante.
2. Esiste al più una funzione $u$ di questa classe che risolve l'@eq:pne-wave-problem. Lo stesso vale con la condizione $\partial_\nu u = b$ al posto di $u = b$.
3. Sia $u$ soluzione dell'@eq:pne-wave-problem con $b = 0$. Allora per $0 \le t \le T$
$$ \sqrt{2 E(t)} \le \sqrt{2 E(0)} + \int_0^t \lVert f(\cdot, s) \rVert \, ds \qquad \text{e} \qquad \lVert u(\cdot, t) \rVert \le \lVert g \rVert + \int_0^t \sqrt{2 E(s)} \, ds . $$ {#eq:pne-wave-bound}
:::

::: proof
Piano: calcolare $E'$ una volta con il termine sorgente, e ricavare le tre parti.

Per l'@eq:pne-by-ut, con $\Delta u = u_{tt} - f$,
$$ E'(t) = \int_U u_t \, u_{tt} \, dx - \int_U u_t \, \Delta u \, dx + \int_{\partial U} u_t \, \partial_\nu u \, dS = \int_U u_t f \, dx + \int_{\partial U} u_t \, \partial_\nu u \, dS . $$ {#eq:pne-energy-rate}

*Parte 1.* Qui $f = 0$, e un fattore dell'integrale di bordo è $0$. Quindi $E' = 0$.

*Parte 2.* La differenza $w$ di due soluzioni soddisfa $w_{tt} = \Delta w$ e $w = w_t = 0$ per $t = 0$. Nel primo caso $w = 0$ su $\partial U$ per ogni $t$, quindi lì $w_t = 0$. Nel secondo caso $\partial_\nu w = 0$. Per la parte 1 l'energia di $w$ è costante, ed è $0$ per $t = 0$. Quindi $w_t = 0$ in $U \times [0, T]$, e $w(x, t) = w(x, 0) = 0$.

*Parte 3.* Per $b = 0$ vale $u_t = 0$ su $\partial U$, quindi $E' = \int_U u_t f \, dx \le \sqrt{2E} \, \lVert f \rVert$. Sia $\varepsilon > 0$. La funzione $\sqrt{2E + \varepsilon}$ è derivabile, anche dove $E = 0$, e la sua derivata è $E' (2E + \varepsilon)^{-1/2} \le \lVert f \rVert$. Integra e fai tendere $\varepsilon \to 0$. Per la seconda disuguaglianza tratta $\sqrt{\lVert u \rVert^2 + \varepsilon}$ allo stesso modo, con $\frac{d}{dt} \lVert u \rVert^2 = 2 \int_U u \, u_t \, dx \le 2 \lVert u \rVert \sqrt{2E}$.
:::

La parte 3 riguarda la dipendenza dai dati: piccole variazioni in media di $g$, $\nabla g$, $h$ e $f$ producono piccole variazioni in media di $u$, $\nabla u$ e $u_t$. L'esistenza è un problema diverso. Una soluzione di questa classe richiede condizioni dove $\partial U$ incontra $t = 0$, per esempio $g = b$ e $h = b_t$ su $\partial U$ (confronta la @prop:pwv-reflection). Per $b = f = 0$ il Capitolo 7 costruisce soluzioni con autofunzioni.

L'@eq:pne-energy-rate è un bilancio. Il termine sorgente compie il lavoro $\int u_t f$, e il bordo compie il lavoro $\int u_t \, \partial_\nu u$. Chi agita un estremo di una corda muove quell'estremo ($u_t \ne 0$) e tira ($\partial_\nu u \ne 0$), e così l'energia entra. Un estremo fisso tira ma non si muove, quindi non compie lavoro. Su tutto $\mathbb{R}^n$ la @prop:fpde-wave-energy dimostra con la trasformata di Fourier che l'energia è costante, per soluzioni più generali.

Se $u(x, t)$ è una soluzione, lo è anche $u(x, T - t)$. Quindi lo stato $(u, u_t)$ a un certo istante determina il passato e anche il futuro. Per il calore la domanda sul passato è molto più difficile (@sec:pne-backward).

::: check chk:pne-waves
1. Una corda su $(0, \pi)$ con estremi fissi ha $g = 2 \sin x$, $h = \sin 3x$ e $c = 1$. Calcola la sua energia.
2. A un estremo con una molla, $\partial_\nu u = -\kappa u$ con $\kappa > 0$. Quale quantità è ora costante?
3. Un'onda su $U$ con $u = 0$ su $\partial U$ e $f = 0$ può fermarsi in un tempo finito?
:::
