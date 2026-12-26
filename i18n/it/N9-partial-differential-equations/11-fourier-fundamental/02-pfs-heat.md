---
title: Il calore
source: content/N9-partial-differential-equations/11-fourier-fundamental/02-pfs-heat.md
source_hash: "2971c3cb"
translator: agent
reviewed_by: ""
---

## Un lampo di calore

Supponi che il corpo $\mathbb{R}^n$ sia freddo, finché al tempo $0$ nel punto $0$ appare un'unità di calore. La temperatura è allora il [[heat-kernel|nucleo del calore]] $K_t(x) = (4\pi t)^{-n/2} e^{-|x|^2/(4t)}$ della @prop:pht-kernel. Nello spazio e nel tempo è un'unica funzione
$$ E(x, t) = K_t(x) \ \text{ per } t > 0 , \qquad E(x, t) = 0 \ \text{ per } t \le 0 . $$ {#eq:pfs-heat}
Poiché $\int K_t \, dx = 1$ per ogni $t > 0$, l'integrale di $E$ su $\mathbb{R}^n \times (-T, T)$ è $T$. Quindi $E$ è localmente integrabile e definisce una distribuzione temperata.

::: proposition prop:pfs-heat (La soluzione fondamentale dell'operatore del calore) {lean="none: Mathlib has no fundamental solution of the heat operator as a distribution"}
1. La funzione $E$ dell'@eq:pfs-heat soddisfa $(\partial_t - \Delta)E = \delta$ su $\mathbb{R}^n \times \mathbb{R}$.
2. Per $f \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$ la funzione
$$ (E * f)(x, t) = \int_{-\infty}^t \int_{\mathbb{R}^n} K_{t-s}(x - y) \, f(y, s) \, dy \, ds $$ {#eq:pfs-heat-source}
è regolare e risolve $u_t = \Delta u + f$.
:::

La parte 2 segue dalla parte 1 e dalla @prop:lcvx-solve. La parte 1 dice che $\langle E, -\varphi_t - \Delta\varphi \rangle = \varphi(0, 0)$ per ogni funzione test $\varphi$. Dopo la trasformata in $x$ è un'integrazione per parti in $t$ per ogni $\xi$ (@exr:pfs-heat-proof). N7 contiene il caso $n = 1$ (@exr:lcvx-heat).

Se $f = 0$ per $t < 0$, allora l'@eq:pfs-heat-source è la formula di Duhamel (@eq:pht-duhamel). La sorgente $f$ è una somma di lampi nei punti $(y, s)$, e ogni lampo ha effetto $E(x - y, t - s)$. Anche una temperatura iniziale $g$ è una sorgente, che agisce solo nell'istante $0$. Per $g$ continua e limitata poni $u = K_t * g$ per $t > 0$ e $u = 0$ per $t \le 0$. Allora un'integrazione per parti su $t > \varepsilon$ con $\varepsilon \to 0$ mostra che $u_t - \Delta u$ è la distribuzione $\varphi \mapsto \int g(x) \varphi(x, 0) \, dx$.

::: example ex:pfs-heat-transform (Il nucleo del calore con una trasformata in tutte le variabili)
Troviamo $E$ per divisione, con le variabili duali $(\xi, \tau)$ di $(x, t)$. Il simbolo di $\partial_t - \Delta$ è $2\pi i \tau + 4\pi^2|\xi|^2$, e il suo unico zero reale è $(0, 0)$. Il reciproco è integrabile intorno a questo punto. Per $|\xi| \le 1$ e $|\tau| \le 1$ vale $|2\pi i\tau + 4\pi^2|\xi|^2| \ge |\tau| + |\xi|^2$ a meno di un fattore costante. L'integrale del reciproco rispetto a $\tau$ è al più una costante moltiplicata per $1 +  \log\frac{1}{|\xi|}$, che è integrabile rispetto a $\xi$. Altrove è limitato. Quindi è la trasformata di una soluzione fondamentale temperata.

Quale? Per $\xi \ne 0$ il reciproco è $\int_0^\infty e^{-4\pi^2 t|\xi|^2} \, e^{-2\pi i t\tau} \, dt$. È la trasformata in $t$ della funzione che vale $e^{-4\pi^2 t|\xi|^2}$ per $t > 0$ e $0$ per $t \le 0$. Per il @thm:ftr-gaussian con il numero $\frac{1}{4\pi t}$ al posto del suo $\delta$, la funzione $K_t$ ha trasformata $e^{-4\pi^2 t|\xi|^2}$ in $x$. Verifica con una funzione di Schwartz e usa il teorema di Fubini, prima per $0 < t < T$ e poi al limite per $T \to \infty$. Quindi la trasformata inversa in entrambe le variabili è $E$.
:::

## Ce n'è una sola?

::: definition def:pfs-forward (Soluzione fondamentale in avanti) {lean="none: Mathlib has distributions but no differential operator P(D) with constant coefficients from a polynomial acting on them"}
Sia $L$ un operatore differenziale a coefficienti costanti su $\mathbb{R}^n \times \mathbb{R}$. Una **soluzione fondamentale in avanti** di $L$ è una distribuzione $E$ con $LE = \delta$ e con supporto nel semispazio $\{ (x, t) : t \ge 0 \}$.
:::

Per l'operatore del calore questo non determina $E$. La funzione di Tychonoff (@thm:pht-tychonoff) risolve $u_t = u_{xx}$, è regolare su $\mathbb{R}^2$, è $0$ per $t \le 0$ e non è identicamente $0$ per $t > 0$. Quindi $E + u$ è un'altra soluzione fondamentale in avanti per $n = 1$, e $E + u(x_1, t)$ ne è una per $n > 1$. Non è temperata: $E$ è l'unica temperata (@exr:pfs-difference). Con l'equazione delle onde va meglio.

::: check chk:pfs-heat
1. Quale $E$ appartiene all'operatore $\partial_t - \kappa\Delta$ con $\kappa > 0$?
2. Trova la soluzione fondamentale di $-\partial_t - \Delta$ con supporto in $t \le 0$.
3. Dove $E$ dell'@eq:pfs-heat non è continua?
:::
