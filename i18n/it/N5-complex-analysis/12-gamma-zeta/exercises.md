---
title: Esercizi
source: content/N5-complex-analysis/12-gamma-zeta/exercises.md
source_hash: "f2b1a90f"
translator: agent
reviewed_by: ""
---

::: exercise exr:gz-series-continuation {level=1}
1. Sviluppa $f(z) = \sum_{n \ge 0} z^n$ attorno a $b = -\frac12$ e trova il raggio della nuova serie. Quale parte del nuovo disco resta fuori da $D(0, 1)$?
2. Sia $g(z) = \sum_{n \ge 0} (-1)^n z^{2n}$ su $D(0, 1)$. Trova il raggio della sua serie attorno a $b = 1$ e i punti singolari di $g$ sulla circonferenza unitaria.
3. Dimostra che $h(z) = \sum_{n \ge 1} \frac{z^n}{n}$ coincide con $-\operatorname{Log}(1 - z)$ su $D(0, 1)$ e trova un prolungamento diretto di $(h, D(0, 1))$ a un disco che contiene $-2$.
:::

::: exercise exr:gz-half-integers {level=1}
1. Dimostra che $\Gamma(n + \frac12) = \frac{(2n)!}{4^n \, n!} \sqrt\pi$ per ogni intero $n \ge 0$.
2. Calcola $\Gamma(\frac52)$ e $\Gamma(-\frac52)$.
3. Usa la formula di duplicazione (@thm:gz-duplication) in $z = n + \frac12$ per ricontrollare il punto 1.
:::

::: exercise exr:gz-residues {level=1}
1. Trova i poli di $\Gamma(2z)$ e i loro residui.
2. Prendi la derivata logaritmica dell'@eq:gz-weierstrass e dimostra che $\Gamma'(1) = -\gamma$.
3. Trova il residuo di $\Gamma(z)^2$ in $0$.
:::

::: exercise exr:gz-zeta-four {level=1}
1. Usa il @thm:res-series-sum con $f(z) = \frac{1}{z^4}$ e l'@eq:laur-cot per dimostrare che $\zeta(4) = \frac{\pi^4}{90}$.
2. Fai lo stesso con $f(z) = \frac{1}{z^6}$ e confronta il risultato con l'@eq:gz-zeta-even per $k = 3$.
:::

::: exercise exr:gz-zeta-values {level=1}
Usa $B_6 = \frac{1}{42}$ e $B_8 = -\frac{1}{30}$.

1. Calcola $\zeta(6)$, $\zeta(-5)$ e $\zeta(-6)$.
2. Verifica $\zeta(-1) = -\frac{1}{12}$ dall'@eq:gz-asymmetric in $s = 2$.
3. $\zeta(-2k - 1)$ è positivo o negativo? Trova il segno da $(-1)^{k + 1} B_{2k} > 0$.
:::

::: exercise exr:gz-log-paths {level=2}
Parti dall'elemento $\log 1 = 0$ e prolunga $\log z$ lungo ciascun cammino. Indica il valore alla fine.

1. Lungo la semicirconferenza superiore da $1$ a $-1$.
2. Lungo il poligono chiuso da $1$ a $i$, $-1$, $-i$, $1$, e poi fino a $i$.
3. Lungo un cammino che gira due volte attorno a $0$ in senso orario e termina in $e$.
4. Prolunga $\sqrt{z} = \exp(\frac12 \log z)$ da $\sqrt 1 = 1$ lungo i cammini dei punti 2 e 3.
:::

::: exercise exr:gz-beta {level=2}
1. Dimostra la @prop:gz-beta-gamma per $a, b > 0$ reali. Giustifica il cambio di variabili e l'uso del teorema di Fubini.
2. Estendi l'identità a $\operatorname{Re} a > 0$, $\operatorname{Re} b > 0$ con il teorema d'identità.
3. Dimostra che $\int_0^{\pi/2} \sin^{2a - 1} \theta \cos^{2b - 1} \theta \, d\theta = \frac12 B(a, b)$ e calcola $\int_0^{\pi/2} \sin^4 \theta \, d\theta$.
:::

::: exercise exr:gz-gamma-critical {level=2}
1. Dimostra che $|\Gamma(\frac12 + it)|^2 = \frac{\pi}{\cosh \pi t}$ per $t$ reale.
2. Dimostra che $|\Gamma(it)|^2 = \frac{\pi}{t \sinh \pi t}$ per $t$ reale con $t \ne 0$.
3. Deduci che $|\Gamma(\frac12 + it)| \sim \sqrt{2\pi} \, e^{-\pi |t|/2}$ al crescere di $|t|$.
:::

::: exercise exr:gz-eta {level=2}
1. Dimostra che $(2m - 1)^{-s} - (2m)^{-s} = s \int_{2m - 1}^{2m} x^{-s - 1} \, dx$ e deduci che la serie @eq:gz-eta converge localmente uniformemente su $\operatorname{Re} s > 0$ quando i suoi termini sono presi a coppie.
2. Dimostra che la serie converge anche senza accoppiare i termini e che la sua somma è olomorfa.
3. Il fattore $1 - 2^{1 - s}$ si annulla in $s_k = 1 + \frac{2\pi i k}{\ln 2}$. Dimostra che la serie alternata si annulla in $s_k$ per ogni intero $k \ne 0$.
:::

::: exercise exr:gz-prime-sums {level=2}
1. Dimostra che $\prod_{p \le N} (1 - \frac1p)^{-1} \ge \sum_{n \le N} \frac1n > \ln N$.
2. Deduci che $\sum_{p \le N} \frac1p \ge \ln \ln N - 1$ per $N \ge 2$. Usa $-\ln(1 - x) \le x + x^2$ per $0 \le x \le \frac12$, e $\sum_p \frac{1}{p^2} < 1$.
3. Dimostra che $\sum_p p^{-\sigma} = \ln \frac{1}{\sigma - 1} + O(1)$ per $\sigma \to 1^+$.
:::

::: exercise exr:gz-hardy-zeros {level=2 compute=true}
Usa il programma dell'@alg:gz-zeta.

1. Trova i cambi di segno della funzione di Hardy $Z$ dell'@eq:gz-hardy-z su $[40, 50]$ e raffinali con il metodo della bisezione.
2. Calcola $|\zeta(\frac12 + 14.134725i)|$ con $n = 10$, $20$ e $30$. Quanto rapidamente decresce l'errore?
3. Confronta $\zeta(\frac12 + 40i)$ per $n = 30$ e $n = 80$. Perché lo stesso $n$ dà minore precisione in $t = 40$ che in $t = 14$?
:::

::: exercise exr:gz-lean {level=2 lean=true}
Mathlib enuncia la formula di riflessione come `Complex.Gamma_mul_Gamma_one_sub`: per ogni `s` complesso, `Gamma s * Gamma (1 - s) = π / sin (π * s)`.

1. Dimostra $\Gamma(\frac12)^2 = \pi$ in Lean da questo lemma.
2. Dimostra $\Gamma(\frac14) \Gamma(\frac34) = \pi \sqrt 2$ per la funzione gamma reale, da `Real.Gamma_mul_Gamma_one_sub`.
3. Il lemma non ha l'ipotesi $s \notin \mathbb{Z}$. Spiega perché è comunque vero in Mathlib, dove $\Gamma(-n) = 0$ e $\frac{\pi}{0} = 0$.
:::

::: lean exr:gz-lean
:::

::: exercise exr:gz-monodromy-proof {level=3}
Completa la dimostrazione del punto 1 del @thm:gz-monodromy.

1. Dimostra che esiste un $\varepsilon > 0$ come nella dimostrazione. Usa la compattezza di ogni pezzo $\gamma_t([s_j, s_{j+1}])$.
2. Dimostra che un cammino a distanza minore di $\varepsilon$ da $\gamma_t$ ha la stessa catena di dischi e che il prolungamento lungo quel cammino termina con lo stesso elemento.
3. Dimostra che l'insieme dei $t$ con $g_t = g_0$ vicino a $b$ è aperto e chiuso in $[0, 1]$.
4. Dai un esempio su $\mathbb{C} \setminus \{0\}$ che mostra come il punto 2 non vale senza l'ipotesi che $U$ sia semplicemente connessa.
:::

::: exercise exr:gz-factorial-series {level=3}
Sia $f(z) = \sum_{n \ge 1} z^{n!}$.

1. Dimostra che $f$ ha raggio $1$.
2. Sia $w = e^{2\pi i p/q}$ con $p$ e $q \ge 1$ interi. Dimostra che $|f(rw)| \to \infty$ per $r \to 1^-$.
3. Deduci che la circonferenza unitaria è il bordo naturale di $f$. Il @thm:gz-gap dà anche questo risultato?
:::

::: exercise exr:gz-reflection-product {level=3}
Dimostra il @thm:gz-reflection con un secondo metodo. Usa l'@eq:gz-weierstrass e il prodotto di Eulero $\sin \pi z = \pi z \prod_{k \ge 1} (1 - \frac{z^2}{k^2})$, che il capitolo sulle funzioni intere dimostra.

1. Dimostra che $\frac{1}{\Gamma(z) \Gamma(-z)} = -z^2 \prod_{k \ge 1} (1 - \frac{z^2}{k^2})$.
2. Deduci la formula di riflessione con $\Gamma(1 - z) = -z \Gamma(-z)$.
3. Usa il punto 1 in $z = \frac12$ per trovare il prodotto di Wallis per $\frac{\pi}{2}$.
:::

::: exercise exr:gz-no-zeros {level=3}
Completa la dimostrazione del @thm:gz-no-zeros-line.

1. Dimostra che l'esponenziale della doppia somma @eq:gz-log-zeta dà $\zeta(s)$ per $\operatorname{Re} s > 1$.
2. Dimostra l'identità $3 + 4 \cos \phi + \cos 2\phi = 2(1 + \cos \phi)^2$.
3. La disuguaglianza $1 + \cos \phi \ge 0$ porta a $|\zeta(\sigma) \zeta(\sigma + it)| \ge 1$ con lo stesso metodo. Perché questo non basta a dimostrare il teorema?
:::

::: exercise exr:gz-bohr-mollerup {level=4 source=artin1931}
Sia $f \colon (0, \infty) \to (0, \infty)$ tale che $f(1) = 1$ e $f(x + 1) = x f(x)$, e sia $\ln f$ [[convex-function|convessa]].

1. Dimostra che $\ln \Gamma$ è convessa su $(0, \infty)$. Usa la disuguaglianza di Hölder sull'integrale di Eulero.
2. Per $0 < x \le 1$ e $n \ge 2$, usa la convessità di $\ln f$ nei punti $n - 1$, $n$, $n + x$ e $n + 1$ per dimostrare che
$$ \frac{(n - 1)^x \, (n - 1)!}{x (x + 1) \cdots (x + n - 1)} \le f(x) \le \frac{n^x \, (n - 1)!}{x (x + 1) \cdots (x + n - 1)} . $$
3. Deduci dall'@eq:gz-gauss che $f = \Gamma$ su $(0, \infty)$.
:::

::: exercise exr:gz-theta-proof {level=4 source=edwards1974}
Questo esercizio dimostra la @prop:gz-theta. Sia $t > 0$.

1. Per $a$ reale, integra $e^{-\pi t z^2}$ lungo il rettangolo con vertici $\pm R$ e $\pm R + \frac{ia}{t}$. Usa il @thm:gaussian-integral per dimostrare che $\int_{-\infty}^{\infty} e^{-\pi t x^2} e^{-2\pi i a x} \, dx = t^{-1/2} e^{-\pi a^2/t}$.
2. Sia $g(x) = \sum_{n \in \mathbb{Z}} e^{-\pi t (x + n)^2}$. Dimostra che $g$ ha periodo $1$ e che i suoi coefficienti di Fourier sono $\int_0^1 g(x) e^{-2\pi i m x} \, dx = t^{-1/2} e^{-\pi m^2/t}$.
3. La serie di Fourier di una funzione periodica con derivata continua converge alla funzione. Usa questo fatto in $x = 0$ per dimostrare l'@eq:gz-theta-transform.
:::
