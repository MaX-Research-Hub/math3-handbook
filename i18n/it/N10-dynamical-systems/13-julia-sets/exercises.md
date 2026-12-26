---
title: Esercizi
source: content/N10-dynamical-systems/13-julia-sets/exercises.md
source_hash: "4cc8b921"
translator: agent
reviewed_by: ""
---

::: exercise exr:jul-escape-3i {level=1}
Sia $c = 3i$. Trova il raggio di fuga $R$, il primo $n$ tale che $|f^n(0)| > R$ e stabilisci se $3i \in M$. Che cosa dice il @thm:jul-dichotomy su $K_{3i}$? Ripeti per $c = -2.1$.
:::

::: exercise exr:jul-orbit-i {level=1}
Calcola l'orbita di $0$ rispetto a $z \mapsto z^2 + i$ e stabilisci se $0 \in K_i$ e se $i \in M$. Poi trova i punti fissi di $z \mapsto z^2 + i$ con la formula $z = \frac12 \pm \sqrt{\frac14 - i}$ e stabilisci se attraggono o respingono.
:::

::: exercise exr:jul-fixed-chebyshev {level=1}
Trova i punti fissi di $z \mapsto z^2 - 2$ e i loro moltiplicatori. Mostra con la @prop:jul-repelling che tutti e due appartengono a $J_{-2}$ e trova $t \in [0, \pi]$ tale che $2\cos t$ sia uguale a ognuno dei due.
:::

::: exercise exr:jul-conjugacy {level=2}
1. Dimostra che $z \mapsto z^2 + az + b$ è coniugato a $z \mapsto z^2 + c$ con $c = b + a/2 - a^2/4$.
2. Usa la @prop:jul-normal-form per mostrare che l'applicazione logistica $x \mapsto \mu x(1 - x)$ è coniugata a $f_c$ con $c = \mu/2 - \mu^2/4$, come nell'@eq:jul-logistic-parameter.
3. Per quali valori di $\mu$ due applicazioni logistiche danno lo stesso $c$? Spiega la risposta con una coniugazione.
4. Trova $c$ per $\mu = 3.2$ e verifica che appartiene al disco $|c + 1| < 1/4$ della @sec:jul-mandelbrot. Che cosa significa per l'applicazione logistica con $\mu = 3.2$?
:::

::: exercise exr:jul-period-two {level=2}
1. Verifica che $f^2(z) - z = (z^2 - z + c)(z^2 + z + c + 1)$.
2. Trova il ciclo di periodo $2$ per $c = -1$ e per $c = 0$.
3. Per quali valori di $c$ i punti del secondo fattore coincidono con i punti fissi? Trova il moltiplicatore del punto fisso in questo caso.
4. Trova i punti di periodo $2$ per $c = -2$ e mostra che appartengono a $[-2, 2]$.
:::

::: exercise exr:jul-disc-boundary {level=2}
Dimostra che sulla circonferenza $|c + 1| = 1/4$ il ciclo di periodo $2$ ha moltiplicatore $e^{i\theta}$ quando $c = -1 + e^{i\theta}/4$. Quali punti della circonferenza appartengono alla retta reale e che cosa accade al ciclo in quei punti?
:::

::: exercise exr:jul-real-steps {level=2}
Sia $c > 1/4$ reale. Dimostra che l'orbita di $0$ lascia $[-2, 2]$ dopo al più $2/(c - \frac14) + 1$ passi. Confronta questa maggiorazione con i $30$ passi del @pit:jul-slow per $c = 0.26$ e con i $312$ passi per $c = \frac14 + 10^{-4}$.
:::

::: exercise exr:jul-cardioid-third {level=2}
Trova il punto $c$ sul bordo della cardioide principale in cui il punto fisso attrattivo ha moltiplicatore $e^{2\pi i/3}$. Confrontalo con il coniglio $c = -0.1226 + 0.7449i$ e con l'argomento, $0.333176$ di giro, del moltiplicatore di $\alpha$ nella @sec:jul-basins.
:::

::: exercise exr:jul-misiurewicz {level=2}
Sia $c = i$. Dimostra che l'orbita di $0$ arriva su un ciclo di periodo $2$, trova il moltiplicatore di questo ciclo e ricava dall'@rem:jul-one-cycle che $f_i$ non ha cicli attrattivi.
:::

::: exercise exr:jul-escape-sharp {level=3}
Sia $r_0 = \frac12 + \sqrt{\frac14 + |c|}$.

1. Dimostra che $|z| > r_0$ implica $f^n(z) \to \infty$, e quindi che $K_c \subseteq D_{r_0}$.
2. Dimostra che $r_0 \le \max(2, |c|)$, con l'uguaglianza solo per $|c| = 2$.
3. Dimostra che $r_0$ è il raggio più piccolo che va bene per tutti i $c$ con un dato modulo: guarda il caso $c = -|c|$.
4. Per $c = i$, confronta $r_0$ con $R = 2$.
:::

::: exercise exr:jul-chebyshev-cycles {level=3}
Sia $f(z) = z^2 - 2$. Usa il @thm:jul-chebyshev per mostrare che le $2^n$ soluzioni di $f^n(z) = z$ sono $2\cos(2\pi k/(2^n - 1))$ e $2\cos(2\pi k/(2^n + 1))$, e che $|(f^n)'(z)| = 2^n$ in ognuna di queste, tranne che in $z = 2$. Quindi tutti i cicli di $f$ respingono e sono densi in $J_{-2}$.
:::

::: exercise exr:jul-circle-two {level=3}
Dimostra che $M$ incontra la circonferenza $|c| = 2$ solo in $c = -2$. Suggerimento: per $|c| = 2$, confronta $|c^2 + c| = 2|c + 1|$ con $2$.
:::

::: exercise exr:jul-cantor-extend {level=3}
Sia $|c| > (5 + 2\sqrt5)/4 = 2.368034$. Dimostra che esiste $r$ tale che $r^2 - r \ge |c|$ e $|c| - r > \frac14$, e che la dimostrazione del @thm:jul-cantor vale allora con $\kappa = 1/(2\sqrt{|c| - r}) < 1$. Verifica i valori $r = 2.2$ e $\kappa = 0.9129$ della @fig:jul-cantor.
:::

::: exercise exr:jul-area-compute {level=2 compute=true}
Esegui la funzione `Area` del pacchetto Go `julia` per $h = 0.01, 0.005, 0.0025$ e $n_{\max} = 100, 10^3, 10^4$. Perché le stime diminuiscono quando $n_{\max}$ cresce, e perché il termine di bordo non diminuisce con $n_{\max}$? Quanto deve essere piccolo $h$ perché il termine di bordo scenda sotto $0.01$, se è proporzionale a $h$?
:::

::: exercise exr:jul-two-methods-compute {level=3 compute=true}
Disegna $J_{-1}$ e l'insieme di Julia del coniglio in due modi: come celle di bordo di una griglia a tempo di fuga (@alg:jul-escape) e per iterazione inversa (@alg:jul-inverse) con $10^5$ punti. Conta, per ogni metodo, la frazione delle celle di bordo della griglia raggiunte. Quali parti di $J_c$ raggiunge per ultimo l'iterazione inversa?
:::

::: exercise exr:jul-lean {level=2 lean=true}
In Lean con Mathlib, definisci $g(z) = z^2 - 2$ su $\mathbb{C}$. Dimostra che $2$ è un punto fisso di $g$ (`Function.IsFixedPt`) e che $\lVert g^{[n]}(0) \rVert \le 2$ per ogni $n$.
:::

::: exercise exr:jul-dense-cycles {level=4 source=julia1918}
Julia dimostrò che $J_c$ è la chiusura dei suoi punti periodici. Dimostralo in tre passi. Sia $U$ un disco aperto che incontra $J_c$, non contiene $c$ ed è abbastanza piccolo perché $f^{-1}$ abbia due rami continui $g_1 \ne g_2$ su $U$.

1. Supponi che $f^n(z) \ne g_1(z)$ e $f^n(z) \ne g_2(z)$ per ogni $z \in U$ e $n \ge 1$. Dimostra che $h_n = (f^n - g_1)/(g_2 - g_1)$ evita $0$ e $1$ su $U$.
2. Ricava dal teorema di Montel sui valori evitati (vedi l'ultima sezione del capitolo) che $f^n$ è normale su $U$, e questo è falso.
3. Concludi che $U$ contiene un punto periodico.
:::

::: exercise exr:jul-full {level=4 source=douady1982}
Douady e Hubbard dimostrarono che $M$ è connesso. Un primo passo è che $M$ non ha buchi: $\mathbb{C} \setminus M$ è connesso. Dimostralo.

1. Dimostra che un polinomio $P$ soddisfa $P(c_0) = \frac{1}{2\pi}\int_0^{2\pi} P(c_0 + re^{it})\,dt$ e deducine che sulla chiusura di un aperto limitato $W$ il massimo di $|P|$ è su $\partial W$.
2. Sia $W$ una componente limitata di $\mathbb{C} \setminus M$. Usa il passo 1 per $P_n(c) = f_c^n(0)$ su $W$ e arriva a una contraddizione con il @thm:jul-mandelbrot-disc.
:::
