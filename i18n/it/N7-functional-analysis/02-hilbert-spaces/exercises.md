---
title: Esercizi
source: content/N7-functional-analysis/02-hilbert-spaces/exercises.md
source_hash: "5ef48e71"
translator: agent
reviewed_by: ""
---

::: exercise exr:hilb-dist-x2 {level=1}
In $L^2[0, 1]$:

1. Trova la proiezione di $x^2$ sulle costanti, e la distanza da $x^2$ alle costanti.
2. Trova la proiezione di $x^2$ sulle rette $a + b x$ con le equazioni normali della @sec:hilb-projection, e la distanza da $x^2$ alle rette.
:::

::: exercise exr:hilb-exp-line {level=1}
In $L^2[0, 1]$, trova la proiezione $p$ di $e^x$ sulle rette $a + b x$, e $\lVert e^x - p \rVert$. Confronta con l'errore $\lVert e^x - (1 + x) \rVert$ del polinomio di Taylor in $0$.
:::

::: exercise exr:hilb-riesz-x {level=1}
1. Su $L^2[0, 1]$ sia $\ell(f) = \int_0^1 f(x) \, x \, dx$. Trova il vettore $g$ di $\ell$ nel senso del @thm:hilb-riesz-frechet, e $\lVert \ell \rVert$.
2. Su $H_0^1$ sia $\ell(v) = \int_0^1 x v(x) \, dx$. Trova il vettore $u$ di $\ell$, e $\lVert \ell \rVert$. Verifica che $u = K f$ per $f(t) = t$, con il nucleo della @sec:hilb-riesz.
:::

::: exercise exr:hilb-legendre-p3 {level=1}
Esegui un altro passo dell'@alg:hilb-gram-schmidt a partire da $v_0 = 1$, $v_1 = x$ e $v_2 = x^2 - \frac13$, e trova $v_3$ e $\lVert v_3 \rVert^2$. Poi trova $P_3 = v_3 / v_3(1)$.
:::

::: exercise exr:hilb-dense-perp {level=2}
1. Dimostra che i polinomi $p$ con $p(0) = 0$ sono densi in $L^2[0, 1]$. Usa la @prop:hilb-perp-perp e la @prop:hilb-legendre, trasportate su $[0, 1]$.
2. Dimostra che non sono densi in $C[0, 1]$ con la norma del sup.
:::

::: exercise exr:hilb-basel-four {level=2}
Trova i coefficienti di Fourier di $x^2$ su $[-\pi, \pi]$ con il prodotto scalare del @thm:hilb-trig-complete. Usa l'identità di Parseval per dimostrare che $\sum_{n \ge 1} 1/n^4 = \pi^4/90$.
:::

::: exercise exr:hilb-even-odd {level=2}
In $L^2[-1, 1]$, sia $E$ lo spazio delle funzioni pari e $O$ quello delle funzioni dispari.

1. Dimostra che $E$ è chiuso e $E^\perp = O$.
2. Dimostra che $P_E f(x) = \frac12 \big( f(x) + f(-x) \big)$.
3. Trova la distanza da $e^x$ a $E$.
:::

::: exercise exr:hilb-weak-minus {level=2}
La soluzione debole $u \in H_0^1$ di $-u'' = f$, $u(0) = u(1) = 0$, è l'elemento $u$ tale che $\langle u, v \rangle = \int_0^1 f v$ per ogni $v \in H_0^1$.

1. Sia $f = 1$. Trova la soluzione debole $u$ e $u(\frac12)$.
2. Sia $f = \mathbf{1}_{[0, 1/2]}$. Trova la soluzione debole $u$ e $u(\frac12)$. La funzione $u$ ha derivata seconda in $\frac12$?
:::

::: exercise exr:hilb-projection-char {level=2}
1. Sia $Q$ un operatore lineare limitato su uno spazio di Hilbert $H$ con $Q^2 = Q$ e $\langle Q x, y \rangle = \langle x, Q y \rangle$ per ogni $x, y$. Dimostra che l'immagine $M$ di $Q$ è chiusa e $Q = P_M$.
2. Su $\mathbb{R}^2$ sia $Q(a, b) = (a + b, 0)$. Dimostra che $Q^2 = Q$, trova la norma di $Q$ e dimostra che $Q$ non è una proiezione ortogonale.
:::

::: exercise exr:hilb-perp-perp {level=2}
Dimostra la @prop:hilb-perp-perp. Applica il @thm:hilb-decomposition alla chiusura $N$ di $M$, e dimostra prima che $N^\perp = M^\perp$.
:::

::: exercise exr:hilb-galerkin-two {level=2}
Risolvi $-u'' + u = 1$, $u(0) = u(1) = 0$ con l'@alg:hilb-galerkin per $n = 2$ a mano. Confronta i valori nei nodi con $u(\frac13) \approx 0.100836$.
:::

::: exercise exr:hilb-cosine {level=3}
1. Dimostra che $1$ e le funzioni $\sqrt2 \cos n \pi x$, $n \ge 1$, formano un sistema ortonormale completo di $L^2[0, 1]$. Prolunga $f$ a una funzione pari su $[-1, 1]$ e usa il @thm:hilb-trig-complete.
2. Dimostra nello stesso modo che le funzioni $\sqrt2 \sin n \pi x$, $n \ge 1$, formano un sistema ortonormale completo di $L^2[0, 1]$.
:::

::: exercise exr:hilb-separable-converse {level=3}
1. Dimostra che ogni famiglia ortonormale in uno spazio di Hilbert separabile è numerabile.
2. Dimostra che le funzioni $s_n(x) = \sqrt2 \sin(n \pi x) / (n \pi)$, $n \ge 1$, formano un sistema ortonormale completo di $H_0^1$. Usa l'@exr:hilb-cosine.
:::

::: exercise exr:hilb-lax-milgram-second {level=3}
1. Usa l'@exr:hilb-separable-converse per dimostrare che $\int_0^1 u^2 \le \pi^{-2} \lVert u \rVert^2$ per $u \in H_0^1$, con uguaglianza per $u = \sin \pi x$.
2. Sia $c < \pi^2$. Dimostra che $a_c(u, v) = \int_0^1 (u' v' - c u v)$ è una forma bilineare coerciva su $H_0^1$, e che $-u'' - c u = f$, $u(0) = u(1) = 0$ ha una e una sola soluzione debole per ogni $f \in L^2[0, 1]$.
:::

::: exercise exr:hilb-lax-milgram-proof {level=3}
Scrivi la dimostrazione completa del @thm:hilb-lax-milgram. Dimostra che $A$ è lineare con $\lVert A u \rVert \le C \lVert u \rVert$, e sviluppa $\lVert z - \rho A z \rVert^2$.
:::

::: exercise exr:hilb-separable {level=3}
Dimostra il @thm:hilb-separable.
:::

::: exercise exr:hilb-trig-complete {level=3}
Scrivi la dimostrazione completa del @thm:hilb-trig-complete, seguendo la traccia nel testo.
:::

::: exercise exr:hilb-haar-complete {level=3}
Dimostra la @prop:hilb-haar-complete. Dimostra prima che $P_{V_n} f$ ha come valori i valori medi di $f$, e poi che l'unione dei $V_n$ è densa.
:::

::: exercise exr:hilb-haar-step {level=3}
Sia $0 < a < 1$ e $f = \mathbf{1}_{[0, a)}$ in $L^2[0, 1]$.

1. Dimostra che $\lVert f - P_{V_n} f \rVert^2 \le 2^{-n}/4$, con $P_{V_n}$ come nella @prop:hilb-haar-complete.
2. Dimostra che solo un numero finito di coefficienti di Haar di $f$ sono non nulli esattamente quando $a$ è un numero diadico $m/2^n$. Trova i coefficienti per $a = \frac13$ al livello $j$.
:::

::: exercise exr:hilb-hilbert-forms {level=4 source=hilbert1906}
Hilbert [@hilbert1906] studiò le forme bilineari in un numero infinito di variabili. Siano $(b_{jk})_{j, k \ge 1}$ numeri reali e $M \ge 0$ con
$$ \Big| \sum_{j, k \le n} b_{jk} x_j y_k \Big| \le M \lVert x \rVert \lVert y \rVert \qquad \text{per ogni } n \text{ e ogni } x, y \in \ell^2 . $$

1. Dimostra che ogni riga $(b_{jk})_{k \ge 1}$ appartiene a $\ell^2$, con norma al più $M$.
2. Dimostra che $B(x, y) = \lim_n \sum_{j, k \le n} b_{jk} x_j y_k$ esiste per ogni $x, y \in \ell^2$, e che $|B(x, y)| \le M \lVert x \rVert \lVert y \rVert$.
3. Dimostra che esiste un unico operatore lineare limitato $A$ su $\ell^2$ tale che $B(x, y) = \langle A x, y \rangle$, e che $(A x)_k = \sum_j b_{jk} x_j$.
:::

::: exercise exr:hilb-gram-determinants {level=4 source=schmidt1908}
Gram [@gram1883] scrisse il metodo dei minimi quadrati per funzioni con determinanti. Schmidt [@schmidt1908] usò gli stessi determinanti per la geometria di $\ell^2$, dove lo spazio generato da infiniti vettori può non essere chiuso. Sia $\Gamma(u_1, \dots, u_n)$ il determinante della matrice di Gram di $u_1, \dots, u_n$ in uno spazio con prodotto scalare.

1. Dimostra che $\operatorname{dist}(x, \operatorname{span}\{u_1, \dots, u_n\})^2 = \Gamma(u_1, \dots, u_n, x) / \Gamma(u_1, \dots, u_n)$ per $u_1, \dots, u_n$ linearmente indipendenti.
2. Deduci che i vettori $v_n$ del processo di Gram-Schmidt senza divisioni soddisfano $\lVert v_n \rVert^2 = \Gamma(u_1, \dots, u_n) / \Gamma(u_1, \dots, u_{n-1})$.
3. Verifica il punto 2 per $1, x, x^2$ in $L^2[-1, 1]$.
4. Sia $u_1, u_2, \dots$ linearmente indipendente in uno spazio di Hilbert $H$, e sia $M$ la chiusura dello spazio che generano. Per $x \in H$ sia $p_n$ la proiezione di $x$ su $\operatorname{span}\{u_1, \dots, u_n\}$, e $d_n = \lVert x - p_n \rVert$. Dimostra che $\lVert p_m - p_n \rVert^2 = d_n^2 - d_m^2$ per $m > n$. Deduci che $p_n \to P_M x$, e che $d_n^2 = \Gamma(u_1, \dots, u_n, x) / \Gamma(u_1, \dots, u_n)$ decresce a $\operatorname{dist}(x, M)^2$.
:::

::: exercise exr:hilb-legendre-errors {level=2 compute=true}
Usa il pacchetto dell'@alg:hilb-best e dell'@alg:hilb-gram-schmidt, oppure il tuo codice esatto.

1. Esegui Gram-Schmidt su $1, x, \dots, x^{10}$ in $L^2[-1, 1]$ con frazioni esatte, e trova i polinomi di Legendre $P_n = v_n / v_n(1)$ per $n \le 10$. Verifica che $256 P_{10}$ ha coefficienti interi, e che $P_{10}$ è ortogonale a $x^8$.
2. Trova i coefficienti $a_n$ di $|x|$ rispetto ai $P_n$ e gli errori $\lVert |x| - p_n \rVert^2$ per $n = 0, 2, \dots, 20$, come frazioni esatte. Confronta l'errore per $n = 10$ con il test dell'@alg:hilb-best. Con quale rapidità decrescono gli errori?
:::

::: exercise exr:hilb-lean {level=1 lean=true}
In Lean con Mathlib, sia `E` uno spazio con prodotto scalare reale. Dimostra la legge del parallelogramma `‖x + y‖ ^ 2 + ‖x - y‖ ^ 2 = 2 * (‖x‖ ^ 2 + ‖y‖ ^ 2)` per `x y : E`.
:::
