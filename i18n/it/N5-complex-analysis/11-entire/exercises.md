---
title: Esercizi
source: content/N5-complex-analysis/11-entire/exercises.md
source_hash: "279262fe"
translator: agent
reviewed_by: ""
---

::: exercise exr:ent-products-converge {level=1}
Decidi quali prodotti convergono e trova il valore quando è possibile.

1. $\prod_{n \ge 2} \frac{n^3 - 1}{n^3 + 1}$. Suggerimento: fattorizza $n^3 \pm 1$ e cerca un prodotto telescopico.
2. $\prod_{n \ge 1} \big( 1 + \frac{i}{n} \big)$. Suggerimento: considera i moduli e gli argomenti dei prodotti parziali.
3. $\prod_{n \ge 2} \big( 1 + \frac{(-1)^n}{\sqrt{n}} \big)$, benché $\sum (-1)^n/\sqrt{n}$ converga. Suggerimento: accoppia i fattori per $n = 2k$ e $n = 2k + 1$.
:::

::: exercise exr:ent-zeros-order {level=1}
Trova gli zeri con i loro ordini, l'ordine della funzione e l'esponente di convergenza degli zeri.

1. $e^{z} - 1$.
2. $\sin(z^2)$.
3. $\cosh \sqrt{z} = \sum_{n \ge 0} \frac{z^n}{(2n)!}$.
4. $\prod_{n \ge 1} (1 - z/2^n)$. Dimostra che $\log M(r) \le C (\log r)^2$ per $r$ sufficientemente grande.
:::

::: exercise exr:ent-jensen-polynomial {level=1}
Sia $p(z) = z^2 - 3z + 2$. Calcola entrambi i membri dell'@eq:ent-jensen per $r = \frac{3}{2}$ e per $r = 3$. Usa il fatto che la media di $\log |z - a|$ su $|z| = r$ è $\log \max(r, |a|)$, e dimostra questo fatto dall'@eq:ent-jensen con un solo zero.
:::

::: exercise exr:ent-dyadic {level=2}
Dimostra che per $|z| < 1$
$$ \prod_{n = 0}^{\infty} \big( 1 + z^{2^n} \big) = \frac{1}{1 - z} . $$
Suggerimento: moltiplica il prodotto parziale per $1 - z$. Quale fatto sulle cifre binarie dei numeri interi esprime la formula?
:::

::: exercise exr:ent-cos-product {level=2}
1. Usa $\sin 2\pi z = 2 \sin \pi z \cos \pi z$ e l'@eq:ent-sine-product per dimostrare che
$$ \cos \pi z = \prod_{k=1}^{\infty} \Big( 1 - \frac{4z^2}{(2k - 1)^2} \Big) . $$
2. Deduci $\sum_{k \ge 1} \frac{1}{(2k - 1)^2} = \frac{\pi^2}{8}$ dal coefficiente di $z^2$.
3. Prendi la derivata logaritmica per trovare la decomposizione in fratti semplici di $\pi \tan \pi z$.
:::

::: exercise exr:ent-order-sum-product {level=2}
Siano $f$ e $g$ intere di ordine rispettivamente $\rho_f$ e $\rho_g$.

1. Dimostra che $fg$ e $f + g$ hanno ordine al più $\max(\rho_f, \rho_g)$.
2. Dimostra che $f + g$ ha ordine $\max(\rho_f, \rho_g)$ quando $\rho_f \ne \rho_g$.
3. Dimostra che l'ordine di $f'$ è l'ordine di $f$. Suggerimento: usa le stime di Cauchy su una circonferenza di raggio $r + 1$, e $f(z) = f(0) + \int_0^z f'$.
4. Trova $f$ e $g$ di ordine $1$ tali che $f + g$ abbia ordine $0$.
:::

::: exercise exr:ent-blaschke-two {level=2}
1. Trova il prodotto di Blaschke $B$ di grado $2$ con zeri $\frac{1}{2}$ e $-\frac{1}{2}$ e con $B(0) > 0$.
2. Dimostra che $B(z) = \varphi(z^2)$ per un automorfismo $\varphi$ del disco, e trova $\varphi$.
3. Trova i punti di $\mathbb{D}$ in cui $B$ assume un valore una sola volta, senza tenere conto dell'ordine. Verificaci il @cor:ent-finite-blaschke.
:::

::: exercise exr:ent-sinh-product {level=2}
1. Poni $z = i$ nell'@eq:ent-sine-product per trovare $\prod_{n \ge 1} (1 + \frac{1}{n^2})$.
2. Poni $z = ix$ con $x$ reale, prendi i logaritmi e deriva per trovare $\sum_{n \ge 1} \frac{1}{n^2 + x^2}$.
3. Trova il limite di questa somma per $x \to 0$ e confrontalo con $\sum 1/n^2$.
:::

::: exercise exr:ent-gamma-preview {level=2}
Sia $G(z) = z \prod_{n \ge 1} (1 + \frac{z}{n}) e^{-z/n}$.

1. Dimostra che $G$ è una funzione intera di genere $1$, con zeri semplici in $0, -1, -2, \dots$.
2. Dimostra che $G(z) G(-z) = -\frac{z \sin \pi z}{\pi}$.
3. Dimostra che $\frac{G(z - 1)}{(z - 1) G(z)}$ si estende a una funzione intera senza zeri. Il Capitolo 12 mostra che è la costante $e^{\gamma}$, dove $\gamma$ è la costante di Eulero.
:::

::: exercise exr:ent-compute-sine {level=2 compute=true}
Usa l'@alg:ent-sine-product, in Go o in un altro linguaggio.

1. Calcola $P_N(z)$ e l'errore $|P_N(z) - \sin \pi z|$ per $z = 0.5$, $2.5$ e $0.5 + i$ e $N = 10$, $100$, $1000$ e $10^4$.
2. Verifica che $N$ volte l'errore relativo è vicino a $|z|^2$.
3. Il prodotto dei fattori per $n > N$ è vicino a $e^{-z^2/N}$. Usa questo per correggere $P_N$ e trova i nuovi errori.
:::

::: exercise exr:ent-lean-euler {level=2 lean=true}
Mathlib enuncia il prodotto del seno come `Complex.tendsto_euler_sin_prod`: per ogni complesso $z$ i prodotti parziali $\pi z \prod_{j < n} (1 - z^2/(j + 1)^2)$ tendono a $\sin \pi z$. Enuncia questo fatto in Lean per un $z$ generico. Poi deduci che per $z = \frac{1}{2}$ i prodotti parziali tendono a $1$.
:::

::: lean exr:ent-lean-euler
:::

::: exercise exr:ent-weierstrass-proof {level=3}
Questo esercizio esamina la scelta dei $p_n$ nel @thm:ent-weierstrass.

1. Sia $\sum_n |a_n|^{-(p + 1)} < \infty$ per un intero $p \ge 0$. Dimostra che la scelta costante $p_n = p$ soddisfa l'@eq:ent-weierstrass-condition.
2. Sia $a_n = \log(n + 1)$. Dimostra che nessuna costante $p$ soddisfa l'@eq:ent-weierstrass-condition, e che $p_n = n - 1$ la soddisfa.
3. Costruisci una funzione intera che ha uno zero di ordine $n$ in ogni punto $\sqrt{n}$, per $n \ge 1$, e nessun altro zero. Quale costante $p$ puoi usare?
:::

::: exercise exr:ent-mittag-leffler-proof {level=3}
Sia $\Lambda = \{ m + ni : m, n \in \mathbb{Z} \}$.

1. Dimostra che $\sum_{\omega \in \Lambda, \, \omega \ne 0} |\omega|^{-s} < \infty$ esattamente quando $s > 2$. Suggerimento: ci sono $8k$ punti di $\Lambda$ con $\max(|m|, |n|) = k$.
2. Dimostra che
$$ \wp(z) = \frac{1}{z^2} + \sum_{\omega \ne 0} \Big( \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \Big) $$
converge localmente uniformemente su $\mathbb{C} \setminus \Lambda$, ed è una funzione meromorfa con un polo doppio in ogni punto di $\Lambda$. Quali polinomi $q_n$ del @thm:ent-mittag-leffler usa questa serie?
3. Dimostra che la serie senza i termini $-\frac{1}{\omega^2}$ non converge assolutamente.
:::

::: exercise exr:ent-jensen-proof {level=3}
1. Dimostra che $\int_0^{2\pi} \log |1 - e^{it}| \, dt = 0$. Suggerimento: applica l'@eq:ent-jensen a $1 - z$ sulla circonferenza $|z| = r < 1$, e fai tendere $r$ a $1$ con una stima di $\log|1 - re^{it}|$ vicino a $t = 0$.
2. Deduci che l'@eq:ent-jensen vale quando $f$ ha zeri sulla circonferenza $|z| = r$, dove l'integrale converge come integrale improprio.
3. Dai una seconda dimostrazione del @thm:ent-jensen per i polinomi, dal punto 1 e dalla fattorizzazione $f(z) = c \prod (z - a_k)$.
:::

::: exercise exr:ent-noninteger-proof {level=3}
1. Sia $P$ un polinomio non nullo e $g$ un polinomio di grado $d$. Dimostra che $P e^{g}$ ha ordine $d$.
2. Dimostra il @cor:ent-noninteger-order dal @thm:ent-hadamard. Applica il primo enunciato a $f - w$.
3. Trova tutte le soluzioni di $\cos \sqrt{z} = 2$, e verifica che ce ne sono infinite.
:::

::: exercise exr:ent-hadamard-borel {level=4 source=titchmarsh1939}
Questo esercizio segue la dimostrazione del @thm:ent-hadamard nel libro di Titchmarsh.

1. Dimostra il lemma di Borel e Carathéodory. Sia $g$ olomorfa in un intorno di $\bar D(0, R)$ e sia $A(R) = \max_{|z| = R} \operatorname{Re} g(z)$. Allora per $r < R$
$$ \max_{|z| = r} |g(z)| \le \frac{2r}{R - r} A(R) + \frac{R + r}{R - r} |g(0)| . $$
Suggerimento: applica la @prop:harm-schwarz-formula, oppure il lemma di Schwarz a $(g - g(0)) / (2A - g)$ quando $g(0) = 0$.
2. Sia $P$ il prodotto canonico degli zeri di una funzione intera di ordine $\rho$. Dimostra che $\log |P(z)| \ge -|z|^{\rho + \varepsilon}$ per $|z| = r$ lungo una successione di raggi $r \to \infty$.
3. Applica il punto 1 a $g = \log(f/P)$ per dimostrare che $|g(z)| \le C r^{\rho + \varepsilon}$ su queste circonferenze, e concludi con le stime di Cauchy.
:::

::: exercise exr:ent-quotient-region {level=4 source=weierstrass1876}
Sia $U$ una regione limitata e $f$ una funzione meromorfa su $U$. Questo esercizio mostra che $f = g/h$ con $g$ e $h$ olomorfe su $U$. Il risultato vale per ogni regione, e il caso generale si riduce a questo.

1. Siano $b_1, b_2, \dots$ i poli di $f$, ciascuno ripetuto secondo il suo ordine. Per ogni $n$ prendi un punto $c_n \in \mathbb{C} \setminus U$ più vicino a $b_n$. Dimostra che $|b_n - c_n| \to 0$ quando ci sono infiniti poli.
2. Dimostra che il prodotto $\prod_n E_n \big( \frac{b_n - c_n}{z - c_n} \big)$ converge localmente uniformemente su $U$, e che i suoi zeri sono i poli di $f$, con i loro ordini.
3. Concludi come nel @thm:ent-quotient.
:::
