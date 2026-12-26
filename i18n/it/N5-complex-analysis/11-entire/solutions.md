---
title: Soluzioni
source: content/N5-complex-analysis/11-entire/solutions.md
source_hash: "7991c298"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ent-products
1. Il primo converge per il @thm:ent-product-convergence. Il secondo ha $P_N = \prod_{n \le N} \frac{n}{n + 1} = \frac{1}{N + 1} \to 0$ senza alcun fattore $0$, quindi diverge.
2. Su $|z| \le r$, $\sum r/n^2 < \infty$, quindi si applica il @thm:ent-product-holomorphic. Gli zeri sono i punti $-n^2$, tutti semplici.
3. Per l'@eq:ent-log-derivative, $\frac{F'}{F}(z) = \sum_{n \ge 1} \frac{2z}{z^2 - n^2}$ fuori dagli interi.
:::

::: answer chk:ent-sine
1. Poiché $\sin \pi i = i \sinh \pi$, il prodotto è $\frac{\sinh \pi}{\pi} \approx 3.676$.
2. Sostituisci $z$ con $z/\pi$: $\sin z = z \prod_{n \ge 1} (1 - \frac{z^2}{n^2 \pi^2})$. Per $z = 3\pi$ il fattore con $n = 3$ è $0$.
3. L'errore relativo è vicino a $x^2/N = 12.25/N$, quindi $N \approx 12\,250$.
:::

::: answer chk:ent-weierstrass
1. Qui $E_1(w) = (1 - w) e^{w} = 1 - \frac{w^2}{2} - \frac{w^3}{3} - \cdots$ e $E_2(w) = (1 - w) e^{w + w^2/2}$.
2. Serve $\frac{2(p + 1)}{3} > 1$, quindi $p = 1$.
3. Qui $m = 0$ e il prodotto è vuoto, quindi $f = e^{g}$ per una $g$ intera.
:::

::: answer chk:ent-mittag-leffler
1. La somma $\sum_{n \ge 1} \frac{1}{(z - n)^2}$ funziona. Converge localmente uniformemente lontano dai poli, per confronto con $\sum 1/n^2$.
2. Per $|z| \le r$ e $n \ge 2r$, $|\frac{1}{z - n}| \ge \frac{2}{3n}$, e $\sum \frac{1}{n}$ diverge. I quadrati sono al più $\frac{4}{n^2}$.
3. Scrivi $\tan z = \frac{\sin z}{\cos z}$. I poli sono gli zeri semplici $(k + \frac{1}{2})\pi$, $k \in \mathbb{Z}$, di $\cos z$.
:::

::: answer chk:ent-jensen
1. Il primo membro è $\log |a| + \log \frac{r}{|a|} = \log r$. Sulla circonferenza $|z - a| = \frac{1}{r} |r^2 - \bar a z|$, la funzione armonica $\log |r^2 - \bar a z|$ ha media $2 \log r$. Quindi il secondo membro è $\log r$.
2. Poiché $n$ cresce, $n(r) \le \int_r^{er} \frac{n(t)}{t} \, dt \le \log M(er) - \log |f(0)| \le er$ per l'@eq:ent-jensen-counting.
3. Nella scelta di $R > r$ con $g$ priva di zeri su $D(0, R)$, così che $\log |g|$ sia armonica in un intorno del disco chiuso.
:::

::: answer chk:ent-order
1. Gli ordini sono $1$, $2$ e $2$. Per $\sin(z^2)$, $M(r) \le e^{r^2}$, e in $z = re^{i\pi/4}$ il modulo è $\sinh r^2$.
2. Gli esponenti sono $\frac{1}{2}$, $3$ e $0$.
3. Come nella dimostrazione della @prop:ent-zero-count, $n(r) \log 2 \le \log M(2r) - \log |f(0)| \le 4r^2$.
:::

::: answer chk:ent-hadamard
1. Qui $m = 0$ e $p = 1$, e i fattori per $\pm a$ moltiplicati danno $1 - z^2/a^2$. Per il seno, $g = 0$, quindi $\cos \pi z = \prod_{k \ge 1} \big( 1 - \frac{4z^2}{(2k - 1)^2} \big)$.
2. Allora $f = e^{g}$ con $\deg g \le 1$, che ha ordine $0$ oppure $1$ (@exr:ent-noninteger-proof).
3. È $f(z) = e^{az}$ con $a \ne 0$.
:::

::: answer chk:ent-blaschke
1. Qui $B(z) = e^{i\theta} z \frac{z - 1/2}{1 - z/2}$ con $B'(0) = -\frac{1}{2} e^{i\theta} > 0$, quindi $B(z) = z \frac{1/2 - z}{1 - z/2}$.
2. L'applicazione $B$ è uniformemente continua su $|z| \le R$ per qualche $R > 1$, e $|B| = 1$ sulla circonferenza.
3. Sì, poiché $\sum 2^{-n} = 1 < \infty$: il prodotto di Blaschke @eq:ent-blaschke-infinite con questi zeri.
:::

## Esercizi

::: solution exr:ent-products-converge
1. Scrivi $\frac{n^3 - 1}{n^3 + 1} = \frac{n - 1}{n + 1} \cdot \frac{n^2 + n + 1}{n^2 - n + 1}$. Poiché $n^2 + n + 1 = (n + 1)^2 - (n + 1) + 1$, le seconde frazioni sono telescopici:
$$ \prod_{n=2}^{N} \frac{n - 1}{n + 1} = \frac{1 \cdot 2}{N(N + 1)} , \qquad \prod_{n=2}^{N} \frac{n^2 + n + 1}{n^2 - n + 1} = \frac{N^2 + N + 1}{3} . $$
Il prodotto delle due tende a $\frac{2}{3}$.
2. I moduli $|1 + i/n| = (1 + 1/n^2)^{1/2}$ hanno prodotto convergente. Gli argomenti $\arctan(1/n)$ hanno somma $\infty$, poiché $\arctan(1/n) \ge \frac{1}{2n}$. Quindi i prodotti parziali hanno moduli compresi tra $1$ e $\sqrt{\sinh(\pi)/\pi}$ e girano intorno a $0$ senza limite. Il prodotto diverge.
3. Per $n = 2k$ e $2k + 1$ il prodotto dei due fattori è $1 + \frac{1}{\sqrt{2k}} - \frac{1}{\sqrt{2k + 1}} - \frac{1}{\sqrt{2k(2k + 1)}} = 1 - \frac{1}{2k} + O(k^{-3/2})$. Questi numeri stanno in $(0, 1)$ per $k$ grandi, e la somma di $\frac{1}{2k}$ diverge. Quindi i prodotti parziali tendono a $0$ e il prodotto diverge.
:::

::: solution exr:ent-zeros-order
1. Gli zeri sono $2\pi i k$, $k \in \mathbb{Z}$, tutti semplici, poiché la derivata $e^{z}$ non è $0$. L'ordine è $1$ e $\lambda = 1$.
2. La funzione $\sin w$ si annulla in $w = k\pi$. Quindi $\sin(z^2)$ ha uno zero di ordine $2$ in $0$ e zeri semplici in $\pm \sqrt{k\pi}$ e $\pm i \sqrt{k\pi}$ per $k \ge 1$. L'ordine è $2$ (@sec:ent-order). La somma $\sum_k 4 (k\pi)^{-s/2}$ converge esattamente quando $s > 2$, quindi $\lambda = 2$.
3. La funzione $\cosh \sqrt{z} = \cos(i\sqrt{z})$ si annulla quando $i \sqrt{z} = \pm(k - \frac{1}{2})\pi$, cioè in $z = -((k - \frac{1}{2})\pi)^2$. Gli zeri sono semplici, l'ordine è $\frac{1}{2}$ come per $\cos \sqrt{z}$, e $\lambda = \frac{1}{2}$.
4. Gli zeri sono $2^n$, semplici, e $\lambda = 0$. Su $|z| = r$, $|1 - z/2^n| \le 1 + r/2^n$. Per gli $n$ con $2^n \le r$, ce ne sono al più $\log_2 r + 1$, $\log(1 + r/2^n) \le \log 2r$. Per gli altri $n$, $\log(1 + r/2^n) \le r/2^n$ e la loro somma è al più $2$. Quindi $\log M(r) \le (\log_2 r + 1) \log 2r + 2 \le C (\log r)^2$ e l'ordine è $0$.
:::

::: solution exr:ent-jensen-polynomial
Qui $p = (z - 1)(z - 2)$ e $p(0) = 2$. Per $r = \frac{3}{2}$, il primo membro dell'@eq:ent-jensen è $\log 2 + \log \frac{3}{2} = \log 3$. Il secondo membro è la media di $\log |z - 1|$ più la media di $\log |z - 2|$, cioè $\log \frac{3}{2} + \log 2 = \log 3$. Per $r = 3$ entrambi gli zeri sono interni, e i due membri sono $\log 2 + \log 3 + \log \frac{3}{2} = \log 9$ e $\log 3 + \log 3 = \log 9$.

Il fatto: per $|a| > r$ la funzione $z - a$ non ha zeri nel disco chiuso, e l'@eq:ent-jensen dà la media $\log |a|$. Per $0 < |a| < r$ dà $\log |a| + \log \frac{r}{|a|} = \log r$. Per $a = 0$, $\log |z| = \log r$ sulla circonferenza.
:::

::: solution exr:ent-dyadic
Il prodotto converge su $\mathbb{D}$ poiché $\sum |z|^{2^n} < \infty$. Per induzione, $(1 - z) \prod_{n = 0}^{N - 1} (1 + z^{2^n}) = 1 - z^{2^N}$: moltiplica $1 - z^{2^{N}}$ per $1 + z^{2^{N}}$. Quando $N \to \infty$, $z^{2^N} \to 0$. Sviluppando il prodotto parziale si ottiene $\sum z^{k}$ sui valori di $k$ che sono somma di potenze distinte $2^n$ con $n < N$. La formula afferma che ogni $k \ge 0$ è una somma di questo tipo in un unico modo: ogni intero ha una sola espansione binaria.
:::

::: solution exr:ent-cos-product
1. Per l'@eq:ent-sine-product con $2z$, si ha $\sin 2\pi z = 2\pi z \prod_{m \ge 1} (1 - 4z^2/m^2)$. Prendi il prodotto parziale fino a $m = 2N$ e dividilo nei fattori con $m = 2k$ pari, che danno i fattori $1 - z^2/k^2$, e in quelli con $m = 2k - 1$ dispari. Per $N \to \infty$, la parte pari tende a $\frac{\sin \pi z}{\pi z}$. Quindi per $z$ non intero la parte dispari tende a $\frac{\sin 2\pi z}{2 \sin \pi z} = \cos \pi z$. Negli interi l'uguaglianza vale per continuità, per il @thm:ent-product-holomorphic.
2. Il coefficiente di $z^2$ a destra è $-4 \sum_k \frac{1}{(2k - 1)^2}$, come per il seno nella @sec:ent-sine. A sinistra è $-\frac{\pi^2}{2}$. Quindi la somma è $\frac{\pi^2}{8}$.
3. Per l'@eq:ent-log-derivative, $-\pi \tan \pi z = \sum_k \frac{-8z/(2k - 1)^2}{1 - 4z^2/(2k - 1)^2}$. Quindi $\pi \tan \pi z = \sum_{k \ge 1} \frac{8z}{(2k - 1)^2 - 4z^2}$.
:::

::: solution exr:ent-order-sum-product
1. Sia $\lambda > \max(\rho_f, \rho_g)$ e $\rho_f, \rho_g < \mu < \lambda$. Per $r$ grande, $M_{fg}(r) \le M_f(r) M_g(r) \le e^{2r^{\mu}} \le e^{r^{\lambda}}$, e $M_{f + g}(r) \le 2e^{r^{\mu}} \le e^{r^{\lambda}}$.
2. Sia $\rho_f > \rho_g$. Allora $f = (f + g) + (-g)$, e il punto 1 dà $\rho_f \le \max(\rho_{f+g}, \rho_g)$. Poiché $\rho_f > \rho_g$, questo significa $\rho_{f + g} \ge \rho_f$. Con il punto 1, $\rho_{f+g} = \rho_f$.
3. Per le stime di Cauchy (@thm:cif-estimates) sulla circonferenza di raggio $1$ centrata in $z$, si ha $|f'(z)| \le M_f(r + 1)$ per $|z| = r$. Poiché $e^{(r + 1)^{\mu}} \le e^{r^{\lambda}}$ per $\mu < \lambda$ e $r$ grande, $f'$ ha ordine al più $\rho_f$. Viceversa $|f(z)| \le |f(0)| + r M_{f'}(r)$, quindi $f$ ha ordine al più $\rho_{f'}$.
4. Prendi $f = e^{z}$ e $g = 1 - e^{z}$. Allora $f + g = 1$ ha ordine $0$.
:::

::: solution exr:ent-blaschke-two
1. Qui $B(z) = e^{i\theta} \frac{(z - 1/2)(z + 1/2)}{(1 - z/2)(1 + z/2)} = e^{i\theta} \frac{z^2 - 1/4}{1 - z^2/4}$. In $0$ il valore è $-\frac{1}{4} e^{i\theta}$, quindi $e^{i\theta} = -1$ e $B(z) = \frac{1/4 - z^2}{1 - z^2/4}$.
2. Abbiamo $B(z) = \varphi(z^2)$ con $\varphi(w) = \frac{1/4 - w}{1 - w/4} = -\varphi_{1/4}(w)$, un automorfismo del disco.
3. La derivata è $B'(z) = 2z \varphi'(z^2)$ e $\varphi'$ non ha zeri. Quindi $B' = 0$ solo in $z = 0$. Ogni $w \ne \frac{1}{4}$ in $\mathbb{D}$ è assunto in due punti $\pm z$, e $w = \frac{1}{4}$ solo in $0$, come valore doppio. In entrambi i casi la conta con l'ordine è $2$.
:::

::: solution exr:ent-sinh-product
1. Come nel @chk:ent-sine, $\prod (1 + 1/n^2) = \frac{\sinh \pi}{\pi} \approx 3.676$.
2. Con $z = ix$, $\sinh \pi x = \pi x \prod (1 + x^2/n^2)$ per $x$ reale, con fattori positivi per $x > 0$. Prendi i logaritmi e deriva termine a termine, come nell'@eq:ent-log-derivative: $\pi \coth \pi x = \frac{1}{x} + \sum_n \frac{2x}{n^2 + x^2}$. Quindi
$$ \sum_{n \ge 1} \frac{1}{n^2 + x^2} = \frac{\pi x \coth \pi x - 1}{2x^2} . $$
3. Poiché $\pi x \coth \pi x = 1 + \frac{\pi^2 x^2}{3} + O(x^4)$, il limite è $\frac{\pi^2}{6} = \sum 1/n^2$. La serie converge uniformemente in $x$, quindi il limite può essere preso termine a termine, e questo dà una terza dimostrazione della @prop:res-basel.
:::

::: solution exr:ent-gamma-preview
1. I fattori sono $E_1(-z/n)$. Poiché $\sum 1/n^2 < \infty$, si applica il @thm:ent-weierstrass con $p_n = 1$. Poiché $\sum 1/n = \infty$, il genere è $1$. Gli zeri sono $0$ e $-n$, tutti semplici.
2. Abbiamo $G(z) G(-z) = -z^2 \prod (1 + z/n)(1 - z/n) e^{-z/n} e^{z/n} = -z^2 \prod (1 - z^2/n^2) = -\frac{z \sin \pi z}{\pi}$.
3. Gli zeri di $G(z - 1)$ sono i punti con $z - 1 \in \{0, -1, -2, \dots\}$, cioè $1, 0, -1, \dots$, tutti semplici. La funzione $(z - 1) G(z)$ ha gli stessi zeri semplici. Quindi il quoziente ha singolarità eliminabili e nessuno zero.
:::

::: solution exr:ent-compute-sine
1. Gli errori $|P_N(z) - \sin \pi z|$ sono:

| $z$ | $N = 10$ | $N = 100$ | $N = 1000$ | $N = 10^4$ |
|---|---|---|---|---|
| $0.5$ | $0.0241$ | $0.00249$ | $2.50 \cdot 10^{-4}$ | $2.50 \cdot 10^{-5}$ |
| $2.5$ | $0.823$ | $0.0642$ | $0.00627$ | $6.25 \cdot 10^{-4}$ |
| $0.5 + i$ | $1.33$ | $0.144$ | $0.0145$ | $0.00145$ |

2. Qui $|\sin \pi z|$ vale $1$, $1$ e $\cosh \pi = 11.59$. Quindi $N$ volte l'errore relativo è $0.25$, $6.25$ e $1.25$ per $N = 10^4$, che sono i valori di $|z|^2$.
3. Con il fattore $e^{-z^2/N}$ gli errori per $N = 100$, $1000$ e $10^4$ diventano $1.24 \cdot 10^{-5}$, $1.25 \cdot 10^{-7}$ e $1.25 \cdot 10^{-9}$ in $z = 0.5$, e $7.2 \cdot 10^{-4}$, $7.2 \cdot 10^{-6}$ e $7.2 \cdot 10^{-8}$ in $z = 0.5 + i$. Decrescono come $N^{-2}$ invece che come $N^{-1}$. Il motivo è $\sum_{n > N} n^{-2} = \frac{1}{N} - \frac{1}{2N^2} + O(N^{-3})$.
:::

::: solution exr:ent-lean-euler
Il primo enunciato è il teorema di Mathlib. Per il secondo, riscrivi $\pi \cdot \frac{1}{2}$ come il numero reale $\pi/2$ e usa $\sin(\pi/2) = 1$. Il file è stato verificato con `lake env lean` con il Mathlib del progetto.

```lean
import Mathlib

open Filter Topology

/-- Euler's product for the sine, as Mathlib states it. -/
example (z : ℂ) :
    Tendsto (fun n : ℕ => Real.pi * z * ∏ j ∈ Finset.range n, (1 - z ^ 2 / ((j : ℂ) + 1) ^ 2))
      atTop (𝓝 (Complex.sin (Real.pi * z))) :=
  Complex.tendsto_euler_sin_prod z

/-- At z = 1/2 the partial products tend to sin (π/2) = 1. -/
example :
    Tendsto (fun n : ℕ => Real.pi * (1 / 2 : ℂ) *
        ∏ j ∈ Finset.range n, (1 - (1 / 2 : ℂ) ^ 2 / ((j : ℂ) + 1) ^ 2))
      atTop (𝓝 1) := by
  have h := Complex.tendsto_euler_sin_prod (1 / 2 : ℂ)
  have hs : Complex.sin (Real.pi * (1 / 2 : ℂ)) = 1 := by
    rw [show (Real.pi : ℂ) * (1 / 2 : ℂ) = (Real.pi / 2 : ℝ) by push_cast; ring]
    rw [← Complex.ofReal_sin, Real.sin_pi_div_two]
    simp
  rwa [hs] at h
```
:::

::: solution exr:ent-weierstrass-proof
1. Per $|z| \le r$, $\sum_n (r/|a_n|)^{p + 1} = r^{p + 1} \sum_n |a_n|^{-(p + 1)} < \infty$.
2. Per ogni $k$, $(\log(n + 1))^{-k} \ge \frac{1}{n}$ per $n$ sufficientemente grande, quindi $\sum (r/\log(n + 1))^{k}$ diverge per $r = 1$. Con $p_n = n - 1$, una volta che $\log(n + 1) \ge 2r$ il termine è $(r/\log(n + 1))^{n} \le 2^{-n}$.
3. Elenca il punto $\sqrt{n}$ esattamente $n$ volte. Allora la somma di $|a|^{-(p + 1)}$ lungo l'elenco è $\sum_n n \cdot n^{-(p + 1)/2}$, che converge quando $\frac{p + 1}{2} - 1 > 1$, cioè $p \ge 4$. Quindi $\prod_{n \ge 1} E_4(z/\sqrt{n})^{n}$ è una funzione di questo tipo.
:::

::: solution exr:ent-mittag-leffler-proof
1. I punti con $\max(|m|, |n|) = k$ stanno sul bordo di un quadrato e sono $8k$, con $k \le |\omega| \le \sqrt{2} k$. Quindi $\sum_{\omega \ne 0} |\omega|^{-s}$ è compreso tra $\sum_k 8k (\sqrt{2} k)^{-s}$ e $\sum_k 8k \cdot k^{-s}$. Entrambe convergono esattamente quando $s > 2$.
2. Per $|z| \le r$ e $|\omega| \ge 2r$,
$$ \Big| \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \Big| = \frac{|z| \, |2\omega - z|}{|\omega|^2 |z - \omega|^2} \le \frac{r \cdot 3|\omega|}{|\omega|^2 \cdot |\omega|^2/4} = \frac{12 r}{|\omega|^3} . $$
Per il punto 1 con $s = 3$ e il criterio di Weierstrass, la serie converge uniformemente su $|z| \le r$ a meno di un numero finito di termini, come nella dimostrazione del @thm:ent-mittag-leffler. Il polinomio $q$ per il polo $\omega$ è la costante $\frac{1}{\omega^2}$, il primo termine di Taylor di $\frac{1}{(z - \omega)^2}$ in $0$. Il Capitolo 13 studia questa funzione.
3. Per $z$ fisso e $|\omega|$ grande, $|z - \omega| \le 2|\omega|$, quindi $\frac{1}{|z - \omega|^2} \ge \frac{1}{4|\omega|^2}$, e $\sum |\omega|^{-2} = \infty$ per il punto 1.
:::

::: solution exr:ent-jensen-proof
1. Per $r < 1$ la funzione $1 - z$ non ha zeri in $\bar D(0, r)$, quindi l'@eq:ent-jensen dà $\int_0^{2\pi} \log |1 - re^{it}| \, dt = 0$. Per $\frac{1}{2} \le r \le 1$, $|1 - re^{it}|^2 = (1 - r)^2 + 4r \sin^2 \frac{t}{2} \ge 2 \sin^2 \frac{t}{2}$, e $|1 - re^{it}| \le 2$. Dunque $|\log |1 - re^{it}|| \le \log 2 + |\log(\sqrt{2} |\sin \frac{t}{2}|)|$, funzione integrabile. Per la convergenza dominata l'integrale per $r = 1$ è $0$.
2. Siano $b_1, \dots, b_k$ gli zeri sulla circonferenza, e $f = g \prod_j (z - b_j)$. Applica l'@eq:ent-jensen a $g$. Per il punto 1, dopo un cambio di scala, la media di $\log |re^{it} - b_j|$ è $\log r = \log |b_j|$. Dunque aggiungere $\sum_j \log |z - b_j|$ aggiunge $k \log r$ a entrambi i membri, e gli zeri $b_j$ aggiungono i termini $\log(r/|b_j|) = 0$.
3. Scrivi $f(z) = c \prod_k (z - a_k)$. La media di $\log |f|$ è $\log |c| + \sum_k \log \max(r, |a_k|)$, per il fatto dell'@exr:ent-jensen-polynomial, che il punto 1 estende al caso $|a_k| = r$. Il valore $\log |f(0)|$ è $\log |c| + \sum_k \log |a_k|$. La differenza è $\sum_{|a_k| < r} \log \frac{r}{|a_k|}$.
:::

::: solution exr:ent-noninteger-proof
1. Sia $g(z) = c z^d + \cdots$ con $c \ne 0$ e $d \ge 1$. Su $|z| = r$ si ha $|P e^{g}| \le C r^k e^{|c| r^d + C r^{d-1}}$, quindi l'ordine è al più $d$. Scrivi $c = |c| e^{i\alpha}$ e prendi $z = re^{-i\alpha/d}$. Allora $\operatorname{Re} g(z) \ge |c| r^d - C r^{d - 1}$ e $|P(z)| \ge \delta > 0$ per $r$ sufficientemente grande. Dunque $M(r) \ge \delta e^{|c| r^d/2}$ e l'ordine è almeno $d$. Per $d = 0$ la funzione è un polinomio, di ordine $0$.
2. Sia $f$ con un numero finito di zeri. Nell'@eq:ent-hadamard il prodotto è finito e ogni $E_p(z/a_n)$ è $1 - z/a_n$ moltiplicato per $e$ elevato a un polinomio di grado al più $p$. Quindi $f = P e^{h}$ con un polinomio $P$ e un polinomio $h$. Per il punto 1 l'ordine di $f$ è $\deg h$, un numero intero. Per $w \in \mathbb{C}$, la funzione $f - w$ ha lo stesso ordine $\rho$ per l'@exr:ent-order-sum-product, poiché una costante ha ordine $0 < \rho$. Quindi $f - w$ ha infiniti zeri.
3. L'equazione $\cos w = 2$ vale esattamente quando $w = \pm i \operatorname{arccosh} 2 + 2\pi k$ con $k \in \mathbb{Z}$, e $\operatorname{arccosh} 2 = \log(2 + \sqrt{3}) \approx 1.317$. Poiché $\cos \sqrt{z}$ dipende solo da $z = w^2$, le soluzioni sono $z_k = (2\pi k + 1.317 i)^2$ per $k \in \mathbb{Z}$, una per ogni $k$. Sono infinite, come afferma il @cor:ent-noninteger-order.
:::

::: solution exr:ent-hadamard-borel
1. Supponi dapprima $g(0) = 0$ e poni $A = A(R)$. La media di $\operatorname{Re} g$ su $|z| = R$ è $0$, quindi $A \ge 0$, e $A = 0$ solo se $g = 0$. Sia $A > 0$. Dove $\operatorname{Re} g \le A$, il punto $g$ è vicino a $0$ almeno quanto a $2A$, quindi $h = g/(2A - g)$ manda $D(0, R)$ in $\bar{\mathbb{D}}$, con $h(0) = 0$. Per il lemma di Schwarz (@thm:conf-schwarz-lemma) su $D(0, R)$, si ha $|h(z)| \le r/R$ per $|z| = r$. Allora $g = 2Ah/(1 + h)$ dà $|g| \le \frac{2A r/R}{1 - r/R} = \frac{2Ar}{R - r}$. Per una $g$ qualsiasi, applica questo a $g - g(0)$, la cui parte reale è al più $A + |g(0)|$ su $|z| = R$. Si ottiene $|g| \le \frac{2r(A + |g(0)|)}{R - r} + |g(0)|$, che è la stima richiesta.
2. In sintesi: $|E_p(w)| \ge e^{-c|w|^{p+1}}$ per $|w| \le \frac{1}{2}$, e $|E_p(w)| \ge |1 - w| e^{-c|w|^{p}}$ per $|w| \ge \frac{1}{2}$. Dividi il prodotto nei fattori con $|a_n| \le 2r$ e negli altri. Fuori dai dischi $D(a_n, |a_n|^{-(\rho + \varepsilon)})$ si ha $|1 - z/a_n| \ge |a_n|^{-1 - \rho - \varepsilon}$. La somma di questi raggi è finita, quindi esistono circonferenze $|z| = r$ che li evitano per una successione $r \to \infty$. Riunendo le stime con la @prop:ent-zero-count si ottiene $\log |P| \ge -r^{\rho + 2\varepsilon}$ su tali circonferenze.
3. Il quoziente $f/P$ è intero e senza zeri, quindi $f/P = e^{g}$. Sulle circonferenze del punto 2, $\operatorname{Re} g = \log |f| - \log |P| \le 2r^{\rho + 2\varepsilon}$. Per il principio del massimo per la funzione armonica $\operatorname{Re} g$, la stessa stima vale sul disco. Il punto 1 con $R = 2r$ dà $|g(z)| \le C r^{\rho + 2\varepsilon}$ su $|z| = r$. Per le stime di Cauchy, il coefficiente di Taylor $c_k$ di $g$ soddisfa $|c_k| \le C r^{\rho + 2\varepsilon - k} \to 0$ per $k > \rho + 2\varepsilon$. Con $\rho + 2\varepsilon < p + 1$ questo dà $\deg g \le p$.
:::

::: solution exr:ent-quotient-region
1. In caso contrario esistono $\delta > 0$ e infiniti $n$ tali che $\operatorname{dist}(b_n, \mathbb{C} \setminus U) \ge \delta$. Questi $b_n$ appartengono all'insieme dei punti di $\bar U$ a distanza almeno $\delta$ da $\mathbb{C} \setminus U$. Tale insieme è compatto, poiché $U$ è limitato, e contenuto in $U$. Dunque i poli avrebbero un punto di accumulazione in $U$, e questo è impossibile.
2. Sia $K \subseteq U$ compatto e $\eta = \operatorname{dist}(K, \mathbb{C} \setminus U) > 0$. Per $n$ grande, $|b_n - c_n| \le \eta/2$, e per $z \in K$ si ha $|z - c_n| \ge \eta$. Quindi $w_n = \frac{b_n - c_n}{z - c_n}$ soddisfa $|w_n| \le \frac{1}{2}$, e per la @prop:ent-elementary-bound vale $|1 - E_n(w_n)| \le 2^{-n-1}$. Ciascun fattore è olomorfo su $U$, poiché $c_n \notin U$. Per il @thm:ent-product-holomorphic il prodotto converge localmente uniformemente su $U$. Il fattore $n$ si annulla quando $w_n = 1$, cioè in $z = b_n$, e lo zero è semplice.
3. Sia $h$ il prodotto e $g = fh$. Come nella dimostrazione del @thm:ent-quotient, $g$ ha singolarità eliminabili nei poli di $f$, quindi $g$ è olomorfa su $U$ e $f = g/h$.
:::
