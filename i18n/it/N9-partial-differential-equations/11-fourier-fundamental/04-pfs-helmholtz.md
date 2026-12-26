---
title: Le equazioni di Laplace e di Helmholtz
source: content/N9-partial-differential-equations/11-fourier-fundamental/04-pfs-helmholtz.md
source_hash: "e67932b8"
translator: agent
reviewed_by: ""
---

## Il calore che scorre per sempre

Una sorgente che dà un'unità di calore a ogni unità di tempo porta a una temperatura stazionaria, se il calore può uscire. Somma gli effetti $K_{t-s}$ di tutti i lampi del passato.

::: proposition prop:pfs-laplace (Il laplaciano in tre o più dimensioni) {lean="none: Mathlib has no fundamental solution of the Laplacian as a distribution and no time integral of the heat kernel"}
Sia $n \ge 3$.

1. Per $x \ne 0$ l'integrale del nucleo del calore sul tempo è la funzione $\Phi$ della @def:pgn-phi:
$$ \int_0^\infty K_t(x) \, dt = \frac{\Gamma(\frac n2 - 1)}{4\pi^{n/2}} \, |x|^{2-n} = \frac{1}{n(n - 2)\omega_n} \, |x|^{2-n} = \Phi(x) . $$ {#eq:pfs-laplace}
2. Su $\mathbb{R}^n$ vale $-\Delta\Phi = \delta$ nel senso delle distribuzioni.
:::

Per la parte 1 poni $s = \frac{|x|^2}{4t}$. Allora $dt = -\frac{|x|^2}{4s^2} \, ds$, e $\int_0^\infty K_t(x) \, dt = \frac{|x|^{2-n}}{4\pi^{n/2}} \int_0^\infty s^{n/2 - 2} e^{-s} \, ds$. L'ultimo integrale è $\Gamma(\frac n2 - 1)$, e converge in $s = 0$ se e solo se $n > 2$. La seconda forma della costante segue da $n\omega_n = 2\pi^{n/2}/\Gamma(\frac n2)$ e $\Gamma(\frac n2) = (\frac n2 - 1)\Gamma(\frac n2 - 1)$. Per la parte 2, osserva che $-\Delta K_t = -\partial_t K_t$. Quindi l'integrale in $t$ è il valore in $t = 0$, cioè $\delta$, meno il valore in $\infty$, cioè $0$. L'@exr:pfs-laplace-proof rende esatto questo ragionamento. La parte 1 per $n = 3$ è l'@eq:fpde-heat-newton, e la parte 2 è nel @thm:pgn-newtonian. La @fig:pfs-laplace mostra come si riempie il potenziale.

::: figure fig:pfs-laplace {fig=n9-pfs-laplace width=0.8}
Gli integrali $\int_0^T K_t(x) \, dt$ in $\mathbb{R}^3$ in funzione di $r = |x|$ per $T = \frac1{16}, \frac14, 1, 4$, e il loro limite $\Phi = \frac{1}{4\pi r}$ (linea spessa). Ogni numero $T$ sta sotto la propria curva. Per $r = 1$ il limite è $\frac{1}{4\pi} = 0.0796$. Lì l'integrale fino a $T = 4$ arriva a $0.0576$, perché il calore esce lentamente.
:::

In $\mathbb{R}^2$ il nucleo decresce solo come $\frac{1}{4\pi t}$, e l'integrale diverge. Le differenze convergono: per $x \ne 0$ e un versore $e$ ottieni $\int_0^\infty \big( K_t(x) - K_t(e) \big) \, dt = -\frac{1}{2\pi} \log|x| = \Phi(x)$.

## Vibrazioni di una sola frequenza

Un altoparlante emette un solo tono. Cerca soluzioni $U(x, t) = u(x) e^{-ikt}$ dell'equazione delle onde in $\mathbb{R}^3$, con $k > 0$. Allora $U_{tt} = -k^2 U$, quindi $-\Delta u - k^2 u = 0$ dove non c'è sorgente.

::: definition def:pfs-helmholtz (Equazione di Helmholtz e condizione di radiazione)
Sia $k > 0$. L'equazione
$$ -\Delta u - k^2 u = f $$ {#eq:pfs-helmholtz}
su un aperto di $\mathbb{R}^3$ è l'**equazione di Helmholtz** con numero d'onda $k$. Sia $u$ di classe $C^1$ fuori da una palla e sia $r = |x|$. La **condizione di radiazione di Sommerfeld** è
$$ r \Big( \frac{\partial u}{\partial r}(x) - ik \, u(x) \Big) \to 0 \qquad \text{per } r \to \infty , \text{ uniformemente nella direzione } \frac{x}{r} . $$ {#eq:pfs-sommerfeld}
:::

::: lean def:pfs-helmholtz
:::

Il simbolo $4\pi^2|\xi|^2 - k^2$ si annulla su una sfera. Con il segno opposto, $-\Delta u + a^2 u = \delta$ con $a > 0$, non c'era nessuno zero, e N8 ha trovato l'unica soluzione temperata $\frac{e^{-a|x|}}{4\pi|x|}$ (@prop:tdis-helmholtz). Se poni $a = \mp ik$, ottieni due candidate:
$$ E_k(x) = \frac{e^{ik|x|}}{4\pi|x|} , \qquad \overline{E_k}(x) = \frac{e^{-ik|x|}}{4\pi|x|} . $$ {#eq:pfs-outgoing}
Con il fattore $e^{-ikt}$ la prima diventa $\frac{e^{ik(|x| - t)}}{4\pi|x|}$. Le sue creste si allontanano da $0$ con velocità $1$ (@fig:pfs-helmholtz). La seconda dà $e^{-ik(|x| + t)}$, le cui creste si muovono verso il centro. Un altoparlante manda onde verso l'esterno. Per $E_k$ vale $\partial_r E_k - ikE_k = -\frac1r E_k$, di ordine $\frac{1}{r^2}$. Per $\overline{E_k}$ la stessa espressione è circa $-2ik\overline{E_k}$, di ordine $\frac1r$. La condizione dell'@eq:pfs-sommerfeld accetta la prima e scarta la seconda.

::: figure fig:pfs-helmholtz {fig=n9-pfs-helmholtz width=0.95}
L'onda uscente per $k = 2\pi$, così che la lunghezza d'onda è $1$. (a) I valori $r \operatorname{Re} \big( E_k e^{-ikt} \big) = \frac{1}{4\pi} \cos k(r - t)$ nei tempi $0$, $\frac18$ e $\frac14$: le creste si allontanano. (b) I valori $r|\partial_r u - iku|$ per $u = E_k$ e per $u = \overline{E_k}$. Il primo è $\frac{1}{4\pi r}$ e tende a $0$. Il secondo tende a $\frac{2k}{4\pi} = 1$.
:::

::: proposition prop:pfs-helmholtz (La soluzione uscente) {lean="none: Mathlib has no fundamental solution of the Helmholtz operator and no Green identity on balls for the radiation condition"}
Sia $k > 0$.

1. $-\Delta E_k - k^2 E_k = \delta$ su $\mathbb{R}^3$.
2. Sia $f \in C_c^\infty(\mathbb{R}^3)$. Allora $u = E_k * f$ risolve l'equazione di Helmholtz (@eq:pfs-helmholtz) su $\mathbb{R}^3$ e soddisfa la condizione di Sommerfeld (@eq:pfs-sommerfeld).
3. Questa $u$ è l'unica funzione di classe $C^2$ su $\mathbb{R}^3$ che risolve l'@eq:pfs-helmholtz e soddisfa l'@eq:pfs-sommerfeld. Basta supporre che $\int_{|x| = R} |\partial_r u - iku|^2 \, dS \to 0$ per $R \to \infty$.
:::

::: proof
*Parte 1.* Usiamo il nucleo delle onde. Sia $\varphi \in C_c^\infty(\mathbb{R}^3)$ nulla per $|x| \ge R$, e sia $\chi \in C_c^\infty(\mathbb{R})$ uguale a $1$ su $[-1, R + 1]$. Applica $\Box W = \delta$ alla funzione test $\varphi(x) e^{ikt} \chi(t)$. Sul supporto di $W$ vale $|x| = t$. Dove inoltre $\varphi(x) \ne 0$ il tempo appartiene a $[0, R]$, e lì $\chi = 1$. Quindi
$$ \varphi(0) = \int_0^\infty \frac{1}{4\pi t} \int_{|x| = t} \big( -k^2\varphi - \Delta\varphi \big) e^{ikt} \, dS \, dt = \int_{\mathbb{R}^3} \frac{e^{ik|x|}}{4\pi|x|} \big( -\Delta\varphi - k^2\varphi \big) \, dx . $$

*Parte 2.* L'equazione è la @prop:lcvx-solve. Sia $f = 0$ fuori da $B(0, \rho)$, e siano $|x| \ge 2\rho$, $|y| \le \rho$ e $z = x - y$. Con i versori $x' = \frac{x}{|x|}$ e $z' = \frac{z}{|z|}$ ottieni
$$ (\partial_r - ik) E_k(x - y) = E_k(z) \Big( ik \, (x' \cdot z' - 1) - \frac{x' \cdot z'}{|z|} \Big) . $$
Qui $|z| \ge \frac{|x|}{2}$. Inoltre $|x' - z'| \le \frac{2|y|}{|x|}$ e $1 - x' \cdot z' = \frac12|x' - z'|^2 \le \frac{2\rho^2}{|x|^2}$. Quindi l'espressione è al più $\frac{C}{|x|^2}$, con $C$ dipendente solo da $k$ e $\rho$. Moltiplica per $f(y)$ e integra: la derivata passa sotto il segno di integrale.

*Parte 3.* Sia $w$ la differenza di due soluzioni, quindi $\Delta w = -k^2 w$ su $\mathbb{R}^3$. Per l'@eq:pfs-sommerfeld o per l'ipotesi più debole $J(R) = \int_{|x| = R} |\partial_r w - ikw|^2 \, dS \to 0$.

Il teorema della divergenza per il campo $\bar w \nabla w$ su $B(0, R)$ dà
$$ \int_{|x| = R} \bar w \, \partial_r w \, dS = \int_{B(0, R)} \big( |\nabla w|^2 - k^2|w|^2 \big) \, dx . $$
Questo numero è reale. Poiché $|a - ikb|^2 = |a|^2 + k^2|b|^2 - 2k \operatorname{Im}(a\bar b)$, trovi $J(R) = \int_{|x| = R} (|\partial_r w|^2 + k^2|w|^2) \, dS$. Quindi $I(R) = \int_{|x| = R} |w|^2 \, dS$ è al più $J(R)/k^2$, e tende a $0$.

Fissa $x_0$, e sia $M(r)$ la media di $w$ sulla sfera $\partial B(x_0, r)$, con $M(0) = w(x_0)$. Per il @lem:plp-mean-derivative $4\pi r^2 M'(r) = \int_{B(x_0, r)} \Delta w \, dx = -k^2 \int_0^r 4\pi s^2 M(s) \, ds$. Quindi $(r^2 M')' = -k^2 r^2 M$, cioè $(rM)'' = -k^2 (rM)$ per $r > 0$. Per $r \to 0$ vale $rM \to 0$ e $(rM)' \to w(x_0)$. Quindi $rM(r) = w(x_0) \frac{\sin kr}{k}$. Per la disuguaglianza di Cauchy-Schwarz $4\pi r^2|M(r)|^2 \le \int_{\partial B(x_0, r)} |w|^2 \, dS$. Integra su $R \le r \le R + \frac\pi k$, dove $\int \sin^2 kr \, dr = \frac{\pi}{2k}$:
$$ \frac{4\pi}{k^2} \cdot \frac{\pi}{2k} \, |w(x_0)|^2 \le \int_{R \le |x - x_0| \le R + \pi/k} |w|^2 \, dx \le \int_{R - |x_0|}^{R + \pi/k + |x_0|} I(r) \, dr . $$
L'ultimo intervallo ha lunghezza fissa e $I(r) \to 0$. Fai tendere $R \to \infty$: ottieni $w(x_0) = 0$.
:::

La grandezza all'infinito non decide. La funzione $\frac{\sin k|x|}{|x|}$ risolve l'equazione senza sorgente e tende a $0$. È la somma di un'onda entrante e di un'onda uscente.

::: check chk:pfs-helmholtz
1. Quale errore c'è nella frase: «Per l'@eq:pfs-laplace, $\Delta\Phi = \delta$»?
2. Quale equazione risolve $\frac{\cos k|x|}{4\pi|x|}$ su $\mathbb{R}^3$? È uscente?
3. Dove si rompe la parte 3 per $-\Delta u = 0$, cioè $k = 0$? Quali $u$ soddisfano la condizione in questo caso?
:::
