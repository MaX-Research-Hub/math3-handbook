---
title: Soluzioni fondamentali
source: content/N8-fourier-analysis/08-tempered-distributions/08-tdis-fundamental.md
source_hash: "2a533186"
translator: agent
reviewed_by: ""
---

Sia $L = \sum_{|\alpha| \le m} a_\alpha \partial^\alpha$ un operatore differenziale a coefficienti costanti su $\mathbb{R}^n$, e $P(\xi) = \sum_\alpha a_\alpha (2\pi i \xi)^\alpha$. In N7 una soluzione fondamentale di $L$ (@def:lcvx-fundamental) è una distribuzione $E$ tale che $LE = \delta$, e allora $u = E * f$ risolve $Lu = f$ per ogni $f \in C_c^\infty(\mathbb{R}^n)$. Se $E$ è temperata, la @prop:tdis-rules e $\hat \delta = 1$ trasformano l'equazione in
$$ P(\xi) \, \hat E = 1 . $$ {#eq:tdis-division}
Bisogna quindi dividere per un polinomio. Se $1/P$ è localmente integrabile e $(1 + |\xi|^2)^{-m} / P$ è integrabile per qualche $m$, allora $1/P$ è una distribuzione temperata e $\hat E = 1/P$ è una soluzione. Se $1/P$ non è integrabile vicino a uno zero di $P$, serve più lavoro.

## L'operatore $1 - \Delta$

Per $L = 1 - \Delta$ vale $P(\xi) = 1 + 4\pi^2 |\xi|^2 \ge 1$, quindi la divisione non crea problemi. Nel Capitolo 5 abbiamo risolto $u - u'' = f$ sulla retta con il nucleo $\frac12 e^{-|x|}$ e abbiamo annunciato il nucleo per $\mathbb{R}^3$.

::: proposition prop:tdis-helmholtz (Il nucleo di $1 - \Delta$ nello spazio) {lean="none: Mathlib has no kernel of the operator 1 minus the Laplacian"}
1. Sia $a > 0$. La funzione $E_a(x) = \frac{e^{-a|x|}}{4\pi |x|}$ su $\mathbb{R}^3$ è integrabile, con $\hat E_a(\xi) = \frac{1}{a^2 + 4\pi^2 |\xi|^2}$. È l'unica $E \in \mathcal{S}'(\mathbb{R}^3)$ con $a^2 E - \Delta E = \delta$.
2. Sia $f \in \mathcal{S}(\mathbb{R}^3)$. L'unica $u \in \mathcal{S}'(\mathbb{R}^3)$ con $u - \Delta u = f$ è la funzione
$$ u(x) = \int_{\mathbb{R}^3} \frac{e^{-|x - y|}}{4\pi |x - y|} \, f(y) \, dy , $$ {#eq:tdis-helmholtz}
e $u \in \mathcal{S}(\mathbb{R}^3)$.
:::

::: proof
Parte 1. In coordinate polari $\int E_a = \int_0^\infty r e^{-ar} \, dr = a^{-2}$, e questo dà l'affermazione per $\xi = 0$. Sia $\rho = |\xi| > 0$. Con l'asse polare lungo $\xi$, l'integrale di $e^{-2\pi i x \cdot \xi}$ sulla sfera $|x| = r$ vale
$$ 2\pi r^2 \int_0^\pi e^{-2\pi i r \rho \cos \theta} \sin \theta \, d\theta = 4\pi r^2 \, \frac{\sin 2\pi r \rho}{2\pi r \rho} . $$
Quindi $\hat E_a(\xi) = \frac{1}{2\pi\rho} \int_0^\infty e^{-ar} \sin(2\pi \rho r) \, dr = \frac{1}{2\pi \rho} \cdot \frac{2\pi \rho}{a^2 + 4\pi^2 \rho^2}$. Così $(a^2 + 4\pi^2 |\xi|^2) \hat E_a = 1$, che dopo la trasformata inversa diventa $a^2 E_a - \Delta E_a = \delta$. La funzione $(a^2 + 4\pi^2|\xi|^2)^{-1}$ ha crescita temperata. Quindi ogni soluzione $E$ soddisfa $\hat E = (a^2 + 4\pi^2|\xi|^2)^{-1}$, e per il @thm:tdis-isomorphism $E = E_a$.

Parte 2. Allo stesso modo, $u - \Delta u = f$ vale esattamente quando $\hat u = (1 + 4\pi^2 |\xi|^2)^{-1} \hat f$. Questa funzione appartiene a $\mathcal{S}(\mathbb{R}^3)$, e quindi anche $u$. Per il teorema di convoluzione (@thm:ftr-convolution) è la trasformata di $E_1 * f$.
:::

Per $|x| = 1$ il nucleo $E_1$ vale $0.0293$. Il fattore $e^{-|x|}$ lo fa decrescere molto più in fretta di $\frac{1}{4\pi|x|}$, che lì vale $0.0796$ (@fig:tdis-helmholtz).

::: figure fig:tdis-helmholtz {fig=n8-tdis-helmholtz width=0.85}
I nuclei $\frac{e^{-r}}{4\pi r}$ di $1 - \Delta$ (linea continua) e $\frac{1}{4\pi r}$ di $-\Delta$ (linea tratteggiata) su $\mathbb{R}^3$, in funzione di $r = |x|$. I due nuclei hanno la stessa singolarità in $0$. Per $r = 1$ valgono $0.0293$ e $0.0796$.
:::

## Il laplaciano

Ora fai tendere $a \to 0$. Su $\mathbb{R}^3$ le funzioni $\frac{1}{4\pi|x|}$ e $\frac{1}{4\pi^2|\xi|^2}$ sono localmente integrabili, poiché $r^{-1}$ e $r^{-2}$ sono integrabili vicino a $0$ rispetto a $r^2 \, dr$. Queste funzioni maggiorano $E_a$ e $\hat E_a$. Per la convergenza dominata $E_a \to \frac{1}{4\pi|x|}$ e $\hat E_a \to \frac{1}{4\pi^2|\xi|^2}$ in $\mathcal{S}'(\mathbb{R}^3)$. La trasformata è continua debole\* (@thm:tdis-isomorphism), quindi
$$ \widehat{\frac{1}{4\pi |x|}} = \frac{1}{4\pi^2 |\xi|^2} , \qquad -\Delta \, \frac{1}{4\pi|x|} = \delta \quad \text{su }  \mathbb{R}^3 . $$ {#eq:tdis-newton}
Questa è la soluzione fondamentale che N7 trova con il teorema di Gauss (@thm:lcvx-fundamental-laplace). N7 la scrive per $\Delta$, come $\Delta \big( -\frac{1}{4\pi|x|} \big) = \delta$.

Il metodo incontra due ostacoli. Su $\mathbb{R}^2$ e su $\mathbb{R}$ la funzione $\frac{1}{4\pi^2|\xi|^2}$ non è integrabile vicino a $0$, quindi non è una distribuzione per l'@eq:tdis-function. Le soluzioni fondamentali esistono, $-\frac{1}{2\pi} \log |x|$ e $-\frac12 |x|$ per $-\Delta$, ma non si ottengono con la divisione. Inoltre $4\pi^2|\xi|^2$ si annulla in $0$, quindi la soluzione su $\mathbb{R}^3$ non è unica. L'@exr:tdis-liouville mostra che due soluzioni temperate differiscono per un polinomio.

## Che cos'è una distribuzione temperata

Tutti i nostri esempi si ottengono derivando funzioni. La delta su $\mathbb{R}$ è la derivata seconda di $\max(x, 0)$, e $\operatorname{pv} \frac1x$ è la derivata seconda della funzione continua $x \log|x| - x$. In generale va sempre così.

::: theorem thm:tdis-structure (Struttura delle distribuzioni temperate) {lean="none: Mathlib has no structure theorem for tempered distributions"}
Una distribuzione $T$ su $\mathbb{R}^n$ è temperata se e solo se $T = \partial^\alpha g$ per un multi-indice $\alpha$ e per una funzione continua $g$ su $\mathbb{R}^n$ con $|g(x)| \le C(1 + |x|^2)^m$ per opportuni $C$ e $m$.
:::

Un verso è la @prop:tdis-examples insieme alla @prop:tdis-operations. L'altro è un teorema di Schwartz, dimostrato in [@schwartz1950, Capitolo VII]; l'@exr:tdis-schwartz-structure guida a una dimostrazione sulla retta.

::: check chk:tdis-fundamental
1. Usa la @prop:tdis-helmholtz per calcolare $\int_{\mathbb{R}^3} \frac{e^{-|x|}}{4\pi|x|} \, dx$ senza integrare.
2. La funzione $\frac{1}{|\xi|^2}$ è localmente integrabile su $\mathbb{R}^4$?
3. Sia $a > 0$. Perché l'@eq:tdis-division per $-u'' - a^2 u = \delta$ su $\mathbb{R}$ non dà $\hat u$ come funzione?
:::
