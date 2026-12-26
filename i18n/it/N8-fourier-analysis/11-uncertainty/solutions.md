---
title: Soluzioni
source: content/N8-fourier-analysis/11-uncertainty/solutions.md
source_hash: "14d38f2e"
translator: agent
reviewed_by: ""
---

## Controlla se hai capito

::: answer chk:uncp-examples
1. Un numero finito. L'estensione $F$ è intera e non è identicamente $0$, quindi i suoi zeri non hanno punti di accumulazione. Qui sono gli interi non nulli.
2. $\frac2T = 2 \cdot 10^6$ Hz, cioè $2$ MHz.
3. No. Gli zeri di $\hat f$ avrebbero punti di accumulazione, quindi la parte 2 della @prop:uncp-compact-support dà $f = 0$.
:::

::: answer chk:uncp-heisenberg
1. $\Delta(f)$ si dimezza e $\Delta(\hat f)$ raddoppia. Il prodotto resta invariato.
2. Entrambi valgono $\frac{1}{2\sqrt\pi} = 0.2821$, per la @prop:uncp-equality con $a = 1$.
3. Il prodotto delle due norme sarebbe al più $\frac{1}{20} \lVert f \rVert^2$, e $\frac{1}{20} < \frac{1}{4\pi}$.
:::

::: answer chk:uncp-oscillator
1. $2\pi(2 \cdot 3 + 1) = 14\pi$.
2. $D C h_0 = C D h_0 + \frac1\pi h_0 = \frac1\pi h_0$, poiché $D h_0 = 0$.
3. Per i multipli di $e^{-\pi x^2}$, per la parte 3 della @prop:uncp-oscillator.
:::

::: answer chk:uncp-hardy
1. No. Qui $a = b = \frac4\pi$, quindi $ab = \frac{16}{\pi^2} > 1$.
2. Lì $\theta = \pi$, quindi si applica per $\rho < 1$.
3. Si perde $|G| \le K$ sull'asse reale negativo. La dimostrazione allora non funziona nel secondo e nel terzo quadrante.
:::

::: answer chk:uncp-paley-wiener
1. $\cos^2 \pi z = \frac12(1 + \cos 2\pi z)$ ha tipo $2\pi$, e non un tipo minore per la sua crescita sull'asse immaginario.
2. La sua estensione $e^{-\pi z^2}$ ha modulo $e^{\pi y^2}$ in $z = iy$. Questa funzione cresce più in fretta di $e^{\alpha y}$ per ogni $\alpha$.
3. Non appartiene a $L^2(\mathbb{R})$. La sua trasformata è una somma di due delta (@prop:tdis-delta-transform), e vale la versione per le distribuzioni.
:::

::: answer chk:uncp-finite
1. Le funzioni nulle in tutti i punti tranne uno $j_0$. Allora $\hat f(k) = \frac1N f(j_0) e^{-2\pi i j_0 k/N}$ non è mai $0$, quindi il supporto di $\hat f$ è tutto il gruppo.
2. No, poiché $3 \cdot 3 = 9 < 12$.
3. La condizione $2 \cdot 10 \cdot m < 1000$ ammette $m \le 49$.
:::

::: answer chk:uncp-gabor
1. $V_g f(x, \xi)$ è la trasformata di $g(t - x)$ in $\xi - \nu$, quindi $|V_g f(x, \xi)|^2 = \sqrt2 \, e^{-2\pi (\xi - \nu)^2}$ per ogni $x$.
2. $|V_g u(x, \xi)| = |V_g f(x - 5, \xi)|$, per il cambio di variabile $t \to t + 5$.
3. Non sono una base ortonormale. Per $m = 0$, $\int_0^1 e^{\pi i t} \, dt = \frac{2i}{\pi} \ne 0$, quindi le funzioni con $n = 0$ e $n = 1$ non sono ortogonali. Inoltre le frequenze sono $\frac n2$, non $n$, quindi il reticolo non è quello del teorema.
:::

## Soluzioni

::: solution exr:uncp-moved
Le medie sono $\mu(f) = 3$ e $\mu(\hat f) = 5$, e le due dispersioni valgono entrambe $\frac{1}{2\sqrt\pi}$. Quindi l'@eq:uncp-heisenberg-spread è un'uguaglianza. Per l'altra forma, $\lVert xf \rVert^2 = (9 + \frac{1}{4\pi}) \lVert f \rVert^2$ e $\lVert \xi \hat f \rVert^2 = (25 + \frac{1}{4\pi}) \lVert f \rVert^2$, perché il secondo momento è la varianza più il quadrato della media. Il secondo membro dell'@eq:uncp-heisenberg è $189.6 \, \lVert f \rVert^2$.
:::

::: solution exr:uncp-box
$\hat f(\xi) = \int_{-1}^1 e^{-2\pi i x \xi} \, dx = \frac{\sin 2\pi \xi}{\pi \xi}$, con valore $2$ in $0$. La serie di potenze del $\sin$ mostra che $\frac{\sin 2\pi z}{\pi z}$ è intera. Per la @prop:uncp-compact-support con $R = 1$ ha tipo $2\pi$. Nessun tipo minore va bene, poiché il suo valore in $iy$ è $\frac{\sinh 2\pi y}{\pi y}$. Gli zeri sono $\frac k2$ con $k \in \mathbb{Z}$, $k \ne 0$.
:::

::: solution exr:uncp-evens
I numeri pari sono il sottogruppo con $d = 2$, quindi per la @prop:uncp-subgroups vale $\hat f \ne 0$ esattamente sui multipli di $4$, cioè su $\{0, 4\}$. Il prodotto è $4 \cdot 2 = 8$. Per $\{0, 1\}$, $\hat f(k) = \frac18 (1 + e^{-2\pi i k/8})$ è $0$ solo per $k = 4$. Il prodotto è $2 \cdot 7 = 14$.
:::

::: solution exr:uncp-triangle
$\lVert f \rVert^2 = 2 \int_0^1 (1 - x)^2 \, dx = \frac23$ e $\lVert xf \rVert^2 = 2 \int_0^1 x^2 (1 - x)^2 \, dx = \frac{1}{15}$. Qui $\hat f(\xi) = \big(\frac{\sin \pi\xi}{\pi\xi}\big)^2$, quindi $\xi\hat f \in L^2(\mathbb{R})$ e si applica il @lem:uncp-derivative. La derivata vale $\pm 1$ su $(-1, 1)$, quindi $\lVert f' \rVert^2 = 2$. Entrambe le medie sono $0$, poiché $f$ è pari. Quindi
$$ \Delta(f) \Delta(\hat f) = \frac32 \cdot \frac{1}{\sqrt{15}} \cdot \frac{\sqrt2}{2\pi} = \frac{1}{4\pi} \cdot 3 \sqrt{\frac{2}{15}} = \frac{1}{4\pi} \sqrt{\frac65} . $$
:::

::: solution exr:uncp-hermite-spread
Per l'@eq:uncp-ladder, $x h_n = \frac12 (C + D) h_n$ e $h_n' = \pi (D - C) h_n$. Poiché $\lVert h_n \rVert^2 = 2^{n - 1/2} n!$, vale $\lVert h_{n+1} \rVert^2 = 2(n + 1) \lVert h_n \rVert^2$. Quindi
$$ \lVert C h_n \rVert^2 = \frac{1}{2\pi} \lVert h_{n+1} \rVert^2 = \frac{n + 1}{\pi} \lVert h_n \rVert^2 , \qquad \lVert D h_n \rVert^2 = \frac{4n^2}{2\pi} \lVert h_{n-1} \rVert^2 = \frac n\pi \lVert h_n \rVert^2 . $$
$C h_n$ e $D h_n$ sono ortogonali, essendo multipli di $h_{n+1}$ e $h_{n-1}$. Quindi $\lVert x h_n \rVert^2 = \frac{2n + 1}{4\pi} \lVert h_n \rVert^2$ e $\lVert h_n' \rVert^2 = \pi (2n + 1) \lVert h_n \rVert^2$, e questo dà $\lVert \xi \hat h_n \rVert^2 = \frac{2n+1}{4\pi} \lVert h_n \rVert^2$. Le medie sono $0$, poiché $|h_n|$ e $|\hat h_n|$ sono pari.
:::

::: solution exr:uncp-type
1. Usa l'@eq:uncp-type per $F$ e $G$ con $\frac\varepsilon2$ e moltiplica. Per $F'$, la stima di Cauchy sulla circonferenza di raggio $1$ intorno a $z$ (@thm:cif-estimates) dà $|F'(z)| \le K_\varepsilon e^{(\sigma + \varepsilon)(|z| + 1)}$.
2. $F(z) = \big( \frac{\sin \pi z}{\pi z} \big)^n$ ha tipo $n\pi$ per la parte 1, e appartiene a $L^2(\mathbb{R})$. Quindi funziona $M = \frac n2$, per il @thm:uncp-paley-wiener. Un $M$ minore darebbe un tipo minore di $n\pi$. Invece $F(iy) = \big( \frac{\sinh \pi y}{\pi y} \big)^n$ cresce come $e^{n \pi y}$ diviso per una potenza di $y$.
:::

::: solution exr:uncp-dimension
Come nell'@eq:uncp-parts, l'integrazione per parti in $x_j$ dà $\lVert f \rVert_2^2 \le 2 \lVert x_j f \rVert_2 \lVert \partial_j f \rVert_2$ per ogni $j$. Somma le $n$ disuguaglianze e usa la disuguaglianza di Cauchy-Schwarz per la somma:
$$ n \lVert f \rVert_2^2 \le 2 \Big( \sum_j \lVert x_j f \rVert_2^2 \Big)^{1/2} \Big( \sum_j \lVert \partial_j f \rVert_2^2 \Big)^{1/2} = 2 \, \lVert |x| f \rVert_2 \cdot 2\pi \, \lVert |\xi| \hat f \rVert_2 . $$
Per $f = e^{-\pi |x|^2}$, $\lVert x_j f \rVert_2^2 = \frac{1}{4\pi} \lVert f \rVert_2^2$, quindi entrambe le norme nel secondo membro della tesi valgono $\sqrt{\frac{n}{4\pi}} \, \lVert f \rVert_2$.
:::

::: solution exr:uncp-recovery
1. Qui $2nm = 2 \cdot 2 \cdot 2 = 8 < 12$, quindi si applica il ragionamento della Sezione 11.6.
2. Prendi $f_1 = \mathbf{1}_{\{0, 3\}}$ e $f_2 = -\mathbf{1}_{\{6, 9\}}$. La differenza è l'indicatrice del sottogruppo $\{0, 3, 6, 9\}$, e la sua trasformata ha supporto $\{0, 4, 8\}$. Quindi con $m = 3$ valori persi, dove $2nm = 12$, il segnale non è determinato.
:::

::: solution exr:uncp-window
Come nell'@ex:uncp-chirp, ora con $z = a - ic$. Qui $|z| = \sqrt{a^2 + c^2}$ e $\operatorname{Re} \frac1z = \frac{a}{a^2 + c^2}$, quindi
$$ |V_g f(x, \xi)|^2 = \sqrt{\frac{2a}{a^2 + c^2}} \; \exp\!\Big( {-\frac{2\pi a (\xi - cx)^2}{a^2 + c^2}} \Big) . $$
Il quadrato dell'ampiezza della banda è proporzionale a $\frac{a^2 + c^2}{a} = a + \frac{c^2}{a}$. Questa somma è minima per $a = c$. Un chirp veloce richiede una finestra corta.
:::

::: solution exr:uncp-heisenberg-hermite
Sia $\lambda_n = 2\pi(2n + 1)$. Poiché $\langle e_n, A f \rangle = \langle A e_n, f \rangle = \lambda_n \langle e_n, f \rangle$, l'identità di Parseval per la base $(e_n)$ dà
$$ \langle f, A f \rangle = \sum_{n \ge m} \lambda_n |\langle e_n, f \rangle|^2 \ge \lambda_m \sum_{n \ge m} |\langle e_n, f \rangle|^2 = \lambda_m \lVert f \rVert^2 . $$
Dividi per $4\pi^2$ e usa l'@eq:uncp-energy. L'uguaglianza vale esattamente quando tutti i coefficienti con $n > m$ sono $0$, cioè per i multipli di $h_m$. Per $m = 0$ e con il fattore di scala della Sezione 11.3 questo è il @thm:uncp-heisenberg per le funzioni di Schwartz.
:::

::: solution exr:uncp-donoho-equality
Sia $S = \operatorname{supp} f$ e $T = \operatorname{supp} \hat f$. Trasla e modula $f$ in modo che $0 \in S$ e $0 \in T$. L'uguaglianza nell'@eq:uncp-donoho-stark obbliga all'uguaglianza in entrambe le stime della dimostrazione, quindi
$$ \max |f| = |T| \max |\hat f| , \qquad \max |\hat f| = \tfrac1N |S| \max |f| . $$
La seconda uguaglianza vale in un certo $k$, quindi tutti i termini $|f(j)|$, $j \in S$, sono uguali a $\max |f|$. Allora per ogni $j \in S$ vale $|\sum_{k \in T} \hat f(k) e^{2\pi i jk/N}| = |T| \max |\hat f|$. Quindi tutti i termini di questa somma sono uguali, per ogni $j \in S$. Per $j = 0$ questo dice che $\hat f$ è costante e vale $c$ su $T$. Per $j \in S$, il confronto con $k = 0$ dà $e^{2\pi i jk/N} = 1$ per ogni $k \in T$. Quindi $f(j) = c|T|$ per $j \in S$, e $f$ è un multiplo di $\mathbf{1}_S$.

Sia $H = \{0, d, \dots, N - d\}$ il sottogruppo generato da $S$. Allora $dk$ è divisibile per $N$ per ogni $k \in T$, quindi $|T| \le d$. Con $|S| \le |H| = \frac Nd$ e $|S| |T| = N$ ottieni $S = H$.
:::

::: solution exr:uncp-benedicks
Sia $P = \{f \ne 0\}$ e $Q = \{\hat f \ne 0\}$. Per la parte 1 sostituisci $f(x)$ con $f(sx)$ con $s$ grande. La misura di $P$ si divide per $s$, mentre quella di $Q$ resta finita.

Per la parte 2, $\int_0^1 \sum_k \mathbf{1}_Q(\xi + k) \, d\xi = m(Q) < \infty$. Quindi per quasi ogni $\xi$ solo un numero finito di $k$ ha $\hat f(\xi + k) \ne 0$. Fissa un $\xi$ di questo tipo. La funzione $f(x) e^{-2\pi i x \xi}$ ha trasformata $\hat f(\cdot + \xi)$. Per la @prop:psum-periodization-coefficients la sua periodizzazione $p$ è integrabile su $[0, 1]$ e ha coefficienti di Fourier $\hat f(\xi + k)$. Quindi $p$ è quasi ovunque un polinomio trigonometrico, per l'unicità dei coefficienti di Fourier. L'insieme degli $x \in [0, 1)$ con $x + k \in P$ per qualche $k$ ha misura al più $m(P) < 1$, e altrove $p = 0$. Un polinomio trigonometrico non identicamente nullo ha un numero finito di zeri in $[0, 1)$. Quindi $p = 0$, e $\hat f(\xi + k) = 0$ per ogni $k$. Questo vale per quasi ogni $\xi$, quindi $\hat f = 0$ e $f = 0$ quasi ovunque (@cor:ftr-injective).
:::

::: solution exr:uncp-bernstein
Se $\hat f = 0$ fuori da $[-M, M]$, allora $|\xi^k \hat f| \le M^k |\hat f|$ quasi ovunque, e la stima segue. Viceversa, per $\delta > 0$,
$$ \int_{|\xi| \ge M + \delta} |\hat f(\xi)|^2 \, d\xi \le \frac{\lVert \xi^k \hat f \rVert^2}{(M + \delta)^{2k}} \le \Big( \frac{M}{M + \delta} \Big)^{2k} \lVert f \rVert^2 \to 0 \qquad (k \to \infty) . $$
Quindi $\hat f = 0$ quasi ovunque per $|\xi| \ge M + \delta$, per ogni $\delta > 0$. Se applichi più volte il @lem:uncp-derivative, vedi che la condizione dice che $f$ ha derivate di ogni ordine in $L^2(\mathbb{R})$, con $\lVert f^{(k)} \rVert \le (2\pi M)^k \lVert f \rVert$.
:::

::: solution exr:uncp-half-plane
Sia $\varepsilon > 0$ e $G(z) = F(z) e^{i(\tau + \varepsilon) z}$ nel semipiano superiore. Su $\mathbb{R}$, $|G| \le 1$. In $iy$, con $y \ge 0$, l'@eq:uncp-type dà $|G(iy)| \le K_\varepsilon e^{(\tau + \varepsilon) y} e^{-(\tau + \varepsilon) y} = K_\varepsilon$. Inoltre $|G(z)| \le K_\varepsilon e^{(\tau + \varepsilon)|z|}$, e $1 < 2$. Quindi la @prop:uncp-phragmen-lindelof con $\theta = \frac\pi2$ mostra che $G$ è limitata nel primo quadrante, e nello stesso modo nel secondo. Ora applicala nel semipiano, con $\theta = \pi$ e $\rho = 0$. Dà $|G| \le 1$, quindi $|F(x + iy)| \le e^{(\tau + \varepsilon) y}$ per $y \ge 0$. Fai tendere $\varepsilon \to 0$. Per $y < 0$ usa $\overline{F(\bar z)}$.
:::

::: hint exr:uncp-hardy-polynomial
Come nell'@eq:uncp-hardy-entire, $|F(\xi + i\eta)| \le K' (1 + |\eta|)^m e^{\pi \eta^2}$. Nel primo quadrante $|z + i| \ge \frac{1 + |z|}{\sqrt2}$. Applica lì il ragionamento del @thm:uncp-hardy a $e^{\pi z^2} F(z) (z + i)^{-m}$, e a quozienti analoghi negli altri quadranti. Quindi $e^{\pi z^2} F(z)$ è una funzione intera di crescita polinomiale, cioè un polinomio di grado al più $m$ (@prop:cif-polynomial-growth). Poi inverti la trasformata.
:::

::: hint exr:uncp-half-line
Se $\hat f = 0$ su $(-\infty, 0)$, prendi $F(z) = \int_0^\infty \hat f(\xi) e^{2\pi i z \xi} \, d\xi$ e usa il teorema di Plancherel su ogni retta $\operatorname{Im} z = y$. Viceversa poni $F_y(x) = F(x + iy)$. Integra $F(z) e^{-2\pi i z \xi}$ lungo un rettangolo con lati $y$ e $y'$. Poiché $|F|^2$ è integrabile sulla striscia tra le due rette, i lati verticali tendono a $0$ lungo una successione di rettangoli. Questo dà $\hat F_{y'}(\xi) = e^{-2\pi (y' - y)\xi} \hat F_y(\xi)$ per quasi ogni $\xi$. Fai tendere $y \to 0$, e poi $y' \to \infty$. Che cosa dice la stima su $\lVert F_{y'} \rVert$ riguardo a $\hat f$ su $(-\infty, 0)$?
:::

::: solution exr:uncp-compute
Con $R = 20$ e $N = 10^5$ i prodotti sono $0.0795775$, $0.1125395$, $0.087173$ e $0.238732$. I rapporti rispetto alla stima sono $1$, $\sqrt2$, $\sqrt{6/5} = 1.0954$ e $3$. Quest'ultimo è il caso $n = 1$ dell'@exr:uncp-hermite-spread.
:::

::: solution exr:uncp-lean
Mathlib lo ha come `fourier_gaussian_pi`. La condizione `0 < b.re` rende la funzione integrabile, e $b^{1/2}$ è la radice principale.

```lean
import Mathlib.Analysis.SpecialFunctions.Gaussian.FourierTransform

open Complex Real FourierTransform

example {b : ℂ} (hb : 0 < b.re) :
    (𝓕 fun x : ℝ => cexp (-π * b * x ^ 2)) =
      fun ξ : ℝ => 1 / b ^ (1 / 2 : ℂ) * cexp (-π / b * ξ ^ 2) :=
  fourier_gaussian_pi hb
```
:::
