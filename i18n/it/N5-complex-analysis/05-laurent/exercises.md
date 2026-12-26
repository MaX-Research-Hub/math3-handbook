---
title: Esercizi
source: content/N5-complex-analysis/05-laurent/exercises.md
source_hash: "8cf01696"
translator: agent
reviewed_by: ""
---

::: exercise exr:laur-annuli {level=1}
1. Trova la serie di Laurent di $\frac{1}{(z - 1)(z - 2)}$ su $|z| < 1$, su $1 < |z| < 2$ e su $|z| > 2$.
2. Trova la serie di Laurent di $\frac{1}{z^2 (1 - z)}$ su $0 < |z| < 1$.
:::

::: exercise exr:laur-types {level=1}
Classifica la singolarità e, quando è eliminabile, da' il valore dell'estensione.

1. $\frac{z^2 - 1}{z - 1}$ in $1$, e $\frac{\sin z}{z^2}$ in $0$.
2. $z^2 \sin \frac1z$ e $\cos \frac1z$ in $0$.
3. $\frac{1}{e^z - 1} - \frac{1}{z}$ in $0$.
:::

::: exercise exr:laur-pole-orders {level=1}
Trova l'ordine di ciascun polo.

1. $\frac{1}{(z^2 + 1)^2}$ in $i$, e $\frac{z}{\sin^2 z}$ in $0$.
2. $\frac{1}{z (e^z - 1)}$ in $0$, e $\frac{z - \pi}{\sin^2 z}$ in $\pi$.
:::

::: exercise exr:laur-principal-parts {level=1}
Trova la parte principale di $\frac{e^z}{(z - 1)^2}$ in $1$, di $\frac{1}{z \sin z}$ in $0$, e di $\cot z$ in $k\pi$ per un intero $k$.
:::

::: exercise exr:laur-integrals {level=1}
Usa le serie di Laurent e l'@eq:laur-coefficients con $n = -1$ per calcolare gli integrali.

1. $\oint_{C(0, 1)} z^k e^{1/z} \, dz$ per ogni intero $k$.
2. $\oint_{C(0, 2)} \frac{dz}{z (z - 1)}$ e $\oint_{C(0, 1)} \cot z \, dz$.
:::

::: exercise exr:laur-bessel {level=2}
1. Dimostra che $e^{z + 1/z} = \sum_{n \in \mathbb{Z}} c_n z^n$ per $z \ne 0$, con $c_{-n} = c_n = \sum_{k \ge 0} \frac{1}{k! \, (n + k)!}$ per $n \ge 0$.
2. Dimostra che $c_n = \frac{1}{\pi} \int_0^{\pi} e^{2 \cos t} \cos nt \, dt$.
3. Calcola $c_0$ e $c_1$ con sei cifre decimali.
:::

::: exercise exr:laur-bernoulli-numbers {level=2}
1. Calcola $B_6$ e $B_8$ dal punto 2 della @prop:laur-bernoulli.
2. Dimostra che $\tan z = \cot z - 2 \cot 2z$, e deduci che $\tan z = z + \frac{z^3}{3} + \frac{2 z^5}{15} + \cdots$ per $|z| < \pi/2$.
3. Qual è il raggio di convergenza della serie di $\tan z$ centrata in $0$?
:::

::: exercise exr:laur-tan-cot {level=2}
1. Dimostra che le singolarità di $\cot z$ sono poli semplici nei punti $k\pi$, con $c_{-1} = 1$.
2. Dimostra che le singolarità di $\tan z$ sono poli semplici nei punti $\frac{\pi}{2} + k\pi$, con $c_{-1} = -1$.
3. Dimostra che $\pi \cot \pi z$ ha un polo semplice con $c_{-1} = 1$ in ogni intero, e che $\pi/\sin \pi z$ ha $c_{-1} = (-1)^n$ in $n$.
:::

::: exercise exr:laur-infinity-types {level=2}
1. Classifica la singolarità in $\infty$ di $\sin z$, di $\frac{z}{z^2 + 1}$ e di $P(1/z)$ per un polinomio $P$.
2. Sia $f$ olomorfa su $\mathbb{C} \setminus \{0\}$, con singolarità eliminabili in $0$ e in $\infty$. Dimostra che $f$ è costante.
3. Sia $f$ olomorfa su $\mathbb{C} \setminus \{0\}$, con poli in $0$ e in $\infty$. Dimostra che $f(z) = \sum_{n = -m}^{M} c_n z^n$ per opportuni $m$ e $M$.
:::

::: exercise exr:laur-laurent-proof {level=3}
Questo esercizio dimostra il @thm:laur-laurent spezzando $f$ in due parti. Sia $f$ olomorfa su $A(a; r, R)$.

1. Per $|z - a| < \rho < R$ poni $f_1(z) = \frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(\zeta)}{\zeta - z} \, d\zeta$. Dimostra che il valore non dipende da $\rho$ e che $f_1$ è olomorfa su $D(a, R)$.
2. Per $r < \rho < |z - a|$ poni $f_2(z) = -\frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(\zeta)}{\zeta - z} \, d\zeta$. Dimostra che $f_2$ è olomorfa su $|z - a| > r$ e tende a $0$ per $z \to \infty$.
3. Dimostra che $f = f_1 + f_2$ nella corona circolare e che esiste una sola coppia di funzioni con questa proprietà.
4. Sviluppa $f_1$ in potenze di $z - a$ e $f_2$ in potenze di $1/(z - a)$.
:::

::: exercise exr:laur-riemann-proof {level=3}
Sia $a$ una singolarità isolata di $f$ tale che $(z - a) f(z) \to 0$ per $z \to a$.

1. Poni $h(z) = (z - a)^2 f(z)$ per $z \ne a$ e $h(a) = 0$. Dimostra che $h$ è derivabile in senso complesso in $a$ con $h'(a) = 0$.
2. Deduci il @thm:laur-riemann-removable dalla serie di Taylor di $h$, senza usare serie di Laurent.
3. Mostra con un esempio che l'ipotesi non si può indebolire in «$(z - a) f(z)$ è limitata in un intorno di $a$».
:::

::: exercise exr:laur-cw-proof {level=3}
Sia $a$ una singolarità essenziale di $f$.

1. Dimostra che per ogni $w \in \mathbb{C}$ esistono punti $z_n \to a$ tali che $f(z_n) \to w$.
2. Sia $f$ intera e non polinomiale. Dimostra che per ogni $w \in \mathbb{C}$ esistono punti $z_n$ con $|z_n| \to \infty$ tali che $f(z_n) \to w$.
3. Dimostra che $f^2$ ha una singolarità essenziale in $a$. Usa la descrizione dei tre tipi tramite il comportamento di $|f|$.
:::

::: exercise exr:laur-rational-proof {level=3}
1. Dai una seconda dimostrazione del @thm:laur-rational. Sia $a_j$ un polo di $f$ in $\mathbb{C}$ con ordine $m_j$ e poni $Q(z) = \prod_j (z - a_j)^{m_j}$. Dimostra che $Qf$ è un polinomio, usando il @thm:laur-entire-polynomial.
2. Diciamo che $f$ ha uno zero di ordine $m$ in $\infty$ quando $f(1/w)$ ha uno zero di ordine $m$ in $0$. Sia $f$ una funzione razionale non costante. Dimostra che $f$ ha tanti zeri quanti poli su $\hat{\mathbb{C}}$, contati con i loro ordini.
3. Deduci che $f$ assume ogni valore $w \in \hat{\mathbb{C}}$ lo stesso numero di volte, contato con l'ordine.
:::

::: exercise exr:laur-little-picard {level=4 source=picard1879}
Il Capitolo 11 dimostra il fatto seguente: una funzione intera di ordine finito senza zeri è della forma $e^{p(z)}$ per un polinomio $p$. Usa questo fatto per dimostrare il piccolo teorema di Picard per le funzioni intere $f$ di ordine finito. Se $f$ omette due valori distinti $a$ e $b$, allora $f$ è costante.
:::

::: exercise exr:laur-largest-annulus {level=4 source=laurent1843}
Sia $f$ olomorfa su $A(a; r, R)$ con coefficienti di Laurent $c_n$. Sia $A(a; r^*, R^*)$ la più grande corona circolare centrata in $a$ sulla quale $f$ si estende olomorficamente.

1. Dimostra che $1/R^* = \limsup_{n \to \infty} |c_n|^{1/n}$ e $r^* = \limsup_{n \to \infty} |c_{-n}|^{1/n}$.
2. Deduci che per ogni $\rho_1$ e $\rho_2$ con $r^* < \rho_1 < \rho_2 < R^*$ esiste $C$ tale che $|c_n| \le C \rho_2^{-n}$ e $|c_{-n}| \le C \rho_1^{n}$ per $n \ge 0$.
3. Trova $r^*$ e $R^*$ per $1/\sin z$ su $0 < |z| < \pi$.
:::

::: exercise exr:laur-compute {level=2 compute=true}
1. Con `examples/N5/laurent` o con il tuo programma, calcola $c_{-3}, \dots, c_3$ per $e^{z + 1/z}$ sulla circonferenza $|z| = 1$ con $N = 32$. Confronta con l'@exr:laur-bessel.
2. Per $f(z) = 1/(z(z - 1))$ sulla circonferenza $|z| = 0.9$, calcola $\tilde c_0$ con $N = 8$, $16$ e $32$. Spiega gli errori con l'@eq:laur-aliasing.
:::

::: exercise exr:laur-lean {level=2 lean=true}
In Mathlib, `Complex.differentiableOn_update_limUnder_of_bddAbove` è il teorema di Riemann. Se $f$ è derivabile in senso complesso su $s \setminus \{c\}$, $s$ è un intorno di $c$ e $\|f\|$ è limitata lì, allora $f$, assegnato il suo limite come valore in $c$, è derivabile in senso complesso su $s$. Usa questo risultato, insieme alla stima `Complex.sin_bound`, per dimostrare che $\sin z / z$ con questo valore in $0$ è derivabile in senso complesso sul disco unitario.
:::

::: lean exr:laur-lean
:::
