---
title: Moltiplicatori di Fourier ed equazioni ellittiche
source: content/N8-fourier-analysis/12-applications-to-differential-equations/05-fpde-multipliers.md
source_hash: "6ea1e187"
translator: agent
reviewed_by: ""
---

Finora ogni soluzione moltiplica la trasformata per una funzione di $\xi$.

::: definition def:fpde-multiplier (Moltiplicatore di Fourier)
Sia $m$ una funzione su $\mathbb{R}^n$. L'operatore $T_m$ manda $u$ nella trasformata inversa di $m \hat u$. È definito in due casi.

1. Se $m$ ha crescita temperata, allora $T_m$ agisce su tutte le $u \in \mathcal{S}'(\mathbb{R}^n)$ e manda $\mathcal{S}(\mathbb{R}^n)$ in sé.
2. Se $m$ è limitata e misurabile, allora $T_m$ agisce su $L^2(\mathbb{R}^n)$, con la trasformata $\mathcal{F}$.

La funzione $m$ è un **moltiplicatore di Fourier** e $T_m$ è l'operatore con moltiplicatore $m$.
:::

::: lean def:fpde-multiplier
:::

Se per $m$ valgono entrambi i casi, i due operatori coincidono su $L^2(\mathbb{R}^n)$ per il @thm:tdis-l2-restriction. In entrambi i casi $T_m T_k = T_{mk}$, quindi questi operatori commutano. Nel secondo caso il teorema di Plancherel dà $\lVert T_m f \rVert_2 \le \lVert m \rVert_\infty \lVert f \rVert_2$, e l'@exr:fpde-multiplier-norm mostra che $\lVert m \rVert_\infty$ è la norma di $T_m$.

I fattori del calore, delle onde e di Schrödinger sono nel caso 1. Il fattore $e^{-2\pi y|\xi|}$ del semipiano e il moltiplicatore $-i \operatorname{sgn}(\xi)$ della trasformata di Hilbert sono solo nel caso 2. La @fig:fpde-multiplier confronta tre moltiplicatori.

::: figure fig:fpde-multiplier {fig=n8-fpde-multiplier width=0.85}
Tre moltiplicatori sulla retta al tempo $0.1$: quello del calore, $e^{-4\pi^2 t \xi^2}$, quello del semipiano per $y = 0.1$, $e^{-2\pi y|\xi|}$, e quello delle onde, $\cos(2\pi t|\xi|)$. Per $\xi = 1$ i loro valori sono $0.019$, $0.533$ e $0.809$.
:::

::: proposition prop:fpde-laplacian-multiplier (Operatori differenziali come moltiplicatori)
1. Il laplaciano è l'operatore $T_m$ su $\mathcal{S}'(\mathbb{R}^n)$ con $m(\xi) = -4\pi^2 |\xi|^2$.
2. L'operatore $\sum_\beta a_\beta \partial^\beta$ a coefficienti costanti (una somma finita) ha moltiplicatore $\sum_\beta a_\beta (2\pi i \xi)^\beta$.
:::

::: proof
La parte 2 è la regola per le derivate (@prop:tdis-rules), e la parte 1 è il caso $\sum_j (2\pi i \xi_j)^2 = -4\pi^2 |\xi|^2$.
:::

::: lean prop:fpde-laplacian-multiplier
:::

## Un'equazione ellittica

Per risolvere $u - \Delta u = f$ dividiamo per $1 + 4\pi^2 |\xi|^2$, che non ha zeri. Un operatore come $1 - \Delta$, il cui moltiplicatore ha valore assoluto almeno uguale a una costante positiva moltiplicata per $|\xi|^2$ per $|\xi|$ grande, si dice *ellittico*. Il teorema seguente dà a $u$ due derivate in più di $f$.

::: theorem thm:fpde-elliptic (Due derivate guadagnate) {lean="none: Mathlib has Bessel potentials and Sobolev spaces for the operator 1 minus (2 pi) to the power -2 times the Laplacian, but not the solution of u minus the Laplacian of u equal to f with these bounds"}
Sia $f \in \mathcal{S}'(\mathbb{R}^n)$. Esiste un'unica $u \in \mathcal{S}'(\mathbb{R}^n)$ con $u - \Delta u = f$. È data da $\hat u = \frac{\hat f}{1 + 4\pi^2 |\xi|^2}$. Se $f \in H^s(\mathbb{R}^n)$ per qualche $s \in \mathbb{R}$, allora $u \in H^{s + 2}(\mathbb{R}^n)$ e
$$ \lVert u \rVert_{H^{s + 2}} \le \lVert f \rVert_{H^s} \le 4\pi^2 \lVert u \rVert_{H^{s + 2}} . $$ {#eq:fpde-elliptic}
Se $f \in \mathcal{S}(\mathbb{R}^n)$, allora $u \in \mathcal{S}(\mathbb{R}^n)$.
:::

::: proof
L'equazione è equivalente a $(1 + 4\pi^2 |\xi|^2) \hat u = \hat f$. Le funzioni $1 + 4\pi^2 |\xi|^2$ e $m = \frac{1}{1 + 4\pi^2 |\xi|^2}$ sono entrambe a crescita temperata, e il loro prodotto è $1$. Quindi l'equazione è equivalente a $\hat u = m \hat f$, e questo dà esistenza e unicità, e $u = T_m f \in \mathcal{S}(\mathbb{R}^n)$ per $f \in \mathcal{S}(\mathbb{R}^n)$. Se $\hat f$ è una funzione, allora anche $\hat u$ lo è, e $1 + |\xi|^2 \le 1 + 4\pi^2 |\xi|^2 \le 4\pi^2 (1 + |\xi|^2)$ dà $(1 + |\xi|^2) |\hat u| \le |\hat f| \le 4\pi^2 (1 + |\xi|^2) |\hat u|$. Eleva al quadrato, moltiplica per $(1 + |\xi|^2)^s$ e integra.
:::

Per l'immersione di Sobolev (@thm:tdis-sobolev-embedding) $u$ è di classe $C^k$ appena $s + 2 > \frac n2 + k$.

::: example ex:fpde-elliptic-box (Un secondo membro con salti)
Sia $n = 1$ e $f = \mathbf{1}_{[-1, 1]}$. Il nucleo è $\frac12 e^{-|x|}$ (@ex:ftr-four), quindi $u(x) = \frac12 \int_{-1}^1 e^{-|x - y|} \, dy$, cioè
$$ u(x) = 1 - e^{-1} \cosh x \quad (|x| \le 1) , \qquad u(x) = \sinh(1) \, e^{-|x|} \quad (|x| \ge 1) . $$
In $x = \pm 1$ sia $u$ sia $u'$ sono continue, e $u'' = u - f$ salta dove salta $f$. La trasformata decade come $|\xi|^{-1}$ per $f$ e come $|\xi|^{-3}$ per $u$ (@fig:fpde-elliptic).
:::

::: figure fig:fpde-elliptic {fig=n8-fpde-elliptic width=0.95}
A sinistra: $f = \mathbf{1}_{[-1, 1]}$ (linea sottile) e la soluzione $u$ di $u - u'' = f$, con $u(0) = 0.632$ e $u(1) = 0.432$. A destra: $\hat f(\xi) = \frac{\sin 2\pi\xi}{\pi \xi}$ (linea sottile) e $\hat u(\xi) = \frac{\hat f(\xi)}{1 + 4\pi^2 \xi^2}$.
:::

La stessa divisione risolve equazioni con una convoluzione.

::: example ex:fpde-integral-equation (Un'equazione integrale di convoluzione)
Sia $f \in L^2(\mathbb{R})$. Cerchiamo $u \in L^2(\mathbb{R})$ con
$$ u(x) + \int_{-\infty}^{\infty} e^{-|x - y|} \, u(y) \, dy = f(x) . $$
La trasformata di $e^{-a|x|}$ è $\frac{2a}{a^2 + 4\pi^2 \xi^2}$ per $a > 0$. Quindi $\big( 1 + \frac{2}{1 + 4\pi^2 \xi^2} \big) \hat u = \hat f$, e
$$ \hat u = \frac{1 + 4\pi^2 \xi^2}{3 + 4\pi^2 \xi^2} \, \hat f = \hat f - \frac{2}{3 + 4\pi^2 \xi^2} \, \hat f , \qquad u(x) = f(x) - \frac{1}{\sqrt 3} \int_{-\infty}^\infty e^{-\sqrt3 |x - y|} f(y) \, dy . $$
Questa è l'unica soluzione in $L^2(\mathbb{R})$, perché il fattore davanti a $\hat u$ è almeno $1$.
:::

## Il laplaciano stesso

Per $-\Delta u = f$ il fattore $4\pi^2 |\xi|^2$ si annulla in $\xi = 0$. L'unicità non vale: le soluzioni di $\Delta u = 0$ in $\mathcal{S}'(\mathbb{R}^n)$ sono i polinomi armonici (@exr:tdis-liouville). Una soluzione di $-\Delta \Phi = \delta$ su $\mathbb{R}^3$ è $\Phi(x) = \frac{1}{4\pi|x|}$, per l'@eq:tdis-newton. Il nucleo del calore la ritrova. Per $\xi \ne 0$ vale $\int_0^\infty e^{-4\pi^2 t|\xi|^2} \, dt = \frac{1}{4\pi^2 |\xi|^2}$. La sostituzione $s = \frac{|x|^2}{4t}$ dà per $n = 3$
$$ \int_0^\infty K_t(x) \, dt = \frac{1}{4 \pi^{3/2} |x|} \int_0^\infty s^{-1/2} e^{-s} \, ds = \frac{1}{4\pi|x|} , $$ {#eq:fpde-heat-newton}
poiché l'ultimo integrale è $\sqrt\pi$. Quindi $\Phi$ è la temperatura in $x$ sommata su tutti i tempi, dopo un'unità di calore messa in $0$. Per $n = 1$ e $n = 2$ l'integrale diverge per $t$ grande, perché lì $t^{-n/2}$ non è integrabile.

::: check chk:fpde-multipliers
1. Quale operatore ha moltiplicatore $e^{2\pi i h \cdot \xi}$ con $h \in \mathbb{R}^n$?
2. Siano $u, f \in \mathcal{S}'(\mathbb{R}^n)$ e $\Delta u + u = f$. Perché la divisione non funziona? Trova una $u \ne 0$ limitata con $\Delta u + u = 0$.
3. $\delta$ appartiene a qualche $H^s(\mathbb{R}^3)$? Che cosa dice il @thm:fpde-elliptic per $f = \delta$?
:::
