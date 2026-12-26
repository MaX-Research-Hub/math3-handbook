---
title: Soluzioni
source: content/N5-complex-analysis/05-laurent/solutions.md
source_hash: "b9604fa4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:laur-annulus
1. La parte $\sum_{n \ge 0} 2^{-n} z^n$ converge per $|z| < 2$, e la parte $\sum_{n \ge 1} 2^{-n} z^{-n}$ converge per $|z| > \frac12$. Quindi la serie converge su $\frac12 < |z| < 2$, con somma $\frac{2}{2 - z} + \frac{1}{2z - 1}$.
2. Prendi $\rho = 2$ nell'@eq:laur-estimate. Allora $M(2) \le 5$, quindi $|c_n| \le 5 \cdot 2^{-n}$.
3. La convergenza in un punto con $|z| > 2$ dà $R > 2$ per la parte a potenze non negative, e la convergenza in punti vicini a $0$ dà un $r$ piccolo per la parte a potenze negative. Quindi la serie converge su $r < |z| < R$, che contiene $1 < |z| < 2$.
:::

::: answer chk:laur-examples
1. Poni $u = z - 1$. Per $|u| > 1$, $\frac1z = \frac{1}{u} \cdot \frac{1}{1 + 1/u} = \sum_{n \ge 1} (-1)^{n-1} u^{-n}$. Quindi $f = \frac1u - \frac1z = \sum_{n \ge 2} (-1)^n (z - 1)^{-n}$.
2. $\sin^2 z = z^2 (1 - \frac{z^2}{3} + \frac{2z^4}{45} - \cdots)$, quindi $\frac{1}{\sin^2 z} = \frac{1}{z^2} + \frac13 + \frac{z^2}{15} + \cdots$.
3. In $z^2 e^{1/z} = \sum_n z^{2 - n}/n!$ la potenza $z^{-1}$ corrisponde a $n = 3$. L'integrale diviso per $2\pi i$ è $c_{-1} = \frac16$.
:::

::: answer chk:laur-classification
1. $\frac{1 - \cos z}{z^2} = \frac12 - \frac{z^2}{24} + \cdots$ ha una singolarità eliminabile con valore $\frac12$. $\frac{\cos z}{z^3}$ ha un polo. $z \sin \frac1z = \sum_k (-1)^k z^{-2k}/(2k + 1)!$ ha una singolarità essenziale.
2. $\frac{e^z}{z^2} = \frac{1}{z^2} + \frac1z + \frac12 + \cdots$, quindi la parte principale è $\frac{1}{z^2} + \frac1z$.
3. $|z f(z)| \le |z|^{1/2} \to 0$, quindi si applica la forma generale del @thm:laur-riemann-removable. L'estensione è continua in $0$, quindi $f$ è limitata vicino a $0$.
:::

::: answer chk:laur-poles
1. $z^2 \sin z$ ha uno zero di ordine $3$ in $0$, quindi la prima funzione ha un polo di ordine $3$. Nella seconda, $e^z - 1$ ha uno zero semplice, quindi l'@eq:laur-quotient dà un polo di ordine $3$.
2. Con $g(z) = z$ e $h(z) = z^4 - 1$, $c_{-1} = g(i)/h'(i) = i/(4i^3) = -\frac14$.
3. Gli zeri di $e^z - 1$ sono i punti $2\pi i k$, e la derivata $e^z = 1$ in tali punti non è $0$. Quindi i poli sono i punti $2\pi i k$, $k \in \mathbb{Z}$, e sono tutti semplici.
:::

::: answer chk:laur-essential
1. Serve $1/z = 2\pi i k$ con $k \ne 0$, quindi $z = -i/(2\pi k)$. Allora $|z| < 0.01$ esattamente quando $|k| \ge 16$.
2. Per il @thm:laur-casorati-weierstrass con $w = 0$, ogni $D'(a, 1/n)$ contiene un punto $z_n$ con $|f(z_n)| < 1/n$.
3. La serie $\sin \frac1z = \sum_k (-1)^k z^{-2k - 1}/(2k + 1)!$ ha infinite potenze negative. Poiché $\sin(\frac{\pi}{2} + iy) = \cosh y$, i punti $z_n = 1/(\frac{\pi}{2} + 2\pi n + i \ln(2 + \sqrt3))$ soddisfano $\sin(1/z_n) = 2$, e $z_n \to 0$.
:::

::: answer chk:laur-infinity
1. $\frac{z^3 + 1}{z - 2}$ ha un polo di ordine $2$ in $\infty$. $\sin z$ ha una singolarità essenziale in quel punto. $e^{1/z}$ ha una singolarità eliminabile con valore $1$.
2. Poniamo $g(w) = f(1/w)$. Allora $|w^3 g(w)| \le 5$ per $0 < |w| \le 1$, quindi $w^3 g(w)$ ha una singolarità eliminabile in $0$, e $g$ ha un polo di ordine al più $3$ oppure una singolarità eliminabile in quel punto. Per il @thm:laur-entire-polynomial, $f$ è un polinomio di grado al più $3$.
3. $\frac{z^3}{z^2 - 1} = z + \frac{z}{z^2 - 1} = z + z^{-1} + z^{-3} + \cdots$ per $|z| > 1$, quindi la parte principale in $\infty$ è $z$.
:::

::: answer chk:laur-partial-fractions
1. $\frac{z^3}{z^2 - 1} = z + \frac{1/2}{z - 1} + \frac{1/2}{z + 1}$.
2. In $2$ il coefficiente è $\frac14$. In $0$, $g(z) = 1/(z - 2)$ dà $g(0) = -\frac12$ e $g'(0) = -\frac14$. Quindi $\frac{1}{z^2(z - 2)} = -\frac{1}{2z^2} - \frac{1}{4z} + \frac{1}{4(z - 2)}$.
3. Moltiplica entrambi i membri per $z$ e fai tendere $z$ a $\infty$. Il primo membro tende a $0$ per $n \ge 2$, e il secondo tende a $\frac1n \sum_k \omega^k$.
:::

## Esercizi

::: solution exr:laur-annuli
1. Scrivi $f = \frac{1}{z - 2} - \frac{1}{z - 1}$. Su $|z| < 1$, $f(z) = \sum_{n \ge 0} (1 - 2^{-n-1}) z^n$. Su $1 < |z| < 2$, $f(z) = -\sum_{n \ge 1} z^{-n} - \sum_{n \ge 0} 2^{-n-1} z^n$. Su $|z| > 2$, $\frac{1}{z - 2} = \sum_{n \ge 1} 2^{n-1} z^{-n}$, quindi $f(z) = \sum_{n \ge 2} (2^{n-1} - 1) z^{-n}$.
2. $\frac{1}{z^2(1 - z)} = \sum_{n \ge 0} z^{n - 2} = z^{-2} + z^{-1} + 1 + z + \cdots$.
:::

::: solution exr:laur-types
1. $\frac{z^2 - 1}{z - 1} = z + 1$ per $z \ne 1$: singolarità eliminabile, con valore $2$. $\frac{\sin z}{z^2} = \frac1z - \frac{z}{6} + \cdots$: un polo semplice.
2. $z^2 \sin \frac1z = \sum_k (-1)^k z^{1 - 2k}/(2k + 1)!$ e $\cos \frac1z = \sum_k (-1)^k z^{-2k}/(2k)!$ hanno infinite potenze negative: entrambe hanno una singolarità essenziale.
3. Per l'@eq:laur-bernoulli, $\frac{1}{e^z - 1} = \frac1z \cdot \frac{z}{e^z - 1} = \frac1z - \frac12 + \frac{z}{12} - \cdots$. Quindi la singolarità è eliminabile, con valore $-\frac12$.
:::

::: solution exr:laur-pole-orders
1. $(z^2 + 1)^2 = (z - i)^2 (z + i)^2$ ha uno zero di ordine $2$ in $i$: un polo di ordine $2$. In $0$, $\sin^2 z$ ha uno zero di ordine $2$ e $z$ uno di ordine $1$, quindi l'@eq:laur-quotient dà un polo semplice.
2. $z(e^z - 1)$ ha uno zero di ordine $2$ in $0$: un polo di ordine $2$. In $\pi$, $\sin^2 z$ ha uno zero di ordine $2$ e $z - \pi$ uno di ordine $1$: un polo semplice.
:::

::: solution exr:laur-principal-parts
1. $e^z = e \cdot e^{z - 1} = e (1 + (z - 1) + \cdots)$, quindi la parte principale in $1$ è $\frac{e}{(z - 1)^2} + \frac{e}{z - 1}$.
2. $z \sin z = z^2 (1 - \frac{z^2}{6} + \cdots)$, quindi $\frac{1}{z \sin z} = \frac{1}{z^2} + \frac16 + \cdots$. La parte principale è $\frac{1}{z^2}$.
3. $\cot$ ha periodo $\pi$, quindi $\cot z = \cot(z - k\pi)$, e l'@eq:laur-cot dà la parte principale $\frac{1}{z - k\pi}$.
:::

::: solution exr:laur-integrals
1. $z^k e^{1/z} = \sum_{n \ge 0} z^{k - n}/n!$, e la potenza $z^{-1}$ corrisponde a $n = k + 1$. Quindi l'integrale vale $2\pi i/(k + 1)!$ per $k \ge -1$, e $0$ per $k \le -2$.
2. La circonferenza $C(0, 2)$ sta in $|z| > 1$, dove la serie dell'@ex:laur-three-annuli non ha potenza $z^{-1}$. Quindi il primo integrale è $0$. La circonferenza $C(0, 1)$ sta in $0 < |z| < \pi$, dove l'@eq:laur-cot ha $c_{-1} = 1$. Quindi il secondo integrale è $2\pi i$.
:::

::: solution exr:laur-bessel
1. Per $z \ne 0$ le serie $\sum_j z^j/j!$ e $\sum_k z^{-k}/k!$ convergono assolutamente, quindi i prodotti dei loro termini si possono sommare in qualsiasi ordine. Raggruppa i termini con $j - k = n$: $c_n = \sum_{k \ge \max(0, -n)} \frac{1}{(k + n)! \, k!}$. Questa è la formula indicata per $n \ge 0$. La funzione non cambia quando si sostituisce $z$ con $1/z$, quindi $c_{-n} = c_n$ per la @prop:laur-uniqueness.
2. Prendi $\rho = 1$ e $\zeta = e^{it}$ nell'@eq:laur-coefficients: $c_n = \frac{1}{2\pi} \int_0^{2\pi} e^{2 \cos t} e^{-int} \, dt$. La sostituzione $t \mapsto 2\pi - t$ mostra che la parte con $\sin nt$ è $0$ e che l'integrale della parte in coseno su $[0, 2\pi]$ è il doppio dell'integrale su $[0, \pi]$.
3. $c_0 = \sum 1/(k!)^2 = 2.279585$ e $c_1 = \sum 1/(k! (k + 1)!) = 1.590637$.
:::

::: solution exr:laur-bernoulli-numbers
1. Con $n = 6$: $1 - \frac72 + \frac{21}{6} - \frac{35}{30} + 7B_6 = 0$, quindi $B_6 = \frac{1}{42}$. Con $n = 8$: $1 - \frac92 + 6 - \frac{126}{30} + \frac{84}{42} + 9B_8 = 0$, quindi $B_8 = -\frac{1}{30}$.
2. Con $c = \cot z$, $2 \cot 2z = (c^2 - 1)/c$, quindi $\cot z - 2\cot 2z = 1/c = \tan z$. Per l'@eq:laur-cot,
$$ \tan z = \sum_{k \ge 1} \frac{(-4)^k (1 - 4^k) B_{2k}}{(2k)!} z^{2k - 1} = z + \frac{z^3}{3} + \frac{2z^5}{15} + \cdots , $$
per $0 < |z| < \pi/2$, dove entrambe le serie convergono. Il termine con $k = 0$ si annulla.
3. Il raggio è $\pi/2$. La funzione $\tan z$ è olomorfa su $|z| < \pi/2$, e non è limitata vicino a $\pm \pi/2$.
:::

::: solution exr:laur-tan-cot
1. Gli zeri di $\sin z$ sono i punti $k\pi$ (@prop:cps-trig-zeros), e $\cos k\pi = \pm 1 \ne 0$. Quindi sono zeri semplici, $\cot z$ ha poli semplici in tali punti, e l'@eq:laur-simple-pole dà $c_{-1} = \cos k\pi / \cos k\pi = 1$.
2. Gli zeri di $\cos z$ sono i punti $a = \frac{\pi}{2} + k\pi$, dove $\sin a = \pm 1$. Quindi $c_{-1} = \sin a / (-\sin a) = -1$.
3. Con $h(z) = \sin \pi z$, $h'(n) = \pi \cos \pi n = (-1)^n \pi$. Quindi $\pi \cot \pi z$ ha $c_{-1} = \pi \cos \pi n / h'(n) = 1$, e $\pi/\sin \pi z$ ha $c_{-1} = \pi/h'(n) = (-1)^n$.
:::

::: solution exr:laur-infinity-types
1. $\sin z = \sum (-1)^k z^{2k+1}/(2k + 1)!$ ha infinite potenze positive: singolarità essenziale in $\infty$. Per $|z| > 1$, $\frac{z}{z^2 + 1} = z^{-1} - z^{-3} + \cdots$: singolarità eliminabile in $\infty$ con valore $0$. $P(1/z)$ ha solo potenze non positive: singolarità eliminabile con valore $P(0)$.
2. La serie di Laurent su $A(0; 0, \infty)$ è la serie in $0$ e in $\infty$. Eliminabile in $0$ significa $c_n = 0$ per $n < 0$, ed eliminabile in $\infty$ significa $c_n = 0$ per $n > 0$. Quindi $f = c_0$.
3. Un polo in $0$ lascia solo un numero finito di $n < 0$ con $c_n \ne 0$, e un polo in $\infty$ lascia solo un numero finito di $n > 0$.
:::

::: solution exr:laur-laurent-proof
1. Sia $|z - a| < \rho < \rho' < R$. La funzione $\zeta \mapsto f(\zeta)/(\zeta - z)$ è olomorfa nella corona circolare $A(a; \max(r, |z - a|), R)$, che contiene entrambe le circonferenze, quindi l'@eq:cint-annulus dà integrali uguali. Fissato $\rho$, scrivi l'integrale con $t \in [0, 2\pi]$ e $\zeta = a + \rho e^{it}$. La funzione integranda è continua in $(t, z)$ e olomorfa in $z \in D(a, \rho)$, quindi la @prop:cif-integral-holomorphic mostra che $f_1$ è olomorfa su $D(a, \rho)$. Questi dischi coprono $D(a, R)$.
2. Lo stesso ragionamento funziona su $|z - a| > \rho$. Sia $M = \max_{C(a, \rho)} |f|$. Per $|z - a| \ge 2\rho$, $|\zeta - z| \ge |z - a|/2$, quindi $|f_2(z)| \le 2\rho M/|z - a| \to 0$.
3. L'@eq:cif-annulus è $f = f_1 + f_2$. Se inoltre $f = g_1 + g_2$, allora $f_1 - g_1 = g_2 - f_2$ sulla corona circolare. Quindi la funzione uguale a $f_1 - g_1$ su $D(a, R)$ e a $g_2 - f_2$ su $|z - a| > r$ è ben definita e intera. Tende a $0$ in $\infty$, quindi è limitata, e per il @thm:cif-liouville è la costante $0$.
4. Le serie geometriche della dimostrazione del @thm:laur-laurent danno $f_1(z) = \sum_{n \ge 0} c_n (z - a)^n$ e $f_2(z) = \sum_{n \ge 1} c_{-n} (z - a)^{-n}$.
:::

::: solution exr:laur-riemann-proof
1. $(h(z) - h(a))/(z - a) = (z - a) f(z) \to 0$, quindi $h'(a) = 0$.
2. La funzione $h$ è olomorfa su $D'(a, r)$ e derivabile in senso complesso in $a$, quindi è olomorfa su $D(a, r)$. Per il @thm:cif-analytic, $h(z) = \sum_n a_n (z - a)^n$ lì, con $a_0 = h(a) = 0$ e $a_1 = h'(a) = 0$. Quindi $f(z) = \sum_{n \ge 2} a_n (z - a)^{n - 2}$ per $z \ne a$, e la serie è olomorfa su $D(a, r)$.
3. $f(z) = 1/(z - a)$ ha $(z - a) f(z) = 1$, ma $a$ è un polo.
:::

::: solution exr:laur-cw-proof
1. Per il @thm:laur-casorati-weierstrass, ogni $D'(a, 1/n)$ contiene un punto $z_n$ con $|f(z_n) - w| < 1/n$.
2. Per il @thm:laur-entire-polynomial, $\infty$ è una singolarità essenziale di $f$, quindi $g(u) = f(1/u)$ ne ha una in $0$. Il punto 1 dà $u_n \to 0$ con $g(u_n) \to w$. Poni $z_n = 1/u_n$.
3. Se $f^2$ fosse limitata vicino ad $a$, allora $f$ sarebbe limitata vicino ad $a$, e $a$ sarebbe eliminabile per $f$. Se $|f^2| \to \infty$, allora $|f| \to \infty$, e $a$ sarebbe un polo di $f$. Quindi $f^2$ non è né limitata vicino ad $a$ né tende a $\infty$, e la sua singolarità è essenziale.
:::

::: solution exr:laur-rational-proof
1. Vicino ad $a_j$, $f = g_j/(z - a_j)^{m_j}$ per il @thm:laur-pole-order, quindi $Qf$ ha una singolarità eliminabile lì e si estende a una funzione intera. In $\infty$, $f$ è limitata o ha un polo di un certo ordine $m$, quindi $|f(z)| \le C |z|^m$ per $|z|$ grande, e $|Q f| \le C' |z|^{m + \deg Q}$. Allora $u^{m + \deg Q} (Qf)(1/u)$ è limitata vicino a $0$, quindi $Qf$ ha un polo o una singolarità eliminabile in $\infty$. Per il @thm:laur-entire-polynomial, $Qf$ è un polinomio, e $f = (Qf)/Q$.
2. Scrivi $f = P/Q$ senza zeri comuni, $p = \deg P$, $q = \deg Q$. In $\mathbb{C}$, $f$ ha $p$ zeri e $q$ poli, contati con ordine, per il teorema fondamentale dell'algebra (@thm:cif-fta) e l'@eq:laur-quotient. Con $P^*(u) = u^p P(1/u)$ e $Q^*(u) = u^q Q(1/u)$, polinomi con valore non nullo in $0$, $f(1/u) = u^{q - p} P^*(u)/Q^*(u)$. Quindi in $\infty$ c'è uno zero di ordine $q - p$ se $q > p$ e un polo di ordine $p - q$ se $p > q$. In ogni caso ci sono $\max(p, q)$ zeri e $\max(p, q)$ poli.
3. Per $w \in \mathbb{C}$, $f - w$ è razionale con gli stessi poli di $f$, quindi ha $\max(p, q)$ zeri. Il valore $\infty$ è assunto nei poli, $\max(p, q)$ volte.
:::

::: solution exr:laur-little-picard
La funzione $f - a$ ha lo stesso ordine finito di $f$ e nessuno zero. Per il fatto del Capitolo 11, $f - a = e^{p}$ per un polinomio $p$. Ora $e^{p}$ omette il valore $b - a \ne 0$, quindi $p$ omette il valore $\operatorname{Log}(b - a)$. Un polinomio non costante assume tutti i valori, per il @thm:cif-fta. Quindi $p$ è costante, e così pure $f$.
:::

::: solution exr:laur-largest-annulus
1. Sia $\rho_+ = 1/\limsup |c_n|^{1/n}$ e $\rho_- = \limsup |c_{-n}|^{1/n}$. La serie converge su $A(a; r, R)$, quindi $\rho_- \le r < R \le \rho_+$. La sua somma è olomorfa su $A(a; \rho_-, \rho_+)$ e coincide con $f$ su $A(a; r, R)$, quindi $f$ si estende ad $A(a; \rho_-, \rho_+)$. Viceversa, sia $F$ un'estensione di $f$ ad $A(a; r', R')$. La serie di Laurent di $F$ converge a $f$ su $A(a; r, R)$, quindi per la @prop:laur-uniqueness ha coefficienti $c_n$. Converge su $A(a; r', R')$, quindi $\rho_- \le r'$ e $\rho_+ \ge R'$. Quindi $\rho_- = r^*$ e $\rho_+ = R^*$.
2. Poiché $1/\rho_2 > \limsup |c_n|^{1/n}$, $|c_n| \le \rho_2^{-n}$ per tutti gli $n$ oltre un certo $n_0$. Lo stesso vale per $c_{-n}$ con $\rho_1^n$. Prendi $C$ abbastanza grande anche per gli $n$ rimanenti, che sono in numero finito.
3. $1/\sin z$ è olomorfa su $0 < |z| < \pi$ e non è limitata vicino a $0$ e vicino a $\pm\pi$. Quindi $r^* = 0$ e $R^* = \pi$, e $\limsup |c_n|^{1/n} = 1/\pi$.
:::

::: solution exr:laur-compute
1. Il programma dà $c_0 = 2.2795853$, $c_{\pm 1} = 1.5906369$, $c_{\pm 2} = 0.6889484$ e $c_{\pm 3} = 0.2127400$, in accordo con l'@exr:laur-bessel per tutte le cifre stampate. Per l'@eq:laur-aliasing l'errore è vicino a $c_{32} < 10^{-35}$, sotto l'errore di arrotondamento.
2. I valori sono $-1.7558$, $-1.2274$ e $-1.0356$, mentre $c_0 = -1$. Su $|z| < 1$, $c_n = -1$ per $n \ge 0$ e $c_{-n} = 0$ per $n \ge 2$. Quindi l'@eq:laur-aliasing dà $\tilde c_0 = -1 - \sum_{l \ge 1} 0.9^{lN} = -1 - 0.9^N/(1 - 0.9^N)$, che è il valore calcolato. La circonferenza è vicina al polo in $1$, quindi l'errore diminuisce lentamente con $N$.
:::

::: solution exr:laur-lean
La dimostrazione maggiora $\|\sin z\|$ con $2\|z\|$ sul disco, da `Complex.sin_bound`, e poi divide per $\|z\|$.

```lean
import Mathlib

open Metric Set

example : DifferentiableOn ℂ
    (Function.update (fun z : ℂ => Complex.sin z / z) 0
      ((nhdsWithin (0 : ℂ) {0}ᶜ).limUnder (fun z : ℂ => Complex.sin z / z)))
    (ball (0 : ℂ) 1) := by
  apply Complex.differentiableOn_update_limUnder_of_bddAbove (ball_mem_nhds 0 one_pos)
  · intro z hz
    have hz0 : z ≠ 0 := fun h => hz.2 (by simp [h])
    exact ((Complex.differentiable_sin z).div differentiableAt_id hz0).differentiableWithinAt
  · refine ⟨2, ?_⟩
    rintro _ ⟨z, ⟨hz1, hz0⟩, rfl⟩
    have h1 : ‖z‖ ≤ 1 := le_of_lt (by simpa using hz1)
    have hz0' : z ≠ 0 := fun h => hz0 (by simp [h])
    have hpos : 0 < ‖z‖ := norm_pos_iff.mpr hz0'
    have hb := Complex.sin_bound h1
    have h3 : ‖z - z ^ 3 / 6‖ ≤ ‖z‖ + ‖z‖ ^ 3 / 6 := by
      calc ‖z - z ^ 3 / 6‖ ≤ ‖z‖ + ‖z ^ 3 / 6‖ := norm_sub_le _ _
        _ = ‖z‖ + ‖z‖ ^ 3 / 6 := by simp [norm_pow]
    have h5 : ‖z‖ ^ 5 ≤ ‖z‖ := by
      simpa using pow_le_pow_of_le_one (norm_nonneg z) h1 (by norm_num : 1 ≤ 5)
    have h3' : ‖z‖ ^ 3 ≤ ‖z‖ := by
      simpa using pow_le_pow_of_le_one (norm_nonneg z) h1 (by norm_num : 1 ≤ 3)
    have hs : ‖Complex.sin z‖ ≤ 2 * ‖z‖ := by
      calc ‖Complex.sin z‖ = ‖(Complex.sin z - (z - z ^ 3 / 6)) + (z - z ^ 3 / 6)‖ := by
            rw [sub_add_cancel]
        _ ≤ ‖Complex.sin z - (z - z ^ 3 / 6)‖ + ‖z - z ^ 3 / 6‖ := norm_add_le _ _
        _ ≤ ‖z‖ ^ 5 / 100 + (‖z‖ + ‖z‖ ^ 3 / 6) := add_le_add hb h3
        _ ≤ 2 * ‖z‖ := by linarith
    show ‖Complex.sin z / z‖ ≤ 2
    rw [norm_div, div_le_iff₀ hpos]
    exact hs
```
:::
