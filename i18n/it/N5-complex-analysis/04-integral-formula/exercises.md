---
title: Esercizi
source: content/N5-complex-analysis/04-integral-formula/exercises.md
source_hash: "d56c2c65"
translator: agent
reviewed_by: ""
---

::: exercise exr:cif-integrals {level=1}
Calcola ogni integrale, con le circonferenze percorse in senso antiorario.

1. $\oint_{|\zeta| = 2} \frac{\zeta e^\zeta}{\zeta - 1} \, d\zeta$.
2. $\oint_{|\zeta| = 1} \frac{\sin \zeta}{\zeta^4} \, d\zeta$.
3. $\oint_{|\zeta| = 3} \frac{d\zeta}{(\zeta - 1)(\zeta - 2)}$ e $\oint_{|\zeta| = 3/2} \frac{d\zeta}{(\zeta - 1)(\zeta - 2)}$.
:::

::: exercise exr:cif-radii {level=1}
Trova il raggio di convergenza della serie di Taylor di ogni funzione nel punto dato, senza calcolare i coefficienti.

1. $\tan z$ in $0$.
2. $1/(1 + z + z^2)$ in $1$.
3. $1/(z^2 + 4)$ in $1 + i$.
:::

::: exercise exr:cif-estimates-examples {level=1}
1. Sia $f$ intera con $|f(z)| \le 10$ sulla circonferenza $|z| = 2$. Stima $|f'''(0)|$.
2. Sia $f$ intera con $|f(z)| \le e^{|z|}$ per ogni $z$. Dimostra che $|f^{(n)}(0)| \le n! \, e^n / n^n$ per ogni $n \ge 1$.
:::

::: exercise exr:cif-growth {level=2}
Sia $f$ intera con $|f(z)| \le 1 + |z|^{3/2}$ per ogni $z$. Dimostra che $f(z) = a + bz$ per alcune costanti $a$ e $b$, e che $|a| \le 1$.
:::

::: exercise exr:cif-uniqueness {level=2}
Decidi se esiste una funzione $f$ olomorfa su $\mathbb{D}$ con la proprietà data, e trova tutte le funzioni di questo tipo.

1. $f(1/n) = 1/n^2$ per ogni $n \ge 2$.
2. $f(1/(2n)) = f(1/(2n - 1)) = 1/n$ per ogni $n \ge 2$.
3. $|f(1/n)| \le e^{-n}$ per ogni $n \ge 2$.
:::

::: exercise exr:cif-max-disc {level=2}
Trova il massimo e il minimo di $|f|$ sul disco unitario chiuso, e i punti in cui si ottengono, per $f(z) = z^2 - 1$ e per $f(z) = e^{z^2}$.
:::

::: exercise exr:cif-series {level=2}
Sia $S = \{ z : |\operatorname{Im} z| < \ln 2 \}$. Dimostra che $F(z) = \sum_{n = 1}^{\infty} 2^{-n} \sin(nz)$ è olomorfa su $S$, e scrivi $F'$ come serie. Suggerimento: $|\sin(x + iy)| \le \cosh y \le e^{|y|}$.
:::

::: exercise exr:cif-zeta-series {level=2}
Per $n \ge 1$ e $z \in \mathbb{C}$ poni $n^{-z} = e^{-z \ln n}$. Dimostra che $\zeta(z) = \sum_{n \ge 1} n^{-z}$ è olomorfa nel semipiano $\operatorname{Re} z > 1$, e che $\zeta'(z) = -\sum_{n \ge 2} (\ln n) \, n^{-z}$ su questo semipiano.
:::

::: exercise exr:cif-real-part-bounded {level=2}
1. Sia $f$ intera con $\operatorname{Re} f(z) \le 0$ per ogni $z$. Dimostra che $f$ è costante.
2. Sia $f$ intera e supponi che qualche disco $D(w, \delta)$ non contenga alcun valore di $f$. Dimostra che $f$ è costante.
:::

::: exercise exr:cif-periodic {level=2}
Sia $f$ intera con $f(z + 1) = f(z)$ e $f(z + i) = f(z)$ per ogni $z$. Dimostra che $f$ è costante. Il Capitolo 13 studia funzioni con due periodi alle quali è permesso avere poli.
:::

::: exercise exr:cif-coefficients-compute {level=2 compute=true}
La funzione $f(z) = 1/(1 - z - z^2)$ ha coefficienti di Taylor $a_n = F_{n + 1}$, i numeri di Fibonacci $1, 1, 2, 3, 5, \dots$, e i suoi poli sono $(-1 \pm \sqrt 5)/2$.

1. Usa la funzione Go dell'@alg:cif-coefficients con $a = 0$ per calcolare $a_{10}$ e $a_{20}$ con $r = 0.3$, $0.5$ e $0.6$ e $N = 32$, $64$ e $128$. Confronta con $F_{11} = 89$ e $F_{21} = 10946$.
2. Spiega dall'@eq:cif-aliasing perché l'errore relativo è quasi lo stesso per $a_{10}$ e $a_{20}$, e perché è circa $(r \varphi)^N$ con $\varphi = (1 + \sqrt 5)/2$.
:::

::: exercise exr:cif-lean {level=2 lean=true}
Dimostra il teorema di Liouville in Lean con Mathlib: una funzione intera $f \colon \mathbb{C} \to \mathbb{C}$ con $\|f(z)\| \le M$ per ogni $z$ è costante. Poi enuncia il teorema fondamentale dell'algebra per un polinomio complesso di grado positivo e dimostralo con il lemma `Complex.exists_root` di Mathlib.
:::

::: lean exr:cif-lean
:::

::: exercise exr:cif-mean-square {level=3}
Sia $f(z) = \sum_n a_n z^n$ olomorfa su $D(0, R)$, e sia $0 < r < R$.

1. Dimostra la formula di Gutzmer $\frac{1}{2\pi} \int_0^{2\pi} |f(r e^{it})|^2 \, dt = \sum_{n = 0}^{\infty} |a_n|^2 r^{2n}$.
2. Deduci che $|a_n| r^n \le \max_{C(0, r)} |f|$, una seconda dimostrazione del @thm:cif-estimates.
3. Deduci il principio del modulo massimo: se $|f(0)| \ge |f(z)|$ per ogni $|z| < R$, allora $f$ è costante.
:::

::: exercise exr:cif-poisson {level=3}
Sia $f$ olomorfa in un intorno del disco unitario chiuso, e sia $|z| < 1$. Dimostra che
$$ f(z) = \frac{1}{2\pi} \int_0^{2\pi} f(e^{it}) \, \frac{1 - |z|^2}{|e^{it} - z|^2} \, dt . $$
Suggerimento: somma alla formula di Cauchy l'integrale di $f(\zeta) \bar z/(1 - \bar z \zeta)$, che è $0$. Il Capitolo 8 usa questa formula per le funzioni armoniche.
:::

::: exercise exr:cif-real-on-real {level=3}
Sia $f$ intera e reale sull'asse reale. Dimostra che $f(\bar z) = \overline{f(z)}$ per ogni $z$, e che i coefficienti di Taylor di $f$ in ogni punto reale sono reali.
:::

::: exercise exr:cif-polynomial-bound {level=3}
Sia $p$ un polinomio di grado $n$ con $|p(z)| \le M$ sulla circonferenza $|z| = 1$. Dimostra che $|p(z)| \le M |z|^n$ per $|z| \ge 1$. Suggerimento: applica il principio del modulo massimo a $z^n p(1/z)$.
:::

::: exercise exr:cif-general-derivatives {level=3}
Siano $U$ e $\Gamma$ come nel @thm:cif-general-formula, e sia $f$ olomorfa su $U$. Dimostra che per $z \in U \setminus \Gamma^*$ e $k \ge 0$,
$$ n(\Gamma, z) f^{(k)}(z) = \frac{k!}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{(\zeta - z)^{k + 1}} \, d\zeta . $$
:::

::: exercise exr:cif-dixon-lemma {level=4 source=dixon1971}
Siano $U$, $\Gamma$, $f$ e $g$ come nella dimostrazione del @thm:cif-general-formula, e sia $h(z) = \frac{1}{2\pi i} \oint_\Gamma g(\zeta, z) \, d\zeta$.

1. Dimostra che $g$ è uniformemente continua su $\Gamma^* \times K$ per ogni compatto $K \subseteq U$, e deduci che $h$ è continua.
2. Scambia l'ordine degli integrali su $\Gamma$ e sul bordo di un triangolo in $U$, e deduci che $h$ è olomorfa senza usare la @prop:cif-integral-holomorphic.
3. Dimostra il viceversa del @thm:cif-general-formula: se $\oint_\Gamma f = 0$ per ogni $f$ olomorfa su $U$, allora $n(\Gamma, a) = 0$ per ogni $a \notin U$.
:::
