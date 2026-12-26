---
title: Soluzioni
source: content/N5-complex-analysis/02-complex-power-series/solutions.md
source_hash: "088d53ed"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cps-series
1. Sì, poiché $|(1 + i)/2| = 1/\sqrt2 < 1$. La somma è $1/(1 - (1 + i)/2) = 1 + i$.
2. Per $|z| \le 1$ i termini soddisfano $|z^n/(n^3 + |z|)| \le 1/n^3$ e $\sum 1/n^3$ converge. Si applica il criterio di Weierstrass.
3. Su $|z| \le r$ i termini sono al più $M_n = (2r)^n$ e $\sum M_n$ converge esattamente quando $r < 1/2$. Quindi il criterio di Weierstrass funziona sui dischi con $r < 1/2$.
:::

::: answer chk:cps-disc
1. Qui $|a_n|^{1/n} = 5/(n^2 + 1)^{1/n} \to 5$, quindi il raggio è $1/5$.
2. Con $w = z^2$ converge per $|w| < 2$ e diverge per $|w| > 2$, quindi il raggio è $\sqrt2$.
3. Sì, per l'@ex:cps-boundary, poiché $-i \ne 1$.
:::

::: answer chk:cps-holomorphic
1. Deriva $\sum z^n = 1/(1 - z)$ usando il @thm:cps-holomorphic: la somma è $1/(1 - z)^2$.
2. Derivando due volte termine a termine si ottiene $f''(z) = \sum_{n \ge 1} z^{2n-2}/(2n - 2)! = \sum_{m \ge 0} z^{2m}/(2m)! = f(z)$.
3. Per la @prop:cps-coefficients, $a_5 = f^{(5)}(0)/5!$, quindi $f^{(5)}(0) = 5! \cdot 2^{-5} = 120/32$.
:::

::: answer chk:cps-exponential
1. $e^2 (\cos \frac{\pi}{3} + i \sin \frac{\pi}{3}) = 3.695 + 6.399 i$.
2. Abbiamo bisogno di $e^x = 2$ e $e^{iy} = -1$, quindi $z = \ln 2 + i(2k + 1)\pi$ per ogni intero $k$.
3. $|e^{iz}| = e^{\operatorname{Re}(iz)} = e^{-\operatorname{Im} z} \le 1$ quando $\operatorname{Im} z \ge 0$.
:::

::: answer chk:cps-trigonometric
1. $\cos i = (e^{-1} + e)/2 = \cosh 1 = 1.543$. Per l'@eq:cps-addition, $\sin(\pi/2 + i) = \cos i = 1.543$.
2. I coefficienti sono reali e la coniugazione è continua.
3. Ponendo $w = e^{iz}$, si ha $w + 1/w = 6$, quindi $w = 3 \pm 2\sqrt2$ e $z = 2\pi k \pm 1.763 i$.
:::

::: answer chk:cps-logarithm
1. $\operatorname{Log}(-3i) = \ln 3 - i\pi/2 = 1.099 - 1.571 i$ e $\operatorname{Log}(\sqrt3 + i) = \ln 2 + i\pi/6 = 0.693 + 0.524 i$.
2. Per l'@eq:cps-all-logs, $w = \frac12 \ln 2 + i(\pi/4 + 2\pi k)$ per $k$ interi.
3. Il ramo $\ln|z| + i \arg_{\pi/2} z$, con l'argomento in $(\pi/2, 5\pi/2)$, assume il valore $i\pi$ in $-1$.
:::

::: answer chk:cps-powers
1. $2^i = e^{i \ln 2} = 0.769 + 0.639 i$. I valori di $1^{1/4}$ sono $1$, $i$, $-1$ e $-i$.
2. $|z^a| = e^{\operatorname{Re}(a \operatorname{Log} z)}$ e $\operatorname{Re}(a \operatorname{Log} z) = \operatorname{Re} a \ln|z| - \operatorname{Im} a \operatorname{Arg} z$.
3. $\binom{i}{0} = 1$, $\binom{i}{1} = i$ e $\binom{i}{2} = i(i - 1)/2 = -(1 + i)/2$. Quindi $(1 + z)^i = 1 + iz - \frac{1 + i}{2} z^2 + \cdots$.
:::

::: answer chk:cps-analytic
1. $\frac{1}{1 - z} = \sum_{k \ge 0} \frac{(z - i)^k}{(1 - i)^{k+1}}$, con raggio $|1 - i| = \sqrt2$.
2. $b_k = \sum_{n \ge k} \binom{n}{k} \frac{b^{n-k}}{n!} = \frac{1}{k!} \sum_{n \ge k} \frac{b^{n-k}}{(n - k)!} = \frac{e^b}{k!}$, quindi $e^z = e^b \sum_k (z - b)^k/k!$ per ogni $z$.
3. Sì, per la @prop:cps-analytic-operations, poiché $1 + z^2$ è un polinomio con i soli zeri $\pm i$.
:::

## Esercizi

::: solution exr:cps-radii
1. $|a_n|^{1/n} = \sqrt2 / n^{1/n} \to \sqrt2$, quindi il raggio è $1/\sqrt2$.
2. $|a_n/a_{n+1}| = (n + 1)^{n+1} n! / ((n + 1)! \, n^n) = (1 + 1/n)^n \to e$, quindi il raggio è $e$ (@prop:ps-ratio-radius).
3. Il coefficiente di $z^{3n}$ è $2^n$, mentre gli altri coefficienti sono $0$. Quindi $\limsup |a_m|^{1/m} = \lim 2^{n/(3n)} = 2^{1/3}$ e il raggio è $2^{-1/3}$.
4. $2^n - 1 \le |2^n + i^n| \le 2^n + 1$, quindi $|a_n|^{1/n} \to 1/2$ e il raggio è $2$.
:::

::: solution exr:cps-values
1. $e^{-1 + 3\pi i/4} = e^{-1}(-1 + i)/\sqrt2 = -0.260 + 0.260 i$. Per il @thm:cps-exp-add, $e^{i\pi/2} e^{-i\pi/6} = e^{i\pi/3} = \frac12 + \frac{\sqrt3}{2} i = 0.500 + 0.866 i$.
2. $\sin i = (e^{-1} - e)/(2i) = i \sinh 1 = 1.175 i$. $\cos(\pi + i) = -\cos i = -\cosh 1 = -1.543$. $\sin(\frac{\pi}{2} + i \ln 2) = \cos(i \ln 2) = \cosh(\ln 2) = (2 + \frac12)/2 = 1.250$.
3. $\operatorname{Log}(1 - i) = \frac12 \ln 2 - i\pi/4 = 0.347 - 0.785 i$. $\operatorname{Log}(-3 - 4i) = \ln 5 + i(\arctan \frac43 - \pi) = 1.609 - 2.214 i$.
:::

::: solution exr:cps-all-values
1. I valori di $i^i$ sono $e^{i \cdot i(\pi/2 + 2\pi k)} = e^{-\pi/2 - 2\pi k}$, tutti reali e positivi.
2. I valori sono $e^{\frac13 (i\pi + 2\pi i k)}$ per $k = 0, 1, 2$: il valore principale $e^{i\pi/3} = \frac12 + \frac{\sqrt3}{2} i$, poi $e^{i\pi} = -1$ e $e^{5i\pi/3} = \frac12 - \frac{\sqrt3}{2} i$.
3. I logaritmi di $1 + i$ sono $\frac12 \ln 2 + i(\pi/4 + 2\pi k)$. Moltiplicando per $1 + i$ si ottiene la parte reale $\frac12 \ln 2 - \pi/4 - 2\pi k$ e la parte immaginaria $\frac12 \ln 2 + \pi/4 + 2\pi k$. Quindi i valori sono $\sqrt2 \, e^{-\pi/4 - 2\pi k} e^{i(\frac12 \ln 2 + \pi/4)}$, tutti su una sola semiretta. Il valore principale ($k = 0$) è $0.274 + 0.584 i$.
:::

::: solution exr:cps-modulus-exp
1. Con $z = x + iy$, la @prop:cps-euler-formula dà $e^z = e^x(\cos y + i \sin y)$. Quindi $|e^z| = e^x$ e $\overline{e^z} = e^x (\cos y - i \sin y) = e^{x - iy} = e^{\bar z}$.
2. $|e^z| = e^{\operatorname{Re} z} \le e^{|z|}$, poiché $\operatorname{Re} z \le |z|$ e l'esponenziale reale è crescente. L'uguaglianza vale esattamente quando $\operatorname{Re} z = |z|$, cioè quando $z$ è reale e $z \ge 0$.
3. $|e^{iz}| = e^{-\operatorname{Im} z} > 1$ esattamente quando $\operatorname{Im} z < 0$. Inoltre $|e^{z^2}| = e^{x^2 - y^2}$, che vale $1$ esattamente quando $|x| = |y|$, sulle due bisettrici.
:::

::: solution exr:cps-cos-zeros
1. Per l'@eq:cps-addition, $\cos z = \sin(\frac{\pi}{2} - z)$. Per la @prop:cps-trig-zeros gli zeri di $\sin$ sono i numeri $k\pi$, quindi $\cos z = 0$ esattamente quando $\frac{\pi}{2} - z = k\pi$, cioè $z = \frac{\pi}{2} + k\pi$ dopo il cambio $k \to -k$.
2. Per l'@eq:cps-addition, $\cos(x + iy) = \cos x \cosh y - i \sin x \sinh y$. Quindi $|\cos(x + iy)|^2 = \cos^2 x \cosh^2 y + \sin^2 x \sinh^2 y = \cos^2 x (1 + \sinh^2 y) + \sin^2 x \sinh^2 y = \cos^2 x + \sinh^2 y$.
3. Con $w = e^{iz}$, l'equazione diventa $w + 1/w = -4$, quindi $w = -2 \pm \sqrt3$. Entrambi i valori sono negativi, con $\operatorname{Log} w = \ln(2 \mp \sqrt3) + i\pi$. Poiché $\ln(2 - \sqrt3) = -\ln(2 + \sqrt3)$, le soluzioni sono $z = \pi + 2\pi k \pm i \ln(2 + \sqrt3) = \pi + 2\pi k \pm 1.317 i$.
:::

::: solution exr:cps-log-series
1. I coefficienti hanno modulo $1/n$ e $n^{1/n} \to 1$, quindi il raggio è $1$. I termini sono $-(-z)^n/n$. Per l'@ex:cps-boundary, $\sum w^n/n$ converge per $|w| = 1$, $w \ne 1$, quindi la serie converge per $|z| = 1$, $z \ne -1$. Per $z = -1$ si ha $-\sum 1/n$, che diverge.
2. Per la @prop:cps-log-series, $\operatorname{Log}(1 + z) - \operatorname{Log}(1 - z) = \sum (-1)^{n-1} z^n/n + \sum z^n/n = 2 \sum_k z^{2k+1}/(2k + 1)$. I numeri $1 \pm z$ hanno parte reale positiva, quindi i loro argomenti principali appartengono a $(-\pi/2, \pi/2)$. La differenza dei due logaritmi è un logaritmo di $(1 + z)/(1 - z)$ con parte immaginaria in $(-\pi, \pi)$, quindi è quello principale.
3. Con $z = 1/3$ si ha $(1 + z)/(1 - z) = 2$, quindi $\ln 2 = 2 \sum_k 3^{-(2k+1)}/(2k + 1)$. Cinque termini danno $0.6931460$, con errore $1.1 \times 10^{-6}$. Sei termini danno $0.6931471$, con errore $1.1 \times 10^{-7}$, il che fissa sei decimali: $\ln 2 = 0.693147$.
:::

::: solution exr:cps-pythagoras
1. Per il @thm:cauchy-product, il coefficiente di $z^{2m}$ in $\cos^2 z$ è
$$ \sum_{k + l = m} \frac{(-1)^{k+l}}{(2k)! \, (2l)!} = \frac{(-1)^m}{(2m)!} \sum_{k} \binom{2m}{2k} , $$
e in $\sin^2 z$ è
$$ \sum_{k + l = m - 1} \frac{(-1)^{k+l}}{(2k + 1)! \, (2l + 1)!} = \frac{(-1)^{m-1}}{(2m)!} \sum_{k} \binom{2m}{2k + 1} . $$
La somma delle due è $\frac{(-1)^m}{(2m)!} \sum_j (-1)^j \binom{2m}{j}$, come si voleva. I coefficienti dispari di entrambi i quadrati sono $0$.
2. La somma $\sum_j (-1)^j \binom{2m}{j} = (1 - 1)^{2m}$ è $0$ per $m \ge 1$. Il termine costante è $1$, quindi $\cos^2 z + \sin^2 z = 1$, per unicità dei coefficienti.
3. Per l'@eq:cps-sin-cos-exp,
$$ \cos^2 z + \sin^2 z = \frac{e^{2iz} + 2 + e^{-2iz}}{4} - \frac{e^{2iz} - 2 + e^{-2iz}}{4} = 1 . $$
:::

::: solution exr:cps-sqrt-continuity
1. Sul piano tagliato $\sqrt z = e^{\frac12 \operatorname{Log} z}$ è continua, poiché $\operatorname{Log}$ è continua lì. In $0$ si ha $|\sqrt z - \sqrt 0| = \sqrt{|z|} \to 0$.
2. Sia $r > 0$. Allora $\sqrt{-r} = i\sqrt r$. I punti $z_n = -r - i/n$ tendono a $-r$, e $\operatorname{Arg} z_n \to -\pi$, quindi $\sqrt{z_n} = \sqrt{|z_n|} \, e^{i \operatorname{Arg}(z_n)/2} \to -i \sqrt r \ne \sqrt{-r}$.
3. Per $h$ nel piano tagliato, $|(\sqrt h - \sqrt 0)/h| = 1/\sqrt{|h|} \to \infty$ per $h \to 0$. Dunque il rapporto incrementale non ha limite.
:::

::: solution exr:cps-exp-compute
Il pacchetto `examples/N5/series` fornisce i valori seguenti. L'errore relativo è misurato rispetto alla funzione di libreria `cmplx.Exp` di Go.

| $z$ | dimezzamenti | termini | stima | errore |
| --- | --- | --- | --- | --- |
| $10i$ | 5 | 13 | $4.2 \times 10^{-13}$ | $3.0 \times 10^{-15}$ |
| $100i$ | 8 | 14 | $3.6 \times 10^{-12}$ | $1.1 \times 10^{-14}$ |
| $1000i$ | 11 | 15 | $3.0 \times 10^{-11}$ | $1.1 \times 10^{-13}$ |
| $20 + 20i$ | 6 | 14 | $8.9 \times 10^{-13}$ | $6.4 \times 10^{-15}$ |
| $-30$ | 6 | 14 | $8.9 \times 10^{-13}$ | $9.4 \times 10^{-16}$ |

1. La stima vale in ogni caso ed è circa $100$ volte l'errore effettivo. Il valore per $1000i$ è $0.562379076290622 + 0.826879540531934 i$.
2. La serie semplice dà $0.154354 - 0.988034 i$ per $z = 30i$, con errore relativo $10^{-4}$. Dà $1.2 \times 10^{26}$ per $z = 100i$ e $6.1 \times 10^{-6}$ per $z = -30$, mentre i valori effettivi hanno modulo $1$ e $9.36 \times 10^{-14}$. Il termine più grande è circa $e^{|z|}/\sqrt{2\pi |z|}$ e il suo errore di arrotondamento, pari a $2^{-53}$ volte la sua grandezza, non si cancella.
3. Il ciclo si ferma al primo $k$ tale che $|z|/2^k \le 1/2$, quindi $2|z| \le 2^k < 4|z|$ per $|z| > 1/2$. Ogni elevamento al quadrato raddoppia l'errore relativo, poiché $(1 + \varepsilon)^2 \approx 1 + 2\varepsilon$. Così l'errore relativo della somma viene moltiplicato per circa $2^k$, che sta tra $2|z|$ e $4|z|$. Nessun metodo fa molto meglio: arrotondare $z$ con errore relativo $\delta$ modifica $e^z$ di una quantità relativa $|z| \delta$.
:::

::: solution exr:cps-lean
Il lemma `Function.Periodic.int_mul` trasforma un periodo $c$ nel periodo $n c$ per un intero $n$.

```lean
import Mathlib

example : Function.Periodic Complex.exp (2 * Real.pi * Complex.I) :=
  Complex.exp_periodic

example (n : ℤ) (z : ℂ) :
    Complex.exp (z + n * (2 * Real.pi * Complex.I)) = Complex.exp z :=
  (Complex.exp_periodic.int_mul n) z

example (z : ℂ) : Complex.exp z = 1 ↔ ∃ n : ℤ, z = n * (2 * Real.pi * Complex.I) :=
  Complex.exp_eq_one_iff

#check @Complex.log_exp
```

L'enunciato di `Complex.exp_eq_one_iff` è la seconda affermazione del @thm:cps-exp-periodic. Il lemma `Complex.log_exp` dice che $\log(e^x) = x$ quando $-\pi < \operatorname{Im} x \le \pi$, cioè sulla striscia della @prop:cps-exp-strip.
:::

::: solution exr:cps-holomorphic-recentering
1. Sia $|h| \le \rho/2$. Allora $|f(b + h) - b_0 - b_1 h| = \left| \sum_{k \ge 2} b_k h^k \right| \le C |h|^2$ con $C = \sum_{k \ge 2} |b_k| (\rho/2)^{k-2}$. Questa somma è finita, poiché la serie centrata in $b$ converge assolutamente alla distanza $\rho/2 < \rho$.
2. Per $0 < |h| \le \rho/2$, il punto 1 dà $\left| \frac{f(b + h) - f(b)}{h} - b_1 \right| \le C|h|$, che tende a $0$. Quindi $f'(b) = b_1$.
3. La formula @eq:cps-recentering con $k = 1$ dà $b_1 = \sum_n n a_n (b - c)^{n-1}$. Con il punto 2 questa è l'@eq:cps-derived in $z = b$. La dimostrazione usa solo la serie doppia, non il @thm:cps-holomorphic.
:::

::: solution exr:cps-periods-subgroup
1. Se $w \in P$, prendi $z = 0$: allora $e^w = 1$. Viceversa, $e^w = 1$ dà $e^{z + w} = e^z e^w = e^z$ per il @thm:cps-exp-add. Se $e^{w_1} = e^{w_2} = 1$, allora $e^{w_1 + w_2} = 1$ e $e^{-w_1} = 1/e^{w_1} = 1$, quindi $P$ è un sottogruppo.
2. Per $|w| \le 1/2$,
$$ |e^w - 1 - w| \le \sum_{n \ge 2} \frac{|w|^n}{n!} \le |w| \sum_{n \ge 2} \frac{2^{1-n}}{n!} = 2|w| (e^{1/2} - \tfrac32) \le 0.3 |w| , $$
quindi $|e^w - 1| \ge 0.7 |w| \ge |w|/2$. Dunque $e^w \ne 1$ per $0 < |w| \le 1/2$.
3. $e^w = 1$ dà $e^{\operatorname{Re} w} = |e^w| = 1$, quindi $\operatorname{Re} w = 0$. Sia $G \subseteq i\mathbb{R}$ un sottogruppo di questo tipo con $G \ne \{0\}$ e sia $t$ l'estremo inferiore dei valori $s > 0$ con $is \in G$. Allora $t \ge 1/2$. Se $t$ non appartenesse a $G$, ci sarebbero $is_1, is_2 \in G$ con $t < s_1 < s_2 < t + 1/2$, e $i(s_2 - s_1) \in G$ sarebbe un punto di $D(0, 1/2)$ diverso da $0$. Quindi $it \in G$. Per $is \in G$ scrivi $s = mt + r$ con $m \in \mathbb{Z}$ e $0 \le r < t$. Allora $ir = is - m \cdot it \in G$, quindi $r = 0$ per la scelta di $t$. Così $G = it\mathbb{Z}$. Per $G = P$, la @prop:cps-euler-formula dà $e^{is} = 1$ esattamente quando $\cos s = 1$ e $\sin s = 0$. Il più piccolo di tali $s > 0$ è $2\pi$ (@prop:elem-periodic), quindi $t = 2\pi$.
:::

::: solution exr:cps-no-sqrt
1. $h$ è continua come prodotto di funzioni continue, e $h(t)^2 = g(e^{it})^2 e^{-it} = e^{it} e^{-it} = 1$, quindi $h(t) = \pm 1$.
2. $[0, 2\pi]$ è connesso, e $h$ è continua a valori nell'insieme $\{1, -1\}$, quindi $h$ è costante (@prop:mcon-constant). Ma $h(2\pi) = g(1) e^{-i\pi} = -g(1) = -h(0)$, e $h(0) \ne 0$. Questa è una contraddizione.
3. Se $L$ è un ramo del logaritmo, allora $e^{L/2}$ è continua e $(e^{L/2})^2 = e^{L} = z$. Un ramo su un insieme aperto che contiene la circonferenza unitaria darebbe una radice quadrata continua sulla circonferenza, cosa che il punto 2 esclude.
:::

::: solution exr:cps-recentering-radius
1. $\frac{1}{1 - z} = \frac{1}{(1 - b) - (z - b)} = \sum_{k \ge 0} \frac{(z - b)^k}{(1 - b)^{k+1}}$ per $|z - b| < |1 - b|$, e il raggio è $|1 - b|$ per il criterio della radice. Poiché $|1 - b| \ge 1 - |b|$ con uguaglianza esattamente quando $b$ è un numero reale non negativo, il raggio promesso è quello effettivo esattamente per $b \in [0, 1)$.
2. La serie ha raggio $1$, poiché i suoi coefficienti sono $0$ e $1$. Per $n \ge m$ si ha $\eta^{2^n} = 1$, quindi $f(t\eta) = \sum_{n < m} (t\eta)^{2^n} + \sum_{n \ge m} t^{2^n}$. La prima somma è limitata da $m$, mentre la seconda tende a $\infty$ per $t \to 1$. Sia ora $g$ la somma della serie di potenze di $f$ centrata in $b = r\eta$ e supponiamo che il suo raggio sia $\rho > 1 - r$. Per il @thm:cps-recentering, $g = f$ su $|z - b| < 1 - r$, che contiene i punti $t\eta$ per $r \le t < 1$. Il punto $\eta$ appartiene al disco $|z - b| < \rho$, quindi $f(t\eta) = g(t\eta) \to g(\eta)$, una contraddizione.
3. La serie $F$ dell'@ex:cps-log-analytic ha coefficienti $(-1)^{n-1}/(n c^n)$, quindi il suo raggio è $|c|$. Quando $\operatorname{Re} c < 0$, la distanza da $c$ al taglio è $|\operatorname{Im} c| < |c|$, e il disco di $F$ attraversa il taglio. La somma $F$ è continua, mentre $\operatorname{Log}$ salta attraversando il taglio, quindi $F \ne \operatorname{Log}$ dall'altra parte del taglio. Lì $F$ è il ramo $\operatorname{Log} + 2\pi i$; per $c = -1 + \frac{i}{10}$ e $z = -1 - \frac{i}{10}$ dà $0.005 + 3.241 i$.
:::

::: solution exr:cps-fejer
1. Poniamo $W_k = \sum_{j=1}^{k} w^j$, così che $|W_k| = |w(1 - w^k)/(1 - w)| \le 2/|1 - w|$. La sommazione per parti dà
$$ \sum_{k=1}^{p} \frac{w^k}{k} = \frac{W_p}{p} + \sum_{k=1}^{p-1} W_k \left( \frac1k - \frac{1}{k + 1} \right) , $$
quindi il modulo è al più $\frac{2}{|1 - w|} \left( \frac1p + 1 - \frac1p \right) = \frac{2}{|1 - w|}$.
2. $V_n(w) = \sum_{k=1}^{n} w^k/k - \sum_{k=1}^{n} w^{n+k}/k$. Per $p \le n$ la somma parziale è $\sum_{k \le p} w^k/k$, di modulo al più $\min(H_n, 2/|1 - w|)$ per il punto 1. Per $p = n + q$ con $1 \le q \le n$ essa vale $L_n(w) - w^n \sum_{k \le q} w^k/k$, di modulo al più $\min(2H_n, 4/|1 - w|)$.
3. Ciascun coefficiente ha modulo al più $\varepsilon_j/k \le 1$, quindi il raggio è almeno $1$. Il coefficiente di $z^{m_j + 1}$ è $\varepsilon_j e^{-i\alpha_j}$, di modulo $1/j^2$, e $(1/j^2)^{1/(m_j + 1)} \to 1$. Quindi il raggio è $1$. Sia $|z| = 1$ e $w_j = z e^{-i\alpha_j}$. Per il punto 2 ogni blocco $j$ completo o parziale di una somma parziale ha modulo al più $4\varepsilon_j/|1 - w_j|$. Quindi la serie converge se $\sum_j \varepsilon_j/|1 - w_j| < \infty$, per il criterio di Cauchy. Per $z \ne 1$ si ha $|1 - w_j| = |e^{i\alpha_j} - z| \to |1 - z| > 0$, quindi i termini sono al più $1/j^2$ per una costante per $j$ grande. Per $z = 1$, $|1 - w_j| = 2\sin(\alpha_j/2) \ge 2\alpha_j/\pi$, poiché $\sin x \ge 2x/\pi$ su $[0, \pi/2]$. Allora $\varepsilon_j/|1 - w_j| \le \frac{\pi}{2} j^{-3/2}$, e anche questi termini sono sommabili.
4. In $z = e^{i\alpha_j}$ si ha $w_j = 1$. I termini della serie di grado da $m_j + 1$ a $m_j + n_j$ danno somma $\varepsilon_j H_{n_j} \ge \varepsilon_j \ln n_j \ge \varepsilon_j j^2 = 1$. Quindi le somme parziali non sono uniformemente di Cauchy sulla circonferenza.
:::

::: solution exr:cps-exp-unique
1. Sia $h(z) = f(z) e^{-z}$. Allora $h' = f' e^{-z} - f e^{-z} = 0$ su $\mathbb{C}$, quindi $h$ è costante per il @thm:hol-zero-derivative, con $h(0) = 1$. Dunque $f(z) = e^z$, usando $e^z e^{-z} = 1$.
2. Poiché $(n + 1)! \, j! \le (n + 1 + j)!$,
$$ \left| \sum_{k > n} \frac{z^k}{k!} \right| \le \frac{|z|^{n+1}}{(n + 1)!} \sum_{j \ge 0} \frac{(n + 1)! \, |z|^j}{(n + 1 + j)!} \le \frac{|z|^{n+1}}{(n + 1)!} e^{|z|} . $$
3. Il punto 2 dà la stima per $p_n$ con $C = e/(n + 1)!$ su $|z| \le 1$. Sia $p$ un altro polinomio con questa proprietà e sia $q = p - p_n = \sum_{k \le n} q_k z^k$. Allora $|q(z)| \le C' |z|^{n+1}$ per $|z|$ piccolo. Se $q \ne 0$, sia $q_k$ il suo primo coefficiente non nullo. Allora $|q(z)|/|z|^k \to |q_k| > 0$ per $z \to 0$, ma anche $|q(z)|/|z|^k \le C' |z|^{n+1-k} \to 0$. Quindi $q = 0$.
4. $g(0) = g(0)^2$, quindi $g(0)$ vale $0$ oppure $1$. Se $g(0) = 0$, allora $g(z) = g(z) g(0) = 0$ per ogni $z$, il che è escluso. Dunque $g(0) = 1$ e
$$ \frac{g(z + h) - g(z)}{h} = g(z) \frac{g(h) - g(0)}{h} \to a \, g(z) . $$
Quindi $g' = a g$. Come nel punto 1, $g(z) e^{-az}$ ha derivata $0$ e vale $1$ in $0$, quindi $g(z) = e^{az}$.
:::
