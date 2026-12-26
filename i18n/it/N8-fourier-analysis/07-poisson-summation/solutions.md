---
title: Soluzioni
source: content/N8-fourier-analysis/07-poisson-summation/solutions.md
source_hash: "5e86956c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:psum-examples
1. $\hat f(\xi) = \frac{4\pi}{4\pi^2 + 4\pi^2 \xi^2} = \frac{1}{\pi(1 + \xi^2)}$. Le somme sono $\sum_n e^{-2\pi|n|} = \coth \pi$ e $\sum_k \frac{1}{\pi(1 + k^2)}$, il primo esempio con i membri scambiati.
2. Entrambe valgono $\sum_n e^{-\pi n^2} = 1 + 2e^{-\pi} + 2e^{-4\pi} + \cdots = 1.086435$.
3. Solo $n = 0$ appartiene all'intervallo, quindi la prima somma è $1$. Per l'@ex:ftr-four, $\hat f(k) = \frac{\sin \pi k}{\pi k} = 0$ per $k \ne 0$ e $\hat f(0) = 1$. Anche la seconda somma è $1$.
:::

::: answer chk:psum-periodization
1. $f_{\mathrm{per}} = 3$ su $[0, \frac12)$, e viene da $n = 0, 1, 2$, e $f_{\mathrm{per}} = 2$ su $[\frac12, 1)$. La media è $\frac52 = \int f = \hat f(0)$.
2. Per la @prop:ftr-rules, $c_k(g_{\mathrm{per}}) = \hat g(k) = e^{-2\pi i k h} \hat f(k)$.
3. Il secondo membro è $\frac{1 - r}{1 + r}$ con $r = e^{-2\pi y} \to 0$, quindi il limite è $1$. Il nucleo $q_y$ ha integrale $1$ e diventa piatto, quindi la somma dei suoi valori nei punti $\frac12 + n$ è circa il suo integrale.
:::

::: answer chk:psum-formula
1. $L^* = \frac12 \mathbb{Z}$ e $\operatorname{vol}(L) = 2$, quindi $\sum_n e^{-4\pi n^2} = \frac12 \sum_k e^{-\pi k^2/4}$. Entrambi valgono $1.00001$.
2. $\sum_n f(n + \frac12) = \sum_k (-1)^k \hat f(k)$.
3. Il secondo membro è $1$ per ogni $x$. Il primo membro è $1$ se $x$ non è intero e $0$ se lo è. Quindi la formula vale esattamente quando $x \notin \mathbb{Z}$.
:::

::: answer chk:psum-theta
1. $\vartheta(4) = 1 + 2e^{-4\pi} = 1.000007$, e $\vartheta(\frac14) = \sqrt4 \, \vartheta(4) = 2.000014$.
2. Prendi $f(x) = t^{-1/2} e^{-\pi x^2/t}$ con $\hat f(\xi) = e^{-\pi t\xi^2}$, e $x = \frac12$.
3. La traslazione di $2i$ moltiplica l'$n$-esimo termine per $e^{-2\pi i n^2} = 1$.
:::

::: answer chk:psum-zeta
1. Il fattore è $\frac{(1 + i) \cdot 2}{2}$, quindi $G(8) = (1 + i)\sqrt8 = 2\sqrt2 \, (1 + i)$. I quadrati modulo $8$ sono $0, 1, 4, 1, 0, 1, 4, 1$, e $2 + 4e^{\pi i/4} + 2e^{\pi i} = 4e^{\pi i/4}$ è lo stesso numero.
2. $\vartheta(t)^2 = t^{-1} \vartheta(\frac1t)^2$, quindi la potenza è $t^{-1}$.
3. $|G(N)|^2 = \frac{2 \, |1 + i^{-N}|^2}{4} N$, e $|1 + i^{-N}|^2$ vale $2, 4, 2, 0$ quando $N$ è $1, 0, 3, 2$ modulo $4$.
:::

::: answer chk:psum-sampling
1. Qui $\frac W2 = 3400$, quindi $W = 6800$ campioni al secondo.
2. $7 - 10 = -3$, quindi la frequenza $-3$.
3. La trasformata è il triangolo $\Lambda$, che è $0$ esattamente per $|\xi| \ge 1$. Quindi la frequenza di Nyquist è $2$. Con $W = 2$ i campioni sono $\operatorname{sinc}(\frac n2)^2$, e $\int \operatorname{sinc}^4 = \frac12 \sum_n \operatorname{sinc}(\frac n2)^4 = \int \Lambda^2 = \frac23$. Il valore della somma, $\frac43$, si trova anche nell'@exr:psum-zeta-four.
:::

::: answer chk:psum-link-c1
1. $c_5 = c_{-5} = \frac12$. Poiché $5 = 1 + 4$ e $-5 = -1 - 4$, $\tilde c_1 = \tilde c_{-1} = \frac12$, e $p(x) = \cos x$.
2. Il primo membro è $a(0) + a(2) = 1 + 3 = 4$. A destra, $\hat a(0) = 10$ e $\hat a(2) = 1 - 2 + 3 - 4 = -2$, e $\frac12 (10 - 2) = 4$.
:::

## Soluzioni

::: solution exr:psum-exp
Per $0 \le x \le 1$ i termini con $n \ge 0$ hanno somma $\frac{e^{-x}}{1 - e^{-1}}$, e i termini con $n \le -1$ sono $e^{x - |n|}$ con somma $\frac{e^{x-1}}{1 - e^{-1}}$. Moltiplica numeratore e denominatore per $e^{1/2}$: il totale è $\frac{e^{1/2 - x} + e^{x - 1/2}}{e^{1/2} - e^{-1/2}} = \frac{\cosh(x - 1/2)}{\sinh(1/2)}$. Inoltre, $\int_0^1 e^{-x} e^{-2\pi i k x} \, dx = \frac{1 - e^{-1}}{1 + 2\pi i k}$ e $\int_0^1 e^{x-1} e^{-2\pi i k x} \, dx = \frac{1 - e^{-1}}{1 - 2\pi i k}$. Quindi $c_k(f_{\mathrm{per}}) = \frac{1}{1 + 2\pi i k} + \frac{1}{1 - 2\pi i k} = \frac{2}{1 + 4\pi^2 k^2}$, che è $\hat f(k)$ per l'@ex:ftr-four.
:::

::: solution exr:psum-dual-lattice
1. $\operatorname{vol}(L) = |1 \cdot 1 - 0 \cdot \frac12| = 1$. La base $(1, -\frac12)$, $(0, 1)$ di $L^*$ ha i prodotti $(1, 0) \cdot (1, -\frac12) = 1$, $(\frac12, 1) \cdot (1, -\frac12) = 0$, $(1, 0) \cdot (0, 1) = 0$ e $(\frac12, 1) \cdot (0, 1) = 1$.
2. La rotazione $(x, y) \mapsto (-y, x)$ porta $(1, 0)$ in $(0, 1)$ e $(\frac12, 1)$ in $(-1, \frac12) = -(1, -\frac12)$. Quindi porta una base di $L$ in una base di $L^*$. Per il @thm:ftr-gaussian, $\hat f(\xi) = \frac1t e^{-\pi|\xi|^2/t}$, e una rotazione conserva le lunghezze, quindi $\sum_{v \in L} e^{-\pi t|v|^2} = \frac1t \sum_{v \in L} e^{-\pi|v|^2/t}$.
:::

::: solution exr:psum-nyquist
Le frequenze sono $100$ e $150$ hertz, quindi la frequenza di Nyquist è $300$. Con $250$ campioni al secondo la frequenza $150$ viene ripiegata in $150 - 250 = -100$: a $t = \frac{n}{250}$, $\sin(300\pi t) = \sin(300\pi t - 2\pi n) = \sin(-200\pi t)$. Quindi $\cos(200\pi t) - \sin(200\pi t)$ ha gli stessi campioni. Le due onde del segnale non possono più essere distinte.
:::

::: solution exr:psum-coth-a
1. $f(x) = \frac{1}{a^2 + x^2} = \frac{1}{a^2} \cdot \frac{1}{1 + (x/a)^2}$ ha $\hat f(\xi) = \frac\pi a e^{-2\pi a|\xi|}$ per la @prop:ftr-rules. Entrambe le funzioni soddisfano l'@eq:psum-decay. La somma di $\hat f(k)$ è $\frac\pi a \cdot \frac{1 + e^{-2\pi a}}{1 - e^{-2\pi a}} = \frac\pi a \coth \pi a$.
2. $2 \sum_{n \ge 1} \frac{1}{a^2 + n^2} = \frac\pi a \coth \pi a - \frac{1}{a^2}$. Da $\coth y = \frac1y + \frac y3 + O(y^3)$ il secondo membro è $\frac{\pi^2}{3} + O(a^2)$. Il primo membro cresce verso $2 \sum \frac{1}{n^2}$ al diminuire di $a$ verso $0$. Quindi $\sum \frac{1}{n^2} = \frac{\pi^2}{6}$.
:::

::: solution exr:psum-zeta-four
$g$ è $0$ fuori da $(-2, 2)$, quindi $\sum_n f(n) = 2 \sum_n g(2n) = 2g(0) = \frac43$, dove $g(0) = \int \Lambda^2 = \frac23$. Per la @prop:ftr-rules, $\hat f(\xi) = \hat g(\frac\xi2) = \operatorname{sinc}(\frac\xi2)^4$. Quindi $f$ soddisfa l'@eq:psum-decay. Per $k = 0$ vale $1$, per gli altri $k$ pari vale $0$, e per $k$ dispari vale $\frac{16}{\pi^4 k^4}$. La formula dà $\frac43 = 1 + \frac{32}{\pi^4} \sum_{k \text{ dispari}, \, k > 0} \frac{1}{k^4}$, quindi la somma sui $k$ dispari è $\frac{\pi^4}{96}$. I $k$ pari aggiungono $\frac{1}{16}$ della somma totale. Quindi $\sum \frac{1}{k^4} = \frac{16}{15} \cdot \frac{\pi^4}{96} = \frac{\pi^4}{90}$.
:::

::: solution exr:psum-fejer
$\operatorname{sinc}^2$ ha come trasformata $\Lambda$, quindi $\hat f(\xi) = \Lambda(\frac\xi N)$. Entrambe le funzioni soddisfano l'@eq:psum-decay, e l'@eq:psum-poisson è la tesi. Per $N = 1$ resta solo $k = 0$, e $\sum_n \frac{\sin^2 \pi(x + n)}{\pi^2 (x + n)^2} = 1$. Qui $\sin^2 \pi(x + n) = \sin^2 \pi x$, e questo dà la formula. Per $x = \frac12$ la formula dice che $\sum_n \frac{4}{(2n + 1)^2} = \pi^2$, quindi $\sum_n \frac{1}{(2n + 1)^2} = \frac{\pi^2}{4}$.
:::

::: solution exr:psum-heat-small
1. Nell'@eq:psum-heat con $\theta = \pi$ i numeri $\pi - 2\pi k$ sono i multipli dispari di $\pi$, e ciascuno dei valori $\pm(2k + 1)\pi$ compare una volta. Per $t = 0.1$ il termine $k = 0$ dà $2\sqrt{10\pi} \, e^{-5\pi^2/2} = 2.16 \cdot 10^{-10}$, e il successivo è minore di un fattore $e^{-20\pi^2}$.
2. La differenza è la somma sui $k \ne 0$, che è positiva. Per $|\theta| \le \pi$, $|\theta - 2\pi k| \ge (2|k| - 1)\pi$. Quindi la somma è al più $2\sqrt{\pi/t} \, \sum_{k \ge 1} e^{-(2k-1)^2\pi^2/(4t)} = H_t(\pi)$.
3. Il termine $n = 0$ è $1$, quindi le somme parziali sono arrotondate con errori vicini a $10^{-16}$. Il risultato è vicino a $2 \cdot 10^{-10}$, quindi al più sei cifre sono corrette.
:::

::: solution exr:psum-gauss-small
$G(3) = 1 + 2e^{2\pi i/3} = i\sqrt3$. Per $p = 7$, $\overline\eta = \zeta^6 + \zeta^5 + \zeta^3$. Quindi $\eta + \overline\eta = -1$, la somma di tutte le potenze $\zeta, \dots, \zeta^6$. Nel prodotto $\eta\overline\eta$ tre dei nove termini sono $1$ e gli altri sono $\zeta, \dots, \zeta^6$, ciascuno una volta, quindi $\eta\overline\eta = 3 - 1 = 2$. Quindi $\eta$ è radice di $X^2 + X + 2$, cioè $\eta = \frac{-1 \pm i\sqrt7}{2}$. Ora $\operatorname{Im} \eta = \sin \frac{2\pi}{7} + \sin \frac{4\pi}{7} - \sin \frac\pi7 > 0$, poiché $\sin \frac{2\pi}{7} > \sin \frac\pi7$. Il segno è $+$. I quadrati $n^2$ modulo $7$ per $n = 1, \dots, 6$ sono $1, 4, 2, 2, 4, 1$, quindi $G(7) = 1 + 2\eta = i\sqrt7$. Entrambi sono coerenti con la proposizione, poiché $3$ e $7$ sono congrui a $3$ modulo $4$.
:::

::: solution exr:psum-sine-own
1. $f(\frac n\nu) = A \sin(2\pi n + \varphi) = A \sin \varphi$ per ogni $n$. I campioni mostrano una costante.
2. $f(\frac{n}{2\nu}) = (-1)^n A \sin \varphi$. Le onde con $\varphi$ e $\pi - \varphi$ hanno gli stessi campioni, e sono diverse a meno che $\cos \varphi = 0$. Per $\varphi = 0$ tutti i campioni sono $0$.
3. $f(0) = A \sin \varphi$, e $f(\frac1W) = A \cos \varphi \, \sin \frac{2\pi\nu}{W} + A \sin \varphi \, \cos \frac{2\pi\nu}{W}$. Poiché $0 < \frac{2\pi\nu}{W} < \pi$, il fattore $\sin \frac{2\pi\nu}{W}$ non è $0$, e puoi ricavare $A \cos \varphi$. Allora $f(x) = A \cos \varphi \, \sin 2\pi\nu x + A \sin \varphi \, \cos 2\pi\nu x$.
:::

::: hint exr:psum-poisson-variation
1. Esiste un $y \in [n, n + 1]$ con $|f(y)| \le \int_n^{n+1} |f|$, e $|f(x) - f(y)| \le \int_n^{n+1} |f'|$. La somma delle maggiorazioni è $\lVert f \rVert_1 + \lVert f' \rVert_1$.
2. Scrivi $f(b + n) - f(a + n)$ come integrale di $f'$, somma su $n$, e usa il @thm:fub-tonelli. La variazione è al più $\lVert f' \rVert_1$.
3. $f_{\mathrm{per}}$ è continua a variazione limitata. Applica il @thm:fejr-jordan in $x = 0$ alla sua parte reale e immaginaria.
:::

::: solution exr:psum-theta-hermite
1. Per l'@eq:psum-poisson-zero, $\sum_n f(n) = \sum_k \hat f(k) = \lambda \sum_n f(n)$. Poiché $\lambda \ne 1$, la somma è $0$.
2. Con $\lambda = -1$, $\sum_n n^2 e^{-\pi n^2} = \frac{1}{4\pi} \vartheta(1)$. La serie di $\vartheta$ può essere derivata termine a termine, quindi $\vartheta'(1) = -\pi \sum_n n^2 e^{-\pi n^2} = -\frac14 \vartheta(1)$.
3. Per l'@eq:psum-theta con $t = e^{2u}$, $\varphi(-u) = e^{-u/2} \vartheta(e^{-2u}) = e^{-u/2} e^u \vartheta(e^{2u}) = \varphi(u)$. Quindi $0 = \varphi'(0) = \frac12 \vartheta(1) + 2\vartheta'(1)$.
:::

::: hint exr:psum-lattice-theta
1. Usa il @thm:psum-lattice per $e^{-\pi t|x|^2}$, e $\vartheta_{L^*}(\frac1t) \to 1$ per $t \to 0$.
2. $\operatorname{vol}(L) = 1$, poiché è uguale a $\operatorname{vol}(L^*)$. Estendi la parte 1 a $\operatorname{Re} z > 0$ con il @thm:cif-identity, con $(\sqrt z)^n$ al posto di $t^{n/2}$. Poi usa $\vartheta_L(z + i) = \vartheta_L(z)$.
3. Sia $z_1 = \frac{1}{z + i}$ e $z_2 = \frac{1}{z_1 + i}$. Tre passaggi danno $\vartheta_L(z) = P(z)^n \vartheta_L(z)$ con $P(z) = \sqrt{z + i} \sqrt{z_1 + i} \sqrt{z_2 + i}$. Controlla che $z z_1 z_2 = -i$, quindi $P^2 = i$. $P$ è continua, quindi è costante, e in $z = e^{-\pi i/6}$ vale $(e^{\pi i/12})^3 = e^{\pi i/4}$. Ora prendi $z > 0$, dove $\vartheta_L(z) > 0$. Non prendere il punto fisso: lì $\vartheta_L$ può essere $0$.
:::

::: hint exr:psum-oversampling
1. I due rettangoli valgono $1$ su $[-\frac W2, \frac W2]$ e $\frac{1}{W-1}$ su $[-\frac{W-1}{2}, \frac{W-1}{2}]$.
2. La serie $\frac1W \sum_n f(\frac nW) e_n$ è il prolungamento di $\hat f$ con periodo $W$, per l'@eq:psum-band-series. È $0$ per $\frac12 < |\xi| < W - \frac12$. Quindi il suo prodotto con $\hat\kappa$ è $\hat f$. Applica la trasformata inversa termine a termine.
3. Per $|n| > N \ge 2W|x|$ si ha $|\kappa(x - \frac nW)| \le \frac{C}{n^2}$, ma solo $|\operatorname{sinc}(Wx - n)| \le \frac{C}{|n|}$. Usa la disuguaglianza di Cauchy-Schwarz e l'@eq:psum-sampling-energy.
:::

::: hint exr:psum-zeta-general
1. $\int_0^\infty f(nt) t^{s-1} \, dt = n^{-s} M_f(s)$. La somma e l'integrale si scambiano grazie al @thm:fub-tonelli e al @thm:mct-dominated.
2. Poiché $f$ e $\hat f$ sono pari, $\sum_{n \ge 1} f(nt) = \frac1t \sum_{k \ge 1} \hat f(\frac kt) + \frac{\hat f(0)}{2t} - \frac{f(0)}{2}$. Poni $t = \frac1u$ nell'integrale del primo termine su $(0, 1)$.
3. L'integrale su $(1, \infty)$ è intero in $s$, quindi la formula vale per $\operatorname{Re} s > 0$, $s \ne 1$, per il @thm:cif-identity. Il suo secondo membro non cambia quando si scambiano $f$ e $\hat f$ e $s$ diventa $1 - s$. Per la gaussiana, $M_f(s) = \frac12 \pi^{-s/2} \Gamma(\frac s2)$, e il risultato è $\Lambda(s) = \Lambda(1 - s)$.
:::

::: hint exr:psum-shannon
1. Poni $W = 2F$. Shannon scrive $f$ come integrale sulla banda e legge i suoi campioni come coefficienti di Fourier di $\hat f$ su quell'intervallo. Questo vale per le funzioni a banda limitata in $L^2$. Non vale per l'onda $\sin 2\pi F x$.
2. Le funzioni sono $\sum_{n=1}^{2FT} a_n \operatorname{sinc}(2Fx - n)$ con numeri qualsiasi $a_n$. Usa l'@eq:psum-sampling-energy.
3. Siano $f$ e $f'$ uguali a $0$ nei punti $\frac{2n}{W}$. La trasformata di $f'$ è $2\pi i \xi \hat f(\xi)$. Scrivi entrambe le famiglie di campioni come coefficienti di Fourier su $[0, \frac W2]$, sommando i valori in $\xi$ e in $\xi - \frac W2$. Quindi $\hat f(\xi) + \hat f(\xi - \frac W2) = 0$ e $\xi \hat f(\xi) + (\xi - \frac W2) \hat f(\xi - \frac W2) = 0$ per quasi ogni $\xi \in [0, \frac W2]$. Il determinante di questo sistema è $-\frac W2$.
:::

::: hint exr:psum-jacobi
1. Usa l'@eq:psum-poisson in $x = \frac12$, come nella domanda di controllo della Sezione 7.4.
2. Se $m + n$ è pari, poni $m = a + b$ e $n = a - b$, quindi $m^2 + n^2 = 2a^2 + 2b^2$. Se è dispari, $a$ e $b$ sono entrambi in $\mathbb{Z} + \frac12$. Per $\vartheta_2(t)^2$ uno tra $a$ e $b$ è intero e l'altro è in $\mathbb{Z} + \frac12$.
3. $\vartheta_3^4 - \vartheta_4^4$ è il prodotto tra la somma e la differenza dei quadrati.
:::

::: solution exr:psum-theta-compute
L'errore della prima somma è $2 \sum_{n > N} e^{-\pi n^2 t}$, e quello della seconda è lo stesso con $\frac1t$ e $N'$, moltiplicato per $t^{-1/2}$. Il test `TestThetaTerms` del pacchetto trova i numeri più piccoli:

| $t$ | $N$ | $N'$ | $\vartheta(t)$ |
| --- | --- | --- | --- |
| 0.01 | 26 | 0 | 10.0000000000 |
| 0.1 | 8 | 0 | 3.1622776602 |
| 1 | 2 | 2 | 1.0864348112 |

Per $t = 0.01$ entrambe le somme danno $\vartheta(t) = 10$ e $\sqrt t \, \vartheta(t) = 1$ con nove decimali, la prima con $53$ termini e la seconda con uno.
:::

::: solution exr:psum-lean
Scrivi $\sqrt a$ come potenza $a^{1/2}$ con `Real.sqrt_eq_rpow`, usa la legge, e semplifica $\sqrt a \ne 0$.

```lean
import Mathlib

open Real

theorem sqrt_mul_tsum_exp {a : ℝ} (ha : 0 < a) :
    √a * ∑' n : ℤ, Real.exp (-π * a * (n : ℝ) ^ 2) =
      ∑' n : ℤ, Real.exp (-π / a * (n : ℝ) ^ 2) := by
  have h : √a ≠ 0 := (Real.sqrt_pos.2 ha).ne'
  rw [Real.tsum_exp_neg_mul_int_sq ha, ← Real.sqrt_eq_rpow, ← mul_assoc,
    mul_one_div_cancel h, one_mul]
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
