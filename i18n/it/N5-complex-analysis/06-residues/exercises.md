---
title: Esercizi
source: content/N5-complex-analysis/06-residues/exercises.md
source_hash: "150e4e83"
translator: agent
reviewed_by: ""
---

::: exercise exr:res-compute-residues {level=1}
1. Trova i residui di $\frac{z}{z^2 + 3z + 2}$ nei suoi due poli.
2. Trova il residuo di $\frac{e^z}{(z - 1)^2}$ in $1$.
3. Trova il residuo di $\frac{1}{z \sin z}$ in $0$.
4. Trova il residuo di $\frac{z^2 + 1}{z^3}$ in $\infty$.
:::

::: exercise exr:res-trig-a {level=1}
Sia $a > 1$.

1. Dimostra che $\int_0^{2\pi} \frac{d\theta}{a + \cos \theta} = \frac{2\pi}{\sqrt{a^2 - 1}}$.
2. Spiega perché esattamente un polo della funzione $F$ della @prop:res-trigonometric sta nel disco unitario.
3. Deriva rispetto ad $a$ per trovare $\int_0^{2\pi} \frac{d\theta}{(a + \cos \theta)^2}$.
:::

::: exercise exr:res-rational-integrals {level=1}
Usa la @prop:res-rational.

1. Dimostra che $\int_{-\infty}^{\infty} \frac{dx}{(1 + x^2)^2} = \frac{\pi}{2}$.
2. Dimostra che $\int_{-\infty}^{\infty} \frac{x^2 \, dx}{1 + x^4} = \frac{\pi}{\sqrt2}$.
3. Dimostra che $\int_0^{\infty} \frac{dx}{1 + x^6} = \frac{\pi}{3}$.
:::

::: exercise exr:res-principal-values {level=1}
1. Dimostra che $\operatorname{PV} \int_{-\infty}^{\infty} \frac{x^3 \, dx}{1 + x^4} = 0$, e che l'integrale improprio diverge.
2. Calcola $\operatorname{PV} \int_{-1}^{2} \frac{dx}{x}$.
3. Calcola $\operatorname{PV} \int_{0}^{3} \frac{dx}{x - 1}$.
:::

::: exercise exr:res-x-sin-x {level=2}
1. Dimostra che $\int_{-\infty}^{\infty} \frac{x \sin x}{x^2 + 1} \, dx = \frac{\pi}{e}$.
2. Spiega perché la stima sull'arco della @prop:res-arc-estimate non è sufficiente qui, mentre il lemma di Jordan lo è.
3. Calcola $\int_{-\infty}^{\infty} \frac{\cos x}{x^2 + 4} \, dx$.
:::

::: exercise exr:res-cube-root {level=2}
1. Riduci $\int_0^\infty \frac{x^{1/3}}{1 + x^2} \, dx$ alla @prop:res-keyhole con la sostituzione $t = x^2$, e mostra che il suo valore è $\frac{\pi}{\sqrt3}$.
2. Calcola lo stesso integrale con una curva a buco di serratura e la funzione $\frac{z^{1/3}}{1 + z^2}$, con il ramo dell'@eq:res-two-edges.
:::

::: exercise exr:res-sum-n2-plus-1 {level=2}
1. Dimostra che $\sum_{n=1}^{\infty} \frac{1}{n^2 + 1} = \frac{\pi \coth \pi - 1}{2} \approx 1.0767$.
2. Fai tendere $b$ a $0$ nell'@eq:res-sum-b, eliminando il termine $n = 0$, e recupera la @prop:res-basel.
3. Usa il @thm:res-series-sum per dimostrare che $\sum_{n=1}^{\infty} \frac{1}{4n^2 - 1} = \frac12$, e verifica il valore con la decomposizione in fratti semplici.
:::

::: exercise exr:res-rational-sum-zero {level=2}
Sia $P$ un polinomio di grado $n \ge 2$ con coefficiente direttivo $c$ e zeri semplici $z_1, \dots, z_n$.

1. Dimostra che $\sum_{k=1}^{n} \frac{1}{P'(z_k)} = 0$, con il @thm:res-sphere-sum.
2. Dimostra che $\sum_{k=1}^{n} \frac{z_k^{n-1}}{P'(z_k)} = \frac{1}{c}$.
3. Verifica entrambe le identità per $P(z) = z^2 - 1$ e per $P(z) = z^3 - 1$.
:::

::: exercise exr:res-sector-cubic {level=2}
1. Integra $\frac{1}{1 + z^3}$ lungo il settore con i lati $[0, R]$ e $[0, R e^{2\pi i/3}]$, e mostra che l'integrale sull'arco tende a $0$.
2. Deduci che $\int_0^\infty \frac{dx}{1 + x^3} = \frac{2\pi}{3\sqrt3}$.
3. Trova il valore di $\int_{-\infty}^{\infty} \frac{dx}{1 + |x|^3}$.
:::

::: exercise exr:res-prove-residue-theorem {level=3}
Questo esercizio fornisce una seconda dimostrazione del @thm:res-residue-theorem con circonferenze piccole. Usa le stesse notazioni.

1. Scegli $r > 0$ tale che i dischi chiusi $\bar D(a_j, r)$ stiano in $U$, non incontrino $\Gamma^*$ e non si intersechino tra loro. Sia $\Gamma_0 = \Gamma - \sum_j n(\Gamma, a_j) \, C(a_j, r)$. Mostra che $n(\Gamma_0, w) = 0$ per ogni $w \notin U \setminus S$.
2. Applica il @thm:cint-general a $f$ su $U \setminus S$ e al ciclo $\Gamma_0$.
3. Deduci l'@eq:res-residue-theorem dall'@eq:res-residue-integral.
:::

::: exercise exr:res-prove-jordan {level=3}
1. Dimostra l'@eq:res-sine-chord dalla concavità del seno su $[0, \frac{\pi}{2}]$.
2. Dimostra che $\int_0^\pi e^{-R \sin \theta} \, d\theta < \frac{\pi}{R}$ per $R > 0$.
3. Enuncia e dimostra la versione del @thm:res-jordan-lemma per $a < 0$, con la semicirconferenza inferiore di $C(0, R)$.
:::

::: exercise exr:res-prove-keyhole {level=3}
Sia $0 < a < 1$, e sia $R$ una funzione razionale priva di poli su $[0, \infty)$ con $|R(z)| \le K/|z|$ per $|z|$ sufficientemente grande.

1. Dimostra che
$$ \int_0^\infty x^{a-1} R(x) \, dx = \frac{2\pi i}{1 - e^{2\pi i a}} \sum_{b} \operatorname{Res}\big( z^{a-1} R(z), b \big) , $$
dove $b$ varia sui poli di $R$ e $z^{a-1}$ è il ramo dell'@eq:res-two-edges.
2. Spiega il limite $\delta \to 0$ della @fig:res-keyhole: perché gli integrali lungo i due bordi convergono?
3. Applica il punto 1 a $R(z) = \frac{1}{(1 + z)^2}$, e mostra che il valore è $\frac{(1 - a)\pi}{\sin \pi a}$.
:::

::: exercise exr:res-zeta-four {level=3}
1. Ricava l'@eq:res-cot-series dalle serie di $\sin$ e $\cos$.
2. Trova il residuo di $\frac{\pi \cot \pi z}{z^4}$ in $0$.
3. Deduci che $\sum_{n=1}^{\infty} \frac{1}{n^4} = \frac{\pi^4}{90}$.
:::

::: exercise exr:res-small-arc {level=3}
1. Sia $c$ un polo semplice di $f$ con residuo $b$, e sia $A_\varepsilon(t) = c + \varepsilon e^{it}$ per $\theta_0 \le t \le \theta_0 + \alpha$. Mostra che $\int_{A_\varepsilon} f \, dz \to i \alpha b$ per $\varepsilon \to 0$.
2. Sia $P/Q$ con $\deg Q \ge \deg P + 2$, con gli zeri reali di $Q$ tutti semplici. Mostra che
$$ \operatorname{PV} \int_{-\infty}^{\infty} \frac{P(x)}{Q(x)} \, dx = 2\pi i \sum_{\operatorname{Im} a > 0} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) + \pi i \sum_{a \in \mathbb{R}} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) , $$
con il valore principale preso in ogni zero reale.
3. Mostra che $\operatorname{PV} \int_{-\infty}^{\infty} \frac{dx}{(x - 1)(x^2 + 1)} = -\frac{\pi}{2}$, e verifica il valore con la decomposizione in fratti semplici.
:::

::: exercise exr:res-gamma-reflection {level=4 source=steinshakarchi2003}
Sia $0 < a < 1$, e sia $\Gamma$ la [[gamma-function|funzione gamma]].

1. Scrivi $\Gamma(a) \Gamma(1 - a)$ come integrale doppio su $(0, \infty)^2$, e sostituisci $s = tx$ nell'integrale interno.
2. Mostra che $\Gamma(a) \Gamma(1 - a) = \int_0^\infty \frac{x^{a-1}}{1 + x} \, dx$, e deduci $\Gamma(a) \Gamma(1 - a) = \frac{\pi}{\sin \pi a}$ dalla @prop:res-keyhole.
3. Deduci $\Gamma(\frac12) = \sqrt\pi$, e confronta con il @thm:gaussian-integral.
:::

::: exercise exr:res-mitrinovic {level=4 source=mitrinovic1984}
Questo esercizio segue due metodi di [@mitrinovic1984].

1. Mostra che $|\frac{1}{\sin \pi z}| \le 1$ sui quadrati $C_N$ della @sec:res-sums. Dimostra che $\sum_{n \in \mathbb{Z}} (-1)^n f(n) = -\sum_j \operatorname{Res}\big( \frac{\pi f(z)}{\sin \pi z}, a_j \big)$ per $f$ come nel @thm:res-series-sum priva di poli nei numeri interi.
2. Deduci che $\sum_{n \in \mathbb{Z}} \frac{(-1)^n}{n^2 + 1} = \frac{\pi}{\sinh \pi}$.
3. Integra $\frac{(\log z)^2}{(z + 1)(z + 2)}$ lungo una curva a buco di serratura, con $0 < \arg z < 2\pi$. Mostra che $\int_0^\infty \frac{dx}{(x + 1)(x + 2)} = \ln 2$ e $\int_0^\infty \frac{\ln x \, dx}{(x + 1)(x + 2)} = \frac{(\ln 2)^2}{2}$.
:::

::: exercise exr:res-quadrature-compute {level=2 compute=true}
Usa il programma dell'@alg:res-numeric.

1. Calcola il residuo di $\frac{1}{1 + z^4}$ in $e^{i\pi/4}$ con $\rho = \frac12$ e $N = 4, 8, 16, 32$, e registra gli errori.
2. Calcola $\int_{-L}^{L} \frac{\cos x}{1 + x^2} \, dx$ con la regola di Simpson per $L = 10, 100, 1000$, e confronta con $\frac{\pi}{e}$. Spiega la grandezza dell'errore da $\int_L^\infty \frac{\cos x}{x^2} \, dx$.
3. Verifica l'@eq:res-sum-b per $b = \frac12, 1, 2$ con le somme parziali della serie, e stima l'errore di una somma parziale.
:::

::: exercise exr:res-lean {level=2 lean=true}
Mathlib enuncia la @prop:res-basel come `hasSum_zeta_two : HasSum (fun n : ℕ => 1 / (n : ℝ) ^ 2) (π ^ 2 / 6)`.

1. Perché il termine $n = 0$ non cambia la somma in questo enunciato?
2. Usa il lemma per dimostrare che `∑' n : ℕ, 1 / (n : ℝ) ^ 2 = π ^ 2 / 6`.
3. Dimostra la versione con $n + 1$ al posto di $n$, che fa partire la somma da $1$.
:::

::: lean exr:res-lean
:::
